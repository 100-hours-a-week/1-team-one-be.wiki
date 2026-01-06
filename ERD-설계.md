# ERD 설계를 진행하기 앞서

ERD(Entity Relationship Diagram)는 단순히 “테이블을 그림으로 그린 문서”가 아니라, 서비스의 요구사항을 데이터 관점에서 일관된 규칙으로 고정하는 설계 단계다.  

우리 서비스는 설문 → 루틴 생성 → 루틴 실행 → 단계별 결과 저장 흐름처럼 데이터가 시간에 따라 누적되고, 과거 이력이 의미를 가지는 도메인이기 때문에, ERD로 관계와 제약을 명확히 정의하지 않으면 구현 단계에서 데이터가 쉽게 뒤틀릴 수 있다. 

따라서 ERD는 “개발을 시작하기 전에, 데이터가 어떻게 생성/참조/보존되어야 하는지 합의하는 계약서”의 역할을 한다.

### [ERDCLOUD - 바로가기](https://www.erdcloud.com/d/TKS6KJq2CFgF6HkSB)

### [ERD 설계 과정 - 노션 바로가기](https://ahead-citrine-f63.notion.site/ERD-2dd577ab4aae8095a01deeef5a2886e3?source=copy_link)

### [테이블 정의서 - 노션 바로가기](https://ahead-citrine-f63.notion.site/2e0577ab4aae80e0b875db947bbfe5b2?source=copy_link)