---
id: SPEC-137
title: RAG 질의 비스트리밍 구간 조기 취소 감지·스트림 정리 및 done 이벤트 isCancelled 전달
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 답변 생성 중단(SPEC-015), 중단 시 인라인 미완성 상태 보존(SPEC-074), 세션 복원 시 `isCancelled` 영속화(SPEC-085), 세션 전환 시 자동 취소 연동(SPEC-103)을 순차적으로 배송해 왔다. 이 개선은 사용자가 중단 버튼을 누르거나 대화를 전환했을 때 검색·질문 재작성·비평·에이전틱 다음 회차·긴 한 줄 버퍼링 구간에서 취소가 무시되어 불필요한 LLM 호출과 캐시 오염이 발생하는 결함을 바로잡고, 완료(`done`) 이벤트에 취소 여부를 정확히 실어 이미 배송된 답변 중단 경험의 신뢰성을 지킨다.
현재 취소 요청 입구인 게이트웨이 `public-server/apps/gateway/src/ai/job/job.controller.ts:90-113` (`JobController.cancelJob`)는 Redis에 `job:{jobId}:cancelled` 플래그를 기록하고, Python 질의 컨슈머 입구인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:94-318` (`AskRequestedConsumer._process`)가 이를 소비해 답변 생성을 중단한다. 그러나 현재 구현에는 네 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:204-210` (`AskRequestedConsumer._process`)는 `async for chunk in stream:` 루프 내부에서만 `job:{jobId}:cancelled`를 확인한다. 정작 `public-python-server/src/ai_service/rag/application/ask_command.py:9-19` (`AskCommand`)와 `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py:11-23` (`AgenticAskCommand`)에는 취소 확인 콜백이 없고, `public-python-server/src/ai_service/rag/application/ask_use_case.py:84-200` (`AskUseCase.execute`)와 `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:70-296` (`AgenticAskUseCase.execute`)도 취소 상태를 전혀 검사하지 않는다. 그 결과 사용자가 질문 재작성(`ask_use_case.py:97`, `agentic_ask_use_case.py:87`), 하이브리드 검색·리랭킹(`ask_use_case.py:104`, `agentic_ask_use_case.py:117`), 비평 생성(`ask_use_case.py:193`, `agentic_ask_use_case.py:241`), 에이전틱 다회차 전환(`agentic_ask_use_case.py:282-296`) 구간이나 Kafka 대기 직후 취소하더라도, 컨슈머가 다음 청크를 받을 때까지 검색·임베딩·LLM 생성·비평 호출이 그대로 이어진다.
둘째, `public-python-server/src/ai_service/rag/application/stream_filter.py:23-44` (`filter_token_stream`)는 줄바꿈(`\n`)이 올 때까지 토큰을 내부 버퍼에 모아 두므로, `ask_use_case.py:180` (`AskUseCase.execute`)과 `agentic_ask_use_case.py:181-192` (`AgenticAskUseCase.execute`, `_stream_with_budget`)가 원시 LLM 스트림 단계에서 취소를 확인하지 않으면 한 문단 길이의 줄이 끝날 때까지 컨슈머 루프가 깨어나지 못한다. 특히 `ask_use_case.py:184-199` (`AskUseCase.execute`)는 스트림 도중 취소가 감지되더라도 방어 분기가 없으면 불완전한 부분 답변을 `llm_cache`/`semantic_cache`에 기록하거나 후속 `_critique_meta` LLM 호출을 실행할 위험이 있다.
셋째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:205-210` (`AskRequestedConsumer._process`)가 취소 감지 시 `break`로 루프를 빠져나갈 때 `stream.aclose()`를 호출하지 않아, 하위 비동기 제너레이터와 내부 LLM 스트림 리소스가 즉시 정리되지 않고 가비지 컬렉션 시점까지 남는다.
넷째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:249-289` (`AskRequestedConsumer._process`)는 MongoDB 세션 턴에는 `is_cancelled=was_cancelled`(`:258`)를 저장하지만, 직후 `public-python-server/src/ai_service/core/events.py:33-39` (`JobEventPublisher.publish_done`)로 발행하는 `done_data`에는 `"isCancelled": True`를 싣지 않는다. 프론트엔드 스트림 수신부(`public-front/src/api/ai.ts:593-608`, `askQuestionStream`)는 `done` 이벤트의 JSON 페이로드를 그대로 파싱하므로, 취소 완료 이벤트에 `isCancelled` 계약 필드를 내려주어야 정상 완료와 취소 종료를 프로토콜 수준에서 구분할 수 있다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py`에 `CancelCheckCallback = Callable[[], Awaitable[bool] | bool]` 타입 별칭을 정의하고, `AgenticAskCommand`와 `public-python-server/src/ai_service/rag/application/ask_command.py`의 `AskCommand`에 선택적 필드 `is_cancelled: CancelCheckCallback | None = None`을 추가한다(기본값 `None`으로 기존 호출과 100% 호환 유지).
- [ ] `AskUseCase` (`public-python-server/src/ai_service/rag/application/ask_use_case.py`)와 `AgenticAskUseCase` (`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`)에 동기·비동기 콜백을 모두 지원하고 콜백 내부 예외를 `logger.warning(..., exc_info=True)`로 격리해 `False`로 안전하게 처리하는 취소 확인 헬퍼(`_check_cancelled`)를 추가한다(`callback is None`이면 즉시 `False` 반환).
- [ ] `AskUseCase.execute`에서 다음 비스트리밍·스트리밍 경계마다 `_check_cancelled(command.is_cancelled)`를 검사해 `True`이면 즉시 `return`한다:
  - 진입 직후(세션 이력 조회 및 `query_rewriter.rewrite` 호출 전)
  - 질문 재작성 직후(`hybrid_search.execute` 호출 전)
  - 하이브리드 검색 직후(`__SOURCES` 방출·프롬프트 조회·캐시 조회·`llm_gateway.stream` 호출 전)
  - `llm_cache` 히트 및 `semantic_cache` 히트 응답 직후(`_critique_meta` 호출 전)
  - `self._llm_gateway.stream(gateway_command)` 원시 토큰 소비 루프 내부(줄바꿈 `\n` 버퍼링 이전 토큰 단위 취소 감지 및 `raw_stream.aclose()` 정리)와 `filter_token_stream` 수신 루프 내부
  - 토큰 스트리밍 완료 직후(`llm_cache.set_with_ttl`, `semantic_cache.store`, `_critique_meta` 호출 전 — 취소 시 부분 답변을 캐시에 저장하지 않고 비평 LLM을 호출하지 않음)
- [ ] `AgenticAskUseCase.execute`에서 다음 비스트리밍·스트리밍 경계마다 `_check_cancelled(command.is_cancelled)`를 검사해 `True`이면 즉시 `return`한다:
  - 진입 직후(세션 이력 조회 및 `query_rewriter.rewrite` 호출 전)
  - 각 반복 회차 시작 시점(`searching` 진행 이벤트 발행 및 `hybrid_search.execute` 호출 전)
  - 하이브리드 검색 직후(`generating` 진행 이벤트 발행·`_build_messages`·`llm_gateway.stream` 호출 전)
  - `_stream_with_budget` 원시 토큰 소비 루프 내부(줄바꿈 `\n` 버퍼링 이전 토큰 단위 취소 감지 및 `raw_stream.aclose()` 정리)와 `filter_token_stream` 수신 루프 내부
  - 토큰 스트리밍 완료 직후(예산 초과 판정 `__CONFIDENCE` 방출 및 `critiquing` 진행 이벤트·`_critique_generator.generate` 호출 전 — 취소된 작업을 예산 초과로 오판정하거나 비평 LLM을 호출하지 않음)
  - 비평 완료 직후(`_query_refiner.refine` 및 `refining` 진행 이벤트·다음 회차 진입 전)
- [ ] `AskRequestedConsumer._process` (`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`)에 현재 잡의 취소 여부를 확인하고 한 번 `True`가 되면 `was_cancelled = True`를 유지해 Redis를 중복 조회하지 않는 `check_cancelled()` 비동기 헬퍼를 정의한다(Redis 조회 중 예외 발생 시 `logger.warning(..., exc_info=True)` 후 `False` 반환으로 정상 질의 보호).
- [ ] `AskRequestedConsumer._process`가 `AgenticAskCommand`와 `AskCommand` 생성 시 `is_cancelled=check_cancelled`를 전달하고, `async for chunk in stream:` 루프에서도 `await check_cancelled()`를 사용해 취소 감지 시 `break`한다.
- [ ] `AskRequestedConsumer._process`는 `async for chunk in stream:` 루프를 `try ... finally`로 감싸, 조기 중단(`break`)이나 예외 발생 시 `stream`에 `aclose` 메서드가 존재하면 `await stream.aclose()`를 반드시 호출해 하위 제너레이터를 정리한다.
- [ ] `AskRequestedConsumer._process`에서 `was_cancelled`가 `True`일 때 `publish_done`에 전달하는 `done_data`에 `"isCancelled": True`를 포함한다(`done_data`가 `None`이면 `{"isCancelled": True}`로 생성). 정상 완료(`was_cancelled`가 `False`) 시에는 기존 `done_data` 구조와 동일하게 `isCancelled` 키를 추가하지 않는다.
- [ ] 기존 취소 관련 단위 테스트(`test_ask_requested_consumer.py`의 `side_effect=[None, b"1", b"1"]` 기반 모의 스트림 테스트 4건 포함)의 하위 호환성을 유지하면서, 비스트리밍 구간 조기 취소, 원시 토큰 단위(개행 전) 취소, 취소 시 캐시 미저장·비평 생략·다음 회차 차단, `stream.aclose()` 호출, `done` 이벤트 `isCancelled: true` 전달, 콜백 예외 격리를 검증하는 단위 테스트를 추가·보강한다.
## 비요구사항 (Out of scope)
- `public-front`와 `public-server` 저장소는 수정하지 않는다(현재 `public-front`에는 `SPEC-119`, `public-server`에는 `SPEC-128` 미커밋 작업이 남아 있어 충돌을 피한다. 게이트웨이 `JobStreamController`의 취소 `done` 페이로드 보강 및 프론트 `AskDoneMeta.isCancelled` 타입 반영은 후속 작업으로 분리한다).
- `IngestRequestedConsumer` 및 `IngestDocumentUseCase`의 지식베이스 문서 적재 취소 기능은 이번 범위에 포함하지 않는다.
- `HybridSearchUseCase.execute` 내부의 개별 Qdrant·임베딩·리랭커 코루틴 취소(`asyncio.Task.cancel`)나 `LlmGatewayService.stream`의 비용·토큰 집계 로직 변경은 포함하지 않는다.
- `AskRequestedConsumer._consume_loop`/`_handle_record`의 손상 메시지 격리·예외 메시지 정제·RAGAS 비동기 분리(SPEC-126)와 비평 폴백·중복 정제 쿼리 차단(SPEC-135)은 건드리지 않는다.
- Redis 취소 키 계약(`job:{jobId}:cancelled`), 세션 영속화 스키마(`isCancelled`), `filter_token_stream`의 줄 필터링 정규식 자체는 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py`
  - `CancelCheckCallback = Callable[[], Awaitable[bool] | bool]` 타입 별칭 추가.
  - `AgenticAskCommand`에 `is_cancelled: CancelCheckCallback | None = None` 선택적 필드 추가.
- `public-python-server/src/ai_service/rag/application/ask_command.py`
  - `CancelCheckCallback`을 import하고 `AskCommand`에 `is_cancelled: CancelCheckCallback | None = None` 선택적 필드 추가.
- `public-python-server/src/ai_service/rag/application/ask_use_case.py`
  - `@staticmethod async def _check_cancelled(callback: CancelCheckCallback | None) -> bool`: `callback is None`이면 `False`, 호출 결과가 awaitable이면 `await`, 예외 시 `logger.warning(..., exc_info=True)` 후 `False` 반환.
  - `AskUseCase.execute`: 진입 직후, 질문 재작성 직후, 하이브리드 검색 직후, 캐시 히트 후 `_critique_meta` 직전, 원시 LLM 스트림 소비 루프(`_stream_with_cancel`, `try ... finally`에서 `raw_stream.aclose()`), `filter_token_stream` 소비 루프 및 캐시 저장·`_critique_meta` 직전에 `_check_cancelled` 검사를 배치한다.
- `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`
  - `@staticmethod async def _check_cancelled(callback: CancelCheckCallback | None) -> bool` 추가.
  - `AgenticAskUseCase.execute`: 진입 직후, 각 반복 `searching` 직전, 하이브리드 검색 후 `generating` 직전, `_stream_with_budget` 원시 토큰 루프(`try ... finally`에서 `raw_stream.aclose()`), `filter_token_stream` 소비 루프, 예산 초과 판정·`critiquing` 직전, 비평 완료 후 `_query_refiner.refine` 직전에 `_check_cancelled` 검사를 배치한다.
- `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`
  - `AskRequestedConsumer._process`: `was_cancelled = False`와 `check_cancelled()` 클로저를 정의해 `AgenticAskCommand`·`AskCommand`의 `is_cancelled` 인자로 전달한다.
  - `async for chunk in stream:` 블록을 `try ... finally`로 감싸 `if hasattr(stream, "aclose"): await stream.aclose()`를 보장한다.
  - 루프 내부에서 `if await check_cancelled(): logger.info(...); break`를 수행한다.
  - `publish_done` 직전 `if was_cancelled:`이면 `done_data = {} if done_data is None else done_data`, `done_data["isCancelled"] = True`를 설정한다.
- 단위 테스트
  - `public-python-server/tests/unit/rag/test_ask_use_case.py`: 진입 시 취소(검색·재작성·LLM 미호출), 검색 직후 취소(LLM 미호출), 개행 없는 원시 토큰 스트림 도중 취소(캐시 미저장·비평 미호출·`raw_stream.aclose()` 호출), 캐시 히트 직후 비평 전 취소, `is_cancelled` 콜백 예외 시 정상 진행 검증.
  - `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py`: 1회차 검색 전 취소, 1회차 검색 후 생성 전 취소, 원시 토큰 스트림 도중 취소(`isBudgetExhausted` 미발행·비평 미호출), 1회차 비평 완료 후 2회차 진입 전 취소(`query_refiner.refine` 및 2회차 검색 미호출), `is_cancelled` 콜백 예외 격리 검증.
  - `public-python-server/tests/unit/rag/test_ask_requested_consumer.py`: 기존 취소 테스트 4건 통과 유지 + `done` 이벤트에 `isCancelled: True` 포함(정상 완료 시 미포함), `AskCommand`/`AgenticAskCommand`에 `is_cancelled` 콜백 전달 및 비스트리밍 단계 조기 취소 시 `was_cancelled=True` 영속화·RAGAS 미실행, `stream.aclose()` 호출, 취소 조회 Redis 예외 시 정상 진행 검증.
## 수용 기준 (Acceptance Criteria)
- Given `AskUseCase.execute`가 `is_cancelled` 콜백이 처음부터 `True`를 반환하는 상태로 호출되었을 때(경계 케이스)
  When `AskUseCase.execute`가 실행되면
  Then `session_repo.find_by_id`, `query_rewriter.rewrite`, `hybrid_search.execute`, `llm_gateway.stream`, `critique_generator.generate`가 모두 0회 호출되고 스트림은 토큰이나 `__SOURCES`를 방출하지 않고 즉시 종료된다.
- Given `AskUseCase.execute`에서 하이브리드 검색 완료 직후(또는 LLM 스트림 개행 `\n` 도착 전 2번째 원시 토큰 시점) `is_cancelled` 콜백이 `True`로 전환되었을 때
  When `AskUseCase.execute`가 중단되면
  Then 원시 LLM 스트림의 `aclose()`가 호출되고, `llm_cache.set_with_ttl`, `semantic_cache.store`, `critique_generator.generate`는 호출되지 않아 불완전한 부분 답변이 캐시에 저장되거나 비평 LLM이 낭비되지 않는다.
- Given `AgenticAskUseCase.execute`에서 1회차 답변 생성과 비평(`confidence=0.4 < threshold`)이 끝난 직후 `is_cancelled` 콜백이 `True`로 전환되었을 때
  When `AgenticAskUseCase.execute`가 다음 단계로 진행하려 하면
  Then `query_refiner.refine`과 2회차 `hybrid_search.execute`, 2회차 `llm_gateway.stream`이 호출되지 않고 `refining` 진행 이벤트 없이 즉시 종료된다.
- Given `AgenticAskUseCase.execute`의 원시 토큰 스트리밍 도중 `is_cancelled`가 `True`로 전환되었을 때(경계 케이스)
  When `AgenticAskUseCase.execute`가 중단되면
  Then `isBudgetExhausted: true`를 담은 `__CONFIDENCE` 이벤트나 `critiquing` 진행 이벤트가 발행되지 않고 `_critique_generator.generate`도 호출되지 않는다.
- Given `AskRequestedConsumer._process`에서 실제 비스트리밍 구간(예: 검색 완료 직후)에 `command.is_cancelled()`가 Redis에서 `job:{jobId}:cancelled` 플래그(`b"1"`)를 감지해 유스케이스가 토큰 0개로 조기 종료했을 때
  When `AskRequestedConsumer._process`가 마무리 단계를 실행하면
  Then 세션에는 `"답변 생성이 중단되었습니다."`와 `is_cancelled=True`가 영속화되고, `publish_done` 페이로드에 `{"isCancelled": True}`가 포함되며, `ragas_eval_service.evaluate`는 호출되지 않는다.
- Given `AskRequestedConsumer._process`에서 스트리밍 도중 두 번째 청크 시점에 취소가 감지되어 루프를 `break`할 때
  When `AskRequestedConsumer._process`가 종료되면
  Then `stream.aclose()`가 호출되고, 세션에는 중단 직전까지 수집된 텍스트와 `is_cancelled=True`가 저장되며, `publish_done` 이벤트의 `data` JSON에 `"isCancelled": true`가 포함된다.
- Given `AskRequestedConsumer._process`에서 취소 없이 정상적으로 답변 생성이 완료되었을 때(경계 케이스)
  When `publish_done`이 호출되면
  Then `done` 이벤트 페이로드에 `"isCancelled"` 키가 포함되지 않고 기존 완료 메타데이터 계약이 그대로 유지된다.
- Given `is_cancelled` 콜백 실행 중 `RuntimeError("redis connection reset")` 예외가 발생했을 때(경계 케이스)
  When `AskUseCase.execute`, `AgenticAskUseCase.execute`, 또는 `AskRequestedConsumer._process`가 취소 여부를 확인하면
  Then 예외가 전파되지 않고 `WARNING` 로그만 기록된 뒤 `False`로 처리되어 정상 RAG 답변 생성이 끝까지 완료된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:163-210, 249-289` (`AskRequestedConsumer._process`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_command.py:9-19` (`AskCommand`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py:7-23` (`AgenticAskCommand`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:84-200` (`AskUseCase.execute`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:70-296` (`AgenticAskUseCase.execute`)
- 관련 입구 컨트롤러: `public-server/apps/gateway/src/ai/job/job.controller.ts:90-113` (`JobController.cancelJob`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/core/events.py:33-39` (`JobEventPublisher.publish_done`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/rag/application/stream_filter.py:23-44` (`filter_token_stream`)
- 관련 클라이언트 소비부: `public-front/src/api/ai.ts:593-608` (`askQuestionStream`)
- 관련 기존 단위 테스트: `public-python-server/tests/unit/rag/test_ask_requested_consumer.py:453-685, 1008-1078`
