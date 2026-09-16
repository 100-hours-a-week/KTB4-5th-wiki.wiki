# **배경 (Background)**

이 문서의 설계 범위는 사용자가 현재 냉장고의 재료를 탐색하는 재고 목록 페이지와, 선택한 재료의 정보를 확인하고 수정·만료 처리·삭제하는 재고 상세 페이지입니다. 사용자가 목록에서 원하는 재료를 찾고 상세로 이동한 뒤 다시 목록으로 돌아오기까지의 흐름을 끊김 없이 제공하는 것이 두 페이지의 공통 목적입니다.

재고 목록 페이지에서는 검색·필터·정렬과 무한 스크롤을 통해 필요한 재료를 찾을 수 있어야 하며, 상세 페이지에서 돌아왔을 때 기존 조회 조건이 유지되어야 합니다. 재고 상세 페이지에서는 수량·단위·유통기한 등 현재 정보를 정확히 보여주고, 변경 작업의 진행 상태와 성공·실패 결과를 사용자에게 명확히 전달해야 합니다.

공유 냉장고에서는 같은 재고가 다른 참여자에 의해 변경될 수 있고, 유통기한 상태와 D-day도 서버 기준 시각에 따라 달라집니다. 따라서 두 페이지는 서버 데이터를 기준으로 현재 냉장고와 재료별 조회 범위를 분리하고, 재고 변경 후 목록과 상세 데이터를 다시 동기화해야 합니다. 이 문서에서는 이를 구현하기 위한 두 페이지의 컴포넌트 책임, 상태 소유 위치, API 호출 시점, 캐시 갱신, 로딩·빈 상태·오류 흐름을 정의하며, 홈·알림·추천·마이페이지 등 다른 도메인의 화면 설계는 범위에 포함하지 않습니다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 재고 등록 흐름: REG-001~007의 영수증·실물 사진 OCR, 직접 입력, 중복 재료 합산, 100종 한도, 부분 성공 처리
- 다른 도메인: MAIN-001 홈의 재고·만료 요약, NOTI-001/002 알림 목록·설정, REC-001/002 AI 요리 추천·요리 상세·재료 차감, MY-001~004 마이페이지
- 공유 냉장고 관리: SHARE-001~003의 참여자 관리, 초대 코드 생성·입력, 공유 인원 및 권한 정책. 재고 목록·상세에서는 공통 영역에서 결정된 현재 냉장고 ID를 입력값으로 사용합니다.
- 백엔드 내부 구현: DB 구조, 유통기한·D-day 계산, 알림 생성, 추천 알고리즘, 공유 참여자의 동시 변경 제어 방식. 프론트엔드에서는 확정된 API 계약과 오류 응답을 기준으로 화면 상태만 처리합니다.
- 다른 도메인의 상태 관리 방식: 재고 변경이 다른 화면에 미치는 전체 동기화 정책과 각 화면의 UI 갱신 방식은 해당 도메인 테크스펙에서 다룹니다.

<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2>🔥 1. 범위</h2>
<p>사용자는 냉장고 탭에서 현재 냉장고의 재고를 검색·필터·정렬하고, 재료 상세를 확인한 뒤 수정하거나 만료 수량을 처리합니다. 만료된 재료가 여러 개라면 목록에서 한 번에 정리할 수 있습니다.</p>
<p>주요 흐름은 <code>목록 → 상세 → 수정 또는 만료 처리 → 관련 쿼리 무효화 → 서버 재조회</code>입니다. 목록의 검색·필터·정렬 조건은 URL에 남기므로 상세에서 뒤로 돌아와도 같은 목록을 복원합니다.</p>
<h2>🔥 2. 상태 관리 전략</h2>
<blockquote>
<p>상태마다 다음 순서로 소유자를 결정했습니다.</p>
</blockquote>
<ol>
<li><strong>서버가 정답인가?</strong> → TanStack Query</li>
<li><strong>뒤로가기·새로고침으로 복원해야 하는가?</strong> → URL</li>
<li><strong>현재 작성 중인 입력값과 필드 오류인가?</strong> → React Hook Form + Zod</li>
<li><strong>한 화면에서만 잠깐 필요한가?</strong> → 로컬 상태</li>
<li><strong>여러 등록 페이지를 이동하면서 유지해야 하는 미완료 데이터인가?</strong> → Zustand</li>
</ol>

| 관심사 | 소유 위치 | 핵심 상태 |
| --- | --- | --- |
| 서버 상태 데이터 | TanStack Query Key | 서버 원본 데이터를 조회·재조회·무효화합니다.<br>재고 목록·상세·mutation 결과를 관리하며 refrigeratorId를 Query Key에 포함합니다. |
| 목록 조건 조회/복원 | Query Key + URL search params | filter, sort, category, keyword를 URL에 두고 상세에서 돌아올 때 복원합니다.<br>Query Key는 해당 조건으로 조회한 서버 응답 캐시를 식별합니다. |
| 폼 입력 및 검증 | React Hook Form + Zod | RHF는 재고 수정(STOCK-003) 입력값을 관리하고, Zod는 형식 검증과 타입 좁히기를 담당합니다. |
| 일시적 UI | 로컬 state, props | 검색창 draft, 시트 내 상태, 체크 선택, 수량 등 화면 내 일시 상태를 관리합니다. |
| 현재 냉장고 ID | CurrentFridgeContext | 공통 도메인의 단일 선택 결과를 사용합니다. |



<blockquote>
<p>Zustand에는 재고 목록이나 상세 응답을 복제하지 않습니다. 전역화가 필요한 재고 전용 클라이언트 상태가 생기기 전에는 로컬 상태와 URL만 사용합니다.</p>
</blockquote>

## 🔥 3. 주요 페이지/컴포넌트 구조 및 설계

<h3><strong>☄️ 3-1. 주요 페이지</strong></h3>
<p>사용자는 냉장고 탭에서 현재 냉장고의 재고를 검색·필터·정렬하고, 재료 상세를 확인한 뒤 수정하거나 만료 수량을 처리한다. 만료된 재료가 여러 개라면 목록에서 한 번에 정리할 수 있다.</p>

페이지 | 보이는 화면 | 책임 | URL
-- | -- | -- | --
IngredientListPage | 재고 목록: STOCK-001 계열 | 검색, 보관/상태 필터, 카테고리 필터, 정렬, 상세 진입 | /refrigerator
IngredientDetailPage | 재고 상세: STOCK-002 계열 | 정보 확인, 수정/만료 처리, 레시피 진입 | /refrigerator/ingredients/[id]
IngredientEditPage | 재고 수정: STOCK-003 | 카테고리, 이름, 보관 방법, 수량/단위, 무게, 유통기한 수정 | /refrigerator/ingredients/[id]/edit

</li>
</ol>

<h3><strong>☄️ 3-3.</strong> <code>IngredientListPage</code> - <strong>주요 컴포넌트</strong></h3>

구분 | 컴포넌트 | 하위 컴포넌트·구성 | 역할
--- | --- | --- | ---
영역 | Header | - | 화면 제목 표시 및 알림 기능
공통 영역 | IngredientControlsContainer | SearchBar<br>FilterSection | 검색 및 각종 필터
입력 | SearchBar | - | 재료 이름 검색
필터 | FilterChip | IngredientStoreFilter | 냉장·냉동 보관 방식 필터
필터 | FilterChip | ExprDateFilter | 만료·임박·여유 유통기한 상태 필터
필터 | FilterChip | CategoryFilter | 채소·육류·유제품 등 카테고리 필터
정보 | IngredientsNum | - | 전체 재고 및 잔여 재고 개수 표시
정렬 | SortFilter | - | 유통기한순 등 목록 정렬 기준 선택
목록 영역 | IngredientListContainer | IngredientCardList | 카드 목록
목록 | IngredientCardList | IngredientCard | 무한 스크롤
목록 항목 | IngredientCard | IngredientSummary<br>ExprDateChip<br>DueDate | 재료 카드 정보 표시
목록 항목 내 정보 | IngredientSummary | - | 재료명, 보관 방식, 수량 표시
목록 항목 내 정보 | ExprDateChip | - | 만료·임박·여유 상태 표시
목록 항목 내 정보 | DueDate | - | D-day 또는 지난 날짜 표시
폴백 영역 | IngredientListState | IngredientSkeleton<br>IngredientEmpty<br>IngredientError | 로딩·빈값·오류 폴백 표시
로딩 | LoadingList | IngredientCard[] | 목록 로딩
내비게이션 | BottomNavigation | - | 홈·냉장고·등록·추천·MY 화면 이동
바텀시트 | IngredientDisposeBottomSheet | FooterButton<br>IngredientDisposeConfirmModal | 만료 일괄 처리 시트
바텀시트 버튼 | FooterButton | - | 바텀시트 내 공용 버튼 영역
모달 | IngredientDisposeConfirmModal | - | 만료 처리 후 되돌릴 수 없는 안내 모달



#### **1. 검색 기능 → `SearchBar` & 개수 → `IngredientsNum` & 필터 기능 → `FilterSection` & 무한 스크롤 → `IngredientCardList`**

| 값 | 타입 | 초기값 | 상태 소유권<br>(원본 위치) | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| refrigeratorId | string | URL path | URL path | 페이지 진입 시 | 냉장고 변경·회원 탈퇴 | Query Key 변경 및 재료 재조회 | URL path 값 |
| filter | `IngredientFilter` | null(전체) | URL | 페이지 진입 시 URL 파싱 | 필터 변경 | 리렌더·Query Key 변경·재조회 | Query |
| category | `IngredientCategory` | null(전체) | URL | 페이지 진입 시 URL 파싱 | 카테고리 변경 | 리렌더·Query Key 변경·재조회 | Query |
| sort | `IngredientSort` | 유통기한순 | URL | 페이지 진입 시 URL 파싱 | 정렬 변경 | 리렌더·Query Key 변경·재조회 | Query |
| keyword | string | `` | URL | 페이지 진입 시 URL 파싱 | 키워드 검색 | 리렌더·Query Key 변경·재조회 | Query |
| cursor | string | null | Infinite Query 응답 | 페이지 진입·스크롤 시 | 다음 페이지 응답 | 목록 하단 로더 갱신 | Query |
| size | number | 10 | 상수 | 모듈 로드 시 | 런타임 변경 없음 | 요청 크기에 반영 | Query |

| 값 | 타입 | 초기값 | 상태 소유권 | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| isPending | boolean | 데이터 없으면 true | Query Observer | 최초 페이지 진입 | 첫 데이터 확보 | 스켈레톤 표시 | X |
| isLoading | boolean | false | Query Observer | 데이터가 비어 있는 추가 로딩 | 데이터 변경 | 빈 화면 → 스켈레톤 → 데이터 | X |
| isFetching | boolean | false | Query Observer | 목록 추가 조회 | 요청 시작·완료 | 데이터 위 갱신 상태 표시 | X |
| isError | boolean | false | Query Observer | 권한·로그인·서버·네트워크 오류 | 요청 실패 | 오류 UI 표시 | X |


[참고 자료: 뒤로 가기 및 스크롤 위치 기억](https://oliveyoung.tech/2023-10-04/useInfiniteQuery-scroll/)

#### **1-1. 필터, 카테고리, 정렬 변경 시**

- 시나리오 정리
    - 사용자가 초기 진입 시
        
        ```
        1. 재고 목록 조회 진입 /.../ingredients?...sort={sort-type}&category={category}&filter={filter}
        2. URL에서 필터값 파싱
        3. URL 값이 포함된 Query Key 생성
        4. 해당 조건으로 냉장고 목록 조회 API 요청 params 생성
        5. 서버에 조건 전달하면서, 재고 목록 렌더링
        ```
        
    - 사용자가 필터를 변경 시
        
        ```
        1. 필터 변경
        2. URL 변경
        3. URL에서 필터값 파싱
        4. URL 값이 포함된 Query Key 변경
        5. 캐시 확인 or 해당 조건으로 냉장고 목록 조회 API 재요청 params 생성
        6. 서버에 조건 전달하면서, 재고 목록 렌더링
        ```
        
    - 사용자가 목록을 내리며 스크롤할 시
        
        ```
        1. 스크롤을 내린다.
        2. 냉장고 목록 조회 API 재요청 params 생성
        ```
        
    
- **필터, 정렬, 카테고리에 대한 타입 지정 방식**
    - API 호출 없음, prefetch 없음, 로딩 상태 없음, 모듈 import 즉시 사용해주면 된다. 그리고 상위 컴포넌트로 전달 시 props로 전달해주면 된다.
    
    ```tsx
    export type IngredientListQuery = {
      sort: IngredientSort;
      category: IngredientCategory | null;
      filter: IngredientFilter | null;
      keyword: string;
    };
    ```
    
    ```tsx
    // 1. IngredientSort
    export const INGREDIENT_SORTS = [
      "EXPIRATION_ASC",
      "CREATED_DESC",
      "NAME_ASC",
    ] as const;
    
    export type IngredientSort =
      (typeof INGREDIENT_SORTS)[number];
    ```
    
    ```tsx
    // 2. IngredientCategory
    export const INGREDIENT_CATEGORIES = [
      "VEGETABLES",
      "FRUITS",
      "MEAT",
      "SEAFOOD",
      "DAIRY",
      "TOFU_BEANS",
      "GRAINS_NOODLES",
      "PROCESSED_FOODS",
      "SEASONINGS",
      "BEVERAGES",
      "OTHER",
    ] as const;
    
    export type StockCategory =
      (typeof INGREDIENT_CATEGORIES)[number];
    ```
    
    ```tsx
    // 3. IngredientFilter
    export type IngredientFilter =
      | IngredientStore
      | IngredientStatus;
      
    export const INGREDIENT_STORE_TYPES = [
      "REFRIGERATED",
      "FROZEN",
    ] as const;
    
    export type IngredientStore =
      (typeof INGREDIENT_STORE_TYPES)[number];
      
    export const INGREDIENT_STATUS = [
      "EXPIRING",
      "EXPIRED",
      "NORMAL"
    ] as const;
    
    export type IngredientStatus =
      (typeof INGREDIENT_STATUS)[number];
    ```
    
    UI에서 표시할 때는 
    
    ```tsx
    export const INGREDIENT_STORAGE_TYPE_LABELS = {
      REFRIGERATED: "냉장",
      FROZEN: "냉동",
    } satisfies Record<StorageType, string>;
    
    export const INGREDIENT_STATUS_LABELS = {
      EXPIRING: "임박",
      EXPIRED: "만료",
      NORMAL: "여유"
    } satisfies Record<StockStatus, string>;
    
    // 정렬과 카테고리도 같은 방식으로 정의합니다.
    ```
    
- **컴포넌트 생명주기**
    
    > `IngredientListPage`에서 Server Component는 URL과 냉장고 문맥을 확인하고 재고 목록의 첫 페이지를 prefetch합니다. SSR을 통해 재고가 포함된 HTML을 먼저 전달하여 초기 클라이언트 요청 워터폴을 줄입니다.
    > 
    > 
    > Client Component는 사용자 이벤트로 URL을 변경하고, 동일한 Query Key의 hydrated cache를 구독합니다. → 새로운 Query Key 캐시를 확인하거나 API 호출을 담당합니다.
    > 
    > 1. 캐시된 데이터를 가져올 때는 staleTime을 따져 fresh한지 안한지 판단하고, stale 상태인 데이터들을 refetch해옵니다. 
    > 2. API 호출로 데이터를 가져올 때는 Client Component에서 같은 Query Key로 hydrated cache 구독해줍니다. Query가 없을 시 새롭게 데이터를 fetch해 가져옵니다. 
    > 
    > 따라서 Client Component의 `useInfiniteQuery`는 동일한 Query Key의 데이터를 즉시 사용하면서 이후 캐싱, 재조회, 무효화와 무한스크롤을 이어서 CSR 방식으로 관리해줍니다. 
    > 
    
    ```
    IngredientListPage                             - Server Component
    ├─ searchParams 파싱·정규화                       // 키워드, 카테고리, 필터, 정렬
    ├─ 정규화된 조건으로 첫 페이지 prefetchInfiniteQuery  // SSR: 현재 URL 조건으로 조회한 재고 목록의 첫 페이지 데이터
    │
    ├─ IngredientControlsContainer                 - Client Business Component
    │  ├─ SearchBar                                // 검색어 → URL 변경
    │  └─ FilterSection                            // 필터·정렬 → URL 변경
    │
    └─ HydrationBoundary                           // 재고 Query 캐시 전달 범위
       └─ IngredientListContainer                  - Client Business Component
          ├─ IngredientListState                   // 로딩·빈 결과·오류
          └─ IngredientCardList                    // UI Component List
             └─ IngredientCard
    ```
    
    - IngredientControlsContainer 에서 필터 변경 이벤트를 URL 변경으로 연결해줍니다.
    - IngredientListContainer에서 useInfiniteQuery로 같은 Query Key의 hydrated cache 구독합니다. 그리고 다음 cursor 페이지를 fetch해 IngredientCardList에서 재료 데이터들을 이어서 보여줍니다.
- **의존성 배열**
    
    > 
    > 
    > 
    > Client Component에서 값이 변경되었는지 감지해주기 위해서 Hook으로 확인해줘야 합니다. 내부에서 읽어야하는 값들 중 변경 시 외부 시스템과 다시 동기화해줘야하는 작업이 필요한 값들을 관리해줘야합니다.
    > 
    > - props
    > - state
    > - 컴포넌트 내부에서 선언한 변수
    > - 컴포넌트 내부에서 선언한 함수
    > 
    > 그래서 실행 시점은 브라우저에서 React Hydration이 끝나 컴포넌트가 커밋된 뒤 입니다. 
    > 
    
    냉장고 관리 페이지에서는 URL 조건과 TanStack Query 응답으로부터 계산할 수 있는 값을 별도 state와 Effect로 동기화하지 않습니다. 
    
    재고 목록은 서버가 검색·필터·정렬한 결과를 반환하며, `IngredientListContainer`는 Query의 data.pages를 렌더링 중 하나의 배열로 변환해 `IngredientCardList`에 전달합니다. 
    
    즉, 필터링된 목록을 보여줄 때, 목록이 변경될 때마다 state를 업데이트하는 effect를 작성하게 된다면, 전체 렌더링이 상태가 업데이트될 때마다 불필요한 부분까지 진행될 수 있습니다. 이는 비효율적으로 불필요한 렌더링을 없애기 위해서 상위 컴포넌트에서 필터링된 목록을 내려주는 방식으로 진행할 예정입니다. 
    
    검색·필터·정렬·상세 이동처럼 특정 사용자 조작으로 발생하는 동작은 이벤트 핸들러에서 처리합니다. 의존성 배열에서는 이벤트 핸들러가 URL을 변경했을 때, 새로운 Query Key가 만들어지고, TanStack Query가 캐시 사용 또는 API 호출을 결정하는 일을 모르기 때문입니다.
    
    useEffect는 냉장고 관리 페이지 내 IntersectionObserver라는 React 외부 시스템과 동기화할 때만 사용합니다. Effect의 의존성 배열에는 Effect 내부에서 읽는 모든 반응형 값을 포함하고, cleanup 함수에서 Observer·timer 등의 외부 구독을 해제합니다.
    
    ```
    IngredientListPage                                
    │
    ....
    │
    └─ HydrationBoundary                                // 재고 Query 캐시 전달 범위
       └─ IngredientListContainer                       - Client Business Component
          ├─ useInfiniteQuery
          │  └─ Query Key 데이터 의존성
          │     ['ingredients', fridgeId, normalizedParams]
          ├─ 무한스크롤 다음 페이지 호출
          │  └─ useEffect 의존성 배열
    ```

<h4><strong>1-2. 검색할 시</strong></h4>
<ul>
<li>
<p><strong>백엔드 논의 사항: 구체적인</strong> 검색 정책이 정해져야한다.</p>
<ol>
<li>
<p><strong>Enter 또는 검색 버튼으로 검색할 시</strong> URL keyword 변경 → Query Key 변경 → 캐시 확인 또는 재고 API 호출</p>
</li>
<li>
<p><strong>입력 후 잠시 멈췄을 때 검색할 시</strong></p>
<p>keyword를 임시로 저장해두는 변수로는 로컬에서 즉시 바뀌고, debounce 처리 후 일정 시간이 지나면 URL의 keyword를 변경합니다.</p>
</li>
</ol>
</li>
<li>
<p><strong>컴포넌트 구조 및 생명주기</strong></p>
<pre><code>IngredientListPage                        
├─ IngredientControlsContainer            - Client Business Component
│  ├─ SearchBar                           
│  ├─ FilterSection                                         
│  └─ SortFilter                          
└─ HydrationBoundary                           // 재고 Query 캐시 전달 범위
   └─ IngredientListContainer                  - Client Business Component
      ├─ IngredientListState                   // 로딩·빈 결과·오류
      └─ IngredientCardList                    // UI Component List
         └─ IngredientCard
</code></pre>
</li>
<li>
<p><strong>의존성 배열</strong></p>
<blockquote>
<p>검색어 debounce는 <code>keywordDraft</code>를 URL의 <code>appliedKeyword</code>로 바로 반영하지 않고, 일정 시간 지연한 뒤 <code>onSearch</code>를 호출하는 timer 동기화 작업입니다.</p>
<p>API 재호출은 Effect가 아니라 URL 변경에 따른 Query Key 변경으로 처리합니다.</p>
</blockquote>
<ul>
<li><code>keywordDraft</code>: 사용자가 입력할 때마다 바뀌므로 debounce timer를 다시 시작하기 위해 포함합니다.</li>
<li><code>appliedKeyword</code>: URL에 이미 적용된 검색어와 비교하고 뒤로가기·앞으로가기 복원값을 반영하기 위해 포함합니다.</li>
<li><code>onSearch</code>: Effect 내부에서 호출하는 props 함수이므로 포함합니다. 부모에서 함수 참조가 계속 바뀌면 timer가 재등록되므로 <code>useCallback</code> 등으로 안정화합니다.</li>
<li><code>setKeywordDraft</code>: React가 안정적인 참조를 보장하는 state setter이므로 제외합니다.</li>
<li>Enter·검색 버튼 정책을 선택하면 debounce Effect는 필요하지 않으며 제출 이벤트 핸들러에서 <code>onSearch</code>를 바로 호출합니다.</li>
<li>검색어 변경을 감지해 수동으로 <code>refetch</code>하는 Effect는 작성하지 않습니다.</li>
<li><code>appliedKeyword</code>가 Query Key에 포함되므로 TanStack Query가 다른 캐시를 조회하거나 API 호출 여부를 결정합니다.</li>
</ul>
</li>
</ul>
<h4><strong>2. 만료 처리 → <code>IngredientDisposeBottomSheet</code></strong></h4>

값 | 타입 | 초기값 | 상태 소유권(원본 위치) | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달
--- | --- | --- | --- | --- | --- | --- | ---
filter | `IngredientFilter` | EXPIRED | URL | 페이지 진입 시 URL 파싱 | 필터 변경 | 목록 리렌더·Query Key 변경·만료 재료 재조회 | 재고 조회 Query: `filter=EXPIRED`
refrigeratorId | string | 현재 선택 냉장고 ID | CurrentFridgeContext | 페이지 진입 시 | 개인·공유 냉장고 전환 | Query Key 변경·시트 닫기·선택값 초기화·재조회 | DELETE Path: `{refrigerator_id}`
expiredIngredients | number | 재고 목록 조회 결과 | 서버·TanStack Query 캐시 | 만료 필터 조회 응답 시 | 재고 추가·수정·삭제·재조회 | 시트 목록 및 선택 가능 항목 갱신 | 조회 API 응답값
isDisposeSheetOpen | boolean | false | IngredientListContainer 로컬 상태 | 페이지 마운트 시 | 일괄 정리 클릭·취소·성공 | 시트 표시·숨김 및 선택값 초기화 | X
selectedIngredientIds | string[] | [] | IngredientDisposeBottomSheet 로컬 상태 | 시트가 열릴 때 | 개별·전체 선택 | 선택 UI·처리 개수·버튼 활성 상태 갱신 | 선택 처리 API 계약 확정 시 Body
selectedCount | number | 0 | `selectedIngredientIds.length` 파생값 | 렌더링 시 | 선택 목록 변경 | FooterButton 문구 변경 | X
isAllSelected | boolean | false | 만료 목록과 선택 목록 비교 파생값 | 렌더링 시 | 개별·전체 선택 | 전체 선택 체크 상태 변경 | X
isProcessDisabled | boolean | true | `selectedCount === 0 OR isPending` 파생값 | 렌더링 시 | 선택값·mutation 상태 변경 | 버튼 활성화·비활성화 및 중복 요청 방지 | X
isConfirmModalOpen | boolean | false | IngredientDisposeBottomSheet 로컬 상태 | 시트 마운트 시 | 처리·취소·최종 확인 | 확인 모달 표시·숨김 | X
isPending | boolean | false | 만료 처리 useMutation 상태 | 최종 확인 클릭 시 | DELETE 요청 시작·종료 | 버튼 비활성화·로딩·중복 호출 방지 | X
mutationError | ApiError | null | 만료 처리 useMutation 상태 | API 실패 시 | 재시도·다음 요청 시작 | 오류 메시지·토스트 표시, 시트와 선택값 유지 | X



<ul>
<li>
<p><strong>컴포넌트 생명주기</strong></p>
<blockquote>
<p>시트의 열림·선택·확인 상태와 DELETE 요청은 사용자 이벤트 이후에만 필요하므로 Client Business Component가 담당합니다.</p>
</blockquote>
<pre><code>IngredientListPage 
├─ searchParams 파싱·정규화                            // filter=EXPIRED 등 목록 조건
├─ 현재 refrigeratorId 결정
├─ prefetchInfiniteQuery → dehydrate               
│                      
├─ IngredientControlsContainer                      - Client Business Component
│  ├─ SearchBar                           
│  ├─ FilterSection                                         
│  └─ SortFilter  
│                        
└─ HydrationBoundary                                // 재고 Query 캐시 전달 범위
   └─  components/
         ├─ IngredientListContainer                 - Client Business Component
         └─ IngredientDisposeBottomSheet            - Client Business Component, 열릴 때 조건부 마운트
					 │    - expiredIngredients
					 │    - selectedIngredientIds
					 │    - selectedCount
					 │    - isAllSelected
					 │    - isProcessDisabled
					 │    - isPending
	         ├─ FooterButton                          - Client UI Component
					 │    - selectedCount
					 │    - disabled
					 │    - isPending
					 │    - onCancel
					 │    - onProcess
	         └─ IngredientDisposeConfirmModal         - Client UI Component, 확인 단계에서 조건부 렌더
		            - open
						    - selectedCount
						    - isPending
						    - onCancel
						    - onConfirm
</code></pre>
<ul>
<li><code>IngredientDisposeBottomSheet</code>: 시트가 열릴 때만 마운트합니다. selectedIngredientIds, isConfirmModalOpen, 만료 처리 mutation을 소유합니다.</li>
<li><code>FooterButton</code>, <code>IngredientDisposeConfirmModal</code>: 값을 직접 소유하지 않고 props와 이벤트 콜백만 받습니다. 따라서 비즈니스 규칙과 API 호출을 공용 UI에 넣지 않습니다.</li>
</ul>
</li>
<li>
<p><strong>의존성 및 동기화</strong></p>
<blockquote>
<p>만료 처리를 하게되면, 목록 데이터와 캐시에 영향을 줍니다. 또한, 공유 냉장고를 이용할 시 동시 변경 또한 고려해줘야하기 때문에 서버 성공 후 Query를 무효화하고 재조회하는 방식이 적합합니다.</p>
</blockquote>
<ul>
<li>재고 조회 조건인 refrigeratorId, filter, category, sort, keyword를 Query Key에 포함합니다. 조건이 바뀌면 TanStack Query가 캐시를 확인하거나 API를 다시 호출합니다.</li>
<li>시트의 selectedIngredientIds는 화면을 벗어나면 유지할 필요가 없으므로 체크된 재료 ID는 <code>IngredientDisposeBottomSheet</code>의 로컬 상태로 관리합니다.</li>
<li>selectedCount, isAllSelected, isProcessDisabled는 선택값으로 계산하여 상태 중복과 불일치를 방지합니다.</li>
<li>재고 추가·삭제·만료 처리에는 <code>useMutation</code>을 사용합니다. 성공하면 현재 냉장고의 재고 목록·개수·홈 및 마이페이지 요약 Query를 무효화하여 최신 데이터를 다시 조회합니다.</li>
<li>공유 냉장고에서 목록이 변경될 수 있으므로, 버튼 개수와 API 요청에는 현재 만료 목록에도 존재하는 선택 ID만 사용합니다. 최종 데이터 검증은 백엔드가 담당합니다.</li>
</ul>
</li>
</ul>

<h3><strong>☄️ 3-4.</strong> <code>IngredientDetailPage</code>  - <strong>주요 컴포넌트</strong></h3>

구분 | 컴포넌트 | 하위 컴포넌트 | 역할
--- | --- | --- | ---
상단 영역 | SubHeader | - | 브라우저 뒤로가기와 화면 제목 표시
비즈니스 영역 | IngredientDetailContainer | IngredientDetailState<br>IngredientDisposeBottomSheet<br>IngredientDisposeConfirmModal<br>IngredientDeleteConfirmModal | Client Business Component
상태 분기 | IngredientDetailState | IngredientSkeleton<br>IngredientEmpty<br>IngredientError<br>IngredientDetailContent | 로딩·빈값·오류 폴백 표시
상세 콘텐츠 | IngredientDetailContent | DueDateCard<br>IngredientInfoList<br>DueDateInfo<br>RecommendCard<br>FooterButton | Query 응답으로 상세 성공 상태 구성
유통기한 정보 | DueDateCard | DueDate<br>Badge | 남은 유통기한과 상태 강조
재고 정보 목록 | IngredientInfoList | IngredientInfoItem | 재료명·카테고리·수량/무게·보관 방법·등록일 목록
재고 정보 항목 | IngredientInfoItem | QuantityInfo<br>WeightInfo<br>Badge | 재료 정보 표시
목록 항목 내 정보 | DueDate | - | D-day 또는 지난 날짜 표시
상태 표시 | Badge | - | 만료 상태 또는 냉장·냉동 보관 방식 표시
조건부 정보 | QuantityInfo | - | `measureType === COUNT`일 때 수량 표시
조건부 정보 | WeightInfo | - | `measureType === WEIGHT`일 때 무게와 단위 표시
안내 | DueDateInfo | - | 서버 상태에 따른 안내 문구 표시
추천 | RecommendCard | - | 재료 기준 요리 추천 화면 진입
만료 처리 | IngredientDisposeBottomSheet | FooterButton | 만료 수량 입력·검증·최종 확인 단계 진입
만료 확인 | IngredientDisposeConfirmModal | FooterButton | 되돌릴 수 없는 처리 확인
삭제 확인 | IngredientDeleteConfirmModal | FooterButton | 삭제 확인
액션 | FooterButton | - | 수정·만료 처리·취소·확인 액션 표시



<blockquote>
<p><code>IngredientListState</code>, <code>IngredientListSkeleton</code>, <code>IngredientEmpty</code>, <code>IngredientListError</code>는 목록 페이지용 이름이므로 상세 페이지에서는 <code>IngredientDetailState</code>, <code>IngredientDetailSkeleton</code>, <code>IngredientNotFound</code>, <code>IngredientDetailError</code>로 분리합니다.</p>
</blockquote>
<blockquote>
<p><code>ActionChip</code>은 카테고리를 선택하는 수정 화면용 컴포넌트입니다. 상세 화면은 읽기 전용이므로 이 표에서는 제외하고 <code>IngredientEditPage</code>의 <code>CategoryForm</code> 아래에 둡니다.</p>
</blockquote>

<h4>📊 연결 필요한 API</h4>


기능 | 메소드 | URL | 설명
--- | --- | --- | ---
재고 상세 조회 | GET | `/api/ingredients/{ingredient-id}` | Path의 `ingredient-id`만 사용<br>refrigeratorId Query parameter 없음<br>필수 응답값: name, category, storageType, measureType, expirationDate, weightUnit<br>`measureType === WEIGHT`이면 weightValue는 double<br>`measureType === COUNT`이면 quantity는 int
재고 만료 처리 | PATCH | `/api/ingredients/{ingredient-id}` | 만료된 재료 단건 처리



| 값 | 타입 | 초기값 | 상태 소유권<br>(원본 위치) | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ingredientId | string | URL path의 재료 ID | URL path<br>Query Key 및 상세·수정·만료·삭제 API 소비처 | route params 파싱 시 | 다른 재료 상세로 이동 | Query Key 변경·상세 리렌더·API 재조회 | GET·PATCH Path: `{ingredient-id}` |
| etag | string | null | 서버 응답 Header·상세 Query 데이터 | 상세 GET 응답 시 | 상세 재조회·수정 응답 | 동시 수정 충돌 검사 | 계약 확정 시 PATCH `If-Match` Header |
| name | string | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 이름 수정 후 재조회 | 재료명·상세 콘텐츠 리렌더 | GET 응답값·수정 시 PATCH Body |
| category | `IngredientCategory` | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 카테고리 수정 후 재조회 | 카테고리 표시 리렌더 | GET 응답값·수정 시 PATCH Body |
| storageType | `StorageType` | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 보관 방식 수정 후 재조회 | 냉장·냉동 Badge 리렌더 | GET 응답값·수정 시 PATCH Body |
| measureType | `MeasureType` | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 측정 방식 수정 후 재조회 | QuantityInfo·WeightInfo 조건부 렌더 | GET 응답값·수정 시 PATCH Body |
| quantity | number | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 수량 수정·만료 처리 후 재조회 | `measureType === COUNT` 수량 표시 리렌더 | GET 응답값·COUNT 수정/만료 시 Body |
| weightValue | number | null | 서버 상태·상세 useQuery 캐시 | GET 응답을 number로 정규화한 뒤 | 무게 수정·만료 처리 후 재조회 | `measureType === WEIGHT` 무게 표시 리렌더 | GET 응답값·WEIGHT 수정/만료 시 Body |
| weightUnit | string | null | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 무게 단위 수정 후 재조회 | 무게 단위 표시 리렌더 | GET 응답값·WEIGHT 수정 시 PATCH Body |
| expirationDate | YYYY-MM-DD | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 유통기한 수정 후 재조회 | 유통기한·D-day 영역 리렌더 | GET 응답값·수정 시 PATCH Body |
| createdDate | YYYY-MM-DD | 조회 전 데이터 미정 | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 일반적으로 변경하지 않음 | 등록일 표시 | GET 응답값 |
| imageUrl | string | null | 서버 상태·상세 useQuery 캐시 | 상세 GET 응답 시 | 이미지 수정·재조회 | 이미지 또는 fallback 렌더 | GET 응답값 |
| status | `IngredientStatus` | 조회 전 데이터 미정 | 서버 판정 결과 | 상세 GET 응답 시 | 유통기한 수정·날짜 경계 이후 재조회 | 만료·임박·여유 Badge와 안내 문구 리렌더 | GET 응답값, 요청값으로 보내지 않음 |
| daysUntilExpiration | number | 조회 전 데이터 미정 | 서버 시각 계산 결과 | 상세 GET 응답 시 | 유통기한 수정·날짜 경계 이후 재조회 | DueDateCard·안내 문구 리렌더 | GET 응답값, 요청값으로 보내지 않음 |
| isPending | boolean | prefetch 성공 시 false | 상세 useQuery 상태 | Query 구독 시 계산 | 유효 캐시 없는 최초 조회 | IngredientDetailSkeleton 표시 | X |
| isError | boolean | false | 상세 useQuery 상태 | Query 구독 시 계산 | 상세 GET 실패·재시도 성공 | IngredientDetailError 또는 Not Found 분기 | X |
| error | ApiError | null | 상세 useQuery 상태 | 상세 GET 실패 시 | 재시도·다른 재료 이동 | 오류 코드별 재시도·이탈 UI 결정 | X |
| isFetching | boolean | TanStack Query 계산값 | 상세 useQuery 상태 | Query 구독·백그라운드 재조회 | stale Query 재조회·invalidate | 기존 상세 유지, 작은 갱신 상태 표시 | X |
| isDisposeSheetOpen | boolean | false | IngredientDetailContainer 로컬 상태 | Client Component 마운트 시 | 만료 처리·취소·성공 | IngredientDisposeBottomSheet 조건부 마운트 | X |
| disposeQuantity | number | 0 | IngredientDisposeBottomSheet RHF 필드 | 시트가 열릴 때 | 수량 입력·시트 닫기 | 버튼 문구·활성화·검증 결과 변경 | PATCH Body, 필드명 계약 필요 |
| isDisposeConfirmOpen | boolean | false | IngredientDisposeBottomSheet 로컬 상태 | 시트 마운트 시 | 처리·취소·최종 확인 | IngredientDisposeConfirmModal 조건부 렌더 | X |
| isDeleteConfirmOpen | boolean | false | IngredientDetailContainer 로컬 상태 | Client Component 마운트 시 | 삭제·취소·확인 | IngredientDeleteConfirmModal 조건부 렌더 | X, 삭제 API 명세 필요 |
| isMutationPending | boolean | false | 만료·삭제 useMutation 상태 | 최종 확인 시 | mutation 시작·종료 | 중복 요청 방지·버튼 비활성화·로딩 표시 | X |
| returnTo | string | null | URL 파라미터 | 페이지 접근 시 | 상세→목록·딥링크·새로고침 | URL 상태 복원 | X |
| navigate | - | - | Client Router | 상세→목록 이동 시 | 상세→목록 이동 시 | 스크롤 위치 복원 | X |
| Query Cache | - | null | Query Cache | 상세 조회 시 queryKey가 채워짐 | stale 상태·다른 사용자 변경 시 재조회 | 최신 상세 데이터로 표시 여부 결정 | X |
</p>

- **컴포넌트 생명주기**
    
    > 재고 상세 페이지는 **Server Component prefetch + Hydration + 사용자 액션 이후 CSR**을 조합합니다.
    > 
    
    ```
    IngredientDetailPage                       // Server Component
    ├─ SubHeader                               
    └─ HydrationBoundary                       // Server → Client Query Cache 경계
       └─ IngredientDetailContainer            // Client Business Component 경계
          ├─ IngredientDetailState             // Client Component
          │  ├─ IngredientSkeleton        
          │  ├─ IngredientError           
          │  └─ IngredientDetailContent        // props로 상세 데이터를 받음    
          │     ├─ DueDateCard                  
          │     ├─ IngredientInfoList           
          │     │  ├─ QuantityInfo              
          │     │  ├─ WeightInfo               
          │     │  ├─ Badge                     
          │     │  └─ IngredientInfoItem        
          │     ├─ DueDateInfo                  
          │     ├─ RecommendCard                
          │     └─ FooterButton                 
          ├─ IngredientDisposeBottomSheet       // Client Business Component, 조건부 마운트
          │  └─ FooterButton                    // 이벤트 콜백만 props로 받음
          ├─ IngredientDisposeConfirmModal      // 조건부 렌더
          └─ IngredientDeleteConfirmModal       // 조건부 렌더
    ```
    
    1. **SSR**
        - `IngredientDetailPage`가 URL path의 refrigeratorId와 ingredientId로 상세 Query Key를 만들고 prefetchQuery를 실행합니다.
        - 서버 응답이 늦을 때는 상세 스켈레톤을 표시합니다.
    2. **Hydration**
        - HydrationBoundary가 상세 Query Cache를 전달하고 `IngredientDetailContainer`가 같은 Query Key로 useQuery를 구독합니다.
    3. **CSR**
        - isPending이면 `IngredientSkeleton`, isError이면 오류 종류에 따라 `IngredientError`, 성공하면 `IngredientDetailContent`를 렌더링합니다.
        - 상세 조회 API 호출로 받은 데이터를 가지고 렌더링할 때 계산합니다.
        - 만료 처리·삭제 클릭은 Client Component의 이벤트 핸들러에서 시트와 모달을 열고, 최종 확인 이벤트에서 mutation을 실행합니다.
    4. **만료 처리 (mutation) 이후**
        - 만료 처리 후 수량이 남으면 상세를 재조회하고, 수량이 0이거나 삭제 성공이면 목록으로 이동합니다.
        - 실패하면 상세 데이터와 입력값을 유지하고 API 오류를 시트·모달 또는 토스트로 표시합니다.
- **의존성 배열**
    만료된 재료를 목록에 반영해주기 위해서 외부 시스템과 동기화를 진행하는 `useEffect`를 사용합니다.

<h3><strong>☄️ 3-5.</strong>  <code>IngredientEditPage</code> - <strong>주요 컴포넌트</strong></h3>

구분 | 컴포넌트 | 하위 컴포넌트 | 역할
--- | --- | --- | ---
폼 영역 | IngredientInfoForm | IngredientInfoCard | 재료 정보 입력 폼
정보 카드 영역 | IngredientInfoCard | CategoryField<br>NameField<br>IngredientStoreField<br>QuantityField<br>WeightField<br>ExprDateField<br>RegistDateField | 재료 정보 영역
필드 | CategoryField | - | 재료 카테고리 선택
필드 | NameField | - | 재료 이름 입력
필드 | StorageTypeField | - | 냉장·냉동 보관 방법 선택
필드 | QuantityField | - | 수량 입력
필드 | WeightField | - | 무게와 단위 입력
필드 | ExprDateField | - | 유통기한 선택
필드 | RegisterDateField | - | 등록일 표시
카테고리 바텀시트 | IngredientCategorySheet | FooterButton | 카테고리 시트
유통기간 바텀시트 | ExprDateSheet | FooterButton | 유효기간 만료 시트
액션 | FooterButton | - | 취소·저장 또는 선택 완료

<h4>📊 연결 필요한 API</h4>

기능 | 메소드 | url | 설명
-- | -- | -- | --
재고 수정 | PATCH | /api/ingredients/{ingredient-id} | + 재고 만료 이름 검사도 진행한다

| 값 | 타입 | 초기값 | 상태 소유권 <br>(원본 위치) | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ingredientId | number | 서버에 등록된 값 | URL 파라미터 | URL 파라미터 조회했을 시 | X | 조회되는 재료가 달라진다 | ingredientId가 전달된다 |
| category | string | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache<br>  • `IngredientCategorySheet`에는 props로 전달 |   • 상세 → 수정으로 진입 시 상세 페이지에서 API로 조회한 데이터를 queryKey를 기준으로 저장해둔 캐시를 재사용한다. (QueryCache)<br>  • 수정 페이지 새로고침+탭 종료+캐시 유효기간 만료+바로 진입할 시, API 조회를 진행한다.<br> | 바텀시트에서 변경할 시 | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| name | string | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache<br>  • React Hook Form 검증 | 위와 동일 | 이름 수정 시, 만료검사 시행 | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| storageType | string | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache | “ | 보관 방식을 변경할 시 | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| measureType | string | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache |   • 수량을 입력했을 시 (단위==COUNT)<br>  • 무게를 입력했을 시 (단위==WEIGHT) |   • 수량 입력 O, 무게 입력 X<br>  • 수량 입력 O, 무게 입력 O | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| quantity | number | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache | 수량을 입력했을 시 (단위가 COUNT일 때, 조건부 활성화) | 수량을 입력했을 시 (단위가 COUNT일 때, 조건부 활성화) | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| weight | number | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache | 무게를 입력했을 시 (단위가 WEIGHT일 때, 조건부 활성화) | 무게를 입력했을 시 (단위가 WEIGHT일 때, 조건부 활성화) | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| weightUnit | string | 처음 분류된 값 | null |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache | “ | 단위를 변경했을 시 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| exprDate | Date | 처음 분류된 값 |   • 원본: 서버 DB<br>  • 원본의 임시 복사본: 클라이언트 Query Cache | “ | 유통기한 만료일을 수정했을 시 | 채워지는 값이 달라진다 | 조회할 시 해당 데이터 값이 달라진다 |
| registerDate | Date | 처음 등록된 값 | 원본: 서버 DB | 등록했을 때의 시점으로 입력된다 | X | X | 등록했을 때의 시점으로 DB에 저장된다 |
| returnTo | string | null | null | URL 파라미터 | 페이지 접근 시 |   1. 상세 → 수정<br>  2. 만료된 시점에는 상세 페이지부터 접근 불가능<br>  3. 딥링크 진입<br>  4. 재진입 (새로고침) | URL 상태 | X |
| navigate | - | - | Client (Router) | 수정 페이지 → 상세 페이지로 돌아갈 때 | 수정 페이지 → 상세 페이지로 돌아갈 때 | 스크롤 위치 복원 | X |<br><br>

| 값 | 타입 | 초기값 | 상태 소유권 <br>(원본 위치) | 채워지는 시점 | 변경 지점 | 변경 영향 | API 전달 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pending | boolean (isPending) | false | Query Status | 아직 표시할 데이터가 없고, 성공하거나 실패한 쿼리 결과가 확정되지 않은 상태 | 요청이 완료된 이후 이에 따른 응답값을 처리해아할 때 | Suspense 폴백 UI 표시 | API 호출 |
| fetching | boolean (isFetching) | false | Fetch Status |   `queryFn`이 반환한 Promise의 결과를 보고 쿼리 상태를 채운다 | 데이터가 조회가 완료 되었을 때 | 요청에 따라 알맞는 UI를 불러온다 | API 응답 전달 받았을 때 |
| success | boolean (isSuccess) | false | Query Status | Promise의 반환값이 fulfilled로 판단됐을 때 | 요청 이후 데이터를 성공적으로 불러왔을 때 | 정상적인 요청에 따른 UI를 불러온다 | API 응답에 따라 렌더링 |
| error | boolean (isError) | false | Query Status | Promise의 반환값이 rejected로 판단됐을 때 |   • 요청이 실패했을 때<br>  • 요청을 진행하는 도중에 실패했을 때 (네트워크 오류)<br>  • 요청 이후 데이터를 불러오는 걸 실패했을 때<br>  • 요청이 중단되었을 때 (오프라인) | 실패한 요청에 따른 UI를 불러온다 | API 응답에 따라 렌더링 |
| isLoading | boolean (isPending && isFetching) | false | Query |  아직 표시할 데이터가 없고, 요청 중인 상태일 때 | 요청이 진행중일 때 | 스켈레톤 UI를 보여주기를 멈춘다 | X |
| isSheetOpen | boolean | false | Client State |   • 카테고리 시트 열리거나 닫혔을 때<br>  • 유통기간 선택 시트 열리거나 닫혔을 때 |   • 카테고리 시트 열리거나 닫혔을 때<br>  • 유통기간 선택 시트 열리거나 닫혔을 때 | 시트 UI를 보여주거나 안 보여준다 | X |
| Query Cache | - | null | Query Cache | 상세 조회 시 queryKey가 채워진다 |   • 캐시가 최신 상태인지 확인한 뒤, 맞다면 그대로 캐시 데이터를 사용한다. <br>  • 캐시가 최신 상태인지 확인한 뒤, 맞지 않다면, 캐시가 만료되었을 때 변경해준다 | 캐시의 최신 상태에 따라 달라진다 | X |

- **컴포넌트 생명주기**
    
    ```
    IngredientEditPage 
    ├─ searchParams 파싱·정규화                       // ingredientId, refrigeratoreId 추출
    │
    ├─ IngredientInfoForm                          - Server Component
    │
    └─ HydrationBoundary                           // 재고 Query 캐시 전달 범위
       └─  components/                             - Client Business Component (CSR)
    				└─ IngredientInfoForm                  
    				   ├─ IngredientInfoCard              
    				   │  ├─ CategoryField
    				   │  ├─ NameField
    				   │  ├─ StorageTypeField
    				   │  ├─ QuantityField     
    				   │  ├─ WeightField                   
    				   │  ├─ ExprDateField
    				   │  └─ RegisterDateField 
    				   │            
    				   ├─ IngredientCategorySheet  
    				   │  └─ FooterButton
    				   │
    				   └─ ExprDateSheet 
    				      └─ FooterButton
    ```
    
- **의존성 배열**
    
    그전에 상세 조회 페이지에서 TanStack Query 내 Query Cache가 있다면, 캐시를 저장해둔 걸 재사용하는 방식으로 재료 데이터를 불러옵니다. 
    
    그래서 `IngredientEditPage` 에서 외부 시스템과 동기화할 순간이 필요없기에 useEffect로 의존성 배열이 변경될 때마다 렌더링할 필요 없습니다.