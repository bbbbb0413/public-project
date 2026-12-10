---
id: SPEC-128
title: AI 잡 발행 실패 시 Redis 잡·멱등키·스테이징 파일 롤백 및 업로드 서버 장애 오분류 수정
status: ready
targets: [server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, RAG 질의·문서 업로드의 멱등 재제출(SPEC-022), 업로드 상세 에러 노출(SPEC-004), SSE 릴레이 안정화(SPEC-125), Kafka 컨슈머 복원력(SPEC-126), LLM 폴백 안전성(SPEC-127)을 순차적으로 다듬어 왔다. 이 개선은 그 비동기 파이프라인의 진입 관문인 게이트웨이 잡 발행 계층에서 장애 발생 시 1시간 멱등키 잠금·대용량 스테이징 메모리 누수·서버 장애 400 오분류를 해소하여, 사용자가 질문과 근거 문서 업로드를 실패 후에도 안심하고 재시도할 수 있게 한다.
현재 게이트웨이의 AI 잡 발행 경로에는 이미 배송된 기능의 성과를 직접 훼손하고 되돌릴 수 없는 장애 상태를 만드는 세 가지 결함이 있다.
첫째, `public-server/apps/gateway/src/ai/job/job.controller.ts:40-67` (`JobController.createAskJob`)는 `public-server/apps/gateway/src/ai/job/job-store.service.ts:37-75` (`JobStoreService.createJob`)를 먼저 호출해 Redis에 1시간 TTL의 멱등 선점 키(`job:idem:{userId}:{idempotencyKey}`)와 잡 메타(`job:{jobId}`)를 저장한 뒤 `producer.publishAskRequested`로 Kafka에 발행한다. 만약 Kafka 브로커 일시 장애로 발행이 실패하면 Redis에 기록된 잡 메타와 멱등키를 롤백하지 않고 그대로 남긴다. 그 결과 프론트엔드(`public-front/src/api/ai.ts:555-561`, `askQuestionStream`)나 클라이언트가 동일한 `idempotencyKey`로 재시도할 때 `JobStoreService.createJob`이 `isNew: false`로 Kafka에 발행된 적 없는 죽은 `jobId`를 1시간 동안 계속 반환하여, 사용자가 SSE 유휴 타임아웃(SPEC-125)만 반복 겪으며 재시도조차 불가능한 잠금 상태에 갇힌다. 또한 `JobStoreService.createJob` 내부에서도 `redis.set(..., 'NX')` 선점 직후 `hset` 또는 `expire`가 실패하면 선점 키가 정리되지 않는다.
둘째, `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.ts:70-90` (`KnowledgeJobController.createIngestJob`)는 `jobStore.createJob` -> `fileStaging.stage` -> `producer.publishKnowledgeIngestRequested` 순서로 실행하지만 롤백 처리가 없다. `public-server/apps/gateway/src/ai/knowledge/knowledge-file-staging.service.ts:15-19` (`KnowledgeFileStagingService.stage`)는 최대 50MB 원본 파일을 base64(약 67MB)로 Redis 키 `ai:job:{jobId}:file`에 1시간 동안 적재한다. 스테이징 실패 시 `job:{jobId}`가 고아로 남고, Kafka 발행 실패 시에는 Python 워커가 소비하지 못해 대용량 스테이징 데이터와 잡 메타가 1시간 동안 Redis 메모리에 방치된다.
셋째, `public-server/apps/gateway/src/ai/knowledge/knowledge-upload-exception.filter.ts:11-52` (`KnowledgeUploadExceptionFilter.catch`)는 16-17줄에 기본값으로 `500 Internal Server Error`와 `'서버 오류가 발생했습니다.'`를 선언해 두고도, 41-44줄의 `else if (exception instanceof Error)` 분기에서 모든 일반 `Error`를 `400 Bad Request`와 `exception.message` 원문 그대로 치환한다. 이 때문에 Redis 연결 오류나 Kafka 브로커 장애 같은 서버 내부 오류가 400 클라이언트 오류로 오분류되며, 프론트엔드 `public-front/src/components/AiService.tsx:907-911` (`handleFileUpload`)가 `response.data.message`를 그대로 화면 에러 배너에 노출해 사용자가 업로드 파일 문제로 오해하고 내부 인프라 오류 원문이 외부로 유출된다.
## 요구사항
- [ ] `public-server/apps/gateway/src/ai/job/job-store.service.ts`의 `JobStoreService`에 잡 메타와 멱등키를 정리하는 `deleteJob(jobId: string, userId?: string, idempotencyKey?: string): Promise<void>` 메서드를 추가한다.
- [ ] `JobStoreService.deleteJob`은 `job:{jobId}` 키를 삭제(`del`)하며, `userId`와 `idempotencyKey`가 모두 비어 있지 않은 문자열로 전달된 경우 `job:idem:{userId}:{idempotencyKey}` 키의 현재 값을 `get`으로 확인하여 `jobId`와 일치할 때만 해당 멱등키를 삭제한다(다른 동시 요청이 새로 선점한 멱등키를 오삭제하지 않도록 보호). 이미 없거나 만료된 키에 호출해도 예외 없이 멱등하게 동작한다.
- [ ] `JobStoreService.createJob` 내부에서 `idempotencyKey`를 `SET ... NX`로 직접 선점(`claimed === 'OK'`)한 뒤 후속 `hset` 또는 `expire` 호출이 실패한 경우, 선점한 멱등키(값이 `meta.jobId`인 경우)와 반쪽 `job:{jobId}` 키를 정리한 뒤 원래 예외를 재전파한다.
- [ ] `public-server/apps/gateway/src/ai/job/job.controller.ts`의 `JobController.createAskJob`에서 신규 잡(`isNew === true`)의 `producer.publishAskRequested` 호출이 실패하면, `jobStore.deleteJob(job.jobId, userId, dto.idempotencyKey)`를 호출해 Redis 잡 메타와 멱등키를 롤백한 뒤 `ServiceUnavailableException('AI 질의 작업 발행에 실패했습니다. 잠시 후 다시 시도해 주세요.')` (HTTP 503)을 반환한다. 기존 잡 재반환(`isNew === false`) 경로는 변경하지 않는다.
- [ ] `public-server/apps/gateway/src/ai/knowledge/knowledge-file-staging.service.ts`의 `KnowledgeFileStagingService`에 스테이징된 파일 키(`ai:job:{jobId}:file`)를 삭제하는 `unstage(jobId: string): Promise<void>` 메서드를 추가한다.
- [ ] `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.ts`의 `KnowledgeJobController.createIngestJob`에서 `fileStaging.stage` 또는 `producer.publishKnowledgeIngestRequested`가 실패하면, 스테이징 파일(`fileStaging.unstage(job.jobId)`)과 잡 메타(`jobStore.deleteJob(job.jobId)`)를 롤백 정리한 뒤 `ServiceUnavailableException('문서 업로드 작업 등록에 실패했습니다. 잠시 후 다시 시도해 주세요.')` (HTTP 503)을 반환한다.
- [ ] `JobController.createAskJob`과 `KnowledgeJobController.createIngestJob`의 롤백 호출(`unstage`, `deleteJob`)은 각각 독립된 `try/catch`로 보호되어, 롤백 중 Redis 오류가 추가로 발생하더라도 경고 로그만 남기고 나머지 정리 작업과 HTTP 503 예외 응답을 방해하지 않아야 한다.
- [ ] `public-server/apps/gateway/src/ai/knowledge/knowledge-upload-exception.filter.ts`의 `KnowledgeUploadExceptionFilter.catch`에서 과도한 `else if (exception instanceof Error)` -> `400` 치환을 제거하고 오류 유형별로 명확히 분리한다:
  - Multer 파일 크기 초과(`LIMIT_FILE_SIZE` / `File too large` / `413`): 기존과 동일하게 HTTP 413 + `'파일 크기가 50MB 제한을 초과했습니다.'`를 반환한다.
  - `HttpException` 인스턴스(`BadRequestException`, `ServiceUnavailableException` 등): 기존과 동일하게 해당 HTTP 상태코드와 `message`를 반환한다.
  - 크기 초과 외 기타 Multer 클라이언트 업로드 오류(`exception?.name === 'MulterError'` 또는 `typeof exception?.code === 'string' && exception.code.startsWith('LIMIT_')`): HTTP 400 + `'파일 업로드 요청이 올바르지 않습니다.'`를 반환한다.
  - 그 외 모든 일반 `Error` 및 알 수 없는 예외(Redis/Kafka/런타임 장애, `null`/`undefined` 포함): HTTP 500 + `'서버 오류가 발생했습니다.'`를 반환하고 상세 원인은 서버 로그(`Logger.error`)에만 기록하며, 내부 예외 원문(`exception.message`)을 응답 본문에 노출하지 않는다.
- [ ] `job-store.service.spec.ts`, `job.controller.spec.ts`, `knowledge-job.controller.spec.ts`를 보강하고 `knowledge-file-staging.service.spec.ts`, `knowledge-upload-exception.filter.spec.ts` 단위 테스트를 신규 추가해 `pnpm test:gateway`로 모든 정상·롤백·부분 실패·오류 분류 경계 케이스를 검증한다.
## 비요구사항 (Out of scope)
- 프론트엔드(`public-front`)의 `askQuestionStream`, `handleFileUpload` 및 `AiService.tsx` UI 코드는 수정하지 않는다(기존 프론트 에러 추출 로직이 HTTP 503/500 응답의 `message` 필드를 그대로 사용자 배너에 표시하므로 게이트웨이 단독 수정으로 완전 호환된다).
- Python 백엔드(`public-python-server`)의 Kafka 컨슈머, `IngestDocumentUseCase`, 문서 인제스트 취소 기능 추가 및 Redis Streams 키 스키마는 변경하지 않는다.
- 게이트웨이 인증·권한 가드(`GatewayAuthGuard`, `AdminGuard`), 파일 크기 제한 상수(`MAX_FILE_SIZE_BYTES`), 허용 MIME 타입 목록(`ALLOWED_MIME_TYPES`)은 변경하지 않는다.
- Kafka 프로듀서 자체의 재시도 백오프 정책 변경이나 Outbox/데드레터 큐(DLQ) 아키텍처 도입은 이번 범위에 포함하지 않는다.
## 백엔드
- `public-server/apps/gateway/src/ai/job/job-store.service.ts`
  - `createJob(userId, type, idempotencyKey?)`: `claimed === 'OK'` 여부를 로컬 불리언(`claimedIdempotency`)으로 추적하고, `hset`/`expire` 실행을 `try/catch`로 감싸 실패 시 `deleteJob(meta.jobId, claimedIdempotency ? userId : undefined, claimedIdempotency ? idempotencyKey : undefined)`를 안전하게 시도한 뒤 원래 예외를 재전파한다.
  - `deleteJob(jobId: string, userId?: string, idempotencyKey?: string): Promise<void>`:
    - `await this.redis.del(this.jobKey(jobId));` 실행.
    - `userId`와 `idempotencyKey`가 모두 비어 있지 않으면 `const claimKey = this.idempotencyKey(userId, idempotencyKey);`의 현재 값을 `await this.redis.get(claimKey)`로 조회해 `current === jobId`일 때만 `await this.redis.del(claimKey)`를 호출한다.
- `public-server/apps/gateway/src/ai/job/job.controller.ts`
  - `Logger` 인스턴스를 추가한다.
  - `createAskJob`: `isNew === true`일 때 `this.producer.publishAskRequested(...)`를 `try/catch`로 감싼다.
  - `catch (err)`에서 상세 예외를 `this.logger.error(...)`로 기록하고, `try { await this.jobStore.deleteJob(job.jobId, userId, dto.idempotencyKey); } catch (rollbackErr) { this.logger.warn(...); }`로 보상 정리를 수행한 뒤 `throw new ServiceUnavailableException('AI 질의 작업 발행에 실패했습니다. 잠시 후 다시 시도해 주세요.');`를 발생시킨다.
- `public-server/apps/gateway/src/ai/knowledge/knowledge-file-staging.service.ts`
  - `async unstage(jobId: string): Promise<void>`: `await this.redis.del(this.fileKey(jobId));`를 호출한다.
- `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.ts`
  - `Logger` 인스턴스를 추가한다.
  - `createIngestJob`: `this.jobStore.createJob(userId, 'knowledge.ingest')` 이후 `this.fileStaging.stage(job.jobId, file.buffer)`와 `this.producer.publishKnowledgeIngestRequested(...)`를 `try/catch`로 감싼다.
  - `catch (err)`에서 상세 예외를 `this.logger.error(...)`로 기록하고, `fileStaging.unstage(job.jobId)`와 `jobStore.deleteJob(job.jobId)`를 각각 독립된 `try/catch`로 실행해 한쪽 정리 실패가 다른 쪽 정리를 막지 않도록 보장한 뒤 `throw new ServiceUnavailableException('문서 업로드 작업 등록에 실패했습니다. 잠시 후 다시 시도해 주세요.');`를 발생시킨다.
- `public-server/apps/gateway/src/ai/knowledge/knowledge-upload-exception.filter.ts`
  - `Logger` 인스턴스를 추가하고 `exception` 접근 시 널 안전 연산자(`exception?.code`, `exception?.name`, `exception?.message`)를 사용한다.
  - 분기 순서:
    - `isMulterLimitError` -> `413` / `'파일 크기가 50MB 제한을 초과했습니다.'`
    - `exception instanceof HttpException` -> `exception.getStatus()` / 기존 `resBody.message` 추출 로직 유지
    - `isOtherMulterError` (`exception?.name === 'MulterError'` 또는 `typeof exception?.code === 'string' && exception.code.startsWith('LIMIT_')`) -> `400` / `'파일 업로드 요청이 올바르지 않습니다.'`
    - 그 외 모든 예외 -> `this.logger.error(...)` 기록 후 기본값 `500` / `'서버 오류가 발생했습니다.'` 반환.
- 단위 테스트 (`pnpm test:gateway` 대상):
  - `public-server/apps/gateway/src/ai/job/job-store.service.spec.ts`: `deleteJob` 정상 삭제(잡 키 + 일치하는 멱등키), 멱등키 값이 다른 `jobId`인 경우 멱등키 보존, `idempotencyKey` 미지정 시 잡 키만 삭제, `createJob` 중 `hset` 실패 시 선점 멱등키 자동 롤백 검증.
  - `public-server/apps/gateway/src/ai/job/job.controller.spec.ts`: Kafka 발행 실패 시 `deleteJob(jobId, userId, idempotencyKey)` 호출 및 503 반환, 롤백 중 Redis 오류 발생 시에도 503 응답 보존, 동일 `idempotencyKey`로 실패 후 재시도 시 새 잡 발행 성공, `isNew=false` 경로 미변경 검증.
  - `public-server/apps/gateway/src/ai/knowledge/knowledge-file-staging.service.spec.ts`: `stage`, `unstage`, `onModuleDestroy` 검증.
  - `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.spec.ts`: `stage` 실패 시 `unstage`+`deleteJob` 롤백 및 503 반환, Kafka 발행 실패 시 `unstage`+`deleteJob` 롤백 및 503 반환, `unstage` 실패 시에도 `deleteJob` 실행 및 503 반환, `createJob` 자체의 Redis 장애 시 필터가 500 + `'서버 오류가 발생했습니다.'`를 반환하고 내부 예외 원문을 숨기는지 검증.
  - `public-server/apps/gateway/src/ai/knowledge/knowledge-upload-exception.filter.spec.ts`: `LIMIT_FILE_SIZE`(413), `BadRequestException`(400), `ServiceUnavailableException`(503), 기타 `MulterError` 예: `LIMIT_UNEXPECTED_FILE`(400), 일반 `Error` 예: `ECONNREFUSED`(500 + 원문 미노출), `null`/`undefined`/문자열 비객체 예외(500) 검증.
## 수용 기준 (Acceptance Criteria)
- Given 사용자가 `idempotencyKey: "idem-1"`로 `POST /ai/rag/jobs`를 호출해 새 잡이 생성되었을 때
  When `AiKafkaProducerService.publishAskRequested`가 예외를 던지면
  Then `JobStoreService.deleteJob(jobId, userId, "idem-1")`가 호출되어 `job:{jobId}`와 `job:idem:{userId}:idem-1`이 삭제되고 응답은 HTTP 503과 `"AI 질의 작업 발행에 실패했습니다. 잠시 후 다시 시도해 주세요."`를 반환하며, 이후 사용자가 같은 `"idem-1"`으로 재요청하면 죽은 잡에 막히지 않고 새 잡이 정상 생성된다.
- Given `JobController.createAskJob`에서 Kafka 발행이 실패하고 뒤이은 `jobStore.deleteJob` 롤백에서도 Redis 예외가 발생했을 때(경계 케이스)
  When 예외 처리가 완료되면
  Then 롤백 오류가 원래 장애 응답을 덮어쓰지 않고 HTTP 503과 `"AI 질의 작업 발행에 실패했습니다. 잠시 후 다시 시도해 주세요."`가 반환된다.
- Given `JobStoreService.deleteJob(jobIdA, userId, "idem-1")`이 호출되었으나 `job:idem:{userId}:idem-1`이 이미 다른 새 잡 `jobIdB`를 가리키고 있을 때(경계 케이스)
  When `deleteJob`이 실행되면
  Then `job:{jobIdA}`만 삭제되고 `job:idem:{userId}:idem-1`은 삭제되지 않고 유지된다.
- Given `JobStoreService.createJob`이 `idempotencyKey`로 `SET NX` 선점에 성공한 직후 `redis.hset`가 실패했을 때(경계 케이스)
  When 예외가 발생하면
  Then 선점된 `job:idem:{userId}:{idempotencyKey}`와 반쪽 `job:{jobId}` 키가 정리된 뒤 원래 Redis 예외가 전파된다.
- Given `POST /ai/knowledge/jobs`로 유효한 `.txt` 파일을 업로드해 잡 생성과 파일 스테이징이 완료되었을 때
  When `AiKafkaProducerService.publishKnowledgeIngestRequested`가 실패하면
  Then `KnowledgeFileStagingService.unstage(jobId)`와 `JobStoreService.deleteJob(jobId)`가 모두 호출되어 스테이징 파일과 잡 메타가 즉시 제거되고 HTTP 503과 `"문서 업로드 작업 등록에 실패했습니다. 잠시 후 다시 시도해 주세요."`를 반환한다.
- Given `POST /ai/knowledge/jobs`에서 `fileStaging.stage`가 실패하거나 롤백 중 `unstage`가 실패했을 때(경계 케이스)
  When 보상 정리가 수행되면
  Then 한쪽 정리 실패와 무관하게 `jobStore.deleteJob(jobId)`가 반드시 실행되고 HTTP 503 응답이 반환된다.
- Given `POST /ai/knowledge/jobs` 처리 중 `jobStore.createJob` 등에서 일반 런타임/Redis `Error("connect ECONNREFUSED 127.0.0.1:6379")`가 발생했을 때
  When `KnowledgeUploadExceptionFilter`가 응답을 작성하면
  Then HTTP 400이 아닌 HTTP 500과 `"서버 오류가 발생했습니다."`를 반환하며, 응답 본문에 `"ECONNREFUSED"`나 내부 주소 문자열이 포함되지 않는다.
- Given `KnowledgeUploadExceptionFilter`에 `LIMIT_UNEXPECTED_FILE` 코드의 `MulterError`가 전달되거나 `null`/`undefined` 같은 비객체 예외가 전달되었을 때(경계 케이스)
  When 필터가 예외를 처리하면
  Then `MulterError`는 HTTP 400과 `"파일 업로드 요청이 올바르지 않습니다."`를 반환하고, 비객체 예외는 `TypeError` 없이 HTTP 500과 `"서버 오류가 발생했습니다."`를 반환한다.
## 참고
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/job/job.controller.ts:40-67` (`JobController.createAskJob`)
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/job/job-store.service.ts:37-75` (`JobStoreService.createJob`)
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.ts:70-90` (`KnowledgeJobController.createIngestJob`)
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/knowledge/knowledge-file-staging.service.ts:15-19` (`KnowledgeFileStagingService.stage`)
- 고쳐야 할 자리: `public-server/apps/gateway/src/ai/knowledge/knowledge-upload-exception.filter.ts:11-52` (`KnowledgeUploadExceptionFilter.catch`)
- 관련 기존 구현(프론트 멱등키 전송 및 업로드 에러 표시): `public-front/src/api/ai.ts:555-561` (`askQuestionStream`), `public-front/src/components/AiService.tsx:907-911` (`handleFileUpload`)
- 관련 기존 테스트 및 설정: `public-server/apps/gateway/src/ai/job/job.controller.spec.ts:68-109`, `public-server/apps/gateway/src/ai/job/job-store.service.spec.ts:25-75`, `public-server/apps/gateway/src/ai/knowledge/knowledge-job.controller.spec.ts:63-110`, `public-server/apps/gateway/jest-unit.json:5-7`
