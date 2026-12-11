---
id: SPEC-129
title: 에이전틱 RAG 최종 반복 답변 비평 실행 및 자원 예산 소진 판정 분리
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---

## 배경 / 문제
제품 방향("답변을 믿을 수 있게 만든다")에 직접 맞닿아 있으며, 이미 배송된 에이전틱 다회차 검증(SPEC-044), 다회차 출처 누적(SPEC-060), 정제 쿼리 보완 검색(SPEC-088), 근거 검증 완료 배지(SPEC-108), 예산 소진 안내(SPEC-116)가 기본 운영 설정에서 사실상 무력화되는 결함을 바로잡는다.

현재 운영 기본 설정은 `public-python-server/src/ai_service/core/config.py:71-74` (`Settings`)에서 `agentic_max_iterations = 2`, `agentic_token_budget = 30000`, `agentic_timeout_ms = 20000`으로 정의되며, `public-python-server/src/ai_service/rag/rag_composition.py:180-184` (`build_rag_composition`)가 이 값으로 `IterationBudget`을 생성해 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:124-170` (`AskRequestedConsumer._process`)에 주입한다.

문제는 `public-python-server/src/ai_service/rag/schemas.py:356-361` (`IterationBudget.is_exhausted`)가 **반복 횟수 상한(`iterations_completed >= max_iterations`)**과 **자원 예산 소진(`tokens_used >= token_budget or elapsed_ms >= timeout_ms`)**을 하나의 불리언 판정으로 합쳐 놓았고, `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:185-204` (`AgenticAskUseCase.execute`)가 답변 생성 직후·비평(Critique) 실행 전에 `command.budget.is_exhausted(iteration, tokens_used, elapsed_ms)`를 호출하는 데 있다.

이로 인해 다음과 같은 심각한 결함이 발생한다.
- 에이전틱 RAG가 1회차 비평에서 근거 부족을 감지해 쿼리를 정제하고 2회차(최종 회차, `iteration == 2 == max_iterations`)에서 보완 검색·답변 생성을 토큰·시간 예산 내에서 정상 완료하더라도, `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:186` (`AgenticAskUseCase.execute`)에서 `2 >= 2`가 참이 되어 `CritiqueGeneratorService.generate` (`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:210-212`)를 무조건 건너뛴다.
- 그 결과 정상 생성된 모든 2회차 에이전틱 답변이 `confidence = 0.0`, `missing = []`, `isBudgetExhausted = True`로 덮어씌워진다(`public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:187-204`).
- `public-front/src/components/AiService.tsx:2055-2065` (`AiService`)는 `!msg.isBudgetExhausted && msg.confidence >= 0.8` 조건으로 근거 검증 완료 배지를 표시하므로, 기본 설정(`agentic_max_iterations = 2`)에서는 다회차 보완 검색을 거친 답변이 아무리 정확해도 `[지식베이스 근거 검증 완료]` 배지와 실제 신뢰도 점수를 얻을 수 없고, 반대로 2회차에도 누락된 항목(`missing`)이 남아 있어도 빈 배열로 버려져 보완 질문 연계(SPEC-075)가 작동하지 않는다.
- `max_iterations = 1`로 설정된 경우에도 1회차 생성 직후 `1 >= 1`에 걸려 단 한 번도 비평이 실행되지 않는다.
- 또한 `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:210-212` (`AgenticAskUseCase.execute`)의 `self._critique_generator.generate(...)` 호출에는 단순 경로의 `public-python-server/src/ai_service/rag/application/ask_use_case.py:187-198` (`AskUseCase._critique_meta`)와 달리 예외 보호(`try/except`)가 없어, 비평 LLM 호출이 일시 실패하면 이미 답변 토큰을 모두 스트리밍한 뒤 전체 작업이 에러로 중단된다.

## 요구사항
- [ ] `public-python-server/src/ai_service/rag/schemas.py`의 `IterationBudget`에 토큰·시간 자원 예산 소진 여부만 판정하는 `is_resource_exhausted(self, tokens_used: int, elapsed_ms: float) -> bool` 메서드를 추가한다(`tokens_used >= self._value.token_budget or elapsed_ms >= self._value.timeout_ms`). 기존 `is_exhausted(iterations_completed, tokens_used, elapsed_ms)` 메서드는 하위 호환성을 위해 시그니처와 동작을 그대로 유지한다.
- [ ] `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`의 `AgenticAskUseCase.execute`에서 스트리밍 중 자원 예산 체크(`:165, :176`)와 답변 생성 직후 비평 생략 여부 판단(`:186`)은 반복 횟수 상한이 아닌 **자원 예산 소진(`budget_exhausted or command.budget.is_resource_exhausted(tokens_used, elapsed_ms)`)**만을 기준으로 판정하도록 수정한다.
- [ ] 자원 예산(토큰·시간)이 소진되지 않은 상태에서 `iteration == command.budget.get_max_iterations()`(예: 기본 `max_iterations=2`의 2회차 또는 `max_iterations=1`의 1회차)에 도달하면, 생성된 최종 답변에 대해 `CritiqueGeneratorService.generate`를 정상 실행하여 실제 `confidence`와 `missing`을 산출한다.
- [ ] 비평 실행 결과 `critique.is_satisfied(command.confidence_threshold)`가 참이면 기존과 동일하게 `phase="critiquing"` 최종 진행 이벤트(`confidence`, `missing`, `refinedQueries`, `isBudgetExhausted` 미설정/False)를 발행하고 종료한다.
- [ ] 비평 실행 결과 기준 미달(`critique.is_satisfied(...) == False`)이더라도 **최대 반복 횟수 도달(`iteration >= command.budget.get_max_iterations()`)** 또는 **비평 종료 시점의 자원 예산 소진(`command.budget.is_resource_exhausted(tokens_used, elapsed_ms_after_critique)`)**에 해당하면, `_query_refiner.refine`을 호출하지 않고 다음 반복을 시작하지 않으며, 방금 수행한 실제 비평 결과(`last_confidence`, `last_missing`, `refined_queries`)를 담은 최종 `phase="critiquing"` 진행 이벤트(`is_budget_exhausted=False`)를 발행하고 정상 종료한다.
- [ ] 답변 생성 중 또는 생성 직후 비평 실행 전에 실제 토큰 예산(`token_budget`) 또는 시간 예산(`timeout_ms`)이 소진된 경우에는 SPEC-116 계약을 유지하여 비평을 생략하고 `__CONFIDENCE:{"confidence": 0.0, "missing": [], "isBudgetExhausted": true}` 청크와 `phase="generating"`, `is_budget_exhausted=True` 진행 이벤트를 발행하고 종료한다.
- [ ] `AgenticAskUseCase.execute`의 `self._critique_generator.generate(...)` 호출을 `try/except Exception`으로 감싸, 비평 LLM 호출 자체가 예외를 던지더라도 이미 스트리밍된 답변 작업이 에러로 중단되지 않고 경고 로그를 남긴 뒤 `last_confidence = 0.0`, `last_missing = []` 안전 폴백으로 `phase="critiquing"` 최종 진행 이벤트를 발행하고 종료하도록 한다.
- [ ] 기존 테스트 중 `max_iterations=2`와 넉넉한 `token_budget`/`timeout_ms`를 사용해 2회차 자원 예산 소진을 의도적으로 시뮬레이션하던 케이스(`test_agentic_ask_use_case.py`, `test_agentic_ask_budget_exhausted.py`, `test_agentic_ask_budget_exhausted_qa_acceptance.py`, `test_agentic_ask_refined_queries.py`)를 실제 토큰/시간 예산 소진 조건으로 갱신하고, `max_iterations` 도달 시 최종 비평이 정상 실행되는 단위·수용 테스트를 추가한다.

## 비요구사항 (Out of scope)
- 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다. 현재 `AskRequestedConsumer._process`와 `AiService.tsx`는 `on_progress`의 최종 `critiquing` 이벤트 및 `done` 이벤트의 `isBudgetExhausted: false` + 실제 `confidence`/`missing` 전달 계약을 이미 처리하고 있다.
- 에이전틱 2회차 재생성 시 1차 초안을 스트림에서 취소/교체하는 UI·SSE 프로토콜 변경(`yield "\n\n"` 동작)은 이번 범위에 포함하지 않는다.
- `Settings.agentic_max_iterations`, `agentic_token_budget`, `agentic_timeout_ms`, `agentic_confidence_threshold` 기본 설정값이나 `CritiqueGeneratorService` 내부 프롬프트·파싱 로직은 변경하지 않는다.
- `AskUseCase`(단순 RAG 경로)나 검색·리랭킹 파이프라인(`HybridSearchUseCase`)은 건드리지 않는다.

## 백엔드
### 수정 대상 파일
- `public-python-server/src/ai_service/rag/schemas.py` (`IterationBudget`)
  - `is_resource_exhausted(self, tokens_used: int, elapsed_ms: float) -> bool` 메서드를 추가하여 `tokens_used >= self._value.token_budget or elapsed_ms >= self._value.timeout_ms`를 반환한다.
  - `is_exhausted(self, iterations_completed: int, tokens_used: int, elapsed_ms: float) -> bool`은 `iterations_completed >= self._value.max_iterations or self.is_resource_exhausted(tokens_used, elapsed_ms)`로 정리해 기존 동작과 완전 호환되도록 유지한다.
- `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py` (`AgenticAskUseCase.execute`)
  - 스트리밍 내부 예산 검사(`:165`, `:176`)에서 `command.budget.is_resource_exhausted(...)`를 사용해 토큰·시간 소진만 검사한다.
  - 답변 생성 직후 검사(`:186`)를 `if budget_exhausted or command.budget.is_resource_exhausted(tokens_used, elapsed_ms):`로 변경한다. 이 분기에 진입한 경우에만 비평을 생략하고 `confidence=0.0`, `missing=[]`, `isBudgetExhausted=True`를 방출한다.
  - `self._critique_generator.generate(search_question, raw, chunks, tenant)` 호출을 `try/except Exception`으로 감싼다. 예외 발생 시 `logger.warning("AgenticAskUseCase 비평 생성 실패 (안전 폴백 적용): iteration=%d", iteration, exc_info=True)`를 기록하고 `last_confidence = 0.0`, `last_missing = []`로 설정한 뒤 최종 `critiquing` 진행 이벤트를 발행하고 종료한다.
  - 정상 비평 후 종료 조건을 다음 두 조건으로 통합한다:
    - `critique.is_satisfied(command.confidence_threshold)`가 참인 경우
    - `iteration >= command.budget.get_max_iterations()`이거나 비평 직후 경과 시간 기준으로 `command.budget.is_resource_exhausted(tokens_used, (time.monotonic() - start_time) * 1000)`가 참인 경우
    - 위 어느 하나라도 참이면 `_query_refiner.refine`을 호출하지 않고, 실제 비평으로 얻은 `last_confidence`, `last_missing`, `refined_queries`로 `await self._emit_progress(callback, iteration, "critiquing", last_confidence, last_missing, refined_queries=refined_queries)`를 발행하고 `return`한다.
  - 정상 비평 완료 경로에서는 기존과 동일하게 `__CONFIDENCE:` 스트림 청크를 추가 방출하지 않아 스트리밍 텍스트 소비 계약(`"".join(chunks)`)을 깨지 않으며, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:127-156` (`AskRequestedConsumer._process`)의 `on_progress` 콜백을 통해 `last_confidence`, `last_missing`, `last_iteration`, `last_refined_queries`, `is_budget_exhausted=False`가 완료(`done`) 이벤트 및 세션 턴에 그대로 반영된다.

### 테스트 갱신 및 추가 대상
- `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py`
  - 기존 2회차 예산 소진 테스트(`test_agentic_ask_budget_exhausted_progress_events`, `test_agentic_ask_preserves_previous_confidence_when_exhausted_in_subsequent_iteration`, `test_agentic_ask_preserves_zero_confidence_from_previous_critique_when_exhausted`)가 실제로 2회차 토큰 또는 시간 예산 소진을 유도하도록 `token_budget`을 조정한다.
  - 기본 설정과 동일한 `max_iterations=2`에서 2회차 비평이 정상 실행되어 만족(고신뢰도) 및 미충족(저신뢰도+`missing` 보존, `refine` 미호출) 결과를 각각 올바르게 반환하는 테스트와 비평 예외 폴백 테스트를 추가한다.
- `public-python-server/tests/unit/rag/test_agentic_ask_budget_exhausted.py`
- `public-python-server/tests/unit/rag/test_agentic_ask_budget_exhausted_qa_acceptance.py`
- `public-python-server/tests/unit/rag/test_agentic_ask_refined_queries.py`
  - 2회차 예산 소진 테스트들이 실제 토큰/시간 예산 소진을 검증하도록 갱신하고, `AskRequestedConsumer._process` 연동 시 `max_iterations=2` 정상 완료 턴의 `done` 이벤트와 세션 저장소(`is_budget_exhausted=False`, 실제 `confidence`/`missing`)를 검증한다.

## 수용 기준 (Acceptance Criteria)
- Given `max_iterations=2`, 충분한 `token_budget`과 `timeout_ms`로 구성된 `AgenticAskCommand`에서 1회차 비평은 미충족(`confidence=0.5`, `missing=["환불 기한"]`)이고 2회차 비평은 만족(`answered=True`, `confidence=0.92`, `missing=[]`)을 반환할 때
  When `AgenticAskUseCase.execute`를 실행하면
  Then `CritiqueGeneratorService.generate`가 총 2회 호출되고, `_query_refiner.refine`은 1회만 호출되며, 최종 `on_progress` 이벤트는 `iteration=2`, `phase="critiquing"`, `confidence=0.92`, `missing=[]`, `refinedQueries=[...]`를 담고 `isBudgetExhausted`는 포함하지 않으며(False), `AskRequestedConsumer._process`의 `done` 이벤트와 저장된 세션 턴에도 `confidence=0.92`, `isBudgetExhausted=False`가 반영된다.
- Given `max_iterations=2`, 충분한 `token_budget`과 `timeout_ms`에서 1회차(`confidence=0.4`)와 2회차(`answered=False`, `confidence=0.55`, `missing=["수수료 예외 규정"]`) 비평이 모두 기준치(`0.8`)에 미달할 때
  When `AgenticAskUseCase.execute`를 실행하면
  Then 2회차 비평은 정상 실행되되 3회차로 넘어가지 않고 `_query_refiner.refine`은 1회차 이후 1번만 호출되며, 최종 `on_progress` 이벤트는 `iteration=2`, `phase="critiquing"`, `confidence=0.55`, `missing=["수수료 예외 규정"]`을 유지하고 `isBudgetExhausted`는 `True`로 덮어씌워지지 않는다.
- Given 경계 케이스로 `max_iterations=1`이고 충분한 `token_budget`과 `timeout_ms`가 주어졌을 때
  When `AgenticAskUseCase.execute`를 실행하면
  Then 1회차 답변 생성 후 비평이 생략되지 않고 `CritiqueGeneratorService.generate`가 1회 호출되며, 기준 만족 여부와 무관하게 2회차 정제 없이 실제 비평 결과(`confidence`, `missing`)로 정상 종료된다.
- Given 1회차 또는 2회차 답변 생성 중(또는 생성 직후) 실제 `tokens_used >= token_budget` 또는 `elapsed_ms >= timeout_ms`로 자원 예산이 소진되었을 때
  When `AgenticAskUseCase.execute`를 실행하면
  Then 해당 회차의 `CritiqueGeneratorService.generate`는 호출되지 않고, `__CONFIDENCE:{"confidence": 0.0, "missing": [], "isBudgetExhausted": true}` 청크와 `phase="generating"`, `confidence=0.0`, `missing=[]`, `isBudgetExhausted=True` 최종 진행 이벤트를 발행하며 종료한다.
- Given 경계 케이스로 1회차 비평이 기준 미달로 완료되었으나 비평 수행에 걸린 시간으로 `elapsed_ms >= timeout_ms`가 되어 2회차를 시작할 수 없을 때
  When `AgenticAskUseCase.execute`가 비평 직후를 처리하면
  Then 2회차 검색·정제를 시작하지 않고 방금 완료된 1회차의 실제 비평 결과(`confidence`, `missing`)를 유지한 채 `phase="critiquing"`으로 정상 종료한다(`confidence=0.0` 또는 `isBudgetExhausted=True`로 덮어쓰지 않는다).
- Given 경계 케이스로 `CritiqueGeneratorService.generate`가 런타임 예외(예: `RuntimeError`)를 던질 때
  When `AgenticAskUseCase.execute`를 실행하면
  Then 예외가 상위 컨슈머로 전파되어 이미 스트리밍된 답변을 에러로 중단시키지 않고, 경고 로그를 남긴 뒤 `confidence=0.0`, `missing=[]`로 최종 `phase="critiquing"` 진행 이벤트를 발행하고 안전하게 종료한다.

## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/schemas.py:342-370` (`IterationBudget`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:165-242` (`AgenticAskUseCase.execute`)
- 입구 및 호출 경계: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:124-170` (`AskRequestedConsumer._process`)
- 기본 설정 및 조립 루트: `public-python-server/src/ai_service/core/config.py:71-74` (`Settings`), `public-python-server/src/ai_service/rag/rag_composition.py:180-184` (`build_rag_composition`)
- 기존 예외 폴백 참조 구현: `public-python-server/src/ai_service/rag/application/ask_use_case.py:177-200` (`AskUseCase._critique_meta`)
- 프론트엔드 검증 배지 소비 지점(변경 없음): `public-front/src/components/AiService.tsx:2055-2065` (`AiService`)
- 관련 단위 테스트: `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py:224-299, 1317-1367, 1426-1492`, `public-python-server/tests/unit/rag/test_agentic_ask_budget_exhausted.py:114-196`, `public-python-server/tests/unit/rag/test_agentic_ask_budget_exhausted_qa_acceptance.py:177-291`, `public-python-server/tests/unit/rag/test_agentic_ask_refined_queries.py:210-254`
