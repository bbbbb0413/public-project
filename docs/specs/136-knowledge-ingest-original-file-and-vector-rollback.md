---
id: SPEC-136
title: 지식베이스 문서 재시도 원본 파일 안전 교체 및 적재 실패 시 신규 벡터 롤백
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 원본 파일 다운로드·열람(SPEC-067, SPEC-097), 실패 문서 원본 기반 재인제스트(SPEC-087), 재색인 실패 시 기존 벡터 청크 유실 방지(SPEC-113)를 순차적으로 배송해 왔다. 이 개선은 재시도·적재 도중 장애가 발생했을 때 사용자가 올린 원본 파일이 영구 소실되거나 실패·미커밋된 문서의 고아 벡터 청크가 Qdrant에 남아 RAG 답변 근거로 오염되는 되돌릴 수 없는 데이터 불일치를 막아, 지식베이스와 답변 근거의 신뢰성을 직접 지킨다.
현재 지식베이스 문서 적재 진입점인 비동기 업로드 컨슈머(`public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:82-106`, `IngestRequestedConsumer._process`), 원본 기반 재시도 API(`public-python-server/src/ai_service/knowledge/router.py:54-76`, `retry_document_ingest`), 원문 열람 API(`public-python-server/src/ai_service/knowledge/router.py:41-51`, `get_document_file`)가 공유하는 저장·적재 경로에는 세 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/knowledge/repository.py:46-58` (`DocumentRepository.save_original_file`)가 새 원본 파일을 GridFS에 올리기 전에 `await self._delete_original_file(document_id)`(`:53`)를 먼저 호출한다. `public-python-server/src/ai_service/knowledge/repository.py:74-76` (`DocumentRepository._delete_original_file`)은 `filename == document_id`인 모든 기존 GridFS 파일을 즉시 삭제하므로, 직후 `await self._gridfs.upload_from_stream(...)`(`:54-58`)에서 MongoDB 연결 단절·타임아웃·디스크 부족 등 예외가 발생하면 기존에 보존되어 있던 원본 파일이 영구 소실된다. 특히 `retry_document_ingest`(`router.py:64-75`)는 GridFS에서 방금 읽은 원본을 그대로 `IngestDocumentUseCase.execute`에 넘겨 다시 `save_original_file`을 호출하므로, 재시도 중 일시 장애만으로 SPEC-087 재시도와 SPEC-067·SPEC-097 원문 다운로드·원문 보기가 영구 불능 상태가 된다.
둘째, `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:112-114` (`IngestDocumentUseCase.execute`)에서 `save_original_file` 호출이 `try` 블록(`:116`) 바깥에 놓여 있다. 신규 문서(`persist` 직후 `status="pending"`)에서 원본 저장이 실패하면 `except Exception` 분기(`:141-149`)로 진입하지 못해 `mark_failed`가 호출되지 않고, MongoDB에 `pending` 상태 문서가 영구 고착된다. 기존 완료 문서(`was_processed=True`)의 재시도에서도 `mark_reindex_failed`로 실패 사유(`errorMessage`)가 기록되지 않는다.
셋째, `SPEC-113`은 `upsert` 전 기존 청크 전량 선삭제를 `Upsert-then-Prune`으로 바꿨지만, `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:132-149` (`IngestDocumentUseCase.execute`)에서 `await self._vector_store.upsert(vector_docs)`(`:132`) 성공 **이후**의 `delete_points_by_ids(stale_ids)`(`:137`) 또는 `self._document_repo.update(processed)`(`:140`)에서 예외가 발생할 때 새로 추가된 Qdrant 포인트를 롤백하지 않는다. 그 결과 최초 신규 문서(`existing_point_ids`가 비어 있음)는 MongoDB에 `status="failed"`, `chunkCount=0`으로 기록되는데도 Qdrant에는 방금 `upsert`된 청크가 고아 벡터로 남아 RAG 검색 근거로 인용된다. 기존 완료 문서 재색인 중 청크 수가 늘어난 경우(예: 5개 -> 8개)에도 `document_repo.update(processed)`가 실패하면 문서는 `processed`, `chunkCount=5`로 유지되면서 늘어난 3개 신규 포인트가 Qdrant에 잔류해 메타데이터와 검색 인덱스가 어긋난다.
## 요구사항
- [ ] `public-python-server/src/ai_service/knowledge/repository.py`의 `DocumentRepository._delete_original_file`에 선택적 매개변수 `exclude_id: Any | None = None`을 추가하여, `exclude_id`가 지정된 경우 `grid_out._id == exclude_id`인 GridFS 파일은 삭제하지 않고 나머지 이전 리비전만 삭제한다. `exclude_id`가 `None`이면 기존과 동일하게 `filename == document_id`인 모든 파일을 삭제한다.
- [ ] `DocumentRepository.save_original_file`을 **Upload-then-Delete** 순서로 변경한다. 먼저 `new_file_id = await self._gridfs.upload_from_stream(document_id, content, metadata={"fileName": file_name, "mimeType": mime_type})`를 호출하고, 업로드가 성공한 뒤에만 `await self._delete_original_file(document_id, exclude_id=new_file_id)`를 호출한다.
- [ ] `DocumentRepository.save_original_file`에서 `upload_from_stream`이 예외를 발생시키면 `_delete_original_file`을 호출하지 않고 예외를 그대로 전파하여 기존 원본 파일을 온전히 보존한다.
- [ ] `DocumentRepository.save_original_file`에서 `upload_from_stream`이 성공한 뒤 구버전 정리(`_delete_original_file`)가 예외를 발생시키면, `logger.warning(..., exc_info=True)`로 경고 로그만 남기고 예외를 전파하지 않아 새로 저장된 최신 원본 파일을 유지한 채 인제스트를 계속 진행한다.
- [ ] `DocumentRepository.remove`는 기존과 동일하게 `_delete_original_file(id)`(`exclude_id=None`)를 호출하여 대상 문서의 모든 GridFS 리비전을 삭제하고, 삭제 중 예외 발생 시 기존 예외 전파 동작을 유지한다.
- [ ] `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`의 `IngestDocumentUseCase.execute`에서 `await self._document_repo.save_original_file(...)` 호출을 `try` 블록 내부로 이동하여, 원본 저장 실패 시에도 신규 문서는 `mark_failed(error_message)`, 기존 완료 문서(`was_processed=True`)는 `mark_reindex_failed(error_message)`로 상태가 기록되도록 한다.
- [ ] `IngestDocumentUseCase.execute`에서 `existing_point_id_set = set(existing_point_ids)`를 기준으로, `await self._vector_store.upsert(vector_docs)`가 성공한 직후에만 이번에 새로 추가된 포인트 ID 목록 `added_point_ids`를 중복 없이 결정적 순서(`list(dict.fromkeys(...))`)로 기록한다.
- [ ] `IngestDocumentUseCase.execute`의 `except Exception as exc` 블록에서 `added_point_ids`가 비어 있지 않으면 `await self._vector_store.delete_points_by_ids(added_point_ids)`를 호출하여 이번 실행에서 새로 추가된 고아 Qdrant 포인트만 롤백 삭제한다. `existing_point_id_set`에 이미 존재하던 포인트 ID는 절대 롤백 삭제 대상에 포함하지 않는다.
- [ ] `upsert` 실행 전에 예외가 발생했거나 `upsert` 자체가 실패한 경우, 또는 재색인에서 새로 추가된 포인트 ID가 없는 경우(`added_point_ids == []`)에는 롤백 목적의 `delete_points_by_ids`를 호출하지 않는다.
- [ ] `IngestDocumentUseCase.execute`의 `except Exception as exc` 블록에서 신규 포인트 롤백(`delete_points_by_ids`) 또는 실패 상태 갱신(`document_repo.update(failed)`) 중 보조 예외가 발생하더라도, 각각 `logger.warning(..., exc_info=True)`로 기록하고 나머지 복구 단계를 계속 수행한 뒤 원래 발생한 예외 `exc`를 그대로 다시 발생(`raise`)시킨다.
- [ ] 단위 테스트를 갱신·보강하여 (1) `save_original_file`의 `upload_from_stream` -> `find` -> `delete` 호출 순서 및 `new_file_id` 제외 삭제, (2) `upload_from_stream` 실패 시 기존 파일 미삭제 및 예외 전파, (3) 구버전 정리 실패 시 경고 로깅 후 정상 반환, (4) `remove`의 전체 리비전 삭제 유지, (5) `save_original_file` 실패 시 신규 문서 `failed`·완료 문서 `processed` 상태 및 `errorMessage` 기록, (6) 신규 문서 `upsert` 이후 `document_repo.update(processed)` 실패 시 신규 포인트 전량 롤백, (7) 기존 완료 문서 재색인 중 청크 증가 후 `update(processed)` 또는 `stale_ids` 삭제 실패 시 신규 추가 포인트만 롤백하고 기존 포인트 ID는 보존, (8) 재색인 중 청크 감소·유지 시 `added_point_ids`가 비어 롤백 미호출, (9) 롤백·상태 갱신 보조 예외 발생 시 원래 예외 보존을 검증한다.
## 비요구사항 (Out of scope)
- Qdrant 컬렉션 스키마, 벡터 차원, 거리 함수(`COSINE`), 결정적 포인트 ID 생성 규칙(`_to_point_id`, `sha256(f"{document_id}:child:{idx}")`) 및 GridFS 버킷명(`knowledge_files`)은 변경하지 않는다.
- 재색인 시 `upsert`로 이미 덮어쓰인 **기존 동일 ID** 포인트의 이전 벡터·페이로드 스냅샷을 사전에 백업·복원하는 기능은 구현하지 않는다(이번 범위는 새로 추가된 고아 포인트의 롤백 삭제까지로 한정한다).
- `IngestDocumentCommand` 시그니처와 `retry_document_ingest`의 동기 HTTP 실행 방식, `delete_document`의 `ObjectId` 검증·HTTP 응답 계약은 변경하지 않는다.
- `public-front`와 `public-server` 저장소는 수정하지 않는다(현재 `public-front`에는 `SPEC-119`, `public-server`에는 `SPEC-128` 미커밋 작업이 남아 있어 충돌을 피한다).
- `QdrantVectorAdapter.scroll` 페이지네이션, `LLM` 캐시·시맨틱 캐시 무효화, `IngestRequestedConsumer`의 Kafka 메시지 파싱·스테이징 파일 삭제 정책은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/knowledge/repository.py`
  - `DocumentRepository.save_original_file`: `upload_from_stream`을 먼저 실행해 반환된 `new_file_id`를 받고, `try/except Exception` 안에서 `await self._delete_original_file(document_id, exclude_id=new_file_id)`를 호출한다. 구버전 삭제 실패 시 `document_id`와 `new_file_id`를 포함해 `logger.warning(..., exc_info=True)`를 남긴다. (GridFS의 `open_download_stream_by_name`은 기본 `revision=-1`로 가장 최근에 업로드된 리비전을 반환하므로, 구버전 정리가 지연되어도 최신 원본이 조회된다.)
  - `DocumentRepository._delete_original_file(self, document_id: str, exclude_id: Any | None = None) -> None`: `self._gridfs.find({"filename": document_id})` 순회 중 `exclude_id is not None and grid_out._id == exclude_id`이면 건너뛰고 나머지를 `self._gridfs.delete(grid_out._id)`로 삭제한다.
  - `DocumentRepository.remove`: `await self._delete_original_file(id)` 호출을 그대로 유지한다.
- `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`
  - `IngestDocumentUseCase.execute`: `try` 진입 전 `added_point_ids: list[str] = []`를 초기화하고 `await self._document_repo.save_original_file(...)`를 `try` 블록 내부로 이동한다.
  - `existing_point_id_set = set(existing_point_ids)`를 구한 뒤 `await self._vector_store.upsert(vector_docs)` 성공 직후 `ordered_new_point_ids = list(dict.fromkeys(_to_point_id(d.id) for d in vector_docs))`, `new_point_ids = set(ordered_new_point_ids)`, `added_point_ids = [pid for pid in ordered_new_point_ids if pid not in existing_point_id_set]`를 설정한다.
  - `except Exception as exc` 블록에서 `added_point_ids`가 비어 있지 않으면 `self._vector_store.delete_points_by_ids(added_point_ids)`를 `try/except`로 호출해 롤백하고, 실패 상태 갱신(`self._document_repo.update(failed)`) 역시 `try/except`로 감싸 보조 예외를 `logger.warning(..., exc_info=True)`로 남긴 뒤 원래 예외를 `raise`한다.
- `public-python-server/tests/unit/knowledge/test_document_repository.py`
  - 기존 선삭제 전제 테스트(`test_save_original_file_deletes_existing_then_uploads`, `test_save_original_file_removes_previous_version_first`)를 Upload-then-Delete 호출 순서 검증 및 `new_file_id` 제외 검증으로 갱신하고, 업로드 실패·구버전 정리 실패 케이스를 추가한다.
- `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py`
  - `save_original_file` 실패 시 상태 갱신, `upsert` 이후 `update(processed)` 및 `delete_points_by_ids(stale_ids)` 실패 시 신규 포인트 롤백, 청크 증가/유지·감소 경계 케이스, 롤백·상태 갱신 보조 예외 시 원래 예외 보존 테스트를 추가한다.
## 수용 기준 (Acceptance Criteria)
- Given GridFS에 `document_id="doc-1"`의 기존 원본 파일(`_id="old-1"`)이 저장되어 있을 때
  When `DocumentRepository.save_original_file("doc-1", b"new", "a.txt", "text/plain")`이 성공하고 `upload_from_stream`이 `"new-2"`를 반환하면
  Then `upload_from_stream`이 `find`·`delete`보다 먼저 호출되고, `delete`는 `"old-1"`에 대해서만 1회 호출되며 `"new-2"`는 삭제되지 않는다.
- Given GridFS에 `document_id="doc-1"`의 기존 원본 파일(`_id="old-1"`)이 저장되어 있을 때
  When `upload_from_stream` 도중 `RuntimeError("GridFS write failed")` 예외가 발생하면
  Then `find`와 `delete`는 호출되지 않고 기존 원본 파일 `"old-1"`이 그대로 보존되며, `RuntimeError("GridFS write failed")`가 호출자에게 전파된다.
- Given GridFS에 `document_id="doc-1"`의 기존 원본 파일(`_id="old-1"`)이 저장되어 있을 때 (경계 케이스)
  When `upload_from_stream`은 `"new-2"`를 반환하며 성공했으나 `delete("old-1")`에서 `RuntimeError("delete timeout")`이 발생하면
  Then `WARNING` 레벨 로그가 기록되고 예외는 전파되지 않으며, 새 원본 파일 `"new-2"`는 유지된 채 메서드가 정상 반환된다.
- Given 최초 신규 문서(`status="pending"`, `existing_point_ids=[]`) 인제스트 중 `save_original_file`이 `RuntimeError("disk full")`로 실패했을 때 (경계 케이스)
  When `IngestDocumentUseCase.execute`가 예외로 종료되면
  Then `document_repo.update`에 `status="failed"`, `chunk_count=0`, `error_message="disk full"`이 전달되어 `pending` 상태로 고착되지 않고, Qdrant `delete_points_by_ids`는 호출되지 않으며 원래 예외가 전파된다.
- Given 최초 신규 문서(`existing_point_ids=[]`)에서 청크 3개가 Qdrant에 `upsert`된 직후 `document_repo.update(processed)`가 `RuntimeError("mongo down")`으로 실패했을 때
  When `IngestDocumentUseCase.execute`가 예외로 종료되면
  Then `vector_store.delete_points_by_ids`가 방금 `upsert`된 3개 포인트 ID 목록으로 1회 호출되어 고아 벡터가 제거되고, 문서 실패 상태 갱신(`status="failed"`, `chunk_count=0`)이 시도된 뒤 `RuntimeError("mongo down")`이 전파된다.
- Given 기존 완료 문서(`status="processed"`, `chunk_count=2`, `existing_point_ids=[p0, p1]`)를 재색인하여 3개 청크(`[p0, p1, p2]`)를 `upsert`한 뒤 `document_repo.update(processed)`가 실패했을 때
  When `IngestDocumentUseCase.execute`가 예외로 종료되면
  Then `vector_store.delete_points_by_ids`는 새로 추가된 `[p2]`에 대해서만 호출되어 기존 `[p0, p1]`은 삭제되지 않고, 문서에는 `status="processed"`, `chunk_count=2`와 `error_message`가 `mark_reindex_failed`로 유지된다.
- Given 기존 완료 문서(`existing_point_ids=[p0, p1, p2]`)를 재색인하여 청크가 1개(`[p0]`)로 줄어들었고 `upsert` 성공 후 `delete_points_by_ids([p1, p2])`가 실패했을 때 (경계 케이스)
  When `IngestDocumentUseCase.execute`가 예외로 종료되면
  Then 새로 추가된 포인트가 없으므로 롤백용 `delete_points_by_ids`가 추가로 호출되지 않으며(총 1회), 문서는 `mark_reindex_failed`로 갱신되고 원래 예외가 전파된다.
- Given 신규 문서 `upsert` 이후 `document_repo.update(processed)`가 `RuntimeError("mongo write error")`로 실패하고, 이어진 롤백 `delete_points_by_ids`에서도 `ConnectionError("qdrant down")`이 발생했을 때 (경계 케이스)
  When `IngestDocumentUseCase.execute`가 예외로 종료되면
  Then 롤백 실패가 `WARNING` 로그로 기록되고 문서 실패 상태 갱신이 계속 시도되며, 최종적으로 `ConnectionError`가 아닌 원래 예외 `RuntimeError("mongo write error")`가 전파된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/repository.py:46-58` (`DocumentRepository.save_original_file`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/repository.py:74-76` (`DocumentRepository._delete_original_file`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:112-149` (`IngestDocumentUseCase.execute`)
- 관련 입구 라우터: `public-python-server/src/ai_service/knowledge/router.py:41-76` (`get_document_file`, `retry_document_ingest`)
- 관련 입구 컨슈머: `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:82-106` (`IngestRequestedConsumer._process`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/knowledge/repository.py:114-116` (`DocumentRepository.remove`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/knowledge/repository.py:133-134` (`_to_point_id`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/knowledge/repository.py:298-316` (`QdrantVectorAdapter.find_point_ids_by_document_id`, `QdrantVectorAdapter.delete_points_by_ids`)
- 관련 정의 및 기존 구현: `public-python-server/src/ai_service/knowledge/schemas.py:77-103` (`Document.mark_failed`, `Document.mark_reindex_failed`)
- 갱신 대상 단위 테스트: `public-python-server/tests/unit/knowledge/test_document_repository.py:30-62`
- 보강 대상 단위 테스트: `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py:128-146`
