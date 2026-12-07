---
id: SPEC-125
title: AI 잡 SSE 릴레이 요청별 Redis 연결 분리 및 하트비트·유휴 타임아웃·취소 종료 연동
status: done
targets: [server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, 추론 과정 실시간 노출(SPEC-005), 답변 생성 중단(SPEC-015), 에이전틱 RAG 실시간 토큰 스트리밍(SPEC-048), 문서 업로드 SSE 단계별 진행률(SPEC-012·034)을 하나의 공통 SSE 전송 계층(`GET /ai/jobs/:jobId/stream`) 위에 쌓아 왔다. 이 개선은 바로 그 핵심 전송 계층의 동시 스트림 상호 블로킹과 무한 대기 결함을 해소해, 사용자가 답변 생성과 근거 수집 과정을 끊김 없이 신뢰하며 지켜볼 수 있게 한다.
현재 게이트웨이 SSE 릴레이에는 이미 배송된 스트리밍·중단 기능의 성과를 직접 훼손하는 네 가지 구조적 결함이 존재한다.
첫째, `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.ts:11, 14-19` (`RedisStreamsRelayService`)가 싱글톤 인스턴스에 단 하나의 Redis 연결(`private readonly redis`)만 생성해 두고, `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.ts:25-47` (`RedisStreamsRelayService.readNext`)에서 모든 SSE 요청이 그 단일 연결로 `xread('BLOCK', 10_000, ...)`을 호출한다. Redis의 `XREAD BLOCK`은 해당 TCP 연결 전체를 최대 10초간 블로킹하므로, 사용자가 문서를 업로드해 인제스트 SSE 스트림을 열어 둔 상태에서 RAG 질문을 동시에 실행하거나 여러 사용자가 동시에 질문하면, 후속 스트림의 `XREAD` 명령이 앞선 스트림의 10초 블로킹이 끝날 때까지 큐에 갇히는 Head-of-Line 블로킹이 발생한다.
둘째, `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts:58-61` (`JobStreamController.stream`)에서 클라이언트 연결 종료(`req.on('close')`) 시 `stopped = true` 플래그만 설정할 뿐 진행 중인 `XREAD BLOCK` 호출을 중단하지 않는다. 사용자가 답변 생성을 중단(SPEC-015)하거나 탭을 닫아도 최대 10초간 블로킹 Redis 연결이 해제되지 않아 다른 스트림을 계속 막고 자원을 점유한다.
셋째, `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts:65-83` (`JobStreamController.stream`)의 `while (!stopped)` 루프에 유휴 타임아웃과 SSE 하트비트가 모두 없다. Python 워커가 크래시하거나 Kafka 전달 장애로 `done`/`error` 터미널 이벤트를 발행하지 못하면 루프가 영구히 끝나지 않아 서버 연결이 누수되고 사용자 화면은 "답변 생성 중..." 또는 "문서 처리 중..." 상태에 고착된다. 반대로 정상적인 장기 검색·임베딩 구간에서 빈 응답(`[]`)이 반복될 때는 SSE 주석 하트비트(`: keep-alive\n\n`)가 전송되지 않아 중간 프록시의 유휴 연결 끊김에 노출된다. 또한 `public-server/apps/gateway/src/ai/job/job.controller.ts:74-92` (`JobController.cancelJob`)과 `public-server/apps/gateway/src/ai/job/job-store.service.ts:102-108` (`JobStoreService.cancelJob`)이 잡 상태를 `cancelled`로 바꿔도, 워커가 아직 잡을 소비하지 못한 상태에서는 스트림에 이벤트가 들어오지 않아 구독 중인 클라이언트가 취소 상태를 감지하지 못하고 계속 대기한다.
넷째, `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts:65-83` (`JobStreamController.stream`)에서 `res.flushHeaders()` 이후 `readNext`가 Redis 오류 등으로 예외를 던지면 `catch` 분기가 없어 클라이언트에게 원인 안내(`type: "error"`) 없이 스트림이 비정상 종료되고 미처리 예외가 발생한다.
참고로 프론트엔드 `public-front/src/api/ai.ts:16-31` (`parseSseEvent`)는 `data:` 라인이 없는 SSE 주석(`: keep-alive`)을 자동으로 무시하며, `public-front/src/api/ai.ts:177-191` (`subscribeIngestJob`)와 `public-front/src/api/ai.ts:609-613` (`askQuestionStream`)는 `type: "error"` 이벤트의 문자열 `data`를 즉시 사용자 에러 문구로 노출하고 종료하므로 게이트웨이 단독 수정으로 프론트엔드와 완전히 호환된다.
## 요구사항
- [ ] `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.ts`에 요청별 독립 블로킹 구독을 위한 `StreamReader` 인터페이스(`readNext(jobId: string, afterId: string): Promise<StreamEvent[]>`, `close(): void`)를 정의하고 내보낸다.
- [ ] `RedisStreamsRelayService`에 `createReader(): StreamReader` 메서드를 추가하여 호출마다 `this.redis.duplicate()`로 전용 Redis 연결을 생성하고, 활성 리더 연결을 내부 `Set`으로 추적한다.
- [ ] `StreamReader.close()`는 멱등(idempotent)하게 동작해야 하며, 중복 호출 시에도 안전하게 추적 `Set`에서 해당 연결을 제거하고 `client.disconnect()`를 1회만 호출한다. 이미 닫힌 리더에서 `readNext()`를 호출하면 Redis 명령을 실행하지 않고 빈 배열(`[]`)을 반환한다.
- [ ] `RedisStreamsRelayService.onModuleDestroy()` 실행 시 활성 추적 `Set`에 남아 있는 모든 복제 연결을 `disconnect()`로 정리한 뒤 기본 `this.redis` 연결을 종료한다. 기존 `readNext(jobId, afterId)` 메서드는 하위 호환성을 위해 유지한다.
- [ ] `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts`의 `JobStreamController.stream`에서 스트림 시작 시 `this.relay.createReader()`로 전용 리더를 생성하여 루프에서 `reader.readNext(jobId, lastId)`를 사용한다.
- [ ] `JobStreamController.stream`의 `req.on('close')` 핸들러에서 `stopped = true` 설정과 동시에 `reader.close()`를 즉시 호출해 진행 중인 `XREAD BLOCK`을 즉시 해제한다. 또한 `finally` 블록에서 `req.off('close', onClose)`로 리스너를 제거하고 `reader.close()`를 반드시 호출하며, `!res.writableEnded`인 경우에만 `res.end()`를 호출한다.
- [ ] `JobStreamController.stream`에서 `reader.readNext`가 빈 배열(`[]`)을 반환한 경우, `this.jobStore.getJob(jobId)`로 최신 잡 상태를 확인한다:
  - 잡이 만료되어 `null`이 반환된 경우, SSE `error` 이벤트(`data: {"type":"error","data":"작업이 만료되었거나 찾을 수 없습니다."}\n\n`)를 전송하고 스트림을 종료한다.
  - 잡의 `status`가 `'cancelled'`인 경우, SSE `done` 이벤트(`data: {"type":"done"}\n\n`)를 전송하고 스트림을 종료한다.
  - 마지막 이벤트 수신 시각(초기값은 스트림 시작 시각)으로부터 유휴 타임아웃(`SSE_IDLE_TIMEOUT_MS` 환경변수, 미설정·비유효 시 기본값 `120_000`ms)이 경과한 경우, SSE `error` 이벤트(`data: {"type":"error","data":"작업 응답 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."}\n\n`)를 전송하고 스트림을 종료한다.
  - 위 종료 조건에 해당하지 않고 스트림이 활성 상태인 경우, SSE 주석 하트비트(`: keep-alive\n\n`)를 전송하여 연결을 유지한다.
- [ ] `JobStreamController.stream`에서 이벤트가 1건 이상 수신될 때마다 마지막 활동 시각(`lastActivityAt`)을 갱신하여, 정상적으로 토큰이나 진행 이벤트가 흐르는 장기 작업이 유휴 타임아웃으로 오종료되지 않도록 보장한다.
- [ ] `JobStreamController.stream`의 `try/catch`에서 예외 발생 시, `stopped === true`(클라이언트 연결 종료로 인한 `reader.close()` 중단)인 경우에는 에러 이벤트를 쓰거나 예외를 재전파하지 않고 조용히 정리한다. 반면 `stopped === false`(예기치 못한 Redis/저장소 장애)인 경우에는 오류를 로깅하고, `!res.writableEnded`이면 SSE `error` 이벤트(`data: {"type":"error","data":"스트림 연결 중 오류가 발생했습니다."}\n\n`)를 전송한 뒤 안전하게 스트림을 종료한다.
- [ ] `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.spec.ts` 및 `public-server/apps/gateway/src/ai/stream/job-stream.controller.spec.ts` 단위 테스트를 신규 작성하여 `pnpm test:gateway`로 모든 정상·동시성 격리·경계·오류 경로를 검증한다.
## 비요구사항 (Out of scope)
- 프론트엔드(`public-front`) SSE 클라이언트(`connectJobStream`, `subscribeIngestJob`, `askQuestionStream`) 및 `AiService.tsx` UI 코드는 변경하지 않는다(기존 `parseSseEvent`와 `error`/`done` 핸들러가 본 스펙의 하트비트 및 종료 이벤트를 그대로 처리한다).
- Python 백엔드(`public-python-server`)의 `JobEventPublisher`, Kafka 컨슈머, Redis Streams 키 구조 및 이벤트 페이로드 스키마는 변경하지 않는다.
- `JobController.cancelJob`이나 `JobStoreService`의 Redis 키 스키마·권한 검증 로직(`GatewayAuthGuard`)은 변경하지 않는다.
- Redis Streams 항목의 TTL 설정이나 워커 측 잡 재시도·데드레터 큐(DLQ) 도입은 이번 범위에 포함하지 않는다.
## 백엔드
- `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.ts`
  - `StreamReader` 인터페이스(`readNext`, `close`)를 export한다.
  - `private readonly activeReaders = new Set<Redis>();`를 추가해 `createReader()`로 생성한 복제 연결을 관리한다.
  - `createReader(): StreamReader`:
    - `const client = this.redis.duplicate();` 후 `this.activeReaders.add(client);` 등록.
    - 내부 `closed` 플래그로 `close()`의 멱등성을 보장하고, `close()` 시 `this.activeReaders.delete(client)` 및 `client.disconnect()` 실행.
    - `readNext(jobId, afterId)`는 `closed`면 `[]`를 반환하고, 아니면 공용 헬퍼 `this.readWithClient(client, jobId, afterId)`를 호출.
  - `readNext(jobId, afterId)`는 기존 시그니처를 유지하고 `this.readWithClient(this.redis, jobId, afterId)`로 위임한다.
  - `onModuleDestroy()`는 `for (const readerClient of this.activeReaders) { readerClient.disconnect(); } this.activeReaders.clear();` 실행 후 `this.redis.disconnect()`를 호출한다.
- `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts`
  - 상수 정의:
    - `DEFAULT_IDLE_TIMEOUT_MS = 120_000`
    - `STREAM_IDLE_TIMEOUT_ERROR = '작업 응답 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요.'`
    - `STREAM_JOB_EXPIRED_ERROR = '작업이 만료되었거나 찾을 수 없습니다.'`
    - `STREAM_INTERNAL_ERROR = '스트림 연결 중 오류가 발생했습니다.'`
  - 환경변수 `SSE_IDLE_TIMEOUT_MS`를 양의 유한 정수(> 0)로 파싱하고 유효하지 않거나 미설정이면 `DEFAULT_IDLE_TIMEOUT_MS`를 반환하는 헬퍼(`resolveIdleTimeoutMs`)를 둔다.
  - `JobStreamController.stream`:
    - SSE 헤더에 `X-Accel-Buffering: no`를 함께 설정해 리버스 프록시 버퍼링을 방지한다.
    - `const reader = this.relay.createReader();` 생성 후 `req.on('close', onClose)`에서 `stopped = true; reader.close();` 실행.
    - `let lastActivityAt = Date.now();`로 초기화하고, `events.length > 0`이면 `lastActivityAt = Date.now()` 갱신 후 기존과 동일하게 이벤트를 SSE 포맷으로 기록하며 `TERMINAL_EVENT_TYPES` 수신 시 종료.
    - `events.length === 0`이면 `if (stopped) break;` 확인 후 `this.jobStore.getJob(jobId)` 조회:
      - `!latestJob`: `error` 이벤트(`STREAM_JOB_EXPIRED_ERROR`) 기록 후 종료.
      - `latestJob.status === 'cancelled'`: `done` 이벤트(`{ type: 'done' }`) 기록 후 종료.
      - `Date.now() - lastActivityAt >= idleTimeoutMs`: `error` 이벤트(`STREAM_IDLE_TIMEOUT_ERROR`) 기록 후 종료.
      - 그 외: `: keep-alive\n\n` 하트비트 기록 후 루프 계속.
    - `catch (err)`: `if (!stopped)`일 때만 `Logger`로 기록하고 `!res.writableEnded`이면 `error` 이벤트(`STREAM_INTERNAL_ERROR`) 기록.
    - `finally`: `req.off('close', onClose); reader.close(); if (!res.writableEnded) { res.end(); }`.
- `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.spec.ts`
  - `createReader()` 2회 호출 시 서로 다른 복제 클라이언트(`duplicate()`)가 생성되어 독립적으로 `xread`를 수행하는지 검증.
  - `reader.close()` 멱등성(2회 호출 시 `disconnect()` 1회만 호출) 및 닫힌 리더에서 `readNext()` 호출 시 `xread` 미호출 및 `[]` 반환 검증.
  - `onModuleDestroy()` 시 미종료 활성 리더 연결과 기본 연결 모두 `disconnect()` 호출 검증.
  - 엔트리 파싱(JSON 파싱 성공, 일반 문자열 폴백, `type` 누락 시 기본값 `'token'`, `xread` null 반환 시 `[]`) 검증.
- `public-server/apps/gateway/src/ai/stream/job-stream.controller.spec.ts`
  - 존재하지 않는 잡(404), 타인의 잡(403) 접근 차단 검증.
  - 정상 스트림 수신(`session` -> `token` -> `done`) 및 `Last-Event-ID` 전달, 완료 후 `reader.close()`·`res.end()` 호출 검증.
  - 빈 읽기 시 활성 잡에 `: keep-alive\n\n` 하트비트 전송 검증.
  - 유휴 타임아웃 초과 시 `error` 이벤트(`STREAM_IDLE_TIMEOUT_ERROR`) 전송 및 스트림 종료, 그리고 중간 이벤트 수신 시 유휴 타이머가 리셋되어 정상 완료되는 경계 케이스 검증.
  - 빈 읽기 시 잡 상태가 `'cancelled'`로 변경된 경우 `done` 이벤트 전송 후 종료, 잡이 만료(`null`)된 경우 `error` 이벤트 전송 후 종료 검증.
  - 클라이언트 연결 종료(`req.emit('close')`) 시 즉시 `reader.close()`가 호출되고, 이로 인해 `readNext`가 reject되더라도 에러 이벤트 없이 조용히 정리되는 경계 케이스 검증.
  - 스트림 진행 중 예기치 못한 Redis 오류 발생 시 `error` 이벤트(`STREAM_INTERNAL_ERROR`) 전송 후 안전 종료 검증.
  - `SSE_IDLE_TIMEOUT_MS` 환경변수가 비유효 값(`"0"`, `"-10"`, `"abc"`, 빈 문자열)일 때 기본값 `120_000`ms로 폴백하는 경계 케이스 검증.
## 수용 기준 (Acceptance Criteria)
- Given 두 개 이상의 SSE 스트림 구독 요청이 동시에 `JobStreamController.stream`에 진입할 때
  When 각 요청이 `relay.createReader()`를 통해 이벤트를 대기하면
  Then 각 요청은 `redis.duplicate()`로 생성된 독립 Redis 연결에서 `xread`를 실행하여 서로의 `BLOCK` 대기에 영향을 주지 않는다.
- Given 사용자가 SSE 스트림을 구독 중이고 `reader.readNext`가 블로킹 대기 상태일 때
  When 클라이언트가 연결을 끊거나 답변 생성을 중단해 `req`의 `'close'` 이벤트가 발생하면
  Then 즉시 `reader.close()`가 호출되어 복제된 Redis 연결이 `disconnect()`되고, 중단으로 인한 `readNext` 거부 예외는 오류 이벤트 전송이나 미처리 예외 없이 조용히 종료된다.
- Given 스트림이 열려 있고 잡이 진행 중(`processing` 또는 `queued`)이며 유휴 타임아웃 이내일 때
  When `reader.readNext`가 이벤트 없이 빈 배열(`[]`)을 반환하면
  Then 게이트웨이는 `: keep-alive\n\n` SSE 주석 하트비트를 응답에 기록하고 다음 폴링을 계속한다.
- Given 워커 장애 등으로 이벤트가 도착하지 않아 마지막 활동 시각으로부터 `idleTimeoutMs` 이상 경과했을 때
  When `reader.readNext`가 빈 배열(`[]`)을 반환하면
  Then 게이트웨이는 `data: {"type":"error","data":"작업 응답 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."}\n\n` 이벤트를 전송하고 `reader.close()` 및 `res.end()`로 스트림을 종료한다.
- Given 장시간 실행되는 작업에서 `idleTimeoutMs` 이내 간격으로 이벤트(`progress` 또는 `token`)가 계속 수신될 때(경계 케이스)
  When 전체 경과 시간이 `idleTimeoutMs`를 넘기더라도 각 이벤트 간격이 `idleTimeoutMs` 미만이면
  Then 마지막 활동 시각이 갱신되어 유휴 타임아웃 오류가 발생하지 않고 `done` 이벤트까지 정상 완료된다.
- Given 잡이 `JobController.cancelJob`으로 취소되어 `jobStore.getJob`이 `status: 'cancelled'`를 반환할 때(경계 케이스)
  When `reader.readNext`가 빈 배열(`[]`)을 반환하면
  Then 게이트웨이는 무한 대기하지 않고 `data: {"type":"done"}\n\n`을 전송한 뒤 `reader.close()` 및 `res.end()`로 스트림을 종료한다.
- Given 스트림 도중 잡 메타가 만료되어 `jobStore.getJob`이 `null`을 반환할 때(경계 케이스)
  When `reader.readNext`가 빈 배열(`[]`)을 반환하면
  Then 게이트웨이는 `data: {"type":"error","data":"작업이 만료되었거나 찾을 수 없습니다."}\n\n`을 전송하고 스트림을 종료한다.
- Given `StreamReader.close()`가 `req.on('close')`와 `finally`에서 중복 호출되거나 닫힌 리더에서 `readNext()`가 호출될 때(경계 케이스)
  Then `client.disconnect()`는 정확히 1회만 호출되고 닫힌 리더의 `readNext()`는 Redis를 호출하지 않고 `[]`를 반환한다.
- Given `SSE_IDLE_TIMEOUT_MS` 환경변수가 비어 있거나 `"0"`, `"-5"`, `"invalid"` 등 유효하지 않은 값일 때(경계 케이스)
  Then 예외 없이 기본 유휴 타임아웃(`120_000`ms)이 적용된다.
- Given 모듈 종료(`RedisStreamsRelayService.onModuleDestroy`) 시점에 아직 닫히지 않은 활성 `StreamReader` 연결이 남아 있을 때(경계 케이스)
  Then 남아 있는 모든 복제 연결과 기본 Redis 연결이 빠짐없이 `disconnect()`된다.
## 참고
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/stream/redis-streams-relay.service.ts:11-47` (`RedisStreamsRelayService`, `onModuleDestroy`, `readNext`)
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/stream/job-stream.controller.ts:23-84` (`JobStreamController.stream`)
- 관련 기존 구현: `public-server/apps/gateway/src/ai/job/job.controller.ts:74-92` (`JobController.cancelJob`)
- 관련 기존 구현: `public-server/apps/gateway/src/ai/job/job-store.service.ts:91-108` (`JobStoreService.getJob`, `JobStoreService.cancelJob`)
- 관련 기존 구현(프론트 SSE 호환): `public-front/src/api/ai.ts:16-31` (`parseSseEvent`), `public-front/src/api/ai.ts:177-191` (`subscribeIngestJob`), `public-front/src/api/ai.ts:609-613` (`askQuestionStream`)
- 테스트 설정: `public-server/apps/gateway/jest-unit.json:5-7` (`pnpm test:gateway`)
