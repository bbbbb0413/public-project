---
id: SPEC-133
title: 에이전틱 RAG 다회차 보강 시 누적 근거 청크 유지·보완 생성 유도 및 전체 누적 답변 비평 정합화
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---

## 배경 / 문제
제품 방향("답변을 믿을 수 있게 만든다")에 직접 맞닿아 있으며, 에이전틱 RAG의 실시간 토큰 스트리밍(SPEC-048), 다회차 검색 출처 누적(SPEC-060), 최종 반복 비평 및 근거 일치성 검증(SPEC-108·SPEC-129·SPEC-131)의 성과를 다회차 보강 루프에서 훼손하는 결함을 바로잡는다.

현재 Kafka 질의 진입점인 `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:158-170` (`AskRequestedConsumer._process`)는 복합 질의를 `AgenticAskUseCase.execute`로 처리하고, `:238-256`에서 모든 반복 회차에 걸쳐 방출된 토큰을 `collected`에 이어 붙여 단일 답변(`"".join(collected)`)과 누적 출처(`sources`), 최종 비평 신뢰도(`last_confidence`)로 세션에 영속화한다. 그러나 `AgenticAskUseCase` 내부의 다회차(`iteration >= 2`) 처리에는 다음 세 가지 정합성 결함이 남아 있다.

- **2회차 이상에서 이전 회차 검색 청크 유실**: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:93, 116-136` (`AgenticAskUseCase.execute`)는 출처 표시용 `accumulated_sources` 딕셔너리만 누적할 뿐, 실제 `SimilaritySearchResult` 청크 객체는 누적하지 않는다. 그 결과 `:145-147` (`_build_messages`)와 `:208-210` (`_critique_generator.generate`)에 직전 회차 검색 결과(`chunks`)만 단독으로 전달되어, 화면의 참고 문서 목록에는 1·2회차 출처가 모두 표시되는데도 정작 2회차 LLM 답변 생성과 비평은 1회차 근거를 전부 잃어버린다. 특히 2회차 보완 검색 결과가 0건(`chunks == []`)이면 `public-python-server/src/ai_service/rag/application/critique_generator_service.py:58-68` (`CritiqueGeneratorService.generate`)가 `not chunks` 가드에 걸려 1회차에 확보한 유효 근거를 무시하고 즉시 `confidence=0.0` 폴백을 반환한다.
- **이미 스트리밍된 1회차 답변과 단절된 2회차 중복·모순 생성**: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:142-147` (`AgenticAskUseCase.execute`)는 `iteration > 1`일 때 이전 회차 출력 여부와 무관하게 무조건 `"\n\n"`을 방출한 뒤, `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:297-332` (`AgenticAskUseCase._build_messages`)에 이전 회차 답변(`previous_answer`)이나 누락 항목(`last_missing`)을 전달하지 않고 원문 질문을 처음부터 다시 생성하게 한다. 이로 인해 이미 스트리밍된 1회차 답변 뒤에 모순되거나 중복된 전체 답변이 그대로 이어 붙고, 1회차가 빈 출력을 냈거나 2회차가 빈 출력을 내면 불필요한 선행·후행 `"\n\n"`이 남는다.
- **2회차 비평 대상과 실제 사용자 노출·저장 답변의 불일치 및 미마스킹 텍스트 전달**: `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:168-179, 207-210` (`AgenticAskUseCase.execute`)는 클라이언트에는 `masked_token`을 방출하면서 `collected`에는 마스킹 전 원문 `token`을 쌓고, 비평 호출 시에도 누적된 전체 답변이 아니라 해당 회차의 단독 조각(`raw`)과 해당 회차의 단독 `chunks`만 넘긴다. 따라서 1회차의 부정확·모순 서술이 앞부분에 그대로 남아 있어도 2회차 조각만 높게 평가되어 잘못된 고신뢰도(근거 검증 완료)로 판정될 수 있다.

## 요구사항
- [ ] `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py`의 `AgenticAskUseCase.execute`에서 출처 누적(`accumulated_sources`)과 동일한 키 `(c.metadata.document_id, c.metadata.chunk_index)`로 `SimilaritySearchResult` 청크를 누적 관리(`accumulated_chunks`)한다. 동일 키의 청크가 재검색되면 더 높은 `score`를 가진 청크로 갱신하고, 낮은 점수는 기존 청크를 유지한다.
- [ ] 매 회차의 `_build_messages` 호출과 `_critique_generator.generate` 호출에 현재 회차 단독 `chunks` 대신 누적 청크 목록(`accumulated_chunks.values()`를 `score` 내림차순으로 정렬한 리스트)을 전달한다. 2회차 보완 검색이 0건(`chunks == []`)을 반환해도 이전 회차에서 확보한 누적 청크가 유지되어야 한다.
- [ ] `AgenticAskUseCase.execute`의 토큰 스트리밍 루프에서 `collected`에 `masked_token`을 수집해 클라이언트 스트리밍·세션 저장 본문과 내부 누적 답변의 PII 마스킹 일관성을 맞추고, 각 회차에서 비어 있지 않은 출력이 생성된 경우 이를 `iteration_answers`에 누적한다.
- [ ] `AgenticAskUseCase.execute`에서 `iteration > 1` 구분자 `"\n\n"`은 이전 회차에 실제로 방출된 텍스트(`iteration_answers`)가 존재하고 현재 회차의 첫 번째 토큰이 실제로 방출되는 시점에만 지연 방출(lazy emit)한다. 1회차가 빈 출력이거나 2회차가 빈 출력인 경우 불필요한 선행·후행 `"\n\n"`을 방출하지 않는다.
- [ ] `AgenticAskUseCase._build_messages`에 선택적 키워드 매개변수 `previous_answer: str | None = None`, `missing_items: list[str] | None = None`을 추가한다(기본값 `None`으로 기존 호출 호환성 유지). `previous_answer`가 공백이 아닌 문자열로 주어지면 `system_content`의 `RAG_SECURITY_POLICY_CLAUSE` 앞쪽에 `[이전 답변 보완 지시]` 블록을 삽입하여 이미 전달된 이전 답변(`MAX_PREVIOUS_ANSWER_CHARS = 4000` 상한 절단)을 중복·모순 반복하지 말고 `missing_items` 중심으로 보완 이어쓰기를 하도록 지시한다. 대화 이력과 원문 사용자 메시지(`messages[1:]`) 구조 및 말미 `RAG_SECURITY_POLICY_CLAUSE`는 변경하지 않는다.
- [ ] `AgenticAskUseCase.execute`에서 `self._critique_generator.generate` 호출 시 현재 회차 조각(`raw`)이 아니라 `"\n\n".join(iteration_answers)`로 조합한 전체 누적 답변(`cumulative_answer`, 빈 출력 시 `""`)과 정렬된 누적 청크 목록(`accumulated_chunk_list`)을 전달한다.
- [ ] 기존 테스트(`test_agentic_ask_use_case.py` 및 `test_agentic_ask_*.py`)가 모두 회귀 없이 통과하도록 1회차 동작, 진행 이벤트 페이로드, 예산 소진(`is_resource_exhausted` / `isBudgetExhausted`), `messages[1:]` 구조를 그대로 유지한다.
- [ ] 신규 또는 보강 단위 테스트(`public-python-server/tests/unit/rag/test_agentic_ask_multi_iteration_alignment.py`)를 작성하여 다회차 청크 누적·최고점 갱신·2회차 0건 검색 보존, 2회차 보완 지시 시스템 프롬프트 주입 및 상한 절단, 지연 `"\n\n"` 구분자, 전체 누적 답변 + 누적 청크 비평 전달, PII 마스킹 일관성을 검증한다.

## 비요구사항 (Out of scope)
- SSE 스트림 프로토콜에 답변 초기화·교체(`reset`/`replace`) 이벤트를 신설하거나 `public-front`·`public-server` 저장소를 수정하지 않는다(기존 SPEC-048 토큰 스트리밍 계약 유지 및 대기 중인 프론트 스펙 SPEC-119~124와의 충돌 방지).
- `CritiqueGeneratorService`, `QueryRefinerService`, `HybridSearchUseCase`, `AskUseCase`, `AskRequestedConsumer`의 시그니처와 동작은 변경하지 않는다.
- `SecretPiiScanner`, `RagContentValidator`, `RAG_SECURITY_POLICY_CLAUSE` 문구 자체 및 하이브리드 검색·리랭킹 알고리즘·DB 스키마는 변경하지 않는다.

## 백엔드
### 수정 대상 파일
- `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py` (`AgenticAskUseCase`)
  - 상수 추가: `MAX_PREVIOUS_ANSWER_CHARS = 4000`.
  - `execute`:
    - `accumulated_chunks: dict[tuple[str, int], SimilaritySearchResult] = {}`와 `iteration_answers: list[str] = []` 상태를 추가한다.
    - 매 회차 검색 결과 `chunks`를 `accumulated_sources`와 동일한 키 `(c.metadata.document_id, c.metadata.chunk_index)`로 `accumulated_chunks`에 병합한다(신규 키 추가, 기존 키는 `c.score > existing.score`일 때만 교체).
    - `accumulated_chunk_list = sorted(accumulated_chunks.values(), key=lambda c: c.score, reverse=True)`를 구성해 `_build_messages`와 `_critique_generator.generate`에 공통 전달한다.
    - `previous_answer = "\n\n".join(iteration_answers)`를 생성해 `iteration > 1`이고 `previous_answer`가 비어 있지 않을 때 `_build_messages(..., previous_answer=previous_answer, missing_items=last_missing)`로 전달한다.
    - 스트리밍 루프에서 `needs_separator = bool(iteration_answers)` 플래그로 첫 토큰 방출 직전에만 `"\n\n"`을 1회 방출하고, `collected.append(masked_token)`으로 마스킹된 토큰을 수집한다.
    - 스트리밍 종료 후 `masked_raw = "".join(collected)`가 비어 있지 않으면 `iteration_answers.append(masked_raw)`를 기록하고, `cumulative_answer = "\n\n".join(iteration_answers)`를 `_critique_generator.generate(search_question, cumulative_answer, accumulated_chunk_list, tenant)`에 전달한다.
  - `_build_messages`:
    - 선택적 매개변수 `previous_answer: str | None = None`, `missing_items: list[str] | None = None`을 추가한다.
    - `previous_answer`가 공백이 아닌 문자열이면 `MAX_PREVIOUS_ANSWER_CHARS`를 초과할 때 안전하게 절단(`"..."`)하고, `missing_items`가 있을 때 누락 항목 목록을 포함한 `[이전 답변 보완 지시]` 섹션을 `resolved_prompt.render(...)` 뒤이자 `RAG_SECURITY_POLICY_CLAUSE` 앞에 붙인다.

### 테스트 추가·검증 대상
- `public-python-server/tests/unit/rag/test_agentic_ask_multi_iteration_alignment.py` (신규)
  - 1회차(`doc-A`, 0.75) -> 2회차(`doc-A` 0.88 갱신 + `doc-B` 0.80 신규) -> 3회차(`chunks=[]`) 시나리오에서 2·3회차 `_build_messages` 컨텍스트와 `_critique_generator.generate` 청크 인자에 `doc-A(0.88)`, `doc-B(0.80)`가 점수 내림차순으로 모두 유지되는지 검증.
  - 2회차 LLM 호출의 `messages[0]`(`system`)에 `[이전 답변 보완 지시]`, 1회차 마스킹된 답변, `last_missing` 항목이 `RAG_SECURITY_POLICY_CLAUSE` 앞에 포함되고, `messages[1:]`는 대화 이력 + 원문 질문 구조를 유지하며, 1회차 호출에는 보완 지시 블록이 포함되지 않는지 검증.
  - 1회차 답변 `"1차 답변"` + 2회차 답변 `"2차 보완"` 스트리밍 시 2회차 `_critique_generator.generate`의 두 번째 인자(`answer`)가 `"1차 답변\n\n2차 보완"` 전체 누적 답변으로 전달되는지 검증.
  - 경계 케이스: 1회차 빈 출력 후 2회차 정상 출력 시 선행 `"\n\n"`이 방출되지 않는지, 1회차 정상 출력 후 2회차 빈 출력 시 후행 `"\n\n"`이 방출되지 않는지, `previous_answer`가 `MAX_PREVIOUS_ANSWER_CHARS`를 초과할 때 안전 절단되는지, 1회차에 PII가 포함된 경우 2회차 프롬프트와 비평 인자 모두 마스킹된 텍스트만 받는지 검증.

## 수용 기준 (Acceptance Criteria)
- Given 1회차 검색에서 `doc-A(chunk 0, score 0.75)`를 찾고 비평 미충족으로 2회차에 `doc-B(chunk 1, score 0.85)`를 찾은 에이전틱 RAG 실행에서
  When 2회차 답변 생성과 비평이 실행되면
  Then `LlmGatewayService.stream`의 시스템 컨텍스트와 `CritiqueGeneratorService.generate`의 청크 인자에 `doc-B(0.85)`와 `doc-A(0.75)` 두 청크가 모두 점수 내림차순으로 포함된다.
- Given 1회차에서 `doc-A`를 확보했으나 2회차 보완 검색 결과가 빈 리스트(`chunks=[]`)인 경계 케이스에서
  When 2회차 답변 생성과 비평이 실행되면
  Then 1회차 누적 청크 `doc-A`가 유실되지 않고 `_build_messages`와 `CritiqueGeneratorService.generate`에 그대로 전달된다.
- Given 1회차에서 `"1차 요약 답변"`이 스트리밍되고 비평 결과 `missing=["해지 위약금"]`으로 2회차 보강이 진행될 때
  When 2회차 LLM 호출과 2회차 비평이 실행되면
  Then 2회차 시스템 프롬프트에는 `[이전 답변 보완 지시]`·`"1차 요약 답변"`·`"해지 위약금"`이 `RAG_SECURITY_POLICY_CLAUSE` 앞에 포함되고, 2회차 `CritiqueGeneratorService.generate`에는 2회차 조각 단독이 아니라 `"1차 요약 답변\n\n<2회차 답변>"` 전체 누적 답변이 전달된다.
- Given 1회차 LLM 스트림이 빈 문자열(0토큰)을 반환하고 2회차에서 `"보완 답변"`을 생성하는 경계 케이스, 또는 1회차 `"1차 답변"` 후 2회차가 빈 문자열을 반환하는 경계 케이스에서
  When `AgenticAskUseCase.execute` 스트림을 끝까지 소비하면
  Then 출력 텍스트에 불필요한 선행 또는 후행 `"\n\n"`이 포함되지 않는다.
- Given 1회차 답변에 전화번호 등 PII(`010-1234-5678`)가 포함되어 스트리밍 중 마스킹된 경우
  When 1회차 비평과 2회차 보완 생성 프롬프트가 구성되면
  Then 비평 인자와 2회차 `[이전 답변 보완 지시]`의 이전 답변 본문에는 원문 PII 대신 마스킹된 토큰(`[REDACTED_KR_PHONE]`)이 전달된다.
- Given 1회차에서 `Critique.is_satisfied`를 즉시 충족해 단일 반복으로 종료되는 정상 케이스에서
  When `AgenticAskUseCase.execute`가 실행되면
  Then 시스템 프롬프트에 `[이전 답변 보완 지시]`가 포함되지 않고 기존 진행 이벤트 순서(`searching -> generating -> critiquing -> 최종 critiquing`)와 출력 형식이 동일하게 유지된다.

## 참고
- 고쳐야 할 자리(핵심 유스케이스):
  - `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:93, 116-136` (`AgenticAskUseCase.execute` — 출처 누적 대비 청크 누적 누락)
  - `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:142-147` (`AgenticAskUseCase.execute` — 무조건 `"\n\n"` 방출 및 단독 `chunks`·이전 답변 누락)
  - `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:168-179, 207-210` (`AgenticAskUseCase.execute` — 미마스킹 `collected` 및 단독 회차 비평)
  - `public-python-server/src/ai_service/rag/application/agentic_ask_use_case.py:297-332` (`AgenticAskUseCase._build_messages` — 보완 지시 프롬프트 미지원)
- 관련 입구 및 호출 계약:
  - `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:158-170, 238-256` (`AskRequestedConsumer._process`)
  - `public-python-server/src/ai_service/rag/application/critique_generator_service.py:58-68` (`CritiqueGeneratorService.generate`)
- 관련 기존 테스트:
  - `public-python-server/tests/unit/rag/test_agentic_ask_use_case.py:136-220, 658-757, 845-918`
