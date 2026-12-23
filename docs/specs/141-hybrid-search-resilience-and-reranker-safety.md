---
id: SPEC-141
title: 하이브리드 검색 멀티 쿼리 부분 실패 격리 및 리랭커 타임아웃·응답 검증 보강
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, 보조 LLM 장애 시 안전 폴백(SPEC-132), 답변 근거·비평 컨텍스트 정합화(SPEC-131·133), 단순 RAG 캐시 Fail-Open 격리(SPEC-140)를 순차적으로 배송해 왔다. 이 개선은 모든 단순·에이전틱 RAG 질의가 반드시 통과하는 하이브리드 검색의 멀티 쿼리 병렬 실행과 외부 리랭커 호출 경로에서 부분 검색 실패·빈 결과 호출·비정상 리랭커 응답·타임아웃 미설정이 정상 근거 검색과 답변 생성을 무너뜨리는 결함을 바로잡아, 사용자가 일관되고 신뢰할 수 있는 근거 기반 답변을 받을 수 있게 한다.
현재 단순 RAG(`public-python-server/src/ai_service/rag/application/ask_use_case.py:109-111`, `AskUseCase.execute`)와 에이전틱 RAG(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:121-123`, `AgenticAskUseCase.execute`)는 모든 질문과 각 반복 회차에서 `HybridSearchUseCase.execute`를 호출하며, 기본 설정은 `public-python-server/src/ai_service/core/config.py:57-62` (`Settings`)에서 `reranker_enabled = True`로 조립(`public-python-server/src/ai_service/rag/rag_composition.py:104-119`, `build_rag_composition`)된다. 그러나 이 핵심 검색·리랭킹 경로에는 네 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:81-114` (`HybridSearchUseCase.execute`)의 Step 1은 SPEC-132를 통해 `hyde_task`와 `decompose_task`를 `return_exceptions=True`로 격리했지만, 바로 아래 Step 2인 `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:128-150` (`HybridSearchUseCase.execute`)의 `raw_results = await asyncio.gather(*search_coros)`에는 예외 격리가 없다. 따라서 렉시컬 검색(`search_by_text`), 분해된 서브 쿼리 검색 1건, 또는 HyDE 추가 벡터 검색 중 단 하나만 일시적 타임아웃·오류를 일으켜도 정상적으로 근거 문서를 찾아낸 메인 벡터 검색 결과까지 모두 폐기되고 RAG 질의 전체가 실패한다.
둘째, `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:162-169` (`HybridSearchUseCase.execute`)의 Step 4는 `if self._reranker_enabled:`만 확인해 검색 후보(`candidates`)가 비어 있을 때도 `self._reranker.rerank(command.query, candidates, self._reranker_top_n)`을 호출하며, `self._reranker.rerank` 자체가 예외를 던질 때의 보호도 없다. 기본값 `reranker_enabled=True` 환경에서 매칭 문서가 0건인 질문을 할 때마다 외부 리랭커로 빈 `documents: []` 요청이 전송되어 불필요한 네트워크 지연과 4xx 오류 로그를 유발한다.
셋째, `public-python-server/src/ai_service/rag/infrastructure/search/http_reranker_adapter.py:10-58` (`HttpRerankerAdapter`, `HttpRerankerAdapter.rerank`)는 `not chunks`나 `top_n <= 0` 경계 가드가 없고, `:27-35`에서 매 질의·매 에이전틱 회차마다 새 `httpx.AsyncClient()`를 명시적 타임아웃 없이 생성·폐기한다. 또한 `:43-54`의 응답 파싱에서 `data`의 `results` 형식 검증, `index` 정수·범위 검증(`0 <= index < len(chunks)` 및 `bool` 제외), 중복 `index` 제거, `relevance_score`의 유한 숫자(`math.isfinite`) 검증, `top_n` 상한 슬라이싱이 모두 빠져 있다. 외부 리랭커가 범위를 벗어난 인덱스나 중복 인덱스, `NaN`/`None` 점수를 반환하면 `IndexError`/`TypeError`로 전체 폴백되거나 중복·비정상 관련도 점수가 사용자 화면의 출처 목록(`__SOURCES`)에 그대로 유입된다.
넷째, `HttpRerankerAdapter`가 재사용 가능한 `httpx.AsyncClient`를 유지하더라도 이를 종료 시 정리할 연결 고리가 `public-python-server/src/ai_service/rag/rag_composition.py:59-77` (`RagComposition`)과 `public-python-server/src/ai_service/main.py:46-79` (`lifespan`)에 없어 연결 리소스 누수가 발생한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py`의 `HybridSearchUseCase.execute` Step 2(`:128-150`)에서 `asyncio.gather(*search_coros, return_exceptions=True)`를 사용하여 멀티 쿼리 병렬 검색의 개별 실패를 격리한다.
  - 결과에 `asyncio.CancelledError` 등 `Exception`이 아닌 `BaseException`이 포함되어 있으면 삼키지 않고 즉시 재전파한다.
  - 일부 검색 코루틴만 `Exception`으로 실패하고 최소 1개 이상의 검색 코루틴이 예외 없이 완료(빈 리스트 `[]` 포함)한 경우, 실패한 검색마다 검색 유형 라벨(`vector`, `lexical`, `hyde_vector`, `sub_lexical`)과 예외 정보를 `logger.warning(..., exc_info=...)`로 기록(사용자 질문 원문은 로그에 남기지 않음)하고, 성공한 검색 결과만으로 RRF 융합을 정상 계속한다.
  - 모든 검색 코루틴이 `Exception`으로 실패한 경우(예: Qdrant 전면 장애)에는 빈 결과로 삼켜 "근거 문서 미발견"으로 오판정하지 않고 첫 번째 `Exception`을 그대로 재전파한다.
- [ ] `HybridSearchUseCase.execute` Step 4(`:162-169`)에서 `self._reranker_enabled`가 참이더라도 `candidates`가 비어 있으면(`not candidates`) `self._reranker.rerank`를 호출하지 않고 즉시 빈 리스트 `[]`를 반환한다.
- [ ] `HybridSearchUseCase.execute` Step 4에서 `self._reranker.rerank(command.query, candidates, self._reranker_top_n)` 호출을 `try ... except Exception`으로 감싸, `asyncio.CancelledError`는 전파하고 그 외 예외 발생 시 `logger.warning(..., exc_info=True)`를 기록한 뒤 `self._deduplicate_by_document(candidates[: self._reranker_top_n])`로 안전하게 폴백한다.
- [ ] `public-python-server/src/ai_service/rag/infrastructure/search/http_reranker_adapter.py`의 `HttpRerankerAdapter`에 명시적 타임아웃 기본 상수(`DEFAULT_RERANKER_TIMEOUT_SECONDS = 5.0`), 선택적 `timeout: float = DEFAULT_RERANKER_TIMEOUT_SECONDS`·`http_client: httpx.AsyncClient | None = None` 생성자 매개변수(기존 2인자 호출 `HttpRerankerAdapter(api_url, api_key)`와 100% 호환), 지연 생성·재사용 내부 클라이언트, 그리고 직접 생성한 내부 클라이언트만 안전하게 닫는 `async def aclose(self) -> None` 메서드를 추가한다.
- [ ] `HttpRerankerAdapter.rerank`에서 `not chunks` 또는 `top_n <= 0`인 경우 외부 HTTP 요청이나 경고 로그 없이 즉시 `[]`를 반환한다.
- [ ] `HttpRerankerAdapter.rerank`의 응답 파싱 로직을 보강하여 다음을 보장한다.
  - 응답 JSON이 `dict`가 아니거나 `"results"` 값이 `list`가 아니면 경고 로그 후 `chunks[:top_n]`으로 폴백한다.
  - 각 항목에서 `index`가 `bool`이 아닌 `int`이고 `0 <= index < len(chunks)`이며, `relevance_score`가 `bool`이 아닌 `int | float`이고 `math.isfinite(score)`가 참인 항목만 유효 항목으로 채택한다.
  - 유효하지 않은 항목(범위 밖 인덱스, `bool`/`str`/`None` 인덱스, `NaN`/`Inf`/`None` 점수, `dict`가 아닌 원소)은 무시하고, 동일한 `index`가 중복 등장하면 더 높은 `relevance_score` 1건만 유지한다.
  - 유효 항목을 `relevance_score` 내림차순으로 정렬하고 최대 `top_n`개(`[:top_n]`)만 반환한다.
  - 필터링 후 유효한 항목이 0건이면 경고 로그를 남기고 `chunks[:top_n]` 원본 순서로 안전하게 폴백한다.
  - `httpx.TimeoutException`·네트워크 오류·HTTP 4xx/5xx·JSON 디코딩 실패는 `except Exception`으로 경고 로그 후 `chunks[:top_n]`으로 폴백하며, `asyncio.CancelledError`는 삼키지 않고 전파한다.
- [ ] `public-python-server/src/ai_service/rag/rag_composition.py`의 `RagComposition`에 선택적 필드 `reranker: HttpRerankerAdapter | Any | None = None`을 추가하고 `build_rag_composition`에서 생성한 `reranker`를 담아 반환하며, `public-python-server/src/ai_service/main.py`의 `lifespan` `finally` 블록에서 `rag_composition.reranker`의 `aclose()`가 존재하면 안전하게 `await` 호출해 정리한다.
- [ ] 단위 테스트를 신설·보강하여 (1) `HybridSearchUseCase`의 부분 검색 실패 격리(렉시컬 실패·HyDE 벡터 실패·서브쿼리 일부 실패 시 성공 결과로 RRF 완료), (2) 모든 검색 동시 실패 시 예외 재전파, (3) Step 2 및 Step 4의 `asyncio.CancelledError` 비삼킴 전파, (4) `candidates=[]`일 때 리랭커 미호출 및 리랭커 예외 시 RRF 폴백, (5) `HttpRerankerAdapter`의 빈 `chunks`/`top_n <= 0`/URL 미설정/클라이언트 재사용·명시적 타임아웃·`aclose()` 소유권 구분/HTTP 오류·타임아웃 폴백/범위 밖·`bool`·중복 `index`·`NaN`/`Inf` 점수 필터링·`top_n` 슬라이싱·유효 항목 0건 폴백, (6) `build_rag_composition`의 `reranker` 노출 및 `lifespan` 종료 시 `aclose()` 호출을 모두 검증한다.
## 비요구사항 (Out of scope)
- `public-front` 및 `public-server` 저장소는 수정하지 않는다(현재 로컬 워크스페이스에 `public-front` SPEC-119·`public-server` SPEC-128 미커밋 작업이 남아 있어 충돌을 피한다).
- 하이브리드 검색 알고리즘(Vector + Lexical + RRF 점수 공식, `HybridSearchCommand.top_k` 정책, `_deduplicate_by_document` 규칙)과 리랭커 모델·외부 API 계약(`POST {api_url}`의 `{query, documents, top_n}` 요청 포맷) 자체는 변경하지 않는다(`PRODUCT.md` 비목표 준수).
- `Settings`에 신규 환경변수를 추가하거나 `docker-compose.yml`을 수정하지 않는다(타임아웃은 어댑터 상수 기본값 및 생성자 선택 매개변수로 유지한다).
- `main.py`에서 `AsyncQdrantClient`, `llm_cache_redis`, `semantic_cache_redis` 종료 정리는 이번 범위에 포함하지 않고 `HttpRerankerAdapter.aclose()` 정리로 한정한다.
## 백엔드
- `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py`
  - `HybridSearchUseCase.execute`:
    - Step 2(`:128-150`)에서 `search_tasks: list[tuple[str, Any]]` 형태로 검색 유형 라벨(`"vector"`, `"lexical"`, `"hyde_vector"`, `"sub_lexical"`)과 코루틴을 쌍으로 구성한 뒤 `raw_results = await asyncio.gather(*(coro for _, coro in search_tasks), return_exceptions=True)`를 실행한다.
    - 순회하면서 `isinstance(result, BaseException)`인 항목에 대해 `not isinstance(result, Exception)`이면 즉시 `raise result`한다. `Exception`이면 `logger.warning("하이브리드 검색 하위 쿼리 실패 (%s): 나머지 검색 결과로 계속 진행합니다.", label, exc_info=(type(result), result, result.__traceback__))`를 기록하고 첫 번째 예외(`first_error`)를 보관한다.
    - 성공 카운트(`succeeded_count`)가 0이고 `first_error is not None`이면 `raise first_error`로 전체 장애를 명확히 전파한다.
    - Step 4(`:162-169`)에서 `if self._reranker_enabled and candidates:` 조건으로 빈 후보일 때 리랭커 호출을 생략한다. `self._reranker.rerank(...)` 호출을 `try ... except Exception:`으로 감싸 실패 시 경고 로그 후 `self._deduplicate_by_document(candidates[: self._reranker_top_n])`로 폴백한다.
- `public-python-server/src/ai_service/rag/infrastructure/search/http_reranker_adapter.py`
  - 상수 `DEFAULT_RERANKER_TIMEOUT_SECONDS = 5.0` 정의.
  - `HttpRerankerAdapter.__init__(self, api_url: str | None, api_key: str | None, timeout: float = DEFAULT_RERANKER_TIMEOUT_SECONDS, http_client: httpx.AsyncClient | None = None)`:
    - `self._timeout = httpx.Timeout(timeout)` 저장.
    - 외부 주입 클라이언트(`self._external_client = http_client`)와 내부 지연 생성 클라이언트(`self._owned_client: httpx.AsyncClient | None = None`)를 분리 관리한다.
  - `_get_client(self) -> httpx.AsyncClient`: 외부 주입 클라이언트가 있으면 반환하고, 없으면 `self._owned_client`가 없거나 `is_closed`일 때 `httpx.AsyncClient(timeout=self._timeout)`를 생성·캐싱해 재사용한다.
  - `async def aclose(self) -> None`: `self._owned_client`가 존재하고 닫히지 않았으면 `await self._owned_client.aclose()` 호출 후 `None`으로 초기화한다(외부 주입 클라이언트는 닫지 않음).
  - `HttpRerankerAdapter.rerank`:
    - 진입 직후 `if not chunks or top_n <= 0: return []` 반환.
    - `if not self._api_url:` 기존대로 경고 로그 후 `return chunks[:top_n]`.
    - `client = self._get_client()`로 `await client.post(self._api_url, headers=headers, json=..., timeout=self._timeout)` 호출.
    - 정적 헬퍼 `_parse_rerank_results(data: Any, chunks: list[SimilaritySearchResult], top_n: int) -> list[SimilaritySearchResult] | None`에서 `results` 리스트 검증, 유효 `(index, score)` 추출(`bool` 제외, `0 <= index < len(chunks)`, `math.isfinite(score)`), 중복 `index` 최고 점수 유지, 점수 내림차순 정렬 및 `[:top_n]` 슬라이싱을 수행한다. 구조 오류이거나 유효 항목이 0건이면 `None`을 반환하고 호출부가 경고 로그 후 `chunks[:top_n]`으로 폴백한다.
- `public-python-server/src/ai_service/rag/rag_composition.py` & `public-python-server/src/ai_service/main.py`
  - `RagComposition` 데이터클래스 끝부분에 `reranker: HttpRerankerAdapter | Any | None = None` 추가 및 `build_rag_composition` 반환 시 `reranker=reranker` 바인딩.
  - `main.py`의 `lifespan` `finally` 블록에서 `reranker = getattr(rag_composition, "reranker", None)` 및 `aclose = getattr(reranker, "aclose", None)`가 있으면 `await aclose()`를 예외 격리(`try/except Exception`)와 함께 호출한다.
- 단위 테스트
  - `public-python-server/tests/unit/rag/test_hybrid_search_use_case.py`:
    - 렉시컬 검색 실패 시 메인 벡터 검색 결과로 정상 완료 + `WARNING` 로그 검증.
    - HyDE 추가 벡터 검색 또는 분해 서브쿼리 중 일부 실패 시 나머지 성공 결과로 정상 완료 검증.
    - 메인 벡터 검색이 실패하더라도 렉시컬 검색이 성공하면 렉시컬 결과로 정상 완료 검증.
    - 모든 검색(벡터·렉시컬·서브쿼리·HyDE)이 동시에 실패하면 빈 결과 대신 첫 번째 예외가 그대로 재전파됨을 검증.
    - Step 2 검색 중 `asyncio.CancelledError` 발생 시 삼키지 않고 전파됨을 검증.
    - `reranker_enabled=True`이고 모든 검색 결과가 빈 리스트 `[]`일 때 `mock_reranker.rerank`가 호출되지 않고 `chunks == []`가 반환됨을 검증.
    - `reranker_enabled=True`에서 `mock_reranker.rerank`가 `RuntimeError`를 던지면 경고 로그 후 RRF 후보 중복 제거 결과로 폴백하고, `asyncio.CancelledError`는 그대로 전파됨을 검증.
  - `public-python-server/tests/unit/rag/test_http_reranker_adapter.py` (신설):
    - `chunks=[]` 또는 `top_n <= 0`(`0`, `-1`) 입력 시 HTTP 호출 없이 즉시 `[]` 반환 검증.
    - `api_url=None` 시 경고 로그 후 `chunks[:top_n]` 반환 검증.
    - 정상 응답 시 `relevance_score` 내림차순 정렬·`top_n` 슬라이싱·원본 `chunk.text`/`metadata` 보존 검증.
    - 연속 2회 호출 시 동일 내부 `httpx.AsyncClient` 재사용 및 `httpx.Timeout` 전달 검증, `aclose()` 시 내부 클라이언트 종료 및 외부 주입 클라이언트 미종료 검증.
    - 범위 밖 인덱스(`-1`, `len(chunks)`), `bool` 인덱스(`True`), 중복 인덱스(최고 점수 유지), `NaN`/`inf`/`None` 점수, 비-`dict` 원소 혼입 시 유효 항목만 안전하게 채택하고, 유효 항목이 0건이거나 `results` 키 누락/비-리스트인 경우 `chunks[:top_n]` 폴백 검증.
    - HTTP 500, `httpx.TimeoutException`, 네트워크 오류 시 `chunks[:top_n]` 폴백 및 `asyncio.CancelledError` 비삼킴 전파 검증.
  - `public-python-server/tests/unit/rag/test_rag_composition_critique.py`:
    - `build_rag_composition` 반환 객체의 `composition.reranker`가 생성된 `HttpRerankerAdapter` 인스턴스와 일치함을 검증.
## 수용 기준 (Acceptance Criteria)
- Given `HybridSearchUseCase.execute`에서 메인 벡터 검색은 문서 1건을 반환하고 렉시컬 검색(`search_by_text`) 또는 HyDE 추가 벡터 검색·서브쿼리 검색 중 하나가 `TimeoutError`를 발생시킬 때
  When 하이브리드 검색이 실행되면
  Then 예외가 외부로 전파되지 않고 `WARNING` 로그(사용자 질문 원문 미포함)를 기록한 뒤 성공한 검색 결과만으로 RRF 융합을 완료해 정상 `chunks`를 반환한다.
- Given `HybridSearchUseCase.execute`에서 메인 벡터 검색과 렉시컬 검색을 포함한 Step 2의 모든 검색 코루틴이 `ConnectionError`로 실패할 때(경계 케이스)
  When 하이브리드 검색이 실행되면
  Then 빈 `chunks=[]`를 반환하지 않고 첫 번째 `ConnectionError` 예외를 호출자에게 그대로 전파한다.
- Given `HybridSearchUseCase.execute`의 Step 2 검색 또는 Step 4 `reranker.rerank` 실행 중 `asyncio.CancelledError`가 발생할 때(경계 케이스)
  When 코루틴이 취소되면
  Then `CancelledError`가 경고로 삼켜지지 않고 즉시 호출자에게 전파된다.
- Given `reranker_enabled=True`인 `HybridSearchUseCase`에서 모든 검색이 빈 결과 `[]`를 반환하거나(경계 케이스), `reranker.rerank`가 `RuntimeError`를 발생시킬 때
  When Step 4 리랭킹 단계에 도달하면
  Then 빈 후보에서는 `reranker.rerank`를 호출하지 않고 `[]`를 반환하며, `reranker.rerank` 예외 시에는 `WARNING` 로그 후 `candidates[:top_n]` 문서 중복 제거 결과로 안전하게 폴백한다.
- Given `HttpRerankerAdapter`에 `chunks=[]` 또는 `top_n=0`(또는 `top_n=-3`)이 전달될 때(경계 케이스)
  When `rerank`가 호출되면
  Then 외부 HTTP 요청을 수행하지 않고 즉시 `[]`를 반환한다.
- Given `HttpRerankerAdapter`가 외부 리랭커로부터 범위 밖 인덱스(`-1`, `99`), `bool` 인덱스(`True`), `NaN` 점수, 중복 인덱스(`index: 0`이 `0.4`와 `0.9`로 2회)가 섞인 응답을 수신할 때(경계 케이스)
  When `rerank(query, chunks, top_n=2)`가 응답을 파싱하면
  Then 잘못된 항목은 안전하게 무시되고 중복 `index: 0`은 더 높은 점수 `0.9` 1건만 유지되어, `relevance_score` 내림차순으로 최대 `top_n`개의 유효 `SimilaritySearchResult`만 반환한다.
- Given `HttpRerankerAdapter`가 외부 리랭커로부터 `{"results": []}` 또는 모든 항목이 유효하지 않은 응답, 또는 `httpx.TimeoutException`/HTTP 503을 수신할 때(경계 케이스)
  When `rerank(query, chunks, top_n)`가 실행되면
  Then `WARNING` 로그를 남기고 예외 없이 `chunks[:top_n]` 원본 순서로 폴백한다.
- Given `HttpRerankerAdapter`가 외부 클라이언트 주입 없이 2회 연속 `rerank`를 호출한 뒤 `aclose()`가 호출될 때
  When 내부 HTTP 클라이언트 수명 주기를 확인하면
  Then 2회 호출 동안 동일한 `httpx.AsyncClient`(명시적 `Timeout` 설정)를 재사용하고 `aclose()` 호출 후 내부 클라이언트가 닫힌다. 반대로 외부 `http_client`를 주입한 경우에는 `aclose()`가 외부 클라이언트를 닫지 않는다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:128-169` (`HybridSearchUseCase.execute`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/search/http_reranker_adapter.py:10-58` (`HttpRerankerAdapter`, `HttpRerankerAdapter.rerank`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/rag_composition.py:59-77, 104-119, 189-207` (`RagComposition`, `build_rag_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/main.py:46-79` (`lifespan`)
- 관련 진입점(단순·에이전틱 RAG 호출부): `public-python-server/src/ai_service/rag/application/ask_use_case.py:109-111` (`AskUseCase.execute`), `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:121-123` (`AgenticAskUseCase.execute`)
- 관련 설정(리랭커 기본 활성): `public-python-server/src/ai_service/core/config.py:57-62` (`Settings`)
- 관련 기존 Step 1 장애 격리 패턴: `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:81-114` (`HybridSearchUseCase.execute`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_hybrid_search_use_case.py:1-455`, `public-python-server/tests/unit/rag/test_rag_composition_critique.py:1-111`
