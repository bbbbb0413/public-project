---
id: SPEC-126
title: AI Kafka 컨슈머 손상 메시지 격리·예외 메시지 정제 및 RAGAS 평가 비동기 분리
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, RAG 질문 스트리밍과 문서 인제스트를 Kafka 비동기 잡과 Redis Streams SSE로 처리하고, 답변 오류 원인 노출(SPEC-091), RAGAS 품질 평가 자동 적재(SPEC-092), 게이트웨이 SSE 연결 분리·타임아웃(SPEC-125)을 차례로 구축해 왔다. 이 개선은 Python AI 서비스의 Kafka 컨슈머 입구(`AskRequestedConsumer`, `IngestRequestedConsumer`)에서 매 정상 질의를 지연시키는 RAGAS 동기 블로킹과 서비스 전체를 멈추게 하는 손상 메시지 미격리·내부 예외 원문 노출 결함을 바로잡아, 사용자가 안정적이고 일관된 답변·오류 경험을 신뢰할 수 있게 한다.
현재 Python AI 서비스의 두 Kafka 컨슈머에는 이미 배송된 RAG 질의응답·문서 인제스트·RAGAS 평가·상세 에러 표시의 성과를 직접 훼손하는 세 가지 결함이 존재한다.
첫째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:270-294` (`AskRequestedConsumer._process`)가 답변 완료(`publish_done`) 직후 같은 단일 소비 루프(`ask_requested_consumer.py:79-82`, `_consume_loop`) 안에서 `await composition.ragas_eval_service.evaluate(...)`를 동기적으로 대기한다. `public-python-server/src/ai_service/observability/service.py:71-92` (`RagasEvalService.evaluate`)는 `ragas_llm_eval_enabled` 활성화 시 외부 LLM(`gpt-4o-mini`) 호출과 MongoDB 적재를 수행하므로, 매 정상 답변이 끝날 때마다 다음 사용자의 질문이나 연속 후속 질문이 Kafka 큐에서 대기하며 응답 시작이 지연된다.
둘째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:79-93` (`AskRequestedConsumer._consume_loop`, `_handle_record`)과 `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:65-80` (`IngestRequestedConsumer._consume_loop`, `_handle_record`)에서 `raw_value.decode("utf-8")`, `json.loads(...)`, `from_payload(payload)`가 `try/except` 바깥에 놓여 있고 `_consume_loop`에도 레코드 단위 예외 경계가 없다. 손상된 JSON, 잘못된 UTF-8 바이트, `dict`가 아닌 페이로드, 필수 키(`jobId`/`userId`/`question` 또는 `jobId`/`fileName`/`mimeType`) 누락 메시지가 단 1건만 들어와도 백그라운드 소비 태스크(`self._task`)가 예외로 영구 종료되어, 프로세스를 수동 재시작하기 전까지 서비스 전체의 모든 RAG 질의응답 또는 문서 인제스트가 영구 중단된다. 또한 `except` 블록의 `publish_error` 호출이나 `ingest_requested_consumer.py:79-80`의 `finally` 블록 `self._redis.delete(...)`가 일시적 Redis 오류로 실패해도 동일하게 소비 루프가 영구 종료된다.
셋째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:90-92` (`AskRequestedConsumer._handle_record`)과 `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:76-78` (`IngestRequestedConsumer._handle_record`)가 `_process`에서 발생한 모든 예외에 대해 `str(exc)` 원문을 그대로 `publish_error`에 실어 발행한다. 프론트엔드(`public-front/src/api/ai.ts:177-191`, `609-613`, SPEC-091)는 SSE `error` 이벤트 본문을 그대로 채팅 에러 버블과 상단 에러 배너에 표시하므로, MongoDB·Redis·Qdrant 연결 오류, 외부 LLM SDK 내부 오류, 파이썬 내부 예외 문자열이 사용자 화면에 그대로 노출된다. 반면 `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:83-85` (`_process`, 스테이징 파일 누락)와 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:120-122` (`execute`, 프롬프트 인젝션 차단)처럼 의도된 도메인 `ValueError` 안내는 기존과 동일하게 사용자에게 명확히 전달되어야 한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`의 `AskRequestedConsumer._consume_loop`에 레코드 단위 `try/except` 경계를 추가하여, `asyncio.CancelledError`만 그대로 전파하고 그 외 예기치 못한 예외는 `logger.exception`으로 기록한 뒤 다음 Kafka 레코드 소비를 계속하도록 보장한다.
- [ ] `AskRequestedConsumer._handle_record`에서 `raw_value` 디코딩(`UTF-8`), `json.loads`, `dict` 타입 검증, `AskRequestedMessage.from_payload` 필수 필드(`jobId`, `userId`, `question` — 모두 비어 있지 않은 문자열) 검증을 `try/except` 안에서 안전하게 수행한다.
  - 파싱 실패로 유효한 `jobId`를 추출할 수 없는 손상 메시지는 `logger.warning`으로 기록하고 예외 없이 스킵한다.
  - `payload`가 `dict`이고 유효한 비어 있지 않은 문자열 `jobId`를 포함하지만 나머지 필수 필드가 누락되었거나 형식이 잘못된 경우, 해당 `jobId`로 안전한 에러 이벤트(`"요청 형식이 올바르지 않아 작업을 처리할 수 없습니다."`)를 발행하고 예외 없이 반환한다.
- [ ] `AskRequestedConsumer`에 예외를 사용자 친화적 안전 메시지로 변환하는 헬퍼(예: `_to_user_error_message(exc)`)를 추가하고 `_handle_record`의 `except Exception`에서 `str(exc)` 대신 변환된 메시지를 `publish_error`로 발행한다(상세 스택 트레이스는 `logger.exception`으로 서버 로그에만 기록):
  - `AllFallbacksFailedError` -> `"AI 모델 응답 생성에 실패했습니다. 잠시 후 다시 시도해 주세요."`
  - `TimeoutError` -> `"답변 생성 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."`
  - 그 외 예기치 못한 예외 -> `"답변 생성 중 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."`
- [ ] `AskRequestedConsumer._handle_record`의 `publish_error` 호출 자체도 안전 래퍼(`_safe_publish_error`)로 감싸 Redis 일시 장애 시 `logger.exception`만 남기고 소비 루프가 종료되지 않도록 한다.
- [ ] `AskRequestedConsumer`에 추적되는 백그라운드 태스크 집합(`self._background_tasks: set[asyncio.Task[None]]`)을 추가하고, `_process`에서 `publish_done` 이후 수행되는 `composition.ragas_eval_service.evaluate(...)` 호출을 `await` 블로킹 대신 `asyncio.create_task` 기반 백그라운드 태스크(`_schedule_ragas_eval`)로 분리하여 `_process`가 RAGAS 평가 완료를 기다리지 않고 즉시 반환되도록 한다.
  - 각 백그라운드 태스크는 완료 시 `done_callback`(`self._background_tasks.discard`)으로 자동 제거되어 메모리 누수가 없어야 한다.
  - 백그라운드 실행 중 발생하는 예외는 `logger.warning(..., exc_info=True)`로 격리하고 `asyncio.CancelledError`만 재전파한다.
  - 대기 중인 백그라운드 평가를 합류할 수 있는 `wait_background_tasks()` 메서드를 제공하고, `stop()` 호출 시 `_task`와 `_background_tasks`의 미완료 태스크를 모두 취소(`cancel`)하고 `asyncio.gather(..., return_exceptions=True)`로 정리한다.
- [ ] `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py`의 `IngestRequestedConsumer._consume_loop`에도 동일하게 `asyncio.CancelledError` 외 예외를 격리해 소비 루프가 유지되도록 한다.
- [ ] `IngestRequestedConsumer._handle_record`에서 `raw_value` 디코딩, `json.loads`, `dict` 타입 검증, `IngestRequestedMessage.from_payload` 필수 필드(`jobId`, `fileName`, `mimeType` — 모두 비어 있지 않은 문자열) 검증을 `try/except` 안에서 안전하게 수행한다.
  - 유효한 `jobId`가 없는 손상 메시지는 `logger.warning` 후 스킵한다.
  - 유효한 `jobId`가 있으나 나머지 필드가 잘못된 경우 해당 `jobId`로 `"요청 형식이 올바르지 않아 문서를 처리할 수 없습니다."` 에러 이벤트를 안전하게 발행하고 스테이징 파일 키(`ai:job:{jobId}:file`) 정리를 시도한다.
- [ ] `IngestRequestedConsumer`에 예외를 사용자 안전 메시지로 변환하는 헬퍼(예: `_to_user_error_message(exc)`)를 추가하고 `_handle_record`에서 `str(exc)` 대신 정제된 메시지를 발행한다:
  - `ValueError` 중 메시지가 `"업로드된 파일을 찾을 수 없습니다"` 또는 `"인제스트 차단:"`으로 시작하는 의도된 도메인 오류는 해당 안내 문구(단, `"업로드된 파일을 찾을 수 없습니다"`의 경우 기존 테스트와 호환되도록 유지)를 그대로 반환한다.
  - `UnicodeDecodeError` -> `"문서 텍스트 인코딩을 읽을 수 없습니다. UTF-8 형식의 파일인지 확인해 주세요."`
  - `TimeoutError` -> `"문서 처리 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."`
  - 그 외 예기치 못한 내부·인프라 예외 -> `"문서 인제스트 처리 중 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."`
- [ ] `IngestRequestedConsumer._handle_record`의 `publish_error`와 `finally` 블록의 `self._redis.delete(...)`를 각각 예외 격리 처리하여 Redis 일시 장애가 소비 루프를 종료시키지 않도록 하고, `stop()`에서 취소된 `self._task`를 안전하게 정리한다.
- [ ] 기존 테스트(`test_ask_requested_consumer.py`, `test_ask_requested_consumer_ragas.py`, `test_ingest_requested_consumer.py`)를 갱신·보강하여 손상 메시지 격리, 부분 누락 페이로드 에러 발행, 예외 메시지 정제, Redis 정리 실패 격리, RAGAS 비동기 비블로킹 실행 및 `stop()` 정리를 모두 검증한다.
## 비요구사항 (Out of scope)
- Kafka 데드레터 큐(DLQ) 토픽 신설, 수동 오프셋 커밋 전환, 워커 재시도 정책 도입은 이번 범위에 포함하지 않는다.
- `AskRequestedConsumer._resolve_session`의 세션 소유권 검증 로직(IDOR/인증 경계)이나 가드레일·PII 마스킹 규칙(`rag_validator`, `secret_pii_scanner`)은 변경하지 않는다.
- `RagasEvalService` 내부 평가 로직, MongoDB `ragas_evaluations` 스키마(`evalMode` 필드 추가 등), 어드민 `RagasEvalPanel` UI는 변경하지 않는다.
- 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다(기존 SSE `error`·`done` 계약과 100% 호환된다).
## 백엔드
- `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`
  - 상수 정의:
    - `INVALID_PAYLOAD_ERROR_MESSAGE = "요청 형식이 올바르지 않아 작업을 처리할 수 없습니다."`
    - `LLM_FALLBACK_FAILED_ERROR_MESSAGE = "AI 모델 응답 생성에 실패했습니다. 잠시 후 다시 시도해 주세요."`
    - `ASK_TIMEOUT_ERROR_MESSAGE = "답변 생성 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."`
    - `ASK_INTERNAL_ERROR_MESSAGE = "답변 생성 중 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."`
  - `AskRequestedMessage.from_payload`: `jobId`, `userId`, `question`이 비어 있지 않은 `str`인지 검증하고 위반 시 `ValueError`를 발생시킨다.
  - `AskRequestedConsumer.__init__`: `self._background_tasks: set[asyncio.Task[None]] = set()` 초기화.
  - `AskRequestedConsumer.stop`: `self._task` 및 `list(self._background_tasks)`를 모두 취소하고 `asyncio.gather(..., return_exceptions=True)`로 대기한 뒤 `self._consumer.stop()` 호출.
  - `AskRequestedConsumer.wait_background_tasks`: 현재 등록된 `self._background_tasks` 스냅샷이 모두 완료될 때까지 대기하는 헬퍼(테스트 및 정상 종료 검증용).
  - `AskRequestedConsumer._consume_loop`: 레코드마다 `try/except asyncio.CancelledError: raise` 및 `except Exception: logger.exception(...)`으로 루프 생존 보장.
  - `AskRequestedConsumer._handle_record`:
    - `raw_value` 디코딩·`json.loads`·`isinstance(payload, dict)` 검증을 `try/except`로 감싼다. 실패 시 `logger.warning` 기록 후 반환.
    - `job_id = payload.get("jobId")`가 유효한 비어 있지 않은 문자열인지 먼저 확인하고, `AskRequestedMessage.from_payload(payload)` 실패 시 `job_id`가 있으면 `_safe_publish_error(job_id, INVALID_PAYLOAD_ERROR_MESSAGE)`를 호출한 뒤 반환.
    - `await self._process(message)` 실패 시 `logger.exception`으로 원본 예외 기록 후 `_safe_publish_error(message.job_id, self._to_user_error_message(exc))` 호출.
  - `AskRequestedConsumer._process`: `publish_done` 호출 후 `not was_cancelled and collected and composition.ragas_eval_service is not None`이면 `self._schedule_ragas_eval(RagasEvalPayload(...))`만 호출하고 즉시 반환.
  - `AskRequestedConsumer._schedule_ragas_eval` / `_run_ragas_eval`: `asyncio.create_task` 생성, `self._background_tasks.add(task)` + `task.add_done_callback(self._background_tasks.discard)` 등록, 내부 `try/except Exception`으로 예외 로깅 및 격리.
  - `AskRequestedConsumer._safe_publish_error` / `_to_user_error_message`: `AllFallbacksFailedError`·`TimeoutError`·일반 예외 매핑 및 `publish_error` 호출 예외 격리.
- `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py`
  - 상수 정의:
    - `INVALID_INGEST_PAYLOAD_ERROR_MESSAGE = "요청 형식이 올바르지 않아 문서를 처리할 수 없습니다."`
    - `INGEST_DECODE_ERROR_MESSAGE = "문서 텍스트 인코딩을 읽을 수 없습니다. UTF-8 형식의 파일인지 확인해 주세요."`
    - `INGEST_TIMEOUT_ERROR_MESSAGE = "문서 처리 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요."`
    - `INGEST_INTERNAL_ERROR_MESSAGE = "문서 인제스트 처리 중 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."`
    - `_SAFE_VALUE_ERROR_PREFIXES = ("업로드된 파일을 찾을 수 없습니다", "인제스트 차단:")`
  - `IngestRequestedMessage.from_payload`: `jobId`, `fileName`, `mimeType`이 비어 있지 않은 `str`인지 검증하고 위반 시 `ValueError` 발생.
  - `IngestRequestedConsumer.stop`: `self._task` 취소 후 `contextlib.suppress(asyncio.CancelledError)`로 대기한 뒤 `self._consumer.stop()` 호출.
  - `IngestRequestedConsumer._consume_loop`: `asyncio.CancelledError`만 재전파하고 그 외 예외는 로깅 후 루프 유지.
  - `IngestRequestedConsumer._handle_record`:
    - `raw_value` 디코딩·`json.loads`·`dict` 검증을 `try/except`로 감싼다.
    - 유효한 `job_id`가 추출된 경우 `finally`에서 `_safe_delete_staged_file(job_id)`를 호출해 Redis 정리 실패가 루프를 깨지 않도록 한다.
    - `from_payload` 검증 실패 시 `job_id`가 있으면 `_safe_publish_error(job_id, INVALID_INGEST_PAYLOAD_ERROR_MESSAGE)` 호출 후 반환.
    - `_process` 실패 시 `logger.exception` 후 `_safe_publish_error(message.job_id, self._to_user_error_message(exc))` 호출.
- 단위 테스트
  - `public-python-server/tests/unit/rag/test_ask_requested_consumer.py`: 손상 JSON·잘못된 UTF-8·비-dict 페이로드·필수 필드 누락(`jobId` 유/무) 시 `_consume_loop` 지속 실행, `AllFallbacksFailedError`/`TimeoutError`/일반 `RuntimeError`(내부 연결 문자열 포함) 정제 문구 검증, `publish_error` Redis 실패 시 루프 생존 검증.
  - `public-python-server/tests/unit/rag/test_ask_requested_consumer_ragas.py`: 기존 테스트에 `await consumer.wait_background_tasks()` 반영 및 느린 `evaluate` 실행 중 `_process`가 즉시 완료되어 두 번째 질의를 블로킹 없이 처리하는지, `stop()` 시 미완료 RAGAS 백그라운드 태스크가 취소·정리되고 완료 후 `_background_tasks`가 비는지 검증.
  - `public-python-server/tests/unit/knowledge/test_ingest_requested_consumer.py`: 손상 JSON·필수 필드 누락 시 `_consume_loop` 생존, 도메인 `ValueError`("업로드된 파일을 찾을 수 없습니다", "인제스트 차단: ...") 보존 vs 내부 `RuntimeError`(DB URL 등) 정제 문구 치환, `UnicodeDecodeError`/`TimeoutError` 매핑, `redis.delete` 및 `publish_error` 실패 시 루프 생존 검증.
## 수용 기준 (Acceptance Criteria)
- Given `AskRequestedConsumer._consume_loop`가 실행 중이고 Kafka에서 잘못된 UTF-8 바이트 또는 손상된 JSON 레코드 뒤에 정상 RAG 질의 레코드가 순서대로 도착할 때(경계 케이스)
  When `_consume_loop`가 두 레코드를 순차 소비하면
  Then 첫 번째 손상 레코드는 경고 로그만 남기고 안전하게 스킵되며, 소비 루프가 종료되지 않고 두 번째 정상 RAG 질의 레코드의 토큰과 `done` 이벤트를 정상 발행한다.
- Given `AskRequestedConsumer._handle_record`에 `jobId`는 유효하지만 `question`이 누락되거나 빈 문자열인 페이로드가 전달될 때(경계 케이스)
  When `_handle_record`가 실행되면
  Then 예외를 외부로 던지지 않고 해당 `jobId` 스트림에 `"요청 형식이 올바르지 않아 작업을 처리할 수 없습니다."` 에러 이벤트를 발행한다.
- Given `AskRequestedConsumer._process` 실행 중 내부 인프라 예외(예: `RuntimeError("mongodb://secret@host:27017 connection refused")`), `AllFallbacksFailedError`, `TimeoutError`가 각각 발생할 때
  When `_handle_record`가 예외를 처리하면
  Then Redis Streams의 `error` 이벤트에는 내부 연결 문자열이나 스택 정보가 포함되지 않고 각각 정의된 안전한 한국어 오류 메시지만 발행된다.
- Given `RagasEvalService.evaluate`가 완료되지 않고 `asyncio.Event`에서 대기 중일 때
  When `AskRequestedConsumer._process`가 정상 RAG 답변을 완료하면
  Then `done` 이벤트 발행 직후 `_process`가 평가 완료를 기다리지 않고 즉시 반환되어 다음 RAG 질의 메시지를 블로킹 없이 처리할 수 있으며, 이후 이벤트가 해제되면 백그라운드 평가가 완료되고 `_background_tasks` 집합에서 자동 제거된다.
- Given `AskRequestedConsumer`에 실행 중인 RAGAS 백그라운드 태스크가 남아 있을 때(경계 케이스)
  When `await consumer.stop()`이 호출되면
  Then 미완료 백그라운드 태스크와 소비 루프 태스크가 모두 취소·정리되고 `_background_tasks`가 비워지며 예외 없이 종료된다.
- Given `IngestRequestedConsumer._consume_loop`에 손상된 JSON 레코드와 정상 문서 인제스트 레코드가 연달아 도착할 때(경계 케이스)
  When `_consume_loop`가 두 레코드를 소비하면
  Then 손상 레코드로 루프가 중단되지 않고 후속 정상 문서 인제스트가 완료되어 `done` 이벤트를 발행한다.
- Given `IngestRequestedConsumer._process`에서 내부 예외(예: `RuntimeError("qdrant internal 500 at http://qdrant:6333")`)가 발생하거나 스테이징 파일 누락(`ValueError("업로드된 파일을 찾을 수 없습니다: ...")`)·인제스트 차단(`ValueError("인제스트 차단: ...")`)이 발생할 때
  When `_handle_record`가 예외를 처리하면
  Then 내부 예외는 `"문서 인제스트 처리 중 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해 주세요."`로 치환되어 발행되고, 의도된 도메인 `ValueError` 안내 문구는 그대로 보존되어 발행된다.
- Given `IngestRequestedConsumer._handle_record`의 `publish_error` 또는 `finally` 블록 `redis.delete`가 Redis 연결 오류를 발생시킬 때(경계 케이스)
  When `_handle_record`가 종료되면
  Then 예외가 `_consume_loop`로 전파되지 않아 소비 루프가 계속 유지된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:40-49, 52-93, 270-294` (`AskRequestedMessage.from_payload`, `AskRequestedConsumer.__init__`, `stop`, `_consume_loop`, `_handle_record`, `_process`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:28-33, 58-88` (`IngestRequestedMessage.from_payload`, `IngestRequestedConsumer.stop`, `_consume_loop`, `_handle_record`, `_process`)
- 관련 기존 구현: `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py:11-15` (`AllFallbacksFailedError`)
- 관련 기존 구현: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:119-123` (`IngestDocumentUseCase.execute`)
- 관련 기존 구현: `public-python-server/src/ai_service/observability/service.py:71-92` (`RagasEvalService.evaluate`)
- 관련 기존 구현: `public-python-server/src/ai_service/main.py:53-75` (`lifespan`)
- 관련 기존 구현(프론트 에러 표시 경로): `public-front/src/api/ai.ts:177-191` (`subscribeIngestJob`), `public-front/src/api/ai.ts:609-613` (`askQuestionStream`)
- 기존 단위 테스트: `public-python-server/tests/unit/rag/test_ask_requested_consumer.py`, `public-python-server/tests/unit/rag/test_ask_requested_consumer_ragas.py`, `public-python-server/tests/unit/knowledge/test_ingest_requested_consumer.py`
