---
id: SPEC-122
title: 답변 생성 중단·오류 시 수신된 참고 문서(출처) 유실 수정 및 중단·오류 버블 근거 표시 연동
status: ready
targets: [front]
stages: [frontend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "사용자가 스스로 확인할 수 있어야 한다"는 원칙 아래 "답변을 믿을 수 있게 만든다"를 이번 분기 목표로 삼고 있다. 이 개선은 바로 그 방향에 닿아, 답변 생성이 도중에 중단되거나 오류로 끊겼을 때도 이미 검색·수신된 참고 문서(출처)가 유실되지 않고 화면에 그대로 표시되어 사용자가 원문과 청크를 직접 확인할 수 있게 바로잡는다.
지금까지 배송된 SPEC-006(근거 미리보기), SPEC-042(메시지별 출처 유지), SPEC-073(실패 시 기수신 답변 보존), SPEC-074(중단 시 기수신 답변 보존), SPEC-085(중단 턴 영속화)가 유기적으로 이어져야 하지만, 프론트엔드 `AiService.tsx`의 상태 저장과 렌더링 분기 누락 때문에 중단·오류 답변에서 출처 확인 기능이 통째로 사라지는 결함이 존재한다.
첫째, 백엔드 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:230-244` (`AskRequestedConsumer._process`)는 답변 생성이 중단(`was_cancelled = True`)되더라도 검색 완료 후 이미 수집한 `sources`를 세션 턴에 그대로 영속화하며, 프론트엔드 계약 `public-front/src/api/ai.ts:306-319` (`SessionTurn`)과 복원 로직 `public-front/src/components/AiService.tsx:687-706` (`handleLoadSession`)도 `sources: t.sources`와 `isCancelled: t.isCancelled ?? false`를 함께 복원한다. 그러나 실시간 중단 핸들러 `public-front/src/components/AiService.tsx:1135-1156` (`handleCancelStreaming`)는 `streamingAnswerRef`로 부분 텍스트만 보존할 뿐, 이미 수신된 `currentSources`를 `chatLog` 메시지에 담지 않고 `setCurrentSources([])`로 즉시 폐기한다.
둘째, 스트리밍 오류 콜백 `public-front/src/components/AiService.tsx:1188-1255` (`startQuestionStreaming`) 역시 `receivedSources` 지역 변수에 출처 목록을 보관하고 있음에도, `onError` 콜백(`AiService.tsx:1227-1247`)에서 부분 답변 텍스트(`accumulated`)만 `chatLog`에 남기고 `sources`는 누락한 채 `setCurrentSources([])`로 폐기한다.
셋째, 설령 `chatLog` 메시지에 `sources`가 들어 있더라도(예: `handleLoadSession`으로 백엔드에 영속화된 중단 턴을 복원한 경우), `public-front/src/components/AiService.tsx:2115-2220` (`AiService`)의 `msg.isCancelled` 분기(`:2115-2166`)와 `msg.isError` 분기(`:2167-2220`) 안에 참고 문서(`.source-refs`) 렌더링 자체가 완전히 빠져 있다. 정상 완료 메시지(`AiService.tsx:2440-2548`)와 스트리밍 중 메시지(`AiService.tsx:2640-2748`)에만 참고 문서 JSX가 105줄씩 중복 배치되어 있어, 실시간 중단·오류 직후는 물론 세션을 다시 복원해도 백엔드가 저장해 둔 근거 출처가 화면에 단 한 줄도 나타나지 않는다.
따라서 스트리밍 중 수신된 `sources`를 ref로 안전하게 추적해 중단·오류 메시지에도 온전히 보존하고, 정상 완료·중단·오류·스트리밍 중 4개 경로가 동일한 참고 문서 렌더링 헬퍼를 공유하도록 바로잡아야 한다.
## 요구사항
- [ ] `public-front/src/components/AiService.tsx`에 실시간 수신 출처를 최신 값으로 추적하는 ref(`currentSourcesRef`)를 추가하고, `startQuestionStreaming`의 `onSources` 콜백에서 `currentSourcesRef.current = sources`로 동기화하며, 스트리밍 시작(`startQuestionStreaming`), 완료(`onDone`), 오류(`onError`), 중단(`handleCancelStreaming`), 새 대화(`handleNewChat`), 세션 복원(`handleLoadSession`) 시 `currentSourcesRef.current = []`로 초기화한다.
- [ ] `public-front/src/components/AiService.tsx`의 `handleCancelStreaming` 실행 시, `currentSourcesRef.current`에 1건 이상의 출처가 존재하면 `chatLog`에 추가되는 중단 AI 메시지 객체에 `sources: canceledSources`를 포함하여 보존한다. 수신된 출처가 비어 있으면 `sources`를 빈 배열 또는 `undefined`로 두어 불필요한 참고 문서 영역이 렌더링되지 않도록 한다.
- [ ] `public-front/src/components/AiService.tsx`의 `startQuestionStreaming` 내 `onError` 콜백 실행 시, `receivedSources.length > 0`이면 `chatLog`에 추가되는 에러 AI 메시지 객체에 `sources: receivedSources`를 포함하여 보존한다.
- [ ] `public-front/src/components/AiService.tsx`의 `msg.isCancelled` 버블(`.cancelled-message-content`)과 `msg.isError` 버블(`.error-message-content`) 내부에서도 `msg.sources && msg.sources.length > 0`일 때 참고 문서 영역(`.source-refs`)을 렌더링한다. (중단/에러 액션 버튼 `.message-actions` 바로 위, 본문/에러 배너 아래에 배치한다.)
- [ ] `public-front/src/components/AiService.tsx`의 정상 완료 메시지(`AiService.tsx:2440-2548`)와 스트리밍 중 메시지(`AiService.tsx:2640-2748`)에 중복된 참고 문서 렌더링 JSX를 컴포넌트 내부 헬퍼 함수(예: `renderSourceRefs(sources, keyPrefix)`)로 통합하여, 정상·중단·오류·스트리밍 4개 경로 모두에서 문서 그룹화(`groupSourcesByDocument`), 접기/펼치기(`toggleGroup`), 원문 보기(`handleViewSourceFile`), 청크 목록/전문 보기(`handleOpenChunks`), 관련도 점수 배지, 격리된 로딩·에러 표시가 동일하게 동작하도록 보장한다.
- [ ] 세션 복원(`handleLoadSession`)으로 백엔드에 영속화된 중단 턴(`isCancelled: true`, `sources: [...]`)을 불러왔을 때, 중단 메시지 버블 내부에 해당 참고 문서 목록이 표시되고 펼치기·원문 보기·청크 모달 열기가 정상 동작해야 한다.
- [ ] 중단(`isCancelled`) 및 오류(`isError`) 메시지 버블에 참고 문서가 표시되더라도 기존의 제약(복사 버튼·북마크 버튼·`AnswerFeedback` 미노출, `[생성 중단됨]` 배지 및 `[다시 질문]`/`[다시 시도]`/`[질문 복원]` 버튼 유지)은 그대로 유지되어야 한다.
- [ ] `public-front/src/components/AiService.test.tsx`에 실시간 중단 시 출처 보존·렌더링, 실시간 오류 시 출처 보존·렌더링, 세션 복원 시 `isCancelled: true` 턴의 출처 렌더링 및 인터랙션(펼치기·청크 목록 열기), 출처가 없는 초기 중단/오류 경계 케이스, 다중 턴 간 출처 그룹 키 격리를 검증하는 단위 테스트를 추가한다.
## 비요구사항 (Out of scope)
- 백엔드(`public-python-server`, `public-server`)의 세션 저장소, `AskRequestedConsumer`, SSE 이벤트 계약, API 스키마는 변경하지 않는다. (백엔드는 이미 중단 시 `sources`를 영속화하고 있다.)
- 중단(`isCancelled`)·오류(`isError`) 메시지에 답변 복사, 답변 북마크, 답변 평가(`AnswerFeedback`), 신뢰도 배지를 새로 노출하지 않는다.
- `AiService.tsx`의 `isLowConfidence`·`isBudgetExhausted` 상태 판정(SPEC-119)이나 에러 배너 위치·사이드바 침묵 실패(SPEC-121), 중첩 `Escape` 키 충돌, 별도 파일로의 컴포넌트 분리는 이번 범위에서 건드리지 않는다.
- 지식베이스 문서 관리, 대화 세션 목록·검색·이름 변경, 프롬프트 설정, 실시간 채팅, 결제 화면은 건드리지 않는다.
## 프론트엔드
`public-front/src/components/AiService.tsx`
- Ref 추가 및 초기화:
  - `streamingAnswerRef` 바로 아래(`AiService.tsx:284`)에 `const currentSourcesRef = useRef<SourceRef[]>([]);`를 추가한다.
  - `handleNewChat` (`AiService.tsx:579-603`), `handleLoadSession` (`AiService.tsx:667-711`), `handleCancelStreaming` (`AiService.tsx:1135-1156`), `startQuestionStreaming` 시작·`onDone`·`onError` (`AiService.tsx:1158-1247`)에서 `setCurrentSources([])`와 함께 `currentSourcesRef.current = []`를 동기화한다.
  - `startQuestionStreaming`의 `onSources` 콜백(`AiService.tsx:1250-1254`)에서 `currentSourcesRef.current = sources;`를 설정한다.
- `handleCancelStreaming` (`AiService.tsx:1135-1156`):
  - `const canceledSources = currentSourcesRef.current.length > 0 ? [...currentSourcesRef.current] : [];`로 최신 수신 출처를 캡처한다.
  - `setChatLog`에 추가하는 중단 메시지 객체에 `...(canceledSources.length > 0 ? { sources: canceledSources } : {})`를 포함한다.
  - `setCurrentSources([])` 및 `currentSourcesRef.current = []`로 초기화한다.
- `startQuestionStreaming`의 `onError` (`AiService.tsx:1227-1247`):
  - `setChatLog`에 추가하는 에러 메시지 객체에 `...(receivedSources.length > 0 ? { sources: [...receivedSources] } : {})`를 포함한다.
  - `setCurrentSources([])` 및 `currentSourcesRef.current = []`로 초기화한다.
- 공통 참고 문서 렌더링 헬퍼 `renderSourceRefs(sources: SourceRef[] | undefined, keyPrefix: string)` 도입:
  - `sources`가 없거나 빈 배열이면 `null`을 반환한다.
  - 기존 `AiService.tsx:2440-2548`과 `AiService.tsx:2640-2748`의 `.source-refs` 렌더링 로직을 그대로 단일 헬퍼로 통합하며, 그룹 키는 `${keyPrefix}-${group.documentId}` 형식을 유지한다(완료·중단·오류 메시지는 `String(idx)`, 스트리밍 중 메시지는 `'streaming'`).
  - `msg.isCancelled` 분기(`.cancelled-message-content`, `AiService.tsx:2115-2166`)에서 본문(`ReactMarkdown`)과 `.message-actions.cancelled-actions` 사이에 `{renderSourceRefs(msg.sources, String(idx))}`를 호출한다.
  - `msg.isError` 분기(`.error-message-content`, `AiService.tsx:2167-2220`)에서 `.error-banner`와 `.message-actions.error-actions` 사이에 `{renderSourceRefs(msg.sources, String(idx))}`를 호출한다.
  - 정상 완료 메시지(`AiService.tsx:2440-2548`)와 스트리밍 중 메시지(`AiService.tsx:2640-2748`)의 중복 블록을 각각 `{renderSourceRefs(msg.sources, String(idx))}`와 `{renderSourceRefs(currentSources, 'streaming')}`로 대체한다.

`public-front/src/components/AiService.test.tsx`
- 실시간 스트리밍 중 `onSources`로 출처를 수신한 뒤 `[중단]` 클릭 시 중단 버블 내에 참고 문서가 보존되고 펼치기·청크 목록 열기가 동작하는지 검증하는 테스트 추가.
- 실시간 스트리밍 중 `onSources`로 출처를 수신한 뒤 `onError` 발생 시 에러 버블 내에 부분 텍스트와 참고 문서가 함께 보존되는지 검증하는 테스트 추가.
- `handleLoadSession`으로 `isCancelled: true`와 `sources`를 함께 가진 과거 세션 턴을 복원했을 때 중단 버블 내에 참고 문서가 렌더링되고 기존 제약(`AnswerFeedback`·복사·보관 미노출)이 유지되는지 검증하는 테스트 추가.
- 출처 수신 전에 즉시 중단되거나 에러가 발생한 경우(`.source-refs` 미렌더링) 및 이전 중단 턴의 출처가 다음 질문의 중단/에러 턴으로 누출되지 않는 경계 케이스 테스트 추가.
## 수용 기준 (Acceptance Criteria)
- Given RAG 답변 스트리밍 중 `onSources` 이벤트로 1건 이상의 참고 문서가 수신되고 일부 텍스트가 출력된 상태에서
  When 사용자가 `[중단]` 버튼을 클릭하면
  Then 생성된 중단 AI 메시지 버블(`.chat-message.ai.cancelled`) 안에 `[생성 중단됨]` 배지·기수신 텍스트와 함께 수신된 참고 문서 목록(`.source-refs`)이 보존되어 렌더링되고, 문서 펼치기·원문 보기·청크 목록 열기가 정상 동작한다.
- Given RAG 답변 스트리밍 중 `onSources` 이벤트로 1건 이상의 참고 문서가 수신된 뒤 스트림 오류(`onError`)가 발생했을 때
  When 에러 AI 메시지 버블(`.chat-message.ai.error`)이 화면에 렌더링되면
  Then 에러 배너 및 `[다시 시도]`/`[질문 복원]` 버튼과 함께 수신된 참고 문서 목록(`.source-refs`)이 보존되어 렌더링된다.
- Given 백엔드 세션 상세 조회 응답에 `isCancelled: true`이고 `sources` 배열에 1건 이상의 출처가 포함된 과거 어시스턴트 턴이 있을 때
  When 사용자가 해당 세션을 선택해 복원(`handleLoadSession`)하면
  Then 중단 AI 메시지 버블 내부에 해당 참고 문서 목록(`.source-refs`)이 표시되고, 기존과 동일하게 `AnswerFeedback`·답변 복사·답변 보관 버튼은 노출되지 않는다.
- Given `onSources` 이벤트가 도착하기 전 초기 단계에서 사용자가 `[중단]`을 클릭하거나 `onError`가 발생했을 때 (경계 케이스)
  When 중단 또는 에러 AI 메시지 버블이 렌더링되면
  Then 해당 버블 내부에 `.source-refs` 영역이 렌더링되지 않고, 이전 질문에서 수신했던 출처가 새 중단·오류 메시지로 잘못 이어지지 않는다.
- Given 세션 복원 시 `isCancelled: true`이고 `sources`가 `undefined` 또는 빈 배열(`[]`)인 레거시 중단 턴이 로드될 때 (경계 케이스)
  When 화면에 렌더링되면
  Then 오류 없이 `[생성 중단됨]` 배지와 안내 문구·액션 버튼만 렌더링되고 `.source-refs`는 표시되지 않는다.
- Given 한 대화 세션 내에 정상 완료 답변과 중단 답변이 모두 존재하며 각각 동일한 `documentId`를 참고 문서로 가질 때 (경계 케이스)
  When 사용자가 중단 답변의 참고 문서를 클릭해 펼치거나 원문 보기를 실행하면
  Then 메시지 인덱스 기반 그룹 키(`${idx}-${documentId}`)가 독립적으로 관리되어 정상 완료 답변의 펼침/로딩/에러 상태에 영향을 주지 않는다.
## 참고
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:280-287` (`AiService`의 스트리밍 관련 ref 선언부)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:579-603` (`handleNewChat`의 스트리밍·출처 상태 초기화)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:667-711` (`handleLoadSession`의 세션 복원 및 출처 상태 초기화)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1135-1156` (`handleCancelStreaming`의 중단 메시지 생성 및 `currentSources` 폐기 지점)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:1188-1255` (`startQuestionStreaming`의 `receivedSources` 추적 및 `onError` 출처 누락 지점)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2115-2220` (`AiService`의 `msg.isCancelled`·`msg.isError` 메시지 버블 렌더링 분기)
- 고쳐야 할 자리: `public-front/src/components/AiService.tsx:2440-2548` 및 `public-front/src/components/AiService.tsx:2640-2748` (`AiService`의 완료·스트리밍 참고 문서 JSX 중복 블록)
- 관련 백엔드 영속화: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:230-244` (`AskRequestedConsumer._process`)
- 관련 프론트 API 타입: `public-front/src/api/ai.ts:306-319` (`SessionTurn`)
- 관련 기존 테스트: `public-front/src/components/AiService.test.tsx:5938`, `public-front/src/components/AiService.test.tsx:6255-6355`, `public-front/src/components/AiService.test.tsx:7370-7445`
