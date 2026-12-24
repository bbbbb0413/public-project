---
id: SPEC-142
title: 지식베이스 문서 인제스트 비블로킹 텍스트 추출·취소 감지 및 Qdrant 스크롤 페이지네이션 보강
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향 아래, 문서 업로드 SSE 진행률(SPEC-034), 색인 청크 열람 모달(SPEC-083), 재색인 청크 유실 방지·원본 안전 교체·벡터 롤백(SPEC-113·136), 한글 파일명 다운로드 및 삭제 안전성(SPEC-139), RAG 질의 조기 취소 감지(SPEC-137)를 차례로 배송해 왔다. 이 개선은 RAG 답변 근거의 원천인 지식베이스 문서 인제스트와 Qdrant 청크 조회 경로에 남아 있는 이벤트 루프 블로킹·잡 취소 미감지·대용량 스크롤 절단 결함을 바로잡아, 문서 적재 중에도 RAG 답변 응답성을 지키고 취소·대용량 문서의 근거 무결성을 보장한다.
현재 지식베이스 인제스트 진입점인 `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:70-106` (`IngestRequestedConsumer._handle_record`, `IngestRequestedConsumer._process`)와 재인제스트 입구 `public-python-server/src/ai_service/knowledge/router.py:105-126` (`retry_document_ingest`), 청크 목록 조회 입구 `public-python-server/src/ai_service/knowledge/router.py:86-89` (`list_chunks`) 뒤에는 세 가지 결함이 남아 있다.
첫째, `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:123-128` (`IngestDocumentUseCase.execute`)가 `self._extract_text(command.content, command.mime_type)` (`public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:350-355`, `IngestDocumentUseCase._extract_text`)를 `asyncio` 이벤트 루프에서 동기적으로 직접 실행한다. `application/pdf` 문서는 `PdfReader(io.BytesIO(content))`로 전체 페이지 텍스트를 CPU 집약적으로 파싱하므로, 대용량 PDF 업로드나 재시도가 진행되는 동안 동일 프로세스의 모든 동시 RAG 질의 처리, SSE 토큰 발행, 세션 조회, 헬스체크가 이벤트 루프 레벨에서 블로킹된다.
둘째, 게이트웨이 취소 입구 `public-server/apps/gateway/src/ai/job/job.controller.ts:95-113` (`JobController.cancelJob`, `DELETE /ai/jobs/:jobId`)는 RAG 질의와 문서 인제스트 잡 모두에 대해 Redis `job:{jobId}:cancelled` 플래그를 기록하지만, RAG 컨슈머(`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:131-147`, `AskRequestedConsumer._process`)와 달리 `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:82-106` (`IngestRequestedConsumer._process`)와 `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:95-182, 207-281` (`IngestDocumentUseCase.execute`, `IngestDocumentUseCase._build_vector_docs`)는 취소 플래그를 전혀 확인하지 않는다. 그 결과 취소된 문서 업로드 잡도 PDF 추출·임베딩 API 호출·Qdrant 벡터 업서트까지 끝까지 실행되어 불필요한 외부 API 비용을 발생시키고, 사용자가 중단한 문서가 지식베이스에 적재되어 RAG 검색 근거를 오염시킨다.
셋째, `public-python-server/src/ai_service/knowledge/repository.py:38, 262-327` (`_SCROLL_PAGE_LIMIT`, `QdrantVectorAdapter.find_by_parent_chunk_ids`, `QdrantVectorAdapter.find_chunks_by_document_id`, `QdrantVectorAdapter.find_point_ids_by_document_id`)의 세 `scroll` 메서드가 모두 `records, _ = await self._client.scroll(...)`로 단 1회만 호출하고 `next_page_offset` 커서를 버린다. 청크 수가 페이지 상한(`10,000`건)을 넘거나 Qdrant가 복수 페이지로 분할 응답하는 대용량 문서에서는 (1) 청크 열람 모달(`list_chunks`)과 부모 청크 조회가 뒷부분 청크를 조용히 누락하고, (2) SPEC-113·136 재색인 시 `find_point_ids_by_document_id`가 첫 페이지 이후의 기존 포인트 ID를 놓쳐 구버전 잔여 청크(`stale_ids`)가 Qdrant에 영구 잔류하며 RAG 답변 근거를 오염시킨다.
## 요구사항
- [ ] `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`에 인제스트 취소를 나타내는 전용 예외 클래스 `IngestCancelledError(Exception)`와 취소 확인 콜백 타입(`CancelCheckCallback = Callable[[], bool | Awaitable[bool]]`)을 정의하고 모듈 `__all__`에 노출한다.
- [ ] `IngestDocumentUseCase.execute` (`:95-182`)에서 `self._extract_text(command.content, command.mime_type)` 호출을 `await asyncio.to_thread(self._extract_text, command.content, command.mime_type)`로 오프로딩하여 PDF 텍스트 추출 중 이벤트 루프가 블로킹되지 않도록 한다.
- [ ] `IngestDocumentUseCase.execute`에 선택적 매개변수 `is_cancelled: CancelCheckCallback | None = None`을 추가(기존 2인자 호출과 100% 호환)하고, 비동기/동기 콜백을 모두 안전하게 처리하는 헬퍼 `_check_cancelled(is_cancelled)`를 구현한다(취소 조회 콜백 자체 예외는 경고 로그 후 `False` 폴백, `asyncio.CancelledError`는 재전파).
- [ ] `IngestDocumentUseCase.execute` 및 `_build_vector_docs` (`:207-281`)의 주요 구간에서 취소 여부를 검사하고 취소 감지 시 `IngestCancelledError`를 발생시킨다.
  - 진입 직후(`find_by_id`/`persist`/`save_original_file` 이전) 취소 시 DB 문서 생성 및 GridFS 저장 없이 즉시 `IngestCancelledError`를 발생시킨다.
  - `extract` 직전·직후(`await asyncio.to_thread(self._extract_text, ...)` 완료 후) 취소 시 청킹·임베딩·벡터 업서트를 실행하지 않고 중단한다.
  - `_build_vector_docs`의 컨텍스트 프리픽스 생성 루프와 부모 청크별 임베딩 루프 매 반복 시작 전에 취소를 확인하여 남은 청크의 외부 LLM/임베딩 API 호출을 즉시 중단한다.
  - Qdrant `upsert` 직전에 취소를 확인하여 취소된 문서의 벡터가 Qdrant에 적재되지 않도록 보장한다.
- [ ] `IngestDocumentUseCase.execute`에서 문서 영속화 이후 `IngestCancelledError`가 발생한 경우의 상태 처리를 명확히 분리한다.
  - 기존 문서가 이미 완료 상태(`was_processed == True`, 재색인 경로)였던 경우 기존 `status="processed"`, `chunk_count`, `error_message`와 Qdrant 벡터를 전혀 변경하지 않고 `IngestCancelledError`를 재전파한다.
  - 신규 문서 또는 실패 문서(`was_processed == False`)였던 경우 MongoDB 문서가 영구 `pending` 상태로 고착되지 않도록 `document.mark_failed("문서 인제스트가 취소되었습니다.")`로 상태를 갱신(갱신 실패 시 경고 로그 격리)한 뒤, 캐시 무효화 없이 `IngestCancelledError`를 재전파한다.
- [ ] `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py`의 `IngestRequestedConsumer._process` (`:82-106`)에서 `AskRequestedConsumer._process`와 동일한 Redis 키(`job:{job_id}:cancelled`) 기반 `check_cancelled()` 콜백(예외 시 경고 로그 후 `False` 폴백, 1회 감지 후 `was_cancelled` 래치)을 구성한다.
  - 스테이징 파일 조회(`self._redis.get(self._file_key(message.job_id))`) 전에 `await check_cancelled()`가 참이면 파일 조회·디코딩 및 `ingest_use_case.execute`를 건너뛰고 즉시 `publish_done(message.job_id, {"isCancelled": True})`를 발행한 뒤 반환한다(`_handle_record`의 `finally` 스테이징 파일 정리는 정상 실행).
  - `ingest_use_case.execute` 호출 시 `is_cancelled=check_cancelled`를 전달하고, `IngestCancelledError`를 포착하면 `error` 이벤트 대신 `publish_done(message.job_id, {"isCancelled": True})`를 발행한 뒤 정상 종료한다.
- [ ] `public-python-server/src/ai_service/knowledge/repository.py`의 `QdrantVectorAdapter`에 `next_page_offset`이 `None`이 될 때까지 반복 조회하는 공통 페이지네이션 헬퍼 `_scroll_all`을 추가하고, `find_by_parent_chunk_ids` (`:262-285`), `find_chunks_by_document_id` (`:287-305`), `find_point_ids_by_document_id` (`:317-327`) 세 메서드 모두에 적용한다.
  - 첫 페이지 호출 시에는 `offset` 키워드 인자를 생략하고, 후속 페이지(`next_offset is not None`)에서만 `offset=next_offset`을 전달하여 기존 단일 페이지 호출 계약과 100% 하위 호환성을 유지한다.
  - 동일한 `next_offset`이 반복 반환되는 비정상 응답에 대해 `seen_offsets` 가드로 무한 루프를 차단하고 `WARNING` 로그 후 현재까지 수집한 레코드를 반환한다.
- [ ] 단위 테스트를 신설·보강하여 (1) PDF 추출의 `asyncio.to_thread` 오프로딩 및 동시 코루틴 비블로킹 동작, (2) `IngestDocumentUseCase.execute`의 진입 전·추출 후·임베딩 루프 중간·업서트 직전 취소 감지 및 `was_processed=False`/`True`별 상태 보존·벡터 미적재·캐시 미무효화, (3) 취소 콜백 예외 폴백 및 `asyncio.CancelledError` 비삼킴 전파, (4) `IngestRequestedConsumer._process`의 시작 전 취소·실행 중 `IngestCancelledError` 포착 시 `done({"isCancelled": True})` 발행·Redis 취소 조회 실패 폴백·`finally` 스테이징 키 정리, (5) `QdrantVectorAdapter` 세 메서드의 다중 페이지 `next_page_offset` 순회·빈 결과·반복 오프셋 무한 루프 방지를 모두 검증한다.
## 비요구사항 (Out of scope)
- `public-front` 및 `public-server` 저장소는 수정하지 않는다(현재 로컬 워크스페이스에 `public-front` SPEC-119·`public-server` SPEC-128 미커밋 변경이 남아 있어 충돌을 피하며, 게이트웨이 `DELETE /ai/jobs/:jobId`와 SSE `done` 릴레이는 이미 `job:{jobId}:cancelled` 및 `done` 페이로드를 지원한다).
- `IngestRequestedConsumer`의 손상 JSON 격리·예외 메시지 정제(SPEC-126 범위)나 Kafka `enable_auto_commit` 설정은 변경하지 않는다.
- `DocumentStatus` 열거형(`"pending" | "processed" | "failed"`) 스키마 변경, MongoDB·Qdrant 컬렉션 구조 변경, 결정적 UUID 포인트 ID 규칙(`_to_point_id`), SPEC-136 원본 파일 교체·벡터 롤백 규칙, `RagContentValidator` 보안 규칙은 변경하지 않는다.
- `IngestDocumentUseCase._generate_contextual_prefix`의 `LlmGatewayService` 이관, 문서 재시도(`POST /knowledge/documents/{id}/retry`)의 비동기 Kafka 잡 전환, 인제스트 진행률 세분화(청크별 퍼센트 이벤트 발행)는 기존 4단계 진행률 계약(SPEC-034)과 충돌을 피하기 위해 이번 범위에서 제외한다.
## 백엔드
- `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py`
  - `import asyncio`, `import inspect` 추가 및 타입 별칭 `CancelCheckCallback = Callable[[], bool | Awaitable[bool]]`, 예외 클래스 `IngestCancelledError(Exception)` 정의(`__all__`에 `CancelCheckCallback`, `IngestCancelledError`, `IngestDocumentUseCase` 노출).
  - 정적/내부 헬퍼 `_check_cancelled(callback: CancelCheckCallback | None) -> bool`: `callback is None`이면 `False`, 호출 결과가 awaitable이면 `await`, `asyncio.CancelledError`는 재전파하고 일반 `Exception`은 `logger.warning(..., exc_info=True)` 후 `False` 반환.
  - `IngestDocumentUseCase.execute(self, command: IngestDocumentCommand, on_progress: Callable[[str, int], Awaitable[None]] | None = None, is_cancelled: CancelCheckCallback | None = None) -> Document`:
    - 진입 직후 `if await self._check_cancelled(is_cancelled): raise IngestCancelledError("문서 인제스트가 취소되었습니다.")` 검사.
    - `save_original_file` 이후 `extract` 직전 취소 검사, `raw_text = await asyncio.to_thread(self._extract_text, command.content, command.mime_type)` 호출, 직후 취소 검사.
    - `self._build_vector_docs(..., on_progress=on_progress, is_cancelled=is_cancelled)` 호출.
    - `on_progress("index", 90)` 및 `self._vector_store.upsert(vector_docs)` 직전 취소 검사.
    - `except IngestCancelledError:` 블록을 `except Exception as exc:` 앞에 배치하여 `was_processed`가 `False`일 때만 `document.mark_failed("문서 인제스트가 취소되었습니다.")`로 갱신 시도(예외 격리) 후 재전파하고, `was_processed`가 `True`일 때는 기존 문서를 건드리지 않고 그대로 재전파한다.
  - `IngestDocumentUseCase._build_vector_docs`: `is_cancelled: CancelCheckCallback | None = None` 선택 매개변수 추가, `contextual_embeddings_enabled` 루프와 부모 청크 임베딩 루프 각 반복 진입 시 취소 검사 수행.
- `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py`
  - `IngestCancelledError` 임포트 및 `_cancel_key(job_id: str) -> str` (`f"job:{job_id}:cancelled"`) 추가.
  - `IngestRequestedConsumer._process`:
    - `was_cancelled = False` 래치와 Redis 조회 예외 Fail-Open 폴백을 갖춘 `check_cancelled()` 정의.
    - 시작 직후 `if await check_cancelled():` 분기에서 `logger.info` 기록 후 `await self._publisher.publish_done(message.job_id, {"isCancelled": True})` 발행 및 반환.
    - `self._composition.ingest_use_case.execute(..., on_progress=on_progress, is_cancelled=check_cancelled)` 호출을 `try ... except IngestCancelledError:`로 감싸 취소 시 `logger.info` 후 `publish_done(message.job_id, {"isCancelled": True})` 발행 및 반환.
- `public-python-server/src/ai_service/knowledge/repository.py`
  - `QdrantVectorAdapter._scroll_all(self, scroll_filter: Filter, *, with_payload: bool, with_vectors: bool | None = None) -> list[Any]` 추가:
    - 첫 호출에는 `offset`을 넘기지 않고 `next_offset`이 `None`이 아닌 동안 `offset=next_offset`으로 반복 호출하며 `seen_offsets` 집합으로 동일 오프셋 재등장 시 경고 로그 후 중단한다.
  - `find_by_parent_chunk_ids`, `find_chunks_by_document_id`, `find_point_ids_by_document_id`가 각각 `_scroll_all`을 사용해 전체 페이지 레코드를 누락 없이 수집하도록 수정한다.
- 단위 테스트
  - `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py`:
    - PDF 텍스트 추출이 `asyncio.to_thread`를 통해 워커 스레드에서 실행되어 다른 동시 `asyncio` 태스크 진행을 블로킹하지 않음을 검증.
    - 진입 전 취소(DB `persist`/`save_original_file` 미호출), 추출 직후 취소(임베딩·업서트 미호출, 신규 문서 `failed` 및 취소 메시지 갱신), 다중 청크 임베딩 중간(예: 2번째 부모 청크 전) 취소(잔여 임베딩 중단·업서트 미호출·캐시 미무효화), 업서트 직전 취소 검증.
    - 기존 `status="processed"` 문서 재색인 중 취소 시 `document_repo.update` 미호출·기존 완료 상태 및 벡터 보존 검증.
    - `is_cancelled` 콜백이 일반 예외를 던지면 경고 로그 후 정상 진행하고, `asyncio.CancelledError`는 그대로 전파됨을 검증.
  - `public-python-server/tests/unit/knowledge/test_ingest_requested_consumer.py`:
    - 기존 테스트의 `redis_mock.get`을 키별 응답(`ai:job:{id}:file` vs `job:{id}:cancelled`)으로 정비하고 `fake_execute`가 `is_cancelled=None`을 수용하도록 갱신.
    - 시작 전 `job:{id}:cancelled` 설정 시 파일 조회·`execute` 생략, `done({"isCancelled": True})` 발행, `error` 미발행, `_handle_record` `finally`에서 스테이징 파일 키 삭제 검증.
    - 실행 중 `IngestCancelledError` 발생 시 `done({"isCancelled": True})` 발행 및 `error` 미발행 검증.
    - Redis 취소 키 조회 실패 시 경고 로그 후 정상 인제스트 계속 진행 검증.
  - `public-python-server/tests/unit/knowledge/test_qdrant_vector_adapter.py`:
    - `find_point_ids_by_document_id`, `find_chunks_by_document_id`, `find_by_parent_chunk_ids` 각각에서 다중 페이지(`next_page_offset` 2~3페이지 후 `None`) 전량 수집 및 청크 인덱스 오름차순 정렬 유지 검증.
    - `find_by_parent_chunk_ids([])` 빈 입력 즉시 `[]` 반환 및 미호출 검증.
    - 비정상 서버가 동일 `next_page_offset`을 반복 반환할 때 무한 루프 없이 경고 로그 후 수집 결과 반환 검증.
## 수용 기준 (Acceptance Criteria)
- Given `IngestDocumentUseCase.execute`에 PDF 바이너리(`mime_type="application/pdf"`)가 전달되고 `_extract_text`가 블로킹 작업을 수행할 때
  When `execute`와 다른 경량 `asyncio` 코루틴이 동시에 실행되면
  Then `_extract_text`가 `asyncio.to_thread`로 오프로딩되어 동시 코루틴이 텍스트 추출 완료를 기다리지 않고 먼저 실행되며, 추출된 텍스트는 기존과 동일하게 청킹·임베딩·색인된다.
- Given `IngestRequestedConsumer._handle_record` 실행 시 Redis에 `job:{jobId}:cancelled = "1"`이 이미 기록되어 있을 때(경계 케이스)
  When `_handle_record`가 메시지를 처리하면
  Then `ingest_use_case.execute`와 스테이징 파일 조회(`redis.get("ai:job:{jobId}:file")`)가 호출되지 않고, `done` 이벤트(`{"isCancelled": true}`)만 발행되며 `error` 이벤트는 발행되지 않고 `finally`에서 `ai:job:{jobId}:file` 키 삭제가 수행된다.
- Given 신규 문서 인제스트 중 다중 부모 청크 임베딩 루프의 2번째 청크 직전에 `is_cancelled()`가 `True`로 전환될 때
  When `IngestDocumentUseCase.execute` 및 `IngestRequestedConsumer._process`가 실행되면
  Then 잔여 청크에 대한 `embedding_provider.embed` 호출과 `vector_store.upsert`, 캐시 무효화가 모두 중단되고, 신규 문서는 `status="failed"`, `error_message="문서 인제스트가 취소되었습니다."`로 갱신되며, 컨슈머는 `error` 대신 `done` 이벤트(`{"isCancelled": true}`)를 발행한다.
- Given 이미 `status="processed"`, `chunk_count=5`인 기존 문서를 재색인(`command.document_id` 지정)하는 도중 `is_cancelled()`가 `True`로 전환될 때(경계 케이스)
  When `IngestDocumentUseCase.execute`가 `IngestCancelledError`로 중단되면
  Then `vector_store.upsert`, `vector_store.delete_points_by_ids`, `document_repo.update`가 모두 호출되지 않아 기존 완료 문서와 Qdrant 벡터가 그대로 보존된다.
- Given `IngestRequestedConsumer._process`에서 `redis.get("job:{jobId}:cancelled")`가 일시적 `ConnectionError`를 발생시킬 때(경계 케이스)
  When 인제스트 잡이 실행되면
  Then `WARNING` 로그만 기록하고 취소되지 않은 것으로 간주(Fail-Open)하여 문서 인제스트와 `done({"documentId": ..., "chunkCount": ...})` 발행을 정상 완료한다.
- Given `QdrantVectorAdapter`의 `find_point_ids_by_document_id`, `find_chunks_by_document_id`, `find_by_parent_chunk_ids` 호출 시 Qdrant `scroll`이 1페이지(`next_offset="page-2"`)와 2페이지(`next_offset=None`)로 분할 응답할 때
  When 각 조회 메서드가 완료되면
  Then 1페이지 호출에는 `offset` 없이, 2페이지 호출에는 `offset="page-2"`로 순회하여 두 페이지의 모든 포인트 ID 또는 청크(청크 인덱스 오름차순 정렬)를 누락 없이 반환한다.
- Given `QdrantVectorAdapter._scroll_all` 호출 중 Qdrant `scroll`이 동일한 `next_offset="stuck-cursor"`를 연속 2회 반환할 때(경계 케이스)
  When 페이지네이션 루프가 실행되면
  Then 무한 루프에 빠지지 않고 `WARNING` 로그를 기록한 뒤 수집된 레코드를 안전하게 반환한다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/application/ingest_document_use_case.py:95-182, 207-281, 350-355` (`IngestDocumentUseCase.execute`, `IngestDocumentUseCase._build_vector_docs`, `IngestDocumentUseCase._extract_text`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/infrastructure/messaging/ingest_requested_consumer.py:70-106` (`IngestRequestedConsumer._handle_record`, `IngestRequestedConsumer._process`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/knowledge/repository.py:38, 262-327` (`_SCROLL_PAGE_LIMIT`, `QdrantVectorAdapter.find_by_parent_chunk_ids`, `QdrantVectorAdapter.find_chunks_by_document_id`, `QdrantVectorAdapter.find_point_ids_by_document_id`)
- 관련 진입점(지식베이스 HTTP 라우터): `public-python-server/src/ai_service/knowledge/router.py:86-89, 105-126` (`list_chunks`, `retry_document_ingest`)
- 관련 진입점(게이트웨이 잡 취소): `public-server/apps/gateway/src/ai/job/job.controller.ts:95-113` (`JobController.cancelJob`)
- 관련 기존 구현(RAG 질의 취소 감지 패턴): `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:131-147` (`AskRequestedConsumer._process`)
- 관련 기존 구현(동기 SDK 스레드 오프로딩 패턴): `public-python-server/src/ai_service/knowledge/infrastructure/providers/google_embedding_provider.py:30-37` (`GoogleEmbeddingProvider._embed_one`)
- 관련 기존 테스트: `public-python-server/tests/unit/knowledge/test_ingest_document_use_case.py:1-120`, `public-python-server/tests/unit/knowledge/test_ingest_requested_consumer.py:1-115`, `public-python-server/tests/unit/knowledge/test_qdrant_vector_adapter.py:1-59`
