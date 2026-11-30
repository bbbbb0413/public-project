---
id: SPEC-118
title: 대화 세션명 수정(Rename) API 구현 및 사이드바·헤더 세션 제목 편집 지원
status: done
targets: [python-server, server, front]
stages: [backend, frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하는 도구이며, "답변을 그대로 믿으라고 요구하지 않고 사용자가 스스로 확인할 수 있어야 한다"는 원칙을 지닌다. 이번 분기의 집중 과제는 "답변을 믿을 수 있게 만든다"이며, 지금까지 추론 과정 노출(SPEC-005), 근거 미리보기(SPEC-006), 출처 및 신뢰도 복원(SPEC-011), 대화 세션 검색(SPEC-035, SPEC-086), 세션 북마크(SPEC-080, SPEC-105) 등이 순차적으로 배송되었다.
그러나 지식베이스 질의응답을 반복하는 주요 흐름에서, 한 번 생성된 대화 세션의 제목을 사용자가 전혀 수정할 수 없어 과거 대화 기록을 관리하고 재확인하는 데 중대한 불편이 방치되어 있다:
첫째, `public-python-server/src/ai_service/rag/schemas.py:177-180` (`ConversationSession.create`)를 보면 새로운 질의 세션이 시작될 때 사용자의 첫 질문 앞 50자(`first_question[:MAX_TITLE_LENGTH]`)를 잘라 세션 제목(`title`)으로 자동 고정한다. 이후 `ConversationSession` 도메인 모델에 제목을 변경하는 메서드가 전무하여, 오타가 포함된 질문이나 불완전한 문장으로 시작된 대화는 의미를 알아보기 어려운 제목으로 영구히 박제된다.
둘째, `public-python-server/src/ai_service/rag/repository.py:71-83` (`ConversationSessionRepository.update`)를 보면 MongoDB 세션 갱신 메서드에서 `turns`, `updatedAt`, `isBookmarked`만 `$set` 연산자로 갱신하고 `title`을 갱신 대상에서 누락하고 있다. 이로 인해 도메인 객체의 제목을 바꾸더라도 영속성 계층에서 DB에 반영되지 않는다.
셋째, `public-python-server/src/ai_service/rag/router.py:30-136` (`sessions_router`)와 `public-server/apps/gateway/src/ai/proxy/rag-session-proxy.controller.ts:33-122` (`RagSessionProxyController`)를 보면 세션 목록 조회, 단건 상세 조회, 북마크 토글, 세션 삭제(`DELETE /rag/sessions/{id}`) 엔드포인트만 정의되어 있을 뿐, 세션 제목을 수정(PATCH)하는 API 라우트와 게이트웨이 프록시 컨트롤러 메서드가 일체 존재하지 않는다.
넷째, `public-front/src/api/ai.ts:330-388` (`getSessions`, `toggleSessionBookmark`, `deleteSessionById`) 및 `public-front/src/components/AiService.tsx:1744-1763` (`AiService` 사이드바 세션 액션 영역)를 보면 프론트엔드 API 클라이언트에 세션명 변경 함수가 없고, 사이드바 세션 아이템에는 오직 북마크(★)와 삭제(✕) 버튼만 배치되어 있다. 또한 `public-front/src/components/AiService.tsx:1824-1840` (`AiService` 대화 헤더)에서도 현재 활성화된 세션 제목이 정적 텍스트로만 렌더링되어 사용자가 제목을 변경할 수 있는 UI 수단이 전무하다.
이로 인해 대화 세션이 쌓일수록 사용자는 자신이 검증했던 특정 지식 문답 세션을 목록에서 식별하기 어려워지며, 세션을 정리하기 위해 전체 대화를 삭제하는 극단적인 선택을 강요받고 있다.
따라서 세션 제목 수정 API를 백엔드와 게이트웨이에 신설하고, 프론트엔드 사이드바 세션 목록 및 헤더에서 인라인 편집을 지원하여 대화 관리 편의성을 개선해야 한다.
## 요구사항
- [ ] Python 백엔드의 `ConversationSession` 도메인 클래스에 세션 제목을 변경하고 수정 일시를 갱신하는 메서드(`with_title(self, title: str) -> ConversationSession`)를 추가한다.
- [ ] Python 백엔드 `ConversationSessionRepository.update`의 `$set` 필드에 `"title": record["title"]`을 포함하여 변경된 제목이 MongoDB에 영속화되도록 수정한다.
- [ ] Python 백엔드에 세션 제목 수정 요청 DTO(`RenameSessionIn`: `title: str = Field(min_length=1, max_length=100)`)를 정의한다.
- [ ] Python 백엔드 `SessionService`에 `rename_session(self, session_id: str, user_id: str, title: str) -> ConversationSession` 메서드를 추가한다. 세션이 존재하지 않거나 소유자가 다를 경우 `SessionNotFoundError`를 발생시키며, 양쪽 공백이 제거된 1자 이상 100자 이하의 제목으로 갱신한다.
- [ ] Python 백엔드 `sessions_router`에 `@sessions_router.patch("/{session_id}/title", response_model=SessionOut, response_model_by_alias=True)` 엔드포인트를 추가하고 소유자 세션 제목 수정을 처리한다.
- [ ] NestJS 게이트웨이에 `RenameSessionInDto`(`@IsString()`, `@IsNotEmpty()`, `@MaxLength(100) title: string;`)를 정의한다.
- [ ] NestJS 게이트웨이 `RagSessionProxyController`에 `@Patch('sessions/:sessionId/title')` 엔드포인트를 추가하고 세션 인증 유저의 `uuid`를 `userId` 파라미터로 바인딩하여 ai-service-py로 요청을 프록시한다.
- [ ] 프론트엔드 `public-front/src/api/ai.ts`에 `renameSession(sessionId: string, title: string): Promise<SessionOut>` 클라이언트 API 함수를 구현한다 (`PATCH /ai/rag/sessions/:sessionId/title`).
- [ ] 프론트엔드 `AiService.tsx`의 사이드바 세션 아이템(`session-item-actions`)에 제목 수정 버튼(`btn-rename-session`)을 추가한다.
- [ ] 사이드바 세션 아이템의 수정 버튼 클릭 시 인라인 텍스트 입력창(`session-rename-input`)으로 전환되어 제목을 편집할 수 있도록 한다.
- [ ] 인라인 편집 입력창에서 Enter 키를 누르거나 확인 버튼 클릭 시 `renameSession` API를 호출하고, 성공 시 사이드바 세션 목록(`sessions`)의 해당 세션 제목을 즉시 갱신한다.
- [ ] 현재 열려 있는 활성 세션의 제목이 수정된 경우 상단 헤더의 세션 제목(`currentSessionTitle`)도 함께 즉시 동기화한다.
- [ ] 인라인 편집 입력창에서 Escape 키를 누르거나 취소 버튼 클릭 시 편집 모드를 종료하고 기존 제목을 보존한다.
- [ ] 빈 문자열이거나 공백만 있는 제목으로 저장을 시도할 경우 수정을 차단하고 기존 제목을 유지한다.
- [ ] 백엔드 세션명 변경 로직 및 프론트엔드 인라인 제목 편집 UI 동작을 검증하는 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- 세션 내부의 개별 질문-답변 턴(turn)을 개별 취소하거나 턴 본문을 편집하는 기능은 이번 범위에 포함하지 않는다.
- 대화 세션 목록 검색 API(`GET /rag/sessions`)의 정규식 검색 로직이나 인덱스 구성을 변경하지 않는다.
- 보관함(북마크) 탭의 북마크 메모(note) 수정 모달이나 북마크 데이터 스키마를 수정하지 않는다.
- 실시간 채팅(`ChatRoom.tsx`) 컴포넌트나 결제 내역(`PaymentHistory.tsx`) 컴포넌트를 수정하지 않는다.
## 백엔드
`public-python-server/src/ai_service/rag/schemas.py`
- `RenameSessionIn` Pydantic 모델 신설:
  - `title: str = Field(min_length=1, max_length=100, description="수정할 세션 제목")`
- `ConversationSession`:
  - `with_title(self, title: str) -> "ConversationSession"` 메서드 추가: 새 제목을 반영하고 `updated_at`을 현재 시각으로 갱신한 새 세션 인스턴스 반환.

`public-python-server/src/ai_service/rag/repository.py`
- `ConversationSessionRepository.update`:
  - MongoDB `$set` 딕셔너리에 `"title": record["title"]` 필드 추가.

`public-python-server/src/ai_service/rag/service.py`
- `SessionService`:
  - `rename_session(self, session_id: str, user_id: str, title: str) -> ConversationSession` 메서드 추가:
    - `self._repo.find_by_id_for_user(session_id, user_id)`로 소유자 세션 확인, 없으면 `SessionNotFoundError` 발생.
    - `cleaned_title = title.strip()` 수행, 비어있을 경우 `ValueError("세션 제목은 비어 있을 수 없습니다.")` 발생.
    - `session.with_title(cleaned_title)` 생성 후 `self._repo.update(updated)` 호출 및 반환.

`public-python-server/src/ai_service/rag/router.py`
- `@sessions_router.patch("/{session_id}/title", response_model=SessionOut, response_model_by_alias=True)`:
  - `session_id: str`, `body: RenameSessionIn`, `service: SessionServiceDep`, `user_id: str = Query(alias="userId")` 수신.
  - `service.rename_session(session_id, user_id, body.title)` 호출.
  - `SessionNotFoundError` 발생 시 404 HTTPException 반환.

`public-server/apps/gateway/src/ai/proxy/dto/rename-session-in.dto.ts`
- `RenameSessionInDto` 클래스 생성:
  - `@IsString() @IsNotEmpty() @MaxLength(100) title: string;`

`public-server/apps/gateway/src/ai/proxy/rag-session-proxy.controller.ts`
- `RagSessionProxyController`:
  - `@Patch('sessions/:sessionId/title')` 메서드 추가:
    - `@Req() req: AuthenticatedRequest`, `@Param('sessionId') sessionId: string`, `@Body() dto: RenameSessionInDto`.
    - `this.aiServicePy.patch({ method: `rag/sessions/${sessionId}/title`, data: dto, params: { userId: req.session.uuid } })` 호출 후 결과 반환.
## 프론트엔드
`public-front/src/api/ai.ts`
- `renameSession(sessionId: string, title: string): Promise<SessionOut>` 함수 추가:
  - `PATCH /ai/rag/sessions/${sessionId}/title` 호출, `{ title }` 본문 전달 및 갱신된 `SessionOut` 반환.

`public-front/src/components/AiService.tsx`
- 상태 관리 추가:
  - `editingSessionId: string | null` (현재 인라인 제목 수정 중인 세션 ID)
  - `editingTitle: string` (인라인 수정 입력창의 현재 텍스트)
- 세션 수정 핸들러 구현:
  - `handleStartRenameSession(session: SessionInfo, e: React.MouseEvent)`: 이벤트 전파 차단(`e.stopPropagation()`), `editingSessionId = session.sessionId`, `editingTitle = session.title` 설정.
  - `handleCancelRenameSession(e?: React.MouseEvent | React.KeyboardEvent)`: `editingSessionId = null`, `editingTitle = ''` 초기화.
  - `handleSaveRenameSession(sessionId: string, e?: React.MouseEvent | React.FormEvent)`:
    - 공백 제거 후 빈 문자열이면 취소 처리.
    - `renameSession(sessionId, trimmedTitle)` API 호출.
    - 성공 시 `sessions` 배열 내 해당 세션의 `title` 필드 갱신.
    - 현재 열려 있는 활성 세션(`sessionId === currentSessionId`)인 경우 `currentSessionTitle` 상태도 함께 갱신.
    - `editingSessionId = null`로 인라인 편집 모드 종료.
- 사이드바 렌더링부 (`session-item`):
  - `editingSessionId === s.sessionId`인 경우 제목 텍스트 대신 `<form onSubmit={(e) => { e.preventDefault(); handleSaveRenameSession(s.sessionId, e); }}>` 및 `<input type="text" className="session-rename-input" value={editingTitle} onChange={(e) => setEditingTitle(e.target.value)} onKeyDown={(e) => { if (e.key === 'Escape') handleCancelRenameSession(e); }} autoFocus />` 렌더링.
  - 확인(✓) 및 취소(✕) 인라인 액션 버튼 제공.
  - 일반 모드일 때 `session-item-actions`에 `btn-rename-session` 버튼(제목 수정) 렌더링.
- 대화 모달 헤더 (`chat-modal-title-row`):
  - 세션이 로드된 상태에서 제목 옆에 작은 세션명 수정 버튼을 제공하거나 사이드바와 연동되어 상단에서도 즉시 변경된 제목이 반영되도록 처리.
## 수용 기준 (Acceptance Criteria)
- Given 사용자가 대화 세션 목록에서 기존 세션("입사 안내 문의")을 보고 있을 때
  When 해당 세션 항목의 제목 수정 버튼(`btn-rename-session`)을 클릭하고 "2026 복리후생 규정"으로 입력 후 Enter 키를 누르면
  Then `PATCH /ai/rag/sessions/:sessionId/title` API가 호출되고 사이드바 세션 목록의 제목이 "2026 복리후생 규정"으로 즉시 변경되어 표시된다.
- Given 사용자가 현재 활성화된 세션의 제목을 "보안 가이드라인"으로 수정 완료했을 때
  When 화면을 확인하면
  Then 사이드바 세션 목록뿐만 아니라 상단 대화 모달 헤더의 제목(`currentSessionTitle`)도 "보안 가이드라인"으로 즉시 동기화된다.
- Given 세션 제목 인라인 편집 입력창이 열려 있는 상태에서
  When 사용자가 기존 제목을 모두 지우고 공백만 남긴 채 저장을 시도하면 (경계 케이스)
  Then API 호출이 실행되지 않고 이전의 원래 제목이 안전하게 유지되며 편집 모드가 종료된다.
- Given 세션 제목 인라인 편집 입력창이 열려 있는 상태에서
  When 사용자가 내용을 수정하다가 Escape 키를 누르거나 [취소] 버튼을 누르면
  Then 입력 중이던 텍스트가 취소되고 기존 세션 제목이 변경 없이 유지된다.
- Given 타인의 `sessionId`로 세션 제목 변경 API를 직접 호출할 때 (경계 케이스)
  When 게이트웨이 및 Python 백엔드에서 요청을 처리하면
  Then 소유자 검증(`userId`)이 실패하여 404 Not Found 에러가 반환되고 타인의 세션 제목은 변경되지 않는다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/schemas.py:177-180` (`ConversationSession.create`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/repository.py:71-83` (`ConversationSessionRepository.update`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/rag/service.py:40-70` (`SessionService`)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1744-1763` (`AiService`의 `session-item-actions`)
- 관련 라우터 입구: `public-python-server/src/ai_service/rag/router.py:30-136` (`sessions_router`)
- 관련 게이트웨이 입구: `public-server/apps/gateway/src/ai/proxy/rag-session-proxy.controller.ts:33-122` (`RagSessionProxyController`)
- 관련 프론트엔드 API 입구: `public-front/src/api/ai.ts:330-388` (`getSessions`, `toggleSessionBookmark`, `deleteSessionById`)
