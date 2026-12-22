---
id: SPEC-140
title: 단순 RAG 응답·시맨틱 캐시 장애 Fail-Open 격리 및 시맨틱 인덱스 스키마·태그 이스케이프 보강
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 단순 RAG 비평·검증 배지(SPEC-108·112), 응답 캐시 격리·무효화(SPEC-120), 비스트리밍 구간 조기 취소(SPEC-137), 시맨틱 캐시 격리·무효화(SPEC-138)를 차례로 배송해 왔다. 이 개선은 보조 성능 계층인 Redis 캐시(`llm_cache`·`semantic_cache`)의 일시 장애나 구버전 시맨틱 인덱스 스키마 불일치가 정상 RAG 답변 생성·비평 메타데이터·세션 영속화 전체를 붕괴시키는 결함을 Fail-Open으로 격리하고 시맨틱 인덱스 검증·태그 이스케이프를 보강해, 이미 배송된 RAG 답변과 신뢰도 검증 흐름이 안정적으로 작동하게 한다.
현재 단순 RAG 질의 진입점인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:84-92` (`AskRequestedConsumer._handle_record`)와 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:203-260` (`AskRequestedConsumer._process`)는 `AskUseCase.execute`를 호출하고, 처리되지 않은 예외가 발생하면 즉시 `publish_error`로 오류 이벤트를 발행한 채 세션 저장과 `done` 이벤트를 건너뛴다. 또한 `public-python-server/src/ai_service/rag/rag_composition.py:122-141` (`build_rag_composition`)은 `RedisLlmCacheAdapter`를 채팅·Socket.IO와 같은 Redis DB 2에 연결하고 `RedisSemanticCacheAdapter`를 기본 활성 설정(`public-python-server/src/ai_service/core/config.py:63-66`, `Settings`의 `semantic_cache_enabled = True`)으로 조립한다.
SPEC-120과 SPEC-138은 문서 적재(`public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:179-195`, `IngestDocumentUseCase.execute`, `_invalidate_llm_cache`)와 문서 삭제 입구(`public-python-server/src/ai_service/knowledge/router.py:134-157`, `delete_document`)의 캐시 무효화를 독립 `try ... except`로 격리해 Redis 장애가 문서 관리를 깨지 않도록 했지만, 정작 모든 사용자가 매 질문마다 거치는 `AskUseCase`와 `RedisSemanticCacheAdapter`에는 네 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/rag/application/ask_use_case.py:151-188` (`AskUseCase.execute`)의 `self._llm_cache.get(cache_key)` (`:151`)와 `self._semantic_cache.find_similar(...)` (`:173-175`)에 예외 격리가 없다. Redis DB 2의 일시적 연결 끊김·타임아웃이나 RediSearch `FT.SEARCH` 응답 오류가 발생하면, 정상 동작 중인 Qdrant 검색과 LLM 게이트웨이를 호출조차 하지 못하고 질의 전체가 실패한다.
둘째, `public-python-server/src/ai_service/rag/application/ask_use_case.py:244-255` (`AskUseCase.execute`)의 `self._llm_cache.set_with_ttl(...)` (`:246`)과 `self._semantic_cache.store(...)` (`:247-254`)에도 예외 격리가 없다. 이 코드는 LLM 스트리밍 토큰이 사용자 화면에 이미 전부 전송된 직후, 그리고 비평 메타데이터(`__CONFIDENCE`, `:256-263`)·세션 저장·`done` 이벤트 발행 직전에 실행된다. 따라서 캐시 저장 중 Redis 예외가 나면 (1) 이미 완성된 답변 뒤에 `error` 이벤트가 발행돼 화면이 실패 상태로 덮이고, (2) `_critique_meta`가 생략돼 근거 검증 배지·신뢰도가 유실되며, (3) `llm_cache` 저장 실패 시 `semantic_cache` 저장까지 연쇄 중단되고 대화 턴도 MongoDB에 저장되지 않는다.
셋째, `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:42-67` (`RedisSemanticCacheAdapter.ensure_index`)는 `FT.CREATE sem_cache_idx`에서 `"Index already exists"` 예외가 발생하면 기존 인덱스의 스키마를 확인하지 않고 곧바로 `self._index_ready = True`로 설정한다. SPEC-138 이전 구버전이나 `tenant TAG` 필드가 없는 인덱스가 Redis에 남아 있으면, 기동 시 정상으로 오판정한 뒤 매 단순 질의의 `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:69-94` (`RedisSemanticCacheAdapter.find_similar`)가 `(@tenant:{...})=>[KNN 1 ...]` 실행마다 반복 실패한다. 아울러 `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:22-26` (`_TAG_ESCAPE_PATTERN`, `_escape_tag_value`)의 이스케이프 문자 목록에 `\`와 `/`가 빠져 있어, `tenant` 값에 슬래시(`/`)나 역슬래시(`\`)가 포함되면 RediSearch TAG 쿼리 구문 오류 또는 필터 오작동이 발생한다.
넷째, `public-python-server/src/ai_service/rag/application/ask_use_case.py:256-263` (`AskUseCase.execute`)의 비캐시 경로는 캐시 히트 경로(`:153-155`, `:177-179`)와 달리 Redis 캐시 저장 I/O 직후 `_critique_meta` 호출 전에 `self._check_cancelled(command.is_cancelled)` 검사가 빠져 있어, 캐시 저장 도중(또는 Redis 타임아웃 직후) 취소된 요청에 대해서도 불필요한 비평 LLM 호출을 실행한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase.execute`에서 `self._llm_cache.get(cache_key)` 호출을 `try ... except Exception`으로 격리한다. 예외 발생 시 `logger.warning(..., exc_info=True)`를 기록하고(사용자 질문·답변 원문은 로그에 남기지 않음) 캐시 미스(`None`)로 처리해 시맨틱 캐시 조회 또는 LLM 생성 경로로 정상 진행한다.
- [ ] `AskUseCase.execute`에서 `self._semantic_cache.find_similar(...)` 호출을 `try ... except Exception`으로 격리한다. 예외 발생 시 `logger.warning(..., exc_info=True)`를 기록하고 캐시 미스(`None`)로 처리해 LLM 생성 경로로 정상 진행한다.
- [ ] `AskUseCase.execute`에서 `self._llm_cache.set_with_ttl(...)`와 `self._semantic_cache.store(...)` 호출을 서로 독립된 `try ... except Exception`으로 각각 격리한다. 한쪽 또는 양쪽 캐시 저장이 실패해도 `logger.warning(..., exc_info=True)`만 남기고 예외를 전파하지 않으며, 한쪽 실패가 다른 쪽 캐시 저장 시도나 후속 `_critique_meta` (`__CONFIDENCE`) 방출을 막지 않아야 한다.
- [ ] 위 4개 캐시 격리 분기는 `Exception`만 포착하여 `asyncio.CancelledError`(`BaseException`)는 삼키지 않고 그대로 전파한다.
- [ ] `AskUseCase.execute`의 비캐시 경로(`:256-263`)에서 `if chunks:` 분기 안의 `yield await self._critique_meta(...)` 호출 직전에 `if await self._check_cancelled(command.is_cancelled): return` 취소 검사를 추가하여, 캐시 저장 직전·도중 취소된 요청이 비평 LLM을 호출하지 않고 즉시 종료되도록 한다(캐시 히트 경로 `:153-155`, `:177-179`와 동일 계약).
- [ ] `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`의 `_TAG_ESCAPE_PATTERN`에 `/`와 `\`를 포함시켜 `_escape_tag_value`가 단일 패스 정규식 치환으로 `/`를 `\/`, `\`를 `\\`로 안전하게 이스케이프하고 기존 특수문자 이스케이프 결과를 유지하도록 한다.
- [ ] `RedisSemanticCacheAdapter.ensure_index`에서 `FT.CREATE`가 `"Index already exists"` 예외를 반환할 때 `FT.INFO sem_cache_idx`로 기존 인덱스 스키마를 검증하는 헬퍼(예: `_has_compatible_schema`)를 호출한다.
  - 기존 인덱스의 `attributes`에 `tenant`(`TAG` 타입)와 `embedding`(`VECTOR` 타입) 필드가 모두 존재하면(RESP2 평면 리스트 및 RESP3 dict, `bytes`/`str`, 대소문자 무관 지원) `self._index_ready = True`로 설정한다.
  - `tenant` `TAG` 또는 `embedding` `VECTOR` 필드가 누락되었거나 타입이 불일치하거나 `FT.INFO` 조회가 실패하면, 기존 인덱스를 삭제(`FT.DROPINDEX`)하지 않고 `logger.warning`을 기록한 뒤 `self._index_ready = False`로 유지한다.
  - `"Index already exists"` 외의 `FT.CREATE` 예외(예: RediSearch 모듈 미지원)는 기존과 동일하게 재전파하고 `self._index_ready = False`를 유지한다.
- [ ] 단위 테스트를 추가·보강하여 (1) `AskUseCase`의 `llm_cache.get` 실패 시 시맨틱 캐시/LLM 폴백, (2) `semantic_cache.find_similar` 실패 시 LLM 폴백, (3) `llm_cache.set_with_ttl` 실패 시 `semantic_cache.store` 및 `_critique_meta` 정상 수행, (4) `semantic_cache.store` 및 양쪽 캐시 동시 실패 시 답변·`__CONFIDENCE` 정상 반환, (5) `asyncio.CancelledError` 비삼킴 전파, (6) 캐시 저장 중 취소 전환 시 `_critique_meta` 미호출, (7) `_escape_tag_value`의 `/`·`\` 및 복합 문자 이스케이프, (8) `ensure_index`의 정상 생성·호환 기존 인덱스(RESP2/RESP3)·`tenant` 누락 구 인덱스·`FT.INFO` 실패·RediSearch 미지원 예외 처리를 모두 검증한다.
## 비요구사항 (Out of scope)
- `public-front` 및 `public-server` 저장소는 수정하지 않는다(현재 로컬 워크스페이스에 `public-front` SPEC-119·`public-server` SPEC-128 미커밋 변경이 존재해 충돌을 피한다).
- `RedisSemanticCacheAdapter`에서 스키마 불일치 감지 시 기존 인덱스를 자동 삭제(`FT.DROPINDEX`)하거나 재생성하는 마이그레이션 로직은 추가하지 않는다(운영 데이터·인덱스 구조 변경 회피).
- `AskUseCase.execute`의 `_critique_meta` 마스킹 인자(`answer` vs `masked_answer`)는 SPEC-135 범위와 겹치므로 이번 작업에서 변경하지 않는다.
- `AskUseCase`의 정확 일치 캐시 키 규칙(SPEC-120), 시맨틱 캐시 스코프 계산 및 다중 턴 우회 규칙(SPEC-138), 캐시 히트 시 비평 실행 계약(SPEC-112), `docker-compose.yml`의 Redis 이미지 교체(`redis:alpine` -> `redis-stack-server`), `FallbackService`/`CircuitBreakerAdapter` 로직은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/rag/application/ask_use_case.py`
  - 캐시 호출 Fail-Open 격리 헬퍼 4개를 `AskUseCase` 내부 메서드로 분리해 가독성과 테스트 용이성을 높인다:
    - `async def _get_llm_cache(self, cache_key: str) -> str | None`: `self._llm_cache.get(cache_key)`를 `try ... except Exception`으로 감싸 예외 시 `logger.warning(..., exc_info=True)` 후 `None` 반환.
    - `async def _find_semantic_cache(self, query_embedding: list[float], semantic_scope: str) -> Any | None`: `self._semantic_cache.find_similar(query_embedding, self._semantic_threshold.get_value(), semantic_scope)`를 `try ... except Exception`으로 감싸 예외 시 `logger.warning(..., exc_info=True)` 후 `None` 반환.
    - `async def _set_llm_cache(self, cache_key: str, masked_answer: str) -> None`: `self._llm_cache.set_with_ttl(cache_key, masked_answer, self._cache_ttl)`를 `try ... except Exception`으로 감싸 예외 시 `logger.warning(..., exc_info=True)` 후 반환.
    - `async def _store_semantic_cache(self, query_embedding: list[float], question: str, masked_answer: str, semantic_scope: str) -> None`: `self._semantic_cache.store(query_embedding, question, masked_answer, self._semantic_cache_ttl, semantic_scope)`를 `try ... except Exception`으로 감싸 예외 시 `logger.warning(..., exc_info=True)` 후 반환.
  - `AskUseCase.execute`:
    - `:151`의 `self._llm_cache.get`, `:173-175`의 `self._semantic_cache.find_similar`, `:246`의 `self._llm_cache.set_with_ttl`, `:247-254`의 `self._semantic_cache.store`를 위 4개 Fail-Open 헬퍼로 교체한다.
    - `:256-263`의 `if chunks:` 블록 첫 줄에 `if await self._check_cancelled(command.is_cancelled): return`을 추가한다.
- `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`
  - `import logging` 및 `logger = logging.getLogger(__name__)` 추가.
  - `_TAG_ESCAPE_PATTERN = re.compile(r"[,.<>{}\[\]\"':;!@#$%^&*()\-+=~|/\\ ]")`로 `/`와 `\` 추가(단일 패스 치환으로 이중 이스케이프 방지).
  - `@staticmethod def _has_compatible_schema(info: object) -> bool`:
    - `FT.INFO` 응답이 `dict`이면 `"attributes"`/`b"attributes"` 키에서, 평면 `list`/`tuple`이면 짝수 인덱스에서 `"attributes"`/`b"attributes"` 항목을 추출한다.
    - 각 속성 항목(평면 key-value 리스트 또는 `dict`)에서 `identifier`/`attribute` 이름과 `type`을 문자열로 정규화해 `tenant` -> `TAG`, `embedding` -> `VECTOR`(대소문자 무시)가 모두 존재하는지 판정한다.
    - 예상치 못한 구조·빈 응답·None은 안전하게 `False`를 반환한다.
  - `RedisSemanticCacheAdapter.ensure_index`:
    - `FT.CREATE` 성공 시 `self._index_ready = True`.
    - `except Exception as e:`에서 `INDEX_ALREADY_EXISTS_MESSAGE not in str(e)`이면 `self._index_ready = False`를 유지한 채 `raise`.
    - `INDEX_ALREADY_EXISTS_MESSAGE in str(e)`이면 `try:` 안에서 `info = await cast(Any, self._redis).execute_command("FT.INFO", INDEX_NAME)`을 호출하고, `_has_compatible_schema(info)`가 `True`이면 `self._index_ready = True`, `False`이거나 `FT.INFO` 예외 발생 시 `logger.warning`을 남기고 `self._index_ready = False`를 유지한다.
- 단위 테스트
  - `public-python-server/tests/unit/rag/test_ask_use_case.py`:
    - `llm_cache.get`에서 `ConnectionError` 발생 시 WARNING 로그 기록 후 `semantic_cache.find_similar` -> LLM 스트리밍·`__CONFIDENCE` 정상 완료 검증(시맨틱 캐시 적중 폴백 케이스 포함).
    - `semantic_cache.find_similar`에서 `RuntimeError("WRONGTYPE / syntax error")` 발생 시 WARNING 로그 기록 후 LLM 스트리밍·`llm_cache.set_with_ttl`·`__CONFIDENCE` 정상 완료 검증.
    - `llm_cache.set_with_ttl` 실패 시에도 `semantic_cache.store`가 호출되고 `__CONFIDENCE`가 정상 방출됨을 검증.
    - `semantic_cache.store` 실패 및 양쪽 캐시 저장 동시 실패 시에도 스트리밍 답변과 `__CONFIDENCE`가 예외 없이 정상 반환됨을 검증.
    - `llm_cache.get`에서 `asyncio.CancelledError` 발생 시 삼키지 않고 그대로 전파됨을 검증.
    - `llm_cache.set_with_ttl` 실행 중 `is_cancelled`가 `True`로 전환되면 `_critique_meta`(`critique_generator.generate`)가 호출되지 않고 `__CONFIDENCE` 없이 종료됨을 검증.
  - `public-python-server/tests/unit/rag/test_redis_semantic_cache_adapter.py`:
    - `_escape_tag_value` 및 `find_similar`에 `/`, `\`, 공백, 하이픈, 빈 문자열(`""`) 입력 시 이스케이프 정확성 및 `FT.SEARCH` 쿼리 안전성 검증.
    - `ensure_index`: (1) `FT.CREATE` 정상 성공 시 `_index_ready is True`, (2) `"Index already exists"` + RESP2 평면 `FT.INFO`(`tenant: TAG`, `embedding: VECTOR`) -> `_index_ready is True`, (3) `"Index already exists"` + RESP3 dict `FT.INFO` -> `_index_ready is True`, (4) `"Index already exists"` + `tenant` 필드 누락 구 스키마 -> WARNING 로그 및 `_index_ready is False`(이후 `find_similar`가 `FT.SEARCH`를 호출하지 않고 `None` 반환), (5) `"Index already exists"` + `FT.INFO` 예외 -> WARNING 로그 및 `_index_ready is False`, (6) `"unknown command 'FT.CREATE'"` 등 타 예외 -> 예외 재전파 및 `_index_ready is False`.
## 수용 기준 (Acceptance Criteria)
- Given `AskUseCase.execute`가 `llm_cache.get` 호출 중 Redis `ConnectionError`를 만났을 때
  When 단순 RAG 질의가 실행되면
  Then 예외가 외부로 전파되지 않고 `WARNING` 로그를 기록한 뒤 시맨틱 캐시 조회 또는 LLM 게이트웨이 스트리밍으로 폴백하여 답변 토큰과 `__CONFIDENCE` 메타데이터를 정상 방출한다.
- Given `AskUseCase.execute`가 단일 턴 질의에서 `semantic_cache.find_similar` 호출 중 RediSearch `ResponseError`를 만났을 때
  When 단순 RAG 질의가 실행되면
  Then 예외가 외부로 전파되지 않고 `WARNING` 로그를 기록한 뒤 LLM 게이트웨이 스트리밍·`llm_cache.set_with_ttl`·`__CONFIDENCE` 방출을 정상 완료한다.
- Given `AskUseCase.execute`가 LLM 토큰 스트리밍을 완료한 뒤 `llm_cache.set_with_ttl`이 `TimeoutError`를 발생시켰을 때(경계 케이스)
  When 캐시 저장 및 비평 단계가 진행되면
  Then `WARNING` 로그만 남기고 예외를 전파하지 않으며, 이어서 `semantic_cache.store`와 `critique_generator.generate`가 정상 호출되어 `__CONFIDENCE`가 방출된다(`semantic_cache.store`까지 동시에 실패해도 스트리밍 답변과 `__CONFIDENCE`는 정상 완료된다).
- Given `AskUseCase.execute`의 `llm_cache.get` 실행 중 `asyncio.CancelledError`가 발생했을 때(경계 케이스)
  When 코루틴이 취소되면
  Then `CancelledError`가 Fail-Open으로 삼켜지지 않고 호출자에게 그대로 전파된다.
- Given `AskUseCase.execute`의 비캐시 경로에서 LLM 스트리밍이 끝난 뒤 캐시 저장 단계 도중 `command.is_cancelled`가 `True`로 전환되었을 때(경계 케이스)
  When 캐시 저장 직후 비평 진입 검사가 실행되면
  Then `critique_generator.generate`가 호출되지 않고 `__CONFIDENCE`를 방출하지 않은 채 스트림이 종료된다.
- Given `RedisSemanticCacheAdapter.ensure_index` 실행 시 `FT.CREATE`가 `"Index already exists"`를 반환하고, `FT.INFO sem_cache_idx` 응답에 `embedding`(`VECTOR`)만 있고 `tenant`(`TAG`) 필드가 없을 때(경계 케이스)
  When `ensure_index()`가 완료되면
  Then `FT.DROPINDEX`를 호출하지 않고 `WARNING` 로그를 기록한 뒤 `adapter._index_ready`가 `False`로 유지되며, 후속 `find_similar()` 호출은 `FT.SEARCH`를 실행하지 않고 `None`을 반환한다.
- Given `RedisSemanticCacheAdapter.ensure_index` 실행 시 `FT.CREATE`가 `"Index already exists"`를 반환하고, `FT.INFO sem_cache_idx` 응답(RESP2 평면 리스트 또는 RESP3 dict)에 `tenant`(`TAG`)와 `embedding`(`VECTOR`)이 모두 존재할 때
  When `ensure_index()`가 완료되면
  Then `adapter._index_ready`가 `True`로 설정되어 `find_similar()`와 `store()`가 정상 동작한다.
- Given `tenant` 스코프 값에 슬래시(`/`)와 역슬래시(`\`)가 포함된 문자열(예: `r"org/team\1_abcdef0123456789abcdef01"`)과 빈 문자열(`""`)이 주어졌을 때(경계 케이스)
  When `_escape_tag_value` 및 `RedisSemanticCacheAdapter.find_similar`가 호출되면
  Then `/`는 `\/`, `\`는 `\\`로 단일 패스 이스케이프되어 `FT.SEARCH` 태그 필터에 안전하게 전달되며, 빈 문자열은 `""`을 반환한다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:151-188, 244-263` (`AskUseCase.execute`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:22-26, 42-67` (`_TAG_ESCAPE_PATTERN`, `_escape_tag_value`, `RedisSemanticCacheAdapter.ensure_index`)
- 관련 진입점(Kafka 컨슈머): `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:84-92, 203-260` (`AskRequestedConsumer._handle_record`, `AskRequestedConsumer._process`)
- 관련 조립·설정: `public-python-server/src/ai_service/rag/rag_composition.py:122-141` (`build_rag_composition`), `public-python-server/src/ai_service/core/config.py:63-66` (`Settings`)
- 관련 기존 구현(캐시 무효화 오류 격리 패턴): `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:179-195` (`IngestDocumentUseCase.execute`, `_invalidate_llm_cache`), `public-python-server/src/ai_service/knowledge/router.py:134-157` (`delete_document`)
- 관련 조회 구현: `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:69-94` (`RedisSemanticCacheAdapter.find_similar`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_ask_use_case.py:1965-2025`, `public-python-server/tests/unit/rag/test_redis_semantic_cache_adapter.py:1-165`
