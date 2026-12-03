---
id: SPEC-121
title: 채팅 모달 내부 에러 배너 가려짐 수정 및 세션·보관함·피드백 조회 침묵 실패 개선
status: ready
targets: [front]
stages: [frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "사용자가 답변을 스스로 확인할 수 있어야 한다"는 원칙 아래 "답변을 믿을 수 있게 만든다"를 이번 분기 목표로 삼고 있다. 이 개선은 바로 그 방향에 닿아, 채팅 모달 내부에서 발생하는 오류와 답변 평가·세션·보관함 조회 실패가 화면에 가려지거나 침묵으로 삼켜져 사용자가 잘못된 상태(부정확 평가가 누락된 채 검증 완료로 보이거나 빈 이력으로 오인되는 상태)를 믿어 버리는 문제를 바로잡는다.
현재 AI Q&A 채팅 모달은 이미 배송된 여러 기능의 오류 안내가 실제 브라우저 화면에서 전혀 보이지 않거나 침묵 처리되는 세 가지 구조적 결함을 안고 있다.
첫째, 채팅 모달 내부 오류 배너가 전체화면 오버레이 뒤에 완전히 가려진다. `public-front/src/components/AiService.tsx:1459` (`AiService`)의 `{errorMsg && <div className="error-banner">{errorMsg}</div>}`는 허브 루트(`.ai-service-container`)에 단독 배치되어 있으며, `public-front/src/components/AiService.tsx:1679-1692` (`AiService`)의 채팅 모달은 `public-front/src/components/AiService.css:637-648` (`.chat-modal-overlay`)에서 `position: fixed; inset: 0; z-index: 9999;`로 전체 뷰포트를 덮는다. 그 결과 채팅 모달이 열린 상태에서 호출되는 8개 오류 경로 — 답변 복사 실패(`public-front/src/components/AiService.tsx:268-277`, `handleCopyAnswer`, SPEC-008), 세션 보관 토글 실패(`public-front/src/components/AiService.tsx:330-348`, `handleToggleSessionBookmark`, SPEC-080·105), 세션 제목 변경 실패(`public-front/src/components/AiService.tsx:362-388`, `handleSaveRenameSession`, SPEC-118), 답변 보관 해제 실패(`public-front/src/components/AiService.tsx:396-417`, `handleToggleAnswerBookmark`, SPEC-109), 세션 로드 실패 및 고아 북마크 404 안내(`public-front/src/components/AiService.tsx:732-749`, `handleLoadSession`, SPEC-011·115), 세션 삭제 실패(`public-front/src/components/AiService.tsx:773-789`, `handleConfirmDeleteSession`, SPEC-058), 스트리밍 세부 에러 배너(`public-front/src/components/AiService.tsx:1227-1231`, `startQuestionStreaming`, SPEC-091) — 모두가 `setErrorMsg`를 호출하지만 사용자가 모달을 닫기 전까지 화면에서 보이지 않는다. 또한 에러 배너에 닫기 버튼이 없어 사용자가 오류를 확인한 뒤에도 직접 지울 수 없다.
둘째, 하위 북마크 모달 2종 역시 실패 시 재시도를 위해 모달을 유지하면서도 에러를 모달 바깥 전역 `errorMsg`에 기록한다. `public-front/src/components/AiService.tsx:434-461` (`handleConfirmBookmarkAnswer`, SPEC-090)과 `public-front/src/components/AiService.tsx:477-503` (`handleConfirmDeleteBookmark`, SPEC-102)는 실패 시 `bookmarkModalTarget`·`deletingBookmark` 모달을 열어 둔 채 `setErrorMsg`만 호출하는데, 각 하위 모달의 `.chat-modal-overlay`(`AiService.tsx:2903`, `:3047`)가 채팅 모달 본체까지 다시 덮어 버려 사용자는 저장·삭제가 왜 실패했는지 알 수 없다.
셋째, 사이드바 및 세션 메타데이터 조회 4곳이 에러를 빈 `catch`로 삼킨다. `public-front/src/components/AiService.tsx:288-300` (`fetchSessions`)과 `public-front/src/components/AiService.tsx:302-314` (`fetchBookmarks`)는 조회 실패 시 아무 오류도 알리지 않아 `public-front/src/components/AiService.tsx:1770-1774, 1880-1884` (`AiService`)에서 "저장된 대화가 없습니다"·"보관된 항목이 없습니다" 빈 상태가 그대로 노출된다. 더 심각하게, `public-front/src/components/AiService.tsx:605-612` (`loadFeedback`)와 `public-front/src/components/AiService.tsx:614-627` (`loadSessionBookmarks`)가 세션 복원 중 실패해도 오류 없이 빈 객체 `{}`로 초기화되므로, 과거에 부정확(1~2점)으로 평가한 답변에서 `[사용자 평가: 부정확]` 경고 배지·배너(SPEC-107·114)가 사라지고 고신뢰도 조건 시 도리어 `지식베이스 근거 검증 완료` 배지가 오표시되는 신뢰성 결함으로 이어진다.
따라서 채팅 모달과 하위 북마크 모달이 각각 자기 레이어 안에서 오류를 직접 표시하고 닫을 수 있게 바로잡고, 사이드바 및 세션 메타데이터 조회 실패 시 침묵하지 않고 명확한 안내와 재시도 수단을 제공해야 한다.
## 요구사항
- [ ] `public-front/src/components/AiService.tsx`에서 `errorMsg` 배너의 렌더링 위치를 `isChatOpen` 상태에 따라 단일 분기한다. `isChatOpen === false`일 때만 허브(`.ai-service-container`)에 렌더링하고, `isChatOpen === true`일 때는 `.chat-modal-main` 내부의 `.chat-modal-header` 바로 아래에 `className="error-banner chat-modal-error-banner"`, `role="alert"`, `data-testid="chat-modal-error-banner"`로 렌더링하여 전체화면 오버레이에 가려지지 않고 DOM 중복도 발생하지 않도록 한다.
- [ ] 허브 에러 배너와 채팅 모달 에러 배너 모두에 에러 텍스트를 감싸는 요소와 닫기 버튼(`type="button"`, `className="btn-dismiss-error"`, `aria-label="에러 배너 닫기"`)을 추가하여, 사용자가 클릭 시 `setErrorMsg('')`로 배너를 즉시 닫을 수 있도록 한다.
- [ ] `handleNewChat`과 `handleLoadSession` 진입 시 이전 세션·작업에서 남아 있던 `errorMsg`를 빈 문자열(`''`)로 초기화한다.
- [ ] 답변 보관 메모 모달(`bookmark-note-modal`)에 전용 인라인 에러 상태(`bookmarkModalError`)를 추가하고, `handleConfirmBookmarkAnswer` 실패 시 전역 `setErrorMsg` 대신 모달 내부(`.bookmark-modal-body`)에 `className="modal-inline-error"`, `role="alert"`, `data-testid="bookmark-modal-error"`로 `"답변 보관에 실패했습니다."`를 표시한다. 모달을 새로 열거나(`handleBookmarkAnswer`) 닫거나(`handleCloseBookmarkModal`) 재시도할 때 `bookmarkModalError`를 초기화한다.
- [ ] 보관 항목 삭제 확인 모달(`bookmark-delete-modal`)에 전용 인라인 에러 상태(`deleteBookmarkError`)를 추가하고, `handleConfirmDeleteBookmark` 실패 시 전역 `setErrorMsg` 대신 모달 내부(`.bookmark-delete-modal`)에 `className="modal-inline-error"`, `role="alert"`, `data-testid="bookmark-delete-modal-error"`로 `"보관 항목 삭제에 실패했습니다."`를 표시한다. 모달을 새로 열거나(`handleDeleteBookmarkClick`) 닫거나(`handleCancelDeleteBookmark`) 재시도할 때 `deleteBookmarkError`를 초기화한다.
- [ ] `fetchSessions`와 `fetchBookmarks`에 각각 전용 에러 상태(`sessionsError`, `bookmarksError`)를 추가한다. 조회 실패 시 빈 상태 문구("저장된 대화가 없습니다" / "보관된 항목이 없습니다") 대신 사이드바 내부에 `className="session-error"`, `role="alert"` 에러 안내(`"대화 목록을 불러오는 데 실패했습니다."` / `"보관함 목록을 불러오는 데 실패했습니다."`)와 `[다시 시도]` 버튼(`className="btn-retry-sidebar"`)을 렌더링한다. 재시도 클릭 시 현재 검색어(`sessionSearchQuery`) 기준으로 재조회하고, 성공 시 에러 상태를 초기화한다.
- [ ] `loadFeedback`과 `loadSessionBookmarks`가 성공/실패 여부(`Promise<boolean>`)를 반환하도록 변경하고, `handleLoadSession`에서 두 조회가 실패한 경우 침묵하지 않고 채팅 모달 에러 배너에 원인별 안내를 표시한다. 피드백 조회만 실패하면 `"답변 평가 정보를 불러오는 데 실패했습니다."`, 보관 상태 조회만 실패하면 `"답변 보관 상태를 불러오는 데 실패했습니다."`, 둘 다 실패하면 `"답변 평가 및 보관 상태를 불러오는 데 실패했습니다."`를 노출하며 기존 안전 폴백(`feedbackByTurn = {}`, `bookmarksByTurn = {}`)은 그대로 유지한다.
- [ ] `public-front/src/components/AiService.css`에 `.error-banner` 내부 정렬·닫기 버튼(`.btn-dismiss-error`), `.chat-modal-error-banner`, `.modal-inline-error`, `.session-error`, `.btn-retry-sidebar` 스타일을 추가한다.
- [ ] `public-front/src/components/AiService.test.tsx`에서 채팅 모달 열린 상태의 에러 배너 위치를 검증하는 기존 단언(`.ai-service-container > .error-banner` 3건)을 채팅 모달 내부 배너 검증으로 갱신하고, 채팅 모달 에러 배너 노출·닫기, 하위 북마크 모달 2종의 모달 내부 인라인 에러 노출·초기화, 사이드바 세션/보관함 조회 실패 및 재시도, 세션 복원 시 피드백·북마크 조회 실패 안내 및 경계 케이스 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- 백엔드(`public-server`, `public-python-server`) API 응답 스키마·HTTP 상태 코드·예외 필터는 변경하지 않는다.
- `AiService.tsx`의 중첩 `Escape` 키 리스너 충돌 정리, `handleCancelStreaming` 출처 보존, 허브 대시보드 초기 세션 수 로딩, `PromptSettingsModal`·`AnswerFeedback` 확인 대화상자 추가는 별도 작업으로 두고 이번 범위에서 건드리지 않는다.
- `AiService.tsx`의 컴포넌트 분할 리팩터링이나 `client.ts`·`adminClient.ts`의 401 인터셉터 변경은 수행하지 않는다.
- 문서 업로드·다운로드·삭제·재시도 등 허브 화면(`isChatOpen === false`)의 기존 오류 메시지 문구와 흐름은 변경하지 않는다.
## 프론트엔드
`public-front/src/components/AiService.tsx`
- 상태 추가 (`AiService` 컴포넌트 상단 상태 영역):
  - `const [sessionsError, setSessionsError] = useState<string | null>(null);`
  - `const [bookmarksError, setBookmarksError] = useState<string | null>(null);`
  - `const [bookmarkModalError, setBookmarkModalError] = useState<string | null>(null);`
  - `const [deleteBookmarkError, setDeleteBookmarkError] = useState<string | null>(null);`
- `fetchSessions` (`AiService.tsx:288-300`) 및 `fetchBookmarks` (`AiService.tsx:302-314`):
  - 요청 시작 시 `setSessionsError(null)` / `setBookmarksError(null)`로 초기화한다.
  - `catch` 블록에서 각각 `setSessionsError('대화 목록을 불러오는 데 실패했습니다.')`, `setBookmarksError('보관함 목록을 불러오는 데 실패했습니다.')`를 설정한다.
- `handleBookmarkAnswer` (`AiService.tsx:390-394`), `handleCloseBookmarkModal` (`AiService.tsx:428-432`), `handleConfirmBookmarkAnswer` (`AiService.tsx:434-461`):
  - 모달 열기/닫기/제출 시작 시 `setBookmarkModalError(null)`로 초기화하고, `catch`에서 `setErrorMsg` 대신 `setBookmarkModalError('답변 보관에 실패했습니다.')`를 호출한다.
- `handleDeleteBookmarkClick` (`AiService.tsx:463-470`), `handleCancelDeleteBookmark` (`AiService.tsx:472-475`), `handleConfirmDeleteBookmark` (`AiService.tsx:477-503`):
  - 모달 열기/닫기/삭제 시작 시 `setDeleteBookmarkError(null)`로 초기화하고, `catch`에서 `setErrorMsg` 대신 `setDeleteBookmarkError('보관 항목 삭제에 실패했습니다.')`를 호출한다.
- `handleNewChat` (`AiService.tsx:580-603`) 및 `handleLoadSession` (`AiService.tsx:667-750`):
  - 진입 시 `setErrorMsg('')`로 이전 에러 배너를 초기화한다.
  - `loadFeedback` (`AiService.tsx:605-612`)과 `loadSessionBookmarks` (`AiService.tsx:614-627`)가 `Promise<boolean>`을 반환하도록 수정하고, `handleLoadSession`에서 `const [feedbackOk, bookmarksOk] = await Promise.all([loadFeedback(detail.sessionId), loadSessionBookmarks(detail.sessionId)]);`로 실행한 뒤 실패 조합에 따라 단일 안내 메시지를 `setErrorMsg`에 설정한다.
- 에러 배너 단일 분기 렌더링:
  - 허브 영역 (`AiService.tsx:1459`): `{!isChatOpen && errorMsg && (<div className="error-banner" role="alert"><span className="error-banner-text">{errorMsg}</span><button type="button" className="btn-dismiss-error" aria-label="에러 배너 닫기" onClick={() => setErrorMsg('')}>✕</button></div>)}`
  - 채팅 모달 내부 (`AiService.tsx:2024` 직후, `.chat-modal-header`와 `.chat-modal-messages` 사이): `{errorMsg && (<div className="error-banner chat-modal-error-banner" role="alert" data-testid="chat-modal-error-banner"><span className="error-banner-text">{errorMsg}</span><button type="button" className="btn-dismiss-error" aria-label="에러 배너 닫기" onClick={() => setErrorMsg('')}>✕</button></div>)}`
- 사이드바 에러 UI (`AiService.tsx:1767-1884`):
  - `sessions` 탭에서 `loadingSessions`가 거짓이고 `sessionsError`가 있으면 빈 목록 문구 대신 `<div className="session-error" role="alert" data-testid="sessions-load-error"><span>{sessionsError}</span><button type="button" className="btn-retry-sidebar" onClick={() => fetchSessions()}>다시 시도</button></div>`를 렌더링한다.
  - `bookmarks` 탭에서 `loadingBookmarks`가 거짓이고 `bookmarksError`가 있으면 동일하게 `data-testid="bookmarks-load-error"`와 `onClick={() => fetchBookmarks()}` 재시도 버튼을 렌더링한다.
- 하위 북마크 모달 인라인 에러 UI:
  - `bookmark-delete-modal` (`AiService.tsx:2927` 아래): `{deleteBookmarkError && <div className="modal-inline-error" role="alert" data-testid="bookmark-delete-modal-error">{deleteBookmarkError}</div>}`
  - `bookmark-note-modal` (`AiService.tsx:3100` 아래, `.bookmark-modal-body` 내부): `{bookmarkModalError && <div className="modal-inline-error" role="alert" data-testid="bookmark-modal-error">{bookmarkModalError}</div>}`

`public-front/src/components/AiService.css`
- `.error-banner` (`AiService.css:160-167`)를 flex 행 레이아웃(`display: flex; align-items: center; justify-content: space-between; gap: 0.75rem;`)으로 보완하고 `.btn-dismiss-error`, `.chat-modal-error-banner`, `.modal-inline-error`, `.session-error`, `.btn-retry-sidebar` 스타일을 추가한다.

`public-front/src/components/AiService.test.tsx`
- 기존 `.ai-service-container > .error-banner` 직접 자식 선택자를 사용한 채팅 모달 열린 상태 테스트(`AiService.test.tsx:5971`, `:8426`, `:8433`, `:8461`, `:8478`)를 `[data-testid="chat-modal-error-banner"]` 또는 `.chat-modal-main > .error-banner` 기준으로 갱신한다.
- 신규 단위 테스트 스위트에서 아래 수용 기준 및 경계 케이스를 모두 검증한다.
## 수용 기준 (Acceptance Criteria)
- Given 채팅 모달이 열린 상태(`isChatOpen === true`)에서 세션 제목 변경·세션 삭제·답변 복사·고아 북마크 로드·스트리밍 등 오류가 발생했을 때
  When `setErrorMsg`가 호출되면
  Then 에러 배너는 허브(`.ai-service-container`)가 아닌 `.chat-modal-main` 내부(`[data-testid="chat-modal-error-banner"]`, `role="alert"`)에 단 1개만 렌더링되며, `[✕]` 닫기 버튼 클릭 시 즉시 사라진다.
- Given 채팅 모달이 닫힌 허브 화면(`isChatOpen === false`)에서 문서 업로드·다운로드·목록 조회 오류가 발생했을 때
  When `setErrorMsg`가 호출되면
  Then 에러 배너는 허브 상단(`.ai-service-container > .error-banner`)에 표시되고 닫기 버튼 클릭 시 사라진다.
- Given 답변 보관 메모 모달 또는 보관 항목 삭제 확인 모달이 열린 상태에서 저장·삭제 API가 실패했을 때
  When 에러가 발생하면
  Then 해당 하위 모달이 열린 상태를 유지하면서 모달 내부(`[data-testid="bookmark-modal-error"]` 또는 `[data-testid="bookmark-delete-modal-error"]`)에 에러 메시지가 표시되고, 모달 바깥 채팅 모달 에러 배너에는 중복 노출되지 않는다. 이후 모달을 닫고 다시 열거나 재시도에 성공하면 인라인 에러가 초기화된다.
- Given 사용자가 채팅 모달을 열거나 보관함 탭으로 전환했을 때 `getSessions` 또는 `getBookmarks` API가 실패한 경우
  When 사이드바 목록 영역이 렌더링되면
  Then "저장된 대화가 없습니다" / "보관된 항목이 없습니다" 빈 상태 문구 대신 에러 안내와 `[다시 시도]` 버튼이 표시되고, `[다시 시도]` 클릭 후 API가 성공하면 정상 목록으로 전환되며 에러 안내가 제거된다.
- Given 사용자가 대화 세션을 클릭해 복원할 때 `getSessionDetail`은 성공했으나 `getSessionFeedback`이 실패한 경우
  When 세션이 화면에 로드되면
  Then 대화 본문은 정상 표시되고 `feedbackByTurn`은 빈 상태로 안전 폴백되면서, 채팅 모달 상단 에러 배너(`[data-testid="chat-modal-error-banner"]`)에 `"답변 평가 정보를 불러오는 데 실패했습니다."`가 표시된다.
- Given 사용자가 대화 세션을 클릭해 복원할 때 `getSessionFeedback`과 `getSessionBookmarks`가 모두 동시에 실패한 경우 (경계 케이스)
  When 세션이 화면에 로드되면
  Then 자바스크립트 오류 없이 두 상태 모두 안전하게 빈 맵으로 폴백되고, 채팅 모달 상단 에러 배너에 `"답변 평가 및 보관 상태를 불러오는 데 실패했습니다."` 단일 통합 메시지가 표시된다.
- Given 채팅 모달에서 이전 오류로 에러 배너가 표시된 상태에서 사용자가 `[새 대화]` 버튼을 클릭하거나 다른 세션을 정상 로드한 경우 (경계 케이스)
  When 전환이 완료되면
  Then 이전 세션·작업의 에러 배너가 남아 있지 않고 즉시 초기화된다.
## 참고
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1459` (`AiService`의 허브 `.error-banner` 렌더링)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1679-1692`, `:1932-2025` (`AiService`의 `.chat-modal-overlay`, `.chat-modal-main`, `.chat-modal-header`)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:288-314` (`fetchSessions`, `fetchBookmarks`의 침묵 `catch`)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:605-627`, `:667-750` (`loadFeedback`, `loadSessionBookmarks`, `handleLoadSession`)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:434-461`, `:477-503`, `:2901-2948`, `:3045-3123` (`handleConfirmBookmarkAnswer`, `handleConfirmDeleteBookmark`, 보관함 하위 모달 2종)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1767-1884` (`AiService`의 사이드바 세션/보관함 목록 렌더링)
- 고쳐야 할 자리: `public-front/src/components/AiService.css:160-167`, `:637-648` (`.error-banner`, `.chat-modal-overlay`)
- 관련 오류 호출부: `public-front/src/components/AiService.tsx:268-277` (`handleCopyAnswer`), `:330-348` (`handleToggleSessionBookmark`), `:362-388` (`handleSaveRenameSession`), `:396-417` (`handleToggleAnswerBookmark`), `:773-789` (`handleConfirmDeleteSession`), `:1227-1231` (`startQuestionStreaming`)
- 관련 기존 테스트: `public-front/src/components/AiService.test.tsx:5971`, `:8157-8174`, `:8426-8478`, `:12460-12466`, `:16056-16084`
