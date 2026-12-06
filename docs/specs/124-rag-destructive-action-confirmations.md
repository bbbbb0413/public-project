---
id: SPEC-124
title: 답변 평가 삭제 및 개인 프롬프트 슬롯 삭제·초기화 인라인 확인 안전장치 추가
status: ready
targets: [front]
stages: [frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, 사용자가 틀렸다고 판단한 답을 시스템에 되돌려 줄 수단(답변 평가)과 답변의 근거 준수·형식을 제어하는 개인 시스템 프롬프트 설정을 제공하고 있다. 이 개선은 바로 그 방향에 닿아, 사용자가 남긴 답변 평가와 개인 프롬프트 슬롯이 클릭 실수 한 번으로 확인 절차 없이 영구 삭제·초기화되는 위험을 막아 평가·설정 흐름의 안전성을 확보한다.
현재 AI 작업 허브 내 다른 파괴적 동작은 모두 삭제 확인 안전장치를 갖추었다 — 지식베이스 문서 삭제(SPEC-013), 대화 세션 삭제(SPEC-058), 보관함 항목 삭제(SPEC-102). 반면 같은 RAG 핵심 흐름에 속한 두 독립 컴포넌트에는 확인 절차가 전혀 없어 되돌릴 수 없는 데이터 손실이 즉시 발생한다.
첫째, `public-front/src/components/AnswerFeedback.tsx:370-396` (`AnswerFeedback`)의 수정 폼 하단 `.feedback-actions` 영역에서 `[평가 삭제]` 버튼이 `[취소]`·`[평가 수정]` 버튼과 같은 행에 배치되어 있으며, 클릭 시 `public-front/src/components/AnswerFeedback.tsx:241-259` (`handleDelete`)가 즉시 `onDelete()` (`DELETE /ai/feedback`)를 호출한다. 사용자가 부정확 답변에 대해 선택한 사유 태그와 상세 의견(최대 1,000자)이 확인 없이 한 번의 클릭으로 즉시 삭제된다.
둘째, `public-front/src/components/ai/PromptSettingsModal.tsx:311-326` (`PromptSettingsModal`)의 슬롯 목록에서 `v{version} 삭제` 버튼 클릭 시 `public-front/src/components/ai/PromptSettingsModal.tsx:123-140` (`handleDeleteSlot`)가 확인 없이 즉시 `deleteMyPromptVersion(version)`을 호출해 저장해 둔 개인 프롬프트 슬롯을 영구 삭제한다.
셋째, `public-front/src/components/ai/PromptSettingsModal.tsx:359-367` (`PromptSettingsModal`)의 `[기본값으로 초기화]` 버튼 클릭 시 `public-front/src/components/ai/PromptSettingsModal.tsx:142-157` (`handleResetPrompt`)가 확인 없이 즉시 `resetMyPrompt()`를 호출해 현재 활성화된 개인 커스텀 프롬프트를 전역 기본값으로 되돌린다. 또한 모달이 닫혔다 다시 열릴 때나 다른 슬롯을 조작할 때 확인 상태를 안전하게 초기화할 장치가 필요하다.
중첩 모달을 추가로 띄우면 키보드 `Escape` 처리나 오버레이 겹침이 복잡해지므로, 각 컴포넌트 내부에서 2단계 인라인 확인 UI로 안전장치를 제공하면 기존 UX 흐름을 끊지 않으면서도 실수 클릭으로 인한 영구 삭제·초기화를 확실히 차단할 수 있다.
## 요구사항
- [ ] `public-front/src/components/AnswerFeedback.tsx`의 `AnswerFeedback`에서 `[평가 삭제]` 버튼 클릭 시 `onDelete()`를 즉시 호출하지 않고, 폼 하단 액션 영역(`.feedback-actions`)에 인라인 삭제 확인 상태(`confirmingDelete`)로 전환하여 안내 문구(`"평가를 삭제하시겠습니까?"`)와 `[삭제 확인]`(`btn-feedback-delete-confirm`), `[취소]`(`btn-feedback-delete-cancel`) 버튼을 노출한다.
- [ ] `AnswerFeedback`의 인라인 삭제 확인 상태에서 `[취소]`를 클릭하면 `onDelete()`를 호출하지 않고 일반 수정 폼 액션 버튼(`[평가 삭제]`, `[취소]`, `[평가 수정]`)으로 복귀하며, 기존 입력값(정확도·유용성·의견)은 그대로 유지한다.
- [ ] `AnswerFeedback`의 인라인 삭제 확인 상태에서 `[삭제 확인]`을 클릭하면 `onDelete()`를 호출하고, 삭제 진행 중(`deleting === true`)에는 `[삭제 중…]` 텍스트를 표시하며 확인·취소 버튼을 모두 비활성화(`disabled`)해 중복 요청을 차단한다.
- [ ] `AnswerFeedback`에서 삭제가 성공하면 확인 상태(`confirmingDelete`)를 초기화하고 기존과 동일하게 접힘 상태(`"이 답변을 평가하기"`)로 복귀하며 `onClose?.()`를 호출한다. 삭제가 실패하면 에러 메시지(`feedback-error`)를 표시하고 `confirmingDelete`를 해제해 입력값과 수정 폼을 유지한다. 폼을 닫거나(`handleCancel`), 다시 열거나(`handleOpen`), `existing` prop이 변경되거나, 평가를 제출(`handleSubmit`)할 때도 `confirmingDelete`를 `false`로 초기화한다.
- [ ] `public-front/src/components/ai/PromptSettingsModal.tsx`의 `PromptSettingsModal`에서 슬롯의 `v{version} 삭제` 버튼 클릭 시 `deleteMyPromptVersion`을 즉시 호출하지 않고, 해당 슬롯 행의 액션 영역을 인라인 삭제 확인 UI(`confirmingDeleteVersion === slot.version`)로 전환하여 `[v{version} 삭제 확인]` 및 `[취소]` 버튼을 노출한다.
- [ ] `PromptSettingsModal`에서 슬롯 삭제 확인 상태일 때 `[취소]`를 클릭하면 API를 호출하지 않고 원래 슬롯 버튼으로 복귀하며, `[v{version} 삭제 확인]`을 클릭하면 `deleteMyPromptVersion(slot.version)`을 호출하고 진행 중(`promptSaving === true`)에는 버튼을 비활성화한다.
- [ ] `PromptSettingsModal`에서 `[기본값으로 초기화]` 버튼 클릭 시 `resetMyPrompt`를 즉시 호출하지 않고, 하단 버튼 영역 또는 인라인 확인 바에 초기화 확인 상태(`confirmingReset === true`)로 전환하여 안내 문구(`"기본 프롬프트로 초기화하시겠습니까?"`)와 `[초기화 확인]`, `[취소]` 버튼을 노출한다.
- [ ] `PromptSettingsModal`에서 초기화 확인 상태일 때 `[취소]`를 클릭하면 API를 호출하지 않고 일반 하단 버튼으로 복귀하며, `[초기화 확인]`을 클릭하면 `resetMyPrompt()`를 호출하고 진행 중(`promptSaving === true`)에는 버튼을 비활성화한다.
- [ ] `PromptSettingsModal`에서 두 인라인 확인 상태(`confirmingDeleteVersion`, `confirmingReset`)는 상호 배타적으로 동작해야 한다(한 슬롯의 삭제 확인을 열면 다른 슬롯의 삭제 확인 및 초기화 확인을 해제하고, 초기화 확인을 열면 슬롯 삭제 확인을 해제한다). 또한 모달이 닫히거나 다시 열릴 때(`isOpen` 변경), 또는 저장·활성화·삭제·초기화 요청이 완료/실패할 때 모든 확인 상태를 초기화한다.
- [ ] `public-front/src/components/AiService.css`에 `AnswerFeedback` 인라인 삭제 확인 영역(`.feedback-delete-confirm`, `.btn-feedback-delete-confirm`, `.btn-feedback-delete-cancel`) 스타일을 추가하여 위험 확인 버튼과 취소 버튼이 시각적으로 명확히 구분되도록 한다.
- [ ] 기존 테스트(`public-front/src/components/AnswerFeedback.test.tsx`, `public-front/src/components/ai/PromptSettingsModal.test.tsx`, `public-front/src/components/AiService.test.tsx`의 평가 삭제·프롬프트 슬롯 삭제 테스트)를 2단계 확인 흐름에 맞게 갱신하고, 1차 클릭 미호출·취소 복귀·상호 배타 전환·진행 중 비활성화·실패 복구 경계 케이스를 검증하는 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- `public-front/src/components/AiService.tsx` 본체 코드(답변 버블 보관 해제 `handleToggleAnswerBookmark`, 중첩 모달 `Escape` 핸들러 등)는 대기 중인 SPEC-119·121·122·123과의 충돌을 피하기 위해 수정하지 않는다. (단, 기존 `AiService.test.tsx`에서 `AnswerFeedback`·`PromptSettingsModal`을 통합 검증하는 삭제 테스트 케이스는 2단계 확인 클릭에 맞춰 갱신한다.)
- 관리자 화면(`public-front/src/components/admin/PromptManagement.tsx`, `UserManagement.tsx`)의 전역 프롬프트 전환·사용자 관리 확인 절차는 이번 범위에서 제외한다.
- 백엔드(`public-server`, `public-python-server`) API, DTO, 데이터베이스 스키마 및 삭제/초기화 엔드포인트 계약은 변경하지 않는다.
- `window.confirm` 같은 브라우저 기본 동기 다이얼로그나 새로운 중첩 모달 오버레이는 사용하지 않고, 각 컴포넌트 내부의 인라인 2단계 확인 UI로만 구현한다.
## 프론트엔드
`public-front/src/components/AnswerFeedback.tsx`
- 상태 `const [confirmingDelete, setConfirmingDelete] = useState(false);`를 추가한다.
- `resetForm` (`AnswerFeedback.tsx:155-161`), `existing !== prevExisting` 동기화 분기 (`AnswerFeedback.tsx:142-149`), `forceOpen !== prevForceOpen` 분기 (`AnswerFeedback.tsx:164-174`), `handleSubmit` 진입부 (`AnswerFeedback.tsx:217-220`)에서 `setConfirmingDelete(false)`를 함께 실행한다.
- `.feedback-actions` (`AnswerFeedback.tsx:369-396`)에서 `confirmingDelete`가 `true`이면 기존 `[평가 삭제]`·`[취소]`·`[평가 수정]` 대신 인라인 확인 컨테이너(`.feedback-delete-confirm`, `data-testid="feedback-delete-confirm"`)를 렌더링한다:
  - 확인 문구 `<span>평가를 삭제하시겠습니까?</span>`
  - 취소 버튼: `type="button"`, `className="btn-feedback-delete-cancel"`, 텍스트 `"취소"`, `disabled={isBusy}`, 클릭 시 `setConfirmingDelete(false)`
  - 삭제 확인 버튼: `type="button"`, `className="btn-feedback-delete-confirm"`, 텍스트 `{deleting ? '삭제 중…' : '삭제 확인'}`, `disabled={isBusy}`, 클릭 시 `handleDelete` 실행
- `confirmingDelete`가 `false`이면 기존과 동일하게 `[평가 삭제]` 버튼을 렌더링하되, 클릭 핸들러를 `handleDelete` 대신 `() => { setError(null); setConfirmingDelete(true); }`로 변경한다.
- `handleDelete` (`AnswerFeedback.tsx:241-259`) 완료 시 `finally`에서 `setConfirmingDelete(false)`와 `setDeleting(false)`를 처리하여 성공·실패 어느 쪽에서도 확인 UI가 고착되지 않도록 한다.

`public-front/src/components/ai/PromptSettingsModal.tsx`
- 상태 `const [confirmingDeleteVersion, setConfirmingDeleteVersion] = useState<number | null>(null);`과 `const [confirmingReset, setConfirmingReset] = useState(false);`를 추가한다.
- `useEffect` (`PromptSettingsModal.tsx:41-71`)에서 `isOpen`이 변경될 때(`!isOpen` 또는 열림 초기화 시) `setConfirmingDeleteVersion(null)`과 `setConfirmingReset(false)`를 수행해 모달을 닫았다 다시 열어도 이전 확인 상태가 남지 않게 한다.
- 다른 작업(`handleSavePrompt`, `handleActivateSlot`) 시작 시에도 두 확인 상태를 초기화한다.
- 슬롯 행 액션 영역 (`PromptSettingsModal.tsx:292-327`):
  - `confirmingDeleteVersion === slot.version`인 경우 `v{slot.version} 삭제` 버튼 대신 인라인 확인 그룹(`data-testid={`slot-delete-confirm-${slot.version}`}`)을 렌더링한다:
    - `[v{slot.version} 삭제 확인]` 버튼 (`disabled={promptSaving}`, 클릭 시 `handleDeleteSlot(slot.version)`)
    - `[취소]` 버튼 (`aria-label={`v${slot.version} 삭제 취소`}`, `disabled={promptSaving}`, 클릭 시 `setConfirmingDeleteVersion(null)`)
  - 확인 상태가 아닌 경우 기존 `v{slot.version} 삭제` 버튼 클릭 시 `setConfirmingReset(false); setConfirmingDeleteVersion(slot.version);`을 호출한다.
- 하단 액션 영역 (`PromptSettingsModal.tsx:351-383`):
  - `confirmingReset === true`이고 `isMyCustomPrompt === true`인 경우 인라인 초기화 확인 바(`data-testid="prompt-reset-confirm"`)를 표시해 `"기본 프롬프트로 초기화하시겠습니까?"` 안내와 `[초기화 확인]`(`disabled={promptSaving}`, 클릭 시 `handleResetPrompt`)·`[취소]`(`aria-label="초기화 취소"`, `disabled={promptSaving}`, 클릭 시 `setConfirmingReset(false)`) 버튼을 노출한다.
  - `confirmingReset === false`일 때 `[기본값으로 초기화]` 버튼 클릭 시 `setConfirmingDeleteVersion(null); setConfirmingReset(true);`을 호출한다.
- `handleDeleteSlot` (`PromptSettingsModal.tsx:123-140`)과 `handleResetPrompt` (`PromptSettingsModal.tsx:142-157`)의 `finally` 블록에서 각각 `setConfirmingDeleteVersion(null)`, `setConfirmingReset(false)`를 호출해 완료·실패 후 확인 상태를 정리한다.

`public-front/src/components/AiService.css`
- `public-front/src/components/AiService.css:2721-2776` 인근에 `.feedback-delete-confirm`, `.feedback-delete-confirm-text`, `.btn-feedback-delete-confirm`(위험 강조 배경 `#dc2626`, 흰색 텍스트), `.btn-feedback-delete-cancel` 및 `:disabled` 스타일을 추가한다.
## 수용 기준 (Acceptance Criteria)
- Given 기존 평가가 등록된 `AnswerFeedback` 수정 폼이 열린 상태에서
  When 사용자가 `[평가 삭제]` 버튼을 1회 클릭하면
  Then `onDelete`는 호출되지 않고 `"평가를 삭제하시겠습니까?"` 문구와 `[삭제 확인]`, `[취소]` 버튼이 표시된다.
- Given `AnswerFeedback`이 인라인 삭제 확인 상태일 때
  When 사용자가 `[취소]` 버튼을 클릭하면
  Then `onDelete`는 호출되지 않고 원래 수정 폼 버튼(`[평가 삭제]`, `[취소]`, `[평가 수정]`)으로 돌아가며, 기존 선택된 정확도·유용성·의견 입력값이 그대로 유지된다.
- Given `AnswerFeedback`이 인라인 삭제 확인 상태일 때
  When 사용자가 `[삭제 확인]` 버튼을 클릭하면
  Then `onDelete`가 1회 호출되고, 비동기 요청 진행 중에는 `[삭제 중…]`이 표시되며 확인·취소 버튼이 모두 비활성화되고, 완료 시 접힘 상태(`"이 답변을 평가하기"`)로 복귀한다.
- Given `AnswerFeedback`에서 `[삭제 확인]` 클릭 후 `onDelete`가 예외로 실패할 때(경계 케이스)
  When 에러 응답을 처리하면
  Then 에러 메시지(`"평가를 삭제하지 못했습니다. 잠시 후 다시 시도해 주세요."`)가 노출되고 인라인 확인 상태가 해제되어 기존 입력값과 `[평가 삭제]` 버튼이 활성 상태로 복원된다.
- Given `AnswerFeedback`이 인라인 삭제 확인 상태일 때 외부 `existing` prop이 변경되거나 폼을 닫았다 다시 여는 경우(경계 케이스)
  When 컴포넌트 상태가 갱신되면
  Then 인라인 삭제 확인 상태가 남아 있지 않고 일반 수정 폼 상태로 초기화된다.
- Given `PromptSettingsModal`에 커스텀 슬롯 `v1`, `v2`가 표시된 상태에서
  When 사용자가 `v1 삭제` 버튼을 1회 클릭하면
  Then `deleteMyPromptVersion`은 호출되지 않고 `v1` 슬롯 행에 `[v1 삭제 확인]`과 `[취소]` 버튼이 표시된다. 이어서 `v2 삭제` 버튼을 클릭하면(경계 케이스) `v1`의 확인 상태는 해제되고 `v2` 슬롯 행만 확인 상태로 전환된다.
- Given `PromptSettingsModal`에서 `v1` 슬롯 삭제 확인 상태일 때
  When 사용자가 `[v1 삭제 확인]` 버튼을 클릭하면
  Then `deleteMyPromptVersion(1)`이 1회 호출되고 슬롯 목록과 메시지가 갱신되며 확인 상태가 종료된다. 반대로 `[취소]`를 클릭하면 API가 호출되지 않고 원래 버튼으로 복귀한다.
- Given `PromptSettingsModal`에서 커스텀 프롬프트를 사용 중일 때
  When 사용자가 `[기본값으로 초기화]` 버튼을 1회 클릭하면
  Then `resetMyPrompt`는 호출되지 않고 `"기본 프롬프트로 초기화하시겠습니까?"` 안내와 `[초기화 확인]`, `[취소]` 버튼이 표시되며, 이전에 열려 있던 슬롯 삭제 확인 상태는 자동으로 해제된다.
- Given `PromptSettingsModal`에서 초기화 확인 상태일 때
  When 사용자가 `[초기화 확인]` 버튼을 클릭하면
  Then `resetMyPrompt()`가 1회 호출되고 기본 프롬프트 상태로 갱신된다. 진행 중(`promptSaving === true`)에는 확인·취소 버튼이 비활성화된다.
- Given `PromptSettingsModal`에서 삭제 또는 초기화 확인 상태가 열린 채로 모달을 닫았다가 다시 열 때(경계 케이스)
  When 모달이 다시 마운트/오픈되면
  Then 이전 확인 상태가 유지되지 않고 기본 목록·버튼 상태로 표시된다.
- Given `PromptSettingsModal`에서 `deleteMyPromptVersion` 또는 `resetMyPrompt` 요청이 실패할 때(경계 케이스)
  When 예외가 처리되면
  Then 에러 메시지가 노출되고 인라인 확인 상태가 해제되어 사용자가 다시 시도할 수 있다.
## 참고
- 고쳐야 할 자리: `public-front/src/components/AnswerFeedback.tsx:125-191` (`AnswerFeedback` 상태 관리 및 `resetForm`, `handleOpen`, `handleCancel`)
- 고쳐야 할 자리: `public-front/src/components/AnswerFeedback.tsx:241-259` (`handleDelete`) 및 `:369-396` (`.feedback-actions` 렌더링)
- 고쳐야 할 자리: `public-front/src/components/ai/PromptSettingsModal.tsx:18-75` (`PromptSettingsModal` 상태 관리 및 `useEffect`)
- 고쳐야 할 자리: `public-front/src/components/ai/PromptSettingsModal.tsx:123-157` (`handleDeleteSlot`, `handleResetPrompt`)
- 고쳐야 할 자리: `public-front/src/components/ai/PromptSettingsModal.tsx:292-327` (슬롯 삭제 버튼 영역) 및 `:351-383` (하단 초기화 버튼 영역)
- 고쳐야 할 자리: `public-front/src/components/AiService.css:2721-2776` (`.feedback-actions`, `.btn-feedback-delete` 스타일)
- 갱신 대상 기존 테스트: `public-front/src/components/AnswerFeedback.test.tsx:256-310`, `:523-540`
- 갱신 대상 기존 테스트: `public-front/src/components/ai/PromptSettingsModal.test.tsx:196-240`
- 갱신 대상 기존 테스트: `public-front/src/components/AiService.test.tsx:1836-1962`, `:3733-3765`, `:14753-14815`, `:17475-17485`
