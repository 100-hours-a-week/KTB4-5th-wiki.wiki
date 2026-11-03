# 단계 7: 서비스 인프라 확장성과 모니터링 설계

## 1. 실행 경계와 작업 수명

EC2 FastAPI는 요청 검증, 사진/레시피 전용 인메모리 큐, 결과 조립과 백엔드 콜백을 담당합니다. RunPod GPU Worker는 이미지 분류, OCR, 상품 검출, Gemma 추론을 담당합니다. Uvicorn worker는 1개를 전제로 하며 인메모리 큐/멱등 상태를 여러 프로세스가 공유하지 않습니다.

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| ANALYSIS_QUEUE_MAXSIZE | 100 | 사진 대기 작업 상한 |
| ANALYSIS_CONSUMER_COUNT | 2 | 사진 소비자 수 |
| ANALYSIS_RESULT_TTL_SECONDS | 3600 | 사진 완료 결과 메모리 보관시간 |
| ANALYSIS_RESULT_MAX_ENTRIES | 1000 | 사진 메모리 저장소 상한 |
| RECIPE_QUEUE_MAXSIZE | 100 | 레시피 대기 작업 상한 |
| RECIPE_CONSUMER_COUNT | 2 | 레시피 소비자 수 |
| RECIPE_JOB_TIMEOUT_SECONDS | 120 | 큐에서 꺼낸 레시피 작업 전체 처리 상한 |
| RECIPE_RESULT_TTL_SECONDS | 3600 | 레시피 메모리 결과 보관시간 |
| RECIPE_RESULT_MAX_ENTRIES | 2000 | 레시피 메모리 결과 상한 |

사진 분석은 프로세스가 종료되면 대기/처리/멱등 상태가 유실됩니다. 완료/실패 결과는 DATABASE_URL 설정 시 PostgreSQL 이력 저장을 시도하고 성공한 이력은 메모리 miss 뒤에도 조회합니다. DB 저장 실패는 분석/콜백을 실패로 바꾸지 않고 로그에 남기므로 이 경우 영속 재조회는 보장되지 않습니다. AnalysisRuntime.stop은 소비자를 취소하며 진행 작업을 완료할 때까지 기다리는 유예 구조가 아닙니다. 레시피는 대기 작업을 메모리에 두고 terminal 결과만 PostgreSQL recipe_ai.recommendation_results에 저장합니다. 레시피 정상 종료는 중단 작업의 실패 저장/콜백을 최대 10초 시도하지만 강제 종료 후 자동 복구를 보장하지 않습니다.

사진 큐 포화는 HTTP429 AI_QUEUE_FULL, 레시피 큐/저장소 포화는 HTTP429 RECIPE_QUEUE_FULL입니다. 사진 결과 조회는 /ai/v1/analyses/{analysisId}, 레시피 결과 조회는 /ai/v1/recipe-recommendations/{jobId}입니다. 레시피 terminal 결과는 메모리 miss에서도 DB에서 조회할 수 있습니다. 사진 이력의 purge_after 기본값은 90일이며 외부 정리 스케줄 없이 자동 삭제/조회 차단을 보장하지 않습니다.

## 2. 관측 데이터 경로

```mermaid
flowchart TD
    BE[백엔드] --> API[FastAPI / 인메모리 작업 큐]
    API --> GPU[RunPod GPU Worker]
    GPU -->|사진 결과와 diagnostics| API
    API -->|사진 또는 레시피 전용 콜백| BE
    API --> PG[(PostgreSQL / 참조와 레시피 결과)]
    API --> LOG[UTC 날짜별 파일 로그 / 콜백 본문]
    API --> FM[FastAPI /metrics]
    GPU --> WM[Worker /metrics]
    FM --> COLLECT[외부 지표 수집기]
    WM --> COLLECT
```

소스는 prometheus_client로 지표를 메모리에 집계하고 /metrics에서 텍스트로 노출합니다. 저장/스크랩/대시보드는 외부 수집기가 담당합니다. OpenTelemetry/OpenInference span 내보내기나 Phoenix 연결 코드는 현재 소스에 없습니다. 이 문서는 외부 대시보드가 실제 배포됐다고 보장하지 않습니다.

- FastAPI /metrics: 같은 Task/호스트의 루프백 127.0.0.1 또는 ::1에서 온 요청만 키 검사를 생략하고, 나머지는 X-Internal-API-Key로 인증합니다.
- Worker /metrics: 설정된 WORKER_API_KEY에 대해 X-Worker-API-Key로 인증합니다. production에서는 키가 필수입니다.
- FastAPI가 Worker 사진 결과의 diagnostics를 받아 단계 시간과 토큰을 다시 집계하므로 사진 요청에 한해 FastAPI /metrics로 원격 활동을 확인할 수 있습니다.
- 레시피 RANK/EXTRACT 토큰은 Worker의 LLM 지표에 합산됩니다. 레시피 reason 응답에는 사진 diagnostics가 없으므로 FastAPI의 remote_llm 지표에 레시피 토큰이 자동 합산되지 않습니다. 사진/레시피를 구분하는 Worker 토큰 label은 없습니다.
- 지표는 프로세스 재시작 시 초기화됩니다. 작업이 없어 값이 관측되지 않은 label 조합은 아직 노출되지 않을 수 있습니다.

## 3. FastAPI 분석 지표

| 지표 이름 | 종류 | 의미 |
| --- | --- | --- |
| `dameokja_analysis_requests_total` | Counter | 분석 접수 결과 수 |
| `dameokja_analysis_queue_size` | Gauge | 현재 FastAPI 분석 대기열 크기 |
| `dameokja_analysis_queue_oldest_wait_seconds` | Gauge | 현재 대기열에서 가장 오래 기다린 작업의 대기 시간 |
| `dameokja_analysis_active` | Gauge | 현재 처리 중인 분석 수 |
| `dameokja_analysis_store_size` | Gauge | 인메모리 분석 결과 저장 건수 |
| `dameokja_analysis_queue_wait_seconds` | Histogram | 접수 후 소비자가 처리를 시작할 때까지 걸린 시간 |
| `dameokja_analysis_duration_seconds` | Histogram | 큐 대기를 제외한 분석 처리 시간 |
| `dameokja_analysis_results_total` | Counter | 최종 분석 결과 수 |
| `dameokja_analysis_item_count` | Histogram | 완료된 분석 한 건에서 반환한 상품 수 |
| `dameokja_analysis_items_total` | Counter | 상품 표시 상태별 반환 수 |
| `dameokja_callback_attempts_total` | Counter | 백엔드 콜백 시도 결과 수 |
| `dameokja_callback_duration_seconds` | Histogram | 백엔드 콜백 HTTP 요청 시간 |
| `dameokja_remote_worker_stage_duration_seconds` | Histogram | RunPod Worker 단계별 대기 및 처리 시간 |
| `dameokja_remote_llm_tokens_total` | Counter | RunPod LLM 누적 토큰 수 |
| `dameokja_remote_llm_throughput_tokens_per_second` | Histogram | RunPod LLM 프롬프트·생성 토큰 처리량 |
| `dameokja_remote_llm_model_load_duration_seconds` | Histogram | RunPod Ollama 모델 로드 시간 |
| `dameokja_remote_worker_stage_seconds` | Summary | RunPod Worker 단계별 대기 및 처리 시간(CloudWatch 평균용) |
| `dameokja_remote_llm_tokens_per_second` | Summary | RunPod LLM 프롬프트·생성 토큰 처리량(CloudWatch 평균용) |
| `dameokja_remote_llm_model_load_seconds` | Summary | RunPod Ollama 모델 로드 시간(CloudWatch 평균용) |

Counter는 누적 횟수, Gauge는 현재 상태, Histogram은 분포입니다. Summary는 CloudWatch 수집 호환용 합계/건수를 제공합니다. Python prometheus_client의 기본 process_* 지표는 지원 환경에서 프로세스 메모리/CPU 누적시간 등을 추가 제공합니다. CPU 사용률 자체와 호스트/GPU 자원 사용률을 같은 지표로 해석하지 않습니다.

## 4. 레시피 작업 지표

| 지표 이름 | 종류 | 의미 |
| --- | --- | --- |
| `dameokja_recipe_requests_total` | Counter | 레시피 접수 결과 |
| `dameokja_recipe_queue_size` | Gauge | 레시피 대기 작업 수 |
| `dameokja_recipe_active` | Gauge | 처리 중 레시피 작업 수 |
| `dameokja_recipe_queue_wait_seconds` | Histogram | 레시피 큐 대기시간 |
| `dameokja_recipe_processing_seconds` | Histogram | 레시피 처리시간 |
| `dameokja_recipe_results_total` | Counter | 레시피 최종 결과 |
| `dameokja_recipe_callbacks_total` | Counter | 레시피 콜백 시도 |

추천별 trace는 API 결과/레시피 콜백의 진단값입니다. trace.aiCalls, aiInputBytes, aiCandidateCount, webSearchCount, webExtractionCalls, webParseFailureCounts, preferenceDecisionCacheHits와 timingsMs를 확인합니다. 이 필드가 자동으로 각각의 Prometheus 시계열에 등록되는 것은 아닙니다. databaseSearchMs/initialCandidateEvaluationMs/aiRankMs/recommendationMs는 포함 관계가 있어 무조건 합산하지 않습니다. aiRankMs에는 슬롯/원격 대기가 포함되며 큐 대기/최종 결과 저장/콜백은 별도로 봅니다.

## 5. Worker 단계/LLM 지표

| 지표 이름 | 종류 | 의미 |
| --- | --- | --- |
| `dameokja_worker_requests_total` | Counter | GPU Worker 추론 요청 결과 수 |
| `dameokja_worker_inflight` | Gauge | 현재 처리 중인 GPU Worker 요청 수 |
| `dameokja_worker_stage_duration_seconds` | Histogram | GPU Worker 단계별 대기 및 처리 시간 |
| `dameokja_llm_tokens_total` | Counter | LLM 누적 토큰 수 |
| `dameokja_llm_throughput_tokens_per_second` | Histogram | LLM 프롬프트·생성 토큰 처리량 |
| `dameokja_llm_model_load_duration_seconds` | Histogram | Ollama가 보고한 모델 로드 시간 |

Ollama의 prompt_eval_count/eval_count를 입력/출력 토큰 수로, prompt_eval_duration/eval_duration/load_duration을 나노초 단위 시간으로 읽습니다. 토큰 처리량은 tokens / (duration_ns / 1,000,000,000)이며 유효한 양수 시간일 때만 관측합니다. 현재 비스트리밍 호출은 TTFT를 별도 계측하지 않습니다. GPU 사용률/VRAM 사용량/DCGM 지표도 /metrics에 추가하지 않았습니다. 이 값은 RunPod telemetry나 별도 하드웨어 수집기가 필요합니다.

Ollama에 외부 API의 토큰당 요금을 곱하지 않습니다. 현재 소스에는 GPU/EC2 실제 청구액, 원화 환산, 토큰당 추정 비용을 자동 산출하는 모듈이 없습니다. 비용은 RunPod/AWS 청구와 Tavily 사용량에서 별도로 확인합니다.

## 6. 로그와 결과 추적

FastAPI는 QueueHandler/QueueListener로 파일 기록을 분리하고 UTC 날짜에 따라 logs/yyyy-mm-dd.log를 전환합니다. LOG_RETENTION_DAYS 기본값은 14입니다. API 감사 로그의 요청/응답과 프로세스 단계 로그를 연결하고, 사진은 analysisId, 레시피는 jobId/requestId로 추적합니다. 인증키/헤더의 민감정보는 출력하지 않습니다.

사진 콜백과 레시피 콜백은 전송할 최종 본문과 응답 상태를 로그에 남깁니다. 결과 상품/사용자 취향 등 연동 데이터가 포함될 수 있으므로 로그 접근을 제한합니다. 수집기 장애가 곧 모델 실패를 뜻하지 않으며, 수집이 끊겨도 프로세스 내부 지표/로그 경로와 구분해서 점검합니다.

## 7. 취향 판정 캐시와 오류 격리 관측

정책은 recipe-rerank-v20 / recipe-grounded-v10입니다. RANK는 입력/스키마/모델 출력 오류를 해당 요청에 격리하고, 연결 장애/과부하 최종 실패가 연속 3회이면 30초 호출을 제한합니다. 이후 복구 시험 하나만 허용합니다. 빠른 일시 장애는 같은 시간 상한 안에서 최대 1회 재시도하며 429/시간초과는 즉시 재전송하지 않습니다. EXTRACT는 별도 외부 보충 예산을 사용합니다.

취향 판정 메모리 캐시는 최대 512개/600초이며 원문/revision/태그 집합/모델명/프롬프트/정책으로 구분합니다. 실패/UNKNOWN/거부된 근거는 저장하지 않습니다. 모두 적중하면 recommendationEngine=AI여도 aiCalls=0일 수 있습니다. trace.preferenceDecisionCacheHits는 레시피 판정 재사용 수이며 trace.recommendationCacheHit는 완료 추천 재사용 또는 동시 계산 공유입니다. 재사용 요청은 aiCalls / 검색 수 / 입력 크기 등의 작업 카운터가 0이며 timingsMs는 현재 요청의 recommendationMs입니다. recommendationId / generatedAt / 후보 진단은 원본 스냅샷입니다. RECOMMENDATION_SNAPSHOT_REUSED 경고로 구분합니다. trace.candidateCoverage는 임박 주재료별 eligible / shortlisted / evaluated / recommended 수이며 정확도나 전체 DB의 취향 적합 후보 수가 아닙니다. 현재 재고 소모량/최종 순위는 다시 계산합니다. 재시작/replica 간 공유는 보장하지 않습니다.

| 항목 | 확인 경로 |
| --- | --- |
| AI_CIRCUIT_OPEN | 추천 warnings / 원격 RANK 호출 제한 |
| AI_TRANSIENT_RETRY | 추천 warnings / 실제 1회 재시도 |
| PREFERENCE_DECISION_CACHE_USED | 추천 warnings / 검증 판정 재사용 |
| recipe_ai_circuit_open / recipe_ai_circuit_recovered | FastAPI 로그 / 제한과 복구 |
| recipe_ai_fallback transient/status | FastAPI 로그 / 일시 장애 분류와 HTTP 상태 |

## 8. 운영 검증과 확장 경계

단일 프로세스/replica가 전제입니다. 재시작 복구, 무중단 배포, 여러 인스턴스의 공용 큐는 현재 인메모리 구조의 보장에 포함되지 않습니다. 완료 콜백 중복은 백엔드에서 analysisId 또는 jobId로 멱등 처리해야 합니다.

운영 시험에서는 접수/완료/콜백 수와 ID를 비교하고, 큐 대기/분석 처리/GPU 단계 시간을 분리합니다. Histogram 원본이 수집되면 Prometheus에서 분포를 계산할 수 있으나 CloudWatch에 Summary의 sum/count만 들어갔다면 평균만 확인할 수 있으며 그 값만으로 P95를 복원할 수 없습니다.

모델 실패율과 상품 정확도는 다른 지표입니다. 모델/원문 비교에 정답 라벨을 사용하고, 레시피는 취향 충족/임박 활용/구매 부담/분량 확정 여부를 따로 평가합니다. API 성공이나 캐시 적중만으로 추천 정확도가 높아졌다고 판단하지 않습니다. 외부 수집기 배치/알람 규칙/호스트 자원 수집 여부는 클라우드 배포 설정에서 확인합니다.

## 레시피 추천 처리 경계와 확정 정책

취향이 있으면 검증된 MATCHED만 정식 추천합니다. UNKNOWN은 취향 미확인 사유를 붙여 confirmationCandidates에 최대 3개 분리하고 NOT_MATCHED는 제외합니다. 적은 수나 0개도 허용하며 같은 취향 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다.

원천 자체가 없는 임박 주재료는 먼저 보충할 수 있습니다. 취향 부족 보충은 해당 재료의 적합 DB 후보를 모두 정상 평가했는데도 MATCHED가 없을 때 실행합니다. 평가 창 밖 UNKNOWN을 후보 부재로 단정하지 않습니다. 후보가 적은 임박 재료의 대표성을 먼저 확보하고 잔여 슬롯으로 작은 후보군의 평가를 완성합니다.

외부 보충은 한 추천에서 최대 한 번, RECIPE_SUPPLY_TIMEOUT_SECONDS 기본 8초 / 범위 1~20초이며 공식 원천 / Tavily / 추출이 공유합니다. 공식 원천 대기는 최대 3초이고 전체 AI 기본 45초 예산의 잔여시간도 넘지 않습니다. RANK는 최대 두 단계, 각 단계 기본 20초와 전체 잔여시간 중 작은 값으로 제한합니다. 보충 시간 초과는 RECIPE_SUPPLY_BUDGET_EXHAUSTED로 구분하고 검증된 추천을 적게 반환합니다. 전체 큐 / DB / 콜백 SLA를 뜻하지 않습니다.

취향이 있으면 requestId를 제외한 재고 스냅샷 / 사용자 / 냉장고 / 태그 집합 / 인분 / 제외 조건 / 최근 추천 / 정책 / 모델 / 공급자 설정 / 한국 날짜와 시간대를 기준으로 기본 300초 같은 추천을 재사용합니다. 무취향은 요청 seed를 구분해 동등 후보를 다양화합니다. 멱등 접수의 requestId 검증은 유지합니다. 캐시는 프로세스 메모리이며 재시작 / replica 공유는 보장하지 않습니다.

trace.recommendationCacheHit는 완료 추천 재사용 또는 동시 계산 공유입니다. 재사용 요청은 aiCalls / 검색 수 / 입력 크기 등의 작업 카운터가 0이며 timingsMs는 현재 요청의 recommendationMs입니다. recommendationId / generatedAt / 후보 진단은 원본 스냅샷입니다. RECOMMENDATION_SNAPSHOT_REUSED 경고로 구분합니다. trace.candidateCoverage는 임박 주재료별 eligible / shortlisted / evaluated / recommended 수이며 정확도나 전체 DB의 취향 적합 후보 수가 아닙니다.

부족 식재료가 있으면 SHOPPING_COST_UNVERIFIED와 2만원 충족 미확인 사유를 표시합니다. 5종은 비용 환산값이 아니며 실제 가격을 생성하지 않습니다. source_processing은 원문 지문별 성공 / 실패 유예와 동시 추출 공유, replenishment는 공급 예산과 저장 승인, result_cache는 추천 스냅샷, selection은 최종 선정을 담당합니다. 독립 수집 작업 / 영속 취향 프로필은 포함하지 않습니다. 원천 맛 평가의 023 SQL을 먼저 적용하고 FastAPI와 Worker recipe-grounded-v10을 함께 배포합니다.

### 레시피 사용자 / 냉장고 범위

레시피 요청은 필수 양의 정수 userId와 refrigeratorId를 함께 전달합니다. 백엔드가 로그인 사용자와 냉장고 접근 권한을 검증합니다. GET / 레시피 콜백과 기존 JSONB 작업 snapshot에 두 ID를 유지하고 추천 결과 캐시는 두 ID로 분리합니다. 도입 전 이력의 userId만 null이며 신규 요청의 생략 / null은 허용하지 않습니다. userId 추가 자체는 기존 022 테이블을 유지하고, 원천 맛 평가에는 별도로 023 SQL이 필요합니다. Worker 계약 / 영수증 개인 보정 범위는 유지합니다. 상세 요청 / 응답은 AI 1단계 7절을 따릅니다.

## 원천별 맛 특성 평가

레시피 원문 전체를 기존 Gemma의 PROFILE 단계로 사전 평가하고 `recipe_ai.taste_profiles`에 저장합니다. SPICY / SWEET / SALTY / MILD / PEPPERY를 각각 SUPPORTED / NOT_SUPPORTED / UNKNOWN으로 평가합니다. 칼칼함은 일반 매운맛과 분리하며 국물요리로만 제한하지 않습니다. SUPPORTED는 AI 추정과 원문 근거 검증 통과이며 실제 맛 / 맛 강도 / 관능평가 정답을 확정한 값이 아닙니다.

원문 번호와 인용의 조합을 출력 스키마로 제한하고, 공백 차이 외의 다른 내용 / 번호는 거부합니다. 단일 재료명만으로 맛을 확정하지 않으며 조리 구절과 분량 근거를 검증합니다. 튀김 / 강한 양념의 담백함 주장과 근거 부족은 UNKNOWN으로 보류합니다. 원문 한 배치의 분량이 모두 있으면 기준 인분 미상이어도 정성 평가가 가능하지만 인분 / 사용량 환산은 하지 않습니다.

추천 시 전체 검색 후보의 현재 원문 / 모델명 / 프롬프트 / 평가 버전과 일치하는 저장 평가를 조회합니다. 저장 평가는 AI 입력 창 밖 후보에도 적용하고, 준비되지 않은 원천 / 별도 요구는 기존 제한된 요청별 평가와 규칙 결과로 처리합니다. 모든 원천이 사전 평가된 상태라는 뜻은 아닙니다. 저장된 UNKNOWN을 단일 재료명 주장으로 덮지 않습니다.

추천 항목의 `tasteProfile`은 기본 null이며 dimensions 배열로 평가와 evidence(field / referenceNo / quote), cookingEvidence(STEP 원문 번호 / 인용), limitations를 제공합니다. 기존 preferenceAssessments는 요청 태그별 상태를 유지합니다. trace.tasteProfileCount는 일반 유효 후보 중 평가가 연결된 수이며 모델 호출 수가 아닙니다. TASTE_PROFILE_USED와 구분하고, 프로필만 재사용하면 recommendationEngine=AI / aiCalls=0일 수 있습니다. 사진 분석 / 개인 피드백 / 레시피 원천 동기화 API는 변경하지 않습니다.

FastAPI / Worker를 함께 배포하고 먼저 DB 소유자 권한으로 023_recipe_taste_profiles.sql을 적용해야 합니다. dev receipt_ai 역할은 CREATE 권한이 없어 현재 직접 적용은 거부됐습니다. SQL에 해당 역할의 새 테이블 / 시퀀스 최소 권한을 포함했으며 다른 환경 역할은 운영자가 확인합니다. 조회 오류 / 2초 초과 시 TASTE_PROFILE_STORE_UNAVAILABLE로 기존 추천을 유지합니다.

사전 평가는 배포 환경에서 `python -m app.recipes.profile_backfill --limit 20 --after-id 0`으로 명시한 ACTIVE 승인 원천만 순차 처리합니다. 동일 버전을 재사용하고 처리 중 바뀐 원천 / 미등록 웹 원천은 저장하지 않습니다. 기존 GPU 자원을 공유하므로 작은 묶음으로 비혼잡 시간에 실행합니다. 별도 자동 수집 데몬이나 모든 원천의 평가 완료를 뜻하지 않습니다.

실제 RunPod 원문 시험과 별개로 사람 검토 정답셋은 아직 필요합니다. taste_evaluation 도구는 맛별 precision / recall / coverage / abstained를 구분하며 미확정을 정답으로 계산하지 않습니다. 원문 검토 라벨과 실제 관능평가를 구분합니다.

### 레시피 지연 추적

추천 requestId를 trace_id로 사용하고 원격 시도별 call_id를 내부 HTTP 헤더로 전달합니다. FastAPI AI 슬롯 / Pod 주소 탐색 / HTTP와 Worker 전체 슬롯 / LLM 슬롯 / Ollama 처리 / 출력 검증을 구분합니다. 성공한 모델 응답의 입력 / 캐시 / 출력 토큰과 prompt / generation / load 시간을 기록합니다. timeout / cancel에도 마지막 단계와 경과시간을 finally에서 남깁니다. 미수신 모델 진단은 0으로 생성하지 않습니다. 기존 stream=false를 유지하므로 첫 토큰 시간이나 취소된 추론의 부분 토큰 수는 확인할 수 없습니다. Worker 로그는 Uvicorn Container 출력에서 확인하며 본문 / 인증키는 추가 진단 로그에 포함하지 않습니다. 이 로깅에는 공개 API JSON 변경이나 별도 SQL이 필요하지 않습니다.
