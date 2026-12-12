---
id: SPEC-130
title: 단순 RAG 후속 질문 비평 기준 정정 및 실시간 진행 단계(문맥 재작성·답변 검토) 이벤트 발행
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---

## 배경 / 문제
제품 방향("답변을 믿을 수 있게 만든다")에 직접 맞닿아 있으며, 이미 배송된 단순 RAG 비평 연동(SPEC-112), 대화 맥락 재작성 검색어 투명성(SPEC-117), 추론 진행 상태 노출(SPEC-005), 근거 검증 완료 배지(SPEC-108)의 성과가 가장 사용 빈도가 높은 **단순 RAG 경로(`AskUseCase`)**에서 일부 유실되는 결함을 바로잡는다.

`public-python-server/src/ai_service/rag/application/query_complexity_router.py:13-20` (`QueryComplexityRouter.route`)에 따라 비교·원인 분석 키워드나 10어절 이상이 아닌 일반 질의 대부분은 단순 RAG 경로로 실행된다. 이 경로의 입구인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:171-229` (`AskRequestedConsumer._process`)와 실행 본체인 `public-python-server/src/ai_service/rag/application/ask_use_case.py:77-200` (`AskUseCase.execute`, `AskUseCase._critique_meta`)에는 다음 세 가지 결함이 남아 있다.

- **후속 질문 비평 시 문맥이 제거된 원문 질문을 전달해 신뢰도·누락 판정이 왜곡된다**: `public-python-server/src/ai_service/rag/application/ask_use_case.py:86-93` (`AskUseCase.execute`)에서 대화 이력이 있는 후속 질문을 `ConversationalQueryRewriter.rewrite`로 독립 질문(`search_question`, 예: `"산업안전보건법 적용 대상"`)으로 재작성해 검색하지만, 정작 답변 비평을 호출하는 세 지점(`public-python-server/src/ai_service/rag/application/ask_use_case.py:138` L1 캐시 적중, `:148-150` L2 시맨틱 캐시 적중, `:175` 신규 생성) 모두 재작성된 `search_question`이 아니라 대명사·생략 표현이 그대로인 `command.question`(예: `"그건 얼마야?"`, `"예외는 없어?"`)을 `self._critique_meta(...)`에 넘긴다. `public-python-server/src/ai_service/rag/application/critique_generator_service.py:50-116` (`CritiqueGeneratorService.generate`)은 대화 이력 없이 `(question, answer, chunks)`만으로 근거 일치성을 평가하므로, 에이전틱 경로(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:208-210`, `AgenticAskUseCase.execute`)가 SPEC-079에서 `search_question`을 전달하도록 고친 것과 달리 단순 경로 후속 질문은 비평 신뢰도가 하락하거나 엉뚱한 `missing` 항목이 생성된다.
- **단순 RAG 비평 대기 시간 동안 `critiquing` 진행 이벤트가 전혀 발행되지 않는다**: SPEC-112로 `AskUseCase`가 답변 생성 완료 뒤 `CritiqueGeneratorService.generate` LLM 호출을 수행하게 되었으나, `public-python-server/src/ai_service/rag/application/ask_command.py:5-12` (`AskCommand`)에는 진행 콜백(`on_progress`)이 없고 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:175-225` (`AskRequestedConsumer._process`)는 `searching`과 `generating` 두 단계만 발행한다. 그 결과 모든 단순 질의에서 마지막 토큰 출력이 끝난 뒤 1~4초간 비평 LLM 응답을 기다리는 동안 화면이 `"답변을 생성하는 중"`에 멈춘 것처럼 보여 사용자가 응답 중단으로 오해하고 취소할 위험이 크다. 프론트엔드 `public-front/src/components/AiService.tsx:99-104` (`PHASE_LABELS`)는 이미 `critiquing: '답변을 검토하고 평가하는 중'`을 지원한다.
- **단순 RAG 후속 질문의 문맥 재작성 검색어(`rewrittenQuery`)가 검색 진행 이벤트로 전달되지 않는다**: `public-python-server/src/ai_service/rag/application/ask_use_case.py:94-95` (`AskUseCase.execute`)가 하이브리드 검색 직전에 `__REWRITTEN_QUERY:{search_question}`을 방출하지만, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:202-203` (`AskRequestedConsumer._process`)은 이를 변수 `last_rewritten_query`에만 저장하고 `publish_progress`를 호출하지 않는다. 프론트엔드 `public-front/src/api/ai.ts:273-280` (`AgentProgress`)과 `public-front/src/components/AiService.tsx:2614-2624` (`AiService`)는 `currentProgress.rewrittenQuery`가 전달되면 `[문맥 반영 검색: "..."]` 배지를 실시간 표시하도록 SPEC-117에서 이미 구현돼 있으나 단순 경로에서는 스트리밍 중 한 번도 표시되지 않는다.

## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/ask_command.py`의 `AskCommand` 데이터클래스에 선택적 진행 콜백 필드 `on_progress: ProgressCallback | None = None`을 추가한다(`ProgressCallback`은 `agentic_ask_command.py`와 동일한 `Callable[[dict[str, Any]], Awaitable[None] | None]` 규약을 재사용하며 기존 위치·키워드 인자 호출과 하위 호환성을 유지한다).
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase.execute`에서 비평을 호출하는 모든 경로(L1 캐시 적중 `:138`, L2 시맨틱 캐시 적중 `:148-150`, 신규 LLM 생성 `:175`)에서 원문 `command.question` 대신 문맥 재작성이 반영된 `search_question`을 `self._critique_meta(...)`에 전달한다. (후속 질문이 아니거나 재작성이 일어나지 않은 경우 `search_question == command.question`이므로 기존 동작과 동일하다.)
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase._critique_meta`에 선택적 매개변수 `on_progress: ProgressCallback | None = None`을 추가하고, `self._critique_generator is not None`인 경우 `self._critique_generator.generate(...)` 호출 직전에 `{"iteration": 0, "phase": "critiquing"}` 진행 이벤트를 콜백으로 발행한다.
- [ ] `AskUseCase`의 진행 콜백 호출 헬퍼(`_emit_progress`)는 동기·비동기 콜백을 모두 지원(`inspect.isawaitable`)하며, 콜백 실행 중 예외가 발생하더라도 경고 로그(`logger.warning`)만 남기고 비평 및 응답 스트림 완료 흐름을 중단시키지 않는다.
- [ ] 검색된 청크가 0건(`not chunks`)이거나 `self._critique_generator is None`이어서 실제 비평 LLM 호출이 수행되지 않는 경우에는 `phase: "critiquing"` 진행 이벤트를 발행하지 않는다.
- [ ] `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`의 `AskRequestedConsumer._process` 단순 RAG 분기에서 `AskCommand` 생성 시 `on_progress` 콜백(`await self._publisher.publish_progress(message.job_id, data)`)을 전달하여 `AskUseCase`가 발행하는 `critiquing` 진행 이벤트가 Redis Streams로 중계되도록 한다.
- [ ] `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py`의 `AskRequestedConsumer._process`에서 `_REWRITTEN_QUERY_PREFIX` 청크를 수신했을 때, 추출된 재작성 검색어(`last_rewritten_query`)가 공백이 아닌 유효한 문자열이고 아직 `generating` 단계로 전환되지 않았다면(`not generating_announced`) 즉시 `await self._publisher.publish_progress(message.job_id, {"iteration": 0, "phase": "searching", "rewrittenQuery": last_rewritten_query})`를 발행한다.
- [ ] 변경 사항에 대한 단위 및 수용 테스트를 추가하여 후속 질문 비평 기준(`search_question`) 전달(신규 생성·L1 캐시·L2 캐시), 단순 경로 `searching(rewrittenQuery) -> generating -> critiquing` 진행 이벤트 순서, 그리고 경계 케이스(청크 0건, `critique_generator=None`, 빈 재작성 문자열, `on_progress` 예외)를 검증한다.

## 비요구사항 (Out of scope)
- 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다. `public-front/src/api/ai.ts:273-280` (`AgentProgress`)과 `public-front/src/components/AiService.tsx:99-104, 2605-2625` (`PHASE_LABELS`, `AiService`)는 이미 `phase: "critiquing"`과 `rewrittenQuery` 표시를 지원한다.
- `AgenticAskUseCase`, `CritiqueGeneratorService`, `ConversationalQueryRewriter`, `HybridSearchUseCase`, 캐시 키·무효화 규칙(`_build_cache_key`) 및 PII/인젝션 필터 규칙(`SecretPiiScanner`, `RagContentValidator`)은 변경하지 않는다.
- L1/L2 캐시 적중 시 비평 결과 자체를 캐시에 함께 저장하거나 비평을 생략하는 캐시 스키마 변경은 이번 범위에 포함하지 않는다.
- `AskUseCase`의 단순 경로 진행 이벤트에 새로운 `phase` 값(예: `rewriting`, `reranking`)이나 `iteration` 번호 체계 변경(`0` -> `1`)은 도입하지 않는다.

## 백엔드
### 수정 대상 파일
- `public-python-server/src/ai_service/rag/application/ask_command.py` (`AskCommand`)
  - `ai_service.rag.application.command.agentic_ask_command`의 `ProgressCallback` 타입을 import(또는 동일 타입 별칭 정의)하여 `AskCommand` 마지막 필드로 `on_progress: ProgressCallback | None = None`을 추가한다.
- `public-python-server/src/ai_service/rag/application/ask_use_case.py` (`AskUseCase`)
  - `execute` 내부의 세 `_critique_meta` 호출(`:138`, `:148-150`, `:175`)에서 첫 번째 인자를 `command.question`에서 `search_question`으로 변경하고 `on_progress=command.on_progress`를 전달한다.
  - `_critique_meta` 시그니처에 `on_progress: ProgressCallback | None = None`을 추가하고, `if self._critique_generator is not None:` 블록 진입 직후(예외 처리 전) `await self._emit_progress(on_progress, {"iteration": 0, "phase": "critiquing"})`을 호출한다.
  - `AgenticAskUseCase._emit_progress` (`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:265-295`)와 동일한 패턴으로 `_emit_progress(callback, payload)` 헬퍼를 두어 동기/비동기 콜백 지원 및 예외 격리(`logger.warning`)를 보장한다.
- `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py` (`AskRequestedConsumer._process`)
  - 단순 RAG 분기(`:171-187`)에서 `on_simple_progress` 콜백을 정의해 `AskCommand(..., on_progress=on_simple_progress)`로 전달한다.
  - `_REWRITTEN_QUERY_PREFIX` 처리 분기(`:202-203`)에서 `last_rewritten_query`를 저장한 뒤, `last_rewritten_query.strip()`이 비어 있지 않고 `not generating_announced`인 경우 `await self._publisher.publish_progress(message.job_id, {"iteration": 0, "phase": "searching", "rewrittenQuery": last_rewritten_query})`를 호출한다.

### 테스트 추가·검증 대상
- `public-python-server/tests/unit/rag/test_ask_use_case.py` 및 `public-python-server/tests/unit/rag/test_ask_use_case_rewritten_query.py`
  - 후속 질문 재작성 시 신규 생성·L1 캐시 적중·L2 시맨틱 캐시 적중 3개 경로 모두에서 `CritiqueGeneratorService.generate` 첫 인자로 `search_question`이 전달되는지 검증한다.
  - `on_progress`가 주입되었을 때 `chunks`와 `critique_generator`가 모두 존재하는 경우에만 `{"iteration": 0, "phase": "critiquing"}`이 `generate` 호출 직전에 발행되고, `chunks`가 비어 있거나 `critique_generator is None`이면 발행되지 않음을 검증한다.
  - `on_progress`가 동기 함수이거나 예외를 던져도 비평 결과(`__CONFIDENCE`)와 스트림이 정상 완료됨을 검증한다.
- `public-python-server/tests/unit/rag/test_ask_requested_consumer.py` 및 `public-python-server/tests/unit/rag/test_ask_requested_consumer_rewritten_query.py`
  - 단순 RAG 후속 질문 처리 시 Redis Streams `progress` 이벤트가 `searching` -> `searching(rewrittenQuery)` -> `generating` -> `critiquing` 순으로 발행되고, 기존 단순 질의(재작성 없음, mock 스트림) 테스트는 회귀 없이 통과하는지 검증한다.
  - `__REWRITTEN_QUERY:` 뒤 문자열이 빈 문자열 또는 공백이거나 이미 `generating`으로 전환된 뒤 수신된 경우 중복/역행 `searching` 진행 이벤트가 발행되지 않음을 검증한다.

## 수용 기준 (Acceptance Criteria)
- Given 이전 대화 이력이 있는 세션에서 사용자가 단순 경로 후속 질문(`"그 법률 적용 대상은?"`)을 전송하고, `ConversationalQueryRewriter.rewrite`가 `"산업안전보건법 적용 대상"`을 반환하며 검색 청크가 1건 이상 존재할 때
  When `AskUseCase.execute`가 신규 LLM 답변 생성을 완료하고 비평을 수행하면
  Then `CritiqueGeneratorService.generate`의 첫 번째 인자(`question`)로 원문 `"그 법률 적용 대상은?"`이 아닌 재작성된 `"산업안전보건법 적용 대상"`이 전달된다.
- Given 위와 동일한 후속 질문 재작성 조건에서 L1 LLM 캐시 또는 L2 시맨틱 캐시가 적중했을 때
  When `AskUseCase.execute`가 캐시된 답변을 반환한 뒤 비평을 수행하면
  Then L1·L2 캐시 적중 경로 모두에서 `CritiqueGeneratorService.generate`의 첫 번째 인자로 재작성된 `search_question`이 전달되고, 호출 직전에 `on_progress({"iteration": 0, "phase": "critiquing"})`이 발행된다.
- Given 단순 RAG 후속 질문이 `AskRequestedConsumer._process`를 통해 실제 `AskUseCase`(비평기 주입됨)로 처리될 때
  When 검색·답변 생성·비평이 순차 실행되면
  Then Redis Streams에 발행되는 `progress` 이벤트는 `{"iteration": 0, "phase": "searching"}` -> `{"iteration": 0, "phase": "searching", "rewrittenQuery": "산업안전보건법 적용 대상"}` -> `{"iteration": 0, "phase": "generating"}` -> `{"iteration": 0, "phase": "critiquing"}` 순서를 따르며, `critiquing` 이벤트는 답변 토큰 발행 이후·`done` 이벤트 이전에 발행된다.
- Given 경계 케이스로 검색 청크가 0건(`chunks == []`)이거나 `critique_generator`가 `None`일 때
  When `AskUseCase.execute`를 `on_progress` 콜백과 함께 실행하면
  Then `phase: "critiquing"` 진행 이벤트는 발행되지 않고 기존과 동일하게 `confidence=0.0`, `missing=[]` 메타데이터가 반환된다.
- Given 경계 케이스로 `AskCommand.on_progress` 콜백이 런타임 예외를 발생시키거나 동기 함수로 전달될 때
  When `AskUseCase.execute`가 비평 단계에 진입하면
  Then 예외가 상위 스트림으로 전파되지 않고 경고 로그만 기록된 뒤 `CritiqueGeneratorService.generate`와 `__CONFIDENCE` 방출이 정상 완료된다.
- Given 경계 케이스로 스트림에서 `"__REWRITTEN_QUERY:"` 또는 `"__REWRITTEN_QUERY:   "`처럼 빈 재작성 문자열이 수신되거나, 이미 `generating` 단계가 시작된 이후 `__REWRITTEN_QUERY:`가 도착할 때
  When `AskRequestedConsumer._process`가 해당 청크를 처리하면
  Then `rewrittenQuery`를 포함한 추가 `searching` 진행 이벤트는 발행되지 않는다.

## 참고
- 고쳐야 할 자리(입구): `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:171-229` (`AskRequestedConsumer._process`)
- 고쳐야 할 자리(커맨드 스키마): `public-python-server/src/ai_service/rag/application/ask_command.py:5-12` (`AskCommand`)
- 고쳐야 할 자리(비평 호출 및 진행 발행): `public-python-server/src/ai_service/rag/application/ask_use_case.py:86-95, 134-200` (`AskUseCase.execute`, `AskUseCase._critique_meta`)
- 기존 참조 구현(에이전틱 경로): `public-python-server/src/ai_service/rag/application/command/agentic_ask_command.py:7, 20` (`ProgressCallback`, `AgenticAskCommand`), `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:203-210, 265-295` (`AgenticAskUseCase.execute`, `AgenticAskUseCase._emit_progress`)
- 비평기 계약 확인: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:50-116` (`CritiqueGeneratorService.generate`)
- 프론트엔드 소비 지점(변경 없음): `public-front/src/api/ai.ts:271-280` (`AgentPhase`, `AgentProgress`), `public-front/src/components/AiService.tsx:99-104, 2605-2625` (`PHASE_LABELS`, `AiService`)
- 관련 단위 테스트: `public-python-server/tests/unit/rag/test_ask_use_case.py`, `public-python-server/tests/unit/rag/test_ask_use_case_rewritten_query.py`, `public-python-server/tests/unit/rag/test_ask_requested_consumer.py:116-188`, `public-python-server/tests/unit/rag/test_ask_requested_consumer_rewritten_query.py:29-112`
