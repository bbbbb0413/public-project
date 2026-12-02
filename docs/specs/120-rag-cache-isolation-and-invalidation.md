---
id: SPEC-120
title: 단순 RAG 응답 캐시 키 격리(사용자·프롬프트·대화 맥락·청크 반영) 및 문서 변경·삭제 시 캐시 무효화 연동
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래 사용자가 답변과 근거를 스스로 검증할 수 있게 만드는 데 집중하고 있다. 이 개선은 바로 그 방향에 닿아, 타인의 커스텀 프롬프트 응답이나 다른 대화 맥락·삭제되거나 수정된 구버전 문서의 낡은 캐시 답변이 최신 출처와 어긋난 채 반환되는 신뢰성 결함을 바로잡는다.
현재 단순 RAG 질의 경로인 `public-python-server/src/ai_service/rag/application/ask_use_case.py:121-127` (`AskUseCase.execute`)는 Redis LLM 캐시를 조회할 때 `public-python-server/src/ai_service/rag/application/ask_use_case.py:186-190` (`AskUseCase._build_cache_key`)로 생성한 캐시 키를 사용한다. 그러나 이 캐시 키는 원문 질문(`command.question`)과 정렬된 문서 ID(`document_id`) 목록만 해시하고 있어 이미 배송된 여러 핵심 기능의 성과를 무력화하는 세 가지 결함이 발생한다.
첫째, 사용자·프롬프트·테넌트 격리가 빠져 있다. `public-python-server/src/ai_service/rag/application/ask_use_case.py:186-190` (`AskUseCase._build_cache_key`)는 `tenant`, `command.user_id`, 그리고 `public-python-server/src/ai_service/rag/application/ask_use_case.py:197-232` (`AskUseCase._build_rag_messages`)에서 조회하는 활성 시스템 프롬프트(개인 프롬프트 SPEC-026, 전역 프롬프트 SPEC-027·084)를 전혀 반영하지 않는다. 그 결과 사용자 A가 개인 프롬프트("영어로 3줄 요약" 등)를 활성화해 질문한 응답이 캐시되면, 기본 프롬프트를 쓰는 사용자 B가 같은 질문을 할 때 사용자 A의 응답이 그대로 반환된다. 사용자 본인이 프롬프트 슬롯을 전환하거나 관리자가 전역 프롬프트를 갱신해도 최대 1시간(`llm_cache_ttl_seconds = 3600`) 동안 이전 프롬프트 기반 응답이 계속 노출된다.
둘째, 다중 턴 대화 맥락과 재작성 검색어(SPEC-117)가 캐시 키에서 누락된다. `public-python-server/src/ai_service/rag/application/ask_use_case.py:84-93` (`AskUseCase.execute`)에서 후속 질문을 `search_question`으로 재작성하고도 `public-python-server/src/ai_service/rag/application/ask_use_case.py:121` (`AskUseCase.execute`)에서는 재작성 전 원문 `command.question`만 `_build_cache_key`에 넘기고 `conversation_history`도 포함하지 않는다. 따라서 "자세히 알려줘", "그 조건은?" 같은 짧은 후속 질문이 서로 다른 대화 맥락에서 같은 문서를 참조할 때, 전혀 다른 주제의 이전 캐시 답변이 그대로 반환된다.
셋째, 지식베이스 문서가 재색인되거나 삭제되어도 LLM 캐시가 무효화되지 않는다. `public-python-server/src/ai_service/rag/application/ask_use_case.py:187-189` (`AskUseCase._build_cache_key`)는 청크 인덱스나 청크 본문이 아닌 `document_id`만 해시하므로 SPEC-087·113으로 문서를 수정·재색인해도 `document_id`가 같으면 캐시 키가 동일하게 유지된다. 더구나 `public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py:17-18` (`RedisLlmCacheAdapter.invalidate`)는 구현만 되어 있을 뿐 `public-python-server/src/ai_service/knowledge/router.py:74-79` (`delete_document`)나 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:130-138` (`IngestDocumentUseCase.execute`) 어디에서도 호출되지 않는다. 이로 인해 문서가 수정·삭제된 뒤에도 최대 1시간 동안 낡은 캐시 답변이 새로 검색된 출처와 모순된 상태로 사용자에게 전달된다.
따라서 단순 RAG의 LLM 캐시 키에 테넌트·사용자·활성 프롬프트·재작성 검색어·대화 이력·검색 청크 내용을 반영해 캐시 오염을 원천 차단하고, 문서 인제스트(재색인 포함) 성공 및 문서 삭제 시점마다 LLM 응답 캐시를 안전하게 무효화해야 한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase.execute`에서 LLM 캐시 조회 전에 `self._get_active_prompt.execute(RAG_PROMPT_NAME, command.user_id)`로 활성 프롬프트 템플릿을 1회 조회하고, 이 템플릿을 캐시 키 생성과 `_build_rag_messages`에 재사용하여 중복 조회를 방지한다.
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase._build_cache_key`가 원문 질문(`command.question`)과 문서 ID뿐만 아니라 `tenant`, `user_id`, 재작성 검색어(`search_question`), 대화 이력(`conversation_history`), 활성 프롬프트 지문(`user_id`, `version`, `content`), 검색된 청크의 `(document_id, chunk_index, parent_text or text)` 정보를 모두 포함하여 결정적(deterministic)인 SHA-256 캐시 키(`llm:cache:<digest>`)를 생성하도록 확장한다.
- [ ] 동일 조건(동일 테넌트·사용자·활성 프롬프트·질문·재작성 검색어·대화 이력·검색 청크 내용)에서는 동일한 캐시 키가 생성되어 정상적으로 캐시 적중(hit)해야 하며, 위 요소 중 하나라도 다르면 서로 다른 캐시 키가 생성되어 캐시 오염이 발생하지 않아야 한다.
- [ ] `public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py`의 `RedisLlmCacheAdapter`에 `llm:cache:` 접두사를 가진 캐시 항목을 비블로킹 커서 방식(`scan_iter`)으로 탐색해 배치 삭제하고 삭제 건수를 반환하는 `async def invalidate_all(self, prefix: str = LLM_CACHE_KEY_PREFIX) -> int` 메서드를 추가한다. 기존 `get`, `set_with_ttl`, `invalidate` 시그니처와 동작은 그대로 유지한다.
- [ ] `public-python-server/src/ai_service/rag/rag_composition.py`의 `RagComposition` 데이터클래스에 `llm_cache` 필드를 노출하고, `public-python-server/src/ai_service/main.py`의 `lifespan`에서 이를 `build_knowledge_composition` 및 `app.state.llm_cache`로 연결한다.
- [ ] `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`의 `IngestDocumentUseCase`가 선택적 매개변수 `llm_cache: Any | None = None`을 수신하고, 신규 문서 인제스트 또는 재색인이 성공적으로 완료된 뒤(`self._document_repo.update(processed)` 이후) `await self._llm_cache.invalidate_all()`을 호출하도록 연동한다. 인제스트 실패 시에는 캐시를 무효화하지 않는다.
- [ ] `public-python-server/src/ai_service/knowledge/router.py`의 `delete_document` (`DELETE /knowledge/documents/{document_id}`)에서 벡터와 문서 레코드 삭제가 완료된 뒤 의존성(`LlmCacheDep`)으로 주입된 `llm_cache.invalidate_all()`을 호출하여 삭제된 문서 기반의 낡은 응답 캐시를 제거한다.
- [ ] `IngestDocumentUseCase.execute`와 `delete_document`에서 `llm_cache.invalidate_all()` 실행 중 Redis 오류가 발생하더라도 예외를 경고 로그(`logger.warning`)로 기록하고 격리하여 문서 인제스트·삭제 자체의 성공 응답을 깨뜨리지 않아야 한다.
- [ ] 캐시 키 격리(사용자·프롬프트·테넌트·대화 이력·재작성 검색어·청크 본문 변경), `RedisLlmCacheAdapter.invalidate_all` 동작 및 빈 캐시 경계, 문서 인제스트 성공/실패 및 문서 삭제 시 캐시 무효화 호출과 Redis 오류 격리를 검증하는 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- RediSearch HNSW 인덱스 스키마를 다루는 `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`의 시맨틱 캐시 구조·스키마 변경이나 시맨틱 캐시 무효화는 이번 범위에서 제외한다.
- `AskUseCase.execute`에서 캐시 적중 시 수행하는 `_critique_meta` 비평 호출 구조(SPEC-112에서 보장한 계약)나 응답 캐시 값 포맷(비평 결과 함께 캐싱 등)은 변경하지 않는다.
- `public-python-server/src/ai_service/rag/application/filter/rag_content_validator.py`의 프롬프트 인젝션 정제 규칙(`parent_text` 정제 포함)과 `secret_pii_scanner.py`의 마스킹 규칙은 보안 민감 영역이므로 건드리지 않는다.
- 캐시를 사용하지 않는 `AgenticAskUseCase` 경로, 하이브리드 검색·리랭커 알고리즘, 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다.
## 백엔드
`public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py`
- 모듈 상수 `LLM_CACHE_KEY_PREFIX = "llm:cache:"` 및 배치 크기 상수(예: `INVALIDATE_BATCH_SIZE = 100`)를 정의한다.
- `RedisLlmCacheAdapter.invalidate_all(self, prefix: str = LLM_CACHE_KEY_PREFIX) -> int`:
  - `self._redis.scan_iter(match=f"{prefix}*")`로 일치하는 키를 순회하며 배치 단위로 `await self._redis.delete(*batch)`를 호출한다. (`KEYS *` 명령은 사용하지 않는다.)
  - 일치하는 키가 없으면 `delete`를 호출하지 않고 `0`을 반환한다.

`public-python-server/src/ai_service/rag/application/ask_use_case.py`
- `AskUseCase.execute` (`ask_use_case.py:75-160`):
  - 하이브리드 검색 완료 후 캐시 조회 전에 `prompt_template = await self._get_active_prompt.execute(RAG_PROMPT_NAME, command.user_id)`를 1회 호출한다.
  - 활성 프롬프트의 지문 문자열(또는 정규화 튜플: `prompt_template.user_id or ""`, `prompt_template.version`, `prompt_template.content`)을 구성하여 `_build_cache_key`에 전달한다.
  - `_build_rag_messages` 호출 시 이미 조회한 `prompt_template`을 선택적 인자로 전달해 중복 DB 조회를 없앤다 (`prompt_template is None`인 직접 호출 경로는 기존처럼 `self._get_active_prompt.execute`로 폴백).
- `AskUseCase._build_cache_key` (`ask_use_case.py:186-190`):
  - 기존 2인자 호출 하위 호환성을 유지하면서 선택적 매개변수(`tenant: str = DEFAULT_TENANT`, `user_id: str | None = None`, `search_question: str | None = None`, `conversation_history: list[dict[str, str]] | None = None`, `prompt_fingerprint: str = ""`)를 추가한다.
  - 청크 목록은 `(c.metadata.document_id, c.metadata.chunk_index, c.metadata.parent_text or c.text)` 튜플을 정렬해 직렬화한다.
  - 모든 입력 요소를 `json.dumps(..., sort_keys=True, ensure_ascii=False)`로 정규화한 뒤 SHA-256 해시를 계산해 `f"{LLM_CACHE_KEY_PREFIX}{digest}"`를 반환한다.

`public-python-server/src/ai_service/rag/rag_composition.py` 및 `public-python-server/src/ai_service/main.py`
- `RagComposition` (`rag_composition.py:60-76`)에 `llm_cache: RedisLlmCacheAdapter | Any | None = None` 필드를 추가하고 `build_rag_composition` (`rag_composition.py:187-202`)에서 생성한 `llm_cache` 인스턴스를 담아 반환한다.
- `main.py`의 `lifespan` (`main.py:49-65`)에서 `app.state.llm_cache = rag_composition.llm_cache`를 등록하고 `build_knowledge_composition(settings, app.state.mongo_db, llm_cache=rag_composition.llm_cache)`로 전달한다.

`public-python-server/src/ai_service/knowledge/knowledge_composition.py`, `dependencies.py`, `application/ingest_document_use_case.py`, `router.py`
- `build_knowledge_composition` (`knowledge_composition.py:24-51`)과 `IngestDocumentUseCase.__init__` (`ingest_document_use_case.py:63-78`)에 선택적 인자 `llm_cache: Any | None = None`을 추가해 기존 테스트 호출과의 하위 호환성을 유지한다.
- `IngestDocumentUseCase.execute` (`ingest_document_use_case.py:137-138`)에서 `await self._document_repo.update(processed)` 성공 직후 `self._llm_cache`가 존재하면 `await self._llm_cache.invalidate_all()`을 호출한다. 캐시 무효화 예외는 `logger.warning` 후 무시한다.
- `knowledge/dependencies.py` (`dependencies.py:10-25`)에 `get_llm_cache(request: Request) -> Any | None` (`getattr(request.app.state, "llm_cache", None)`) 및 `LlmCacheDep`를 추가한다.
- `knowledge/router.py`의 `delete_document` (`router.py:74-79`)에서 `repo.remove(document_id)` 직후 `llm_cache`가 주입되어 있으면 `await llm_cache.invalidate_all()`을 호출하고, 실패 시 `logger.warning`으로 기록 후 204 응답을 정상 반환한다.
## 수용 기준 (Acceptance Criteria)
- Given 동일한 지식베이스 문서 청크와 동일한 질문("환불 정책 알려줘")이 주어졌을 때
  When 사용자 A(개인 프롬프트 활성화)가 질문한 뒤 사용자 B(기본 전역 프롬프트)가 같은 질문을 실행하면
  Then 두 요청은 서로 다른 캐시 키를 생성하여 사용자 A의 캐시 응답이 사용자 B에게 반환되지 않는다.
- Given 동일 사용자가 개인 프롬프트 v1을 활성화한 상태에서 질문해 응답이 캐시되었을 때
  When 해당 사용자가 개인 프롬프트 v2로 전환하거나 프롬프트 본문을 변경한 뒤 같은 질문을 다시 실행하면
  Then 프롬프트 지문이 달라져 캐시 미스가 발생하고 새 프롬프트 기준으로 LLM 응답을 생성한다.
- Given 다중 턴 대화에서 서로 다른 이전 대화 이력 또는 서로 다른 재작성 검색어(`search_question`)를 가진 두 요청이 동일한 후속 질문("자세히 알려줘")과 동일 문서 ID를 참조할 때
  When `AskUseCase.execute`가 캐시 키를 계산하면
  Then 두 요청의 캐시 키가 서로 다르게 생성되어 이전 대화 맥락의 캐시 응답이 오염 반환되지 않는다.
- Given 동일 `document_id`와 동일 `chunk_index`를 가진 문서가 재색인되어 청크 본문(`text` 또는 `parent_text`)이 갱신되었을 때
  When 동일한 질문을 다시 실행하면
  Then 청크 본문 해시 변경으로 인해 구버전 캐시 키와 다른 키가 생성되어 최신 문서 내용 기반의 응답을 생성한다.
- Given `IngestDocumentUseCase.execute`에 `llm_cache`가 주입되어 있고 문서 인제스트(또는 재색인)가 정상 완료될 때
  When 문서 상태가 `processed`로 저장되면
  Then `llm_cache.invalidate_all()`이 1회 호출된다. 반대로 인제스트 도중 예외가 발생해 실패한 경우(경계 케이스)에는 `llm_cache.invalidate_all()`이 호출되지 않는다.
- Given `DELETE /knowledge/documents/{document_id}` (`delete_document`) 요청이 정상 처리될 때
  When Qdrant 벡터와 MongoDB 문서 삭제가 완료되면
  Then `llm_cache.invalidate_all()`이 1회 호출되어 낡은 응답 캐시가 정리된다.
- Given `RedisLlmCacheAdapter.invalidate_all()` 실행 시 Redis에 `llm:cache:` 접두사 키가 0건인 경우(경계 케이스)
  When `invalidate_all()`을 호출하면
  Then `redis.delete`를 호출하지 않고 안전하게 `0`을 반환한다.
- Given `IngestDocumentUseCase.execute` 또는 `delete_document`에서 `llm_cache.invalidate_all()` 호출 시 Redis 연결 오류가 발생할 때(경계 케이스)
  When 예외가 발생하면
  Then 경고 로그를 남기고 예외를 전파하지 않아 문서 인제스트 결과 반환 및 문서 삭제 HTTP 204 응답이 정상 완료된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:121-127` (`AskUseCase.execute`의 캐시 키 생성 및 조회)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:186-190` (`AskUseCase._build_cache_key`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:197-232` (`AskUseCase._build_rag_messages`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py:4-18` (`RedisLlmCacheAdapter`, `invalidate`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/rag_composition.py:60-76` (`RagComposition`) 및 `:119-125`, `:187-202` (`build_rag_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/main.py:49-65` (`lifespan`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/knowledge_composition.py:24-51` (`build_knowledge_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/dependencies.py:10-25` (`get_document_repository`, `get_vector_store`, `get_ingest_use_case`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:63-78` (`IngestDocumentUseCase.__init__`) 및 `:130-147` (`IngestDocumentUseCase.execute`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/router.py:74-79` (`delete_document`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_ask_use_case.py:551-616` (`test_ask_use_case_yields_confidence_metadata_on_llm_cache_hit_when_chunks_exist`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_redis_llm_cache_adapter.py:6-35` (`TestRedisLlmCacheAdapter`)
