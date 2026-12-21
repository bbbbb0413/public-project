---
id: SPEC-139
title: 지식베이스 한글·특수문자 파일명 원본 다운로드 RFC 5987 인코딩 수정 및 문서 삭제·재색인 안전성 보강
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답을 그대로 믿으라고 요구하지 않는다 — 사용자가 스스로 확인할 수 있어야 한다"는 원칙과 "답변을 믿을 수 있게 만든다"는 이번 분기 방향 아래, 지식베이스 원본 파일 다운로드(SPEC-067), 답변 근거 원문 보기(SPEC-097), 실패 문서 재인제스트(SPEC-087), 원본 파일 안전 교체 및 벡터 롤백(SPEC-136)을 배송해 왔다. 이 개선은 한국어 파일명 문서의 원본 열람·다운로드가 HTTP 500으로 즉시 실패하는 결함과 문서 삭제·재색인 경로의 비유효·미존재 `document_id` 크래시를 바로잡아, 사용자가 답변의 근거 문서를 안정적으로 직접 검증할 수 있게 한다.
현재 `public-python-server/src/ai_service/knowledge/` 입구와 저장소·유스케이스 경로에는 이미 배송된 기능의 성과를 직접 훼손하는 세 가지 런타임 결함이 존재한다.
첫째, 원본 파일 다운로드 입구인 `public-python-server/src/ai_service/knowledge/router.py:42-52` (`get_document_file`)가 GridFS에서 조회한 `file_name` (`public-python-server/src/ai_service/knowledge/repository.py:69-81`, `DocumentRepository.get_original_file`)을 `headers={"Content-Disposition": f'inline; filename="{file_name}"'}` (`router.py:51`)에 그대로 삽입한다. Starlette/ASGI HTTP 응답 헤더는 `latin-1` 인코딩을 강제하므로, 한국어 서비스에서 일상적으로 업로드하는 한글·비ASCII 파일명 문서(예: `인사규정.pdf`, `휴가정책.md`)에 대해 지식베이스 [다운로드](SPEC-067)나 AI 답변 출처의 [원문 보기](SPEC-097) (`public-front/src/api/ai.ts:446-451`, `getDocumentFile` -> `public-server/apps/gateway/src/ai/proxy/knowledge-proxy.controller.ts:43-53`, `KnowledgeProxyController.getFile`)를 호출하면 `UnicodeEncodeError`로 예외 없이 HTTP 500이 발생한다. 또한 `file_name`에 제어문자(`\r`, `\n`), 큰따옴표(`"`), 경로 구분자(`/`, `\`), `..`가 포함될 때 정제하지 않아 헤더 구문 손상이나 게이트웨이 안전 검증(`public-server/apps/gateway/src/ai/proxy/knowledge-proxy.controller.ts:58-96`, `resolveContentDisposition`)의 기본값 폴백을 유발한다.
둘째, 문서 삭제 입구인 `public-python-server/src/ai_service/knowledge/router.py:80-107` (`delete_document`)가 호출하는 `public-python-server/src/ai_service/knowledge/repository.py:127-129` (`DocumentRepository.remove`)에 `ObjectId.is_valid` 검사가 빠져 있다. 같은 클래스의 `public-python-server/src/ai_service/knowledge/repository.py:103-107` (`DocumentRepository.find_by_id`)는 유효하지 않은 ID에 대해 `None`을 반환하도록 방어하고 있지만, `remove`는 유효하지 않은 `document_id`가 전달되면 GridFS 삭제(`_delete_original_file`)를 먼저 실행한 뒤 `ObjectId(id)`에서 `bson.errors.InvalidId`로 HTTP 500 크래시를 일으킨다. 아울러 유효한 형식이나 실제 DB에 존재하지 않는 `document_id`로 삭제가 호출된 경우에도 삭제 여부와 무관하게 `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()`이 매번 실행되어 정상 사용자의 RAG 응답 캐시가 불필요하게 전면 초기화된다.
셋째, 문서 인제스트·재색인 유스케이스인 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:95-110` (`IngestDocumentUseCase.execute`)에서 `command.document_id`가 지정되었으나 `self._document_repo.find_by_id(command.document_id)`가 `None`을 반환하는 경우(`:101-103`), 새로 생성한 `Document.create(command.file_name, command.mime_type)` (`id=None`)를 `persist`하지 않은 채 바로 아래 `assert document_id is not None` (`:108-109`)에 도달하여 `AssertionError`로 크래시한다.
게이트웨이(`public-server`)와 프론트엔드(`public-front`) 계약을 변경하지 않고 `public-python-server` 내부에서 RFC 5987 `Content-Disposition` 헤더 생성, `DocumentRepository.remove`의 `ObjectId` 검증 및 삭제 결과 기반 캐시 무효화, `IngestDocumentUseCase.execute`의 미존재 `document_id` 영속화 폴백을 보완해야 한다.
## 요구사항
- [ ] `public-python-server/src/ai_service/knowledge/router.py`에 안전한 `Content-Disposition` 헤더 문자열을 생성하는 헬퍼 함수 `build_content_disposition(file_name: str, fallback_name: str = "document") -> str`를 추가하고 내보낸다.
- [ ] `build_content_disposition`은 입력 `file_name`에서 제어문자(`\x00-\x1f`, `\x7f`, `\r`, `\n` 포함), 큰따옴표(`"`), 경로 구분자(`/`, `\`)를 제거하고 연속 점(`..`) 시퀀스가 남지 않도록 정제한 뒤, 결과가 비어 있으면 `fallback_name`(기본 `"document"`)을 사용한다.
- [ ] `build_content_disposition`은 확장자(`.pdf`, `.txt`, `.md` 등 안전 ASCII 영숫자 확장자)를 보존한 ASCII 폴백 파일명(`ascii_fallback`)과 `urllib.parse.quote(sanitized, safe="-._~")` 기반 UTF-8 퍼센트 인코딩 값을 조합하여 `inline; filename="{ascii_fallback}"; filename*=UTF-8''{encoded}` 형식의 순수 ASCII(`latin-1` 호환) 문자열을 반환한다.
- [ ] `build_content_disposition`이 생성한 헤더는 (1) 한글 전용 파일명(예: `"인사규정.pdf"` -> `filename="document.pdf"; filename*=UTF-8''%EC%9D%B8%EC%82%AC%EA%B7%9C%EC%A0%95.pdf`), (2) 한영 혼합·공백 포함 파일명(예: `"2026 인사 규정.md"`), (3) 순수 ASCII 파일명(예: `"sample.txt"`), (4) 확장자 없는 한글·공백·특수문자 파일명, (5) `../secret/"evil"\r\n.txt` 같은 경로 순회·제어문자 입력 모두에서 `header.encode("latin-1")`이 성공하고 `public-server` 게이트웨이의 `resolveContentDisposition` 규칙(`[\r\n]`, `..`, `/`, `\`, 제어문자, 빈 `filename` 금지)을 위반하지 않아야 한다.
- [ ] `public-python-server/src/ai_service/knowledge/router.py`의 `get_document_file` (`GET /knowledge/documents/{document_id}/file`)가 `headers={"Content-Disposition": build_content_disposition(file_name)}`을 사용하도록 수정하여, 한글·비ASCII·특수문자 파일명 문서 다운로드 시 `UnicodeEncodeError` 없이 HTTP 200과 원본 바이너리·`Content-Type`을 반환한다.
- [ ] `public-python-server/src/ai_service/knowledge/repository.py`의 `DocumentRepository.remove(self, id: str) -> bool`이 진입 직후 `if not ObjectId.is_valid(id): return False`로 비유효 ID를 차단하여 `_delete_original_file`과 `delete_one`을 호출하지 않고 `bson.errors.InvalidId` 500 크래시를 방지한다. 유효한 `ObjectId`인 경우 기존과 동일하게 `_delete_original_file(id)` 실행 후 `delete_one({"_id": ObjectId(id)})`를 수행하고, `result.deleted_count`가 정수이면 `result.deleted_count > 0`을 반환한다(목 객체 등에서 `deleted_count`가 정수가 아닌 경우에는 하위 호환성을 위해 `True`를 반환한다).
- [ ] `public-python-server/src/ai_service/knowledge/router.py`의 `delete_document` (`DELETE /knowledge/documents/{document_id}`)가 `deleted = await repo.remove(document_id)` 결과를 확인해 `deleted is False`인 경우(비유효 `ObjectId` 또는 DB에 존재하지 않는 문서) `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()`을 호출하지 않고 HTTP 204를 반환하며, `deleted is not False`인 경우 기존과 동일하게 두 캐시를 독립된 `try ... except`로 무효화한다(기존 목 기반 테스트에서 `repo.remove`가 `MagicMock`이나 `None`을 반환하는 경우에도 기존 캐시 무효화 동작이 유지되어야 한다).
- [ ] `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`의 `IngestDocumentUseCase.execute`에서 `command.document_id`가 전달되었으나 `self._document_repo.find_by_id(command.document_id)`가 `None`을 반환하면, `Document.create(command.file_name, command.mime_type)`를 `await self._document_repo.persist(...)`로 영속화하여 유효한 `document_id`를 확보한 뒤 정상 인제스트를 진행하도록 수정한다(`assert document_id is not None` 크래시 방지).
- [ ] 단위 및 라우트 테스트를 추가·보강하여 (1) `GET /knowledge/documents/{document_id}/file`의 한글·공백·특수문자·경로 순회·빈 파일명 및 순수 ASCII 파일명 응답 헤더·바이너리 반환, (2) `DocumentRepository.remove`의 비유효 `ObjectId` 안전 반환(`False`)·미존재 유효 `ObjectId`(`deleted_count=0` -> `False`)·존재 문서(`deleted_count=1` -> `True`), (3) `DELETE /knowledge/documents/{document_id}`의 비유효·미존재 문서 삭제 시 500 미발생 및 캐시 미무효화, (4) `IngestDocumentUseCase.execute`의 미존재 `command.document_id` 전달 시 `persist` 호출 및 정상 인제스트 완료를 검증한다.
## 비요구사항 (Out of scope)
- `public-front`와 `public-server` 저장소는 수정하지 않는다(현재 로컬 워크스페이스에 각각 SPEC-119·SPEC-128 미커밋 변경이 존재해 충돌을 피하며, `KnowledgeProxyController.resolveContentDisposition`은 RFC 5987 병기 헤더를 그대로 통과시킨다).
- `DELETE /knowledge/documents/{document_id}`의 HTTP 상태코드 계약(204 No Content)이나 `vector_store.delete_by_document_id` 호출 순서는 변경하지 않는다(기존 라우트 테스트 및 멱등 삭제 계약 유지).
- `IngestDocumentUseCase.execute`의 `upsert` 이후 `added_point_ids` 계산 시점이나 SPEC-136의 벡터 롤백 계약, `QdrantVectorAdapter._to_point_id`의 결정적 UUID 생성 규칙, `DocumentRepository.save_original_file`의 Upload-then-Delete 구조는 변경하지 않는다.
- 문서 재시도(`POST /knowledge/documents/{document_id}/retry`)의 비동기 Kafka 잡 전환, PDF 텍스트 추출의 비동기 스레드 분리, `require_admin_api_key` 인증 정책 변경은 이번 범위에 포함하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/knowledge/router.py`
  - `urllib.parse.quote`와 정규식을 사용하여 모듈 레벨 헬퍼 `build_content_disposition(file_name: str, fallback_name: str = "document") -> str`를 구현하고 `__all__`에 노출한다.
    - 원본 파일명 정제: 경로 구분자(`/`, `\`) 기준 마지막 비어 있지 않은 세그먼트 또는 치환으로 디렉토리 경로 성분을 제거하고, 제어문자(`[\x00-\x1f\x7f]`)와 큰따옴표(`"`)를 제거하며, `..` 연속 점을 단일 `.`으로 축약한 뒤 앞뒤 공백·점을 정리한다. 결과가 비어 있으면 `fallback_name`을 사용한다.
    - ASCII 폴백 생성: 확장자(`.ext`, 영숫자 1~10자 기준)를 분리하고, 본명(stem)에서 안전 ASCII 문자(`[A-Za-z0-9._ -]`)만 남긴 뒤 연속 공백·밑줄·점을 정리한다. 본명이 비어 있으면 `"document"`를 사용하고 안전 ASCII 확장자가 있으면 결합한다(`"document.pdf"` 등). 폴백 결과에도 `..`, `/`, `\`, `"`, 제어문자가 포함되지 않음을 보장한다.
    - 반환 형식: `f'inline; filename="{ascii_fallback}"; filename*=UTF-8\'\'{quote(sanitized, safe="-._~")}'`.
  - `get_document_file`: `:51`의 `headers={"Content-Disposition": f'inline; filename="{file_name}"'}`를 `headers={"Content-Disposition": build_content_disposition(file_name)}`으로 교체한다.
  - `delete_document`: `:89`에서 `deleted = await repo.remove(document_id)`로 반환값을 받아, `if deleted is False: return`으로 비유효·미존재 문서 삭제 시 불필요한 `llm_cache`/`semantic_cache` 전체 무효화를 건너뛴다.
- `public-python-server/src/ai_service/knowledge/repository.py`
  - `DocumentRepository.remove(self, id: str) -> bool`:
    - 진입 직후 `if not ObjectId.is_valid(id): return False`로 비유효 `ObjectId`를 안전하게 종료한다(GridFS 및 MongoDB 호출 없음).
    - 유효한 `ObjectId`이면 기존대로 `await self._delete_original_file(id)` 실행 후 `result = await self._collection.delete_one({"_id": ObjectId(id)})`를 호출한다.
    - `deleted_count = getattr(result, "deleted_count", None)`가 `int`이면 `return deleted_count > 0`, 그렇지 않으면 기존 목 테스트 호환을 위해 `return True`를 반환한다.
- `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`
  - `IngestDocumentUseCase.execute` (`:100-109`): `command.document_id`가 주어졌을 때 `existing = await self._document_repo.find_by_id(command.document_id)`가 `None`이면 `Document.create(command.file_name, command.mime_type)`를 `await self._document_repo.persist(...)`로 저장해 유효한 `document.id`를 할당받도록 수정한다.
- 단위 및 라우트 테스트
  - `public-python-server/tests/e2e/test_knowledge_routes.py`:
    - `GET /knowledge/documents/{document_id}/file` 테스트 신설: 한글 파일명(`"인사규정.pdf"`), 공백·한영 혼합 파일명(`"2026 사내 규정 (최종).md"`), 순수 ASCII 파일명(`"sample.txt"`), 경로 순회·CRLF·따옴표 포함 파일명(`'../secret/"bad"\r\n.txt'`), 공백·제어문자뿐인 빈 파일명(`"  \r\n "`), 원본 미존재 404 케이스 검증(모든 200 응답에서 `Content-Disposition`이 `latin-1` 인코딩 가능하고 `filename="..."` 및 `filename*=UTF-8''...` 규격을 만족하며 바이너리 본문과 `Content-Type`이 보존됨을 검증).
    - `DELETE /knowledge/documents/{document_id}` 테스트 보강: 실제 `DocumentRepository` 인스턴스로 비유효 `ObjectId`(`"invalid-doc-id"`) 또는 미존재 유효 `ObjectId`(`deleted_count=0`) 삭제 요청 시 HTTP 500 없이 204를 반환하고 `llm_cache.invalidate_all()`·`semantic_cache.invalidate_all()`이 호출되지 않음을 검증.
  - `public-python-server/tests/unit/knowledge/test_document_repository.py`:
    - `DocumentRepository.remove`의 비유효 `ObjectId` 입력 시 `False` 반환 및 GridFS·Mongo 미호출 검증, 유효 `ObjectId`의 `deleted_count == 0` -> `False` / `deleted_count == 1` -> `True` 반환 검증.
  - `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py`:
    - `IngestDocumentCommand(document_id="missing-id", ...)`에서 `find_by_id`가 `None`을 반환할 때 `AssertionError` 없이 `persist`가 1회 호출되고 신규 `document.id`로 원본 저장·벡터 적재·`processed` 상태 갱신이 완료됨을 검증.
## 수용 기준 (Acceptance Criteria)
- Given GridFS에 한글 파일명(`"인사규정.pdf"`, `application/pdf`, `b"%PDF-1.4 sample"`) 문서가 저장되어 있을 때
  When 클라이언트가 `GET /knowledge/documents/{document_id}/file`을 요청하면
  Then `UnicodeEncodeError` (HTTP 500)가 발생하지 않고 HTTP 200과 원본 바이너리, `Content-Type: application/pdf`, 그리고 `filename="document.pdf"`와 `filename*=UTF-8''%EC%9D%B8%EC%82%AC%EA%B7%9C%EC%A0%95.pdf`를 포함한 `latin-1` 호환 `Content-Disposition` 헤더를 반환한다.
- Given GridFS에 경로 순회·따옴표·CRLF 제어문자가 섞인 파일명(`'../secret/"report"\r\n.txt'`) 또는 공백·제어문자뿐인 빈 파일명(`"  \r\n "`)이 저장되어 있을 때(경계 케이스)
  When 클라이언트가 `GET /knowledge/documents/{document_id}/file`을 요청하면
  Then HTTP 200을 반환하며 `Content-Disposition` 헤더에 `\r`, `\n`, `..`, `/`, `\`가 전혀 포함되지 않고, 빈 파일명은 안전한 기본값(`filename="document"`)으로 폴백된다.
- Given GridFS에 순수 ASCII 파일명(`"guide-v1.txt"`) 문서가 저장되어 있을 때
  When 클라이언트가 `GET /knowledge/documents/{document_id}/file`을 요청하면
  Then HTTP 200과 함께 `filename="guide-v1.txt"` 및 `filename*=UTF-8''guide-v1.txt`가 포함된 `Content-Disposition` 헤더를 반환한다.
- Given 실제 `DocumentRepository`가 연결된 상태에서 유효하지 않은 `ObjectId` 문자열(`"not-an-object-id"`)로 문서 삭제를 요청할 때(경계 케이스)
  When `DELETE /knowledge/documents/not-an-object-id` 또는 `DocumentRepository.remove("not-an-object-id")`가 실행되면
  Then `bson.errors.InvalidId` (HTTP 500)가 발생하지 않고 GridFS·MongoDB 삭제 메서드를 호출하지 않은 채 `remove`가 `False`를 반환하며, 라우터는 `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()`을 호출하지 않고 HTTP 204를 반환한다.
- Given 유효한 24자리 hex `ObjectId`이지만 MongoDB에 존재하지 않는 문서(`delete_one`의 `deleted_count == 0`)로 삭제를 요청할 때(경계 케이스)
  When `DELETE /knowledge/documents/{missing_oid}`가 실행되면
  Then `DocumentRepository.remove`가 `False`를 반환하고, 라우터는 `llm_cache.invalidate_all()`과 `semantic_cache.invalidate_all()`을 호출하지 않고 HTTP 204를 반환한다. 반대로 존재하는 문서(`deleted_count == 1`)가 삭제되면 두 캐시 모두 정상 무효화된다.
- Given `IngestDocumentCommand`에 DB에 존재하지 않는 `document_id`가 전달되어 `document_repo.find_by_id`가 `None`을 반환할 때(경계 케이스)
  When `IngestDocumentUseCase.execute`를 실행하면
  Then `AssertionError`로 크래시하지 않고 `document_repo.persist`를 호출해 새 문서 ID를 발급받은 뒤 원본 저장·임베딩·벡터 적재를 완료하고 `status="processed"` 문서를 반환한다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/router.py:42-52` (`get_document_file`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/router.py:80-107` (`delete_document`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/repository.py:127-129` (`DocumentRepository.remove`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:95-110` (`IngestDocumentUseCase.execute`)
- 관련 입구 및 기존 구현: `public-python-server/src/ai_service/knowledge/repository.py:69-81, 103-107` (`DocumentRepository.get_original_file`, `DocumentRepository.find_by_id`)
- 관련 입구(게이트웨이 프록시 호환 기준): `public-server/apps/gateway/src/ai/proxy/knowledge-proxy.controller.ts:43-96` (`KnowledgeProxyController.getFile`, `resolveContentDisposition`)
- 관련 입구(프론트엔드 원본 다운로드): `public-front/src/api/ai.ts:446-451` (`getDocumentFile`)
- 관련 기존 테스트: `public-python-server/tests/e2e/test_knowledge_routes.py:338-514`, `public-python-server/tests/unit/knowledge/test_document_repository.py:173-219`, `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py:130-180`
