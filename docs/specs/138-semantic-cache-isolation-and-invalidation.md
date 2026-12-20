---
id: SPEC-138
title: 단순 RAG 시맨틱 캐시 격리(사용자·프롬프트·대화 맥락·청크 반영) 및 문서 변경·삭제 시 무효화 연동
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 개인 프롬프트 관리(SPEC-026), 전역 프롬프트 격리(SPEC-084), 문서 재색인·롤백(SPEC-087·113·136), 대화 맥락 검색어 재작성(SPEC-117), 단순 RAG 응답 캐시(`llm_cache`) 격리 및 무효화(SPEC-120)를 순차적으로 배송해 왔다. 이 개선은 SPEC-120에서 정확한 일치 캐시(`llm_cache`)에만 적용되고 빠진 시맨틱 캐시(`semantic_cache`)의 격리·무효화 구멍을 메워, 삭제·수정된 구버전 문서의 낡은 답변이나 타인의 커스텀 프롬프트·다른 대화 맥락의 답변이 최신 출처와 어긋난 채 반환되는 신뢰성 결함을 차단한다.
현재 단순 RAG 질의 진입점인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:199-219` (`AskRequestedConsumer._process`)는 `AskUseCase.execute`를 호출하며, `public-python-server/src/ai_service/core/config.py:63-66` (`Settings`)에서 `semantic_cache_enabled`의 기본값은 `True`다. SPEC-120 이후 `public-python-server/src/ai_service/rag/application/ask_use_case.py:139-164` (`AskUseCase.execute`)와 `public-python-server/src/ai_service/rag/application/ask_use_case.py:351-385` (`AskUseCase._build_cache_key`)는 정확 일치 캐시(`llm_cache`)를 `tenant`, `user_id`, `question`, `search_question`, `conversation_history`, `prompt_fingerprint`, `chunks` 기준으로 격리했지만, 바로 뒤이어 실행되는 시맨틱 캐시 경로에는 세 가지 결함이 그대로 남아 SPEC-120의 성과를 무력화한다.
첫째, `public-python-server/src/ai_service/rag/application/ask_use_case.py:166-182` (`AskUseCase.execute`)와 `public-python-server/src/ai_service/rag/application/ask_use_case.py:235-238` (`AskUseCase.execute`)는 시맨틱 캐시 조회(`find_similar`)와 저장(`store`) 시 `tenant` 값 하나만 전달하고 `user_id`, `prompt_fingerprint`, `chunks`를 전혀 반영하지 않는다. 그 결과 사용자 A가 개인 프롬프트 슬롯(SPEC-026)으로 질문해 캐시된 응답이 기본 프롬프트를 쓰는 사용자 B의 유사 질문에 그대로 반환되거나, 프롬프트 슬롯을 전환·갱신한 직후에도 `llm_cache` 미스 뒤 `semantic_cache`에 적중해 이전 프롬프트 기준 답변이 최대 1시간(`semantic_cache_ttl_seconds = 3600`) 동안 노출된다.
둘째, 다중 턴 대화(`conversation_history`)가 존재하는 후속 질문에서도 시맨틱 캐시 조회와 저장이 그대로 실행된다. `public-python-server/src/ai_service/rag/application/ask_use_case.py:90-108` (`AskUseCase.execute`)에서 이전 대화를 바탕으로 후속 질문을 재작성하더라도, `ask_use_case.py:166-182, 235-238` (`AskUseCase.execute`)은 대화 맥락을 구분하지 않고 임베딩 유사도만으로 이전 응답을 매칭·저장한다. 따라서 서로 다른 대화 주제의 "자세히 알려줘", "조건이 뭐야?" 같은 후속 질문이 엉뚱한 대화의 캐시 답변을 재사용하는 오답 오염이 발생한다.
셋째, 지식베이스 문서가 신규 적재·재색인되거나 삭제되어도 시맨틱 캐시가 전혀 무효화되지 않는다. `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:28-123` (`RedisSemanticCacheAdapter`)에는 `public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py:25-37` (`RedisLlmCacheAdapter.invalidate_all`)과 같은 전체 무효화 메서드가 없고, `public-python-server/src/ai_service/rag/rag_composition.py:60-76, 188-205` (`RagComposition`, `build_rag_composition`)와 `public-python-server/src/ai_service/main.py:47-66` (`lifespan`)도 `llm_cache`만 `knowledge` 계층으로 연결한다. 이 때문에 문서 적재 완료 경로인 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:145-189` (`IngestDocumentUseCase.execute`, `_invalidate_llm_cache`)와 문서 삭제 입구인 `public-python-server/src/ai_service/knowledge/router.py:80-97` (`delete_document`) 모두 `llm_cache.invalidate_all()`만 호출하며, 시맨틱 캐시에 남은 구버전 문서 기반 답변은 `llm_cache`가 비워진 직후 곧바로 다시 반환된다.
기존 RediSearch 인덱스 스키마(`public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:42-70`, `RedisSemanticCacheAdapter.ensure_index`의 `sem_cache_idx`, `tenant TAG`)와 키 접두사(`sem:cache:`)를 변경하지 않은 채, 단일 턴 질의에 대해 `(tenant, user_id, prompt_fingerprint, chunks)`를 결정적으로 인코딩한 스코프를 `tenant` 태그에 반영하고, 다중 턴 질의는 시맨틱 캐시를 우회하며, 문서 적재·삭제 시 시맨틱 캐시도 비블로킹으로 함께 무효화해야 한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase`에 `tenant`, `user_id`, `prompt_fingerprint`, 검색된 `chunks`(각 청크의 `(document_id, chunk_index, parent_text or text)` 정렬 목록)를 `json.dumps(..., sort_keys=True, ensure_ascii=False)`로 정규화해 SHA-256 해시를 계산하고, 기존 RediSearch `tenant` TAG 스키마와 호환되는 결정적 스코프 문자열(예: `f"{tenant}_{digest[:24]}"`)을 반환하는 `_build_semantic_cache_scope` 정적 메서드를 추가한다.
- [ ] `AskUseCase.execute`에서 `conversation_history`가 비어 있지 않은 다중 턴 질의(요청에 `conversation_history`가 전달되었거나 `session_repo.find_by_id`로 복원된 경우 모두 포함)는 시맨틱 캐시 조회(`find_similar`)와 저장(`store`)을 모두 건너뛰도록 제한한다.
- [ ] `AskUseCase.execute`에서 `self._semantic_cache_enabled`가 `True`이고 `conversation_history`가 비어 있는 단일 턴 질의인 경우에만 `_build_semantic_cache_scope`로 계산한 `semantic_scope`를 `self._semantic_cache.find_similar(query_embedding, self._semantic_threshold.get_value(), semantic_scope)` 및 `self._semantic_cache.store(query_embedding, command.question, masked_answer, self._semantic_cache_ttl, semantic_scope)`의 `tenant` 인자로 전달한다.
- [ ] `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`의 `RedisSemanticCacheAdapter`에 기존 `FT.CREATE` 인덱스 스키마(`INDEX_NAME = "sem_cache_idx"`, `KEY_PREFIX = "sem:cache:"`, `tenant TAG`)와 `find_similar`/`store` 시그니처를 변경하지 않고, `scan_iter(match=f"{prefix}*")`로 일치하는 키를 배치 단위(`INVALIDATE_BATCH_SIZE = 100`)로 삭제해 삭제 건수를 반환하는 `async def invalidate_all(self, prefix: str = KEY_PREFIX) -> int` 메서드를 추가한다(`KEYS *`는 사용하지 않으며, 일치하는 키가 0건이면 `delete`를 호출하지 않고 `0`을 반환하고, `_index_ready` 여부와 무관하게 잔존 캐시 키를 안전하게 정리한다).
- [ ] `public-python-server/src/ai_service/rag/rag_composition.py`의 `RagComposition`에 선택적 필드 `semantic_cache: RedisSemanticCacheAdapter | Any | None = None`을 추가하고 `build_rag_composition`에서 생성한 `semantic_cache` 인스턴스를 담아 반환한다.
- [ ] `public-python-server/src/ai_service/main.py`의 `lifespan`에서 `app.state.semantic_cache = rag_composition.semantic_cache`를 등록하고, `build_knowledge_composition(settings, app.state.mongo_db, llm_cache=rag_composition.llm_cache, semantic_cache=rag_composition.semantic_cache)`로 전달한다.
- [ ] `public-python-server/src/ai_service/knowledge/knowledge_composition.py`의 `build_knowledge_composition`과 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`의 `IngestDocumentUseCase.__init__`에 선택적 매개변수 `semantic_cache: Any | None = None`을 추가해 기존 호출부와 하위 호환성을 유지한다.
- [ ] `IngestDocumentUseCase.execute`에서 문서 인제스트(재색인 포함)가 정상 완료되어 `self._document_repo.update(processed)`가 끝난 뒤 `self._llm_cache`와 `self._semantic_cache` 각각의 `invalidate_all()`을 독립적인 `try ... except`로 호출한다. 인제스트 실패 시에는 두 캐시 모두 무효화하지 않으며, 한쪽 캐시 무효화에서 Redis 예외가 발생해도 `logger.warning(..., exc_info=True)`로 기록하고 나머지 캐시 무효화와 인제스트 성공 반환을 정상 완료한다.
- [ ] `public-python-server/src/ai_service/knowledge/dependencies.py`에 `get_semantic_cache(request: Request) -> Any | None` (`getattr(request.app.state, "semantic_cache", None)`)과 `SemanticCacheDep`를 추가하고, `public-python-server/src/ai_service/knowledge/router.py`의 `delete_document` (`DELETE /knowledge/documents/{document_id}`)에서 `repo.remove(document_id)` 직후 `llm_cache`와 `semantic_cache` 각각의 `invalidate_all()`을 독립적인 `try ... except`로 호출한다(예외 시 `logger.warning(..., exc_info=True)` 후 HTTP 204 정상 반환).
- [ ] 시맨틱 캐시 스코프 격리(테넌트·사용자·프롬프트 지문·청크 본문 변경·빈 청크), 다중 턴 시맨틱 캐시 우회(직접 전달 및 세션 복원), `RedisSemanticCacheAdapter.invalidate_all`(배치 삭제·0건·`_index_ready=False`), 문서 인제스트 성공/실패 및 문서 삭제 시 `semantic_cache` 무효화 호출과 `llm_cache`/`semantic_cache` 상호 오류 격리를 검증하는 단위·라우트 테스트를 추가한다.
## 비요구사항 (Out of scope)
- `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`의 RediSearch 인덱스 이름(`sem_cache_idx`), 키 접두사(`sem:cache:`), HNSW 벡터 설정 및 `FT.CREATE` 스키마 필드 구조는 변경하지 않는다(기존 운영 Redis 인덱스 마이그레이션 불필요).
- `public-front` 및 `public-server` 저장소는 수정하지 않는다(현재 `public-front`에는 `SPEC-119`, `public-server`에는 `SPEC-128` 미커밋 변경이 남아 있어 충돌을 피한다).
- `AskUseCase.execute`의 `llm_cache` 정확 일치 캐시 키 생성 규칙(SPEC-120), 캐시 적중 시 `_critique_meta` 비평 연동(SPEC-112), 취소 처리 흐름(SPEC-137)은 변경하지 않는다.
- `RagContentValidator.sanitize`의 프롬프트 인젝션 정제 규칙과 `SecretPiiScanner`의 PII 마스킹 규칙, `HybridSearchUseCase`의 검색·리랭킹 알고리즘, `AgenticAskUseCase` 경로는 이번 범위에 포함하지 않는다.
- `docker-compose.yml`의 Redis 이미지 교체(`redis:alpine` -> `redis-stack-server`)나 시맨틱 캐시 유사도 임계값(`semantic_cache_threshold`), TTL 설정 기본값은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py`
  - 모듈 상수 `INVALIDATE_BATCH_SIZE = 100` 추가.
  - `RedisSemanticCacheAdapter.invalidate_all(self, prefix: str = KEY_PREFIX) -> int`: `self._redis.scan_iter(match=f"{prefix}*")`를 순회하며 최대 `INVALIDATE_BATCH_SIZE` 단위로 `await self._redis.delete(*batch)`를 실행하고 누적 삭제 건수를 반환한다. 일치 키가 없으면 `delete`를 호출하지 않고 `0`을 반환한다. `self._index_ready`가 `False`여도 표준 Redis `SCAN`/`DEL`로 잔존 키를 정리한다.
- `public-python-server/src/ai_service/rag/application/ask_use_case.py`
  - `@staticmethod def _build_semantic_cache_scope(chunks: list[SimilaritySearchResult], tenant: str = DEFAULT_TENANT, user_id: str | None = None, prompt_fingerprint: str = "") -> str`: `tenant`, `user_id or ""`, `prompt_fingerprint`, 정렬된 `(c.metadata.document_id, c.metadata.chunk_index, c.metadata.parent_text or c.text)` 튜플 목록을 `json.dumps(..., sort_keys=True, ensure_ascii=False)`로 직렬화한 SHA-256 해시 앞 24자를 결합해 `f"{tenant}_{digest[:24]}"`를 반환한다.
  - `AskUseCase.execute`: `can_use_semantic_cache = self._semantic_cache_enabled and not conversation_history` 조건을 도입한다. 참일 때만 `semantic_scope = self._build_semantic_cache_scope(chunks, tenant=tenant, user_id=command.user_id, prompt_fingerprint=prompt_fingerprint)`를 계산해 `find_similar`와 `store`의 `tenant` 인자로 전달한다. `conversation_history`가 비어 있지 않으면 `find_similar`와 `store`를 모두 호출하지 않는다.
- `public-python-server/src/ai_service/rag/rag_composition.py` 및 `public-python-server/src/ai_service/main.py`
  - `RagComposition`에 `semantic_cache: RedisSemanticCacheAdapter | Any | None = None` 필드를 추가하고 `build_rag_composition` 반환값에 `semantic_cache=semantic_cache`를 설정한다.
  - `main.py`의 `lifespan`에서 `app.state.semantic_cache = rag_composition.semantic_cache`를 등록하고 `build_knowledge_composition` 호출에 `semantic_cache=rag_composition.semantic_cache`를 전달한다.
- `public-python-server/src/ai_service/knowledge/knowledge_composition.py`, `application/ingest_document_use_case.py`, `dependencies.py`, `router.py`
  - `build_knowledge_composition`과 `IngestDocumentUseCase.__init__`에 `semantic_cache: Any | None = None` 선택적 인자를 추가한다.
  - `IngestDocumentUseCase`에 `_invalidate_semantic_cache(self, document_id: str) -> None` 메서드를 추가하고 `execute` 성공 직후 `await self._invalidate_llm_cache(document_id)`와 `await self._invalidate_semantic_cache(document_id)`를 독립적으로 실행한다(예외 발생 시 `logger.warning(..., exc_info=True)` 후 격리).
  - `knowledge/dependencies.py`에 `get_semantic_cache` 및 `SemanticCacheDep`를 추가하고 `__all__`에 노출한다.
  - `knowledge/router.py`의 `delete_document`에 `semantic_cache: SemanticCacheDep`를 주입해 `llm_cache.invalidate_all()`과 독립된 `try ... except` 블록에서 `semantic_cache.invalidate_all()`을 호출한다.
- 단위 및 라우트 테스트
  - `public-python-server/tests/unit/rag/test_redis_semantic_cache_adapter.py`: `invalidate_all`의 단일 배치 삭제, 100건 초과 다중 배치 삭제, 0건 경계(`delete` 미호출), `_index_ready=False` 상태 정리, 스코프가 결합된 `tenant` 값(`default_<hex>`, 하이픈 포함 `org-1_<hex>`)의 `find_similar` 태그 이스케이프 및 `store` 연동 검증.
  - `public-python-server/tests/unit/rag/test_ask_use_case.py`: 사용자·프롬프트 지문·테넌트·청크 본문(재색인)·빈 청크(`[]`) 변경 시 `find_similar`/`store`에 전달되는 `semantic_scope`가 서로 다름을 검증, 동일 조건 단일 턴에서는 동일 스코프 전달 및 적중 검증, `conversation_history` 직접 전달 또는 `session_repo` 복원 다중 턴에서는 `find_similar`/`store` 미호출 검증.
  - `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py`: 인제스트 성공 시 `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()` 모두 호출, 인제스트 실패 시 둘 다 미호출, 한쪽 무효화 Redis 예외 시 다른 쪽 무효화 및 성공 반환 보장 검증.
  - `public-python-server/tests/e2e/test_knowledge_routes.py`: `DELETE /knowledge/documents/{id}` 성공 시 `semantic_cache.invalidate_all()` 호출, `llm_cache` 또는 `semantic_cache` 무효화 예외 시 상호 격리 및 HTTP 204 반환, `semantic_cache is None` 경계 케이스 검증.
## 수용 기준 (Acceptance Criteria)
- Given 단일 턴 질의(`conversation_history` 없음)에서 동일한 지식베이스 문서 청크와 동일한 질문 임베딩이 주어졌을 때
  When 사용자 A(개인 프롬프트 v1 활성화)가 질문한 뒤 사용자 B(기본 전역 프롬프트)가 유사 질문을 실행하면
  Then `AskUseCase.execute`가 `semantic_cache.find_similar`와 `semantic_cache.store`에 전달하는 스코프(`tenant` 태그 값)가 서로 다르게 생성되어 사용자 A의 시맨틱 캐시 응답이 사용자 B에게 반환되지 않는다.
- Given 동일 사용자가 단일 턴 질의를 수행할 때 개인 프롬프트를 v1에서 v2로 변경하거나, 동일 `document_id`의 청크 본문이 재색인으로 변경되었을 때
  When `AskUseCase.execute`가 시맨틱 캐시 스코프를 계산하면
  Then 변경 전과 다른 `semantic_scope`가 전달되어 이전 프롬프트 또는 구버전 문서 기준의 시맨틱 캐시 응답과 격리된다.
- Given 검색된 청크가 0건(`chunks=[]`)인 단일 턴 질의와 1건 이상인 단일 턴 질의가 동일 사용자·동일 프롬프트로 실행될 때(경계 케이스)
  When `AskUseCase._build_semantic_cache_scope`가 호출되면
  Then 두 경우의 스코프가 서로 다르게 생성되어 근거 미발견 캐시 응답과 근거 기반 캐시 응답이 섞이지 않는다.
- Given 다중 턴 대화에서 `command.conversation_history`가 비어 있지 않거나 `session_repo.find_by_id`로 1건 이상의 대화 이력이 복원되었을 때(경계 케이스)
  When `AskUseCase.execute`가 `semantic_cache_enabled=True` 설정으로 실행되면
  Then `semantic_cache.find_similar`와 `semantic_cache.store`가 모두 호출되지 않고(0회), 정확 일치 캐시(`llm_cache`)와 LLM 생성 경로만 사용한다.
- Given `RedisSemanticCacheAdapter.invalidate_all()`이 호출될 때 Redis에 `sem:cache:` 접두사 키가 0건인 경우(경계 케이스)와 100건을 초과(예: 125건)하는 경우
  When `invalidate_all()`을 실행하면
  Then 0건일 때는 `redis.delete`를 호출하지 않고 `0`을 반환하며, 125건일 때는 100건·25건 두 배치로 나누어 삭제하고 `125`를 반환한다(`_index_ready=False` 상태에서도 동일하게 동작한다).
- Given `IngestDocumentUseCase.execute`에 `llm_cache`와 `semantic_cache`가 모두 주입되어 있을 때
  When 문서 인제스트(또는 재색인)가 정상 완료되면
  Then `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()`이 각각 1회 호출된다. 반대로 인제스트 도중 예외가 발생해 실패한 경우(경계 케이스)에는 두 캐시의 `invalidate_all()` 모두 호출되지 않는다.
- Given `IngestDocumentUseCase.execute` 또는 `DELETE /knowledge/documents/{document_id}` (`delete_document`)에서 `llm_cache.invalidate_all()`이 `ConnectionError`를 발생시킬 때(경계 케이스)
  When 캐시 무효화 단계가 실행되면
  Then 경고 로그(`WARNING`)를 남기고 예외를 전파하지 않으며, 이어서 `semantic_cache.invalidate_all()`도 정상 호출된 뒤 문서 인제스트 결과 반환 및 문서 삭제 HTTP 204 응답이 성공한다(`semantic_cache.invalidate_all()`이 실패하는 반대 경우도 동일하게 격리된다).
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:139-182, 235-238, 340-385` (`AskUseCase.execute`, `_build_prompt_fingerprint`, `_build_cache_key`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/cache/redis_semantic_cache_adapter.py:19-25, 42-123` (`INDEX_NAME`, `KEY_PREFIX`, `_escape_tag_value`, `RedisSemanticCacheAdapter`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/rag_composition.py:60-76, 129-140, 188-205` (`RagComposition`, `build_rag_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/main.py:47-66` (`lifespan`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/knowledge_composition.py:24-53` (`build_knowledge_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:64-80, 145-189` (`IngestDocumentUseCase.__init__`, `execute`, `_invalidate_llm_cache`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/dependencies.py:22-30` (`get_llm_cache`, `LlmCacheDep`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/router.py:80-97` (`delete_document`)
- 관련 입구 및 설정: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:199-219` (`AskRequestedConsumer._process`)
- 관련 설정: `public-python-server/src/ai_service/core/config.py:63-66` (`Settings`)
- 관련 기존 구현(패턴 참고): `public-python-server/src/ai_service/rag/infrastructure/cache/redis_llm_cache_adapter.py:5-37` (`RedisLlmCacheAdapter.invalidate_all`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_ask_use_case.py:635-670, 1577-1610, 1922-1952`, `public-python-server/tests/e2e/test_knowledge_routes.py:338-404`
