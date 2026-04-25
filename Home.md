# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](https://dev.raisedeveloper.com/)
[Backend Repository](https://github.com/100-hours-a-week/1-team-one-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](ERD-설계)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 파일 인코딩 통일
end_of_line | lf | 개행 문자 통일
indent_style | space | 탭 대신 스페이스 사용
insert_final_newline | true | 파일 끝 개행 추가
trim_trailing_whitespace | true | 라인 끝 공백 제거
max_line_length | 120 | 한 줄 최대 길이

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | PascalCase (예: OrderService, UserController)
변수명 및 메서드명 | camelCase (예: findUserById, orderCount)
상수명 | UPPER_SNAKE_CASE (예: MAX_RETRY_COUNT)
패키지명 | lowercase + 점(.) 구분 (예: com.team.project.domain)
탭 사용 | 금지 (space만 허용)
줄 바꿈 | 규칙 위반 방지를 위해 포맷터 기준 준수(개행/공백 일관성 유지)
최대 라인 길이 | 120자 (EditorConfig와 동일)
제어문 블록 {} | 한 줄이라도 블록 사용 권장/강제 (가독성/실수 방지)
연산자 배치 | 연산자/콤마/점(.) 등은 포맷터 기준으로 정렬(가독성 유지)
import 순서 | 정렬 및 unused import 금지(자동 정리 기준 준수)
주석 스타일 | TODO/FIXME 등 키워드는 규칙대로 작성(검색/관리 용이)


### 3. 커밋 메시지 컨벤션

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- lower-case 사용
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 빌드/의존성/설정 변경
chore | 잡일성 변경(코드 영향 적음)
content | 리소스/콘텐츠(문구, 데이터 등)
docs | 문서 변경
feat | 기능 추가
fix | 버그 수정
refactor | 리팩토링(동작 유지)
style | 포맷/스타일(로직 변경 없음)
test | 테스트 추가/수정
deploy | 배포 관련 변경

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙 (PR / 리뷰 / 머지)

PR 제목은 커밋 메시지와 동일한 형식을 유지한다.

예: feat: 결제 승인 플로우 구현 (#123)

한 번의 PR은 하나의 목적만 가진다. (기능 + 리팩토링 + 포맷 섞지 말기)

코드 리뷰 후 병합한다.

Checkstyle/빌드/테스트가 실패하면 머지 불가를 원칙으로 한다.

“작게 자주 머지”를 기본으로 한다. (큰 PR은 리뷰가 망가져)

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
- [ERDCLOUD - 바로가기](https://www.erdcloud.com/d/TKS6KJq2CFgF6HkSB)
- [ERD 설계 과정 - 노션 바로가기](https://ahead-citrine-f63.notion.site/ERD-2dd577ab4aae8095a01deeef5a2886e3?source=copy_link)
- [테이블 명세서 - 노션 바로가기](https://ahead-citrine-f63.notion.site/2e0577ab4aae80e0b875db947bbfe5b2?source=copy_link)

<br />

## API
1. [API 명세서 작성 과정 기록 - 노션 바로가기](https://ahead-citrine-f63.notion.site/API-2e1577ab4aae80fbadfbf6fd5a4f0dc6?source=copy_link)
2. [API 명세서 - 시트 바로가기](https://docs.google.com/spreadsheets/d/1qN3V50ZM8gC8hzFTsEY-GF6-1b8j24m5x6kKT1gB1Lg/edit?usp=sharing)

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