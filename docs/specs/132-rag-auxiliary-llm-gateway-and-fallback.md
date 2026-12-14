---
id: SPEC-132
title: RAG 보조 LLM 호출(질문 재작성·HyDE·쿼리 분해)의 LLM 게이트웨이 단일화 및 장애 시 안전 폴백
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---

## 배경 / 문제
제품 방향("답변을 믿을 수 있게 만든다")에 맞닿아 있으며, 주 모델 장애 시 폴백·서킷 브레이커로 답변 가용성을 지키는 SPEC-127, 비평 LLM 호출을 게이트웨이로 단일화한 SPEC-131, 대화 맥락 후속 질문 재작성(SPEC-079·SPEC-117)의 성과를 RAG 질의 앞단에서 훼손하는 결함을 바로잡는다.

현재 Kafka 질의 진입점인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:158-190` (`AskRequestedConsumer._process`)는 단순 경로(`public-python-server/src/ai_service/rag/application/ask_use_case.py:88-101`, `AskUseCase.execute`)와 에이전틱 경로(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:77-86, 110-113`, `AgenticAskUseCase.execute`)를 통해 질의를 처리한다. 본 답변 생성과 비평(`CritiqueGeneratorService`)은 모두 `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py:34-86` (`LlmGatewayService.stream`)을 거쳐 서킷 브레이커·폴백·비용 추적·LangSmith 트레이싱을 적용받지만, RAG 질의 앞단의 보조 LLM 서비스 3곳에는 다음 세 가지 결함이 남아 있다.

- **`LlmGatewayService` 우회로 서킷 브레이커·폴백·비용 추적 누락**: `public-python-server/src/ai_service/rag/rag_composition.py:107-108, 149` (`build_rag_composition`)가 `HydeService(llm_provider)`, `QueryDecomposer(llm_provider)`, `ConversationalQueryRewriter(llm_provider)`에 `llm_gateway_service` 대신 raw `llm_provider`를 직접 주입한다. 그 결과 주 LLM 모델에 장애가 발생해 서킷 브레이커가 `OPEN` 상태여도, 후속 질문·짧은 질문(HyDE)·복합 질문·에이전틱 2회차 질의는 본 답변 생성에 도달하기 전에 장애가 난 주 모델을 직접 호출해 폴백 체인을 타지 못하고 실패한다. 또한 이들 보조 LLM 호출의 토큰 사용량과 비용이 `CostTrackingService` 및 LangSmith에 전혀 기록되지 않는다.
- **예외 미처리로 선택적 보조 단계 1회 실패가 전체 RAG 질의를 중단시킴**: `public-python-server/src/ai_service/rag/application/conversational_query_rewriter_service.py:47-67` (`ConversationalQueryRewriter.rewrite`), `public-python-server/src/ai_service/rag/application/hyde_service.py:29-47` (`HydeService.generate_hypothetical_document`, `generate_hypothetical`), `public-python-server/src/ai_service/rag/application/query_decomposer_service.py:32-51` (`QueryDecomposer.decompose`)는 모두 `stream` 호출에 `try/except` 격리가 없다. 질문 재작성·HyDE·쿼리 분해는 검색 품질을 높이기 위한 선택적 보조 단계임에도 일시적 LLM 오류나 폴백 실패 시 원문 질문·기본 하이브리드 검색으로 폴백하지 않고 예외를 그대로 전파해 전체 답변 생성이 실패한다.
- **`HybridSearchUseCase`의 병렬 태스크 오류 격리 부재 및 빈 HyDE 응답 임베딩 버그**: `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:56-77` (`HybridSearchUseCase.execute`)는 `embedding_task`, `hyde_task`, `decompose_task`를 `asyncio.ensure_future`로 시작한 뒤 순차 `await`하므로, `hyde_task`나 `decompose_task` 또는 `hyde_embedding` 생성(`:76`)이 실패하면 메인 벡터+키워드 검색이 가능한 상태에서도 전체 검색이 중단되고, `embedding_task`가 먼저 실패하면 나머지 태스크가 회수되지 않는다. 또한 `hyde_service.py:47`이 빈 문자열이나 공백 문자열을 반환하면 `hybrid_search_use_case.py:75`의 `if hypothetical_doc is not None:`을 통과해 빈 문자열로 임베딩 API를 호출하는 문제가 있다.

## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/conversational_query_rewriter_service.py`의 `ConversationalQueryRewriter`가 `LlmGatewayService.stream`을 통해 `GatewayCallCommand(messages=messages, feature="rag-query-rewrite", tenant=tenant or "default")`로 LLM을 호출하도록 변경한다(`rewrite(question, history, tenant=None)` 선택적 `tenant` 매개변수로 기존 2인자 호출 호환성 유지).
- [ ] `ConversationalQueryRewriter.rewrite`에서 `question`이 비어 있거나 공백만 있거나 `history`가 비어 있으면 LLM을 호출하지 않고 `question`을 그대로 반환하며, 게이트웨이 호출 중 예외(`Exception`, 단 `asyncio.CancelledError` 제외)가 발생하거나 응답이 공백이면 경고 로그(`logger.warning`)를 남기고 원문 `question`으로 안전하게 폴백한다.
- [ ] `public-python-server/src/ai_service/rag/application/hyde_service.py`의 `HydeService`가 `LlmGatewayService.stream`을 통해 `GatewayCallCommand(messages=messages, feature="rag-hyde", tenant=tenant or "default")`로 LLM을 호출하도록 변경한다(`generate_hypothetical_document(question, tenant=None)`, `generate_hypothetical(question, tenant=None)` 시그니처 호환 유지).
- [ ] `HydeService.generate_hypothetical_document`에서 LLM 호출 중 예외(`Exception`, 단 `asyncio.CancelledError` 제외)가 발생하면 경고 로그(`logger.warning`)를 남기고 `None`을 반환해 기본 검색으로 폴백하며, LLM 응답이 빈 문자열이거나 공백만 있는 경우에도 `None`을 반환한다(`generate_hypothetical`은 `"".join(tokens).strip()` 반환).
- [ ] `public-python-server/src/ai_service/rag/application/query_decomposer_service.py`의 `QueryDecomposer`가 `LlmGatewayService.stream`을 통해 `GatewayCallCommand(messages=messages, feature="rag-query-decompose", tenant=tenant or "default")`로 LLM을 호출하도록 변경한다(`decompose(question, tenant=None)` 시그니처 호환 유지).
- [ ] `QueryDecomposer.decompose`에서 `question`이 비어 있거나 공백만 있으면 LLM을 호출하지 않고 `[]`를 반환하며, 게이트웨이 호출 중 예외(`Exception`, 단 `asyncio.CancelledError` 제외)가 발생하거나 유효한 서브쿼리가 추출되지 않으면 경고 로그(`logger.warning`)를 남기고 `[]`를 반환해 단일 원문 질문 검색으로 안전하게 폴백한다.
- [ ] `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py`의 `HybridSearchUseCase.execute`에서 `embedding_task`와 선택적 보조 태스크(`hyde_task`, `decompose_task`)를 `asyncio.gather(..., return_exceptions=True)`로 안전하게 수집하여, `embedding_task` 실패 시에는 나머지 태스크 누수 없이 예외를 재전파하고, `hyde_task`·`decompose_task`·`hyde_embedding` 생성(`embed([hypothetical_doc])`) 실패 시에는 경고 로그만 남긴 뒤 메인 벡터+키워드 검색을 계속 수행한다.
- [ ] `HybridSearchUseCase.execute`에서 `hypothetical_doc`가 공백 문자열(`""`, `"   "`)이면 추가 임베딩 및 HyDE 벡터 검색을 건너뛰며, `sub_queries` 중 공백 문자열이거나 `command.query.strip()`과 동일한 항목은 중복 키워드 검색에서 제외한다.
- [ ] `public-python-server/src/ai_service/rag/rag_composition.py`의 `build_rag_composition`에서 `HydeService`, `QueryDecomposer`, `ConversationalQueryRewriter` 3곳 모두에 raw `llm_provider` 대신 `llm_gateway_service`를 주입한다.
- [ ] 신규 단위 테스트(`public-python-server/tests/unit/rag/test_rag_auxiliary_llm_services.py`)와 기존 단위 테스트(`test_hybrid_search_use_case.py`, `test_rag_composition_critique.py`)를 추가·보강하여 3개 보조 서비스의 `GatewayCallCommand`(`feature`, `tenant`) 전달, 예외·빈 응답 폴백, `HybridSearchUseCase` 병렬 예외 격리 및 빈 HyDE 차단, `build_rag_composition` DI 주입을 검증한다.

## 비요구사항 (Out of scope)
- `AskUseCase`, `AgenticAskUseCase`, `AskRequestedConsumer`의 메서드 시그니처·호출 인자(`query_rewriter.rewrite(question, history)` 2인자 호출 등)와 `HybridSearchCommand` 계약은 변경하지 않는다.
- HyDE 적용 단어 수 기준(`HydeService.MIN_QUERY_WORDS`/`MAX_QUERY_WORDS` vs `settings.hyde_max_query_words`)이나 `HybridSearchCommand.top_k` 등 검색 알고리즘·랭킹 규칙은 변경하지 않는다(이번 분기 비우선 항목 준수).
- `RagasEvalService`(`observability/service.py`)와 문서 인제스트 Contextual Prefix(`ingest_document_use_case.py`)의 LLM 호출 통합, `LlmGatewayService`/`GatewayCallCommand` 스키마 변경은 이번 범위에 포함하지 않는다(열린 PR SPEC-089 및 별도 도메인 충돌 방지).
- `public-front`, `public-server` 저장소는 변경하지 않는다.

## 백엔드
### 수정 대상 파일
- `public-python-server/src/ai_service/rag/application/conversational_query_rewriter_service.py` (`ConversationalQueryRewriter`)
  - 상수 추가: `QUERY_REWRITE_FEATURE = "rag-query-rewrite"`, `DEFAULT_TENANT = "default"`.
  - `__init__(self, llm_gateway: LlmGatewayService | Any)`: `self._llm_gateway = llm_gateway` 보관.
  - `rewrite(self, question: str, history: list[dict[str, str]], tenant: str | None = None) -> str`: 빈 질문·빈 이력 조기 반환 후 `GatewayCallCommand(messages=messages, feature=QUERY_REWRITE_FEATURE, tenant=tenant or DEFAULT_TENANT)`로 `self._llm_gateway.stream` 호출. `Exception` 발생 시 경고 로그 후 원문 `question` 반환.
- `public-python-server/src/ai_service/rag/application/hyde_service.py` (`HydeService`)
  - 상수 추가: `HYDE_FEATURE = "rag-hyde"`, `DEFAULT_TENANT = "default"`.
  - `__init__(self, llm_gateway: LlmGatewayService | Any)`: `self._llm_gateway = llm_gateway` 보관.
  - `generate_hypothetical(self, question: str, tenant: str | None = None) -> str`: `GatewayCallCommand(messages=messages, feature=HYDE_FEATURE, tenant=tenant or DEFAULT_TENANT)`로 `self._llm_gateway.stream` 호출 후 `"".join(tokens).strip()` 반환.
  - `generate_hypothetical_document(self, question: str, tenant: str | None = None) -> str | None`: `should_apply` 확인 후 `generate_hypothetical` 호출을 `try/except Exception`으로 감싸 실패 시 경고 로그 후 `None` 반환, 결과가 빈 문자열이면 `None` 반환.
- `public-python-server/src/ai_service/rag/application/query_decomposer_service.py` (`QueryDecomposer`)
  - 상수 추가: `QUERY_DECOMPOSE_FEATURE = "rag-query-decompose"`, `DEFAULT_TENANT = "default"`.
  - `__init__(self, llm_gateway: LlmGatewayService | Any)`: `self._llm_gateway = llm_gateway` 보관.
  - `decompose(self, question: str, tenant: str | None = None) -> list[str]`: 빈 질문 조기 `[]` 반환 후 `GatewayCallCommand(messages=messages, feature=QUERY_DECOMPOSE_FEATURE, tenant=tenant or DEFAULT_TENANT)`로 `self._llm_gateway.stream` 호출. `Exception` 발생 시 경고 로그 후 `[]` 반환, 파싱된 서브쿼리가 없으면 `[]` 반환.
- `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py` (`HybridSearchUseCase.execute`)
  - `embedding_task`, `hyde_task`, `decompose_task`를 `asyncio.gather(..., return_exceptions=True)`로 일괄 수집해 `embedding_task` 예외만 재전파하고, `hyde_task`·`decompose_task` 예외(`asyncio.CancelledError` 제외)는 경고 로그 후 각각 `None`·`[]`로 폴백한다.
  - `hypothetical_doc`는 `hypothetical_doc.strip()`이 비어 있지 않을 때만 임베딩을 호출하며, HyDE 임베딩 호출 예외(`asyncio.CancelledError` 제외) 발생 시 경고 로그 후 `hyde_embedding = None`으로 폴백해 기본 벡터+키워드 검색을 완료한다.
  - `sub_queries`에서 공백이거나 `command.query.strip()`과 일치하는 항목과 중복 항목을 제거한 뒤 추가 키워드 검색을 구성한다.
- `public-python-server/src/ai_service/rag/rag_composition.py` (`build_rag_composition`)
  - `hyde_service = HydeService(llm_gateway_service)`, `query_decomposer = QueryDecomposer(llm_gateway_service)`, `query_rewriter = ConversationalQueryRewriter(llm_gateway_service)`로 주입 대상을 교체한다.

### 테스트 추가·검증 대상
- `public-python-server/tests/unit/rag/test_rag_auxiliary_llm_services.py` (신규)
  - `ConversationalQueryRewriter`: `LlmGatewayService.stream`에 `feature="rag-query-rewrite"`·`tenant`가 전달되는지, 예외 발생 시 원문 질문 반환, 빈 질문·빈 이력·공백 응답 시 안전 반환 검증.
  - `HydeService`: `LlmGatewayService.stream`에 `feature="rag-hyde"`·`tenant`가 전달되는지, 예외 발생 시 `None` 반환, 공백만 반환 시 `None` 반환, `should_apply=False` 시 LLM 미호출 검증.
  - `QueryDecomposer`: `LlmGatewayService.stream`에 `feature="rag-query-decompose"`·`tenant`가 전달되는지, 예외 발생·빈 응답·빈 질문 시 `[]` 반환, 최대 `MAX_SUB_QUERIES`(3개) 절단 검증.
- `public-python-server/tests/unit/rag/test_hybrid_search_use_case.py` (보강)
  - `hyde_service.generate_hypothetical_document` 예외 발생, 공백 문자열(`"   "`) 반환, HyDE 임베딩(`embed`) 2차 호출 실패, `query_decomposer.decompose` 예외 발생 시 모두 메인 벡터+키워드 검색 결과가 정상 반환되는지 검증.
  - `sub_queries`에 공백·원문 동일 쿼리·중복 쿼리가 포함될 때 불필요한 중복 `search_by_text` 호출이 발생하지 않는지 검증.
  - 메인 `embedding_provider.embed` 실패 시 예외가 정상 전파되고 함께 시작한 보조 태스크가 미대기 경고 없이 정리되는지 검증.
- `public-python-server/tests/unit/rag/test_rag_composition_critique.py` (보강)
  - `build_rag_composition` 호출 시 `HydeService`, `QueryDecomposer`, `ConversationalQueryRewriter` 3곳이 모두 `build_llm_provider` 반환값이 아닌 `LlmGatewayService` 인스턴스를 인자로 받아 생성되는지 검증.

## 수용 기준 (Acceptance Criteria)
- Given `build_rag_composition`으로 RAG 컴포지션을 구성할 때
  When `HydeService`, `QueryDecomposer`, `ConversationalQueryRewriter`가 인스턴스화되면
  Then 세 서비스 모두 raw `llm_provider`가 아니라 `LlmGatewayService` 인스턴스를 주입받는다.
- Given 후속 질문("그것 자세히 알려줘")과 이전 대화 이력이 주어졌을 때
  When `ConversationalQueryRewriter.rewrite`가 호출되고 `LlmGatewayService.stream`이 `AllFallbacksFailedError`를 발생시키면
  Then 예외를 외부로 전파하지 않고 경고 로그를 남긴 뒤 원문 질문("그것 자세히 알려줘")을 그대로 반환한다.
- Given `use_hyde=True`인 `HybridSearchCommand`를 실행할 때
  When `HydeService.generate_hypothetical_document`가 예외를 던지거나 공백 문자열(`"   "`)을 반환하면
  Then 추가 임베딩 호출 없이 메인 벡터 검색과 키워드 검색이 정상 완료되어 `HybridSearchResult`를 반환한다.
- Given `should_decompose`가 참인 복합 질문으로 `HybridSearchUseCase.execute`를 실행할 때
  When `QueryDecomposer.decompose`가 예외를 던지거나 `[]`를 반환하면
  Then 전체 검색이 실패하지 않고 원문 질문 기반 메인 벡터 검색 1회와 키워드 검색 1회로 결과를 반환한다.
- Given `HydeService.generate_hypothetical_document`가 유효한 가설 문서를 반환했지만 2차 `embedding_provider.embed([hypothetical_doc])` 호출이 실패할 때
  When `HybridSearchUseCase.execute`가 실행되면
  Then 예외로 중단되지 않고 HyDE 벡터 검색만 생략한 채 메인 벡터+키워드 검색 결과를 반환한다.
- Given 경계 케이스로 `ConversationalQueryRewriter.rewrite("", history)`, `ConversationalQueryRewriter.rewrite("그것?", [])`, `QueryDecomposer.decompose("   ")`가 호출될 때
  When 각 메서드가 실행되면
  Then `LlmGatewayService.stream`을 호출하지 않고 각각 원문 질문(`""`, `"그것?"`)과 빈 리스트(`[]`)를 반환한다.
- Given 정상 응답 경로에서 `ConversationalQueryRewriter`, `HydeService`, `QueryDecomposer`가 각각 호출될 때
  When `LlmGatewayService.stream`이 호출되면
  Then `GatewayCallCommand`의 `feature`가 각각 `"rag-query-rewrite"`, `"rag-hyde"`, `"rag-query-decompose"`로 전달되고, `tenant` 미지정 시 `"default"`, 지정 시 해당 `tenant` 값으로 전달된다.

## 참고
- 고쳐야 할 자리(DI 조립 입구): `public-python-server/src/ai_service/rag/rag_composition.py:107-108, 149` (`build_rag_composition`)
- 고쳐야 할 자리(보조 LLM 서비스 3종):
  - `public-python-server/src/ai_service/rag/application/conversational_query_rewriter_service.py:38-39, 47-67` (`ConversationalQueryRewriter.__init__`, `rewrite`)
  - `public-python-server/src/ai_service/rag/application/hyde_service.py:13-14, 29-47` (`HydeService.__init__`, `generate_hypothetical_document`, `generate_hypothetical`)
  - `public-python-server/src/ai_service/rag/application/query_decomposer_service.py:23-24, 32-51` (`QueryDecomposer.__init__`, `decompose`)
- 고쳐야 할 자리(병렬 검색 폴백): `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:54-97` (`HybridSearchUseCase.execute`)
- 관련 입구 및 게이트웨이 계약:
  - `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:158-190` (`AskRequestedConsumer._process`)
  - `public-python-server/src/ai_service/rag/application/ask_use_case.py:88-101` (`AskUseCase.execute`)
  - `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:77-86, 110-113` (`AgenticAskUseCase.execute`)
  - `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py:34-86` (`LlmGatewayService.stream`)
  - `public-python-server/src/ai_service/llm_gateway/schemas.py:76-85` (`GatewayCallCommand`)
