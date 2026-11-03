# 단계 4: 멀티스텝 AI/파이프라인 구현 검토

## 1. 실행 방식

영수증을 읽는 것과 재고 후보를 만드는 것은 다른 작업입니다. 입력 유형을 구분하고, 문자를 읽고, 식품 후보를 고르고, 이름·측정값·날짜를 검증한 뒤 사용자에게 확인받는 순서는 유지합니다.

단계별 외부 큐를 사용하지 않습니다. 단일 FastAPI 프로세스가 인메모리 `asyncio.Queue`에 분석 작업을 넣고, 소비자 코루틴 2개(`ANALYSIS_CONSUMER_COUNT=2`)가 큐를 나눠 각자 작업 하나의 전체 파이프라인을 실행합니다. 모델 추론은 원격 GPU Worker에 한 번의 HTTP 호출(`POST /internal/v1/infer`)로 맡기고, Worker 안에서 OCR과 Gemma는 각각 세마포어 1개로 직렬 실행합니다. 파이프라인은 LangGraph 상태 그래프로 감싸 재시도 가능한 실패(`retryable=true`)만 1초 뒤 1회 재실행합니다. 멀티스텝 에이전트가 아니라 재시도 래퍼로만 사용합니다.

## 2. 이미지 분석 흐름

```mermaid
flowchart TD
    A[POST analyses] --> B[인메모리 큐 등록]
    B --> C[소비자 코루틴]
    C --> D[품질·입력 유형 판별]
    D -- 기타 또는 판독 불가 --> X[미인식·확인 필요 결과]
    D -- 영수증 --> E[OCR·좌표 기반 상품행 구성]
    E --> F[PostgreSQL 상품·별칭·보관기간 조회]
    F --> G{미확정 행이 있는가}
    G -- 예 --> H[Gemma 원문 행 선택]
    G -- 아니오 --> J[후보 결합·검증]
    H --> J
    D -- 실물 --> I[YOLO-World 영역 분리·OCR 힌트·Gemma 비전]
    I --> J
    J --> L[인메모리 완료 결과]
    X --> L
    L --> CB[AI가 백엔드 고정 주소로<br/>완료 결과 콜백]
    CB --> O[사용자 확인 후 백엔드가 MySQL 재고 저장]
```

한 작업 안에서는 단계가 순서대로 실행됩니다. 소비자 2개가 동시에 Worker를 호출할 수 있지만 Worker의 OCR·Gemma가 각각 1개씩 직렬이므로, 실측상 동시성 2를 넘기면 처리량은 늘지 않고 대기시간만 늘었습니다.

## 3. 단계별 책임

| 단계 | 입력 | 출력·검증 |
| --- | --- | --- |
| 접수 | 검증된 S3 객체 키·해시, 요청 ID | 인메모리 작업 생성, `QUEUED` |
| 입력 판별 | 이미지 참조 | `RECEIPT`, `PRODUCT`, `OTHER`, 화질 사유 |
| 영수증 분석 | OCR 문자와 좌표 | 민감정보를 제거한 상품행 후보 |
| 보조 자료 보강 | 상품행 | 키워드 규칙과 PostgreSQL `receipt_ai` 상품·별칭·보관기간 근거. 바코드 조회는 보류 |
| Gemma 보완 | 미확정 원문 행 | 허용된 행 ID만 선택. 새 상품명 생성 금지 |
| 실물 분석 | 제품 이미지 | YOLO-World로 포장 영역 분리, 영역별 OCR 힌트와 Gemma 비전으로 상품명·카테고리. 바코드는 보류 |
| 공통 검증 | 자체 분석 후보 | ERD 카테고리, `COUNT/WEIGHT`, 날짜, 출처와 상태 |
| 완료 | 검증 결과 | 인메모리 `COMPLETED` 또는 `FAILED` 결과 |

어떤 AI 상태도 사용자 확인 전에 백엔드 MySQL의 `ingredients`에 저장하지 않습니다. `expiration.date`가 비어 있는 분석 후보도 반환할 수 있지만, 백엔드는 `expiration_date NOT NULL` 조건 때문에 사용자가 날짜를 정하기 전에는 재고를 생성하지 않습니다.

## 4. 인메모리 작업 계약

작업 객체는 최소한 `analysisId`, `requestId`, `schemaVersion`, `pipelineVersion`, 현재 `stage`, 상태, 생성 시각, 이미지 참조와 단계 결과를 가집니다. 전체 OCR 원문과 이미지 바이트를 일반 로그나 큐 항목에 복제하지 않습니다.

동일 프로세스 안에서는 `requestId`와 요청 내용 해시로 중복 접수를 막습니다. 소비자 하나가 작업을 한 번 꺼내 전체 단계를 실행하므로 메시지 가시성 시간, lease, 단계별 claim, 실패 대기열은 없습니다. 제한된 자체 모델 재시도는 현재 작업의 함수 호출 안에서만 수행합니다.

프로세스가 종료되면 작업과 결과는 복구되지 않습니다. 재시작 후 같은 `analysisId`를 조회하면 `ANALYSIS_NOT_FOUND`가 될 수 있습니다. 정상 종료에서도 정해진 유예시간 안에 끝나지 않은 작업은 유실될 수 있으며, 유예시간은 실측 후 확정합니다.

분석 완료 후 AI는 환경설정에 등록된 백엔드 내부 `POST /api/v1/internal/image-analyses/callback`으로 결과를 전달합니다. 임의 `callbackUrl`은 받지 않습니다. 백엔드는 `analysisId`를 기준으로 콜백을 멱등 처리하고 자기 사용자 요청과의 임시 매핑을 유지합니다. `GET /ai/v1/analyses/{analysisId}`는 정상 폴링이 아니라 예상 완료 제한시간이 지났는데도 콜백이 없는 작업의 제한된 확인용으로만 사용합니다. 완료 제한시간·확인 횟수와 백엔드 임시 매핑 저장 방식·TTL은 별도 확정 대상입니다. 콜백 재시도 기록도 AI 메모리에 있으므로 프로세스 재시작 이후 전달을 보장하지 않습니다.

## 5. 실행 의사코드

아래 코드는 구성요소의 책임과 실행 순서를 설명합니다.

```python
# 소비자 settings.analysis_consumer_count개
analysis_queue = asyncio.Queue(maxsize=settings.analysis_queue_maxsize)
analysis_store = InMemoryAnalysisStore()

async def create_analysis(request):
    task = analysis_store.create_or_get(request)
    if task.is_new:
        try:
            analysis_queue.put_nowait(task.analysis_id)
        except asyncio.QueueFull:
            analysis_store.remove(task.analysis_id)
            raise AnalysisQueueFull()
    return task.accepted_response()

async def consume_analyses(pipeline, executor):
    while True:
        analysis_id = await analysis_queue.get()
        try:
            analysis_store.mark_processing(analysis_id)
            result = await pipeline.run(analysis_id, executor)
            analysis_store.complete(analysis_id, result)
            await callback_delivery.try_send(analysis_id, result)  # 콜백 오류를 분석 실패로 바꾸지 않음
        except ExpectedAnalysisError as error:
            analysis_store.fail(analysis_id, error.public_code)
        finally:
            analysis_queue.task_done()

async def run_receipt_path(task, executor, catalog, classifier):
    document = await executor.extract_text(task.object_key)
    safe_document = redact_sensitive_data(document)
    resolved, unresolved = catalog.resolve(build_rows(safe_document))
    if unresolved:
        supplemented = await executor.select_food_rows(classifier, safe_document, unresolved)
        resolved = merge_and_validate_original_rows(resolved, supplemented)
    return validate_and_format(resolved)
```

원격 GPU Worker 호출(`RemoteInferenceClient.infer`)이 OCR·Gemma 결과를 한 번에 돌려주고, EC2는 그 결과에 카탈로그·규칙·상태 판정을 적용합니다. 로컬 추론 모드에서는 OCR을 `asyncio.to_thread`와 잠금으로 한 번에 하나씩 실행합니다. `asyncio.Queue`를 별도 프로세스가 직접 공유하지 않습니다.

`analysis_queue_maxsize`는 대기 작업 100개로 제한합니다. 큐가 가득 차면 접수를 기다리게 두지 않고 `429 AI_QUEUE_FULL`과 “현재 분석 작업량이 너무 많습니다. 잠시 후 다시 시도해 주세요.”를 반환하여 백엔드가 `retryAfterMs` 이후 같은 `requestId`로 재시도하거나 직접 입력을 안내하게 합니다. `callback_delivery.try_send`는 콜백 실패를 내부 전달 상태로 기록하고 제한적으로 재시도하지만, 이미 완료된 분석을 `FAILED`로 되돌리지 않습니다.

## 6. 임박 주재료 기반 레시피 추천·동기화

MCP와 gRPC는 사용하지 않습니다. FastAPI가 DB·승인 원천·분량·응답을 통제하고 GPU Worker의 기존 Gemma는 RANK 계약의 후보 ID와 원문 인용 근거를 반환합니다. 모델에는 입력 ID 순서를 유지하도록 요청하며 최종 선정은 FastAPI가 담당합니다. 현재 계약은 recipe-rerank-v20 / recipe-grounded-v10이며 AI 1단계 7절이 필드·경고의 기준입니다.

RANK의 입력/스키마/모델 출력 오류는 해당 요청에 격리합니다. 연결 장애/과부하의 최종 실패가 연속 3회이면 30초 호출을 제한하고 복구 시험 하나만 허용합니다. 빠른 일시 장애는 전체 시간 예산 안에서 최대 1회 재시도하되 429/시간초과는 즉시 재전송하지 않습니다. EXTRACT는 별도 보충 예산을 유지합니다. 취향 판정은 원문/revision/태그 집합/모델명/프롬프트/정책 기준으로 프로세스 메모리에 최대 512개/600초 재사용하고 실패/UNKNOWN/거부된 근거는 저장하지 않습니다. 전부 적중하면 RANK를 생략하며 현재 재고의 소모량/최종 순위는 다시 계산합니다. 프로세스 재시작/replica 간 공유는 보장하지 않습니다.

취향 태그가 있으면 원문 재료 / 조리 구절의 인용 근거와 태그별 MATCHED 여부를 검증합니다. 각 근거는 요청 태그를 명시하며 공개 응답 preferenceAssessments에 태그별 상태와 인용을 제공합니다. 취향이 있으면 검증된 MATCHED만 정식 추천합니다. UNKNOWN은 취향 미확인 사유를 붙여 confirmationCandidates에 최대 3개 분리하고 NOT_MATCHED는 제외합니다. 적은 수나 0개도 허용하며 같은 취향 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다. 원천 자체가 없는 임박 주재료는 먼저 보충할 수 있습니다. 취향 부족 보충은 해당 재료의 적합 DB 후보를 모두 정상 평가했는데도 MATCHED가 없을 때 실행합니다. 평가 창 밖 UNKNOWN을 후보 부재로 단정하지 않습니다. 후보가 적은 임박 재료의 대표성을 먼저 확보하고 잔여 슬롯으로 작은 후보군의 평가를 완성합니다. 평가 뒤 부족함이 확인된 경우에도 한 요청의 웹 검색 묶음을 중복 실행하지 않습니다. 무취향이면 한국 날짜의 계절/식사 시간과 요청별 seed를 사용합니다. AI 입력은 기본 16,000바이트이며 초과 시 평가 창만 줄이고 원문은 보존합니다. 같은 재료의 재고 ID를 합쳐 없애지 않고 소비기한순으로 레시피별 독립 FEFO 배분을 반환합니다. 식재료의 원본 인분/단위가 없으면 UNRESOLVED이며 양념/물은 분량 검증 범위에서 분리합니다.

레시피 콜백은 RECIPE_CALLBACK_URL/RECIPE_CALLBACK_API_KEY를 사용하며 GET 최종 본문과 같습니다. 작업 큐는 최대 100건, 소비자 2개이고 terminal 결과만 SQL 022에 영속합니다. 강제 종료 후 미완료 작업 복구를 보장하지 않습니다.

```mermaid
flowchart TD
    REQ[POST 확정 재고 ID / 취향] --> ACCEPT[HTTP 202 / 레시피 전용 큐]
    ACCEPT --> CACHE{추천 내용 캐시}
    CACHE -->|hit| OUT[동일 추천 스냅샷]
    CACHE -->|miss| DB[PostgreSQL 원천 조회 / 제외 / 분량 검증]
    DB --> TASTE[전체 후보의 원천 맛 평가 조회]
    TASTE --> POOL[임박 재료별 대표 후보 보존]
    POOL --> AI[원천 평가 재사용 / 필요한 후보 Gemma 평가]
    AI --> GAP{원천 부재 또는 정상 평가된 후보의 취향 부족}
    GAP -->|보충 필요 / 1회| SOURCE[공유 8초 안에서 공식 원천 / Tavily]
    SOURCE --> VERIFY[규칙 파싱 / 모델 추출 / 원문과 제외 조건 검증]
    VERIFY --> REEVAL[추가 후보 취향 평가]
    REEVAL --> SELECT[단일 최종 선정 / 최대 10개]
    GAP -->|불필요| SELECT
    SELECT --> OUT
    OUT --> SAVE[ID별 FEFO 가상 배분 / terminal DB 저장]
    SAVE --> DELIVER[GET jobId / 레시피 전용 콜백]
    VERIFY -->|저장 승인 원천만| PG[(AI PostgreSQL)]
    PG --> SYNC[백엔드 cursor 변경 조회 / MySQL 사본]
```

- RecipeService: 인증 후 캐시·재고·원천 조회·분량·후보 구분·응답 조립.
- MealRanker / RecipeReasoner: 일반 후보만 정렬 단계 최대 2회, 단계마다 전체 예산 내 원격 재시도 최대 1회, 압축된 입력과 모델·전체 ID 순열 검증.
- FoodSafetyProvider: 키와 원문 저장 승인이 있을 때 COOKRCP01을 보충.
- TavilyDiscovery / WebRecipeProvider: 키가 있을 때 도메인 제한 없이 미활용 임박 재료를 최대 2회 검색. 원천 DB 등록은 승인 호스트에만 허용. 요약만으로 Recipe를 만들지 않고 명시적인 단일 Recipe 구조·재료·조리 구획을 파싱.
- RecipeRepository: 승인 원천과 변경 이력. 백엔드 MySQL에 직접 쓰지 않음.

적합 후보를 최대 10개까지 추천하되 억지로 채우지 않습니다. 부족한 임박 재료 활용이나 취향에 맞는 후보가 없으면 승인된 원천을 조건부로 보충합니다. 임박 재료별 MAIN 활용 여부를 확인하므로 대파를 쓰는 후보가 있다고 두부·버섯 검색을 생략하지 않습니다. 식품안전나라 이후에도 부족한 임박 재료가 있으면 Tavily로 전체 웹을 검색하고 본문을 검증합니다. 승인 호스트 여부는 원천 DB 등록에 적용합니다. TheMealDB 자동 연동은 현재 요청 경로에 없습니다.

정확한 식품 사용이 0개인 후보는 일반 추천으로 반환하지 않습니다. 계열·역할 확인은 confirmationCandidates 최대 3개로 분리하고, 없는 식재료는 추가 구매 목록으로 표시하며, 부족하다는 이유만으로 모두 제외하지 않습니다. 검토된 양념과 물은 구매 부담에서 제외합니다. 일반 추천이 적으면 적은 수만 반환합니다. 인분·분량·단위가 미상이면 생성하거나 0으로 위장하지 않습니다.

취향이 있으면 검증된 MATCHED만 정식 추천합니다. UNKNOWN은 취향 미확인 사유를 붙여 confirmationCandidates에 최대 3개 분리하고 NOT_MATCHED는 제외합니다. 적은 수나 0개도 허용하며 같은 취향 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다.

웹 검색은 기본 식재료명과 정리된 취향 조건을 사용하며 사용자 ID나 재고 ID는 전달하지 않습니다. TAVILY_API_KEY가 있으면 전체 웹 검색을 수행합니다. RECIPE_TAVILY_APPROVED_DOMAINS는 원천 DB 등록/재사용 승인 목록이며 빈 목록이어도 검색합니다. 미승인 원천도 본문 검증을 통과하면 이번 추천에 포함하되 원천 DB에는 등록하지 않고 WEB_SOURCE_NOT_REGISTERED를 표시합니다. 작업 결과 스냅샷에는 추천 본문이 보관됩니다. 공개 검색 결과가 본문 저장·가공·서비스 제공 승인을 뜻하지 않습니다. 원문 sourceUrl·안정 ID·revision과 재료·단계를 보존합니다. 조리법을 LLM으로 만들어 원문처럼 저장하지 않습니다.

외부 보충은 한 추천에서 최대 한 번, RECIPE_SUPPLY_TIMEOUT_SECONDS 기본 8초 / 범위 1~20초이며 공식 원천 / Tavily / 추출이 공유합니다. 공식 원천 대기는 최대 3초이고 전체 AI 기본 45초 예산의 잔여시간도 넘지 않습니다. RANK는 최대 두 단계, 각 단계 기본 20초와 전체 잔여시간 중 작은 값으로 제한합니다. 보충 시간 초과는 RECIPE_SUPPLY_BUDGET_EXHAUSTED로 구분하고 검증된 추천을 적게 반환합니다. 전체 큐 / DB / 콜백 SLA를 뜻하지 않습니다.

Worker HTTP는 X-Worker-API-Key, 추천 요청은 X-Internal-API-Key를 유지합니다. 공급자 키·DB·임의 도구 실행 권한은 모델에 주지 않습니다. 캐시는 정책·프롬프트·모델·재고·조건·승인 호스트·서울 날짜를 구분합니다. 레시피 전용 비동기 큐는 사진 분석 큐/LangGraph 재시도와 구분합니다. POST는 202와 jobId를 반환하고 GET 또는 레시피 전용 콜백으로 최종 결과를 전달합니다.

## 7. 검증 계획

| 위험 | 확인할 증거 |
| --- | --- |
| CPU 추론이 API를 멈춤 | 처리 중에도 상태·준비 API가 응답하는지 |
| 메모리 큐 과부하 | 동시·지속 유입에서 큐 길이와 메모리 상한 |
| 재시작 작업 유실 | 이전 ID가 404가 되고 백엔드가 재시도·직접 입력을 제공하는지 |
| 혼합 영수증 조기 완료 | 사전 확정·미확정 행을 모두 결합한 뒤 완료하는지 |
| 공급자 fallback 순서 | 캐시와 AI PostgreSQL miss 뒤 식품안전나라 이후 Tavily 보충 조건을 적용하고 DB 등록 승인과 검색 범위를 구분하는지 |
| 제외 재료 변경 중 캐시 | 정규화한 제외 재료 목록이 캐시 키에 반영되어 이전 추천 결과를 재사용하지 않는지 |
| 완료 콜백 중복 | 같은 `analysisId` 결과를 여러 번 받아도 백엔드 상태가 중복 변경되지 않는지 |
| 완료 콜백 실패 | 제한된 재시도 뒤에도 GET 확인 경로가 동작하고 재시작 이후 전달을 거짓 보장하지 않는지 |
| 재료 원본 오염 | AI 계정에 백엔드 MySQL 쓰기 권한이 없는지 |
| 추천 직후 미동기화 | 원천 식별자와 스냅샷만으로 결과 화면이 동작하는지 |
| 동기화 부분 반영 | 부모·재료·단계가 한 트랜잭션으로 반영되는지 |
| 동기화 중복 | 같은 cursor 페이지를 반복해도 중복 행이 없는지 |
| 레시피 이용조건 위반 | 공급자별 저장·재배포 허용 범위를 승인 전에 확인하는지 |

인메모리 큐 도입이 정확도나 처리속도를 개선했다고 주장하지 않습니다. 별도 평가와 실제 EC2 부하 측정이 필요합니다.

### v16 조리법/원천 분량/구매 부담 검증

- 취향 모델 입력에 tasteContext를 추가한다. 전체 원문 조리 단계에서 튀김 여부와 관련 인용을 선별하고 고추장/고춧가루/기름/쌈장 등의 원문 분량을 함께 전달한다. 관련 인용은 최대 2개/각160자, 양념 분량은 최대8개이며 일부 입력이 축약됐는지 명시한다. 공개 레시피 원문은 축약하지 않는다. 원문에 없는 인분/맛 강도/스코빌/영양은 추정하지 않는다.
- 담백한거/담백한맛/담백한음식은 실제 튀김 조리 단계가 있으면 MATCHED 근거를 거부한다. 안매운거를 담백한거와 동일시하지 않는다. 고추장만2g 이하이고 다른 명시 G 합계 대비1% 미만이며 제목에 명시적 매운 표현이 없으면 매운 취향 근거를 보류한다. 이는 초기 선별 정책값이며 관능평가로 검증된 맛의 임계값이 아니다. 다른 고추 재료가 있거나 분량이 불명확하면 이 비율로 맛을 단정하지 않는다.
- 같은 취향 상태 / 임박 활용 / 원문 근거 수 조건에서 부족 재료5종 초과 후보를 뒤에 비교한다. 그 안에서 분량 확정, 원문 인분 확인 여부를 우대한다. 후보 자체를 삭제하거나 취향 비일치 후보를 무조건 앞으로 보내지 않는다. confirmationReasons에 큰 구매 부담/소량 매운 근거/튀김 확인 사유를 남긴다.
- food-safety-v4 파서는 원문에 하나의 인분이 명시된 경우만 baseServings에 보존하고 revision에 포함한다. 명시값이 없는 기존 원천을 기본1인분으로 바꾸지 않는다. 기존 DB snapshot은 자동 갱신되지 않으며 검증 후 재파싱/재반입이 필요하다. 이번 점검의 Dev329건 중 명시 인분이 저장된 원천은 한식 정밀레시피3건이며 식품안전나라 원문325건에서 명시 인분은 찾지 못했다. 이 수치는 점검 시점 데이터이지 고정 서비스 제한이 아니다.
- 실제 Dev 정량 대조 시험에서 원문4인분 김치볶음밥을 요청2인분으로 환산해 흰밥460g을 계산했다. 오늘 임박 재고10g을 먼저, 다음 재고450g을 사용하도록 반환했다. 이것은 기존 정량 경로의 시험이며 v16 모델 품질/지연 개선의 증거는 아니다.
- 새 원문 검증/정렬의 비교는 저장한 v15 응답을 재생한 회귀 시험으로 구분한다. 실제 v16 Gemma 결과는 FastAPI/Worker 함께 배포 후 확인한다. 정책/프롬프트 변경으로 이전 취향 판정 캐시를 재사용하지 않는다. SQL 변경은 없고 API 요청/응답 키는 유지한다.


### 임박 활용 / 취향 / 구매 부담

취향이 있으면 검증된 MATCHED만 정식 추천합니다. UNKNOWN은 취향 미확인 사유를 붙여 confirmationCandidates에 최대 3개 분리하고 NOT_MATCHED는 제외합니다. 적은 수나 0개도 허용하며 같은 취향 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다.

추가 구매 목표는 레시피 1개당 20,000원이지만 현재 가격 / 포장 데이터가 없어 충족 여부는 미확인입니다. 부족 식재료 5종 이내는 임시 부담 지표입니다. trace 진단 필드가 추가되며 기존 요청 / 작업 테이블을 바꾸지 않고 FastAPI와 Worker recipe-grounded-v10을 함께 배포합니다.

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

### 웹 원문 추출과 공유 모델 설정

Worker 계약 v10에서 EXTRACT 내부 출력은 조리문 전체 대신 원문 행 범위를 선택합니다. Worker가 원문을 복원해 기존 steps를 반환하며, 재료 인용 / 시간 / 분량 / 단계 순서 검증은 유지합니다. 원문이 길면 잘라서 수용하지 않습니다. 워밍업 / 사진 분류 / 레시피 추론은 동일 OLLAMA_NUM_CTX(기본32768)를 사용하고 실제 토큰 생성 완료 후 워밍업을 완료합니다. FastAPI는 주소 탐색 시간과 전송 여유를 제외한 남은 예산을 Worker에 전달하며, 추출 최소 예산이 없으면 호출을 보류합니다. 전체 웹 보충8초 / RANK20초 / 추천45초 상한은 유지합니다. HTTP 취소와 GPU 작업 정리 완료는 동일하지 않으며, 이번 변경으로 즉시 종료를 보장한다고 해석하지 않습니다. 공개 API JSON이나 이번 변경을 위한 SQL은 추가하지 않습니다.


### 추천 적합성 보완 v20

취향 입력 시 검증된 MATCHED만 일반 추천하고, UNKNOWN은 confirmationCandidates에서 별도 확인 사유와 함께 최대 3개 반환한다. NOT_MATCHED로 개수를 채우지 않으며 추천 0개도 가능하다. 취향이 없으면 기존 재고 기반 추천을 유지한다. 임박 활용은 제목상 주재료 / 사전상 주재료 / 부재료 포함을 구분하고, 확정 배분 가능한 임박 ID의 재료 / 단위별 소모 비율만 비교한다. 인분 / 단위 미확정량은 추정하지 않는다. 요청 / 응답 스키마와 Worker v10은 유지하며 이번 정책에 새 SQL은 없다.
