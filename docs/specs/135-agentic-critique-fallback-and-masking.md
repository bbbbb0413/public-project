---
id: SPEC-135
title: 에이전틱 RAG 비평 폴백·중복 정제 쿼리 반복 차단 및 단순 RAG 비평 입력 마스킹 일관화
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 비평 파싱 폴백(SPEC-037), 다회차 추론 정제 쿼리 추적(SPEC-088), 단순 RAG 비평 연동(SPEC-112), 에이전틱 최종 반복 비평(SPEC-129), 비평 컨텍스트 일치화·게이트웨이 단일화(SPEC-131), 에이전틱 다회차 누적 답변 비평 정합화(SPEC-133)를 순차적으로 배송해 왔다. 이 개선은 비평 폴백이나 미개선 정제 쿼리 시 에이전틱 RAG가 동일 질문으로 중복 검색·중복 답변을 이어 붙이는 결함과 단순 RAG 비평 호출의 미마스킹 답변 전달 불일치를 바로잡아, 답변 내용과 검증 과정의 신뢰성을 직접 높인다.
현재 RAG 질의 진입점(`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:163-197`, `AskRequestedConsumer._process`)이 호출하는 에이전틱·단순 RAG 경로에는 세 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/rag/schemas.py:302-333` (`CritiqueProps`, `Critique`)에 폴백 여부를 나타내는 구분 필드가 없다. `public-python-server/src/ai_service/rag/application/critique_generator_service.py:156-160` (`CritiqueGeneratorService._parse_critique`)에서 LLM 응답의 JSON 파싱이 실패하거나 `public-python-server/src/ai_service/rag/application/critique_generator_service.py:58-68` (`CritiqueGeneratorService.generate`)에서 `chunks` 또는 `answer`가 비어 있을 때 `public-python-server/src/ai_service/rag/application/critique_generator_service.py:191-198` (`CritiqueGeneratorService._fallback_critique`)가 `Critique.of(answered=False, missing=[], next_query="", confidence=0.0)`을 반환하지만, 호출부에서는 이를 정상적인 저신뢰도 비평 결과와 구분할 수 없다.
둘째, `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:240-296` (`AgenticAskUseCase.execute`)에서 비평 실패 처리가 비대칭적이며 중복 정제 쿼리에 대한 종료 가드가 없다. `self._critique_generator.generate(...)`가 예외를 던지면 `:244-260`에서 `last_confidence=0.0`, `last_missing=[]`로 설정하고 최종 `critiquing` 진행 이벤트를 발행한 뒤 즉시 `return`한다. 반면 같은 비평 실패라도 JSON 파싱 실패로 `_fallback_critique()`가 반환되거나, 정상 비평이 `missing=[]`, `next_query=""`로 돌아오면 `:282`에서 `public-python-server/src/ai_service/rag/application/query_refiner_service.py:4-14` (`QueryRefinerService.refine`)를 그대로 호출한다. `QueryRefinerService.refine`은 `next_query`와 `missing`이 모두 비어 있으면 `original_question`(`search_question`)을 그대로 돌려주므로, 에이전틱 루프는 이미 검색한 원문 질문을 `refined_queries`에 추가(`:285`)해 사용자 화면에 의미 없는 보완 검색 이력(SPEC-088)을 노출하고, 동일 쿼리로 검색·LLM 생성·`"\n\n"` 구분자 결합을 한 차례 더 수행해 이미 스트리밍된 답변 뒤에 중복 답변을 이어 붙인다.
셋째, `public-python-server/src/ai_service/rag/application/ask_use_case.py:184-199` (`AskUseCase.execute`)는 `:185`에서 `masked_answer = self._secret_pii_scanner.mask(answer)`를 이미 계산해 캐시 저장(`:186, :189`)에 사용하면서도, 직후 `:193-199`의 `self._critique_meta(...)` (`public-python-server/src/ai_service/rag/application/ask_use_case.py:201-226`, `AskUseCase._critique_meta`) 호출에는 마스킹 전 원문 `answer`를 그대로 넘긴다. 에이전틱 경로(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:192-200`, `AgenticAskUseCase.execute`, SPEC-133)와 컨슈머(`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:245`, `AskRequestedConsumer._process`)는 이미 마스킹된 텍스트만 비평·RAGAS·클라이언트에 전달하므로, 단순 RAG 경로만 비평 LLM에 미마스킹 텍스트를 보내는 비대칭이 남아 있다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/schemas.py`의 `CritiqueProps`에 `is_fallback: bool = False` 필드를 추가하고, `Critique.of(answered, missing, next_query, confidence, is_fallback=False)` 선택적 매개변수와 `Critique.is_fallback() -> bool` 조회 메서드를 추가한다(기본값 `False`로 기존 4인자·키워드 호출과 100% 호환 유지).
- [ ] `public-python-server/src/ai_service/rag/application/critique_generator_service.py`의 `CritiqueGeneratorService._fallback_critique`가 `Critique.of(answered=False, missing=[], next_query="", confidence=0.0, is_fallback=True)`를 반환하도록 수정한다. 유효한 비평 JSON을 파싱한 `_parse_critique` 정상 경로는 기존과 동일하게 `is_fallback=False`를 유지한다.
- [ ] `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`에 쿼리 중복 비교용 정규화 헬퍼 `_normalize_query(query: str) -> str`를 추가한다(앞뒤 공백 제거, 연속 공백 단일화, 대소문자 무시: `" ".join(query.split()).casefold()`).
- [ ] `AgenticAskUseCase.execute`에서 이미 검색한 정규화 쿼리 집합 `searched_queries: set[str] = {_normalize_query(search_question)}`을 유지한다.
- [ ] `AgenticAskUseCase.execute`에서 `critique = await self._critique_generator.generate(...)` 실행 후 `critique.is_fallback()`이 `True`이면, `self._query_refiner.refine`을 호출하지 않고 `refined_queries`에 항목을 추가하지 않으며 `phase="critiquing"` 최종 진행 이벤트(`iteration`, `last_confidence`, `last_missing`, `refined_queries=refined_queries`)를 발행한 뒤 즉시 `return`한다(기존 `except Exception` 분기와 동일한 종료 계약 유지).
- [ ] `AgenticAskUseCase.execute`에서 기존 종료 조건(`is_satisfied`, `iteration >= max_iterations`, `is_resource_exhausted`)에 해당하지 않아 `next_query = self._query_refiner.refine(search_question, critique)`를 호출한 뒤, `normalized_next = _normalize_query(next_query)`가 빈 문자열이거나 이미 `searched_queries`에 포함되어 있으면(원문 질문 반복, 공백·대소문자 변형, 이전 회차 정제 쿼리 재등장 포함) `refined_queries`에 추가하지 않고 `phase="refining"` 이벤트를 발행하지 않으며, `phase="critiquing"` 최종 진행 이벤트(`iteration`, `last_confidence`, `last_missing`, `refined_queries=refined_queries`)를 발행한 뒤 즉시 `return`한다.
- [ ] 위 중복·빈 정제 쿼리로 조기 종료할 때 `logger.info`로 로그를 남기되, 미마스킹 사용자 질문 원문이 아닌 `iteration` 번호(필요 시 `masked_query` 요약)만 기록한다.
- [ ] `next_query`가 비어 있지 않고 `searched_queries`에 없는 새 쿼리인 경우에만 `searched_queries.add(normalized_next)`를 수행하고, `current_query = next_query.strip()`으로 갱신한 뒤 기존과 동일하게 `refined_queries`에 `masked_query`를 추가하고 `phase="refining"` 이벤트를 발행하여 다음 반복으로 진행한다.
- [ ] `public-python-server/src/ai_service/rag/application/ask_use_case.py`의 `AskUseCase.execute`에서 `:193-199`의 `self._critique_meta(...)` 호출 인자를 미마스킹 `answer` 대신 `:185`에서 이미 계산한 `masked_answer`로 교체한다.
- [ ] 단위 테스트를 갱신·보강하여 (1) `Critique.is_fallback()` 기본값 및 `_fallback_critique()` 반환값, (2) 비평 JSON 파싱 실패·빈 `chunks`·빈 `answer` 폴백 시 `refine` 미호출 및 1회차 즉시 종료, (3) `next_query=""`/`missing=[]` 정상 비평 또는 공백·대소문자만 다른 중복 정제 쿼리·빈 정제 쿼리·이전 회차 쿼리 재등장 시 중복 반복 차단 및 `refinedQueries` 미오염, (4) 서로 다른 정제 쿼리를 반환하는 정상 2~3회차 반복 유지, (5) `AskUseCase.execute`가 `critique_generator.generate`에 `masked_answer`를 전달함을 검증한다.
## 비요구사항 (Out of scope)
- `QueryRefinerService.refine`의 시그니처나 반환 규칙(`next_query` -> `missing` 조합 -> `original_question`) 자체는 변경하지 않는다.
- `SecretPiiScanner`의 마스킹 정규식 규칙 자체나 `RagContentValidator`의 정제 규칙, `RAG_SECURITY_POLICY_CLAUSE` 문구는 변경하지 않는다.
- SSE 이벤트 프로토콜(`done`, `progress`, `__CONFIDENCE`)이나 MongoDB `conversation_sessions` 스키마에 `isCritiqueFallback` 같은 신규 필드를 추가하지 않으며, `public-front`와 `public-server` 저장소는 수정하지 않는다(현재 `public-front`에는 `SPEC-119`, `public-server`에는 `SPEC-128` 미커밋 작업이 남아 있어 충돌을 피한다).
- 에이전틱 RAG 예산 초과 시 `confidence=0.0`/`missing=[]`/`isBudgetExhausted=True` 처리(SPEC-116)나 `IterationBudget` 기본 설정값은 변경하지 않는다.
- `HybridSearchUseCase`의 검색·리랭킹 알고리즘이나 `LlmGatewayService`의 폴백·서킷 브레이커 로직은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/rag/schemas.py`
  - `CritiqueProps`: `is_fallback: bool = False` 필드 추가.
  - `Critique.of`: `is_fallback: bool = False` 선택적 매개변수 추가 후 `CritiqueProps`에 전달.
  - `Critique.is_fallback(self) -> bool`: `return self._value.is_fallback` 추가.
- `public-python-server/src/ai_service/rag/application/critique_generator_service.py`
  - `CritiqueGeneratorService._fallback_critique`: `Critique.of(answered=False, missing=[], next_query="", confidence=0.0, is_fallback=True)` 반환.
- `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`
  - 모듈 또는 정적 헬퍼 `_normalize_query(query: str) -> str` 추가(`" ".join(query.split()).casefold()`).
  - `AgenticAskUseCase.execute`:
    - 루프 진입 전 `searched_queries: set[str] = {_normalize_query(search_question)}` 초기화.
    - 비평 결과 종료 조건(`:265-280`)에 `critique.is_fallback()`을 포함하여 폴백 비평 시 즉시 최종 `critiquing` 이벤트 발행 후 반환.
    - `_query_refiner.refine(search_question, critique)` 직후 `normalized_next = _normalize_query(next_query)`를 검사해 `not normalized_next or normalized_next in searched_queries`이면 `logger.info` 기록 후 최종 `critiquing` 이벤트 발행(`refined_queries=refined_queries`) 및 `return`.
    - 신규 쿼리인 경우 `searched_queries.add(normalized_next)`, `current_query = next_query.strip()`으로 기존 `refining` 진행.
- `public-python-server/src/ai_service/rag/application/ask_use_case.py`
  - `AskUseCase.execute`: `:195`의 `self._critique_meta` 두 번째 인자를 `answer`에서 `masked_answer`로 변경.
- 단위 테스트
  - `public-python-server/tests/unit/rag/test_critique_generator_service.py`: 정상 JSON 파싱 시 `critique.is_fallback() is False`, 파싱 실패·빈 `chunks`·빈 `answer` 폴백 시 `critique.is_fallback() is True` 검증 추가.
  - `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py`: 기존 `test_agentic_ask_fallback_critique_triggers_refining` (`:436-477`)을 폴백 비평 시 조기 종료 검증으로 갱신하고, `mock_query_refiner.refine`이 동일 고정 문자열(`"개선된 질문"`)을 여러 회차에 걸쳐 반환해 3회 이상 반복을 기대하는 기존 테스트 케이스(예: `:704-726` 등)에 회차별 고유 쿼리 `side_effect`를 부여한다.
  - 신규 또는 보강 테스트(`public-python-server/tests/unit/rag/test_agentic_critique_fallback_and_dedup.py` 또는 기존 스위트): 실제 `CritiqueGeneratorService` + `QueryRefinerService` 조합의 파싱 실패 1회차 종료, 공백·대소문자 중복 쿼리 차단, 빈 정제 쿼리 차단, 이전 회차 쿼리 재등장 차단, 정상 3회차 고유 쿼리 유지 검증.
  - `public-python-server/tests/unit/rag/test_ask_use_case.py`: 개인정보/비밀정보 패턴이 포함된 답변 생성 시 `critique_generator.generate`가 원문 `answer`가 아닌 `masked_answer`를 수신하는지 검증 추가.
## 수용 기준 (Acceptance Criteria)
- Given `CritiqueGeneratorService`가 유효하지 않은 JSON 텍스트(예: `"평가할 수 없습니다."`)를 수신하거나 `chunks=[]` 또는 공백 `answer="   "`로 호출되었을 때
  When `CritiqueGeneratorService.generate`가 실행되면
  Then `answered=False`, `missing=[]`, `next_query=""`, `confidence=0.0`이고 `critique.is_fallback() is True`인 `Critique` 객체를 반환한다.
- Given `CritiqueGeneratorService`가 유효한 JSON(`{"answered": false, "missing": [], "nextQuery": "", "confidence": 0.35}`)을 수신했을 때
  When `CritiqueGeneratorService.generate`가 실행되면
  Then `critique.is_fallback() is False`이고 `confidence=0.35`를 유지한다.
- Given `AgenticAskUseCase`(`max_iterations=3`)에서 1회차 `critique_generator.generate`가 `is_fallback=True`인 `Critique`(또는 실제 `CritiqueGeneratorService` 파싱 실패)를 반환했을 때
  When `AgenticAskUseCase.execute`가 실행되면
  Then `hybrid_search.execute`와 `llm_gateway.stream`(답변 생성)은 1회만 호출되고, `query_refiner.refine`은 호출되지 않으며, 스트림에 중복 답변(`"\n\n"` 이후 2회차 텍스트)이 방출되지 않고, 마지막 진행 이벤트는 `phase="critiquing"`, `iteration=1`, `confidence=0.0`, `missing=[]`, `refinedQueries=[]`다.
- Given `AgenticAskUseCase`(`max_iterations=3`)에서 1회차 정상 비평(`is_fallback=False`, `answered=False`, `confidence=0.4`, `missing=[]`, `next_query=""`)이 반환되어 `QueryRefinerService.refine`이 원문 질문과 동일한 문자열을 돌려줄 때(경계 케이스)
  When `AgenticAskUseCase.execute`가 실행되면
  Then `phase="refining"` 이벤트가 발행되지 않고 `refinedQueries`는 빈 리스트 `[]`이며, 2회차 검색·생성 없이 `phase="critiquing"`, `iteration=1`, `confidence=0.4`로 즉시 종료한다.
- Given `AgenticAskUseCase`(`max_iterations=3`)에서 `query_refiner.refine`이 빈 문자열/공백 문자열(`"   "`), 또는 원문 질문과 공백·대소문자만 다른 문자열(예: 원문 `"Refund Policy"`, 정제 `"  refund   policy  "`)을 반환할 때(경계 케이스)
  When `AgenticAskUseCase.execute`가 실행되면
  Then 중복 또는 빈 정제 쿼리로 판정해 `refinedQueries`에 추가하지 않고 즉시 종료하며 2회차 검색을 수행하지 않는다.
- Given `AgenticAskUseCase`(`max_iterations=4`)에서 1회차 정제 쿼리가 `"해지 위약금"`, 2회차 정제 쿼리가 다시 1회차 원문 질문 또는 `"해지 위약금"`일 때(경계 케이스)
  When `AgenticAskUseCase.execute`가 실행되면
  Then 2회차까지만 실행되고 3회차로 진행하지 않으며, 최종 `refinedQueries`는 `["해지 위약금"]`만 포함한다.
- Given `AgenticAskUseCase`(`max_iterations=3`)에서 1회차 정제 쿼리가 `"해지 위약금 규정"`, 2회차 정제 쿼리가 `"환불 계좌 절차"`로 서로 다르고 2회차 비평이 `confidence >= threshold`를 충족하지 않을 때
  When `AgenticAskUseCase.execute`가 실행되면
  Then 3회차까지 정상 수행되고 최종 `refinedQueries`는 `["해지 위약금 규정", "환불 계좌 절차"]`를 포함한다.
- Given `AskUseCase`에서 LLM이 전화번호 등 `SecretPiiScanner` 마스킹 대상 문자열이 포함된 답변을 생성했을 때
  When `AskUseCase.execute`가 캐시 저장 후 `_critique_meta`를 호출하면
  Then `critique_generator.generate`에 전달되는 `answer` 인자는 원문이 아닌 `SecretPiiScanner.mask(answer)` 결과(`masked_answer`)다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/schemas.py:302-333` (`CritiqueProps`, `Critique`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/critique_generator_service.py:58-68, 156-160, 191-198` (`CritiqueGeneratorService.generate`, `_parse_critique`, `_fallback_critique`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:240-296` (`AgenticAskUseCase.execute`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/ask_use_case.py:184-199` (`AskUseCase.execute`)
- 관련 진입점 및 기존 구현: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:163-197, 245` (`AskRequestedConsumer._process`)
- 관련 진입점 및 기존 구현: `public-python-server/src/ai_service/rag/application/query_refiner_service.py:4-14` (`QueryRefinerService.refine`)
- 관련 진입점 및 기존 구현: `public-python-server/src/ai_service/rag/application/ask_use_case.py:201-226` (`AskUseCase._critique_meta`)
- 관련 진입점 및 기존 구현: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:192-200` (`AgenticAskUseCase.execute`)
- 관련 기존 테스트: `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py:436-477` (`test_agentic_ask_fallback_critique_triggers_refining`)
