<h1>0. 폴더 구조</h1>
<img width="1355" height="754" alt="fsd" src="https://github.com/user-attachments/assets/48e20ab4-77aa-41ed-9799-fa2f1a6a7bc0" />

<h2>⚠️ 주의사항</h2>
<p><strong>Next.js App Router와 FSD app 레이어의 이름 충돌</strong></p>
<ul>
<li>Next.js에서 app 폴더는 라우트 구조로 사용되지만, FSD 구조에서는 애플리케이션 전체를 초기화하는 최상위 레이어를 담당한다. → 구조 충돌 가능성이 존재한다.</li>
<li>Next.js app<br>
→ 파일 시스템 라우터</li>
</ul>
<p>FSD app<br>
→ 전역 실행 환경 Layer</p>
<p>Next.js pages<br>
→ Pages Router</p>
<p>FSD pages<br>
→ 화면 구현 Layer</p>
<p><strong>TanStack Query와 FSD</strong></p>
<p>엔드포인트가 많아질 때 <code>shared/api/index.ts</code> 하나에서 모든 API와 Query Key를 내보내는 방식은 피한다. 파일이 커지면 공개 범위를 파악하기 어려워진다.</p>
<h2>🏗️ 최종 구조</h2>
<p>Next.js <code>app</code>은 라우팅 전용으로 사용하고, FSD의 전역 초기화 레이어와 페이지 레이어는 <code>src/_app</code>, <code>src/_pages</code>로 분리한다. API 공통 인프라는 <code>shared/api</code>에 두되, Query와 도메인 API는 <code>fridge</code>, <code>stock</code>, <code>notification</code>, <code>recommendation</code> 등의 Entity에 배치한다. 사용자 행동에 종속된 Mutation Hook은 Feature에 둔다. Controller별 분리는 백엔드 Controller와 프론트 도메인의 경계가 일치하거나 API 생성 코드를 격리하는 경우에만 사용한다.</p>
<pre><code>project/
├─ app/                              # Next.js App Router - Server Component
│  ├─ layout.tsx
│  ├─ (auth)/
│  │  └─ login/
│  │     └─ page.tsx
│  └─ (protected)/
│     ├─ layout.tsx                  
│     ├─ (tabs)/
│     │  ├─ layout.tsx
│     │  ├─ page.tsx                 # /
│     │  ├─ refrigerator/            # /refrigerator
│     │  │  └─ page.tsx   
│     │  ├─ notifications/           # /notifications
│     │  │  └─ page.tsx
│     │  └─ my/
│     │     └─ page.tsx              # /my
│     └─ (flow)/
│        ├─ refrigerator/
│        │  ├─ register/
│        │  │  └─ page.tsx
│        │  ├─ ingredients/
│        │  │  └─ [ingredientId]/
│        │  │     ├─ page.tsx
│        │  │     └─ edit/
│        │  │        └─ page.tsx
│        │  └─ share/
│        │     ├─ page.tsx
│        │     ├─ invite/
│        │     │  └─ page.tsx
│        │     └─ join/
│        │        └─ page.tsx
│        ├─ recommendations/
│        │  ├─ page.tsx
│        │  └─ [recipeId]/
│        │     └─ page.tsx
│        └─ my/
│           └─ settings/
│              ├─ page.tsx
│              ├─ photo/
│              │  └─ page.tsx
│						   └─ notifications/
│                └─ page.tsx
├─ pages/
│		└─ README.md                      # src/pages 보호 이유 기록
└─ src/
   ├─ _app/                           # FSD App Layer
   │  ├─ providers/                   # Clent Component (Query Client Provider, Toaster 위치, 현재 냉장고 etc)
   │  ├─ boundaries/                  # AuthSessionBoundary
   │  └─ styles/                      # global.css
   │  └─ ui/                          # App Shell, App Header, Bottom-Navigation
   ├─ _pages/                         # Route 단위 전체 화면
   │  ├─ home/
   │  ├─ refrigerator/
   │  ├─ register/
   │  ├─ ingredient-detail/
   │  ├─ notifications/
   │  └─ my/
   ├─ features/                       # 사용자 행동, 예시: 로그인, 로그아웃, 재료 등록・수정・민료・치감, 재료 필터링, 알림 설정, 프로필 수정, 냉장고 전환 관련 컴포넌트 + 캐시 무효화
   ├─ entities/                       # 조회
   └─ shared/                         # 도메인을 모르는 공통 기반 컴포넌트, API, 날짜, 포맷, 이미지, 어셋 등

</code></pre>
<h1>1. Lint(Formatting)</h1>

구분 | 선정 기술 | 적용 시점
-- | -- | --
정적 분석 | ESLint 10.10.0 | 프로젝트 초기부터 적용
코드 포맷팅 | Prettier 3.9.6 | 프로젝트 초기부터 적용
커밋 검증 | Conventional Commits + commitlint | 프로젝트 초기부터 적용
릴리스 자동화 | semantic-release | CI/CD와 배포 흐름 안정화 후 적용


<p>코드 리뷰가 들여쓰기, 따옴표, import 순서와 같은 형식적인 논의에 집중되면 실제로 검토해야 할 상태 관리, API 연동, 예외 처리와 같은 중요한 문제를 놓칠 수 있습니다. 이를 방지하기 위해 오류 가능성과 코드 품질 검사는 ESLint, 코드 형식 통일은 Prettier가 담당하도록 포맷을 맞춥니다. 또한, commitlint로는 커밋 형식에 대한 검증을 진행합니다.</p>
<p>Semantic Release로 커밋을 분석하여 다음 버전을 계산하고 Git 태그와 릴리스 노트를 생성합니다. 배포 일정이 세부적으로 나눠져있는 프로젝트 대상으로 커밋 메세지별로 정해진 포맷으로 해석해 수동 버전 관리 방식에서 자동화해주는 전략을 선택했습니다.</p>
<h1>2. Polyfill 전략</h1>
<p>(카부캠 4기) 사용자 대부분이 자동 업데이트되는 최신 브라우저를 사용한다고 가정하여 주요 브라우저의 최신 버전을 사용한다고 가정했습니다. 구형 브라우저까지 지원하면 polyfill, 테스트 범위, 장애 대응 비용이 증가하지만 현재 요구사항에는 구형 환경 지원 근거가 없습니다. polyfill 스크립트가 많아질 수록 사용자가 경험하는 서비스 성능이 나빠집니다.</p>
<p>따라서 오래된 브라우저는 제외하고, 사용 중인 기능의 호환성을 검사하여 필요한 polyfill만 선택적으로 적용하겠습니다. 향후 실제 접속 통계에서 미지원 환경의 비율이 유의미하게 확인되면 지원 범위를 재검토하겠습니다.</p>
<h1>3. SEO</h1>
<p>현재 다먹자는 로그인 전제로 서비스 접근이 가능합니다.</p>
<p>향후 비로그인 사용자를 대상으로 서비스를 확장할 경우 랜딩 페이지와 검수된 공통 레시피 목록·상세를 검색 노출 대상으로 정의해볼 수 있습니다.</p>
<h1>4. 테스트</h1>
<p>모든 화면을 테스트하기보다, 오류 발생 시 핵심 사용자 흐름에 영향을 주는 로직의 주요 분기점과 경계값을 우선적으로 검증하겠습니다.</p>
<p>자동화 테스트는 <code>Vitest</code>와 <code>React Testing Library</code>를 사용한 단위 테스트를 진행하려고 합니다.</p>
<ul>
<li>Zod 스키마의 필수 입력, 수량, 날짜 등 입력값 경계 검증</li>
<li>로딩·빈 상태·오류·부분 성공에 따른 화면 분기</li>
<li>등록 요청 중 버튼 비활성화와 중복 제출 방지</li>
<li>활성 냉장고 ID가 포함된 Query Key 생성</li>
<li>재고 등록·수정·삭제 후 관련 캐시 무효화</li>
<li>서버가 반환한 재고 상태에 맞는 배지와 안내 문구 표시</li>
<li>사용자 입력과 클릭에 따른 폼 오류 및 화면 상태 변경</li>
</ul>
<p>테스트는 <code>Given-When-Then</code> 구조로 작성하고, Zustand나 TanStack Query 같은 라이브러리의 내부 동작이 아니라 사용자가 수행한 행동과 화면에 나타나는 결과를 검증하겠습니다.</p>

