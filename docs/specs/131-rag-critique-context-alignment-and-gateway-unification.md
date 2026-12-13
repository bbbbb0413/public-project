---
id: SPEC-131
title: RAG 답변 비평(Critique) 근거 컨텍스트 일치화·LLM 게이트웨이 단일화 및 파싱 강건화
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---

## 배경 / 문제
제품 방향("답변을 믿을 수 있게 만든다")에 직접 맞닿아 있으며, 단순 RAG 비평 연동(SPEC-112), 에이전틱 최종 반복 비평(SPEC-129), 단순 RAG 후속 질문 비평 정정(SPEC-130), 근거 검증 완료 배지(SPEC-108), 저신뢰도 경고(SPEC-093), 확인하지 못한 항목 후속 질문(SPEC-075)이 모두 의존하는 **공통 비평 엔진(`CritiqueGeneratorService`)**의 평가 정확도와 게이트웨이 일관성을 바로잡는다.

현재 단순 RAG(`public-python-server/src/ai_service/rag/application/ask_use_case.py:195-220`, `AskUseCase._critique_meta`)와 에이전틱 RAG(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:207-210`, `AgenticAskUseCase.execute`)는 모두 검색된 청크 전체(`chunks`)와 생성 답변을 `public-python-server/src/ai_service/rag/application/critique_generator_service.py:31-159` (`CritiqueGeneratorService`)에 넘겨 `confidence`·`missing`·`answered`·`nextQuery`를 산출한다. 그러나 `CritiqueGeneratorService` 자체에 다음 네 가지 결함이 남아 있어 모든 RAG 질의의 신뢰도 판정이 왜곡되고 있다.

- **답변 생성 컨텍스트와 비평 컨텍스트의 극심한 불일치 (`_build_context_summary`)**: 답변 생성기인 `public-python-server/src/ai_service/rag/application/ask_use_case.py:298-309` (`AskUseCase._build_rag_messages`)와 `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:306-317` (`AgenticAskUseCase._build_messages`)는 리랭킹된 청크(기본 최대 12건, `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:13` `DEFAULT_RERANKER_TOP_N = 12`)를 `parent_chunk_id` 기준으로 중복 제거한 뒤, 최대 1,536자(`public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:50` `PARENT_CHUNK_SIZE = 1536`)의 `c.metadata.parent_text or c.text` 전체를 `[출처 N: fileName (섹션 M)]` 형식으로 LLM에 제공하고 `[출처 N]` 인용을 지시한다(`public-python-server/src/ai_service/prompt/service.py:22-23`, `RAG_QA_DEFAULT_PROMPT`). 반면 `public-python-server/src/ai_service/rag/application/critique_generator_service.py:118-120` (`CritiqueGeneratorService._build_context_summary`)는 `parent_chunk_id` 중복 제거도 하지 않은 채 상위 3개 자식 청크(`chunks[:3]`)의 앞 200자(`c.text[:200]`)만 잘라 전달한다. 그 결과 답변이 4번째 이후 출처나 `parent_text`의 200자 이후 본문을 정확히 인용해도 비평기가 근거를 보지 못해 신뢰도를 부당하게 낮추고 허위 `missing` 항목을 생성하며, 에이전틱 경로에서는 불필요한 2회차 재생성까지 유발한다.
- **`LlmGatewayService` 우회 및 하드코딩 모델 강제 (`__init__`, `_init_structured_model`, `_generate_with_structured_output`)**: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:36-48, 57-81` (`CritiqueGeneratorService.__init__`, `_init_structured_model`, `generate`, `_generate_with_structured_output`)는 `settings.openai_api_key`가 설정되어 있으면 `settings.llm_provider`가 `claude`·`gemini`·`groq`·`ollama`이더라도 `LlmGatewayService`를 우회해 `ChatOpenAI(model="gpt-4o-mini")`를 직접 호출한다. 이 경로는 비용 추적(`CostTrackingService`), 서킷 브레이커(`CircuitBreakerAdapter`), 폴백(`FallbackService`), LangSmith 추적이 모두 누락되며, `_generate_with_structured_output`은 평가 기준 설명도 없고 `result.confidence`의 `[0, 1]` 범위 검증이나 `missing` 정제 없이 `Critique.of(...)` (`public-python-server/src/ai_service/rag/schemas.py:310-320`, `Critique`)로 넘겨 범위 초과 시 예외를 발생시킨다.
- **근거 부재·빈 답변 입력 시 불필요한 LLM 비평 호출**: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:50-63` (`CritiqueGeneratorService.generate`)는 `chunks`가 비어 있거나 `answer`가 공백일 때도 LLM 비평을 호출한다. 특히 에이전틱 경로(`agentic_ask_use_case.py:114, 208`)는 검색 결과가 0건일 때도 `generate(..., chunks=[], ...)`를 호출하므로, 빈 컨텍스트를 받은 비평 LLM이 모델 일반 지식 답변에 임의로 높은 `confidence`를 부여할 위험이 있다.
- **비평 JSON 추출·필드 정규화 취약점 (`_parse_critique`)**: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:122-150` (`CritiqueGeneratorService._parse_critique`)는 탐욕적 정규식 `re.search(r"\{.*\}", raw, re.DOTALL)`을 사용해 응답 앞뒤 설명문에 `{...}` 중괄호가 하나라도 더 섞이면 전체 매칭 구간이 유효하지 않은 JSON이 되어 `0.0` 폴백으로 떨어진다. 또한 `missing` 배열의 빈 문자열·공백 문자열(`""`, `"   "`)과 중복 항목, `nextQuery` 앞뒤 공백이 걸러지지 않아 화면의 `[추가 확인 필요]` 배지(SPEC-075)와 `[지식베이스 근거 검증 완료]` 판정(SPEC-108)을 왜곡한다.

## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/critique_generator_service.py`의 `CritiqueGeneratorService._build_context_summary`가 `AskUseCase._build_rag_messages`·`AgenticAskUseCase._build_messages`와 동일한 규칙으로 `chunks`를 `parent_chunk_id`(없으면 `f"{document_id}:{chunk_index}"`) 기준 첫 등장 순으로 중복 제거하고, `c.metadata.parent_text or c.text` 본문을 `[출처 {i + 1}: {file_name} (섹션 {chunk_index + 1})]\n{text}` 형식으로 조합한다.
- [ ] `_build_context_summary`는 상한 상수(`MAX_CONTEXT_CHUNKS = 12`, `MAX_CHUNK_TEXT_CHARS = 1600`, `MAX_TOTAL_CONTEXT_CHARS = 12000`)를 적용해 정상 크기 부모 청크(1,536자)와 리랭커 상위 결과(최대 12건)는 절단 없이 보존하되, 비정상적으로 긴 청크나 전체 길이 초과 시에는 프롬프트 폭주를 방지하도록 안전하게 절단한다(개별 청크가 `MAX_CHUNK_TEXT_CHARS`를 초과하면 말줄임표 `"..."`를 붙여 자르고, 누적 길이가 `MAX_TOTAL_CONTEXT_CHARS`를 넘으면 이후 청크를 생략하며, 첫 번째 청크 단독으로 초과하는 경우에도 최소 1개 청크는 예산 내로 잘라 포함한다).
- [ ] `CritiqueGeneratorService.__init__`에서 `settings.openai_api_key` 유무로 하드코딩 `ChatOpenAI(model="gpt-4o-mini")`를 생성하는 우회 로직(`_init_structured_model`, `_generate_with_structured_output`)을 제거하고, 모든 비평 LLM 호출이 주입된 `self._llm_gateway.stream(GatewayCallCommand(messages, CRITIQUE_PROMPT_NAME, tenant or DEFAULT_TENANT))` 단일 경로를 통과하도록 통합한다. 기존 생성자 호출 호환성(`CritiqueGeneratorService(llm_gateway, settings)`)은 유지하되 `settings`는 선택적 인자(`Settings | None = None`)로 받는다.
- [ ] `CritiqueGeneratorService.generate`는 `chunks`가 비어 있거나(`not chunks`) `answer`가 비어 있거나 공백만 있는 경우(`not answer or not answer.strip()`) LLM 게이트웨이를 호출하지 않고 즉시 `_fallback_critique()`(`answered=False, missing=[], next_query="", confidence=0.0`)를 반환한다.
- [ ] `CritiqueGeneratorService`의 비평 시스템 프롬프트에 평가 기준(`answered`: `[출처 N]` 컨텍스트 근거 기반 답변 충족 여부, `confidence`: 컨텍스트 사실 근거 일치도 0.0~1.0, `missing`: 답변·컨텍스트에서 누락된 구체적 질문 항목만 기재하고 시스템 상태 문구 금지, `nextQuery`: 보완 검색어 또는 충분 시 `""`, JSON 객체만 출력)을 명시한다.
- [ ] `CritiqueGeneratorService._parse_critique`가 탐욕적 `r"\{.*\}"` 단일 매칭 대신 (1) 마크다운 코드블록(` ```json ... ``` ` 또는 ` ``` ... ``` `) 내부 JSON 객체 우선 탐색 및 (2) `json.JSONDecoder().raw_decode` 기반 `{` 위치 순차 탐색을 통해 앞뒤 부가 텍스트나 추가 `{...}` 중괄호가 포함된 응답에서도 유효한 비평 JSON 객체를 안정적으로 추출하도록 개선한다. (유효한 JSON 객체에 비평 키(`answered`, `missing`, `nextQuery`, `confidence`)가 하나도 없거나 파싱에 실패하면 경고 로그 후 `_fallback_critique()` 반환.)
- [ ] `_parse_critique`에서 `missing` 항목의 앞뒤 공백을 제거(`strip`)하고 빈 문자열을 제외하며 순서를 유지해 중복 제거하고, `nextQuery`의 앞뒤 공백을 제거하며, `confidence`는 `bool`이 아닌 유한 실수(`math.isfinite`)이고 `0 <= confidence <= 1`인 경우에만 반영하고 그 외에는 `0.0`으로 정규화한다.
- [ ] `public-python-server/tests/unit/rag/test_critique_generator_service.py`를 갱신·보강하여 부모 청크 중복 제거·`parent_text` 포함·4번째 이후 출처 보존·길이 상한 절단, `openai_api_key` 설정 시에도 `LlmGatewayService.stream` 단일 경유 검증, 빈 `chunks`/빈 `answer` 조기 폴백, 부가 중괄호 포함 응답 파싱, `missing` 공백·중복 정제 및 `NaN`/`Inf` 정규화를 검증한다.

## 비요구사항 (Out of scope)
- `AskUseCase`, `AgenticAskUseCase`, `AskRequestedConsumer`, `rag_composition.py`의 호출 인터페이스는 변경하지 않는다(`CritiqueGeneratorService(llm_gateway_service, settings)` 및 `generate(question, answer, chunks, tenant)` 계약 유지).
- 다른 보조 LLM 호출처(`HydeService`, `QueryDecomposer`, `ConversationalQueryRewriter`, `RagasEvalService`, `IngestDocumentUseCase`)의 게이트웨이 통합이나 `LlmGatewayService`/`GatewayCallCommand` 스키마 변경은 이번 범위에 포함하지 않는다(열린 PR SPEC-089와의 충돌 방지).
- 프롬프트 인젝션 정제 규칙(`RagContentValidator`), PII 마스킹 규칙(`SecretPiiScanner`), 비용 단가 계산 로직(`CostTrackingService`)은 건드리지 않는다.
- 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다.

## 백엔드
### 수정 대상 파일
- `public-python-server/src/ai_service/rag/application/critique_generator_service.py` (`CritiqueGeneratorService`)
  - 상수 추가: `MAX_CONTEXT_CHUNKS = 12`, `MAX_CHUNK_TEXT_CHARS = 1600`, `MAX_TOTAL_CONTEXT_CHARS = 12_000`, `_CRITIQUE_KEYS = frozenset({"answered", "missing", "nextQuery", "confidence"})`.
  - `__init__(self, llm_gateway: LlmGatewayService, settings: Settings | None = None)`: 직접 `ChatOpenAI`를 초기화하는 `_init_structured_model` 호출을 제거하고 `self._llm_gateway = llm_gateway`만 보관한다. 미사용 `CritiqueOutput`, `IStructuredModel`, `_init_structured_model`, `_generate_with_structured_output` 및 `pydantic` `BaseModel`/`Field`/`SecretStr` 임포트를 정리한다.
  - `generate(self, question, answer, chunks, tenant=None)`: `if not chunks or not answer or not answer.strip(): return self._fallback_critique()` 조기 가드 후 `_generate_with_stream`을 호출한다.
  - `_build_context_summary(chunks)`: `parent_chunk_id or f"{document_id}:{chunk_index}"` 기준 중복 제거 후 최대 `MAX_CONTEXT_CHUNKS`개에 대해 `c.metadata.parent_text or c.text`를 추출하고, `MAX_CHUNK_TEXT_CHARS` 및 `MAX_TOTAL_CONTEXT_CHARS` 범위 안에서 `[출처 {i + 1}: {file_name} (섹션 {chunk_index + 1})]\n{body}` 블록을 `"\n\n"`으로 결합한다.
  - `_generate_with_stream`: 근거 기반 평가 기준이 포함된 시스템 프롬프트와 `질문`·`컨텍스트`·`답변` 사용자 프롬프트로 `self._llm_gateway.stream(GatewayCallCommand(messages, CRITIQUE_PROMPT_NAME, tenant or DEFAULT_TENANT))`를 호출한다.
  - `_parse_critique`: `_extract_json_dict(raw)` 헬퍼(코드 펜스 우선 + `json.JSONDecoder().raw_decode` 순차 스캔, `_CRITIQUE_KEYS` 교집합 존재 객체 우선 선택)로 JSON 딕셔너리를 추출하고, `missing` 공백 제거·빈 문자열 제외·순서 보존 중복 제거, `nextQuery` 공백 제거, `confidence` `math.isfinite` 및 `[0, 1]` 범위 검증을 수행한다.

### 테스트 추가·검증 대상
- `public-python-server/tests/unit/rag/test_critique_generator_service.py`
  - `parent_text`(1,000자 이상)가 있는 청크와 5개 이상 고유 부모 청크 전달 시 `LlmGatewayService.stream`으로 전달된 프롬프트에 `[출처 1: ...]`~`[출처 5: ...]`와 200자 이후 본문이 모두 포함되는지 검증한다.
  - 동일 `parent_chunk_id`를 공유하는 자식 청크 3건과 다른 부모 청크 1건이 입력될 때 중복 부모가 1건으로 합쳐지고 두 번째 고유 부모가 누락되지 않는지 검증한다.
  - `MAX_CHUNK_TEXT_CHARS`(1,600자) 및 `MAX_TOTAL_CONTEXT_CHARS`(12,000자) 초과 시 안전 절단 동작을 검증한다.
  - `Settings(openai_api_key="sk-test-key", llm_provider="ollama")`처럼 OpenAI 키가 존재하더라도 `ChatOpenAI`를 호출하지 않고 `LlmGatewayService.stream`으로 `feature="rag-critique"`와 지정 `tenant`가 전달되는지 검증한다.
  - 경계 케이스: `chunks=[]`, `answer=""`, `answer="   "` 입력 시 `llm_gateway.stream`이 호출되지 않고 `_fallback_critique()`(`confidence=0.0, answered=False, missing=[], next_query=""`)가 반환되는지 검증한다.
  - 파싱 강건성: 앞뒤 설명문에 `{예시}` 등 부가 중괄호가 포함된 응답, 코드블록 외부 부가 텍스트 포함 응답, `missing: ["  조항 A ", "", "   ", "조항 A", "조항 B"]`, `nextQuery: "  추가 검색어  "`, `confidence: float("nan")` / `float("inf")` / `True`, 비평 키가 전혀 없는 `{}` 또는 `{"note": "ok"}` 응답을 검증한다.

## 수용 기준 (Acceptance Criteria)
- Given `parent_text`가 800자이고 200자 이후에 핵심 수치("연차 15일")가 포함된 청크 5건(서로 다른 `parent_chunk_id`)으로 생성된 답변을 평가할 때
  When `CritiqueGeneratorService.generate`가 실행되면
  Then `LlmGatewayService.stream`에 전달되는 사용자 프롬프트에 `[출처 1:`부터 `[출처 5:`까지 모든 고유 출처와 200자 이후 핵심 수치("연차 15일")가 누락 없이 포함된다.
- Given 동일한 `parent_chunk_id`를 공유하는 자식 청크 3건과 다른 부모 청크 1건(총 4건)이 검색 결과로 전달될 때
  When `CritiqueGeneratorService._build_context_summary`가 컨텍스트를 구성하면
  Then 동일 부모 청크는 1건(`[출처 1: ...]`)으로 중복 제거되고 4번째 청크가 `[출처 2: ...]`로 포함되어 모든 고유 부모 근거가 보존된다.
- Given `Settings(openai_api_key="sk-live-key", llm_provider="claude")`로 `CritiqueGeneratorService`를 초기화했을 때
  When `generate(question, answer, chunks, tenant="acme")`를 호출하면
  Then `ChatOpenAI` 직접 호출 없이 주입된 `LlmGatewayService.stream`이 `feature="rag-critique"`, `tenant="acme"`인 `GatewayCallCommand`로 1회 호출된다.
- Given 경계 케이스로 검색 청크가 비어 있거나(`chunks=[]`) 생성 답변이 공백(`answer="   "`)일 때
  When `CritiqueGeneratorService.generate`를 호출하면
  Then `LlmGatewayService.stream`을 호출하지 않고 즉시 `answered=False`, `confidence=0.0`, `missing=[]`, `next_query=""`를 반환한다.
- Given 경계 케이스로 LLM이 앞뒤 설명문에 별도 중괄호(`참고 {초안}입니다. {"answered": true, "missing": ["  세부 조항 ", "", "세부 조항"], "nextQuery": "  세부 조항  ", "confidence": 0.88} 확인 {끝}`)를 섞어 응답했을 때
  When `CritiqueGeneratorService._parse_critique`가 응답을 파싱하면
  Then 폴백(`0.0`)으로 떨어지지 않고 `answered=True`, `confidence=0.88`, `missing=["세부 조항"]`, `next_query="세부 조항"`을 정상 추출한다.
- Given 경계 케이스로 LLM이 비평 키가 없는 JSON(`{"status": "ok"}`)이나 `confidence`가 `true`·`NaN`·`1.5`·음수인 JSON을 반환했을 때
  When `CritiqueGeneratorService._parse_critique`가 응답을 파싱하면
  Then 예외를 발생시키지 않고 비평 키 부재 시 `_fallback_critique()`를 반환하며, 잘못된 `confidence` 값은 `0.0`으로 안전하게 정규화한다.
- Given 경계 케이스로 단일 청크 본문이 3,000자이거나 고유 부모 청크 12건의 합산 길이가 12,000자를 초과할 때
  When `CritiqueGeneratorService._build_context_summary`를 실행하면
  Then 개별 청크 본문은 `MAX_CHUNK_TEXT_CHARS`(1,600자) 이내(`"..."` 포함)로 제한되고 전체 요약 길이도 상한(`MAX_TOTAL_CONTEXT_CHARS`)을 초과하지 않으면서 최소 1개 이상의 출처를 반환한다.

## 참고
- 고쳐야 할 자리(핵심 대상): `public-python-server/src/ai_service/rag/application/critique_generator_service.py:31-159` (`CritiqueGeneratorService.__init__`, `_init_structured_model`, `generate`, `_generate_with_structured_output`, `_generate_with_stream`, `_build_context_summary`, `_parse_critique`, `_fallback_critique`)
- 호출 입구(단순 RAG): `public-python-server/src/ai_service/rag/application/ask_use_case.py:195-220, 288-309` (`AskUseCase._critique_meta`, `AskUseCase._build_rag_messages`)
- 호출 입구(에이전틱 RAG): `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:207-210, 297-317` (`AgenticAskUseCase.execute`, `AgenticAskUseCase._build_messages`)
- 조립 루트(생성자 시그니처 호환 기준): `public-python-server/src/ai_service/rag/rag_composition.py:151` (`build_rag_composition`)
- 관련 상수 및 도메인 불변식: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:50` (`PARENT_CHUNK_SIZE`), `public-python-server/src/ai_service/rag/application/hybrid_search_use_case.py:13` (`DEFAULT_RERANKER_TOP_N`), `public-python-server/src/ai_service/rag/schemas.py:310-333` (`Critique`), `public-python-server/src/ai_service/prompt/service.py:21-26` (`RAG_QA_DEFAULT_PROMPT`)
- 기존 단위 테스트: `public-python-server/tests/unit/rag/test_critique_generator_service.py:1-137`
