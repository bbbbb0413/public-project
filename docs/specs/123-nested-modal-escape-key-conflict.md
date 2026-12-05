---
id: SPEC-123
title: 채팅 모달 내 중첩 모달·제목 편집 Escape 키 충돌 수정 및 최상위 레이어 단일 닫기 통합
status: ready
targets: [front]
stages: [frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "사용자가 답변을 스스로 확인할 수 있어야 한다"는 원칙을 따른다. 이번 분기 제품 방향은 "답변을 믿을 수 있게 만든다"이며, 사용자가 답변의 근거 청크를 열어 원문을 대조하고 다시 답변으로 돌아오는 경험이 그 핵심이다. 이 개선은 바로 그 방향에 닿아, 채팅 모달 내부에서 근거 청크 열람 모달이나 보관·삭제 확인 모달을 열고 `Escape` 키로 돌아올 때 채팅 모달 전체가 함께 닫혀 버리는 결함을 바로잡는다.
현재 `public-front/src/components/AiService.tsx`에는 `document.addEventListener('keydown', ...)` 리스너가 6개의 독립된 `useEffect`로 분산 등록되어 있으며, 상위 채팅 모달 리스너가 하위 모달이나 인라인 편집 상태를 전혀 확인하지 않는다. 이로 인해 이미 배송된 여러 핵심 기능의 키보드 닫기·안전장치 성과가 훼손되고 있다.
첫째, 채팅 모달이 열린 상태(`isChatOpen === true`)에서 등록되는 `public-front/src/components/AiService.tsx:825-833` (`AiService`)의 `handleKeyDown`은 다른 하위 모달이 열려 있는지 검사하지 않고 `e.key === 'Escape'`이면 무조건 `setIsChatOpen(false)`를 호출한다. 그 결과 채팅 모달 위에서 열리는 4개 하위 모달 모두에서 `Escape` 키를 누르면 하위 모달과 상위 채팅 모달이 동시에 닫혀 버린다.
- 청크 열람 모달 (`public-front/src/components/AiService.tsx:1083-1092`, `AiService`, SPEC-083·096·106·111): 사용자가 답변 출처의 `[청크 목록]`·`[전문 보기]`·`[청크 #N]`을 열어 원문을 확인한 뒤 `Escape`로 답변 화면에 돌아가려 하면 청크 모달과 함께 채팅 모달 전체가 닫혀 근거 확인 흐름이 끊긴다.
- 답변 보관 메모 모달 (`public-front/src/components/AiService.tsx:1094-1103`, `AiService`, SPEC-090): 메모 작성을 취소하려고 `Escape`를 누르면 보관 모달과 채팅 모달이 함께 닫힌다.
- 대화 삭제 확인 모달 (`public-front/src/components/AiService.tsx:964-973`, `AiService`, SPEC-058) 및 보관 항목 삭제 확인 모달 (`public-front/src/components/AiService.tsx:1003-1012`, `AiService`, SPEC-102): 삭제를 취소하려고 `Escape`를 누르면 확인 모달과 채팅 모달이 동시에 닫힌다.
둘째, 비동기 저장·삭제 작업이 진행 중일 때 레이어 붕괴가 발생한다. `isSavingBookmark === true` (`AiService.tsx:1097`), `isDeletingSession === true` (`AiService.tsx:967`), `isDeletingBookmark === true` (`AiService.tsx:1006`) 상태에서 사용자가 `Escape`를 누르면 각 하위 모달은 닫힘을 막아 화면에 유지되지만, 동시에 실행되는 `AiService.tsx:828` 리스너가 배경의 채팅 모달(`isChatOpen`)만 닫아 버린다. 기존 단위 테스트(`public-front/src/components/AiService.test.tsx:5330-5366`, `:8270-8301`, `:12384-12420`)는 하위 모달이 남아 있는지만 단언했기 때문에 이 회귀를 놓치고 있었다.
셋째, 세션 제목 인라인 편집 모드(`editingSessionId !== null`, SPEC-118)에서는 `public-front/src/components/AiService.tsx:1801-1806`, `:1952-1957` (`AiService`)의 입력창 `onKeyDown`에만 `Escape` 취소 처리가 붙어 있다. 편집 중 포커스가 입력창 바깥으로 이동한 상태에서 `Escape`를 누르면 `input` 핸들러가 실행되지 않고 `document` 리스너(`AiService.tsx:828`)가 실행되어 편집 취소 대신 채팅 모달 전체가 닫힌다.
넷째, `public-front/src/components/AiService.tsx:825-833` (`AiService`)은 채팅 모달 열림 시 입력창 포커스 타이머(`setTimeout(() => chatInputRef.current?.focus(), 50)`)를 `Escape` 키 리스너 `useEffect` 안에 함께 묶어 두었고 `clearTimeout` 정리도 빠져 있다. `Escape` 리스너를 단일 통합할 때 포커스 타이머를 분리·정리해야 하위 모달 개폐 시 입력창이 불필요하게 재포커스되는 부작용을 막을 수 있다.
따라서 `AiService.tsx`에 흩어진 6개의 `document` `keydown` 리스너를 최상위 레이어 1개만 닫는 단일 우선순위 핸들러로 통합하여, 중첩 모달·진행 중 비동기 작업·세션 제목 편집 중 `Escape` 입력이 항상 의도한 최상위 레이어에만 적용되도록 바로잡아야 한다.
## 요구사항
- [ ] `public-front/src/components/AiService.tsx`의 분산된 6개 `document` `keydown` `useEffect`(`isChatOpen`, `deletingDoc`, `deletingSession`, `deletingBookmark`, `viewingChunksDoc`, `bookmarkModalTarget`)를 제거하고, 활성화된 최상위 레이어 하나만 처리하는 단일 `Escape` 키 디스패처 `useEffect`로 통합한다.
- [ ] 단일 `Escape` 키 디스패처는 시각적 Z-순서(렌더 순서)에 맞춰 다음 우선순위로 단 1개 레이어만 처리하고 즉시 반환(`return`)해야 한다: (1) `bookmarkModalTarget` -> (2) `viewingChunksDoc` -> (3) `deletingBookmark` -> (4) `deletingSession` -> (5) `deletingDoc` -> (6) `editingSessionId` -> (7) `isChatOpen`.
- [ ] 채팅 모달(`isChatOpen === true`) 안에서 `viewingChunksDoc`, `bookmarkModalTarget`, `deletingBookmark`, `deletingSession` 중 하나가 열려 있을 때 `Escape`를 1회 입력하면 해당 하위 모달만 닫히고 채팅 모달(`.chat-modal`)은 열린 상태를 유지해야 한다. 이후 열린 하위 모달이 없는 상태에서 `Escape`를 한 번 더 입력하면 채팅 모달이 닫혀야 한다.
- [ ] 하위 모달의 비동기 작업이 진행 중(`isSavingBookmark`, `isDeletingBookmark`, `isDeletingSession`, `isDeleting` 중 해당 최상위 모달의 플래그가 `true`)일 때 `Escape`를 입력하면 해당 하위 모달과 상위 채팅 모달 모두 닫히지 않고 현재 상태를 유지해야 한다.
- [ ] 채팅 모달 안에서 세션 제목 인라인 편집 모드(`editingSessionId !== null`)가 활성화된 상태에서 입력창 포커스 여부와 무관하게 `Escape`를 1회 입력하면 편집 모드만 취소(`editingSessionId = null`, `editingTitle = ''`)되고 채팅 모달은 열린 상태를 유지해야 한다.
- [ ] 허브 화면(`isChatOpen === false`)에서 `deletingDoc`(문서 삭제 확인 모달) 또는 `viewingChunksDoc`(문서 목록 청크 열람 모달)가 열려 있을 때 `Escape` 키 닫기 및 `isDeleting === true` 시 닫힘 차단 동작이 기존과 동일하게 유지되어야 한다.
- [ ] `AiService.tsx:831`의 채팅 입력창 포커스 타이머(`setTimeout(() => chatInputRef.current?.focus(), 50)`)를 `Escape` 리스너에서 분리해 `[isChatOpen]` 전용 `useEffect`로 이동하고 `clearTimeout` 클린업을 추가하여, 하위 모달이 열리거나 닫힐 때 포커스 타이머가 재실행되지 않도록 한다.
- [ ] `handleCloseChunksModal`을 `useCallback`으로 안정화하여 단일 `Escape` 키 `useEffect`의 의존성 배열에서 안전하게 참조되도록 한다.
- [ ] `public-front/src/components/AiService.test.tsx`에 4개 하위 모달 각각의 `Escape` 닫기 시 채팅 모달 유지, 연속 `Escape` 2회 입력 시 순차 닫기, 비동기 저장·삭제 진행 중 `Escape` 시 상위 채팅 모달 유지, 세션 제목 편집 중 포커스 이탈 상태의 `Escape` 취소 시 채팅 모달 유지, 허브 화면 `deletingDoc`·`viewingChunksDoc` 동작을 검증하는 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- `public-front/src/components/ai/PromptSettingsModal.tsx`의 키보드 `Escape` 지원 추가나 삭제·초기화 확인 대화상자 추가는 이번 범위에 포함하지 않는다.
- `AiService.tsx`의 마우스 오버레이 클릭 닫기 동작, 컴포넌트 분할 리팩터링, CSS 스타일(`AiService.css`)은 변경하지 않는다.
- 스트리밍 진행 중(`isStreaming === true`) 최상위 채팅 모달 자체의 `Escape` 또는 `[✕]` 닫기 정책(닫힘 차단이나 자동 취소 연동)은 변경하지 않는다.
- 백엔드(`public-server`, `public-python-server`) 및 다른 화면(`Payment.tsx`, `ChatRoom.tsx`, `AnswerFeedback.tsx`)은 건드리지 않는다.
## 프론트엔드
`public-front/src/components/AiService.tsx`
- 포커스 전용 `useEffect` 분리 (`AiService.tsx:825-833` 대체):
  - `isChatOpen`이 `true`가 될 때만 50ms 후 `chatInputRef.current?.focus()`를 실행하고, 반환 클린업에서 `clearTimeout(timer)`를 호출한다.
- `handleCloseChunksModal` (`AiService.tsx:1069-1081`)을 `useCallback(..., [])`으로 감싼다.
- 기존 6개 `document.addEventListener('keydown', ...)` `useEffect`(`AiService.tsx:825-833`, `:933-942`, `:964-973`, `:1003-1012`, `:1083-1092`, `:1094-1103`)를 제거하고 단일 `useEffect`로 통합한다:
  - 어떤 레이어도 열려 있지 않으면(`!bookmarkModalTarget && !viewingChunksDoc && !deletingBookmark && !deletingSession && !deletingDoc && !editingSessionId && !isChatOpen`) 리스너를 등록하지 않는다.
  - `e.key !== 'Escape'`이면 즉시 반환한다.
  - 우선순위 분기:
    - `if (bookmarkModalTarget)`: `!isSavingBookmark`일 때만 `handleCloseBookmarkModal()` 호출 후 `return`
    - `if (viewingChunksDoc)`: `handleCloseChunksModal()` 호출 후 `return`
    - `if (deletingBookmark)`: `!isDeletingBookmark`일 때만 `setDeletingBookmark(null)` 호출 후 `return`
    - `if (deletingSession)`: `!isDeletingSession`일 때만 `setDeletingSession(null)` 호출 후 `return`
    - `if (deletingDoc)`: `!isDeleting`일 때만 `setDeletingDoc(null)` 호출 후 `return`
    - `if (editingSessionId)`: `setEditingSessionId(null); setEditingTitle('');` 호출 후 `return`
    - `if (isChatOpen)`: `setIsChatOpen(false)` 호출
- 입력창 인라인 편집 `onKeyDown`(`AiService.tsx:1801-1806`, `:1952-1957`)은 입력창 내부 포커스 시 기존대로 `e.stopPropagation(); handleCancelRenameSession(e);`를 유지하여 단일 키 입력으로 중복 처리되지 않도록 한다.
`public-front/src/components/AiService.test.tsx`
- 신규 테스트 스위트에서 아래 수용 기준과 경계 케이스를 모두 검증한다. 기존 `Escape` 테스트(`AiService.test.tsx:2568`, `:2734`, `:5152`, `:5330`, `:7311`, `:8068`, `:8270`, `:10239`, `:12318`, `:12384`, `:19431`)가 깨지지 않고 모두 통과하는지 확인한다.
## 수용 기준 (Acceptance Criteria)
- Given 채팅 모달이 열린 상태에서 AI 답변의 참고 문서 `[청크 목록]`을 클릭해 청크 열람 모달(`chunks-modal`)을 열었을 때
  When 사용자가 `Escape` 키를 1회 누르면
  Then 청크 열람 모달만 닫히고 채팅 모달(`.chat-modal`)과 현재 대화 로그는 화면에 그대로 유지된다.
- Given 위 상태에서 청크 열람 모달이 닫힌 뒤 열린 하위 모달이 없을 때
  When 사용자가 `Escape` 키를 1회 더 누르면
  Then 채팅 모달(`.chat-modal`)이 닫힌다.
- Given 채팅 모달이 열린 상태에서 답변 보관 메모 모달(`bookmark-note-modal`), 대화 삭제 확인 모달(`session-delete-modal`), 또는 보관 항목 삭제 확인 모달(`bookmark-delete-modal`)을 열었을 때
  When 사용자가 `Escape` 키를 1회 누르면
  Then 열려 있던 해당 하위 모달만 닫히고 채팅 모달(`.chat-modal`)은 열린 상태를 유지한다.
- Given 채팅 모달 내부에서 답변 보관(`isSavingBookmark === true`), 대화 삭제(`isDeletingSession === true`), 또는 보관 항목 삭제(`isDeletingBookmark === true`) API 요청이 진행 중일 때 (경계 케이스)
  When 사용자가 `Escape` 키를 누르면
  Then 진행 중인 하위 모달과 배경의 채팅 모달(`.chat-modal`) 모두 닫히지 않고 그대로 유지된다.
- Given 채팅 모달에서 세션 제목 인라인 편집 모드(`editingSessionId !== null`)를 켠 뒤 입력창 바깥으로 포커스가 이동한 상태일 때 (경계 케이스)
  When 사용자가 `document` 수준에서 `Escape` 키를 1회 누르면
  Then 제목 편집 모드만 취소되어 원래 제목이 복원되고 채팅 모달(`.chat-modal`)은 닫히지 않는다.
- Given 채팅 모달이 닫힌 허브 화면에서 문서 삭제 확인 모달(`deletingDoc`)이 열려 있고 삭제 API가 진행 중(`isDeleting === true`)일 때 (경계 케이스)
  When 사용자가 `Escape` 키를 누르면
  Then 문서 삭제 확인 모달이 닫히지 않으며, 진행 중이 아닌 상태(`isDeleting === false`)에서 `Escape` 키를 누르면 정상적으로 닫힌다.
## 참고
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:825-833` (`AiService`의 `isChatOpen` `keydown` 리스너 및 입력창 포커스 타이머)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:933-942` (`AiService`의 `deletingDoc` `keydown` 리스너)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:964-973` (`AiService`의 `deletingSession` `keydown` 리스너)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1003-1012` (`AiService`의 `deletingBookmark` `keydown` 리스너)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1069-1103` (`handleCloseChunksModal`, `viewingChunksDoc` 및 `bookmarkModalTarget` `keydown` 리스너)
- 관련 구현: `public-front/src/components/AiService.tsx:428-432` (`handleCloseBookmarkModal`)
- 관련 구현: `public-front/src/components/AiService.tsx:1679-1692`, `:1801-1806`, `:1952-1957`, `:2803-3123` (`AiService`의 채팅 모달, 인라인 제목 편집, 하위 모달 5종 렌더 순서)
- 관련 기존 테스트: `public-front/src/components/AiService.test.tsx:5152-5175`, `:5330-5366`, `:8270-8301`, `:10321-10330`, `:12384-12420`, `:19473-19483`
