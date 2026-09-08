# 단계 4: 멀티스텝 AI/파이프라인 구현 검토

## 1. 실행 방식

영수증을 읽는 것과 재고 후보를 만드는 것은 다른 작업입니다. 입력 유형을 구분하고, 문자를 읽고, 식품 후보를 고르고, 이름·측정값·날짜를 검증한 뒤 사용자에게 확인받는 순서는 유지합니다.

초기 구현은 단계별 외부 큐를 사용하지 않습니다. 단일 FastAPI 프로세스가 인메모리 `asyncio.Queue`에 분석 작업을 넣고, 소비자 코루틴 하나가 작업 하나의 전체 파이프라인을 순서대로 실행합니다. CPU 추론은 이벤트 루프를 막지 않도록 전용 실행기로 넘깁니다. 실행기 종류와 병렬도는 실측 전까지 확정하지 않습니다.

## 2. 이미지 분석 흐름

```mermaid
flowchart TD
    A[POST analyses] --> B[인메모리 큐 등록]
    B --> C[소비자 코루틴]
    C --> D[품질·입력 유형 판별]
    D -- 기타 또는 판독 불가 --> X[미인식·확인 필요 결과]
    D -- 영수증 --> E[OCR·좌표 기반 상품행 구성]
    E --> F[승인된 보조 자료 조회<br/>저장 위치 미정]
    F --> G{미확정 행이 있는가}
    G -- 예 --> H[Gemma 원문 행 선택]
    G -- 아니오 --> J[후보 결합·검증]
    H --> J
    D -- 실물 --> I[바코드·문자·식품 후보]
    I --> J
    J --> K{외부 보완이 필요한가}
    K -- 아니오 --> L[인메모리 완료 결과]
    K -- 필요하지만 보완 불가 --> L
    K -- 허용 --> M[외부 API 1차 보완]
    M --> N[외부 응답 재검증]
    N --> L
    X --> L
    L --> O[사용자 확인 후 백엔드가 MySQL 재고 저장]
```

한 작업 안에서는 단계가 순서대로 실행됩니다. 이전 설계처럼 서로 다른 모델 단계가 각자 큐를 소비하며 파이프라인 병렬 실행된다고 가정하지 않습니다. 여러 요청의 동시 추론 여부는 전용 실행기의 실제 병렬도에 달려 있으며 아직 확정되지 않았습니다.

## 3. 단계별 책임

| 단계 | 입력 | 출력·검증 |
| --- | --- | --- |
| 접수 | 검증된 S3 객체 키·해시, 요청 ID | 인메모리 작업 생성, `QUEUED` |
| 입력 판별 | 이미지 참조 | `RECEIPT`, `PRODUCT`, `OTHER`, 화질 사유 |
| 영수증 분석 | OCR 문자와 좌표 | 민감정보를 제거한 상품행 후보 |
| 보조 자료 보강 | 상품행·바코드 | 승인된 별칭·비식품·카테고리 근거. 저장 위치와 물리 스키마는 미정 |
| Gemma 보완 | 미확정 원문 행 | 허용된 행 ID만 선택. 새 상품명 생성 금지 |
| 실물 분석 | 제품 이미지 | 바코드·포장 문자·식품 후보 |
| 공통 검증 | 자체 분석 후보 | ERD 카테고리, `COUNT/WEIGHT`, 날짜, 출처와 상태 |
| 외부 보완 | 자체 결과가 부족한 승인 요청 | 응답 원문·출처·필수값 재검증 |
| 완료 | 검증 결과 | 인메모리 `COMPLETED` 또는 `FAILED` 결과 |

어떤 AI 상태도 사용자 확인 전에 백엔드 MySQL의 `ingredients`에 저장하지 않습니다. `expiration.date`가 비어 있는 분석 후보도 반환할 수 있지만, 백엔드는 `expiration_date NOT NULL` 조건 때문에 사용자가 날짜를 정하기 전에는 재고를 생성하지 않습니다.

## 4. 인메모리 작업 계약

작업 객체는 최소한 `analysisId`, `requestId`, `schemaVersion`, `pipelineVersion`, 현재 `stage`, 상태, 생성 시각, 이미지 참조와 단계 결과를 가집니다. 전체 OCR 원문과 이미지 바이트를 일반 로그나 큐 항목에 복제하지 않습니다.

동일 프로세스 안에서는 `requestId`와 요청 내용 해시로 중복 접수를 막습니다. 소비자 하나가 작업을 한 번 꺼내 전체 단계를 실행하므로 메시지 가시성 시간, lease, 단계별 claim, 실패 대기열은 없습니다. 제한된 모델 재시도와 외부 API 재시도는 현재 작업의 함수 호출 안에서만 수행합니다.

프로세스가 종료되면 작업과 결과는 복구되지 않습니다. 재시작 후 같은 `analysisId`를 조회하면 `ANALYSIS_NOT_FOUND`가 될 수 있습니다. 정상 종료에서도 정해진 유예시간 안에 끝나지 않은 작업은 유실될 수 있으며, 유예시간은 실측 후 확정합니다.

## 5. 실행 의사코드

아래 코드는 책임을 설명하는 의사코드이며 실행 완료를 주장하지 않습니다.

```python
analysis_queue = asyncio.Queue()
analysis_store = InMemoryAnalysisStore()

async def create_analysis(request):
    task = analysis_store.create_or_get(request)
    if task.is_new:
        await analysis_queue.put(task.analysis_id)
    return task.accepted_response()

async def consume_analyses(pipeline, executor):
    while True:
        analysis_id = await analysis_queue.get()
        try:
            analysis_store.mark_processing(analysis_id)
            result = await pipeline.run(analysis_id, executor)
            analysis_store.complete(analysis_id, result)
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

`executor`가 실제로 스레드·프로세스 중 무엇을 사용하는지는 모델 라이브러리 검증 뒤 정합니다. `asyncio.Queue`를 별도 프로세스가 직접 공유한다고 표현하지 않습니다.

## 6. 레시피 검색·저장·동기화 흐름

```mermaid
flowchart TD
    A[백엔드 MySQL 재료 조회] --> B[추천 API에 재고 스냅샷 전달]
    B --> C[AI가 승인된 출처에서 레시피 검색]
    C --> D[출처·형식·중복 검증]
    D --> E[(AI PostgreSQL 레시피 원본)]
    E --> F[추천 순위와 레시피 스냅샷 반환]
    E --> G[변경 레시피 동기화 API]
    G --> H[백엔드 주기 작업]
    H --> I[(백엔드 MySQL 레시피 사본)]
```

재료 데이터 흐름은 백엔드에서 AI로만 향합니다. AI는 전달받은 재고를 검색 입력으로 사용하며 백엔드 재료를 수정하지 않습니다. 레시피 데이터 흐름은 AI PostgreSQL에서 백엔드 MySQL로만 향합니다. 백엔드는 동기화된 레시피 사본을 임의 편집하지 않습니다.

AI PostgreSQL과 백엔드 MySQL의 대리키는 공유하지 않습니다. 레시피는 `source + sourceRecipeId`로 식별하고 `sourceRevision`으로 같은 버전인지 확인합니다. 추천 직후 아직 MySQL에 동기화되지 않은 레시피가 있을 수 있으므로 추천 응답은 백엔드 `recipeId`가 아니라 안정 원천 식별자와 표시용 스냅샷을 반환합니다.

백엔드가 동기화 API를 커서로 읽고 자기 MySQL에 트랜잭션으로 반영합니다. AI가 백엔드 DB에 직접 쓰지 않습니다. 같은 페이지 재처리는 멱등해야 하며 원천 삭제는 물리 삭제 대신 `INACTIVE`로 전달합니다. 외부 검색 공급자, 검색 주기, 동기화 주기, AI PostgreSQL 물리 스키마는 아직 미정입니다.

## 7. 검증 계획

| 위험 | 확인할 증거 |
| --- | --- |
| CPU 추론이 API를 멈춤 | 처리 중에도 상태·준비 API가 응답하는지 |
| 메모리 큐 과부하 | 동시·지속 유입에서 큐 길이와 메모리 상한 |
| 재시작 작업 유실 | 이전 ID가 404가 되고 백엔드가 재시도·직접 입력을 제공하는지 |
| 혼합 영수증 조기 완료 | 사전 확정·미확정 행을 모두 결합한 뒤 완료하는지 |
| 외부 API 중복 과금 | 한 작업 내부 재시도 한도와 비용 기록 |
| 재료 원본 오염 | AI 계정에 백엔드 MySQL 쓰기 권한이 없는지 |
| 추천 직후 미동기화 | 원천 식별자와 스냅샷만으로 결과 화면이 동작하는지 |
| 동기화 부분 반영 | 부모·재료·단계가 한 트랜잭션으로 반영되는지 |
| 동기화 중복 | 같은 cursor 페이지를 반복해도 중복 행이 없는지 |
| 레시피 이용조건 위반 | 공급자별 저장·재배포 허용 범위를 승인 전에 확인하는지 |

별도 평가와 실제 EC2 부하 측정은 추후에 구현 단계에 진행합니다.