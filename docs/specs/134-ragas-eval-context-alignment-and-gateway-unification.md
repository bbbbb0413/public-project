---
id: SPEC-134
title: RAGAS 품질 평가 원문 근거 컨텍스트 일치화·LLM 게이트웨이 단일화 및 평가 방식(evalMode) 영속화
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 답변·근거 컨텍스트 기반의 RAGAS 품질 평가 영속화(SPEC-092), 비평 컨텍스트 일치화·LLM 게이트웨이 단일화(SPEC-131), 보조 LLM 호출 게이트웨이 단일화(SPEC-132), 에이전틱 다회차 누적 컨텍스트 정합화(SPEC-133)를 순차적으로 배송해 왔다. 이 개선은 RAGAS 품질 평가 경로에 마지막으로 남아 있는 300자 스니펫 왜곡, `ChatOpenAI` 직접 호출 우회, 평가 방식(`evalMode`) 누락 결함을 바로잡아 답변 신뢰성을 판단하는 품질 지표 자체를 믿을 수 있게 만든다.
현재 RAGAS 품질 평가 파이프라인(`public-server/apps/gateway/src/ai/proxy/observability-proxy.controller.ts:13-20` `ObservabilityProxyController.getEvals` -> `public-python-server/src/ai_service/observability/router.py:16-22` `get_evals` 및 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:284-306` `AskRequestedConsumer._process`)에는 이미 배송된 SPEC-092와 SPEC-131·132의 성과를 매 정상 질의마다 훼손하는 세 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:286-298` (`AskRequestedConsumer._process`)는 RAGAS 평가용 `RagasEvalPayload.contexts`에 LLM이 실제 참조한 전체 부모 컨텍스트(`parent_text or text`) 대신 300자로 절단된 `sources[i]["snippet"]`만 전달한다. 실제 답변 생성 경로인 `public-python-server/src/ai_service/rag/application/ask_use_case.py:38, 298-309, 330-334` (`AskUseCase._build_rag_messages`, `_format_snippet`)과 `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:38, 139-147, 332-343` (`AgenticAskUseCase.execute`, `_build_messages`)는 부모 청크 중복 제거 후 `c.metadata.parent_text or c.text` 전체를 LLM 프롬프트에 넣지만, `__SOURCES:` 페이로드의 `snippet`은 300자로 자르기 때문이다. 그 결과 300자 이후 본문을 근거로 작성된 정확한 답변도 RAGAS 평가에서 근거 없는 환각(`faithfulness` 하락)으로 왜곡 채점된다.
둘째, `public-python-server/src/ai_service/observability/service.py:28-69` (`RagasEvalService.__init__`, `_build_llm_eval`)가 `LlmGatewayService`를 우회해 `ChatOpenAI(model="gpt-4o-mini")`와 `settings.openai_api_key`를 직접 하드코딩한다. `public-python-server/src/ai_service/rag/rag_composition.py:95, 186-188` (`build_rag_composition`)에서 `llm_gateway_service`를 이미 조립하고도 `RagasEvalService(ragas_repo, settings)`에 주입하지 않는다. 이로 인해 기본 프로바이더인 Ollama(`public-python-server/src/ai_service/core/config.py:12`, `Settings.llm_provider`)나 Claude·Gemini·Groq 환경에서는 `ragas_llm_eval_enabled=True`로 설정해도 LLM 평가가 아예 실행되지 않고, OpenAI 키가 있는 경우에도 비용 집계(`llm_cost_logs`)·폴백 체인·서킷 브레이커·LangSmith 추적이 모두 누락된다.
셋째, `public-python-server/src/ai_service/observability/service.py:16, 71-92, 139-142` (`RagasEvalService.evaluate`, `_score_context_precision`)는 실제 LLM 심판 결과인지 `context_precision=0.5`(`NEUTRAL_CONTEXT_PRECISION`) 고정 휴리스틱 폴백 결과인지를 전혀 구분해 저장하지 않는다. `public-python-server/src/ai_service/observability/schemas.py:15-58` (`RagasEvaluation`, `RagasEvaluationOut`)과 `public-python-server/src/ai_service/observability/repository.py:14-43` (`RagasEvaluationRepository.persist`, `find_recent`)에 평가 방식 필드가 없어, 조회 API 소비자나 관리자가 화면의 `50%` 정밀도 점수를 실제 LLM 평가로 오인하게 된다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py`에 `ContextsCallback = Callable[[list[str]], Awaitable[None] | None]` 타입 별칭을 정의하고, `AgenticAskCommand`와 `public-python-server/src/ai_service/rag/application/ask_command.py`의 `AskCommand`에 선택적 필드 `on_contexts: ContextsCallback | None = None`을 추가한다(기본값 `None`으로 기존 호출과 100% 호환 유지).
- [ ] `AskUseCase.execute` (`public-python-server/src/ai_service/rag/application/ask_use_case.py`)는 하이브리드 검색 직후(L1/L2 캐시 히트 조기 반환보다 앞 시점) 검색된 청크들에서 부모 키(`parent_chunk_id` 또는 `f"{document_id}:{chunk_index}"`) 기준 중복을 제거하고 최대 12개 청크(`MAX_EVAL_CONTEXT_CHUNKS = 12`)의 `parent_text or text`를 추출해 `SecretPiiScanner.mask`로 마스킹 및 청크당 최대 1,600자(`MAX_EVAL_CONTEXT_CHARS = 1600`, 초과 시 `...` 말줄임표)로 절단한 뒤 `command.on_contexts`로 전달한다. 검색 청크가 없으면 빈 리스트 `[]`를 전달하며, 기존 스트림 yield 순서(`__REWRITTEN_QUERY`, `__SOURCES`, 토큰, `__CONFIDENCE`)는 일절 변경하지 않는다.
- [ ] `AgenticAskUseCase.execute` (`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`)는 각 회차에서 `accumulated_chunk_list`(`score` 내림차순 정렬된 다회차 누적 청크)가 갱신될 때(또는 1회차에서 누적 청크가 비어 있을 때) 동일한 부모 중복 제거·PII 마스킹·길이 상한 규칙으로 평가 컨텍스트 리스트를 생성해 `command.on_contexts`로 전달한다. `on_contexts` 콜백 내부에서 예외가 발생해도 경고 로그만 남기고 질의 스트리밍은 중단하지 않는다.
- [ ] `AskRequestedConsumer._process` (`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`)는 단순·에이전틱 경로 모두에 `on_contexts` 콜백을 전달해 최신 평가 컨텍스트를 수집하고, `RagasEvalPayload.contexts`에 `eval_contexts`(수집된 경우 빈 리스트 포함 그대로 사용)를 전달한다. 기존 목(mock) 스트림이나 하위 호환 호출처럼 `on_contexts`가 한 번도 호출되지 않은 경우(`eval_contexts is None`)에만 기존 `sources[i]["snippet"]` 추출로 안전하게 폴백한다.
- [ ] `public-python-server/src/ai_service/observability/schemas.py`에 평가 방식 상수(`EVAL_MODE_LLM = "llm"`, `EVAL_MODE_HEURISTIC = "heuristic"`, `EVAL_MODE_UNKNOWN = "unknown"`)를 정의하고, `RagasEvaluation` 도메인 객체에 `eval_mode: str = EVAL_MODE_HEURISTIC`, `RagasEvaluationOut` 응답 DTO에 `eval_mode: str = Field(default=EVAL_MODE_HEURISTIC, alias="evalMode")`를 추가하며 `RagasEvaluationOut.from_domain`에서 이를 매핑한다.
- [ ] `public-python-server/src/ai_service/observability/repository.py`의 `RagasEvaluationRepository.persist`는 MongoDB `ragas_evaluations` 문서에 `"evalMode": evaluation.eval_mode`를 저장하고, `find_recent`는 `r.get("evalMode") or EVAL_MODE_UNKNOWN`으로 복원해 `evalMode` 키가 없거나 `None`/빈 문자열인 기존 레거시 문서도 오류 없이 `"unknown"`으로 안전하게 처리한다.
- [ ] `public-python-server/src/ai_service/observability/service.py`의 `RagasEvalService.__init__`에서 `ChatOpenAI("gpt-4o-mini")` 직접 생성과 `settings.openai_api_key` 의존성을 제거하고, 선택적 매개변수 `llm_gateway: LlmGatewayService | Any | None = None`을 받도록 변경한다(기존 `llm_eval: LlmEvalFn | None = None` 테스트 주입 시그니처 유지).
  - `llm_eval`이 직접 주입된 경우 이를 우선 사용한다.
  - `llm_eval is None`이고 `settings.ragas_llm_eval_enabled`가 `True`이며 `llm_gateway is not None`인 경우, `llm_gateway.stream(GatewayCallCommand(messages=..., feature="ragas-eval", tenant="default"))`를 통해 평가 프롬프트를 호출하고 JSON 응답을 파싱하는 내부 평가기를 생성한다.
  - `settings.ragas_llm_eval_enabled`가 `True`이지만 `llm_gateway is None`인 경우 경고 로그를 남기고 외부 SDK를 우회 호출하지 않고 휴리스틱 평가로 동작한다.
- [ ] `RagasEvalService`의 LLM 응답 파싱 로직은 순수 JSON, 마크다운 코드블록(```` ```json ... ``` ````), 앞뒤 설명 텍스트가 섞인 JSON 응답을 모두 추출하며 `faithfulness`, `answerRelevancy`/`answer_relevancy`, `contextPrecision`/`context_precision` 세 필드가 모두 유한한 숫자(`bool` 제외, `0.0 <= score <= 1.0`)일 때만 유효한 `RagasScores`로 인정한다. 누락·타입 오류·범위 이탈·비유한(`NaN`/`Inf`)·파싱 실패 시 `ValueError`를 발생시켜 `evaluate`가 안전하게 휴리스틱 폴백으로 전환되도록 한다.
- [ ] `RagasEvalService.evaluate`는 `_score_llm` 성공 시 `eval_mode="llm"`으로 저장하고, `self._llm_eval is None`이거나 `_score_llm` 실행 중 예외(`asyncio.CancelledError` 제외 — 취소 예외는 그대로 재전파)가 발생해 `_score_heuristic`으로 폴백한 경우 `eval_mode="heuristic"`으로 저장한다.
- [ ] `public-python-server/src/ai_service/rag/rag_composition.py`의 `build_rag_composition`에서 `RagasEvalService(ragas_repo, settings, llm_gateway=llm_gateway_service)`로 공용 `LlmGatewayService` 인스턴스를 주입한다.
- [ ] 단위 테스트를 추가·갱신하여 원문 부모 컨텍스트 전달·중복 제거·PII 마스킹·길이 상한·레거시 스니펫 폴백, `LlmGatewayService` 단일화(`feature="ragas-eval"`), JSON 파싱 강건화·범위 검증·취소 전파, `evalMode`(`llm`/`heuristic`/`unknown`) 저장·복원·직렬화 및 `build_rag_composition` 주입을 모두 검증한다.
## 비요구사항 (Out of scope)
- 프론트엔드(`public-front/src/components/admin/RagasEvalPanel.tsx`) UI 변경(`evalMode` 배지 표시 등)과 게이트웨이(`public-server`) 코드는 이번 범위에 포함하지 않는다(`ObservabilityProxyController.getEvals`가 응답 JSON을 그대로 프록시하므로 하위 호환성이 유지되며, 대기 중인 프론트 스펙들과의 충돌을 피한다).
- RAGAS 휴리스틱 점수 산식(`_score_faithfulness`, `_score_answer_relevancy`, `_score_context_precision`) 자체의 알고리즘 교체나 새로운 평가 지표 추가는 하지 않는다.
- `AskRequestedConsumer`의 RAGAS 비동기 실행 구조나 Kafka 역직렬화 예외 격리(`SPEC-126` 범위)는 변경하지 않는다.
- `SecretPiiScanner`의 마스킹 정규식 규칙 자체와 `LlmGatewayService` 내부 폴백/서킷브레이커/비용 산식 로직은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py`
  - `ContextsCallback = Callable[[list[str]], Awaitable[None] | None]` 정의 및 `AgenticAskCommand`에 `on_contexts: ContextsCallback | None = None` 필드 추가.
- `public-python-server/src/ai_service/rag/application/ask_command.py`
  - `ContextsCallback` 임포트 및 `AskCommand`에 `on_contexts: ContextsCallback | None = None` 필드 추가.
- `public-python-server/src/ai_service/rag/application/ask_use_case.py`
  - 상수 `MAX_EVAL_CONTEXT_CHUNKS = 12`, `MAX_EVAL_CONTEXT_CHARS = 1600` 정의.
  - 헬퍼 `_build_eval_contexts(chunks)`(부모 키 중복 제거, 최대 12건, `parent_text or text` 추출, `self._secret_pii_scanner.mask` 적용, 1,600자 상한 절단, 공백 제거) 및 예외 격리 헬퍼 `_emit_contexts(callback, contexts)` 추가.
  - `AskUseCase.execute`에서 `hybrid_result.chunks` 확보 직후(L1/L2 캐시 조회 이전) `await self._emit_contexts(command.on_contexts, self._build_eval_contexts(chunks))` 호출.
- `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`
  - 상수 `MAX_EVAL_CONTEXT_CHUNKS = 12`, `MAX_EVAL_CONTEXT_CHARS = 1600` 및 헬퍼 `_build_eval_contexts`, `_emit_contexts` 추가.
  - `AgenticAskUseCase.execute`에서 `sources_updated`가 참이거나 `iteration == 1 and not accumulated_chunk_list`인 경우 `accumulated_chunk_list` 기준으로 `await self._emit_contexts(command.on_contexts, self._build_eval_contexts(accumulated_chunk_list))` 호출.
- `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`
  - `AskRequestedConsumer._process`에 `eval_contexts: list[str] | None = None` 및 `on_contexts` 콜백을 추가해 `AgenticAskCommand`와 `AskCommand`에 주입.
  - RAGAS 평가 호출 시 `context_texts = eval_contexts if eval_contexts is not None else [s["snippet"] for s in (sources or []) if isinstance(s, dict) and s.get("snippet")]` 사용.
- `public-python-server/src/ai_service/observability/schemas.py`
  - `EVAL_MODE_LLM = "llm"`, `EVAL_MODE_HEURISTIC = "heuristic"`, `EVAL_MODE_UNKNOWN = "unknown"` 상수 정의 및 `__all__` 노출.
  - `RagasEvaluation.eval_mode: str = EVAL_MODE_HEURISTIC` 추가.
  - `RagasEvaluationOut.eval_mode: str = Field(default=EVAL_MODE_HEURISTIC, alias="evalMode")` 추가 및 `from_domain` 매핑.
- `public-python-server/src/ai_service/observability/repository.py`
  - `RagasEvaluationRepository.persist`: `"evalMode": evaluation.eval_mode` 저장.
  - `RagasEvaluationRepository.find_recent`: `eval_mode=r.get("evalMode") or EVAL_MODE_UNKNOWN` 복원.
- `public-python-server/src/ai_service/observability/service.py`
  - `RAGAS_EVAL_FEATURE = "ragas-eval"`, `DEFAULT_TENANT = "default"` 상수 정의.
  - `RagasEvalService.__init__(self, repo, settings, llm_eval=None, llm_gateway=None)`: `ChatOpenAI` 하드코딩 제거, `settings.ragas_llm_eval_enabled` 및 `llm_gateway` 존재 시 `_build_gateway_llm_eval(llm_gateway)` 구성.
  - `_build_gateway_llm_eval` 및 `_parse_llm_scores`: 시스템 프롬프트에 순수 JSON 출력 형식(`{"faithfulness": float, "answerRelevancy": float, "contextPrecision": float}`) 명시, `llm_gateway.stream(GatewayCallCommand(messages=..., feature=RAGAS_EVAL_FEATURE, tenant=DEFAULT_TENANT))` 호출, 코드블록/본문 내 JSON 스캔 및 camelCase/snake_case 키·유한 `[0.0, 1.0]` 범위 검증.
  - `RagasEvalService.evaluate`: `asyncio.CancelledError`는 재전파하고, LLM 평가 성공 시 `eval_mode=EVAL_MODE_LLM`, 비활성/예외 폴백 시 `eval_mode=EVAL_MODE_HEURISTIC`으로 영속화.
- `public-python-server/src/ai_service/rag/rag_composition.py`
  - `build_rag_composition`: `RagasEvalService(ragas_repo, settings, llm_gateway=llm_gateway_service)` 주입.
- 단위 테스트
  - `public-python-server/tests/unit/observability/test_ragas_eval_service.py`: `llm_gateway` 단일화 호출(`feature="ragas-eval"`, `openai_api_key=None` + `llm_provider="ollama"` 환경 포함), 코드블록·snake_case·camelCase JSON 파싱, 범위 초과/NaN/bool/깨진 JSON 폴백 시 `eval_mode="heuristic"` 기록, LLM 성공 시 `eval_mode="llm"` 기록, `asyncio.CancelledError` 전파, `ragas_llm_eval_enabled=True` & `llm_gateway=None` 안전 폴백 검증.
  - `public-python-server/tests/unit/observability/test_ragas_evaluation_repository.py`, `test_ragas_schemas.py`: `evalMode` 저장·복원, 레거시 문서(`evalMode` 누락/`None`/빈 문자열) `"unknown"` 복원, `RagasEvaluationOut` alias 직렬화 검증.
  - `public-python-server/tests/unit/rag/test_ask_use_case.py`, `test_agentic_ask_use_case.py`, `test_ask_requested_consumer_ragas.py`, `test_rag_composition_critique.py`: 300자 초과 `parent_text` 원문 컨텍스트 전달·부모 중복 제거·PII 마스킹·1,600자 절단·빈 청크 `[]` 전달·캐시 히트 경로 전달·에이전틱 다회차 누적 컨텍스트 갱신·`on_contexts` 미호출 시 기존 `snippet` 폴백·`build_rag_composition`의 `llm_gateway` 주입 검증.
## 수용 기준 (Acceptance Criteria)
- Given `settings.llm_provider="ollama"`, `settings.openai_api_key=None`, `settings.ragas_llm_eval_enabled=True` 환경에서 `RagasEvalService`에 `llm_gateway`가 주입되었을 때
  When `RagasEvalService.evaluate(payload)`가 호출되고 `llm_gateway.stream`이 유효한 JSON(`{"faithfulness": 0.92, "answerRelevancy": 0.88, "contextPrecision": 0.81}`)을 반환하면
  Then `ChatOpenAI`를 직접 호출하지 않고 `llm_gateway.stream`이 `feature="ragas-eval"`로 1회 호출되며, 저장된 `RagasEvaluation`에 해당 3개 점수와 `eval_mode="llm"`이 기록된다.
- Given `llm_gateway.stream`이 마크다운 코드블록(```` ```json\n{"faithfulness": 0.8, "answer_relevancy": 0.7, "context_precision": 0.6}\n``` ````)을 반환할 때
  When `RagasEvalService.evaluate(payload)`가 실행되면
  Then snake_case 키와 코드블록을 정상 파싱해 `faithfulness=0.8`, `answer_relevancy=0.7`, `context_precision=0.6`, `eval_mode="llm"`으로 저장한다.
- Given `llm_gateway.stream`이 파싱 불가 텍스트, 필수 점수 누락, `bool` 값(`true`), 범위 이탈(`1.5` 또는 `-0.1`), 또는 연결 예외를 반환할 때(경계 케이스)
  When `RagasEvalService.evaluate(payload)`가 실행되면
  Then 예외로 실패하지 않고 경고 로그를 남긴 뒤 휴리스틱 점수로 폴백하며 `eval_mode="heuristic"`으로 영속화한다.
- Given `RagasEvalService.evaluate(payload)` 실행 중 `llm_gateway.stream`에서 `asyncio.CancelledError`가 발생할 때(경계 케이스)
  When 태스크가 취소되면
  Then 휴리스틱 폴백으로 삼키지 않고 `asyncio.CancelledError`를 그대로 전파한다.
- Given `AskUseCase` 또는 `AgenticAskUseCase`가 500자 길이의 `parent_text`(개인정보 전화번호 포함)와 동일 `parent_chunk_id`를 공유하는 중복 청크를 검색했을 때
  When `AskRequestedConsumer._process`가 정상 답변을 완료하고 `RagasEvalService.evaluate`를 호출하면
  Then `RagasEvalPayload.contexts`에는 300자로 잘린 `snippet` 대신 중복 제거되고 PII가 마스킹된 500자 `parent_text`가 전달되며, SSE로 전송되는 `sources`와 스트림 토큰 순서는 기존과 동일하게 유지된다.
- Given 검색 결과가 0건(`chunks=[]`)인 질의가 완료되었을 때(경계 케이스)
  When `AskUseCase.execute`와 `AskRequestedConsumer._process`가 실행되면
  Then `on_contexts`에 빈 리스트 `[]`가 전달되고 `RagasEvalPayload.contexts == []`로 평가가 수행된다.
- Given `on_contexts`를 호출하지 않는 레거시 또는 목 스트림이 `__SOURCES:`만 방출할 때(경계 케이스)
  When `AskRequestedConsumer._process`가 완료되면
  Then 기존과 동일하게 `sources`의 `snippet` 목록으로 폴백해 `RagasEvalPayload.contexts`에 전달한다.
- Given MongoDB `ragas_evaluations` 컬렉션에 `evalMode` 필드가 없거나 `None`인 과거 문서와 `evalMode: "llm"`인 신규 문서가 함께 존재할 때(경계 케이스)
  When `RagasEvaluationRepository.find_recent`와 `RagasEvaluationOut.from_domain`이 실행되면
  Then 과거 문서는 `eval_mode="unknown"`(`"evalMode": "unknown"`), 신규 문서는 `eval_mode="llm"`(`"evalMode": "llm"`)으로 오류 없이 복원·직렬화된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/observability/service.py:16-92` (`RagasEvalService.__init__`, `_build_llm_eval`, `evaluate`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/observability/schemas.py:15-58` (`RagasEvaluation`, `RagasEvaluationOut`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/observability/repository.py:14-43` (`RagasEvaluationRepository.persist`, `find_recent`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/rag_composition.py:95, 186-188` (`build_rag_composition`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:158-190, 284-306` (`AskRequestedConsumer._process`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_command.py:7-15` (`AskCommand`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py:7-21` (`ProgressCallback`, `AgenticAskCommand`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:38, 99-147, 298-309, 330-334` (`AskUseCase.execute`, `_build_rag_messages`, `_format_snippet`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:38, 119-147, 332-343` (`AgenticAskUseCase.execute`, `_build_messages`)
- 관련 정의나 기존 구현: `public-python-server/src/ai_service/observability/router.py:16-22` (`get_evals`)
- 관련 정의나 기존 구현: `public-server/apps/gateway/src/ai/proxy/observability-proxy.controller.ts:13-20` (`ObservabilityProxyController.getEvals`)
- 관련 정의나 기존 구현: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:17-52, 118-160` (`CritiqueGeneratorService._build_context_summary`, `_extract_json_dict`)
- 관련 정의나 기존 구현: `public-python-server/src/ai_service/core/config.py:12, 37` (`Settings`)
- 관련 정의나 기존 구현: `public-python-server/tests/unit/observability/test_ragas_eval_service.py`, `public-python-server/tests/unit/observability/test_ragas_evaluation_repository.py`, `public-python-server/tests/unit/rag/test_ask_requested_consumer_ragas.py`
