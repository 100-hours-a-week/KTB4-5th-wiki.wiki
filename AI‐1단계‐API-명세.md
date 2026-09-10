# 단계 1: 모델 API 설계

## 1. 이 설계가 우리 서비스에 필요한 이유

우리 서비스에서 사진 인식 결과는 단순한 이미지 설명이 아니라 냉장고 재고, 소비기한 알림, 레시피 추천의 입력 데이터가 됩니다. 이미지 분석 형식이 바뀔 때마다 백엔드와 프론트엔드도 함께 수정해야 한다면 모델 개선 속도가 느려지고, 잘못 읽은 날짜가 그대로 사용자 알림에 반영될 수 있습니다.

따라서 AI 모델을 하나의 독립된 내부 서비스로 두고 다음 계약을 고정합니다.

- 어떤 이미지가 들어왔는지 판별합니다.
- 이미지에서 직접 확인한 값과 AI가 추정한 값을 구분합니다.
- 제품 개수와 중량·용량을 ERD의 `measure_type`에 따라 배타적으로 표현하고, 확인된 측정량은 `G` 또는 `ML`로 표준화합니다.
- 서비스가 처리할 수 있는 고정된 카테고리와 상태값만 반환합니다.
- 불확실한 결과는 사용자 확인 대상으로 전달합니다.
- 레시피 추천은 백엔드가 전달한 재료로 후보를 검색하고 AI PostgreSQL의 레시피 원본을 사용해 규칙 점수의 근거를 함께 반환합니다.

이 계약을 지키면 문자 인식·분류 모델을 교체하더라도 앱은 같은 응답 형식을 사용할 수 있습니다. 자체 분석 모듈의 구현이 바뀌어도 서비스 코드의 변경 범위를 최소화할 수 있습니다.

## 2. 서비스 내 역할

```mermaid
flowchart TD
    U[PWA 사용자] --> B[서비스 백엔드]
    B -->|업로드 주소 발급| U
    U -->|이미지 업로드| S[(S3)]
    B -->|분석 요청| A[AI Model API]
    A -->|허용된 객체 읽기| S
    A --> Q[FastAPI 인메모리 작업 큐]
    Q --> W[단일 분석 워커]
    W --> T{MobileNetV3 유형 판별}
    T -- 영수증 --> R[영수증 분석<br/>OCR·상품 사전·필요 시 Gemma]
    T -- 식품 실물 --> P[실물 분석<br/>바코드·포장 문자·식품 후보]
    T -- 미인식 --> N[재촬영·직접 입력]
    R --> V[공통 결과 검증]
    P --> V
    V --> X[인메모리 임시 분석 결과]
    X -->|완료 콜백| B
    B -->|결과 확인·수정| U
    U -->|사용자 확정| B
    B --> I[(냉장고 재고)]
```

그림에서는 전체 서비스 경계와 유형별 분기만 보여줍니다. 분석 작업의 큐·상태·결과는 단일 FastAPI 인스턴스의 메모리에만 존재하며 외부 작업 저장소에 영속화하지 않습니다. 레시피 원본은 AI PostgreSQL에서 관리하고, 백엔드 MySQL의 레시피 테이블은 동기화된 사본으로 사용합니다. 상품·별칭·비식품·보관기간 보조 자료의 저장 위치는 아직 정하지 않았습니다.

AI Model API는 외부 사용자에게 직접 공개하지 않습니다. 인증, 냉장고 소유권 확인, 요청량 제한은 서비스 백엔드가 담당하고 AI API는 내부 서비스 인증을 통과한 요청만 받습니다.

이미지 분석은 수 초가 걸리거나 재시도가 발생할 수 있으므로 비동기 작업으로 처리합니다. 사용자는 업로드 직후 `처리 중` 상태를 받고, 완료 후 결과 확인 화면으로 이동합니다.

### PWA와 EC2의 책임 경계

| 영역 | 담당 기능 | 담당하지 않는 기능 |
| --- | --- | --- |
| PWA | 촬영·파일 선택, 이미지 크기 조절·압축, S3 업로드, 작업 상태 조회, 결과 확인·수정 | 분류, 문자 인식, 상품 판별, 보관기간 계산, 추천 순위 계산 |
| 서비스 백엔드 | 인증·권한, Presigned URL 발급, MySQL 재료 관리, 사용자 확정 재고 저장, AI 작업 상태 중계, 레시피 동기화 실행 | 모델 추론, AI PostgreSQL 원본 수정 |
| FastAPI 분석 런타임 | 인메모리 접수 큐·상태·결과, 파이프라인 조정, CPU 추론 실행 분리 | 영속 작업 복구, 사용자 인증과 냉장고 권한 판단 |
| 레시피 추천 모듈 | 전달받은 재료 검증, AI PostgreSQL 레시피 검색, 제외 재료 적용, 임박도·보유율 규칙 점수 계산 | 백엔드 MySQL 재료 수정 |
| 레시피 동기화 모듈 | AI PostgreSQL의 변경 레시피를 안정 식별자와 버전으로 제공 | 백엔드 MySQL 직접 접속·수정 |

브라우저 기기 성능에 따라 결과가 달라지지 않도록 모델 추론은 EC2에서 수행합니다. PWA의 이미지 리사이즈·압축은 추론이 아니라 전송량을 줄이기 위한 입력 준비 단계입니다.

초기 출시에서는 AWS 그래픽 처리장치를 사용하지 않습니다. 단일 FastAPI 인스턴스가 `asyncio.Queue` 하나와 인메모리 작업 상태를 소유하고, 소비자 코루틴 하나가 분석 파이프라인을 순서대로 실행합니다. CPU 추론은 FastAPI 이벤트 루프를 막지 않도록 전용 실행기에서 수행합니다. 실행기를 스레드로 할지 자식 프로세스로 할지와 작업자 수는 실제 모델의 스레드 안전성·메모리 측정 전까지 확정하지 않습니다. Uvicorn 웹 worker는 큐가 분리되지 않도록 1개로 제한합니다.

프로세스 재시작·배포·EC2 중지 시 대기·처리·완료 작업이 모두 사라집니다. 이 동작을 MVP의 명시적 제약으로 수용하며 자동 복구를 보장하지 않습니다. 종료 시 신규 접수를 중단하고 정해진 유예시간 동안 진행 작업을 기다리되, 유예시간 값은 운영 측정 후 확정합니다. 서비스 제공 시간에는 AI 인스턴스를 실행 상태로 유지해야 하며, 중지된 동안 서비스 백엔드는 작업을 대신 보관하지 않고 `503 AI_GATEWAY_UNAVAILABLE`과 직접 입력 경로를 제공합니다.

### 2.1 모델별 역할과 호출 조건

| 순서 | 모델·기술 | 역할 | 호출 조건 |
| --- | --- | --- | --- |
| 1 | MobileNetV3-Small | `RECEIPT`, `PRODUCT`, `OTHER` 입력 유형 판별 | 판독 가능한 모든 이미지 |
| 2 | PP-OCRv5 모바일 검출·한국어 모바일 인식 | 문자, 신뢰도와 좌표 추출 | 영수증 및 글자가 있는 포장 제품 |
| 3 | 바코드와 승인된 상품·별칭·비식품 보조 사전 | 표준 상품명, 식품 여부, 카테고리와 기본 용량 확정 | 바코드 또는 OCR 후보가 있는 경우 |
| 4 | Ollama `gemma4:e2b` (`5.1B`, `Q4_K_M`) | 사전에 없는 OCR 상품행의 식품 여부와 카테고리 후보 제안 | 사전으로 확정할 수 없는 영수증 후보만 |
| 5 | 결정 규칙 | 원문 일치, 중복, 필수값, 날짜와 상태 검증 | 모든 자체 분석 결과 |

Gemma는 OCR에 없는 상품명을 새로 만들거나 최종 상품명을 자유롭게 요약하지 않습니다. OCR 원문 중 후보를 선택하는 역할로 제한하고, 최종 표준화 근거가 부족하면 `NEEDS_REVIEW`로 반환합니다.

입력 유형의 `OTHER`는 메뉴판·문서·사람 사진처럼 분석 대상이 아닌 이미지를 뜻합니다. 식재료 카테고리는 ERD의 `VEGETABLE`, `FRUIT`, `MEAT`, `SEAFOOD`, `DAIRY`, `TOFU_BEAN`, `GRAIN_NOODLE`, `PROCESSED`, `SEASONING`, `BEVERAGE`, `ETC`만 반환합니다. 따라서 입력 유형의 `OTHER`와 식재료 카테고리의 `ETC`를 서로 바꾸어 사용하지 않습니다.

### 2.2 ERD 정합성 기준

이 API의 재고 후보는 `ingredients`에 저장하기 쉬운 이름과 타입을 사용합니다. 다만 분석 결과는 임시 후보이므로 `ingredient_id`, `refrigerator_id`, `created_at`, `updated_at`은 AI가 만들지 않고 서비스 백엔드가 재고 저장 시 채웁니다.

| API 필드 | ERD 열 | 규칙 |
| --- | --- | --- |
| `name.value` | `ingredients.name` | 사용자 확인 전에는 임시 후보이며 최대 100자로 검증 |
| `category.value` | `ingredients.category` | ERD의 11개 코드만 허용 |
| `storageType.value` | `ingredients.storage_type` | `REFRIGERATED` 또는 `FROZEN`; 기본 제안은 `BUSINESS_RULE` 출처로 표시 |
| `measureType` | `ingredients.measure_type` | `COUNT` 또는 `WEIGHT` |
| `quantity.value` | `ingredients.quantity` | `COUNT`일 때만 1~100 정수, `WEIGHT`일 때 `null` |
| `weight.value` | `ingredients.weight_value` | `WEIGHT`일 때만 양수, `COUNT`일 때 `null` |
| `weight.unit` | `ingredients.weight_unit` | `COUNT`이면 `NONE`, `WEIGHT`이면 `G` 또는 `ML` |
| `expiration.date` | `ingredients.expiration_date` | 재고 저장 시 필수. AI가 확정하지 못하면 사용자가 날짜를 입력해야 저장 가능 |
| `image.objectKey` | `ingredients.ingredient_image_key` | 사용자 확정 후 서비스가 필요할 때 복사·연결하며 최대 512자로 검증 |

백엔드 MySQL ERD에는 분석 작업·피드백·상품·별칭·보관기간 테이블이 없습니다. 분석 작업·결과는 FastAPI 메모리에만 두고, AI PostgreSQL에는 레시피 원본을 저장합니다. 레시피 검색 공급자는 식품안전나라, TheMealDB, Tavily 순서로 정했지만 AI PostgreSQL의 물리 테이블 명세와 보조 자료의 저장 위치는 아직 확정하지 않았으므로 이 문서에서 임의로 정의하지 않습니다. 또한 백엔드 ERD에는 알레르기·비선호·취향 테이블도 없으므로 추천 API는 호출자가 전달한 제외 재료만 적용합니다.

### 2.3 현재 검증 상태가 API에 미치는 영향

2단계의 외부 영수증 21장 최초 평가에서는 상품행 정밀도 95.6%, 재현율 81.1%, 종합점수 87.8%였으며, OCR부터 후처리까지 전체 95% 완료시간은 18.44초였습니다. 이후 세 번 반복한 현재 기준은 정밀도 95.1%, 재현율 73.6%, 종합점수 83.0%입니다. 반복 실험은 기존 OCR 결과를 사용한 후처리 비교이며, 후처리만의 95% 완료시간은 약 11.9~15.7초입니다. 이를 최초 실험의 전체 처리시간이나 실제 EC2 측정값으로 해석하지 않습니다. 정확도 목표인 재현율·종합점수 90%에 미달하고, 최초 실험의 전체 처리시간도 긴 영수증 목표 12초를 넘었으므로 현재 파이프라인에서 `RECOGNIZED` 후보 범위를 확대하지 않습니다. 어떤 상태든 사용자 확인 전에는 재고에 저장하지 않습니다.

따라서 API는 다음 원칙을 지킵니다.

- 모델 출력만으로 재고를 바로 저장하지 않고 항상 결과 확인 단계를 거칩니다.
- 긴 영수증, 상품행 누락 가능성, 비식품 후보, 깨진 상품명은 `NEEDS_REVIEW`로 반환합니다.
- `RECOGNIZED`는 별도 촬영 평가 자료와 실제 EC2 측정에서 승인 기준을 통과한 경로에만 허용합니다.
- `modelTrace`에 파이프라인·모델·정책·상품 사전 버전을 남깁니다.
- 처리시간을 넘긴 작업은 무한 재시도하지 않고 사용자 확인 또는 직접 입력으로 전환합니다.

## 3. 상태와 근거 설계

### 3.1 사용자 표시 상태

| API 값 | 사용자 표시 | 결정 기준 | 사용자 행동 |
| --- | --- | --- | --- |
| `RECOGNIZED` | 표시 없음 | 이미지에서 필수값을 직접 확인했고 검증 규칙을 통과함 | 결과를 그대로 등록하거나 수정 |
| `UNRECOGNIZED` | 미인식 | 입력 유형 또는 식재료를 식별할 근거를 찾지 못함 | 다시 촬영하거나 직접 입력 |
| `NEEDS_REVIEW` | 확인 필요 | 일부 값 누락, 낮은 화질, 모델 간 충돌, 비정상 날짜 등으로 자동 확정할 수 없음 | 표시된 필드를 확인·수정 |
| `AI_ESTIMATED` | AI 예상 | 식재료는 식별했지만 날짜가 이미지에 없어 승인된 보관기간 자료로 기간을 추정함 | 추정 근거를 보고 날짜를 입력·확정 |

### 3.2 상태 우선순위

한 항목에 여러 조건이 동시에 발생하면 다음 순서로 최종 상태를 결정합니다.

```text
UNRECOGNIZED > NEEDS_REVIEW > AI_ESTIMATED > RECOGNIZED
```

예를 들어 우유는 식별했지만 소비기한이 보이지 않고 이미지도 심하게 흐리다면 `AI_ESTIMATED`가 아니라 `NEEDS_REVIEW`를 반환합니다. 품질 문제를 감춘 채 추정값을 제공하지 않기 위함입니다.

### 3.3 필드별 출처

항목 전체 상태와 별개로 각 필드는 출처를 가집니다.

| 출처 | 의미 |
| --- | --- |
| `OCR` | 이미지의 문자 영역에서 직접 읽음 |
| `VISION` | 실물 형태 또는 패키지 특징으로 인식함 |
| `BARCODE` | 바코드와 상품 DB로 확인함 |
| `RECEIPT_LINE` | 영수증 상품 행에서 읽음 |
| `CATALOG` | 승인된 상품·별칭 보조 자료에서 확인함 |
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
- 현재 ERD는 한 재고 행에서 개수와 중량을 동시에 저장하지 않습니다. `2개입 500g`은 총량이 분명하면 `measureType=WEIGHT`, `quantity=null`, `weight.value=500`, `weight.unit=G` 후보로 만들고 `2개입`은 `evidenceText`에 남깁니다.
- 개수 관리가 더 적절하다고 사용자가 선택하면 `measureType=COUNT`, `quantity=2`, `weight=null`, `weight.unit=NONE`으로 확정합니다. AI가 두 표현 중 하나를 임의로 확정하지 않도록 최초 후보는 `NEEDS_REVIEW`로 처리합니다.

## 4. 엔드포인트 목록

기본 경로는 `/ai/v1`이며, 모델 변경이 아니라 API 계약이 깨질 때만 버전을 올립니다.

| Method | Endpoint | 기능 |
| --- | --- | --- |
| `POST` | `/ai/v1/analyses` | 이미지 분석 작업 생성 |
| `GET` | `/ai/v1/analyses/{analysisId}` | 작업 상태와 분석 결과 조회 |
| `POST` | `/ai/v1/analyses/{analysisId}/feedback` | 사용자 확정값 전달. 영속 저장소·보관정책 승인 전에는 활성화하지 않음 |
| `POST` | `/ai/v1/recipe-recommendations` | ERD 형식의 재고와 호출자가 전달한 제외 재료를 이용해 레시피 추천 |
| `GET` | `/ai/v1/recipe-sync/changes` | 백엔드가 AI PostgreSQL의 변경 레시피를 커서 기반으로 조회 |
| `GET` | `/ai/v1/models/status` | 배포 모델 버전과 서비스 준비 상태 확인 |

이미지는 AI API에 Base64로 직접 전달하지 않습니다. 서비스 백엔드가 접근 시간이 제한된 저장소 참조를 전달하여 요청 크기와 메모리 사용량을 줄입니다.

분석 완료 시 AI 서버는 환경설정에 등록된 백엔드 내부 API `POST /internal/v1/ai-analysis-results`를 호출합니다. 이 주소는 클라이언트가 요청마다 지정하지 않습니다. 백엔드는 `analysisId`를 멱등 키로 사용하며 동일 결과를 여러 번 받아도 한 번만 상태를 반영합니다.

```json
{
  "analysisId": "ana_02JEXAMPLE",
  "status": "COMPLETED",
  "result": {},
  "error": null,
  "completedAt": "2026-09-09T14:30:00+09:00"
}
```

`status=COMPLETED`이면 `result`는 GET 완료 응답의 분석 결과와 같고 `error`는 `null`입니다. `status=FAILED`이면 `result=null`이고 GET 실패 응답과 같은 `error`를 전달합니다. 콜백은 제한된 횟수만 재시도하며 GET은 정상 폴링이 아니라 콜백 누락 확인용으로 사용합니다. 재시도 상태가 메모리에 있으므로 AI 프로세스 재시작 이후 전달은 보장하지 않습니다.

백엔드가 콜백을 정상 반영하면 HTTP `2xx`를 반환합니다. 타임아웃·`429`·`5xx`는 재시도 대상으로 보고, 인증 실패·요청 형식 오류는 재시도하지 않고 운영 경고를 남깁니다. 서비스 간 인증 방식, timeout과 최대 재시도 횟수는 배포 전 부하·장애 시험으로 확정합니다.

백엔드는 분석 접수 시 `analysisId`와 자기 사용자 요청의 관계를 백엔드 소유 임시 상태에 보관해야 합니다. 이 저장 방식과 TTL은 현재 백엔드 ERD에 없으므로 백엔드 팀이 별도로 확정합니다. 예상 완료 제한시간이 지나도록 콜백을 받지 못한 작업에만 GET 확인을 시작하고, 설정된 횟수만 조회한 뒤 재요청 또는 직접 입력으로 종료합니다. 완료 제한시간과 확인 횟수는 실제 95%·99% 완료시간을 측정한 뒤 정하며 무기한 폴링하지 않습니다.

## 5. 이미지 분석 API 명세

### 5.1 분석 작업 생성

`POST /ai/v1/analyses`

#### 요청

```json
{
  "requestId": "req_01JEXAMPLE",
  "image": {
    "objectKey": "uploads/user-scope/2026/08/31/image-001.webp",
    "sha256": "72d88f..."
  },
  "inputHint": "AUTO",
  "locale": "ko-KR",
  "timezone": "Asia/Seoul"
}
```

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `requestId` | Y | 중복 요청 방지를 위한 서비스 요청 ID |
| `image.objectKey` | Y | 서비스가 발급하고 소유권을 확인한 S3 객체 키. 버킷은 서버 설정으로 고정 |
| `image.sha256` | Y | 중복 분석 캐시와 무결성 확인. 클라이언트 값은 참고값이며 서비스가 업로드 객체에서 다시 계산·검증 |
| `inputHint` | Y | `AUTO`, `RECEIPT`, `PRODUCT` 중 하나. 기본은 `AUTO` |
| `locale` | Y | OCR 언어 및 날짜 형식 해석에 사용 |
| `timezone` | Y | 날짜 검증 기준 시간대 |

#### 응답

```json
{
  "analysisId": "ana_01JEXAMPLE",
  "status": "QUEUED",
  "submittedAt": "2026-08-31T10:15:00+09:00",
  "pollAfterMs": 1000
}
```

성공 시 HTTP `202 Accepted`를 반환합니다.

접수 전에 서비스는 로그인 사용자에게 발급한 업로드 경로인지, 허용된 버킷·파일 형식·크기인지, 객체가 실제로 존재하는지를 확인합니다. `sha256`은 PWA가 보낸 값을 그대로 신뢰하지 않고 업로드 완료 시 서버 또는 저장소 검증 절차에서 얻은 값과 대조합니다. 검증된 객체 키와 해시만 분석 작업에 고정하여 다른 사용자의 객체 키 대입과 업로드 후 파일 교체를 막습니다.

내부 단계는 `QUEUED`, `CLASSIFYING`, `EXTRACTING`, `ENRICHING`, `VALIDATING`으로 추적합니다. PWA에는 내부 모델 이름을 노출하지 않습니다. 인메모리 큐에서 기다릴 때는 `QUEUED`, 소비자가 가져간 뒤에는 `PROCESSING`, 종료 후에는 `COMPLETED` 또는 `FAILED`로 보여줍니다. 별도 메시지 재전달이나 영속 단계 점유는 없으며 한 작업은 소비자 하나가 순서대로 처리합니다.

`analysisId`, `requestId` 멱등성, 상태와 완료 결과의 유효 범위는 현재 FastAPI 프로세스 수명으로 제한됩니다. 재시작 뒤에는 기존 ID 조회가 `404 ANALYSIS_NOT_FOUND`가 될 수 있으며, 서비스 백엔드는 새 요청으로 다시 접수하거나 직접 입력을 제공합니다. 완료 결과의 TTL과 최대 보관 건수는 메모리 측정 전까지 숫자를 임의로 정하지 않습니다.

### 5.2 분석 결과 조회

`GET /ai/v1/analyses/{analysisId}`

아래 응답은 계약을 설명하기 위한 예시입니다. 현재 모델이 `RECOGNIZED` 후보 승인 기준을 통과했다는 실측 결과가 아닙니다. 실제 운영에서 `RECOGNIZED`는 2.3절의 승인 조건을 충족한 경로에만 허용하며, 사용자 확인 없이 재고에 저장하지 않습니다.

#### 성공 예시: 실물 사진

```json
{
  "analysisId": "ana_01JEXAMPLE",
  "status": "COMPLETED",
  "documentType": {"value": "PRODUCT", "confidence": 0.98},
  "imageQuality": {"score": 0.91, "issues": []},
  "items": [
    {
      "itemId": "item_001",
      "displayStatus": "RECOGNIZED",
      "name": {
        "value": "서울우유 나100%",
        "normalizedValue": "우유",
        "source": "VISION",
        "confidence": 0.94
      },
      "category": {"value": "DAIRY", "source": "CATALOG", "confidence": 0.99},
      "storageType": {"value": "REFRIGERATED", "source": "BUSINESS_RULE", "confidence": 1.0},
      "measureType": "WEIGHT",
      "quantity": null,
      "weight": {
        "value": 1000,
        "unit": "ML",
        "source": "OCR",
        "confidence": 0.96,
        "evidenceText": "1 L"
      },
      "expiration": {
        "date": "2026-09-07",
        "dateType": "USE_BY",
        "source": "OCR",
        "confidence": 0.93,
        "evidenceText": "소비기한 26.09.07"
      },
      "reviewReasons": []
    }
  ],
  "modelTrace": {
      "pipelineVersion": "image-analysis-1.0.0",
      "classifierVersion": "doc-classifier-0.3.0",
      "ocrVersion": "pp-ocrv5-korean-mobile-1.0.0",
      "normalizerVersion": "food-normalizer-0.3.0",
      "dictionaryVersion": "product-dictionary-0.2.0",
      "policyVersion": "confidence-policy-1.0.0"
  }
}
```

#### 성공 예시: 영수증과 AI 예상

```json
{
  "analysisId": "ana_02JEXAMPLE",
  "status": "COMPLETED",
  "documentType": {"value": "RECEIPT", "confidence": 0.97},
  "items": [
    {
      "itemId": "item_101",
      "displayStatus": "AI_ESTIMATED",
      "name": {
        "value": "친환경 애호박",
        "normalizedValue": "애호박",
        "source": "RECEIPT_LINE",
        "confidence": 0.92
      },
      "category": {"value": "VEGETABLE", "source": "CATALOG", "confidence": 0.98},
      "storageType": {"value": "REFRIGERATED", "source": "BUSINESS_RULE", "confidence": 1.0},
      "measureType": "COUNT",
      "quantity": {"value": 1, "source": "BUSINESS_RULE", "confidence": 0.76},
      "weight": {"value": null, "unit": "NONE", "source": "BUSINESS_RULE", "confidence": 1.0},
      "expiration": {
        "date": null,
        "estimatedRange": {"from": "2026-09-03", "to": "2026-09-07"},
        "dateType": "ESTIMATED_CONSUMPTION_WINDOW",
        "source": "KNOWLEDGE_ESTIMATE",
        "confidence": 0.68,
        "assumptions": ["구매일 2026-08-31", "냉장 보관", "미절단 상태"],
        "evidenceIds": ["storage-guide-vegetable-014"]
      },
      "reviewReasons": ["표시된 소비기한이 없어 보관 조건을 기준으로 예상했습니다."]
    }
  ]
}
```

AI 예상은 단일 확정 날짜보다 기간으로 반환합니다. `ingredients.expiration_date`는 `NOT NULL`이므로 서비스 백엔드는 예상 기간을 그대로 재고에 저장하지 않습니다. 사용자가 보관 방식과 개봉 여부를 확인하고 날짜 하나를 선택하거나 직접 입력한 뒤에만 재고를 생성합니다.

영수증에 수량 표기가 없을 때 `measureType=COUNT`, `quantity.value=1`을 제안할 수 있지만 `source=BUSINESS_RULE`로 표시합니다. 묶음 여부가 애매하면 `NEEDS_REVIEW`로 보내며, 기본값을 영수증에서 직접 읽은 값처럼 표시하지 않습니다.

## 6. 피드백 API 명세

`POST /ai/v1/analyses/{analysisId}/feedback`

```json
{
  "itemId": "item_101",
  "action": "CORRECTED",
  "confirmed": {
    "name": "애호박",
    "category": "VEGETABLE",
    "storageType": "REFRIGERATED",
    "measureType": "WEIGHT",
    "quantity": null,
    "weightValue": 500,
    "weightUnit": "G",
    "expirationDate": "2026-09-05",
    "expirationSource": "USER_CONFIRMED"
  },
  "consentForModelImprovement": true
}
```

피드백을 활성화한다면 원본 추론 결과를 덮어쓰지 않고 `모델 예측`, `사용자 확정값`, `수정 차이`를 별도로 보관해야 합니다. 현재 합의된 AI PostgreSQL 범위는 레시피 원본이며 피드백 물리 스키마·보관기간·동의 철회 처리는 아직 정하지 않았습니다. 따라서 해당 사항이 승인되기 전에는 이 엔드포인트를 구현 완료로 간주하지 않습니다.

향후 저장 정책이 승인되어 정상적으로 기록되면 HTTP `201 Created`와 다음 응답을 반환합니다. `RECORDED`는 저장됐다는 뜻이며 학습 정답으로 승인됐다는 뜻이 아닙니다.

```json
{
  "feedbackId": "feedback_01JEXAMPLE",
  "analysisId": "ana_02JEXAMPLE",
  "status": "RECORDED",
  "modelImprovementConsent": true,
  "trainingEligibility": "PENDING_REVIEW",
  "recordedAt": "2026-08-31T10:22:00+09:00"
}
```

## 7. 레시피 추천 API 명세

`POST /ai/v1/recipe-recommendations`

### 요청

```json
{
  "requestId": "req_recipe_001",
  "refrigeratorId": 17,
  "inventoryFingerprint": "7eb9556c5b583a95f056fa50d8e180d6f727134f75d9d2568e828468c3487c67",
  "recommendationMode": "EXCLUDE_EXPIRED",
  "inventory": [
    {
      "ingredientId": 101,
      "name": "두부",
      "category": "TOFU_BEAN",
      "storageType": "REFRIGERATED",
      "measureType": "WEIGHT",
      "quantity": null,
      "weightValue": 300,
      "weightUnit": "G",
      "expirationDate": "2026-09-10"
    },
    {
      "ingredientId": 102,
      "name": "대파",
      "category": "VEGETABLE",
      "storageType": "REFRIGERATED",
      "measureType": "COUNT",
      "quantity": 1,
      "weightValue": null,
      "weightUnit": "NONE",
      "expirationDate": "2026-09-12"
    }
  ],
  "excludedIngredientNames": ["땅콩", "고수"],
  "limit": 5
}
```

### 응답

```json
{
  "recommendationId": "rec_01JEXAMPLE",
  "refrigeratorId": 17,
  "inventoryFingerprint": "7eb9556c5b583a95f056fa50d8e180d6f727134f75d9d2568e828468c3487c67",
  "recommendationMode": "EXCLUDE_EXPIRED",
  "recommendations": [
    {
      "source": "RECIPE_SOURCE_TBD",
      "sourceRecipeId": "source-recipe-1024",
      "sourceRevision": "revision-token-example",
      "name": "두부 대파 조림",
      "imageUrl": null,
      "baseServings": 2,
      "ingredients": [
        {"ingredientNo": 1, "name": "두부", "amountText": "300g", "measureType": "WEIGHT", "amountValue": 300, "unit": "G"},
        {"ingredientNo": 2, "name": "대파", "amountText": "1대", "measureType": "COUNT", "amountValue": 1, "unit": "EA"}
      ],
      "steps": [
        {"stepNo": 1, "instruction": "두부와 대파를 손질합니다.", "imageUrl": null}
      ],
      "score": 0.89,
      "scoreBreakdown": {
        "expiringIngredient": 0.35,
        "inventoryCoverage": 0.31,
        "missingIngredientPenalty": 0.18,
        "variety": 0.05
      },
      "usesInventory": ["두부", "대파"],
      "usesExpiringIngredients": ["두부"],
      "missingIngredients": ["진간장"],
      "excludedIngredientCheck": "PASSED",
      "reason": "소비기한이 가까운 두부를 사용할 수 있고 추가 재료가 한 가지뿐입니다."
    }
  ],
  "generatedAt": "2026-08-31T10:20:00+09:00"
}
```

AI는 백엔드가 전달한 재료를 기준으로 승인된 출처에서 레시피를 검색하고, 검증·정규화한 원본을 AI PostgreSQL에 저장한 뒤 추천합니다. 실제 외부 레시피 공급자, 검색 API, 이용 허용 범위는 아직 정하지 않았으므로 `RECIPE_SOURCE_TBD`는 계약 구조를 보여주는 예시일 뿐 실제 코드값이 아닙니다. 공급자가 확정되기 전에는 외부 검색 기능이 준비됐다고 간주하지 않습니다.

AI와 백엔드의 데이터베이스 대리키는 공유하지 않습니다. 추천 응답은 AI가 관리하는 `source`, `sourceRecipeId`, `sourceRevision`을 안정 식별자로 사용하며 백엔드 MySQL의 `recipe_id`를 미리 생성하거나 추측하지 않습니다. 추천 응답은 동기화 전에도 화면을 구성할 수 있도록 ERD 대응 레시피 스냅샷을 포함합니다. 실제로 반환·저장할 수 있는 원문 범위는 공급자 이용 조건 확인 후 축소될 수 있습니다. 백엔드는 동기화 전 레시피를 MySQL에 이미 존재한다고 가정하지 않습니다.

추천 캐시는 `refrigeratorId`, `inventoryFingerprint`, `exclusionFingerprint`, `recommendationId`, `recommendationMode`, `generatedAt`을 유지합니다. `recommendationMode`는 `INCLUDE_EXPIRED` 또는 `EXCLUDE_EXPIRED`만 허용하며, 기본값은 안전한 `EXCLUDE_EXPIRED`입니다. `inventoryFingerprint`는 추천 생성 시점 재고의 정규화된 SHA-256 값입니다. `exclusionFingerprint`는 정규화·중복 제거·정렬한 `excludedIngredientNames`의 SHA-256 값이며, 두 fingerprint와 추천 모드를 함께 캐시 키 검증에 사용합니다. 따라서 제외 재료가 달라지면 기존 캐시를 재사용하지 않습니다.

현재 ERD에는 알레르기·비선호·선호 태그 테이블이 없습니다. 따라서 이 API는 호출자가 권한 확인 후 전달한 `excludedIngredientNames`만 후보 생성 전에 제외합니다. 빈 목록은 “알레르기 없음”을 뜻하지 않습니다. 영속 사용자 설정을 도입하기 전까지 응답은 `allergenCheck`라고 단정하지 않고 `excludedIngredientCheck`로 표시합니다. 자연어 의미 검색이나 생성 모델은 규칙 방식의 품질이 부족하다는 평가 결과가 있을 때 이후 버전에서 별도로 검증합니다.

요청 검증은 ERD의 CHECK 조건과 동일하게 수행합니다. `COUNT`이면 `quantity`는 1~100의 정수이고 `weightValue=null`, `weightUnit=NONE`이어야 합니다. `WEIGHT`이면 `quantity=null`, `weightValue>0`, `weightUnit`은 `G` 또는 `ML`이어야 합니다. `expirationDate`는 항상 필요하며, `ingredientId`가 해당 `refrigeratorId`의 재고인지 서비스 백엔드가 확인한 뒤 호출합니다. 조건을 어기면 HTTP `400 INVALID_REQUEST`를 반환합니다.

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

`cursor`는 백엔드가 해석하지 않는 불투명 값입니다. 최초 동기화의 cursor 표현, 페이지 크기 상한, 실제 주기, 인증 방식은 아직 합의되지 않았으므로 구현 시 확정해야 합니다. 한 페이지를 MySQL 트랜잭션으로 성공 반영한 뒤에만 백엔드가 `nextCursor`를 자체 저장합니다. 같은 페이지를 다시 받아도 `UNIQUE(source, source_recipe_id)`와 `sourceRevision`으로 멱등 반영합니다.

부모 레시피와 재료·단계는 한 트랜잭션으로 반영합니다. 재료와 단계는 각각 `ingredientNo`, `stepNo` 순서를 보존하며 같은 원천 버전의 자식 집합으로 교체합니다. 원천에서 더 이상 제공하지 않는 레시피는 삭제하지 않고 `status=INACTIVE` 변경 항목으로 전달합니다. `sourceRevision`은 동일 여부 확인용 불투명 토큰이며 문자열 대소 비교로 최신 순서를 판단하지 않습니다. 동기화 실패 시 기존 MySQL 사본을 유지하고 같은 cursor 페이지부터 재시도합니다.

동기화 항목은 MySQL ERD 제약을 통과해야 합니다. `recipe_ingredients.measureType`은 `COUNT`, `WEIGHT`, `VOLUME`, `UNKNOWN` 중 하나이고 `amountValue`·`unit` 조합도 해당 유형과 일치해야 합니다. 백엔드는 페이지 적용 전에 전체 항목을 검증하고, 한 항목이라도 실패하면 페이지 전체를 롤백한 뒤 cursor를 전진시키지 않습니다. 수정된 페이지를 같은 cursor로 다시 받아 멱등하게 재처리합니다.

변경 cursor가 비활성화 이벤트까지 전달하려면 AI PostgreSQL에 순서가 안정적인 변경 이력 또는 이에 준하는 조회 구조가 필요합니다. 물리 구조와 변경 이력 보관기간은 아직 미정이며, 백엔드의 최대 동기화 지연보다 짧게 삭제해서는 안 됩니다. `recipes.synced_at`은 백엔드가 해당 원천 버전을 성공 반영한 시각으로 기록합니다.

## 9. 모델 준비 상태 API

`GET /ai/v1/models/status`

이 엔드포인트는 내부 서비스와 운영 점검에서만 사용합니다. PWA에 모델 이름과 내부 배포 정보를 직접 노출하지 않습니다.

```json
{
  "serviceStatus": "READY",
  "pipelineVersion": "image-analysis-1.0.0",
  "models": [
    {"role": "INPUT_CLASSIFIER", "version": "doc-classifier-0.3.0", "ready": true},
    {"role": "OCR", "version": "pp-ocrv5-korean-mobile-1.0.0", "ready": true},
    {"role": "FOOD_ROW_CLASSIFIER", "version": "ollama-gemma4-e2b-q4_k_m", "ready": true}
  ],
  "checkedAt": "2026-08-31T10:14:58+09:00"
}
```

`serviceStatus`는 `STARTING`, `READY`, `DEGRADED`, `UNAVAILABLE` 중 하나입니다. 모델 파일이 존재한다는 이유만으로 `ready=true`를 반환하지 않고, 로딩과 최소 상태 점검을 통과해야 준비 상태로 표시합니다. 외부 API 장애만 있고 자체 기본 경로가 가능하면 `DEGRADED`로 표시합니다.

## 10. 오류 처리

분석 작업 생성은 이미지 내용을 추론하기 전에 `202 Accepted`를 반환합니다. 따라서 흐림·비대상 이미지·추론 실패는 생성 요청의 HTTP 오류가 아니라 이후 조회하는 작업 결과에 기록합니다.

### 요청 접수·조회 HTTP 오류

| HTTP | 오류 코드 | 발생 조건 | 서비스 대응 |
| --- | --- | --- | --- |
| `400` | `INVALID_REQUEST` | 필수 필드 누락, 잘못된 날짜·카테고리 | 요청 수정 후 재전송 |
| `401` | `UNAUTHORIZED_SERVICE` | 내부 서비스 인증 실패 | 호출 차단 및 보안 로그 기록 |
| `404` | `ANALYSIS_NOT_FOUND` | 존재하지 않는 분석 ID | 사용자에게 재요청 안내 |
| `409` | `IDEMPOTENCY_CONFLICT` | 같은 요청 ID에 다른 이미지나 입력 조건을 사용함 | 새 요청 ID로 명시적으로 다시 요청 |
| `413` | `IMAGE_TOO_LARGE` | 크기·해상도 제한 초과 | 클라이언트 압축 또는 재촬영 |
| `415` | `UNSUPPORTED_IMAGE_TYPE` | 지원하지 않는 파일 형식 | JPEG·PNG·WebP로 변환 |
| `429` | `RATE_LIMITED` | 사용자·서비스 한도 초과 | 대기 후 재시도 |
| `503` | `AI_GATEWAY_UNAVAILABLE` | 분석 접수·상태 조회 서비스 자체가 일시적으로 응답 불가 | 백오프 후 접수 여부를 같은 `requestId`로 확인·재시도 |

모든 재시도 가능한 응답에는 `retryable`과 `retryAfterMs`를 포함합니다. 동일한 `requestId`와 동일한 요청 내용은 기존 작업을 반환하여 중복 작업을 만들지 않습니다. 같은 `requestId`로 다른 객체 키·해시·입력 조건을 보내면 기존 결과를 재사용하지 않고 HTTP `409`와 `IDEMPOTENCY_CONFLICT`를 반환합니다.

### 비동기 작업 종료 결과

| 작업 결과 | 발생 조건 | 서비스 대응 |
| --- | --- | --- |
| `COMPLETED` + 빈 항목·`UNRECOGNIZED` | 비대상 또는 식재료 근거 없음 | 재촬영·직접 입력 안내 |
| `COMPLETED` + `NEEDS_REVIEW` | 일부 값 누락, 흐림, 모델 충돌 | 확인 가능한 후보와 수정 화면 제공 |
| `FAILED` + `MODEL_UNAVAILABLE` | 자체 모델을 실행할 수 없거나 제한 재시도 후에도 실패 | 직접 입력 제공, 재시도 가능 여부 표시 |
| `FAILED` + `DEPENDENCY_UNAVAILABLE` | 저장소·데이터베이스 등 필수 의존성 장애 | 제한 횟수 재시도 후 사용자에게 지연·실패 안내 |

`GET /ai/v1/analyses/{analysisId}`는 작업이 정상적으로 조회되면 실패 작업도 HTTP `200`과 `status=FAILED`로 반환합니다. 분석 ID가 없거나 조회 서비스 자체가 장애인 경우에만 해당 HTTP 오류를 사용합니다.

```json
{
  "analysisId": "ana_03JEXAMPLE",
  "status": "FAILED",
  "error": {
    "code": "MODEL_UNAVAILABLE",
    "message": "이미지 분석을 완료하지 못했습니다. 직접 입력하거나 잠시 후 다시 시도해 주세요.",
    "retryable": true,
    "retryAfterMs": 30000
  },
  "completedAt": "2026-08-31T10:16:30+09:00"
}
```

## 11. 인증과 개인정보

- AI API는 사설 네트워크 또는 서비스 간 인증을 통해서만 호출합니다.
- PWA 업로드 주소는 짧게 만료시키고, 분석 요청에는 서버가 소유권을 확인한 객체 키만 사용합니다. 분석 큐가 메모리에서 대기하는 동안에도 FastAPI 런타임은 Presigned URL이 아니라 허용된 버킷·경로를 읽는 최소 권한으로 객체에 접근합니다.
- 영수증의 카드번호, 전화번호, 주소, 멤버십 번호는 OCR 후 즉시 마스킹합니다.
- 로그에는 원본 이미지, 인증 토큰, 전체 OCR 문자열을 남기지 않습니다.
- 모델 개선용 이미지의 수집은 동의 방식·보관기간·철회 절차와 저장소가 승인된 뒤에만 활성화합니다.
- 모델 추적 정보에는 자체 모델·프롬프트·사전·정책 버전만 남기고 원본 입력과 전체 모델 출력을 저장하지 않습니다.

S3 원본 이미지의 보관기간과 삭제 주체는 개인정보 정책에서 별도로 확정해야 합니다. 분석 작업·OCR 중간 결과·분석 결과는 현재 프로세스 메모리에만 있으며 TTL 만료 또는 프로세스 종료 시 사라집니다. 사용자 피드백과 모델 개선용 자료는 저장소·동의·보관·삭제·철회 절차가 승인되기 전에는 영속 저장하지 않습니다.

## 12. 검증 시나리오

| 시나리오 | 기대 결과 |
| --- | --- |
| 선명한 우유 패키지와 날짜 | `RECOGNIZED`, `DAIRY`, OCR 날짜와 근거 반환 |
| 날짜가 없는 애호박 실물 | 식별 성공 시 `AI_ESTIMATED`, 보관조건과 추정 기간 반환 |
| 흐린 냉장고 전체 사진 | `NEEDS_REVIEW`, 화질 문제와 재촬영 안내 |
| 음식과 무관한 풍경 사진 | `UNRECOGNIZED`, 빈 항목 목록 반환 |
| 영수증의 축약 상품명 | 표준 식재료 후보와 신뢰도 반환, 모호하면 `NEEDS_REVIEW` |
| `1kg` 두부 포장 | `measureType=WEIGHT`, `weight.value=1000`, `weight.unit=G`로 정규화 |
| `1L` 우유 포장 | `measureType=WEIGHT`, `weight.value=1000`, `weight.unit=ML`로 정규화 |
| `2개입 500g` 포장 | 개수와 중량을 동시에 저장할 수 없으므로 `NEEDS_REVIEW`; 중량 후보는 500g, `2개입`은 근거에 보존 |
| 숫자만 보이고 단위가 잘린 사진 | 용량을 추정하지 않고 `NEEDS_REVIEW` 반환 |
| 과거 5년 전 날짜로 인식 | 날짜 검증에서 차단하고 `NEEDS_REVIEW` |
| `excludedIngredientNames` 포함 레시피 | 추천 후보 생성 전에 제외하고 `excludedIngredientCheck=PASSED`만 반환 |
| 소수 `quantity` 또는 `COUNT`와 중량 동시 요청 | HTTP `400 INVALID_REQUEST` |
| `expirationDate`가 없는 추천 재고 | HTTP `400 INVALID_REQUEST` |
| 분석 대기 또는 완료 후 FastAPI 재시작 | 기존 `analysisId`를 복구하지 못하며 백엔드는 재요청 또는 직접 입력 안내 |
| 레시피 동기화 페이지 중 한 항목 검증 실패 | 페이지 전체를 롤백하고 cursor를 전진시키지 않음 |
| 같은 레시피 원천 버전 재동기화 | `source + sourceRecipeId` 기준으로 중복 생성 없이 멱등 반영 |
| 완료 콜백 중복 | 같은 `analysisId`를 여러 번 받아도 백엔드가 한 번만 반영 |
| 완료 콜백 전달 실패 | 제한 재시도 후 GET 누락 확인 경로 사용. 재시작 이후 전달을 보장하지 않음 |
