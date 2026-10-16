# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [v2 추후 구현](#v2-추후-구현)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## v2 추후 구현

### 자정 만료 집계·조회 고도화

상태: **고도화 후보 / 추가 구현 보류** (2026-10-16).

- 자정 만료 집계 배치와 사용자 조회가 겹칠 때 집계 누락·중복 및 조회 지연을 점검한다.
- 만료·임박 상태는 유통기한과 서버의 한국 날짜로 계산할 수 있다. 프론트 계산 시에도 서버 기준일을 사용하고 자정·앱 복귀 시 갱신하는 방식을 검토한다. 재고별 상태를 DB에 별도 저장하는 결정은 하지 않는다.
- 필요 시 조회 응답 캐시를 검토한다. 도입 시 자정, 재고 등록·수정·삭제, 집계 갱신에 따른 캐시 만료·무효화 기준을 함께 정한다.
- 이번 달 만료 누적 수는 삭제 후에도 유지해야 하므로 현재 남은 재고의 상태 계산과 구분한다. 기본 일일 집계와 별개로, 위 성능·캐시 고도화는 추후 진행한다.

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> - [ERDcloud 링크](https://www.erdcloud.com/d/y767tdHDsaZ8MA4NQ)
> - [테이블 정의서](https://github.com/100-hours-a-week/KTB4-5th-wiki/wiki/ERD-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C)

<br />

## API
[API 명세](https://github.com/100-hours-a-week/KTB4-5th-wiki/wiki/API-%EB%AA%85%EC%84%B8)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |
