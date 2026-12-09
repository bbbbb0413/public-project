---
id: SPEC-127
title: LLM 부분 스트리밍 실패 시 폴백 응답 오염 방지 및 서킷 브레이커 주 모델·half-open 상태 노출
status: done
targets: [python-server]
stages: [backend, qa]
priority: normal
---
## 배경 / 문제
이 제품은 올려 둔 문서를 근거로 질문에 답하며 "답변을 믿을 수 있게 만든다"는 이번 분기 제품 방향을 따르고 있다. 이 개선은 모든 RAG 답변이 통과하는 LLM 게이트웨이 스트리밍 경로에서 중도 실패 시 두 모델의 출력이 한 답변 안에 이어붙는 응답 오염을 차단하고, 이미 배송된 관리자 서킷 브레이커 모니터링(SPEC-040)에서 주 모델과 `half-open` 상태가 누락되는 결함을 바로잡아 답변의 신뢰성과 모델 장애 가시성을 확보한다.
현재 `public-python-server`의 LLM 게이트웨이에는 이미 배송된 스트리밍 답변·인라인 에러 복구(SPEC-073)·서킷 브레이커 상태 배지(SPEC-040)의 성과를 훼손하는 네 가지 결함이 존재한다.
첫째, `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py:28-53` (`FallbackService.stream_with_fallback`)에서 1차 모델이 이미 토큰을 일부 스트리밍(`yield`)한 뒤 네트워크·공급자 오류로 스트림이 끊기면, `except Exception` 블록(`fallback_service.py:49-51`)이 예외를 삼키고 다음 폴백 모델을 새로 호출한다. 그 결과 1차 모델의 미완성 문장 바로 뒤에 2차 모델의 새 응답이 그대로 이어붙어 정상 완료(`done`)로 전달되며, 사용자는 두 모델의 텍스트가 뒤섞인 오염된 답변을 신뢰할 수 있는 정상 답변으로 오인하게 된다. 이미 클라이언트에 토큰이 1개 이상 방출된 이후의 실패는 폴백으로 이어붙이지 않고 서킷 브레이커 실패를 기록한 뒤 예외를 전파해야, 컨슈머(`public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:84-93`, `AskRequestedConsumer._handle_record`)와 프론트엔드(SPEC-073)가 기존에 수신된 부분 텍스트를 보존한 채 인라인 에러 안내와 재시도를 제공할 수 있다.
둘째, `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py:34-63` (`LlmGatewayService.stream`)에서 `attempted_models`가 토큰을 성공적으로 yield한 모델만 `set`에 기록하므로, 1차 모델이 호출 시작 단계에서 실패하고 2차 모델로 폴백 성공했을 때 1차 실패 모델이 `attempted_models`에서 누락되고 시도 순서도 유실된다. 또한 같은 메서드의 `llm_gateway_service.py:50`에서 `completion_tokens += 1`로 실제 텍스트 길이가 아닌 스트리밍 청크 횟수를 세고 있어, 같은 파일 `llm_gateway_service.py:18, 39-41`에서 `APPROX_CHARS_PER_TOKEN = 4`로 계산하는 `prompt_tokens` 추정 기준과 일관성이 어긋난다.
셋째, `public-python-server/src/ai_service/llm_gateway/router.py:29-40` (`get_breaker_statuses`)는 게이트웨이 프록시(`public-server/apps/gateway/src/ai/proxy/llm-gateway-proxy.controller.ts:25-29`, `LlmGatewayProxyController.getBreakerStatuses`)와 관리자 모니터링 화면(`public-front/src/components/admin/LlmMonitor.tsx:89-119`, `LlmMonitor`)에 서킷 브레이커 상태를 내려주는 입구인데, `settings.llm_fallback_chain` 문자열만 분해해 조회한다. 이 때문에 기본 설정(`public-python-server/src/ai_service/core/config.py:12-30`, `llm_fallback_chain = None`)에서는 빈 배열 `[]`을 반환하고, `llm_fallback_chain`을 지정해도 `public-python-server/src/ai_service/llm_gateway/application/llm_routing_service.py:10-42` (`LlmRoutingService`)가 실제로 최우선 호출하는 주 모델(`primary_model`)이 응답에서 빠진다. 설상가상으로 `public-python-server/src/ai_service/llm_gateway/circuit_breaker.py:86-102` (`CircuitBreakerAdapter.can_call`, `CircuitBreakerAdapter.get_state`)는 `open` 상태에서 `RESET_TIMEOUT_MS`(60초)가 지나 `CircuitBreakerState.can_call` (`circuit_breaker.py:50-57`)이 `half-open`으로 전이해도 `can_call`에서 변경 상태를 Redis에 저장하지 않고, `get_state`에서는 시간 경과 전이를 아예 평가하지 않는다. 결과적으로 SPEC-040에서 프론트엔드에 구현한 `HALF_OPEN` 배지가 실제 운영 화면에 한 번도 표시되지 못하고, 반개방 시도 실패 시에도 Redis의 `half-open` 상태를 기반으로 동작하지 못한다.
넷째, `public-python-server/src/ai_service/llm_gateway/router.py:16-26` (`get_costs`)는 `from`/`to` 쿼리 파라미터를 `datetime.fromisoformat`으로 바로 파싱(`router.py:22-23`)하여, 잘못된 날짜 형식 문자열이 전달되면 HTTP 400 대신 미처리 `ValueError`로 HTTP 500을 반환하고 `from > to`인 역전 기간도 검증하지 않는다.
## 요구사항
- [ ] `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py`에 `AllFallbacksFailedError`를 상속하는 `PartialStreamFailedError` 예외 클래스를 추가하고 내보낸다(`model: str`, `attempted: list[str]`, `cause: Exception | None = None` 속성 유지).
- [ ] `FallbackService.stream_with_fallback`에서 특정 모델이 아직 토큰을 하나도 방출하지 않은 상태(`yielded == False`)에서 실패하면 기존과 동일하게 `record_failure(model)` 후 다음 폴백 모델로 전환하고, 이미 토큰을 1개 이상 방출한 뒤(`yielded == True`) 예외가 발생하면 `record_failure(model)` 후 다음 모델로 폴백하지 않고 `PartialStreamFailedError(model, attempted, cause=e)`를 즉시 발생시킨다.
- [ ] `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py`의 `StreamChunk` 데이터클래스에 기본값 `()`을 갖는 선택적 필드 `attempted: tuple[str, ...] = ()`를 추가하고, `FallbackService.stream_with_fallback`이 청크를 `yield`할 때 현재까지 시도된 모델 목록(앞선 실패 모델 포함, 시도 순서 보존)을 `attempted=tuple(attempted)`로 함께 전달한다.
- [ ] `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py`의 `LlmGatewayService.stream`에서 `attempted_models`를 `chunk.attempted` 기반으로 수집해 폴백 전 실패한 모델과 최종 성공 모델을 시도 순서대로 중복 없이 `CostTrackingService.track`에 전달한다(`chunk.attempted`가 비어 있는 테스트/하위 호환 케이스에서는 기존처럼 `chunk.model`을 기록).
- [ ] `LlmGatewayService.stream`에서 `completion_tokens`를 스트리밍 청크 횟수(`+= 1`) 대신 `prompt_tokens`와 동일한 글자 수 기준(`math.ceil(len(output_text) / APPROX_CHARS_PER_TOKEN)`, 빈 출력 시 `0`)으로 계산해 `CostTrackingService.track` 및 `LangSmithTracingService.log_llm_run`에 전달한다.
- [ ] `public-python-server/src/ai_service/llm_gateway/circuit_breaker.py`의 `CircuitBreakerAdapter.can_call`에서 `state.can_call(_now_ms())` 호출 후 상태가 변경(`open` -> `half-open`)된 경우 `await self._save_state(state)`로 전이된 상태를 Redis에 영속화한다(Redis 저장 실패 시 로그만 남기고 기존 폴백 안전성을 유지).
- [ ] `public-python-server/src/ai_service/llm_gateway/circuit_breaker.py`의 `CircuitBreakerAdapter.get_state`에서 로드한 상태에 `state.can_call(_now_ms())`를 평가해 `open` 후 `RESET_TIMEOUT_MS` 이상 경과한 모델의 스냅샷을 `status="half-open"`으로 반환한다(순수 조회이므로 `get_state` 호출만으로 Redis 쓰기를 발생시키지 않는다).
- [ ] `public-python-server/src/ai_service/llm_gateway/router.py`의 `get_breaker_statuses` (`GET /llm-gateway/breakers`)가 `settings.llm_fallback_chain`만 파싱하는 대신 `LlmRoutingService(settings).resolve_chain()` 결과를 기반으로 주 모델과 폴백 체인 전체(순서 유지·중복 제거)의 서킷 브레이커 상태를 반환하도록 수정한다.
- [ ] `public-python-server/src/ai_service/llm_gateway/router.py`의 `get_costs` (`GET /llm-gateway/costs`)에서 `from`/`to` 파라미터의 ISO 8601 파싱 실패 시 HTTP 400 Bad Request를 반환하고, 타임존 없는 naive ISO 문자열은 UTC로 정규화하며, `from > to`인 역전 기간 요청도 HTTP 400 Bad Request를 반환한다(정상 200 응답 스키마 `CostSummaryOut`은 변경하지 않는다).
- [ ] 단위·통합·E2E 테스트(`test_fallback_service.py`, `test_llm_gateway_service.py`, `test_circuit_breaker_adapter.py`, `test_llm_gateway_routes.py`)를 갱신·보강하여 부분 스트리밍 실패 중단, 시도 모델·토큰 기록 정합성, `open` -> `half-open` 전이 영속화·조회, 주 모델 포함 브레이커 조회, 잘못된 비용 기간 400 응답을 모두 검증한다.
## 비요구사항 (Out of scope)
- `public-python-server/src/ai_service/llm_gateway/schemas.py` (`ModelCostSum`, `CostSummaryItem`, `CostSummaryOut`) 및 `public-python-server/src/ai_service/llm_gateway/repository.py` (`LlmCostLogRepository.sum_by_model`)의 비용 집계 필드 확장은 이미 열려 있는 SPEC-089 PR 범위이므로 건드리지 않는다.
- 크로스 프로바이더 LLM 클라이언트 팩토리(`public-python-server/src/ai_service/llm_gateway/infrastructure/providers/factory.py`) 개편이나 신규 LLM 공급자 추가는 이번 범위에 포함하지 않는다.
- 프론트엔드(`public-front`) 및 NestJS 게이트웨이(`public-server`) 코드는 변경하지 않는다(기존 `GET /ai/llm-gateway/breakers`, `GET /ai/llm-gateway/costs` 프록시 및 `LlmMonitor` 배지 렌더링, SPEC-073 인라인 에러 UI와 그대로 호환된다).
- `LlmGatewayService`를 우회하는 보조 LLM 호출부(RAGAS, HyDE, Critique 등)의 게이트웨이 통합이나 가드레일·인증·권한 정책은 변경하지 않는다.
## 백엔드
- `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py`
  - `PartialStreamFailedError(AllFallbacksFailedError)` 추가: 생성자에서 `model: str`, `attempted: list[str]`, `cause: Exception | None = None`을 받아 `self.model`, `self.attempted`, `self.cause`를 보관하고 `"모델 {model} 스트리밍 도중 실패 (시도: ...)"` 형태의 메시지를 설정한다. `__all__`에 `PartialStreamFailedError`를 추가한다.
  - `StreamChunk`에 `attempted: tuple[str, ...] = ()` 필드 추가.
  - `FallbackService.stream_with_fallback`: 각 모델 시도 시 `yielded = False`를 초기화하고, `async for token in self._llm.stream(messages, model_options):` 내부에서 `yielded = True`로 갱신한 뒤 `yield StreamChunk(model=model, token=token, attempted=tuple(attempted))`를 방출한다. `except Exception as e:`에서 `await self._breaker.record_failure(model)` 실행 후 `if yielded:`이면 즉시 `raise PartialStreamFailedError(model, attempted, cause=e) from e`를 발생시킨다.
- `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py`
  - `LlmGatewayService.stream`: `attempted_models: list[str] = []`로 관리하며, 각 `chunk` 수신 시 `chunk.attempted`가 비어 있지 않으면 순서대로 중복 제거해 기록하고, 비어 있으면 `chunk.model`을 추가한다.
  - 스트림 종료 후 `output_text = "".join(output_tokens)`로 `completion_tokens = math.ceil(len(output_text) / APPROX_CHARS_PER_TOKEN) if output_text else 0`을 산출하여 `TokenUsage.of(prompt_tokens, completion_tokens)`와 `LlmRunParams(..., completion_tokens=completion_tokens)`에 전달한다.
- `public-python-server/src/ai_service/llm_gateway/circuit_breaker.py`
  - `CircuitBreakerAdapter.can_call`: `prev_status = state.get_status()`, `allowed = state.can_call(_now_ms())` 이후 `state.get_status() != prev_status`이면 `try/except Exception` 보호 아래 `await self._save_state(state)`를 호출한다.
  - `CircuitBreakerAdapter.get_state`: `state = await self._load_state(model)` 직후 `state.can_call(_now_ms())`로 시간 경과 전이를 평가한 뒤 `return state.snapshot()`을 반환한다.
- `public-python-server/src/ai_service/llm_gateway/router.py`
  - `_parse_iso_datetime(raw: str, field_name: str) -> datetime` 헬퍼 추가: `datetime.fromisoformat(raw)` 실패 시 `HTTPException(status_code=400, detail=...)` 발생, `tzinfo is None`이면 `.replace(tzinfo=UTC)` 적용.
  - `get_costs`: `from_`, `to` 파싱에 `_parse_iso_datetime`을 적용하고 `if from_date > to_date:`일 때 `HTTPException(status_code=400, detail=...)` 반환.
  - `get_breaker_statuses`: `LlmRoutingService(settings).resolve_chain()`에서 `dict.fromkeys(...)`로 중복을 제거한 모델 목록을 순회하며 `breaker.get_state(model)`을 조회해 반환한다.
## 수용 기준 (Acceptance Criteria)
- Given 폴백 체인이 `["model-a", "model-b"]`이고 `model-a`가 첫 번째 토큰 `"안녕"`을 방출한 직후 `RuntimeError`를 발생시킬 때
  When `FallbackService.stream_with_fallback`을 실행하면
  Then `"안녕"` 이후 `model-b`를 호출하지 않고 `breaker.record_failure("model-a")`를 기록한 뒤 `PartialStreamFailedError` (`isinstance(..., AllFallbacksFailedError) is True`, `model == "model-a"`, `attempted == ["model-a"]`)가 발생한다.
- Given 폴백 체인이 `["model-a", "model-b"]`이고 `model-a`가 토큰을 하나도 방출하기 전에 `RuntimeError`를 발생시키고 `model-b`가 `["응답", "완료입니다"]`를 반환할 때
  When `LlmGatewayService.stream`을 실행하면
  Then 응답 `"응답완료입니다"`가 정상 스트리밍되고, 저장된 `LlmCostLog`에 `model == "model-b"`, `fallback_used is True`, `attempted_models == ["model-a", "model-b"]`, `completion_tokens == math.ceil(len("응답완료입니다") / 4)`가 기록된다.
- Given 스트리밍 모델이 빈 출력(`[]`)으로 정상 종료될 때 (경계 케이스)
  When `LlmGatewayService.stream`을 실행하면
  Then 예외 없이 완료되며 `completion_tokens == 0`으로 기록된다.
- Given `model-a`가 연속 실패로 `open` 상태이고 `opened_at`으로부터 `RESET_TIMEOUT_MS`(60,000ms) 이상 경과했을 때
  When `CircuitBreakerAdapter.get_state("model-a")`를 호출하면 Redis 쓰기 없이 `status == "half-open"` 스냅샷이 반환되고, `CircuitBreakerAdapter.can_call("model-a")`를 호출하면 `True`를 반환하며 Redis에 `status == "half-open"`이 영속화된다.
- Given `Settings(llm_provider="ollama", ollama_model="qwen2.5:14b", llm_fallback_chain=None)`인 기본 설정(경계 케이스)일 때
  When `GET /llm-gateway/breakers`를 호출하면
  Then 빈 배열이 아니라 주 모델 `"qwen2.5:14b"`을 첫 번째 항목으로 포함하는 서킷 브레이커 상태 목록이 HTTP 200으로 반환된다.
- Given `GET /llm-gateway/costs`에 `from=not-a-date` 또는 `from=2026-12-10T00:00:00Z&to=2026-12-01T00:00:00Z`가 전달될 때 (경계 케이스)
  When 엔드포인트를 호출하면
  Then HTTP 500 대신 HTTP 400 Bad Request와 명확한 오류 메시지가 반환된다.
## 참고
- 고쳐야 할 자리: `public-python-server/src/ai_service/llm_gateway/application/fallback_service.py:11-53` (`AllFallbacksFailedError`, `StreamChunk`, `FallbackService.stream_with_fallback`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/llm_gateway/application/llm_gateway_service.py:34-63` (`LlmGatewayService.stream`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/llm_gateway/circuit_breaker.py:86-102` (`CircuitBreakerAdapter.can_call`, `CircuitBreakerAdapter.get_state`)
- 고쳐야 할 자리: `public-python-server/src/ai_service/llm_gateway/router.py:16-40` (`get_costs`, `get_breaker_statuses`)
- 관련 기존 구현: `public-python-server/src/ai_service/llm_gateway/application/llm_routing_service.py:10-42` (`LlmRoutingService`)
- 관련 기존 구현: `public-python-server/src/ai_service/core/config.py:12-30` (`Settings`)
- 관련 기존 구현: `public-server/apps/gateway/src/ai/proxy/llm-gateway-proxy.controller.ts:10-29` (`LlmGatewayProxyController`)
- 관련 기존 구현: `public-front/src/components/admin/LlmMonitor.tsx:89-119` (`LlmMonitor`)
- 관련 기존 구현: `public-python-server/src/ai_service/rag/infrastructure/messaging/ask_requested_consumer.py:84-93` (`AskRequestedConsumer._handle_record`)
