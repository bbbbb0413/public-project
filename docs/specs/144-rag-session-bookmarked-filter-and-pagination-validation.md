---
id: SPEC-144
title: 대화 세션 목록 북마크(bookmarked) 필터 연동 및 세션·북마크 페이징 파라미터 검증 보강
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 대화 세션 키워드 검색(SPEC-035·086), 세션 북마크 토글·영속화(SPEC-080), 답변·대화 보관함(SPEC-082·105·109)을 차례로 배송해 왔다. 이 개선은 프론트엔드 API와 게이트웨이까지 이미 연결된 대화 세션 목록의 `bookmarked` 필터 계약이 Python AI 서버 입구에서 조용히 버려지는 불일치와, 세션·북마크 목록 조회의 페이징 파라미터(`page`, `limit`) 미검증으로 인해 음수 오프셋 HTTP 500 장애 및 과대 조회가 발생하는 결함을 바로잡아, 사용자가 검증하고 보관한 대화 이력을 안정적이고 정확하게 다시 찾을 수 있게 한다.
현재 `public-python-server`의 RAG 세션·북마크 조회 경로에는 두 가지 연결된 결함이 존재한다.
첫째, 교차 경계 계약 불일치로 `bookmarked` 필터가 완전히 무시된다. 프론트엔드 클라이언트 `public-front/src/api/ai.ts:328-339` (`getSessions`)는 이미 `bookmarked?: boolean` 매개변수를 받아 쿼리로 전송하며 `public-front/src/api/ai.test.ts:164-168`에서도 `bookmarked: true` 전송을 검증하고 있다. NestJS 게이트웨이 입구인 `public-server/apps/gateway/src/ai/proxy/rag-session-proxy.controller.ts:34-55` (`RagSessionProxyController.getSessions`) 역시 `@Query('bookmarked') bookmarked?: string`을 수신해 `rag/sessions` 호출의 `params.bookmarked`로 그대로 전달한다. 그러나 최종 수신처인 `public-python-server/src/ai_service/rag/router.py:30-42` (`get_sessions`)에는 `bookmarked` 쿼리 파라미터 자체가 정의되어 있지 않아 FastAPI가 해당 파라미터를 침묵 속에 무시한다. 하위 계층인 `public-python-server/src/ai_service/rag/service.py:38-41` (`SessionService.get_sessions`)과 `public-python-server/src/ai_service/rag/repository.py:55-64` (`ConversationSessionRepository.find_by_user_id`)에도 `bookmarked` 필터 매개변수와 MongoDB 조회 조건이 없어, `bookmarked=true` 또는 `bookmarked=false` 요청 시에도 북마크 여부와 무관하게 전체 세션이 반환된다.
둘째, 세션·북마크 목록 엔드포인트의 페이징 입력값이 검증되지 않아 잘못된 입력에 HTTP 500 오류나 무제한 조회가 발생한다. `public-python-server/src/ai_service/rag/router.py:30-42` (`get_sessions`)와 `public-python-server/src/ai_service/rag/router.py:157-166` (`get_bookmarks`)는 `page`와 `limit`에 하한·상한 제약(`ge`, `le`)을 전혀 두지 않는다. 그 결과 `public-python-server/src/ai_service/rag/repository.py:55-64` (`ConversationSessionRepository.find_by_user_id`)와 `public-python-server/src/ai_service/rag/repository.py:232-255` (`BookmarkRepository.find_by_user_id`)가 `skip = (page - 1) * limit`을 그대로 MongoDB 커서의 `.skip(skip).limit(limit)`에 전달한다. `page=0`이나 음수 `page`, `limit <= 0` 요청이 들어오면 음수 `skip` 또는 비정상 `limit`으로 MongoDB/Motor가 처리되지 않은 예외를 던져 HTTP 500을 반환하고, `limit=100000` 같은 과도한 값에는 상한 없이 대량 문서를 조회·직렬화한다. 같은 저장소의 `public-python-server/src/ai_service/observability/router.py:9-21` (`MIN_LIMIT`, `MAX_LIMIT`, `get_evals`)이 `1~100` 범위를 강제하는 것과 달리 RAG 목록 라우터만 보호가 비어 있다.
## 요구사항
- [ ] `public-python-server/src/ai_service/rag/router.py`에 페이징 경계 상수 `MIN_PAGE = 1`, `MIN_LIMIT = 1`, `MAX_LIMIT = 100`을 정의한다.
- [ ] `public-python-server/src/ai_service/rag/router.py`의 `get_sessions` (`GET /rag/sessions`)에 선택적 쿼리 파라미터 `bookmarked: bool | None = Query(default=None)`를 추가하고, `service.get_sessions`에 전달한다.
  - `bookmarked`가 생략되면 기존과 동일하게 `None`으로 처리한다.
  - `bookmarked=true` / `bookmarked=false` (FastAPI 불리언 쿼리 파싱 규약)를 정상 수신하며, 불리언으로 해석할 수 없는 값(예: `bookmarked=invalid`)은 HTTP 422로 거부한다.
- [ ] `public-python-server/src/ai_service/rag/router.py`의 `get_sessions` (`GET /rag/sessions`)와 `get_bookmarks` (`GET /rag/bookmarks`)의 페이징 쿼리 파라미터에 검증 제약을 적용한다.
  - `page: int = Query(default=DEFAULT_PAGE, ge=MIN_PAGE)` — `page <= 0` 요청 시 HTTP 422를 반환한다.
  - `limit: int = Query(default=DEFAULT_LIMIT, ge=MIN_LIMIT, le=MAX_LIMIT)` (북마크는 `default=DEFAULT_BOOKMARK_LIMIT, ge=MIN_LIMIT, le=MAX_LIMIT`) — `limit <= 0` 또는 `limit > 100` 요청 시 HTTP 422를 반환한다.
- [ ] `public-python-server/src/ai_service/rag/service.py`의 `SessionService.get_sessions` 시그니처에 선택적 매개변수 `bookmarked: bool | None = None`을 추가한다.
  - `bookmarked is None`인 경우 기존 리포지토리 호출 형태(`await self._repo.find_by_user_id(user_id, page, limit, keyword)`)를 유지해 기존 테스트 더블 및 목(mock) 호출 검증과 100% 하위 호환을 보장한다.
  - `bookmarked is not None`인 경우 `await self._repo.find_by_user_id(user_id, page, limit, keyword, bookmarked=bookmarked)`로 전달한다.
- [ ] `public-python-server/src/ai_service/rag/repository.py`의 `ConversationSessionRepository.find_by_user_id` 시그니처에 선택적 매개변수 `bookmarked: bool | None = None`을 추가하고 MongoDB 조회 조건을 구성한다.
  - 최상위 소유자 격리 조건(`"userId": user_id`)과 키워드 검색 조건(`"$or": [{"title": ...}, {"turns.content": ...}]`)을 그대로 유지한 채 북마크 조건을 AND 결합한다.
  - `bookmarked is True`이면 `query["isBookmarked"] = True`를 추가한다.
  - `bookmarked is False`이면 `isBookmarked` 필드가 없는 레거시 MongoDB 문서(`SPEC-080` 이전 저장분)까지 미북마크 세션으로 올바르게 포함되도록 `query["isBookmarked"] = {"$ne": True}`를 추가한다.
  - `bookmarked is None`이면 `query`에 `isBookmarked` 키를 추가하지 않는다(기존 쿼리 딕셔너리 형태와 100% 일치).
- [ ] `public-python-server/src/ai_service/rag/repository.py`의 `ConversationSessionRepository.find_by_user_id`와 `BookmarkRepository.find_by_user_id`에 페이징 방어 검증을 추가하여, HTTP 라우터를 거치지 않는 직접 호출에서도 `page < 1` 또는 `limit < 1`이 전달되면 음수 `skip`/`limit`을 MongoDB 커서에 넘기지 않고 `ValueError`를 발생시킨다.
- [ ] 단위·E2E 테스트를 신설·보강하여 (1) `GET /rag/sessions`의 `bookmarked=true`/`bookmarked=false`/미지정 및 `keyword`/`q` 병행 조회와 잘못된 불리언 값(`bookmarked=abc`) 422 처리, (2) `ConversationSessionRepository.find_by_user_id`의 `bookmarked=True`/`False`(`{"$ne": True}`)/`None` 쿼리 생성 및 소유자 격리·키워드 `$or` 병행 유지, (3) `GET /rag/sessions` 및 `GET /rag/bookmarks`의 경계값(`page=0`, `page=-1`, `limit=0`, `limit=-5`, `limit=101` -> 422 / `page=1`, `limit=1`, `limit=100` -> 200), (4) `ConversationSessionRepository.find_by_user_id`와 `BookmarkRepository.find_by_user_id` 직접 호출 시 `page < 1`·`limit < 1` `ValueError` 방어를 모두 검증한다.
## 비요구사항 (Out of scope)
- `public-front` 및 `public-server` 저장소는 수정하지 않는다(프론트 `api/ai.ts`와 게이트웨이 `rag-session-proxy.controller.ts`는 이미 `bookmarked` 전달을 지원하며, 현재 로컬 워크스페이스에 `public-front` SPEC-119·`public-server` SPEC-128 미커밋 작업이 남아 있어 충돌을 피한다). 프론트엔드 사이드바에 북마크 전용 필터 토글 UI를 신설하는 작업은 별도 spec으로 다룬다.
- MongoDB `conversation_sessions`·`rag_bookmarks` 컬렉션의 기존 인덱스 정의(`ensure_indexes`), 스키마 구조, 90일 TTL 정책 및 IDOR 방어 단건 조회·삭제 메서드(`find_by_id_for_user`, `delete_by_id_for_user`)는 변경하지 않는다.
- `BookmarkService.create_bookmark`의 미존재·타인 세션 처리 정책(소유권 판정 영역 및 기존 `test_create_bookmark_nonexistent_session_graceful` 계약)과 `GetSessionsUseCase` 레거시 미사용 클래스 정리는 이번 범위에서 제외한다.
- 세션 목록 응답 스키마(`SessionOut`)나 북마크 목록 응답 스키마(`BookmarkItemOut`)에 전체 건수(`total`)·페이지 메타데이터를 감싸는 응답 포맷 변경은 수행하지 않는다(기존 배열 응답 계약 유지).
## 백엔드
- `public-python-server/src/ai_service/rag/router.py`
  - 상수 추가: `MIN_PAGE = 1`, `MIN_LIMIT = 1`, `MAX_LIMIT = 100`.
  - `get_sessions`:
    - `page: int = Query(default=DEFAULT_PAGE, ge=MIN_PAGE)`
    - `limit: int = Query(default=DEFAULT_LIMIT, ge=MIN_LIMIT, le=MAX_LIMIT)`
    - `bookmarked: bool | None = Query(default=None)` 추가.
    - `sessions = await service.get_sessions(user_id, page, limit, effective_keyword, bookmarked=bookmarked)` 호출(`bookmarked is None`일 때 기존 4인자 호출 호환성은 `SessionService.get_sessions`에서 보장).
  - `get_bookmarks`:
    - `page: int = Query(default=DEFAULT_PAGE, ge=MIN_PAGE)`
    - `limit: int = Query(default=DEFAULT_BOOKMARK_LIMIT, ge=MIN_LIMIT, le=MAX_LIMIT)`
- `public-python-server/src/ai_service/rag/service.py`
  - `SessionService.get_sessions`:
    - 시그니처를 `(self, user_id: str, page: int, limit: int, keyword: str | None = None, bookmarked: bool | None = None) -> list[ConversationSession]`으로 확장.
    - `bookmarked is None`이면 `return await self._repo.find_by_user_id(user_id, page, limit, keyword)` 호출, 그렇지 않으면 `return await self._repo.find_by_user_id(user_id, page, limit, keyword, bookmarked=bookmarked)` 호출.
- `public-python-server/src/ai_service/rag/repository.py`
  - 공통 페이징 검증 헬퍼 `_validate_pagination(page: int, limit: int) -> None` 추가(`page < 1`이면 `ValueError("page는 1 이상이어야 합니다.")`, `limit < 1`이면 `ValueError("limit은 1 이상이어야 합니다.")`).
  - `ConversationSessionRepository.find_by_user_id`:
    - 시그니처에 `bookmarked: bool | None = None` 추가.
    - 시작 시 `_validate_pagination(page, limit)` 호출.
    - `if bookmarked is True: query["isBookmarked"] = True`
    - `elif bookmarked is False: query["isBookmarked"] = {"$ne": True}`
  - `BookmarkRepository.find_by_user_id`:
    - 시작 시 `_validate_pagination(page, limit)` 호출.
- 단위·E2E 테스트
  - `public-python-server/tests/unit/rag/test_session_repository_ownership.py`:
    - `find_by_user_id`의 `bookmarked=True`(`{"userId": ..., "isBookmarked": True}`), `bookmarked=False`(`{"userId": ..., "isBookmarked": {"$ne": True}}`), `bookmarked=None`(기존과 동일 `{"userId": ...}`) 및 `keyword`+`bookmarked` 복합 조건 검증.
    - `SessionService.get_sessions`가 `bookmarked=True`/`False` 전달 시 리포지토리에 `bookmarked`를 넘기고 `None`일 때 기존 4인자 호출을 유지하는지 검증.
    - `find_by_user_id`에 `page=0`, `page=-1`, `limit=0`, `limit=-10` 전달 시 `ValueError` 발생 및 `collection.find` 미호출 검증.
  - `public-python-server/tests/unit/rag/test_bookmark_repository.py`:
    - `BookmarkRepository.find_by_user_id`에 `page=0`, `page=-1`, `limit=0`, `limit=-5` 전달 시 `ValueError` 발생 및 `collection.find` 미호출 검증.
  - `public-python-server/tests/e2e/test_rag_session_routes.py`:
    - `GET /rag/sessions?userId=user-1&bookmarked=true`, `bookmarked=false`, `bookmarked=true&q=환불` 호출 시 리포지토리에 `bookmarked` 인자가 정확히 전달되고 응답이 반환되는지 검증.
    - `GET /rag/sessions?userId=user-1&bookmarked=invalid`, `page=0`, `page=-1`, `limit=0`, `limit=-1`, `limit=101` 호출 시 HTTP 422 반환 및 리포지토리 미호출 검증.
    - 경계 정상값 `page=1&limit=1`, `page=1&limit=100` 호출 시 HTTP 200 정상 처리 검증.
  - `public-python-server/tests/e2e/test_rag_bookmark_routes.py`:
    - `GET /rag/bookmarks?userId=user-1&page=0`, `page=-1`, `limit=0`, `limit=-1`, `limit=101` 호출 시 HTTP 422 반환 및 리포지토리 미호출 검증.
    - 경계 정상값 `page=1&limit=1`, `page=1&limit=100` 호출 시 HTTP 200 정상 처리 검증.
## 수용 기준 (Acceptance Criteria)
- Given 사용자 `user-1`의 대화 세션 목록 조회 요청이 `GET /rag/sessions?userId=user-1&bookmarked=true&q=환불`로 들어올 때
  When `get_sessions` 라우터와 `SessionService`·`ConversationSessionRepository.find_by_user_id`가 실행되면
  Then HTTP 200을 반환하고 MongoDB 조회 쿼리에 `"userId": "user-1"`, `"isBookmarked": True`, `"$or"`(`title`·`turns.content` 키워드 조건)가 모두 AND로 결합되어 타인의 세션이나 미북마크 세션이 포함되지 않는다.
- Given 사용자 `user-1`의 미북마크 세션만 조회하는 요청이 `GET /rag/sessions?userId=user-1&bookmarked=false`로 들어올 때(경계 케이스: `isBookmarked` 필드가 없는 레거시 MongoDB 문서 포함)
  When `ConversationSessionRepository.find_by_user_id`가 실행되면
  Then MongoDB 조회 쿼리에 `"userId": "user-1"`과 `"isBookmarked": {"$ne": True}`가 설정되어, 명시적으로 `isBookmarked: False`인 문서와 `isBookmarked` 필드가 누락된 레거시 문서 모두 조회 대상에 포함된다.
- Given `GET /rag/sessions?userId=user-1` 호출에 `bookmarked` 파라미터가 생략된 경우
  When `get_sessions`와 `SessionService.get_sessions`가 실행되면
  Then MongoDB 조회 쿼리에 `isBookmarked` 필터를 추가하지 않으며 기존 4인자 리포지토리 호출 계약 및 모든 기존 세션 목록 테스트가 그대로 통과한다.
- Given `GET /rag/sessions` 또는 `GET /rag/bookmarks` 요청에 `page=0`, `page=-2`, `limit=0`, `limit=-5`, `limit=101`, 또는 `bookmarked=notabool`이 전달될 때(경계 케이스)
  When FastAPI 라우터가 요청을 검증하면
  Then 리포지토리를 호출하지 않고 HTTP 422 Unprocessable Entity를 반환하며, `page=1&limit=1` 및 `page=1&limit=100` 경계 정상 요청은 HTTP 200으로 정상 처리된다.
- Given `ConversationSessionRepository.find_by_user_id` 또는 `BookmarkRepository.find_by_user_id`가 `page=0` 또는 `limit=0`·음수로 직접 호출될 때(경계 케이스)
  When 리포지토리 메서드가 실행되면
  Then MongoDB 커서에 음수 `skip`/`limit`을 전달하기 전에 즉시 `ValueError`를 발생시킨다.
## 참고
- 고쳐야 할 자리(진입점·라우터): `public-python-server/src/ai_service/rag/router.py:17-19, 30-42, 157-166` (`DEFAULT_PAGE`, `DEFAULT_LIMIT`, `DEFAULT_BOOKMARK_LIMIT`, `get_sessions`, `get_bookmarks`)
- 고쳐야 할 자리(서비스): `public-python-server/src/ai_service/rag/service.py:38-41` (`SessionService.get_sessions`)
- 고쳐야 할 자리(리포지토리): `public-python-server/src/ai_service/rag/repository.py:55-64, 232-255` (`ConversationSessionRepository.find_by_user_id`, `BookmarkRepository.find_by_user_id`)
- 관련 교차 경계 호출부(이미 `bookmarked` 지원): `public-server/apps/gateway/src/ai/proxy/rag-session-proxy.controller.ts:34-55` (`RagSessionProxyController.getSessions`), `public-front/src/api/ai.ts:328-339` (`getSessions`), `public-front/src/api/ai.test.ts:164-168`
- 관련 기존 페이징 상한 규약: `public-python-server/src/ai_service/observability/router.py:9-21` (`MIN_LIMIT`, `MAX_LIMIT`, `get_evals`)
- 관련 기존 테스트: `public-python-server/tests/e2e/test_rag_session_routes.py:365-438, 666-878`, `public-python-server/tests/e2e/test_rag_bookmark_routes.py:121-205`, `public-python-server/tests/unit/rag/test_session_repository_ownership.py:61-166`, `public-python-server/tests/unit/rag/test_bookmark_repository.py:65-95`
