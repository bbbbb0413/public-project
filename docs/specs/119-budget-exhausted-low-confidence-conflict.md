---
id: SPEC-119
title: 에이전틱 RAG 예산 소진 시 저신뢰도 오판정·경고 배너 중복 해소 및 미검증 신뢰도 표기 정정
status: ready
targets: [front]
stages: [frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "사용자가 답변을 스스로 확인할 수 있어야 한다"는 원칙을 따른다. 이번 분기 제품 방향은 "답변을 믿을 수 있게 만든다"이며, 그중 핵심 질문은 "근거가 부족한 답과 충분한 답이 화면에서 구분되는가"이다. 이 개선은 바로 그 방향에 닿아, "예산 소진으로 검증을 마치지 못한 답"과 "근거 관련도가 낮아 신뢰도가 0%인 답"을 화면에서 혼동 없이 구분할 수 있게 바로잡는다.
바로 직전 배송된 SPEC-116에서 에이전틱 RAG의 시간·토큰 예산 소진 시 비평을 생략하고 `isBudgetExhausted` 상태를 전달·영속화하도록 개선했다. 그러나 백엔드 계약과 프론트엔드 상태 판정 로직 사이에 불일치가 남아 SPEC-116의 성과를 정면으로 훼손하는 결함이 발생하고 있다.
첫째, `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:186-204` (`AgenticAskUseCase.execute`)와 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:246-264` (`AskRequestedConsumer._process`)는 예산 소진으로 비평이 생략될 때 안전한 미검증 폴백값으로 `confidence: 0.0`, `missing: []`, `isBudgetExhausted: true`를 방출하고 세션에 영속화한다. 그러나 `public-front/src/components/AiService.tsx:2036-2040` (`AiService`)의 `isLowConfidence` 판정 조건은 `isAi && !isNoSources && msg.confidence !== undefined && msg.confidence < 0.6`으로만 작성되어 `!msg.isBudgetExhausted` 가드가 빠져 있다.
둘째, 이 누락 때문에 검색된 출처가 1건 이상 존재하는 예산 소진 답변의 100%에서 `isLowConfidence`가 `true`로 오판정된다. 그 결과 `public-front/src/components/AiService.tsx:2076-2109` (`AiService`)에서는 `message-bubble`에 `has-budget-exhausted`와 `has-low-confidence` 클래스가 동시에 부착되어 테두리 스타일이 충돌하고, 상단 메타 영역에 `[답변 신뢰도 낮음]`(`low-confidence-badge`)과 `[답변 검증 미완료 (예산 소진)]`(`budget-exhausted-badge`) 배지가 동시에 노출된다.
셋째, `public-front/src/components/AiService.tsx:2219-2350` (`AiService`)에서는 `budget-exhausted-warning` 배너("답변 검증 예산이 소진되어 근거 일치성 검증이 완료되지 못했습니다." + `[질문 구체화]`) 바로 아래에 `low-confidence-warning` 배너("지식베이스와의 관련도가 낮아 답변이 부정확할 수 있습니다." + `[질문 구체화]` + `[답변 평가]`)가 중복 렌더링된다. 사용자는 서로 다른 원인의 경고 배너 2개와 중복된 `[질문 구체화]` 버튼을 동시에 보게 되며, 정작 `budget-exhausted-warning` 배너 자체에는 SPEC-100에서 다른 경고 배너들에 일관되게 배치한 `[답변 평가]` 바로가기 버튼이 빠져 있다.
넷째, `public-front/src/components/AiService.tsx:2379-2395` (`AiService`)의 하단 메타 배지 영역에서는 `msg.isBudgetExhausted === true`로 비평 검증이 아예 수행되지 않았음에도 `신뢰도: 0%` (`confidence-low` 적색 배지)가 그대로 표시된다. 사용자는 이를 "검증 미완료"가 아니라 "문서와 관련도가 0%인 오답"으로 오인하게 된다.
다섯째, `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:230-244` (`AskRequestedConsumer._process`)에서는 에이전틱 RAG 2회차 진행 중 사용자가 스트리밍을 중단하면 1회차에 수집된 `last_confidence`나 `last_missing`이 `is_cancelled=True`와 함께 세션에 영속화된다. 그러나 `public-front/src/components/AiService.tsx:2035-2042` (`AiService`)의 `isUngrounded`, `isLowConfidence`, `hasMissing` 판정 모두에 `!msg.isCancelled && !msg.isError` 가드가 빠져 있어, 중단되거나 오류가 발생한 메시지 버블에도 `has-ungrounded`·`has-low-confidence`·`has-missing` 클래스와 `[답변 신뢰도 낮음]`·`[추가 확인 필요]` 상단 배지가 오염 노출된다.
따라서 프론트엔드의 상태 판정 가드를 정정하여 예산 소진 답변과 저신뢰도 답변, 중단·에러 답변을 상호 배타적으로 명확히 구분하고, 미검증 답변의 신뢰도 표기와 평가 바로가기 액션을 일관되게 바로잡아야 한다.
## 요구사항
- [ ] `public-front/src/components/AiService.tsx`의 `isLowConfidence` 판정 조건에 `!msg.isBudgetExhausted && !msg.isCancelled && !msg.isError` 가드를 추가하여, 예산 소진·중단·에러 상태인 AI 메시지가 저신뢰도(`isLowConfidence`)로 오판정되지 않도록 수정한다.
- [ ] `public-front/src/components/AiService.tsx`의 `isUngrounded` 및 `hasMissing` 판정 조건에 `!msg.isCancelled && !msg.isError` 가드를 추가하여, 중단(`isCancelled`)되거나 실패(`isError`)한 AI 메시지 버블에 `has-ungrounded`, `has-low-confidence`, `has-missing` CSS 클래스 및 `low-confidence-badge`, `missing-warning-badge`가 렌더링되지 않도록 차단한다.
- [ ] `msg.isBudgetExhausted === true`이고 출처가 1건 이상 존재하는 AI 메시지(`confidence: 0.0` 또는 0.6 미만 포함)에서 `has-low-confidence` 클래스, `low-confidence-badge`, `low-confidence-warning` 배너가 렌더링되지 않고, `has-budget-exhausted` 클래스, `budget-exhausted-badge`, `budget-exhausted-warning` 배너만 단일 표시되어야 한다.
- [ ] `public-front/src/components/AiService.tsx`의 하단 메타 배지 영역(`message-meta-badges`)에서 `msg.isBudgetExhausted === true`인 경우, `신뢰도: 0%` 수치(`confidence-low`) 대신 `confidence-badge confidence-unverified` 클래스가 적용된 `신뢰도: 미검증` 배지(`data-testid="confidence-badge"`)를 렌더링한다.
- [ ] `public-front/src/components/AiService.tsx`의 `budget-exhausted-warning` 배너 액션 영역(`budget-exhausted-warning-actions`)에 `[답변 평가]` 버튼(`className="btn-warning-feedback"`, `data-testid="btn-budget-warning-feedback"`)을 추가한다. 클릭 시 `handleOpenFeedbackFromWarning(turnIndex)`를 호출하여 해당 답변의 평가 폼을 펼치고 포커스를 이동하며, 스트리밍 진행 중(`isStreaming === true`)에는 비활성화(`disabled`)되어야 한다.
- [ ] `public-front/src/components/AiService.css`에 `.confidence-badge.confidence-unverified` 및 `.confidence-badge.confidence-unverified .confidence-value` 스타일 규칙을 추가하여 저신뢰도 적색(`confidence-low`)과 시각적으로 구분되는 미검증(중립/호박색 계열) 배지 테마를 적용한다.
- [ ] 세션 복원(`handleLoadSession`) 시 저장된 예산 소진 턴(`isBudgetExhausted: true, confidence: 0.0`)과 1회차 메타데이터(`confidence`, `missing`)가 함께 저장된 중단 턴(`isCancelled: true`)에서도 실시간 스트리밍 완료 시와 동일한 배타성 및 미검증 표기가 일관되게 유지되어야 한다.
- [ ] 변경된 상태 판정, 배너 중복 억제, 미검증 신뢰도 표기, 평가 바로가기 버튼 동작 및 경계 케이스를 검증하는 단위 테스트를 `public-front/src/components/AiService.test.tsx`에 추가한다.
## 비요구사항 (Out of scope)
- 백엔드(`public-python-server`)의 `AgenticAskUseCase`나 `AskRequestedConsumer`에서 예산 소진 시 방출·저장하는 계약(`confidence: 0.0`, `isBudgetExhausted: true`)이나 에이전틱 예산 파라미터는 변경하지 않는다.
- `AnswerFeedback.tsx` 컴포넌트 내부 구조, 부정확 피드백 배너(`negative-feedback-warning`) 정책, 또는 피드백 API 스키마는 수정하지 않는다.
- 출처가 0건인 상태에서 예산이 소진된 경우의 근거 미발견 경고(`ungrounded-warning`) 노출 정책 자체는 제거하거나 변경하지 않는다.
- 지식베이스 문서 관리, 대화 세션 목록·검색·이름 변경, 실시간 채팅, 결제 화면은 건드리지 않는다.
## 프론트엔드
`public-front/src/components/AiService.tsx`
- `chatLog.map` 내부 상태 판정 정정 (`AiService.tsx:2035-2042`):
  - `isUngrounded`: `isAi && !msg.isCancelled && !msg.isError && isNoSources`로 변경.
  - `isLowConfidence`: `isAi && !msg.isCancelled && !msg.isError && !msg.isBudgetExhausted && !isNoSources && msg.confidence !== undefined && msg.confidence < 0.6`로 변경.
  - `hasMissing`: `isAi && !msg.isCancelled && !msg.isError && !isUngrounded && displayMissing.length > 0`로 변경.
- `budget-exhausted-warning` 배너 액션 보강 (`AiService.tsx:2229-2246`):
  - `budget-exhausted-warning-actions` 내부 `[질문 구체화]` 버튼 옆에 `[답변 평가]` 버튼 추가:
    - `type="button"`, `className="btn-warning-feedback"`, `data-testid="btn-budget-warning-feedback"`
    - `onClick={() => handleOpenFeedbackFromWarning(turnIndex)}`
    - `disabled={isStreaming}`
- 하단 메타 배지(`message-meta-badges`) 신뢰도 표기 분기 (`AiService.tsx:2357-2397`):
  - 컨테이너 표시 조건에 `msg.isBudgetExhausted` 포함 (백엔드 응답에 `confidence`가 생략되고 `isBudgetExhausted: true`만 온 경우에도 `신뢰도: 미검증` 배지가 일관되게 표시되도록 보장).
  - `msg.isBudgetExhausted`가 참이면 `confidence-badge confidence-unverified` 클래스와 `<span className="confidence-label">신뢰도:</span><span className="confidence-value">미검증</span>`을 렌더링한다.
  - `msg.isBudgetExhausted`가 거짓이고 `msg.confidence !== undefined`인 경우에는 기존과 동일하게 `confidence-high` / `confidence-medium` / `confidence-low` 및 퍼센트 수치(`Math.round(msg.confidence * 100)%`)를 렌더링한다.

`public-front/src/components/AiService.css`
- `.confidence-badge.confidence-unverified` (배경·테두리) 및 `.confidence-badge.confidence-unverified .confidence-value` (텍스트 색상) 스타일을 `.confidence-badge.confidence-low` 아래(`AiService.css:1503-1525`)에 추가하여 적색 저신뢰도 배지와 명확히 구분되는 호박/중립 계열 스타일을 부여한다.

`public-front/src/components/AiService.test.tsx`
- 예산 소진 + 출처 존재 + `confidence: 0.0` 응답(스트리밍 완료 및 세션 복원)에서 `low-confidence-badge`, `low-confidence-warning`, `has-low-confidence`가 미노출되고 `신뢰도: 미검증` (`confidence-unverified`)만 노출되는지 검증하는 단위 테스트 추가.
- `budget-exhausted-warning` 배너 내 `[답변 평가]` 버튼 클릭 시 평가 폼이 열리고, 스트리밍 중에는 비활성화되는지 검증하는 단위 테스트 추가.
- `isCancelled: true` 또는 `isError: true` 메시지에 낮은 `confidence`나 `missing`이 포함되어 있어도 `low-confidence-badge`, `missing-warning-badge`, `has-ungrounded`, `has-low-confidence`, `has-missing`이 렌더링되지 않는지 검증하는 경계 테스트 추가.
## 수용 기준 (Acceptance Criteria)
- Given 에이전틱 RAG 질의가 출처 1건 이상을 확보했으나 시간·토큰 예산이 소진되어 `confidence: 0.0`, `isBudgetExhausted: true`로 완료되었을 때
  When 해당 AI 메시지 버블이 화면에 렌더링되면
  Then `budget-exhausted-badge`와 `budget-exhausted-warning` 배너 및 `has-budget-exhausted` 클래스만 표시되고, `low-confidence-badge`, `low-confidence-warning` 배너, `has-low-confidence` 클래스는 렌더링되지 않는다.
- Given `isBudgetExhausted: true`인 AI 메시지가 화면에 렌더링될 때
  When 하단 메타 배지(`confidence-badge`)를 확인하면
  Then `신뢰도: 0%`나 `confidence-low` 클래스 대신 `confidence-unverified` 클래스가 적용된 `신뢰도: 미검증` 텍스트가 표시된다.
- Given `budget-exhausted-warning` 배너가 표시된 세션 내 AI 메시지가 있을 때
  When 사용자가 배너 내 `[답변 평가]`(`btn-budget-warning-feedback`) 버튼을 클릭하면
  Then 해당 턴의 `AnswerFeedback` 평가 입력 폼이 즉시 펼쳐지고 포커스가 이동하며, 다른 질문이 스트리밍 중일 때는 버튼이 비활성화(`disabled`)된다.
- Given `isBudgetExhausted: false`(또는 미지정)이고 출처가 1건 이상 존재하며 `confidence: 0.45`로 정상 비평이 완료된 저신뢰도 답변일 때 (경계 케이스)
  When 해당 AI 메시지 버블이 화면에 렌더링되면
  Then 기존과 동일하게 `has-low-confidence` 클래스, `low-confidence-badge`, `low-confidence-warning` 배너 및 `신뢰도: 45%`(`confidence-low`) 배지가 정상 렌더링된다.
- Given 세션 복원 시 `isBudgetExhausted: true`이고 `confidence` 필드가 누락(`undefined`)된 예산 소진 턴이 로드될 때 (경계 케이스)
  When 화면에 렌더링되면
  Then 에러 없이 `budget-exhausted-badge`, `budget-exhausted-warning` 배너와 `신뢰도: 미검증`(`confidence-unverified`) 배지가 표시된다.
- Given 세션 복원 시 에이전틱 2회차 도중 중단되어 `isCancelled: true`, `confidence: 0.4`, `missing: ["세부 조건"]`, `sources: [...]`가 함께 저장된 중단 턴이 로드될 때 (경계 케이스)
  When 해당 메시지 버블이 화면에 렌더링되면
  Then `[생성 중단됨]` 상태만 표시되고 `low-confidence-badge`, `missing-warning-badge`, `has-low-confidence`, `has-missing`, `has-ungrounded`는 렌더링되지 않는다.
## 참고
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2035-2042` (`AiService`의 `isUngrounded`, `isLowConfidence`, `hasMissing` 상태 판정)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2076-2109` (`AiService`의 메시지 버블 클래스 및 상단 메타 배지 렌더링)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2219-2350` (`AiService`의 `budget-exhausted-warning` 및 `low-confidence-warning` 배너 렌더링)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2357-2397` (`AiService`의 `message-meta-badges` 및 `confidence-badge` 렌더링)
- 고쳐야 할 자리: `public-front/src/components/AiService.css:1478-1525` (`.confidence-badge` 수준별 스타일)
- 관련 백엔드 계약: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:186-204` (`AgenticAskUseCase.execute`)
- 관련 백엔드 이벤트/영속화: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:230-264` (`AskRequestedConsumer._process`)
- 관련 기존 테스트: `public-front/src/components/AiService.test.tsx:18237-18723` (`SPEC-116` 테스트 스위트)
