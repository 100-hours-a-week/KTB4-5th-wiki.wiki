# 단계 1: 모델 API 설계

> `/ai/v1/analyses`, 결과 조회, 모델 상태, health, 완료 콜백과 Worker
> `/internal/v1/infer`를 서비스 계약으로 사용합니다. 운영 GPU 경로는 RunPod를 사용하고 Colab은
> 호환성·성능 측정 환경으로만 사용합니다.

## 1. 이 설계가 우리 서비스에 필요한 이유

우리 서비스에서 사진 인식 결과는 단순한 이미지 설명이 아니라 냉장고 재고, 소비기한 알림, 레시피 추천의 입력 데이터가 됩니다. 이미지 분석 형식이 바뀔 때마다 백엔드와 프론트엔드도 함께 수정해야 한다면 모델 개선 속도가 느려지고, 잘못 읽은 날짜가 그대로 사용자 알림에 반영될 수 있습니다.

따라서 AI 모델을 하나의 독립된 내부 서비스로 두고 다음 계약을 고정합니다.

- 어떤 이미지가 들어왔는지 판별합니다.
- 이미지에서 직접 확인한 값과 AI가 추정한 값을 구분합니다.
- 제품 개수와 중량·용량을 ERD의 `measure_type`에 따라 배타적으로 표현하고, 확인된 측정량은 `G` 또는 `ML`로 표준화합니다.
- 서비스가 처리할 수 있는 고정된 카테고리와 상태값만 반환합니다.
- 불확실한 결과는 사용자 확인 대상으로 전달합니다.
- 레시피 추천은 PostgreSQL 검색 → 일반/확인 후보 분리 → 미활용 임박 주재료의 승인된 원천 보충 → Gemma RANK 단계 최대 2회 → 코드 검증을 수행합니다. 개수보다 적합성을 우선하며 모델 장애는 RULE_FALLBACK으로 표시합니다.

이 계약을 지키면 문자 인식·분류 모델을 교체하더라도 앱은 같은 응답 형식을 사용할 수 있습니다. 자체 분석 모듈의 구현이 바뀌어도 서비스 코드의 변경 범위를 최소화할 수 있습니다.

## 2. 서비스 내 역할

```mermaid
flowchart TD
    U[PWA 사용자] --> B[서비스 백엔드]
    B -->|업로드 주소 발급| U
    U -->|이미지 업로드| S[(S3)]
    B -->|분석 요청| A[AI Model API]
    A --> Q[FastAPI 인메모리 작업 큐]
    Q --> W[분석 소비자 2개]
    W -->|S3 서명 URL·SHA-256| G[원격 GPU Worker]
    G -->|이미지 내려받기| S
    G --> T{MobileNetV3 유형 판별}
    T -- 영수증 --> R[PP-OCRv5·미확정 행만 Gemma]
    T -- 식품 실물 --> P[PP-OCRv5·YOLO-World 영역 분리·Gemma 비전]
    T -- 기타 --> N[빈 결과·재촬영·직접 입력]
    R --> V[EC2 후처리<br/>PostgreSQL 카탈로그·소비기한 규칙·상태 판정]
    P --> V
    N --> X
    V --> X[인메모리 임시 분석 결과]
    X -->|완료 콜백| B
    B -->|결과 확인·수정| U
    U -->|사용자 확정| B
    B --> I[(냉장고 재고)]
```

그림에서는 전체 서비스 경계와 유형별 분기만 보여줍니다. 분석 작업의 큐와 진행 상태는 단일 FastAPI 인스턴스의 메모리에만 존재합니다. 완료·실패한 분석 결과는 피드백 원본으로 쓰기 위해 AI PostgreSQL에도 저장합니다. 레시피 원본은 AI PostgreSQL에서 관리하고, 백엔드 MySQL의 레시피 테이블은 동기화된 사본으로 사용합니다. 상품 카탈로그·별칭·보관기간 보조 자료는 AI PostgreSQL의 `receipt_ai` 스키마에 둡니다. 모델 추론은 원격 GPU Worker가 맡고, EC2 FastAPI는 큐·상태·후처리·콜백을 맡습니다.

AI Model API는 외부 사용자에게 직접 공개하지 않습니다. 인증, 냉장고 소유권 확인, 요청량 제한은 서비스 백엔드가 담당하고 AI API는 내부 서비스 인증을 통과한 요청만 받습니다.

이미지 분석은 수 초가 걸리거나 재시도가 발생할 수 있으므로 비동기 작업으로 처리합니다. 사용자는 업로드 직후 `처리 중` 상태를 받고, 완료 후 결과 확인 화면으로 이동합니다.

### PWA·EC2·GPU Worker의 책임 경계

| 영역 | 담당 기능 | 담당하지 않는 기능 |
| --- | --- | --- |
| PWA | 촬영·파일 선택, 이미지 크기 조절·압축, S3 업로드, 작업 상태 조회, 결과 확인·수정 | 분류, 문자 인식, 상품 판별, 보관기간 계산, 추천 순위 계산 |
| 서비스 백엔드 | 인증·권한, Presigned URL 발급, MySQL 재료 관리, 사용자 확정 재고 저장, AI 작업 상태 중계, 레시피 동기화 실행 | 모델 추론, AI PostgreSQL 원본 수정 |
| FastAPI 분석 런타임(EC2) | 인메모리 접수 큐·상태·결과, 원격 추론 호출, PostgreSQL 카탈로그·소비기한 규칙 조회, 상태 판정, 완료 콜백 | 모델 추론, 영속 작업 복구, 사용자 인증과 냉장고 권한 판단 |
| GPU Worker(RunPod) | 서명 URL 이미지 다운로드·해시 검증, MobileNetV3·PP-OCRv5·YOLO-World·Gemma 추론 | DB 조회, 소비기한 정책, 최종 응답 생성 |
| 레시피 추천 모듈 | 재고 검증, 일반/확인 후보 분리, 승인된 원천 보충, RANK 순열·제외·필요량·가상 잔량 검증 | 백엔드 MySQL 재료 수정·원문 조리법 생성 |
| 레시피 동기화 모듈 | AI PostgreSQL의 변경 레시피를 안정 식별자와 버전으로 제공 | 백엔드 MySQL 직접 접속·수정 |

브라우저 기기 성능에 따라 결과가 달라지지 않도록 모델 추론은 서버 측 GPU Worker에서 수행합니다. PWA의 이미지 리사이즈·압축은 추론이 아니라 전송량을 줄이기 위한 입력 준비 단계입니다.

EC2 CPU 단독 추론은 실측에서 OCR 메모리 증가와 Gemma 지연 때문에 목표 시간을 맞추지 못해, 모델 추론을 AWS 밖의 GPU Worker(RunPod, 검증은 Colab T4)로 분리했습니다. 단일 FastAPI 인스턴스가 `asyncio.Queue` 하나와 인메모리 작업 상태를 소유하고, 소비자 코루틴 2개(`ANALYSIS_CONSUMER_COUNT`)가 큐를 나눠 처리합니다. 소비자는 작업마다 S3 서명 URL(10분)과 SHA-256을 Worker의 `POST /internal/v1/infer`에 한 번 보내며 EC2가 이미지 바이트를 중계하지 않습니다. Worker는 요청 2개까지 받고 OCR·Gemma는 각각 1개씩 직렬로 실행합니다. 재시도 가능한 실패는 LangGraph 상태 그래프로 1회 재실행합니다. Uvicorn 웹 worker는 큐가 분리되지 않도록 1개로 제한합니다. 같은 코드에서 `INFERENCE_BACKEND=local`로 EC2 단독 추론도 가능하지만 운영 경로는 아닙니다.

프로세스 재시작/배포/EC2 중지 시 대기/처리/멱등 상태가 사라집니다. 완료/실패 결과는 PostgreSQL 이력 저장 성공 시 재조회할 수 있습니다. 이 동작을 MVP의 명시적 제약으로 수용하며 자동 복구를 보장하지 않습니다. 종료 시 신규 접수를 중단하고 소비자를 종료하므로 처리 중이던 작업도 유실될 수 있습니다. 서비스 제공 시간에는 AI 인스턴스를 실행 상태로 유지해야 하며, 중지된 동안 서비스 백엔드는 작업을 대신 보관하지 않고 `503 AI_GATEWAY_UNAVAILABLE`과 직접 입력 경로를 제공합니다.

### 2.1 모델별 역할과 호출 조건

| 순서 | 모델·기술 | 역할 | 호출 조건 |
| --- | --- | --- | --- |
| 1 | MobileNetV3-Small | `RECEIPT`, `PRODUCT`, `OTHER` 입력 유형 판별 | 판독 가능한 모든 이미지 |
| 2 | PP-OCRv5 모바일 검출·한국어 모바일 인식 | 문자, 신뢰도와 좌표 추출 | 영수증 및 글자가 있는 포장 제품 |
| 3 | 키워드 규칙과 PostgreSQL 상품 카탈로그·별칭(정확 일치 → `pg_trgm` 유사도) | 표준 상품명, 식품 여부, 카테고리 확정 | OCR 후보가 있는 경우. 바코드 조회는 보류 |
| 4 | YOLO-World `yolov8s-worldv2` | 실물 사진의 포장 상품 영역 분리. 상품명·카테고리는 확정하지 않음 | 실물 사진(`PRODUCT`) |
| 5 | Ollama `gemma4:e2b` (`5.1B`, `Q4_K_M`) | 영수증: 규칙·카탈로그로 못 정한 상품행의 식품 여부·카테고리 제안. 실물: 상품 영역 이미지와 OCR 힌트로 상품명·카테고리 판별 | 영수증 미확정 행, 실물 사진 |
| 6 | 결정 규칙 | 원문 일치, 비식품, 중복, 필수값, 날짜와 상태 검증 | 모든 자체 분석 결과 |

영수증에서 Gemma는 OCR에 없는 상품을 만들지 않습니다. 모델이 고른 줄 번호가 실제 입력 줄이고 원문과 글자가 겹칠 때만 인정하며, 응답의 `name.value`는 모델 이름이 아니라 OCR 상품명으로 채웁니다. 모델·카탈로그가 정한 표준 이름은 `name.normalizedValue`로만 전달합니다. 실물 사진은 비전 모델이 이미지에서 직접 읽은 이름을 `name.value`로 쓰고 출처를 `VISION`으로 표시합니다.

입력 유형(`documentType.value`)의 `OTHER`는 메뉴판·문서·사람 사진처럼 분석 대상이 아닌 이미지를 뜻합니다. 식재료 카테고리는 백엔드 API 명세와 같은 `VEGETABLE`, `FRUIT`, `MEAT`, `SEAFOOD`, `DAIRY`, `TOFU_BEAN`, `GRAINS_NOODLE`, `PROCESSED_FOOD`, `SEASONING`, `BEVERAGE`, `OTHER`만 반환합니다(2026-10-08 `GRAIN_NOODLE`·`PROCESSED`·`ETC`에서 변경). 카테고리 `OTHER`는 식재료이지만 앞의 10개에 속하지 않을 때만 쓰며, 이름이 같은 입력 유형 `OTHER`와는 다른 필드입니다.

### 2.2 ERD 정합성 기준

이 API의 재고 후보는 `ingredients`에 저장하기 쉬운 이름과 타입을 사용합니다. 다만 분석 결과는 임시 후보이므로 `ingredient_id`, `refrigerator_id`, `created_at`, `updated_at`은 AI가 만들지 않고 서비스 백엔드가 재고 저장 시 채웁니다.

| API 필드 | ERD 열 | 규칙 |
| --- | --- | --- |
| `name.value` | `ingredients.name` | 사용자 확인 전에는 임시 후보이며 최대 100자로 검증 |
| `category.value` | `ingredients.category` | ERD의 11개 코드만 허용 |
| `storageType` | `ingredients.storage_type` | 문자열 `REFRIGERATED` 또는 `FROZEN`. 카테고리 기본 규칙으로 제안(`MEAT`·`SEAFOOD`는 `FROZEN`) |
| `measureType` | `ingredients.measure_type` | `COUNT` 또는 `WEIGHT` |
| `quantity.value` | `ingredients.quantity` | `COUNT`일 때만 1~100 정수, `WEIGHT`일 때 `null` |
| `weight.value` | `ingredients.weight_value` | `WEIGHT`일 때만 양수, `COUNT`일 때 `null` |
| `weight.unit` | `ingredients.weight_unit` | `COUNT`이면 `NONE`, `WEIGHT`이면 `G` 또는 `ML` |
| `expiration.date` | `ingredients.expiration_date` | 재고 저장 시 필수. AI가 확정하지 못하면 사용자가 날짜를 입력해야 저장 가능 |
| `image.objectKey` | `ingredients.ingredient_image_key` | 사용자 확정 후 서비스가 필요할 때 복사·연결하며 최대 512자로 검증 |

백엔드 MySQL ERD에는 분석 작업·피드백·상품·별칭·보관기간 테이블이 없습니다. 분석 작업의 큐와 진행 상태는 FastAPI 메모리에 두고, 완료·실패한 분석 결과와 사용자 피드백은 AI PostgreSQL(`receipt_ai`)에 저장합니다. 상품 카탈로그(식품안전나라 가공식품 DB 기반 약 23.8만 건과 큐레이션 항목)·별칭·보관기간 규칙(식약처 소비기한 참고값, USDA FoodKeeper)·레시피 원본은 AI PostgreSQL에서 관리합니다. 또한 백엔드 ERD에는 알레르기·비선호·취향 테이블이 없으므로 추천 API는 호출자가 전달한 preferenceTags와 제외 재료를 적용하며 AI가 백엔드의 사용자 취향 DB를 직접 조회하지 않습니다.

### 2.3 현재 검증 상태가 API에 미치는 영향

GPU Worker 전환 이후(2026-10-05~10-07) EC2 FastAPI → GPU Worker(Colab T4) 전체 경로의 측정값은 다음과 같습니다. 모두 소규모 표본이며 일부는 규칙 보완에 사용한 자료를 포함하므로 출시 정확도로 해석하지 않습니다.

| 평가 | 결과 | 비고 |
| --- | --- | --- |
| 정답을 작성한 영수증 8장·상품 28개 | 정밀도 91.3%, 재현율 75.0%, F1 82.3%, 일치 상품 수량 100%, 카테고리 81.0% | 앞의 3장은 규칙 보완에 사용, 뒤의 5장은 미사용 홀드아웃 |
| KORIE 한국 영수증 100장 | 성공 100/100. Worker 처리 평균 5.18초·p95 9.46초, API 평균 16.18초·p95 23.82초 | 로컬 평가용으로만 사용했고 이미지·원시 결과는 배포 Git에 포함하지 않음. 동시 요청 3건이라 API 시간에 큐 대기 포함. 상품 단위 정답이 없어 정확도는 미산출 |
| 실물 단일 포장 | 워밍 상태 약 3~6초, 상품명·용량 대체로 정상 | 정답 라벨셋 없음 |
| 실물 다중 포장 | YOLO-World로 11개 포장 11개 분리 | 상품명 정확도와 10초 목표는 미달 |

이전 CPU 단독 실험의 외부 영수증 21장 수치(반복 기준 정밀도 95.1%, 재현율 73.6%, 종합점수 83.0%, 전체 95% 완료시간 18.44초)는 2단계 문서에 기록으로만 남깁니다. 재현율·F1 목표 90%에 미달하므로 현재 파이프라인은 `RECOGNIZED`를 반환하지 않습니다. 어떤 상태든 사용자 확인 전에는 재고에 저장하지 않습니다.

따라서 API는 다음 원칙을 지킵니다.

- 모델 출력만으로 재고를 바로 저장하지 않고 항상 결과 확인 단계를 거칩니다.
- 긴 영수증, 상품행 누락 가능성, 비식품 후보, 깨진 상품명은 `NEEDS_REVIEW`로 반환합니다.
- `RECOGNIZED`는 별도 촬영 평가 자료와 실제 운영 환경 측정에서 승인 기준을 통과한 경로에만 허용합니다. 그 외 항목은 `NEEDS_REVIEW` 또는 `AI_ESTIMATED`로 반환합니다.
- `modelTrace`에 파이프라인·입력 분류 모델·OCR·LLM·정규화·정책 버전을 남깁니다.
- 처리시간을 넘긴 작업은 무한 재시도하지 않고 사용자 확인 또는 직접 입력으로 전환합니다.

## 3. 상태와 근거 설계

### 3.1 사용자 표시 상태

| API 값 | 사용자 표시 | 결정 기준 | 사용자 행동 |
| --- | --- | --- | --- |
| `RECOGNIZED` | 표시 없음 | 이미지에서 필수값을 직접 확인했고 검증 규칙을 통과함 | 결과를 그대로 등록하거나 수정 |
| `UNRECOGNIZED` | 미인식 | 입력 유형 또는 식재료를 식별할 근거를 찾지 못함. 비대상 이미지 전체는 `documentType=OTHER`와 빈 `items`로 반환 | 다시 촬영하거나 직접 입력 |
| `NEEDS_REVIEW` | 확인 필요 | 일부 값 누락, 낮은 화질, 모델 간 충돌, 비정상 날짜 등으로 자동 확정할 수 없음 | 표시된 필드를 확인·수정 |
| `AI_ESTIMATED` | AI 예상 | 식재료는 식별했지만 날짜가 이미지에 없어 승인된 보관기간 자료로 기간을 추정함 | 추정 근거를 보고 날짜를 입력·확정 |

### 3.2 상태 우선순위

한 항목에 여러 조건이 동시에 발생하면 다음 순서로 최종 상태를 결정합니다.

```text
UNRECOGNIZED > NEEDS_REVIEW > AI_ESTIMATED > RECOGNIZED
```

예를 들어 우유는 식별했지만 소비기한이 보이지 않고 이미지도 심하게 흐리다면 `AI_ESTIMATED`가 아니라 `NEEDS_REVIEW`를 반환합니다. 품질 문제를 감춘 채 추정값을 제공하지 않기 위함입니다. 카탈로그 유사도(`CATALOG_FUZZY`)로만 카테고리를 정한 항목도 `NEEDS_REVIEW`입니다.

예외로, 실물 사진에서 비전 모델이 상품을 직접 식별한 항목은 포장 글자의 OCR 신뢰도가 낮다는 이유(`LOW_OCR_CONFIDENCE`)만으로 `NEEDS_REVIEW`로 내리지 않습니다. 이 경우 OCR 신뢰도는 상품 판정 근거가 아니기 때문입니다. 흐림·글자 없음 등 다른 품질 문제는 그대로 `NEEDS_REVIEW`로 처리합니다.

### 3.3 필드별 출처

항목 전체 상태와 별개로 각 필드는 출처를 가집니다.

| 출처 | 의미 |
| --- | --- |
| `OCR` | 이미지의 문자 영역에서 직접 읽음 |
| `VISION` | 실물 형태 또는 패키지 특징으로 인식함 |
| `BARCODE` | 바코드와 상품 DB로 확인함 |
| `RECEIPT_LINE` | 영수증 상품 행에서 읽음 |
| `CATALOG` | 승인된 상품·별칭 보조 자료에서 정확히 일치함 |
| `CATALOG_FUZZY` | 정확 일치가 없어 상품 카탈로그 유사도(`pg_trgm`)로 근접 매칭함. 신뢰도를 유사도 값으로 낮추고 `NEEDS_REVIEW`로 처리 |
| `MODEL_INFERENCE` | 이미지 또는 OCR 근거를 바탕으로 모델이 후보를 제안함 |
| `BUSINESS_RULE` | 서비스의 명시적인 기본 규칙으로 채움 |
| `KNOWLEDGE_ESTIMATE` | 승인된 보관기간 보조 자료에서 추정함 |
| `USER_CONFIRMED` | 사용자가 확인하거나 수정함 |

소비기한 알림은 `OCR`, `BARCODE`, `USER_CONFIRMED` 값을 우선합니다. `KNOWLEDGE_ESTIMATE`는 실제 표시 날짜가 아니며 화면에서도 반드시 `AI 예상`으로 구분합니다.

### 3.4 개수와 측정량 규칙

| 필드 | 의미 | 예시 |
| --- | --- | --- |
| `measureType` | ERD 측정 방식 | `COUNT` 또는 `WEIGHT` |
| `quantity.value` | `COUNT` 재료의 개수 | 달걀 10개이면 `10` |
| `weight.value` | `WEIGHT` 재료의 총 중량·용량 | 우유 500ml이면 `500` |
| `weight.unit` | 측정 단위 | `COUNT`이면 `NONE`, `WEIGHT`이면 `G` 또는 `ML` |
| `source` | 값을 확인한 근거 | `OCR`, `BARCODE`, `RECEIPT_LINE`, `MODEL_INFERENCE`, `USER_CONFIRMED` 등 |

- `500g`, `1kg` 등 중량 표시는 각각 `500 G`, `1000 G`로 저장합니다.
- `500ml`, `1L` 등 부피 표시는 각각 `500 ML`, `1000 ML`로 저장합니다.
- 대소문자와 공백 차이는 정규화하지만 원문은 `evidenceText`에 보관합니다.
- 단위 없는 숫자를 용량으로 추정하지 않습니다.
- `kg ↔ g`, `L ↔ ml` 이외의 밀도 기반 환산은 하지 않습니다.
- 상품명이나 포장에 용량(`g`, `kg`, `ml`, `L`)이 보이면 개수 표기보다 용량을 우선해 `measureType=WEIGHT`로 만듭니다. `2개입 500g`은 `weight.value=500`, `weight.unit=G` 후보가 되고 `2개입`을 포함한 원문은 `name.evidenceText`에 남습니다. 별도로 `NEEDS_REVIEW`를 강제하지는 않습니다.
- 영수증 수량 열에서 구매 개수를 읽은 경우 `WEIGHT` 항목에도 `quantity`에 그 구매 개수를 함께 담습니다(예: 우유 1L 2개 → `WEIGHT 1000 ML` + `quantity.value=2`). ERD는 한 행에 개수와 중량을 동시에 저장하지 않으므로, 재고 저장 시 백엔드가 `measureType`에 맞는 값만 저장하거나 구매 개수만큼 행을 나눕니다.
- 용량이 없고 개수(`개`, `개입`, `EA`)나 수량 열 값만 있으면 `COUNT`, 둘 다 없으면 `COUNT 1`을 `BUSINESS_RULE` 출처로 제안합니다.
- 사용자가 확인 화면에서 개수 관리로 바꾸면 `measureType=COUNT`, `quantity=2`, `weight=null`, `weight.unit=NONE`으로 확정합니다.

## 4. 엔드포인트 목록

기본 경로는 `/ai/v1`이며, 모델 변경이 아니라 API 계약이 깨질 때만 버전을 올립니다.

| Method | Endpoint | 기능 |
| --- | --- | --- |
| `POST` | `/ai/v1/analyses` | 이미지 분석 작업 생성 |
| `GET` | `/ai/v1/analyses/{analysis_id}` | 작업 상태와 분석 결과 조회. Swagger 경로 변수명은 `analysis_id` |
| `POST` | `/ai/v1/analyses/{analysisId}/feedback` | 사용자 확정값 전달 |
| `POST` | `/ai/v1/recipe-recommendations` | 확정 재고 ID와 취향을 검증하고 레시피 작업 접수, HTTP 202 |
| `GET` | `/ai/v1/recipe-recommendations/{jobId}` | 레시피 진행 상태와 최종 추천/재고 ID별 가상 배분 조회 |
| `GET` | `/ai/v1/recipe-sync/changes` | 백엔드가 AI PostgreSQL의 변경 레시피를 커서 기반으로 조회 |
| `GET` | `/ai/v1/models/status` | 모델 준비 여부와 큐 상태 확인 |
| `GET` | `/health/live` | 프로세스 생존 확인. 인증 없음 |
| `GET` | `/health/ready` | 모델 포함 준비 상태. 준비되면 `200`, 아니면 `503` |

`/health/live`를 제외한 모든 엔드포인트는 `X-Internal-API-Key` 헤더로 서비스 간 인증을 합니다.

이미지는 AI API에 Base64로 직접 전달하지 않습니다. 서비스 백엔드가 접근 시간이 제한된 저장소 참조를 전달하여 요청 크기와 메모리 사용량을 줄입니다.

### 4.1 분석 완료 콜백 (AI → 백엔드)

분석이 끝나면(`COMPLETED` 또는 `FAILED`) AI 서버가 백엔드로 결과를 보냅니다. 이 콜백의 계약은 백엔드가 소유한 [재고 인식 결과 콜백 API 명세](https://github.com/100-hours-a-week/KTB4-5th-wiki/wiki/API-%EB%AA%85%EC%84%B8)를 기준으로 하며, 아래는 AI 쪽 구현이 그 명세를 어떻게 채우는지 정리한 것입니다. 주소는 환경설정(`CALLBACK_URL`)으로 고정하며 클라이언트가 요청마다 지정하지 않습니다.

운영(`APP_ENV=production`)에서는 `CALLBACK_URL`과 `CALLBACK_API_KEY`가 모두 필수이며, 하나라도 없으면 서버가 시작되지 않습니다. 콜백 생성 시 `COMPLETED`는 `result`만, `FAILED`는 `error`만 갖도록 검증합니다. 종료됐지만 결과가 없는 내부 비정상 상태는 `FAILED`·`INTERNAL_ERROR`로 정규화합니다. `estimatedRange.from`은 `to`보다 늦을 수 없고, `quantity`와 `weight.value`는 0 이상이어야 합니다.

| 항목 | 값 |
| --- | --- |
| 메서드·경로 | `POST /api/v1/internal/image-analyses/callback` |
| 헤더 | `Content-Type: application/json`, `X-Internal-API-Key: <CALLBACK_API_KEY>`(AI→BE 서비스 인증 키) |
| 구현 | AI 레포 `fastapi/app/adapters/callback.py`의 `build_callback_payload()` |

#### 요청 본문

콜백 본문은 5.2절 GET 응답보다 단순한 평면 구조입니다. GET 응답의 출처·신뢰도·근거 문자열은 제외하지만, 항목별 확인 사유인 `reviewReasons`는 같은 구조로 포함합니다.

| 필드 | 타입 | null | AI가 채우는 값 |
| --- | --- | --- | --- |
| `analysisId` | String | X | 접수 시 발급한 분석 ID |
| `status` | String | X | `COMPLETED` 또는 `FAILED` |
| `completedAt` | String | X | 분석 종료 시각. 시간대를 포함한 ISO 8601이며 AI는 UTC(`Z`)로 보냄 |
| `result` | Object | O | `COMPLETED`이면 결과, `FAILED`이면 `null`. 결과 없이 완료된 작업은 `FAILED` + `INTERNAL_ERROR`로 보냄 |
| `result.documentType` | String | X | `RECEIPT`, `PRODUCT`, `OTHER` |
| `result.items[]` | Array | X | 인식 항목. 없으면 빈 배열 |
| `items[].itemId` | String | X | 분석 안에서 항목을 구분하는 ID(`item_001`부터) |
| `items[].displayStatus` | String | X | GET 값 그대로. 단 측정 방식에 필요한 값이 없으면(`COUNT`인데 `quantity=0`, `WEIGHT`인데 `weight.value=0`) `NEEDS_REVIEW` |
| `items[].name` | String | O | `name.value`(원본 인식명) → 없으면 `name.normalizedValue` → 둘 다 없으면 `null` |
| `items[].category` | String | O | 6절 목록의 11개 카테고리 값 |
| `items[].storageType` | String | O | `REFRIGERATED` 또는 `FROZEN` |
| `items[].measureType` | String | O | `COUNT` 또는 `WEIGHT` |
| `items[].quantity` | Integer | X | GET의 `quantity.value`(0~100). `COUNT`·`WEIGHT` 모두 보내며, 규칙 기본값(`BUSINESS_RULE`)으로 제안한 수량도 검토 후보로 보냄. 수량 정보가 없으면 `0` |
| `items[].weight.value` | Number | X | `WEIGHT`의 중량·용량. 읽지 못했거나 0 이하이거나 `COUNT`이면 `0`. `트랜스지방 0g` 같은 0 표기는 포장 용량으로 읽지 않음 |
| `items[].weight.unit` | String | X | `WEIGHT`이면 `G`·`ML`, 중량을 읽지 못했거나 `COUNT`이면 `NONE` |
| `items[].expiration.date` | String | O | 이미지에서 읽은 소비기한 `YYYY-MM-DD`. 없으면 `null` |
| `items[].expiration.dateType` | String | X | `USE_BY`, `UNKNOWN`, `ESTIMATED_CONSUMPTION_WINDOW`. 백엔드 명세의 `SELL_BY`는 AI가 만들지 않음 |
| `items[].expiration.estimatedRange` | Object | O | 보관기간 규칙으로 추정한 `{from, to}`. 없으면 `null` |
| `items[].reviewReasons` | Array | X | GET과 동일한 `{field, code, messages}` 객체 배열. 사유가 없으면 `[]` |
| `error` | Object | O | `COMPLETED`이면 `null`, `FAILED`이면 `{code, message, retryable, retryAfterMs}`. 재시도할 수 없는 오류는 `retryAfterMs=null` |

인식하지 못한 수량·중량은 `null` 대신 `0`(중량 단위는 `NONE`)으로 보냅니다. GET 응답이 영수증에 수량이 없어 `quantity.value=1`(`source=BUSINESS_RULE`)을 제안한 경우 콜백에도 그 값을 사용자가 검토할 후보로 그대로 보내며, 값의 출처와 확인 필요 여부는 `reviewReasons`가 설명합니다. 측정 방식에 필요한 값이 `0`이면 그 항목은 `NEEDS_REVIEW`로 표시합니다. AI 서버는 보내기 전에 `status`와 `result`·`error` 조합, `estimatedRange.from ≤ to`, 0 이상의 수량·중량을 스키마로 검증하며, 콜백 생성·전송 중 오류가 나도 분석 결과는 유지되고 다음 작업 처리는 계속됩니다.

```json
{
  "analysisId": "ana_02JEXAMPLE",
  "status": "COMPLETED",
  "completedAt": "2026-10-08T01:00:00Z",
  "result": {
    "documentType": "RECEIPT",
    "items": [
      {
        "itemId": "item_001",
        "displayStatus": "AI_ESTIMATED",
        "name": "서울우유",
        "category": "DAIRY",
        "storageType": "REFRIGERATED",
        "measureType": "WEIGHT",
        "quantity": 1,
        "weight": {"value": 1000.0, "unit": "ML"},
        "expiration": {
          "date": null,
          "dateType": "ESTIMATED_CONSUMPTION_WINDOW",
          "estimatedRange": {"from": "2026-10-15", "to": "2026-10-31"}
        },
        "reviewReasons": [
          {"field": "ITEM", "code": "ITEM_REVIEW_REQUIRED", "messages": ["현재 영수증 모델은 사용자 확인이 필요합니다."]},
          {"field": "EXPIRATION", "code": "EXPIRATION_NOT_FOUND", "messages": ["영수증에서 확정 가능한 소비기한을 찾지 못했습니다."]},
          {"field": "EXPIRATION", "code": "EXPIRATION_ESTIMATED", "messages": ["표시된 소비기한이 없어 보관 조건을 기준으로 예상했습니다."]}
        ]
      },
      {
        "itemId": "item_002",
        "displayStatus": "NEEDS_REVIEW",
        "name": "친환경 애호박",
        "category": "VEGETABLE",
        "storageType": "REFRIGERATED",
        "measureType": "COUNT",
        "quantity": 1,
        "weight": {"value": 0, "unit": "NONE"},
        "expiration": {"date": null, "dateType": "UNKNOWN", "estimatedRange": null},
        "reviewReasons": [
          {"field": "ITEM", "code": "ITEM_REVIEW_REQUIRED", "messages": ["현재 영수증 모델은 사용자 확인이 필요합니다."]},
          {"field": "EXPIRATION", "code": "EXPIRATION_NOT_FOUND", "messages": ["영수증에서 확정 가능한 소비기한을 찾지 못했습니다."]}
        ]
      }
    ]
  },
  "error": null
}
```

```json
{
  "analysisId": "ana_04JEXAMPLE",
  "status": "FAILED",
  "completedAt": "2026-10-08T01:00:00Z",
  "result": null,
  "error": {
    "code": "DEPENDENCY_UNAVAILABLE",
    "message": "원격 GPU 추론 작업자를 호출하지 못했습니다.",
    "retryable": true,
    "retryAfterMs": 5000
  }
}
```

#### 백엔드 응답과 재전송

백엔드는 정상 수신하면 `FAILED` 콜백이어도 `200`과 `{"code": "IMAGE-200-003", "message": ..., "data": {"analysisId": ...}}`를 반환하고, 같은 결과가 다시 와도 중복 반영하지 않습니다. AI는 `2xx`를 받으면 전달을 끝내며 응답 본문은 해석하지 않습니다.

| 백엔드 응답 또는 통신 결과 | AI 처리 |
| --- | --- |
| `2xx` | 전달 종료 |
| `400`(`GLOBAL-400-001`), `401`(`IMAGE-401-001`), `409`, 그 밖의 응답 | 재전송하지 않고 운영 경고 로그 |
| `429`, `500`, `502`, `503`(`IMAGE-503-003`), `504` | 같은 본문 재전송 |
| 연결 실패·타임아웃 | 같은 본문 재전송 |

AI 서버는 `200`부터 `299`까지의 모든 `2xx` 응답을 콜백 전달 성공으로 판단합니다. 일반적으로 사용하는 상태는 다음과 같습니다.

| HTTP 상태 | 의미 | 콜백에서의 처리 |
| --- | --- | --- |
| `200 OK` | 콜백을 동기적으로 수신·저장하고 응답 본문을 반환 | 전달 성공 |
| `201 Created` | 콜백 수신으로 새 결과 리소스를 생성 | 전달 성공 |
| `202 Accepted` | 콜백을 접수했으며 백엔드 내부 처리는 비동기로 계속됨 | 전달 성공 |
| `204 No Content` | 콜백을 정상 처리했으며 응답 본문 없음 | 전달 성공 |

현재 백엔드의 표준 정상 응답은 본문을 포함한 `200 OK`이며, 다른 `2xx`를 반환하더라도 AI 서버는 같은 콜백을 재전송하지 않습니다.

재전송은 분석을 다시 실행하지 않고 이미 만든 `analysisId`, `status`, `completedAt`, `result`, `error`를 그대로 보냅니다. 현재 설정은 요청당 timeout 5초, 최대 3회 시도(0.25초·0.5초 대기)입니다. 재전송 상태는 메모리에만 있으므로 AI 프로세스 재시작 이후 전달은 보장하지 않으며, 콜백 전달 실패는 분석 결과를 `FAILED`로 바꾸지 않습니다. GET은 정상 폴링이 아니라 콜백 누락 확인용입니다.

백엔드는 분석 접수 시 `analysisId`와 자기 사용자 요청의 관계를 백엔드 소유 임시 상태에 보관해야 합니다. 이 저장 방식과 TTL은 현재 백엔드 ERD에 없으므로 백엔드 팀이 별도로 확정합니다. 예상 완료 제한시간이 지나도록 콜백을 받지 못한 작업에만 GET 확인을 시작하고, 설정된 횟수만 조회한 뒤 재요청 또는 직접 입력으로 종료합니다. 완료 제한시간과 확인 횟수는 실제 95%·99% 완료시간을 측정한 뒤 정하며 무기한 폴링하지 않습니다.

## 5. 이미지 분석 API 명세

### 5.1 분석 작업 생성

`POST /ai/v1/analyses`

#### 요청

```json
{
  "requestId": "req_01JEXAMPLE",
  "refrigeratorId": 17,
  "image": {
    "objectKey": "uploads/user-scope/2026/08/31/image-001.webp",
    "sha256": "72d88f091e4062e4f02c8fcbb0fd30b27a657e3250f574d9050875caa10f3260"
  },
  "inputHint": "AUTO",
  "locale": "ko-KR",
  "timezone": "Asia/Seoul"
}
```

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `requestId` | Y | 중복 요청 방지를 위한 서비스 요청 ID |
| `refrigeratorId` | N | 양의 정수. 개인 보정을 조회할 냉장고 ID. 기존 요청 호환을 위해 생략할 수 있지만, 개인 보정 기능을 사용하려면 반드시 전달 |
| `image.objectKey` | Y | 서비스가 발급하고 소유권을 확인한 S3 객체 키. 버킷은 서버 설정으로 고정 |
| `image.sha256` | Y | 중복 분석 캐시와 무결성 확인. 클라이언트 값은 참고값이며 서비스가 업로드 객체에서 다시 계산·검증 |
| `inputHint` | N | `AUTO`, `RECEIPT`, `PRODUCT` 중 하나. 생략하면 `AUTO` |
| `locale` | N | OCR 언어 및 날짜 형식 해석에 사용. 생략하면 `ko-KR` |
| `timezone` | N | 날짜 검증 기준 시간대. 생략하면 `Asia/Seoul` |

현재 `timezone`은 비어 있지 않은 문자열인지까지만 요청 단계에서 검사합니다. 실행 환경이 알 수 없는
timezone이면 분석 기준일 계산에서 UTC로 폴백합니다. 따라서 백엔드는 IANA timezone 이름을
검증해 전달해야 하며 현재 AI API가 잘못된 timezone을 HTTP `400`으로 거절한다고 가정하면 안 됩니다.

분석 요청과 이후 피드백 요청에는 같은 냉장고의 `refrigeratorId`를 전달합니다. 냉장고 접근 권한은
백엔드가 검증합니다. 분석 요청에서 이 값을 생략하면 기존 카탈로그만 조회하므로,
해당 냉장고에서 이전에 수정한 이름·카테고리는 적용되지 않습니다.

#### SHA-256 생성과 검증

`image.sha256`은 `.env`에 넣는 고정 설정값이나 API 비밀키가 아닙니다. 이미지 파일마다 실제
바이트를 SHA-256으로 계산한 64자리 16진수 문자열입니다. 이미지가 달라지면 이 값도 달라집니다.

```python
import hashlib

sha256 = hashlib.sha256(image_bytes).hexdigest()
```

업로드를 담당하는 서비스 백엔드는 S3 업로드가 완료된 뒤 실제 객체의 바이트를 기준으로 해시를
계산하거나, 서버가 검증한 업로드 해시를 확정해 `objectKey`와 함께 AI API에 전달합니다. PWA가
계산한 값을 전달할 수는 있지만 백엔드가 검증하지 않은 클라이언트 값을 그대로 신뢰하지 않습니다.

원격 추론에서는 EC2 FastAPI가 Worker에 서명 URL과 같은 SHA-256을 전달합니다. Worker는 URL에서
받은 이미지 바이트의 SHA-256을 다시 계산해 요청값과 비교하고, 다르면 분석하지 않고
`INVALID_REQUEST`로 종료합니다. 이를 통해 업로드 후 객체 교체, 잘못된 URL·객체 키, 불완전한
다운로드로 EC2와 Worker가 서로 다른 이미지를 분석하는 상황을 막습니다.

```text
X-Internal-API-Key / X-Worker-API-Key → 호출 권한 확인
S3 서명 URL                              → 제한된 시간 동안 이미지 읽기 허용
image.sha256                             → 내려받은 이미지 내용의 무결성 확인
```

따라서 SHA-256은 API 키를 대신하지 않고 외부에 노출돼도 인증 권한을 주지 않습니다.

#### 응답

```json
{
  "analysisId": "ana_01JEXAMPLE",
  "status": "QUEUED",
  "submittedAt": "2026-08-31T01:15:00Z",
  "pollAfterMs": 1000
}
```

성공 시 HTTP `202 Accepted`를 반환합니다.

처음 접수한 요청은 일반적으로 `status=QUEUED`, `pollAfterMs=1000`입니다. 동일한 `requestId`와
동일한 요청 내용을 다시 보내면 새 작업을 만들지 않고 기존 작업을 반환하므로 `status`가
`QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED` 중 하나일 수 있습니다. 기존 작업이 이미
`COMPLETED` 또는 `FAILED`이면 `pollAfterMs=0`입니다.

AI 서버는 접수 단계에서 요청 형식·인증·멱등성만 검사하고 이미지를 열지 않습니다. 객체 존재 여부, 크기(15MB)·해상도(4천만 픽셀) 제한, 형식(JPEG·PNG·WebP), `sha256` 일치는 분석 중 Worker(로컬 모드에서는 FastAPI)가 이미지를 내려받은 뒤 검사하며, 위반하면 HTTP 오류가 아니라 `FAILED` 결과로 기록합니다. 따라서 접수 전에 서비스는 로그인 사용자에게 발급한 업로드 경로인지, 허용된 버킷·파일 형식·크기인지, 객체가 실제로 존재하는지를 확인합니다. `sha256`은 PWA가 보낸 값을 그대로 신뢰하지 않고 업로드 완료 시 서버 또는 저장소 검증 절차에서 얻은 값과 대조합니다. 검증된 객체 키와 해시만 분석 작업에 고정하여 다른 사용자의 객체 키 대입과 업로드 후 파일 교체를 막습니다.

내부 단계는 `QUEUED`, `CLASSIFYING`, `EXTRACTING`, `ENRICHING`, `VALIDATING`으로 추적합니다. PWA에는 내부 모델 이름을 노출하지 않습니다. 인메모리 큐에서 기다릴 때는 `QUEUED`, 소비자가 가져간 뒤에는 `PROCESSING`, 종료 후에는 `COMPLETED` 또는 `FAILED`로 보여줍니다. 별도 메시지 재전달이나 영속 단계 점유는 없으며 한 작업은 소비자 하나가 순서대로 처리합니다.

`requestId` 멱등성과 대기·처리 중인 작업 상태는 FastAPI 프로세스 수명으로 제한됩니다. 재시작 뒤 처리 중이던 작업은 `404 ANALYSIS_NOT_FOUND`가 될 수 있으며, 서비스 백엔드는 다시 접수하거나 직접 입력을 제공합니다. 재시작 뒤 같은 `requestId`로 다시 접수하면 새 `analysisId`가 발급되고, 이전 분석 이력은 새 분석으로 대체됩니다.

완료·실패한 결과는 메모리에 완료 후 1시간(`ANALYSIS_RESULT_TTL_SECONDS=3600`), 최대 1,000건(`ANALYSIS_RESULT_MAX_ENTRIES`) 보관하고, 이와 별도로 AI PostgreSQL에 저장하며 purge_after 기본값은 접수시각 + 90일입니다. 메모리에서 지워졌거나 재시작된 뒤에도 조회와 피드백은 PostgreSQL 이력으로 처리하며, 이력이 없거나 DB 조회가 실패하면 `404 ANALYSIS_NOT_FOUND`입니다. purge_expired_analyses 함수의 외부 스케줄 실행이 필요하며 조회 쿼리는 purge_after 만료를 직접 검사하지 않으므로 90일 경과만으로 자동 404가 되지는 않습니다.

### 5.2 분석 결과 조회

`GET /ai/v1/analyses/{analysis_id}`

백엔드는 이 절의 `AnalysisView` 응답 형식으로 연동합니다.

#### 최상위 필드

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `analysisId` | string | 접수 시 발급한 분석 ID |
| `status` | `QUEUED` \| `PROCESSING` \| `COMPLETED` \| `FAILED` | 공개 작업 상태 |
| `stage` | `QUEUED` \| `CLASSIFYING` \| `EXTRACTING` \| `ENRICHING` \| `VALIDATING` \| `COMPLETED` \| `FAILED` | 내부 처리 단계. 화면에는 `status`만 사용 |
| `submittedAt`, `startedAt`, `completedAt` | ISO-8601 UTC(`Z`) 또는 `null` | 접수·처리 시작·종료 시각 |
| `result` | object 또는 `null` | `COMPLETED`일 때만 분석 결과. 완료 콜백의 `result`는 이 객체를 평면 구조로 줄인 것(4.1절) |
| `error` | object 또는 `null` | `FAILED`일 때만 `code`, `message`, `retryable`, `retryAfterMs` |

#### `result` 필드

| 필드 | 설명 |
| --- | --- |
| `documentType` | `{value, confidence}`. `value`는 `RECEIPT`, `PRODUCT`, `OTHER`. `OTHER`이면 `items`는 빈 배열 |
| `imageQuality` | `{score, issues}`. `issues`는 `LOW_OCR_CONFIDENCE`, `NO_TEXT` |
| `items[]` | 재고 후보 목록. 아래 항목 필드 참고 |
| `modelTrace` | `pipelineVersion`, `classifierVersion`, `ocrVersion`, `llmModel`, `normalizerVersion`, `policyVersion` |

#### 항목(`items[]`) 필드

| 필드 | 설명 |
| --- | --- |
| `itemId` | 분석 안에서만 유일한 ID(`item_001`부터) |
| `displayStatus` | `RECOGNIZED`, `UNRECOGNIZED`, `NEEDS_REVIEW`, `AI_ESTIMATED` 중 하나 |
| `name` | `{value, normalizedValue, source, confidence, evidenceText}`. 아래 상품명 규칙 참고 |
| `category` | `{value, source, confidence}`. `source`는 `BUSINESS_RULE`, `CATALOG`, `CATALOG_FUZZY`, `MODEL_INFERENCE` |
| `storageType` | **문자열** `REFRIGERATED` 또는 `FROZEN`. 카테고리 기본 규칙(`MEAT`·`SEAFOOD`는 `FROZEN`)으로 채움 |
| `measureType` | `COUNT` 또는 `WEIGHT` |
| `quantity` | `{value, source, confidence}` 또는 `null`. `COUNT`는 항상 있고, `WEIGHT`는 영수증 수량 열을 읽은 경우에만 구매 개수로 채움(3.4절) |
| `weight` | `{value, unit, source, confidence, evidenceText}`. `COUNT`이면 `value=null`, `unit=NONE` |
| `expiration` | `{date, dateType, source, confidence, evidenceText, estimatedRange, assumptions, evidenceIds}`. 모든 키가 항상 존재 |
| `reviewReasons` | 항목별 확인 사유 객체 배열. 확인 사유가 없으면 빈 배열 |

`expiration.dateType`은 `USE_BY`(이미지에 표시된 소비기한·유통기한, `date` 채움), `ESTIMATED_CONSUMPTION_WINDOW`(보관기간 규칙 추정, `date=null`, `estimatedRange` 채움), `UNKNOWN`(근거 없음) 중 하나입니다.

#### 확인 사유(`reviewReasons[]`) 필드

`name.value`는 해당 `items[]` 객체가 어떤 상품인지 나타냅니다. `reviewReasons[].field`는 그 상품의 어느 값을 확인해야 하는지 구분하며, 상품을 다시 식별하는 필드가 아닙니다.

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `field` | enum | 확인할 대상. `ITEM`, `NAME`, `CATEGORY`, `STORAGE_TYPE`, `MEASURE_TYPE`, `QUANTITY`, `WEIGHT`, `EXPIRATION`, `IMAGE` 중 하나 |
| `code` | enum | 프론트엔드·백엔드가 분기에 사용할 안정적인 확인 사유 코드 |
| `messages` | string[] | 사용자에게 보여줄 설명. 최소 1개의 빈 문자열이 아닌 값 |

| `code` | `field` | 의미 |
| --- | --- | --- |
| `ITEM_REVIEW_REQUIRED` | `ITEM` | 항목 전체에 대한 사용자 확인 필요 |
| `IMAGE_QUALITY_REVIEW_REQUIRED` | `IMAGE` | 이미지 품질 문제로 결과 확인 필요 |
| `EXPIRATION_NOT_FOUND` | `EXPIRATION` | 이미지에서 확정 가능한 소비기한을 찾지 못함 |
| `EXPIRATION_ESTIMATED` | `EXPIRATION` | 보관 조건과 참고 규칙으로 소비 가능 기간을 추정함 |
| `EXPIRATION_BASIS_FALLBACK` | `EXPIRATION` | 구매일·제조일이 없어 분석일을 추정 기준일로 사용함 |
| `QUANTITY_DEFAULTED` | `QUANTITY` | 수량을 읽지 못해 1개를 기본 후보로 제안함 |
| `CATEGORY_FUZZY_MATCHED` | `CATEGORY` | 유사 상품명을 기준으로 카테고리를 추정함 |

#### 상품명 규칙

| 필드 | 영수증 | 실물 사진 |
| --- | --- | --- |
| `name.value` | OCR 상품명에서 행번호·가격·용량·기호만 뗀 이름. Gemma·카탈로그 이름으로 덮어쓰지 않음 | 비전 모델·카탈로그가 정한 상품명 |
| `name.normalizedValue` | 카탈로그 표준명 또는 Gemma가 제안한 정규화 이름 | `value`와 같음 |
| `name.evidenceText` | OCR 원문 | 해당 OCR 줄 또는 모델 생성 줄 |
| `name.source` | `RECEIPT_LINE` | `VISION`, `OCR`, `CATALOG`, `CATALOG_FUZZY` |

예를 들어 Gemma가 `불향차돌떡볶이`를 `떡볶이`로 줄여 반환해도 `name.value`는 `불향차돌떡볶이`, `name.normalizedValue`는 `떡볶이`입니다. 재고 등록 화면의 기본 이름은 `name.value`를 사용합니다.

#### 완료 예시: 영수증

아래 예시는 계약 설명용이며 실제 코드 스키마로 생성했습니다.

```json
{
  "analysisId": "ana_02JEXAMPLE",
  "status": "COMPLETED",
  "stage": "COMPLETED",
  "submittedAt": "2026-10-07T23:45:48.270945Z",
  "startedAt": "2026-10-07T23:45:48.271096Z",
  "completedAt": "2026-10-07T23:45:51.274497Z",
  "result": {
    "documentType": {"value": "RECEIPT", "confidence": 0.79},
    "imageQuality": {"score": 0.987, "issues": []},
    "items": [
      {
        "itemId": "item_001",
        "displayStatus": "AI_ESTIMATED",
        "name": {
          "value": "서울우유",
          "normalizedValue": "서울우유",
          "source": "RECEIPT_LINE",
          "confidence": 0.96,
          "evidenceText": "서울우유 1L"
        },
        "category": {"value": "DAIRY", "source": "BUSINESS_RULE", "confidence": 0.96},
        "storageType": "REFRIGERATED",
        "measureType": "WEIGHT",
        "quantity": {"value": 2, "source": "OCR", "confidence": 0.96},
        "weight": {"value": 1000.0, "unit": "ML", "source": "OCR", "confidence": 0.96, "evidenceText": "1L"},
        "expiration": {
          "date": null,
          "dateType": "ESTIMATED_CONSUMPTION_WINDOW",
          "source": "KNOWLEDGE_ESTIMATE",
          "confidence": 0.5,
          "evidenceText": null,
          "estimatedRange": {"from": "2026-10-15", "to": "2026-10-31"},
          "assumptions": [
            "영수증에서 확인한 구매일 2026-10-07",
            "보관 가능 기간 8~24일 적용",
            "보관 방식: REFRIGERATED",
            "포장 개봉 여부 확인 안 됨"
          ],
          "evidenceIds": ["shelf-life-rule-31"]
        },
        "reviewReasons": [
          {
            "field": "ITEM",
            "code": "ITEM_REVIEW_REQUIRED",
            "messages": ["현재 영수증 모델은 사용자 확인이 필요합니다."]
          },
          {
            "field": "EXPIRATION",
            "code": "EXPIRATION_NOT_FOUND",
            "messages": ["영수증에서 확정 가능한 소비기한을 찾지 못했습니다."]
          },
          {
            "field": "EXPIRATION",
            "code": "EXPIRATION_ESTIMATED",
            "messages": ["표시된 소비기한이 없어 보관 조건을 기준으로 예상했습니다. 출처: 식약처 소비기한 참고값(강화우유·유당분해우유 대리 적용, 흰우유 자체 기준 없음)"]
          }
        ]
      },
      {
        "itemId": "item_002",
        "displayStatus": "NEEDS_REVIEW",
        "name": {
          "value": "친환경 애호박",
          "normalizedValue": "친환경 애호박",
          "source": "RECEIPT_LINE",
          "confidence": 0.94,
          "evidenceText": "친환경 애호박"
        },
        "category": {"value": "VEGETABLE", "source": "BUSINESS_RULE", "confidence": 0.94},
        "storageType": "REFRIGERATED",
        "measureType": "COUNT",
        "quantity": {"value": 1, "source": "OCR", "confidence": 0.94},
        "weight": {"value": null, "unit": "NONE", "source": "BUSINESS_RULE", "confidence": 1.0, "evidenceText": "영수증 수량 열: 1"},
        "expiration": {
          "date": null,
          "dateType": "UNKNOWN",
          "source": null,
          "confidence": null,
          "evidenceText": null,
          "estimatedRange": null,
          "assumptions": [],
          "evidenceIds": []
        },
        "reviewReasons": [
          {
            "field": "ITEM",
            "code": "ITEM_REVIEW_REQUIRED",
            "messages": ["현재 영수증 모델은 사용자 확인이 필요합니다."]
          },
          {
            "field": "EXPIRATION",
            "code": "EXPIRATION_NOT_FOUND",
            "messages": ["영수증에서 확정 가능한 소비기한을 찾지 못했습니다."]
          }
        ]
      }
    ],
    "modelTrace": {
      "pipelineVersion": "receipt-analysis-0.1.0",
      "classifierVersion": "mobilenetv3-small-input-type-v1",
      "ocrVersion": "pp-ocrv5-korean-mobile",
      "llmModel": "gemma4:e2b",
      "normalizerVersion": "receipt-normalizer-0.1.0",
      "policyVersion": "receipt-policy-0.1.0"
    }
  },
  "error": null
}
```

#### 실물 사진

실물 사진은 `result.documentType.value=PRODUCT`이며 항목 형식은 영수증과 같습니다. 한 사진에서 여러 포장이 검출되면 여러 항목을 반환합니다. 이미지에 보이는 소비기한 날짜는 상품이 하나만 검출됐을 때만 그 항목에 연결하고, 여러 상품이면 어느 상품의 날짜인지 알 수 없어 연결하지 않습니다. 구매일을 알 수 없으므로 보관기간 추정은 항상 분석일 기준이며 신뢰도 0.35입니다.

#### 처리 중·실패 예시

```json
{"analysisId": "ana_03JEXAMPLE", "status": "PROCESSING", "stage": "EXTRACTING", "submittedAt": "2026-10-07T23:45:48Z", "startedAt": "2026-10-07T23:45:49Z", "completedAt": null, "result": null, "error": null}
```

```json
{
  "analysisId": "ana_04JEXAMPLE",
  "status": "FAILED",
  "stage": "FAILED",
  "submittedAt": "2026-10-07T23:45:48Z",
  "startedAt": "2026-10-07T23:45:49Z",
  "completedAt": "2026-10-07T23:46:10Z",
  "result": null,
  "error": {
    "code": "DEPENDENCY_UNAVAILABLE",
    "message": "원격 GPU 추론 작업자를 호출하지 못했습니다.",
    "retryable": true,
    "retryAfterMs": 5000
  }
}
```

AI 예상은 단일 확정 날짜보다 기간으로 반환합니다. `ingredients.expiration_date`는 `NOT NULL`이므로 서비스 백엔드는 예상 기간을 그대로 재고에 저장하지 않습니다. 사용자가 보관 방식과 개봉 여부를 확인하고 날짜 하나를 선택하거나 직접 입력한 뒤에만 재고를 생성합니다.

추정 기준일은 영수증에서 읽은 구매일입니다. 구매일이 없거나, 미래 날짜이거나, 분석일보다 365일 넘게 오래됐으면 요청 `timezone` 기준 분석일을 임시 기준일로 사용합니다. 이 경우 신뢰도를 0.35로 낮추고 `assumptions`에 근거를 남기며, `reviewReasons`에 `field=EXPIRATION`, `code=EXPIRATION_BASIS_FALLBACK`으로 "분석일 기준의 참고 범위이며 확정 소비기한이 아님"을 명시합니다. 보관기간 규칙은 가공식품은 식약처 식품유형별 소비기한 참고값, 신선 농산물·육류는 USDA FoodKeeper를 쓰며, 신선식품 규칙은 항목 카테고리가 채소·과일·육류·수산일 때만 적용합니다. 규칙이 없는 상품은 `UNKNOWN`으로 남깁니다.

영수증에 수량 표기가 없을 때 `measureType=COUNT`, `quantity.value=1`을 제안할 수 있지만 `source=BUSINESS_RULE`로 표시합니다. 기본값을 영수증에서 직접 읽은 값처럼 표시하지 않습니다.

## 6. 피드백 API 명세

`POST /ai/v1/analyses/{analysisId}/feedback`

사용자가 분석 결과를 확인하고 재고로 등록하면, 백엔드는 그 분석 한 건의 항목별 처리 결과를 한 번에 보냅니다. AI는 원본 분석 결과와 사용자 확정값을 비교해 기록하고, **사용자가 AI 결과를 수정한 항목의 상품명·카테고리만** 학습 후보로 사용합니다.

### 백엔드 연동 순서

1. 분석 생성 요청에 `refrigeratorId`를 포함하고, AI가 반환한 `analysisId`를 백엔드의 분석 ID와 연결해 보관합니다.
2. 콜백의 `items[].itemId`를 결과 확인 화면의 각 상품과 연결합니다.
3. 사용자가 수정·확정한 재고를 저장한 뒤, **AI가 발급한 `analysisId`**의 피드백 API에 해당 분석의 항목들을 `items` 배열로 모아 한 번 전송합니다. 5장의 이미지가 각각 다른 `analysisId`를 받았다면 분석 ID별로 따로 전송합니다.
4. 동의한 상품명·카테고리 수정은 `PERSONAL_APPLIED`로 저장됩니다. 이후 같은 냉장고 ID로 분석을 요청하면 같은 정규화 OCR 원문에 이 보정이 적용됩니다.

모든 요청은 `X-Internal-API-Key` 헤더를 사용합니다. 피드백은 `{refrigeratorId, consentForModelImprovement, items:[...]}` 형태입니다.
`{itemId, action, confirmed, consentForModelImprovement}`를 최상위에 둔 상품별 단건 요청은
필수 `refrigeratorId`·`items`가 없어 HTTP `400 INVALID_REQUEST`가 됩니다.

### 요청

```json
{
  "refrigeratorId": 17,
  "consentForModelImprovement": true,
  "items": [
    {
      "itemId": "item_001",
      "action": "CORRECTED",
      "confirmed": {
        "name": "해태 오사쯔",
        "category": "PROCESSED_FOOD",
        "storageType": "REFRIGERATED",
        "measureType": "COUNT",
        "quantity": 1,
        "weightValue": null,
        "weightUnit": "NONE",
        "expirationDate": "2026-12-31"
      }
    },
    {"itemId": "item_002", "action": "CONFIRMED"},
    {"itemId": "item_003", "action": "DELETED"},
    {
      "action": "ADDED",
      "confirmed": {
        "name": "두부",
        "category": "TOFU_BEAN",
        "storageType": "REFRIGERATED",
        "measureType": "COUNT",
        "quantity": 1,
        "expirationDate": "2026-12-31"
      }
    }
  ]
}
```

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `refrigeratorId` | O | 양의 정수. 개인 보정의 적용 범위. 전역 승격에는 사용하지 않음. 분석 요청과 같은 냉장고 ID를 전달 |
| `consentForModelImprovement` | O | 모델 개선 동의. `false`이면 기록만 하고 학습하지 않음 |
| `items[]` | O | 1~100개. 같은 `itemId`를 두 번 보낼 수 없음 |
| `items[].action` | O | `CONFIRMED`(그대로 확정), `CORRECTED`(수정해서 확정), `ADDED`(사용자가 새로 추가), `DELETED`(사용자가 삭제) |
| `items[].itemId` | 조건 | `ADDED`가 아니면 필수이며 분석 결과에 있는 ID여야 함. `ADDED`에는 보내지 않음 |
| `items[].confirmed` | 조건 | `CORRECTED`·`ADDED`에만 보냄. 측정값 규칙은 ERD와 같음(`COUNT`는 `quantity` 1~100·`weightValue=null`·`weightUnit=NONE`, `WEIGHT`는 `quantity=null`·`weightValue>0`·`weightUnit=G\|ML`) |

### 응답

처음 기록하면 HTTP `201 Created`, 같은 분석에 다시 보내면 새로 기록하지 않고 기존 기록을 HTTP `200 OK`로 반환합니다. `RECORDED`는 저장됐다는 뜻이며 학습에 반영됐다는 뜻이 아닙니다.

멱등성 단위는 상품이 아니라 **분석 한 건(`analysisId`)**입니다. 첫 전송 후 같은 분석에 다른 상품을
추가해 보내도 기존 기록을 반환하며 추가 저장하지 않습니다. 따라서 상품별로 나누어 보내지 말고
분석 한 건의 최종 항목 처리 결과를 모아서 보내야 합니다. 재시도할 때는 같은 본문을 전송합니다.

```json
{
  "feedbackId": "fbk_3f2a9c1d0b7e4a6f8c2d1e0a",
  "analysisId": "ana_02JEXAMPLE",
  "status": "RECORDED",
  "modelImprovementConsent": true,
  "items": [
    {"itemId": "item_001", "action": "CORRECTED", "trainingEligibility": "PERSONAL_APPLIED"},
    {"itemId": "item_002", "action": "CONFIRMED", "trainingEligibility": "NOT_ELIGIBLE"},
    {"itemId": "item_003", "action": "DELETED", "trainingEligibility": "NOT_ELIGIBLE"},
    {"itemId": null, "action": "ADDED", "trainingEligibility": "NOT_ELIGIBLE"}
  ],
  "recordedAt": "2026-10-22T10:22:00Z"
}
```

| `trainingEligibility` | 의미 |
| --- | --- |
| `NOT_ELIGIBLE` | 학습하지 않음. 수정이 아니거나(`CONFIRMED`·`ADDED`·`DELETED`), 동의하지 않았거나, 수량·중량·소비기한만 바꾼 경우 |
| `PERSONAL_APPLIED` | 해당 냉장고의 개인 보정에만 즉시 반영됨. 다른 냉장고에는 적용하지 않음 |
| `PENDING_REVIEW` | 기존 데이터와의 호환을 위해 유지하는 검토 대기 상태. 현재 신규 학습 대상 수정은 `PERSONAL_APPLIED`로 기록 |
| `APPLIED` | 과거 전역 승격 이력의 호환용 상태. 현재 신규 피드백에서는 생성하지 않음 |
| `REJECTED` | 검수자가 학습에서 제외함 |

### 학습 규칙

- 학습 대상은 동의한 사용자가 `CORRECTED`로 보낸 항목 중 상품명이나 카테고리를 바꾼 항목뿐입니다. 새로 추가하거나 삭제한 상품은 AI 결과가 아닌 사용자 판단이라 학습하지 않아 지식 오염을 막습니다. 수량·중량·소비기한 수정은 파싱 규칙 평가용으로만 기록합니다.
- 학습 키는 원본 항목의 OCR 원문(`name.evidenceText`)을 카탈로그 조회와 같은 규칙으로 정규화한 값입니다.
- 학습 대상 수정은 **한 번부터 해당 냉장고의 개인 보정(`PERSONAL`)에 즉시 반영**합니다. 같은 냉장고가 이후 다른 분석에서 같은 키를 다시 수정하면 최신 값으로 갱신합니다. 다른 냉장고에는 이 개인 보정을 적용하지 않습니다.
- **전역 보정(`GLOBAL`)은 정책 확정 전까지 보류**합니다. 여러 냉장고가 같은 값으로 수정해도 전역 승격하지 않고, 기존 전역 보정도 분석에 조회·적용하지 않습니다. 기존 데이터는 이력 보존을 위해 삭제하지 않습니다.
- DB 조회는 **해당 냉장고 개인 보정 → 별칭 → 표준 상품명 → 유사도 폴백** 순서입니다. 분석 요청에 `refrigeratorId`가 없으면 개인 보정을 건너뜁니다. 영수증에서 보정 지식으로 고른 상품은 OCR 원문 대신 고친 이름을 표시합니다. 기존 카탈로그와 별칭은 직접 변경하지 않습니다.
- 이는 PostgreSQL 보정 지식을 다음 분석에 재사용하는 방식이며, Gemma 모델 가중치를 재학습하는 과정은 아닙니다. 같은 상품이라도 OCR 원문이 달라 조회 키가 달라지면 기존 보정이 적용되지 않을 수 있습니다. 수량·중량·소비기한 수정값을 다음 구매의 값으로 재사용하지 않습니다.
- 피드백은 원본 분석 항목을 함께 보관하므로, 분석 결과 이력이 보관기간(90일)으로 삭제돼도 학습 근거가 남습니다.

### 오류

| HTTP | `error.code` | 상황 |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | 동작별 필드 조합 오류, 측정값 규칙 위반, 분석 결과에 없는 `itemId` |
| `404` | `ANALYSIS_NOT_FOUND` | 분석 결과가 메모리와 저장소 어디에도 없음 |
| `409` | `ANALYSIS_NOT_COMPLETED` | 완료되지 않았거나 실패한 분석 |
| `503` | `DEPENDENCY_UNAVAILABLE` | 피드백 저장소에 연결할 수 없음. 재시도 가능 |

## 7. 레시피 추천 API 명세

이 계약은 레시피에만 적용한다. 기존 사진 분석 API/콜백과 레시피 원천 동기화 API는 유지한다. 이전 동기 POST의 HTTP 200 추천 응답은 HTTP 202 접수 응답으로 변경된다. 공통 API-명세.md를 수정한 문서는 아니며 백엔드 연동은 이 계약과 OpenAPI를 기준으로 맞춘다.

### 접수

`POST /ai/v1/recipe-recommendations`

인증: `X-Internal-API-Key: INTERNAL_API_KEY`. 백엔드는 사용자/냉장고 소유권을 검증하고 확정 재고 스냅샷을 보낸다.

```json
{
  "requestId": "recipe-request-20261028-001",
  "userId": 101,
  "refrigeratorId": 12,
  "inventoryFingerprint": "fb9317e41709357ffd835bc85e3042619b94b4c3a90559f94ce3ded59a16a0fe",
  "inventory": [
    {"ingredientId":1,"name":"당근","category":"VEGETABLE","storageType":"REFRIGERATED","measureType":"COUNT","quantity":1,"weightValue":null,"weightUnit":"NONE","expirationDate":"2026-10-28"},
    {"ingredientId":2,"name":"당근","category":"VEGETABLE","storageType":"REFRIGERATED","measureType":"COUNT","quantity":3,"weightValue":null,"weightUnit":"NONE","expirationDate":"2026-11-02"}
  ],
  "preferenceTags": ["매운거", "칼칼한거"],
  "limit": 10,
  "targetServings": 2,
  "excludedIngredientNames": [],
  "recentRecipeIds": []
}
```

| 필드 | 규칙 |
| --- | --- |
| requestId | 필수, 최대 500자. 같은 내용 재시도는 같은 값, 새 추천은 새 값 |
| userId | 필수, 양의 정수 JSON integer. 로그인 사용자 ID, 문자열 / boolean 불가 |
| refrigeratorId | 필수, 양의 정수. 추천에 사용할 재고의 냉장고 ID |
| inventoryFingerprint | 필수, 확정 재고 JSON의 SHA-256 |
| inventory | 필수, 최대 300개, ingredientId는 양수/중복 금지 |
| ingredientKey | 재고별 선택 필드, 검토된 기본 식재료 키. 없으면 상품명 사전 사용 |
| preferenceTags | 선택, 기본 [], 최대 12개, 각 1~40자. 선행 #와 중복은 정리 |
| limit | 기본 10, 1~10. 적합 후보가 적으면 그 미만 |
| targetServings | 기본 2, 1~12 정수 |
| recommendationMode | 기본 EXCLUDE_EXPIRED. INCLUDE_EXPIRED는 명시적 요청이며 섭취 안전을 보증하지 않음 |
| strategies | 선택, 기본 3종은 아래 표 참조. USE_EXPIRING은 서버가 항상 포함 |
| excludedIngredientNames | 최대 100개. 취향과 별도이며 제외 조건 우선 |
| pantryIngredientNames | 선택, 최대 30개. 각 이름 1~500자. 검토된 양념은 기본 구매 필요 목록에서 제외 |
| recentRecipeIds | 선택, 최대 100개. 최근 노출한 추천 이력, SOURCE:sourceRecipeId 형식 |

### 생략 가능한 필드와 기본값

생략 시 기본값이 적용되는 것은 선택 필드입니다. requestId/userId/refrigeratorId/inventoryFingerprint/inventory는 필수이며 생략하면 HTTP400 INVALID_REQUEST입니다. null과 생략은 다릅니다. 아래 배열/문자열/정수 필드에 null을 보내면 기본값을 쓰는 것이 아니라 검증 오류입니다. ingredientKey/quantity/weightValue처럼 스키마에서 null을 허용한 필드는 각 단위 계약을 따릅니다.

| 선택 필드 | 생략 시 값 | 의미 |
| --- | --- | --- |
| recommendationMode | EXCLUDE_EXPIRED | 이미 소비기한이 지난 재고를 후보 계산에서 제외 |
| excludedIngredientNames | [] | 별도 제외 재료 없음. 알레르기가 없다는 뜻은 아님 |
| limit | 10 | 최대 추천 수. 적합 후보가 적으면 그 미만 |
| preferenceTags | [] | 무취향 요청 |
| targetServings | 2 | 요청 인분. 원문 분량이 있어야 소모량 계산 가능(기준 인분 미표기는 1인분으로 가정) |
| strategies | [USE_EXPIRING, MINIMIZE_SHOPPING, SIMPLE_COOKING] | 아래 전략 3종을 고려 |
| pantryIngredientNames | [] | 추가 보유 확인 양념 목록을 전달하지 않음 |
| recentRecipeIds | [] | 최근 추천 이력에 따른 재노출 조정 없음 |

### 전략 3종과 적용 범위

| strategies 값 | 뜻 | 적용 범위 |
| --- | --- | --- |
| USE_EXPIRING | 임박 재료 활용 | 오늘~3일 이내 소비기한의 재고 활용을 우선. 요청에서 빠져 있어도 서버가 추가 |
| MINIMIZE_SHOPPING | 추가 구매 부담 고려 | 같은 임박/취향 우선순위에서 부족한 식재료와 구매 부담을 고려 |
| SIMPLE_COOKING | 조리 수고 고려 | 원문 단계 수와 제공된 조리 정보를 모델이 참고. 단계 수를 조리시간으로 환산하지 않음 |

strategies는 별도 추천 API나 절대 정렬 모드가 아닙니다. 임박 활용 그룹, 취향 일치/충족 태그 수를 먼저 보호하고 나머지 조건을 비교합니다. 각 반환 레시피의 strategy는 해당 후보의 대표 전략입니다. 요청에서 중복 전략이나 빈 배열은 허용하지 않습니다.

### 양념과 최근 추천 이력

- pantryIngredientNames는 소금/간장 등 냉장고 재고와 별도로 보유를 확인한 양념 이름입니다. 선택 필드이며 검토된 기본 양념은 이 목록이 비어 있어도 구매 필요 목록에서 제외합니다. PANTRY_UNVERIFIED는 실제 보유량/분량을 보증하지 않습니다. 양파/두부 등 신선 식재료를 이 목록에 넣어 보유 재고로 처리할 수 없습니다. 제외 재료 조건은 양념에도 우선 적용합니다.
- recentRecipeIds는 최근 사용자에게 노출한 추천 레시피 식별자 목록입니다. 사용자가 선택/적용한 요리만을 의미하지 않습니다. 백엔드가 최근 추천 목록을 보관해 다음 요청에 전달합니다. 이력 보관 기간/횟수는 백엔드 정책이며 AI가 자동 수집하지 않습니다.
- 형식은 SOURCE:sourceRecipeId입니다. 예를 들어 응답 source=FOOD_SAFETY_KOREA, sourceRecipeId=123이면 FOOD_SAFETY_KOREA:123을 보냅니다. 백엔드 MySQL recipe_id나 AI recommendationId/jobId를 넣는 필드가 아닙니다. 현재 코드는 이 문자열 형식을 별도 정규식으로 검사하지 않고 후보 식별자와 정확히 비교합니다.
- 최근 추천 이력은 동일한 우선순위 후보의 재노출을 뒤로 미루는 힌트이며 강제 제외 목록이 아닙니다. 선호 학습/선택 이력 저장 API를 대신하지 않습니다.

COUNT는 quantity=1~100 정수, weightValue=null, weightUnit=NONE이다. WEIGHT는 quantity=null, weightValue>0, weightUnit=G/ML이다. 재고 사진 분석의 미인식 0과 다르게 추천에는 확정된 사용 가능 재고를 보낸다.

fingerprint는 재고 ID 오름차순, 이름 NFKC/소문자/공백 제거, JSON 키 정렬, 공백 없는 구분자, UTF-8 SHA-256으로 계산한다. quantity/weightValue null도 포함한다. ingredientKey가 null/미제공이면 그 키를 제외하고 제공됐으면 이름처럼 정규화한다. 태그, requestId, limit은 재고 fingerprint에 포함하지 않는다. 기준 구현은 schemas.inventory_fingerprint다.

202 응답 예시:

```json
{"jobId":"rjob_example","requestId":"recipe-request-20261028-001","status":"QUEUED","submittedAt":"2026-10-28T03:00:00Z"}
```

이 응답에는 추천 본문이 없다. QUEUED → PROCESSING → COMPLETED/FAILED로 진행한다. 이미 완료된 동일 요청을 다시 보내면 같은 jobId와 현재 상태를 202로 반환한다. 같은 requestId에 다른 재고/태그/인분 등이 들어오면 409 IDEMPOTENCY_CONFLICT다.

### 결과 조회

`GET /ai/v1/recipe-recommendations/{jobId}` / 동일 내부 인증

200 본문은 jobId, requestId, userId, refrigeratorId, status, submittedAt, startedAt, completedAt, result, error다. 처리 중 result/error/completedAt은 null이다. 완료 시 result가 기존 RecommendationResponse이며 실패 시 result=null, error에 code/message/retryable을 담는다. UTC 날짜/시간은 Z로 직렬화한다.

result에는 최대 10개 recommendations, 별도 confirmationCandidates, 최종 미활용 임박 재료 이름 배열 uncoveredExpiringIngredients, 적용한 preferenceTags/context, 엔진/경고/trace가 있다. 각 레시피는 원문 재료/분량/조리 단계, 추가 구매 식재료, 분량 상태, preferenceMatch와 inventoryUsage를 포함한다.

quantityScope=FOOD_INGREDIENTS다. quantityStatus와 QUANTITY_VERIFIED는 검토된 양념/물을 제외한 식재료의 분량 기준이며, 양념/물은 개별 요구량에서 PANTRY_UNVERIFIED를 유지한다.

preferenceMatch는 AI 판단 MATCHED, 평가했지만 적합 근거가 없는 NOT_MATCHED, 미평가/실패 UNKNOWN, 무취향 NOT_REQUESTED다. 알레르기 안전 판정이 아니다. 알맞은 결과가 없어도 임의 요리를 생성하지 않으며 기존 후보와 경고를 반환할 수 있다.

MATCHED에는 preferenceEvidence로 대표 원문 인용을 함께 제공한다. preferenceAssessments는 요청 태그 순서대로 tag/status/evidence를 반환한다. 태그별 MATCHED는 모델 주장과 원문 검증을 통과한 경우이며, NOT_MATCHED는 평가했으나 유효한 적합 근거 없음, UNKNOWN은 미평가/실패/근거 거부다. 취향이 없으면 빈 배열이다. 요약 preferenceMatch=MATCHED는 태그 하나 이상 충족을 뜻하며 모든 태그 충족은 아니다. GET과 레시피 콜백 result에 동일하게 포함한다. 취향이 있으면 검증된 MATCHED만 recommendations에 포함합니다. UNKNOWN은 최대 3개의 confirmationCandidates에서 취향 미확인 사유와 함께 별도 반환하고 NOT_MATCHED는 두 배열에서 제외합니다. 일치 수가 적으면 10개를 채우지 않으며 0개도 정상 결과입니다. 취향이 없으면 기존 임박 활용 추천을 유지합니다. 같은 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다. 부족 재료와 분량 미확정은 그대로 표시한다. FastAPI 정책 recipe-rerank-v20와 Worker 계약 recipe-grounded-v10를 함께 배포하며 기존 작업 테이블은 유지하며 원천 맛 평가 저장소에는 별도로 023 SQL이 필요하다. 인용이 원문에 없거나 알려진 취향 조건과 모순되면 UNKNOWN으로 처리한다. AI_INPUT_WINDOW_REDUCED는 입력 크기로 AI 평가 범위만 줄였다는 뜻이며 최종 원문/후보를 삭제했다는 뜻은 아니다. trace.aiInputBytes/aiCandidateCount/timingsMs로 마지막 AI 입력과 추천 생성 단계 시간을 확인한다. 큐 대기/콜백 시간은 job의 시각과 로그로 별도 확인한다.

웹 검색 본문의 규칙 파싱이 실패하면 기존 Worker Gemma의 EXTRACT 단계로 최대 2건을 구조화합니다. 모델이 인용한 재료/분량과 조리문이 원문에 있는지, 순서와 명시된 번호 단계 누락을 검증합니다. 대량 양념이나 배수 조리가 섞인 자료는 MIXED_BATCH로 제외합니다. trace.webDiscoveredCount, webExtractionCalls, webParseFailureCounts와 timingsMs.webExtractionMs로 검색/추출을 구분합니다. aiCalls는 RANK/EXTRACT 시도의 합계이고 recommendationEngine=AI는 최종 RANK 성공 또는 검증된 취향 판정 전체 재사용을 뜻합니다. 전체 재사용이면 aiCalls=0일 수 있으며 preferenceDecisionCacheHits로 구분합니다. SQL 변경은 없으며 FastAPI/Worker를 함께 배포합니다.

레시피 하나에 당근 3개가 필요한 경우의 inventoryUsage 부분 예시:

```json
[
  {"ingredientId":1,"name":"당근","unit":"EA","availableAmount":1,"usedAmount":1,"remainingAmount":0,"allocationStatus":"CALCULATED","allocations":[{"ingredientNo":1,"usedAmount":1}]},
  {"ingredientId":2,"name":"당근","unit":"EA","availableAmount":3,"usedAmount":2,"remainingAmount":1,"allocationStatus":"CALCULATED","allocations":[{"ingredientNo":1,"usedAmount":2}]}
]
```

이것은 실제 추천 요리/원문 분량을 제시한 예시가 아니라 ID별 배분 형식 예시다. 원문 분량이 있어야만 계산한다. CALCULATED는 해당 배분량 계산 가능, UNRESOLVED는 분량/단위 미확정, UNUSED는 계산된 사용량이 없다는 뜻이다. UNRESOLVED의 usedAmount=0을 실제로 필요 없다는 뜻으로 해석하지 않는다. 재고와 이름이 같지만 양을 계산하지 못한 재료도 allocations에 ingredientNo와 usedAmount=0으로 연결하므로, 백엔드는 이 연결로 보유 여부를 판단하고 차감량은 CALCULATED만 사용한다. 단위 환산이 불가능하면 임의로 개수/G를 바꾸지 않는다.

사용자는 하나의 레시피를 선택한다. 10개의 사용량을 합산해 차감하면 안 된다. 백엔드는 선택 시 재고 fingerprint와 최신 수량을 확인하고 원자적으로 차감한다. AI 서버는 가상 배분만 반환한다.

### 일반 추천, 확인 후보와 미활용 임박 재료

| 실제 JSON 필드 | 의미 | 개수/주의사항 |
| --- | --- | --- |
| result.recommendations | 일반 추천 레시피 | 최대 limit, 상한 10개. 부족 재료가 있어도 포함 가능 |
| result.confirmationCandidates | 재료 종류/부위/가공 상태 또는 요청 취향 일치 여부가 미확인인 별도 후보. confirmationReasons로 사유 구분 | 최대 3개. 10위 밖의 차순위 후보를 담는 배열이 아님 |
| result.uncoveredExpiringIngredients | 최종 recommendations에서 주재료로 활용되지 않은 임박 식재료 이름 | 문자열 배열. 재고 ID 배열이 아님 |

예를 들어 보유 재고의 소고기와 원문이 요구하는 쇠고기안심을 같은 재료/분량이라고 확정하지 않습니다. 정확 식품 매칭이 전혀 없고 이런 관련 계열 주재료만 있으면 confirmationCandidates로 분리하고 확인 사유를 제공합니다. 정확히 보유한 다른 식품이 있는 후보는 부족 주재료가 있어도 recommendations에 들어갈 수 있습니다. 다만 취향 태그가 있으면 검증된 MATCHED 조건을 함께 충족해야 합니다. 단순 양념/물 보유만으로 정확 식품 매칭으로 보지 않습니다.

확인 후보의 feasibility는 NEEDS_CHECK이며 자동 대체/사용량 차감 대상으로 삼지 않습니다. 확인 후보만 있고 일반 추천이 없으면 recommendationEngine=EMPTY일 수 있습니다. 후보 자체가 없으면 두 배열 모두 []입니다.

문서의 한글은 설명/화면 표시 문구입니다. 실제 JSON 키는 아래 예시와 필드 표의 영문 camelCase를 그대로 사용합니다. 최종 미활용 임박 재료 등의 한글 설명을 JSON 키로 보내지 않습니다. name/reason/confirmationReasons 등 문자열 값에는 한글이 들어갈 수 있습니다.

### 기준 인분 미표기와 필요량 계산

원문에 기준 인분이 없으면 필요량 계산에 한해 1인분으로 가정한다. 원문 표기를 바꾸는 것은 아니므로 `baseServings`는 `null`로 유지한다.

```text
requiredAmount = amountValue × targetServings ÷ (baseServings 또는 1)
```

| 원문 | targetServings | requiredAmount |
|---|---|---|
| 당근 60g, 4인분 | 2 | 30 |
| 당근 20g, 인분 미표기 | 2 | 40 |
| 당근 약간 (`amountValue` 없음) | 2 | `null`, `UNKNOWN_AMOUNT` |

백엔드는 필요량을 직접 곱해 만들지 말고 `ingredientRequirements[].requiredAmount`를 사용한다. `amountValue × targetServings`만 사용하면 기준 인분이 있는 레시피의 필요량이 틀어진다. `requiredAmount`가 `null`이면 원문 분량이 없는 재료이므로 확인 필요로 처리한다. 재고와 단위가 다르면 값은 계산되지만 `UNIT_MISMATCH`로 반환하며 개수와 G를 임의로 환산하지 않는다.

1인분 가정을 적용한 결과에는 `warnings`의 `SOURCE_SERVINGS_UNAVAILABLE`(원문 인분 없음)과 `SOURCE_SERVINGS_ASSUMED_ONE`(1인분으로 가정해 계산)이 함께 포함되고, `confirmationReasons`에도 같은 내용이 포함된다.

### 한식 정밀레시피 표시 필드

`sourceAttribution`(string / null)은 출처와 공공누리 표시, `cookingNotes`(string 배열, 기본 `[]`)는 인덕션 불 세기 용어 같은 공통 안내다. 두 값은 `steps`에서 분리되어 전달되므로 백엔드는 조리 단계와 별도로 저장하고 표시한다. 다른 원천은 `null`과 `[]`일 수 있다.

### 레시피 보충 지연 처리

추천 후보가 이미 있으면 보충을 기다리지 않고 응답한다. `warnings`의 `RECIPE_SUPPLY_DEFERRED`는 보충이 백그라운드에서 진행 중이며 다음 요청부터 반영된다는 뜻이고, 이번 응답의 웹 관련 trace 값에는 포함되지 않는다.

### 결과 조회 JSON 예시

전체 형태가 확인되도록 완료 예시를 제공합니다. 아래는 실제 Dev 무취향 시험 응답에서 recommendations의 1개와 빈 확인 후보 배열만 발췌한 형식 예시입니다. trace/원천/필드 값은 해당 시험의 값이며 새로운 호출의 고정 결과가 아닙니다.

이 예시의 요청 재고는 순두부 400g / 애호박 200g / 대파 100g / 계란 200g / 팽이버섯 150g입니다. inventoryUsage는 레시피 재료 목록이 아니라 요청 당시 유효 재고 전체의 사용 계획이므로, 이 요리에 없는 애호박 / 대파 / 계란 / 팽이버섯도 allocationStatus=UNUSED로 포함됩니다. 순두부는 레시피에 매칭되고 baseServings=null이므로 1인분으로 가정해 40g × 2 = 80g을 배분합니다. UNRESOLVED의 usedAmount=0은 실제로 필요하지 않다는 뜻이 아닙니다. ingredientId는 냉장고 재고 ID, ingredientNo는 레시피 내부 재료 번호이며 서로 다른 번호 체계입니다.

<details>
<summary>COMPLETED 응답 JSON 펼치기</summary>

```json
{
  "jobId": "rjob_d583a166728b4da8879842d17d2ac58f",
  "requestId": "v15-deployed-ad3f6dfd2d9c45019cc5e96f313b372a",
  "status": "COMPLETED",
  "submittedAt": "2026-10-29T05:14:11.313913Z",
  "userId": 101,
  "refrigeratorId": 928401,
  "startedAt": "2026-10-29T05:14:11.315450Z",
  "completedAt": "2026-10-29T05:14:15.443814Z",
  "result": {
    "recommendationId": "rec_52b5019669684aab8f04a2197192bdff",
    "userId": 101,
    "refrigeratorId": 928401,
    "inventoryFingerprint": "0533f5477dac0fba20408a9c0607e69dd69d623b952ed8ae8b86df41a580603c",
    "recommendationMode": "EXCLUDE_EXPIRED",
    "recommendations": [
      {
        "source": "FOOD_SAFETY_KOREA",
        "sourceRecipeId": "32",
        "sourceRevision": "924849b011b660a8defd8847e68e57632361eceee2663b4f7d92f69b9d09d540",
        "name": "순두부 사과 소스 오이무침",
        "imageUrl": "http://www.foodsafetykorea.go.kr/uploadimg/cook/10_00032_2.png",
        "sourceUrl": null,
        "sourceAttribution": null,
        "cookingNotes": [],
        "baseServings": null,
        "ingredients": [
          {
            "ingredientNo": 1,
            "name": "오이",
            "amountText": "오이 70g(1/3개)",
            "measureType": "WEIGHT",
            "amountValue": 70.0,
            "unit": "G"
          },
          {
            "ingredientNo": 2,
            "name": "다진 땅콩",
            "amountText": "다진 땅콩 10g(1큰술)",
            "measureType": "WEIGHT",
            "amountValue": 10.0,
            "unit": "G"
          },
          {
            "ingredientNo": 3,
            "name": "순두부",
            "amountText": "순두부 40g(1/8봉지)",
            "measureType": "WEIGHT",
            "amountValue": 40.0,
            "unit": "G"
          },
          {
            "ingredientNo": 4,
            "name": "사과",
            "amountText": "사과 50g(1/3개)",
            "measureType": "WEIGHT",
            "amountValue": 50.0,
            "unit": "G"
          }
        ],
        "steps": [
          {
            "stepNo": 1,
            "instruction": "1. 사과, 순두부를 믹서에 넣고 곱게 갈아 소스를 만든다.",
            "imageUrl": "http://www.foodsafetykorea.go.kr/uploadimg/cook/20_00032_1.png"
          },
          {
            "stepNo": 2,
            "instruction": "2. 오이는 소금으로 문질러 씻어 반을 갈라 씨를 제거하고 어슷썰기를 한다.",
            "imageUrl": "http://www.foodsafetykorea.go.kr/uploadimg/cook/20_00032_2.png"
          },
          {
            "stepNo": 3,
            "instruction": "3. 썰어 놓은 오이에 순두부사과 소스를 넣고 버무린 후 다진 땅콩을 뿌려 마무리 한다.",
            "imageUrl": "http://www.foodsafetykorea.go.kr/uploadimg/cook/20_00032_3.png"
          }
        ],
        "score": 0.2,
        "scoreBreakdown": {
          "expiringIngredient": 0.4,
          "inventoryCoverage": 0.15,
          "missingIngredientPenalty": 0.35,
          "variety": 1.0
        },
        "usesInventory": [
          "순두부"
        ],
        "usesExpiringIngredients": [
          "순두부"
        ],
        "missingIngredients": [
          "다진 땅콩",
          "사과",
          "오이"
        ],
        "excludedIngredientCheck": "PASSED",
        "reason": "보유 재료 1종 사용, 추가로 확인할 재료 3종입니다. 3일 이내 소비기한 재료 순두부가 원문에 포함됩니다. 원문 조리 3단계이며 분량 상태는 SHORTAGE입니다. 제목에 명시된 미보유 재료: 오이, 사과. 추가로 준비할 식재료: 다진 땅콩, 사과, 오이. 임박 재료 분산 활용: 순두부를 앞선 추천과 추가로 활용하도록 선정했습니다.",
        "strategy": "USE_EXPIRING",
        "targetServings": 2,
        "quantityStatus": "SHORTAGE",
        "quantityScope": "FOOD_INGREDIENTS",
        "ingredientRequirements": [
          {
            "ingredientNo": 1,
            "name": "오이",
            "amountText": "오이 70g(1/3개)",
            "requiredAmount": 140.0,
            "unit": "G",
            "allocatedAmount": 0.0,
            "shortageAmount": 140.0,
            "status": "SHORTAGE"
          },
          {
            "ingredientNo": 2,
            "name": "다진 땅콩",
            "amountText": "다진 땅콩 10g(1큰술)",
            "requiredAmount": 20.0,
            "unit": "G",
            "allocatedAmount": 0.0,
            "shortageAmount": 20.0,
            "status": "SHORTAGE"
          },
          {
            "ingredientNo": 3,
            "name": "순두부",
            "amountText": "순두부 40g(1/8봉지)",
            "requiredAmount": 80.0,
            "unit": "G",
            "allocatedAmount": 80.0,
            "shortageAmount": 0.0,
            "status": "SUFFICIENT"
          },
          {
            "ingredientNo": 4,
            "name": "사과",
            "amountText": "사과 50g(1/3개)",
            "requiredAmount": 100.0,
            "unit": "G",
            "allocatedAmount": 0.0,
            "shortageAmount": 100.0,
            "status": "SHORTAGE"
          }
        ],
        "inventoryUsage": [
          {
            "ingredientId": 1,
            "name": "순두부",
            "unit": "G",
            "availableAmount": 400.0,
            "usedAmount": 80.0,
            "remainingAmount": 320.0,
            "allocationStatus": "CALCULATED",
            "allocations": [
              {
                "ingredientNo": 3,
                "usedAmount": 80.0
              }
            ]
          },
          {
            "ingredientId": 2,
            "name": "애호박",
            "unit": "G",
            "availableAmount": 200.0,
            "usedAmount": 0.0,
            "remainingAmount": 200.0,
            "allocationStatus": "UNUSED",
            "allocations": []
          },
          {
            "ingredientId": 3,
            "name": "대파",
            "unit": "G",
            "availableAmount": 100.0,
            "usedAmount": 0.0,
            "remainingAmount": 100.0,
            "allocationStatus": "UNUSED",
            "allocations": []
          },
          {
            "ingredientId": 4,
            "name": "계란",
            "unit": "G",
            "availableAmount": 200.0,
            "usedAmount": 0.0,
            "remainingAmount": 200.0,
            "allocationStatus": "UNUSED",
            "allocations": []
          },
          {
            "ingredientId": 5,
            "name": "팽이버섯",
            "unit": "G",
            "availableAmount": 150.0,
            "usedAmount": 0.0,
            "remainingAmount": 150.0,
            "allocationStatus": "UNUSED",
            "allocations": []
          }
        ],
        "essentialIngredientNos": [
          1,
          3,
          4
        ],
        "missingEssentialIngredientNos": [
          1,
          4
        ],
        "feasibility": "NEEDS_SHOPPING",
        "confirmationReasons": [
          "원문 기준 인분이 없어 1인분으로 가정해 요청 인분의 필요량을 계산했습니다."
        ],
        "usesExpiringMainIngredients": [
          "순두부"
        ],
        "preferenceMatch": "NOT_REQUESTED",
        "preferenceEvidence": null,
        "preferenceAssessments": [],
        "preparationNote": "원본 조리법을 확인하세요. 냉동 재료의 해동 조건은 원문·포장 기준을 확인하며 조리·해동시간을 별도 추정하지 않습니다."
      }
    ],
    "confirmationCandidates": [],
    "uncoveredExpiringIngredients": [],
    "generatedAt": "2026-10-29T05:14:15.435642Z",
    "recommendationEngine": "AI",
    "warnings": [
      "CONFIRMATION_CANDIDATES_SEPARATED",
      "MISSING_INGREDIENTS_REQUIRE_SHOPPING",
      "UNREVIEWED_MISSING_INGREDIENTS_NEED_CHECK",
      "AI_INPUT_WINDOW_REDUCED",
      "SOURCE_SERVINGS_UNAVAILABLE",
      "SOURCE_SERVINGS_ASSUMED_ONE",
      "PARTIAL_STRATEGY_COVERAGE"
    ],
    "trace": {
      "policyVersion": "recipe-rerank-v15",
      "model": "gemma4:e2b",
      "promptVersion": "recipe-grounded-v6",
      "aiCalls": 1,
      "preferenceDecisionCacheHits": 0,
      "searchCount": 1,
      "candidateCount": 147,
      "externalSearchCount": 0,
      "webSearchCount": 0,
      "webDiscoveredCount": 0,
      "webExtractionCalls": 0,
      "webSearchCacheHits": 0,
      "webExtractionCacheHits": 0,
      "webParseFailureCounts": {},
      "aiCandidateCount": 16,
      "aiInputBytes": 15292,
      "timingsMs": {
        "databaseSearchMs": 23.479,
        "initialCandidateEvaluationMs": 182.095,
        "webExtractionMs": 0.0,
        "aiRankMs": 3880.322,
        "recommendationMs": 4119.036
      }
    },
    "preferenceTags": [],
    "context": {
      "localDate": "2026-10-29",
      "timezone": "Asia/Seoul",
      "season": "AUTUMN",
      "mealTime": "LUNCH",
      "variationSeed": "514d14d6bf0cf542",
      "personalizationMode": "CONTEXT_RANDOM"
    }
  },
  "error": null
}
```

</details>

QUEUED/PROCESSING 상태에서는 result/error/completedAt이 null입니다. FAILED에서는 result=null이고 error에 code/message/retryable을 제공합니다. 상태별 필드 목록은 RecipeJobView 표와 같습니다.

### 레시피 응답 필드 목록

다음 목록은 schemas.py 공개 모델과 대조한 계약입니다. GET과 레시피 콜백은 같은 result 모델을 사용합니다. 기본값은 필드 생략 시의 모델 값입니다.

**RecipeJobView**

| 필드 | JSON 형식 | 필수/기본값 |
| --- | --- | --- |
| `jobId` | string | `필수` |
| `requestId` | string | `필수` |
| `status` | string | `필수` |
| `submittedAt` | string | `필수` |
| `userId` | integer / null | 신규 작업은 요청 사용자 ID, 도입 전 이력만 null |
| `refrigeratorId` | integer | `필수` |
| `startedAt` | string / null | `null` |
| `completedAt` | string / null | `null` |
| `result` | RecommendationResponse / null | `null` |
| `error` | object / null | `null` |

**RecommendationResponse**

| 필드 | JSON 형식 | 필수/기본값 |
| --- | --- | --- |
| `recommendationId` | string | `필수` |
| `userId` | integer / null | 신규 작업은 요청 사용자 ID, 도입 전 이력만 null |
| `refrigeratorId` | integer | `필수` |
| `inventoryFingerprint` | string | `필수` |
| `recommendationMode` | string | `필수` |
| `recommendations` | array[RecommendedRecipe] | `필수` |
| `confirmationCandidates` | array[RecommendedRecipe] | `[]` |
| `uncoveredExpiringIngredients` | array[string] | `[]` |
| `generatedAt` | string | `필수` |
| `recommendationEngine` | string | `"RULE_FALLBACK"` |
| `warnings` | array[string] | `[]` |
| `trace` | RecommendationTrace | `{"policyVersion": "recipe-rerank-v20", "model": null, "promptVersion": null, "aiCalls": 0, "preferenceDecisionCacheHits": 0, "searchCount": 0, "candidateCount": 0, "externalSearchCount": 0, "webSearchCount": 0, "webDiscoveredCount": 0, "webExtractionCalls": 0, "webSearchCacheHits": 0, "webExtractionCacheHits": 0, "webParseFailureCounts": {}, "aiCandidateCount": 0, "aiInputBytes": 0, "timingsMs": {}}` |
| `preferenceTags` | array[string] | `[]` |
| `context` | object | `{}` |

**RecommendedRecipe**

| 필드 | JSON 형식 | 필수/기본값 |
| --- | --- | --- |
| `source` | string | `필수` |
| `sourceRecipeId` | string | `필수` |
| `sourceRevision` | string | `필수` |
| `name` | string | `필수` |
| `imageUrl` | string / null | `null` |
| `sourceUrl` | string / null | `null` |
| `sourceAttribution` | string / null | `null` |
| `cookingNotes` | array[string] | `[]` |
| `baseServings` | number / null | `null` |
| `ingredients` | array[Ingredient] | `필수` |
| `steps` | array[Step] | `필수` |
| `score` | number | `필수` |
| `scoreBreakdown` | ScoreBreakdown | `필수` |
| `usesInventory` | array[string] | `필수` |
| `usesExpiringIngredients` | array[string] | `필수` |
| `missingIngredients` | array[string] | `필수` |
| `excludedIngredientCheck` | string | `필수` |
| `reason` | string | `필수` |
| `strategy` | string / null | `null` |
| `targetServings` | integer | `2` |
| `quantityStatus` | string | `"NEEDS_CHECK"` |
| `quantityScope` | string | `"FOOD_INGREDIENTS"` |
| `ingredientRequirements` | array[IngredientRequirement] | `[]` |
| `inventoryUsage` | array[InventoryUsage] | `[]` |
| `essentialIngredientNos` | array[integer] | `[]` |
| `missingEssentialIngredientNos` | array[integer] | `[]` |
| `feasibility` | string | `"NEEDS_CHECK"` |
| `confirmationReasons` | array[string] | `[]` |
| `usesExpiringMainIngredients` | array[string] | `[]` |
| `tasteProfile` | TasteProfile / null | 기본 null, 원천별 AI 추정 맛 특성 / 근거 / 한계 |
| `preferenceMatch` | string | `"NOT_REQUESTED"` |
| `preferenceEvidence` | string / null | `null` |
| `preferenceAssessments` | array[PreferenceAssessment] | `[]` |
| `preparationNote` | string | `"원본 조리법을 확인하세요. 냉동 재료의 해동 조건은 원문·포장 기준을 확인하며 조리·해동시간을 별도 추정하지 않습니다."` |

**RecommendationTrace**

| 필드 | JSON 형식 | 필수/기본값 |
| --- | --- | --- |
| `policyVersion` | string | `"recipe-rerank-v20"` |
| `tasteProfileCount` | integer | 기본 0, 일반 유효 후보 중 저장 맛 평가가 연결된 수 |
| `recommendationCacheHit` | boolean | 기본 false, 추천 스냅샷 재사용 / 동시 계산 공유 여부 |
| `candidateCoverage` | object | 기본 {}, 임박 주재료 키별 eligible / shortlisted / evaluated / recommended 정수 집계 |
| `model` | string / null | `null` |
| `promptVersion` | string / null | `null` |
| `aiCalls` | integer | `0` |
| `preferenceDecisionCacheHits` | integer | `0` |
| `searchCount` | integer | `0` |
| `candidateCount` | integer | `0` |
| `externalSearchCount` | integer | `0` |
| `webSearchCount` | integer | `0` |
| `webDiscoveredCount` | integer | `0` |
| `webExtractionCalls` | integer | `0` |
| `webSearchCacheHits` | integer | `0` |
| `webExtractionCacheHits` | integer | `0` |
| `webParseFailureCounts` | object | `{}` |
| `aiCandidateCount` | integer | `0` |
| `aiInputBytes` | integer | `0` |
| `timingsMs` | object | `{}` |

preferenceAssessments 항목은 tag/status/evidence이며 상태는 MATCHED/NOT_MATCHED/UNKNOWN입니다. inventoryUsage의 숫자 0은 UNRESOLVED이면 필요량 0을 뜻하지 않습니다. recipe-rerank-v20와 recipe-grounded-v10는 서로 다른 정책/프롬프트 식별자입니다.

### 완료 콜백

백엔드가 레시피 전용 수신 경로를 마련한 뒤 다음 설정을 등록한다. 경로는 설정값이며 AI가 임의로 가정하지 않는다.

- RECIPE_CALLBACK_URL: 백엔드 레시피 작업 수신 URL
- RECIPE_CALLBACK_API_KEY: AI → 백엔드 X-Internal-API-Key 값

콜백 본문은 GET의 최종 RecipeJobView와 같다. jobId/requestId/userId/refrigeratorId로 요청을 연결하고 result 안에 모든 레시피와 재고 ID별 배분을 함께 전달한다. 영수증 CALLBACK_URL에는 보내지 않는다. 요청 본문에서 임의 콜백 URL을 받지 않는다.

2xx는 성공, 429/500/502/503/504와 전송 오류는 CALLBACK_MAX_ATTEMPTS 범위에서 재시도한다. 다른 HTTP 응답은 거부로 기록한다. 성공한 요청이 재시도되는 경우를 고려해 백엔드는 jobId 기준 멱등 upsert를 수행한다. 콜백 실패로 추천 결과를 FAILED로 뒤집지 않으며 GET으로 확인할 수 있다. 자동 무한 재전송은 하지 않는다.

### 오류/운영

| HTTP | 코드/상태 | 의미 |
| --- | --- | --- |
| 202 | QUEUED/PROCESSING/COMPLETED/FAILED | 신규 또는 동일 작업 접수 확인 |
| 200 | 작업 조회 | 진행/완료/실패 스냅샷 |
| 400 | INVALID_REQUEST | 재고 단위/fingerprint/태그/개수 등의 검증 오류 |
| 401 | UNAUTHORIZED_SERVICE | 내부 인증 실패 |
| 404 | RECIPE_JOB_NOT_FOUND | 작업/영속 결과 없음 |
| 409 | IDEMPOTENCY_CONFLICT | 동일 requestId에 다른 내용 |
| 429 | RECIPE_QUEUE_FULL | 대기 큐 최대 100건 또는 메모리 결과 한도 포화 |
| 503 | RECIPE_NOT_READY / DEPENDENCY_UNAVAILABLE | 접수 중지 또는 DB/022 스키마 오류 |

접수 후 작업 오류는 GET/콜백 status=FAILED로 알린다. RECIPE_TIMEOUT, RECIPE_INTERNAL_ERROR, RECIPE_WORKER_STOPPED 또는 외부 의존성 오류 코드다. 정상 DB 조회에서 후보가 없는 것은 실패가 아니라 COMPLETED + recommendationEngine=EMPTY다.

DB 사용 환경은 022_recipe_recommendation_results.sql 적용이 필요하다. terminal 결과만 보관하며 대기 작업은 메모리에 있다. 단일 FastAPI 프로세스/replica가 전제다. 정상 종료는 남은 작업을 실패로 저장/전달하려고 제한된 시간 동안 시도한다. 강제 종료 시 미완료 작업은 소실될 수 있으므로 큐 영속/재시작 자동 복구로 해석하지 않는다. 운영 보장은 [6단계 도구 통합 설계](AI‐6단계‐도구-통합-및-외부-API-활용-설계)의 운영 절을 따른다.


### 사용자와 냉장고 식별

신규 `POST /ai/v1/recipe-recommendations`는 `userId`와 `refrigeratorId`를 함께 받습니다. `userId`는 필수 양의 정수이며 생략 / null / 0 / 음수 / 소수 / 문자열 / boolean은 HTTP 400 INVALID_REQUEST입니다. 백엔드는 로그인 사용자 ID를 확정하고 해당 냉장고의 접근 권한을 검증한 뒤 사용자 취향과 확정 재고를 전달합니다. AI 서버가 userId로 사용자 정보를 조회하거나 소유권을 검증하지는 않습니다. X-Internal-API-Key 인증은 유지합니다.

202 접수 응답은 기존 jobId / requestId / status / submittedAt을 유지합니다. GET 작업 결과와 레시피 콜백의 최상위 userId / refrigeratorId, 완료 result.userId / result.refrigeratorId에는 요청한 두 ID를 반환합니다. 실패 작업에도 최상위 두 ID를 유지하며 result는 null입니다. userId 추가 이전의 완료 / 실패 이력은 알 수 없는 사용자 값을 추측하지 않고 userId=null로 조회합니다. 아래 신규 형식 예시의 userId=101은 설명용 가상 값이며 과거 시험에서 수집한 실제 사용자 ID가 아닙니다.

요청 멱등 해시에 userId를 포함하므로 동일 requestId를 다른 userId로 다시 보내면 409 IDEMPOTENCY_CONFLICT입니다. requestId는 기존처럼 전체 작업 범위에서 유일해야 합니다. 새 사용자 / 새 추천은 새 requestId를 사용합니다. 추천 결과 캐시는 userId와 refrigeratorId 모두로 격리하고 같은 냉장고를 공유하는 다른 사용자의 응답 스냅샷은 재사용하지 않습니다. 공개 원천에 대한 취향 판정 캐시는 같은 원문 / 태그의 검증 결과만 재사용하며 사용자 이력이 아닙니다.

두 ID는 작업의 기존 JSONB snapshot에 저장됩니다. 기존 022 테이블이 있으면 userId 추가 자체에는 새 SQL이 없습니다. 원천 맛 평가 기능은 별도로 023 SQL이 필요합니다. userId는 재고 fingerprint 계산에 포함하지 않으며 기존 재고 SHA-256 알고리즘을 유지합니다. 모델 / 외부 검색에는 userId를 보내지 않습니다. 개인 선호나 선택 이력을 AI DB에서 자동 조회 / 학습하는 기능을 추가한 것은 아니며 취향과 recentRecipeIds는 계속 백엔드가 요청에 전달합니다. 영수증 / 실물 분석 및 냉장고 단위 개인 보정 계약은 바꾸지 않습니다.

## 8. 레시피 동기화 API

`GET /ai/v1/recipe-sync/changes?cursor={opaqueCursor}&limit={limit}`

백엔드의 주기 작업이 호출하는 내부 API입니다. AI가 백엔드 MySQL에 직접 접속하지 않으며, 백엔드가 응답을 검증하고 자신의 트랜잭션으로 `recipes`, `recipe_ingredients`, `recipe_steps`를 갱신합니다.

```json
{
  "items": [
    {
      "source": "RECIPE_SOURCE_TBD",
      "sourceRecipeId": "source-recipe-1024",
      "sourceRevision": "revision-token-example",
      "status": "ACTIVE",
      "name": "두부 대파 조림",
      "imageUrl": null,
      "baseServings": 2,
      "ingredients": [
        {"ingredientNo": 1, "name": "두부", "amountText": "300g", "measureType": "WEIGHT", "amountValue": 300, "unit": "G"}
      ],
      "steps": [
        {"stepNo": 1, "instruction": "두부를 먹기 좋은 크기로 자릅니다.", "imageUrl": null}
      ]
    }
  ],
  "nextCursor": "opaque-cursor-example",
  "hasMore": false
}
```

`cursor`는 백엔드가 해석하지 않는 불투명 값입니다. 최초 동기화 cursor, 페이지 크기 상한, 실행 주기와 인증 방식은 운영 설정으로 관리합니다. 한 페이지를 MySQL 트랜잭션으로 성공 반영한 뒤에만 백엔드가 `nextCursor`를 자체 저장합니다. 같은 페이지를 다시 받아도 `UNIQUE(source, source_recipe_id)`와 `sourceRevision`으로 멱등 반영합니다.

부모 레시피와 재료·단계는 한 트랜잭션으로 반영합니다. 재료와 단계는 각각 `ingredientNo`, `stepNo` 순서를 보존하며 같은 원천 버전의 자식 집합으로 교체합니다. 원천에서 더 이상 제공하지 않는 레시피는 삭제하지 않고 `status=INACTIVE` 변경 항목으로 전달합니다. `sourceRevision`은 동일 여부 확인용 불투명 토큰이며 문자열 대소 비교로 최신 순서를 판단하지 않습니다. 동기화 실패 시 기존 MySQL 사본을 유지하고 같은 cursor 페이지부터 재시도합니다.

동기화 항목은 MySQL ERD 제약을 통과해야 합니다. `recipe_ingredients.measureType`은 `COUNT`, `WEIGHT`, `VOLUME`, `UNKNOWN` 중 하나이고 `amountValue`·`unit` 조합도 해당 유형과 일치해야 합니다. 백엔드는 페이지 적용 전에 전체 항목을 검증하고, 한 항목이라도 실패하면 페이지 전체를 롤백한 뒤 cursor를 전진시키지 않습니다. 수정된 페이지를 같은 cursor로 다시 받아 멱등하게 재처리합니다.

변경 cursor가 비활성화 이벤트까지 전달할 수 있도록 AI PostgreSQL에 순서가 안정적인 변경 이력을 유지합니다. 변경 이력 보관기간은 백엔드의 최대 동기화 지연보다 길게 설정합니다. `recipes.synced_at`은 백엔드가 해당 원천 버전을 성공 반영한 시각으로 기록합니다.

## 9. 모델 준비 상태 API

`GET /ai/v1/models/status`

이 엔드포인트는 내부 서비스와 운영 점검에서만 사용합니다. PWA에 모델 이름과 내부 배포 정보를 직접 노출하지 않습니다.

```json
{
  "ready": true,
  "queueSize": 3,
  "queueCapacity": 100,
  "activeAnalysisId": "ana_8246a9905a083cf75ab9aea1",
  "activeCount": 2,
  "models": {"remoteInference": true}
}
```

| 필드 | 설명 |
| --- | --- |
| `ready` | 런타임이 접수 중이고 `models`가 모두 `true`일 때 `true` |
| `queueSize`, `queueCapacity` | 현재 대기 작업 수와 대기 큐 상한(100) |
| `activeCount` | 지금 처리 중인 작업 수(최대 소비자 수 2). `activeAnalysisId`는 그중 하나만 담는 하위 호환 필드 |
| `models` | 원격 추론 모드에서는 `remoteInference`(Worker `/health/ready` 결과) 하나. 로컬 추론 모드에서는 `ocr`, `ollama`, `inputClassifier` |

모델 버전은 이 응답이 아니라 분석 결과의 `modelTrace`로 확인합니다. Worker의 `ollama` 준비 여부는 모델이 설치돼 있는지만 확인하므로, 첫 요청의 콜드 스타트를 막으려면 Worker 시작 스크립트의 모델 워밍업(`WARM_MODEL_ON_START=true`)이 끝난 뒤 트래픽을 보냅니다.

FastAPI health 응답은 다음과 같습니다. `/health/live`만 인증 없이 호출할 수 있고,
`/health/ready`는 `X-Internal-API-Key`가 필요합니다.

```json
{"status": "ok"}
```

```json
{"ready": true, "models": {"remoteInference": true}}
```

`/health/ready`는 모든 모델이 준비되면 HTTP `200`, 하나라도 준비되지 않으면 같은 응답 구조로
HTTP `503`을 반환합니다.

### 9.1 GPU Worker 내부 추론 API

`POST /internal/v1/infer`는 EC2 FastAPI만 호출하는 내부 API입니다. 요청 헤더의
`X-Worker-API-Key`를 Worker의 `WORKER_API_KEY`와 비교하며, 운영 환경에서는 키가 없거나 다르면
`401 UNAUTHORIZED_SERVICE`를 반환합니다.

#### 요청

```json
{
  "requestId": "remote_72d88f091e4062e4",
  "imageUrl": "https://example-bucket.s3.ap-northeast-2.amazonaws.com/uploads/example.jpg?...",
  "sha256": "72d88f091e4062e4f02c8fcbb0fd30b27a657e3250f574d9050875caa10f3260",
  "inputHint": "AUTO"
}
```

| 필드 | 필수 | 제약 |
| --- | --- | --- |
| `requestId` | Y | 빈 문자열 불가, 최대 100자 |
| `imageUrl` | Y | 빈 문자열 불가, 최대 2,048자. Worker 허용 호스트의 URL이어야 함 |
| `sha256` | Y | 이미지 바이트의 64자리 SHA-256 |
| `inputHint` | Y | `AUTO`, `RECEIPT`, `PRODUCT` |

#### 응답

```json
{
  "inputPrediction": {
    "value": "RECEIPT",
    "confidence": 0.96,
    "margin": 0.72,
    "accepted": true
  },
  "width": 1080,
  "height": 1920,
  "lines": [
    {
      "lineNo": 1,
      "text": "상품명 수량 금액",
      "confidence": 0.98,
      "box": [[120.0, 300.0], [900.0, 300.0], [900.0, 350.0], [120.0, 350.0]]
    },
    {
      "lineNo": 2,
      "text": "서울우유 1L",
      "confidence": 0.95,
      "box": [[120.0, 380.0], [900.0, 380.0], [900.0, 430.0], [120.0, 430.0]]
    }
  ],
  "modelCandidates": [
    {
      "lineNo": 2,
      "normalizedName": "서울우유",
      "category": "DAIRY",
      "confidence": 0.91,
      "reason": "model_inference"
    }
  ],
  "diagnostics": {
    "workerQueueWaitMs": 0.2,
    "downloadMs": 85.4,
    "inputClassifierMs": 10.5,
    "ocrQueueWaitMs": 0.0,
    "ocrMs": 2450.1,
    "llmQueueWaitMs": 0.0,
    "llmMs": 760.3,
    "workerTotalMs": 3312.7
  }
}
```

`inputPrediction`은 분류기를 사용하지 않았거나 결과를 만들 수 없으면 `null`일 수 있습니다.
`lines`, `modelCandidates`, `diagnostics`는 항상 키를 반환하며 결과가 없으면 각각 빈 배열·빈 객체입니다.
`box`는 OCR 좌표가 없으면 빈 배열입니다. 이 Worker 응답은 백엔드에 직접 전달하지 않고 EC2
FastAPI가 PostgreSQL 참조 조회, 소비기한 정책과 최종 API 검증을 적용한 뒤 `AnalysisResult`로
변환합니다.

Worker의 `GET /health/live`는 `{"live": true}`, `GET /health/ready`는
`{"ready": boolean, "models": object}`를 반환하며 두 health endpoint는 현재 인증하지 않습니다.
사용자 네트워크에 직접 노출하지 않고 RunPod 프록시·방화벽 범위에서 운영해야 합니다.

## 10. 오류 처리

분석 작업 생성은 이미지 내용을 추론하기 전에 `202 Accepted`를 반환합니다. 따라서 흐림·비대상 이미지·추론 실패는 생성 요청의 HTTP 오류가 아니라 이후 조회하는 작업 결과에 기록합니다.

### 요청 접수·조회 HTTP 오류

| HTTP | 오류 코드 | 발생 조건 | 서비스 대응 |
| --- | --- | --- | --- |
| `400` | `INVALID_REQUEST` | 필수 필드 누락, 잘못된 날짜·카테고리 | 요청 수정 후 재전송 |
| `401` | `UNAUTHORIZED_SERVICE` | 내부 서비스 인증 실패 | 호출 차단 및 보안 로그 기록 |
| `404` | `ANALYSIS_NOT_FOUND` | 존재하지 않는 분석 ID | 사용자에게 재요청 안내 |
| `409` | `IDEMPOTENCY_CONFLICT` | 같은 요청 ID에 다른 이미지나 입력 조건을 사용함 | 새 요청 ID로 명시적으로 다시 요청 |
| `429` | `AI_QUEUE_FULL` | AI 분석 대기 작업이 100개에 도달함 | `retryAfterMs` 이후 같은 `requestId`로 재시도 |
| `503` | `MODEL_UNAVAILABLE` | AI 서버가 종료 중이라 신규 접수를 받지 않음 | 백오프 후 같은 `requestId`로 재시도 |

이미지 크기·형식 오류(`IMAGE_TOO_LARGE`, `UNSUPPORTED_IMAGE_TYPE`)는 접수 시 HTTP `413`·`415`가 아니라 아래 비동기 종료 결과로 전달됩니다. 사용자별 요청 빈도 제한(`RATE_LIMITED`)과 AI 서버가 응답하지 않을 때의 `503 AI_GATEWAY_UNAVAILABLE`은 서비스 백엔드가 PWA에 반환하는 코드이며 AI 서버는 만들지 않습니다.

모든 재시도 가능한 응답에는 `retryable`과 `retryAfterMs`를 포함합니다. 동일한 `requestId`와 동일한 요청 내용은 기존 작업을 반환하여 중복 작업을 만들지 않습니다. 같은 `requestId`로 다른 객체 키·해시·입력 조건을 보내면 기존 결과를 재사용하지 않고 HTTP `409`와 `IDEMPOTENCY_CONFLICT`를 반환합니다.

`AI_QUEUE_FULL`은 요청 빈도 제한인 `RATE_LIMITED`와 구분합니다. FastAPI의 인메모리 대기 큐는 실행 중인 작업을 제외하고 최대 100개를 저장합니다. 큐가 가득 차면 작업 객체를 남기지 않고 다음 오류를 즉시 반환합니다.

```json
{
  "error": {
    "code": "AI_QUEUE_FULL",
    "message": "현재 분석 작업량이 너무 많습니다. 잠시 후 다시 시도해 주세요.",
    "retryable": true,
    "retryAfterMs": 3000
  }
}
```

### 비동기 작업 종료 결과

| 작업 결과 | 발생 조건 | 서비스 대응 |
| --- | --- | --- |
| `COMPLETED` + `documentType=OTHER` + 빈 `items` | 비대상 또는 식재료 근거 없음 | 재촬영·직접 입력 안내 |
| `COMPLETED` + `NEEDS_REVIEW` | 일부 값 누락, 흐림, 모델 충돌 | 확인 가능한 후보와 수정 화면 제공 |
| `FAILED` + `MODEL_UNAVAILABLE` | OCR·Gemma를 실행할 수 없거나 응답을 해석하지 못함 | 직접 입력 제공, 재시도 가능 여부 표시 |
| `FAILED` + `DEPENDENCY_UNAVAILABLE` | S3 읽기·서명 URL 생성 실패, GPU Worker 5xx·타임아웃·연결 실패 | 같은 이미지로 새 요청 또는 직접 입력 안내 |
| `FAILED` + `INVALID_REQUEST` | 허용되지 않은 `objectKey`, 이미지 없음, `sha256` 불일치, Worker가 거절한 요청(원인 코드는 메시지에 포함) | 재시도하지 않고 업로드부터 다시 진행 |
| `FAILED` + `IMAGE_TOO_LARGE` / `UNSUPPORTED_IMAGE_TYPE` | 15MB·4천만 픽셀 초과, JPEG·PNG·WebP 외 형식 | 압축·변환 후 새 요청 |
| `FAILED` + `INTERNAL_ERROR` | 예상하지 못한 내부 오류 | 재시도 가능, 반복되면 운영 확인 |

`retryable=true`인 오류는 AI 서버가 같은 작업 안에서 1초 뒤 한 번 더 전체 분석을 실행하고, 그래도 실패하면 `FAILED`로 기록합니다. 비식품·비대상 이미지는 `FAILED`가 아니라 `COMPLETED` + `documentType=OTHER` + 빈 `items`입니다.

`GET /ai/v1/analyses/{analysis_id}`는 작업이 정상적으로 조회되면 실패 작업도 HTTP `200`과 `status=FAILED`로 반환합니다. 분석 ID가 없거나 조회 서비스 자체가 장애인 경우에만 해당 HTTP 오류를 사용합니다.

실패 응답 형식은 5.2절의 실패 예시와 같습니다.

## 11. 인증과 개인정보

현재 인증은 여러 발급 키를 DB에서 조회하는 방식이 아니라 환경변수에 저장된 공유 키 하나를
상수 시간 비교하는 방식입니다. 서비스 백엔드는 `X-Internal-API-Key`로 EC2 FastAPI를 호출하고,
EC2 FastAPI는 `X-Worker-API-Key`로 GPU Worker를 호출합니다. EC2의
`REMOTE_INFERENCE_API_KEY`와 Worker의 `WORKER_API_KEY`는 같은 값이어야 합니다. 운영 설정에서는
이 키들이 필수이며, 로컬 환경에서 키를 비워 인증을 끈 설정을 운영에 사용하지 않습니다.

- AI API는 사설 네트워크 또는 서비스 간 인증을 통해서만 호출합니다.
- PWA 업로드 주소는 짧게 만료시키고, 분석 요청에는 서버가 소유권을 확인한 객체 키만 사용합니다. FastAPI는 허용 접두어(`uploads/`)의 객체만 받아들이고, 작업을 처리할 때 10분짜리 S3 GET 서명 URL을 만들어 GPU Worker에 전달합니다. Worker는 허용 호스트(`WORKER_ALLOWED_IMAGE_HOSTS`)의 HTTPS URL만 내려받고 사설·루프백 주소는 차단하며, `X-Worker-API-Key`로 EC2와 인증합니다.
- 영수증 OCR 결과는 후처리 전에 카드번호(13~19자리 숫자열)와 휴대전화·유선 전화번호 패턴을 `[REDACTED]`로 마스킹합니다. 주소와 멤버십 번호는 현재 패턴 마스킹 대상이 아니며, 일반 로그에는 OCR 원문과 `evidenceText`를 남기지 않는 방식으로 보호합니다.
- 로그에는 원본 이미지와 서명 URL, 인증 토큰, SHA-256, 전체 OCR 문자열과 `evidenceText`를 남기지 않습니다.
- 콜백 연동 장애를 추적하기 위해 백엔드로 보낸 콜백 본문 요약(분석 ID·상태·문서 유형과 상품별 후보명·카테고리·보관 방식·측정 방식·수량·중량·소비기한·`reviewReasons`)과 백엔드가 거부한 응답 본문(최대 2,000자)은 로그에 남깁니다. 이 값은 사용자가 확정한 재고가 아니라 AI 후보값입니다. 날짜별 파일 로그와 CloudWatch Logs 모두 14일 이하로 보관하고 열람 권한은 운영 담당자로 제한합니다.
- 모델 개선용 이미지의 수집은 동의 방식·보관기간·철회 절차와 저장소가 승인된 뒤에만 활성화합니다.
- 모델 추적 정보에는 자체 모델·프롬프트·사전·정책 버전만 남기고 원본 입력과 전체 모델 출력을 저장하지 않습니다.

S3 원본 이미지의 보관기간과 삭제 주체는 개인정보 정책에서 별도로 확정해야 합니다. 분석 작업의 큐와 진행 상태는 프로세스 메모리에만 있습니다. 완료·실패한 분석 결과는 피드백 원본으로 쓰기 위해 AI PostgreSQL에 저장하고 purge_after 기본값을 90일로 둡니다. 실제 삭제는 외부 스케줄러가 정리 함수를 호출해야 합니다. 사용자 피드백은 동의 여부와 함께 저장하며, 동의한 수정만 학습 후보로 사용합니다. 동의 철회 시 해당 냉장고의 피드백을 학습 후보에서 제외하는 절차는 백엔드와 별도로 정합니다.

## 12. 검증 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 선명한 우유 패키지와 날짜 | `NEEDS_REVIEW`(`RECOGNIZED`는 미반환), `DAIRY`, `dateType=USE_BY`인 OCR 날짜와 근거 반환 |
| 날짜가 없는 애호박 실물 | 식별 성공 시 `AI_ESTIMATED`, 분석일 기준 추정 기간(신뢰도 0.35)과 가정 반환 |
| 구매일이 없거나 1년 넘게 지난 영수증 | 보관기간 규칙이 있는 상품만 분석일 기준 `AI_ESTIMATED`(신뢰도 0.35), 규칙이 없으면 `UNKNOWN` |
| 흐린 냉장고 전체 사진 | `NEEDS_REVIEW`, 화질 문제와 재촬영 안내 |
| 음식과 무관한 풍경 사진 | `COMPLETED`, `documentType=OTHER`, 빈 항목 목록 반환 |
| 영수증의 축약 상품명 | `name.value`는 OCR 상품명, 표준 후보는 `name.normalizedValue`로 반환. 유사도 매칭이면 `CATALOG_FUZZY`·`NEEDS_REVIEW` |
| Gemma가 상품명을 줄여 반환(`불향차돌떡볶이→떡볶이`) | `name.value=불향차돌떡볶이`, `name.normalizedValue=떡볶이` |
| `1kg` 두부 포장 | `measureType=WEIGHT`, `weight.value=1000`, `weight.unit=G`로 정규화 |
| `1L` 우유 포장 | `measureType=WEIGHT`, `weight.value=1000`, `weight.unit=ML`로 정규화 |
| `2개입 500g` 포장 | `measureType=WEIGHT`, `weight=500 G`. `2개입`은 `name.evidenceText`에 보존 |
| 숫자만 보이고 단위가 잘린 사진 | 용량을 추정하지 않고 `NEEDS_REVIEW` 반환 |
| 과거 5년 전 소비기한 날짜로 인식 | 날짜로 채택하지 않음. 보관기간 규칙이 있으면 `AI_ESTIMATED`, 없으면 `UNKNOWN`·`NEEDS_REVIEW` |
| `excludedIngredientNames` 포함 레시피 | 추천 후보 생성 전에 제외하고 `excludedIngredientCheck=PASSED`만 반환 |
| 소수 `quantity` 또는 `COUNT`와 중량 동시 요청 | HTTP `400 INVALID_REQUEST` |
| `expirationDate`가 없는 추천 재고 | HTTP `400 INVALID_REQUEST` |
| 분석 대기/처리 중 FastAPI 재시작 | 미완료 작업과 멱등 상태는 복구하지 못함. 완료/실패 결과는 PostgreSQL 이력 저장 성공 시 기존 analysisId로 재조회 가능 |
| 레시피 동기화 페이지 중 한 항목 검증 실패 | 페이지 전체를 롤백하고 cursor를 전진시키지 않음 |
| 같은 레시피 원천 버전 재동기화 | `source + sourceRecipeId` 기준으로 중복 생성 없이 멱등 반영 |
| 완료 콜백 중복 | 같은 `analysisId`를 여러 번 받아도 백엔드가 한 번만 반영 |
| 완료 콜백 전달 실패 | 제한 재시도 후 GET 누락 확인 경로 사용. 재시작 이후 전달을 보장하지 않음 |

### 레시피 v16 오류 격리/취향 판정 캐시

입력/스키마/모델 출력 오류는 해당 요청에만 격리한다. 원격 연결 장애/과부하가 연속 3회 발생하면 RANK를 30초 제한하고 복구 시험 하나만 허용한다. 빠른 일시 장애만 원래 시간 예산 안에서 최대 1회 재시도하며 429/시간초과는 즉시 재전송하지 않는다.

태그별 검증 판정은 레시피 원문/revision/태그 집합/모델명/프롬프트/정책 키로 메모리에 최대 512개/10분 재사용한다. 실패/UNKNOWN/거부된 근거는 저장하지 않는다. 재고 소모량/임박 활용/최종 순위는 현재 재고로 다시 계산한다. trace.preferenceDecisionCacheHits와 PREFERENCE_DECISION_CACHE_USED로 재사용을 표시하며 모두 적중하면 recommendationEngine=AI, aiCalls=0일 수 있다. AI_CIRCUIT_OPEN과 AI_TRANSIENT_RETRY는 호출 제한/실제 재시도를 구분한다. GET과 레시피 콜백은 동일 스키마다. 프로세스 재시작/replica 간 공유는 보장하지 않으며 기존 작업 테이블은 유지하며 원천 맛 평가 저장소에는 별도로 023 SQL이 필요하다.

### v16 조리법/원천 분량/구매 부담 검증

- 취향 모델 입력에 tasteContext를 추가한다. 전체 원문 조리 단계에서 튀김 여부와 관련 인용을 선별하고 고추장/고춧가루/기름/쌈장 등의 원문 분량을 함께 전달한다. 관련 인용은 최대 2개/각160자, 양념 분량은 최대8개이며 일부 입력이 축약됐는지 명시한다. 공개 레시피 원문은 축약하지 않는다. 원문에 없는 인분/맛 강도/스코빌/영양은 추정하지 않는다.
- 담백한거/담백한맛/담백한음식은 실제 튀김 조리 단계가 있으면 MATCHED 근거를 거부한다. 안매운거를 담백한거와 동일시하지 않는다. 고추장만2g 이하이고 다른 명시 G 합계 대비1% 미만이며 제목에 명시적 매운 표현이 없으면 매운 취향 근거를 보류한다. 이는 초기 선별 정책값이며 관능평가로 검증된 맛의 임계값이 아니다. 다른 고추 재료가 있거나 분량이 불명확하면 이 비율로 맛을 단정하지 않는다.
- 같은 취향 상태 / 임박 활용 / 원문 근거 수 조건에서 부족 재료5종 초과 후보를 뒤에 비교한다. 그 안에서 분량 확정, 원문 인분 확인 여부를 우대한다. 후보 자체를 삭제하거나 취향 비일치 후보를 무조건 앞으로 보내지 않는다. confirmationReasons에 큰 구매 부담/소량 매운 근거/튀김 확인 사유를 남긴다.
- food-safety-v4 파서는 원문에 하나의 인분이 명시된 경우만 baseServings에 보존하고 revision에 포함한다. 명시값이 없는 기존 원천을 기본1인분으로 바꾸지 않는다. 기존 DB snapshot은 자동 갱신되지 않으며 검증 후 재파싱/재반입이 필요하다. 이번 점검의 Dev329건 중 명시 인분이 저장된 원천은 한식 정밀레시피3건이며 식품안전나라 원문325건에서 명시 인분은 찾지 못했다. 이 수치는 점검 시점 데이터이지 고정 서비스 제한이 아니다.
- 실제 Dev 정량 대조 시험에서 원문4인분 김치볶음밥을 요청2인분으로 환산해 흰밥460g을 계산했다. 오늘 임박 재고10g을 먼저, 다음 재고450g을 사용하도록 반환했다. 이것은 기존 정량 경로의 시험이며 v16 모델 품질/지연 개선의 증거는 아니다.
- 새 원문 검증/정렬의 비교는 저장한 v15 응답을 재생한 회귀 시험으로 구분한다. 실제 v16 Gemma 결과는 FastAPI/Worker 함께 배포 후 확인한다. 정책/프롬프트 변경으로 이전 취향 판정 캐시를 재사용하지 않는다. SQL 변경은 없고 API 요청/응답 키는 유지한다.


### 임박 활용 / 취향 / 구매 부담

취향이 있으면 검증된 MATCHED만 recommendations에 포함합니다. UNKNOWN은 최대 3개의 confirmationCandidates에서 취향 미확인 사유와 함께 별도 반환하고 NOT_MATCHED는 두 배열에서 제외합니다. 일치 수가 적으면 10개를 채우지 않으며 0개도 정상 결과입니다. 취향이 없으면 기존 임박 활용 추천을 유지합니다. 같은 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다.

추가 구매 목표는 레시피 1개당 20,000원이지만 현재 가격 / 포장 데이터가 없어 충족 여부는 미확인입니다. 부족 식재료 5종 이내는 임시 부담 지표입니다. trace 진단 필드가 추가되며 기존 요청 / 작업 테이블을 바꾸지 않고 FastAPI와 Worker recipe-grounded-v10을 함께 배포합니다.

## 레시피 추천 처리 경계와 확정 정책

취향이 있으면 검증된 MATCHED만 recommendations에 포함합니다. UNKNOWN은 최대 3개의 confirmationCandidates에서 취향 미확인 사유와 함께 별도 반환하고 NOT_MATCHED는 두 배열에서 제외합니다. 일치 수가 적으면 10개를 채우지 않으며 0개도 정상 결과입니다. 취향이 없으면 기존 임박 활용 추천을 유지합니다. 같은 상태에서 임박 활용을 우선합니다. 취향 일치 + 임박 활용이 최우선이며 취향 일치 비임박 후보도 취향 불일치 임박 후보보다 앞섭니다. 서로 다른 원문 근거 수, 새로운 임박 주재료 / 전체 임박 재료 활용, 부족 식재료 5종 이내와 분량 확인 상태를 뒤이어 비교합니다. 최종 순위는 FastAPI의 단일 선정 단계에서 결정하고 Gemma는 취향 원문 근거를 평가합니다.

원천 자체가 없는 임박 주재료는 먼저 보충할 수 있습니다. 취향 부족 보충은 해당 재료의 적합 DB 후보를 모두 정상 평가했는데도 MATCHED가 없을 때 실행합니다. 평가 창 밖 UNKNOWN을 후보 부재로 단정하지 않습니다. 후보가 적은 임박 재료의 대표성을 먼저 확보하고 잔여 슬롯으로 작은 후보군의 평가를 완성합니다.

외부 보충은 한 추천에서 최대 한 번, RECIPE_SUPPLY_TIMEOUT_SECONDS 기본 8초 / 범위 1~20초이며 공식 원천 / Tavily / 추출이 공유합니다. 공식 원천 대기는 최대 3초이고 전체 AI 기본 45초 예산의 잔여시간도 넘지 않습니다. RANK는 최대 두 단계, 각 단계 기본 20초와 전체 잔여시간 중 작은 값으로 제한합니다. 보충 시간 초과는 RECIPE_SUPPLY_BUDGET_EXHAUSTED로 구분하고 검증된 추천을 적게 반환합니다. 전체 큐 / DB / 콜백 SLA를 뜻하지 않습니다.

취향이 있으면 requestId를 제외한 재고 스냅샷 / 냉장고 / 태그 집합 / 인분 / 제외 조건 / 최근 추천 / 정책 / 모델 / 공급자 설정 / 한국 날짜와 시간대를 기준으로 기본 300초 같은 추천을 재사용합니다. 무취향은 요청 seed를 구분해 동등 후보를 다양화합니다. 멱등 접수의 requestId 검증은 유지합니다. 캐시는 프로세스 메모리이며 재시작 / replica 공유는 보장하지 않습니다.

trace.recommendationCacheHit는 완료 추천 재사용 또는 동시 계산 공유입니다. 재사용 요청은 aiCalls / 검색 수 / 입력 크기 등의 작업 카운터가 0이며 timingsMs는 현재 요청의 recommendationMs입니다. recommendationId / generatedAt / 후보 진단은 원본 스냅샷입니다. RECOMMENDATION_SNAPSHOT_REUSED 경고로 구분합니다. trace.candidateCoverage는 임박 주재료별 eligible / shortlisted / evaluated / recommended 수이며 정확도나 전체 DB의 취향 적합 후보 수가 아닙니다.

부족 식재료가 있으면 SHOPPING_COST_UNVERIFIED와 2만원 충족 미확인 사유를 표시합니다. 5종은 비용 환산값이 아니며 실제 가격을 생성하지 않습니다. source_processing은 원문 지문별 성공 / 실패 유예와 동시 추출 공유, replenishment는 공급 예산과 저장 승인, result_cache는 추천 스냅샷, selection은 최종 선정을 담당합니다. 독립 수집 작업 / 영속 취향 프로필은 포함하지 않습니다. 원천 맛 평가의 023 SQL을 먼저 적용하고 FastAPI와 Worker recipe-grounded-v10을 함께 배포합니다.

## 원천별 맛 특성 평가

레시피 원문 전체를 기존 Gemma의 PROFILE 단계로 사전 평가하고 `recipe_ai.taste_profiles`에 저장합니다. SPICY / SWEET / SALTY / MILD / PEPPERY를 각각 SUPPORTED / NOT_SUPPORTED / UNKNOWN으로 평가합니다. 칼칼함은 일반 매운맛과 분리하며 국물요리로만 제한하지 않습니다. SUPPORTED는 AI 추정과 원문 근거 검증 통과이며 실제 맛 / 맛 강도 / 관능평가 정답을 확정한 값이 아닙니다.

원문 번호와 인용의 조합을 출력 스키마로 제한하고, 공백 차이 외의 다른 내용 / 번호는 거부합니다. 단일 재료명만으로 맛을 확정하지 않으며 조리 구절과 분량 근거를 검증합니다. 튀김 / 강한 양념의 담백함 주장과 근거 부족은 UNKNOWN으로 보류합니다. 원문 한 배치의 분량이 모두 있으면 기준 인분 미상이어도 정성 평가가 가능하지만 인분 / 사용량 환산은 하지 않습니다.

추천 시 전체 검색 후보의 현재 원문 / 모델명 / 프롬프트 / 평가 버전과 일치하는 저장 평가를 조회합니다. 저장 평가는 AI 입력 창 밖 후보에도 적용하고, 준비되지 않은 원천 / 별도 요구는 기존 제한된 요청별 평가와 규칙 결과로 처리합니다. 모든 원천이 사전 평가된 상태라는 뜻은 아닙니다. 저장된 UNKNOWN을 단일 재료명 주장으로 덮지 않습니다.

추천 항목의 `tasteProfile`은 기본 null이며 dimensions 배열로 평가와 evidence(field / referenceNo / quote), cookingEvidence(STEP 원문 번호 / 인용), limitations를 제공합니다. 기존 preferenceAssessments는 요청 태그별 상태를 유지합니다. trace.tasteProfileCount는 일반 유효 후보 중 평가가 연결된 수이며 모델 호출 수가 아닙니다. TASTE_PROFILE_USED와 구분하고, 프로필만 재사용하면 recommendationEngine=AI / aiCalls=0일 수 있습니다. 사진 분석 / 개인 피드백 / 레시피 원천 동기화 API는 변경하지 않습니다.

FastAPI / Worker를 함께 배포하고 먼저 DB 소유자 권한으로 023_recipe_taste_profiles.sql을 적용해야 합니다. dev receipt_ai 역할은 CREATE 권한이 없어 현재 직접 적용은 거부됐습니다. SQL에 해당 역할의 새 테이블 / 시퀀스 최소 권한을 포함했으며 다른 환경 역할은 운영자가 확인합니다. 조회 오류 / 2초 초과 시 TASTE_PROFILE_STORE_UNAVAILABLE로 기존 추천을 유지합니다.

사전 평가는 배포 환경에서 `python -m app.recipes.profile_backfill --limit 20 --after-id 0`으로 명시한 ACTIVE 승인 원천만 순차 처리합니다. 동일 버전을 재사용하고 처리 중 바뀐 원천 / 미등록 웹 원천은 저장하지 않습니다. 기존 GPU 자원을 공유하므로 작은 묶음으로 비혼잡 시간에 실행합니다. 별도 자동 수집 데몬이나 모든 원천의 평가 완료를 뜻하지 않습니다.

실제 RunPod 원문 시험과 별개로 사람 검토 정답셋은 아직 필요합니다. taste_evaluation 도구는 맛별 precision / recall / coverage / abstained를 구분하며 미확정을 정답으로 계산하지 않습니다. 원문 검토 라벨과 실제 관능평가를 구분합니다.

### TasteProfile 응답 필드

| 필드 | 형식 | 의미 |
| --- | --- | --- |
| dimensions | array, 5개 | SPICY / SWEET / SALTY / MILD / PEPPERY 각각 한 번 |
| dimensions[].kind | string | 평가한 맛 종류 |
| dimensions[].status | SUPPORTED / NOT_SUPPORTED / UNKNOWN | 원문 기반 추정 지원 / 미지원 / 판단 보류 |
| dimensions[].evidence | array | field(TITLE / INGREDIENT / STEP), referenceNo, quote |
| dimensions[].cookingEvidence | object / null | 검토한 조리 단계의 STEP / referenceNo / quote. 새 PROFILE 평가는 필수지만 기존 이력은 null 가능 |
| dimensions[].limitations | string array | 추정의 한계 또는 서버 검증 코드. 사용자 취향이나 실제 관능평가 정답이 아님 |

UNKNOWN의 조리 인용은 검토한 원문일 뿐 해당 맛이 확인되었다는 의미가 아닙니다. 추천 항목의 tasteProfile 자체도 미평가이면 null입니다.


### 추천 적합성 / 임박 소모량 정책 v20

`limit`는 최대 개수이며 최소 보장 수가 아닙니다. 취향 일치가 1개면 정식 추천은 1개입니다. `PREFERENCE_MATCH_COUNT_BELOW_LIMIT` / `PREFERENCE_UNVERIFIED_CANDIDATES_SEPARATED` 경고로 적은 수 / 별도 확인 후보를 설명합니다. 기존 요청과 응답 스키마는 유지합니다. 취향 미확인을 불일치로 바꾸지 않습니다.

임박 포함은 실제 소진과 다릅니다. 같은 취향 / 소비기한 조건에서 제목에 명시된 임박 주재료와 일반 MAIN / 부재료를 구분합니다. 확정 배분 가능한 경우 임박 재고 ID의 같은 재료 / 단위별 소모 비율을 평균해 비교하고 reason에 근거를 설명합니다. 여유 재고와 다른 단위의 절대량은 합산하지 않습니다. 기준 인분 / 단위가 없으면 소모량을 만들지 않으며 UNRESOLVED와 확인 사유를 유지합니다. 여러 추천은 각각 독립 가상 배분입니다. 실제 재고 차감은 없습니다.

이번 v20에는 새 SQL이나 Worker 변경이 필요하지 않습니다. 기존 원천 맛 평가용 023 SQL은 여전히 별도 적용 대상입니다.
