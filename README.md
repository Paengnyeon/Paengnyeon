# 박진원 · 웹 개발자

React와 Spring으로 공공기관 포털을 개발합니다. 유통 화면 설계와 조회 API 개발을 맡고 있습니다.

팀에서 제공한 Codex 하네스를 업무 프로젝트에 맞게 설정했습니다. 저는 수정 범위와 테스트 조건을 정하고, Codex에 코드 추적과 테스트 초안 작성을 맡겼습니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [프로젝트](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · [경력과 기술](https://paengnyeon.github.io/Paengnyeon/#experience)

## 경력

**㈜티티엠소프트 · 사원**　2026.08.01 ~ 현재

- React와 TypeScript로 검색 조건에 따라 차트와 표를 갱신하는 화면을 구현했습니다.
- Spring Boot와 MyBatis로 조회 API를 개발했습니다. 상세 내역의 합을 화면에 표시한 총계와 대조해 집계 오류를 점검했습니다.
- 요구사항이 바뀌면 관련 화면 설계서와 테스트 항목을 수정합니다.

**디엔시티㈜ · 기술연구소 연구원**　2022.11.03 ~ 2023.06.02

공장 관리 시스템 운영과 원격·현장 기술지원을 맡았습니다. 신규 시스템을 도입할 때 관련 부서와 ERP 연동 항목을 검토했습니다.

## 프로젝트

### [유통 화면 개발](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · 개인 프로젝트

유통 화면을 가상 데이터로 재현했습니다. React에서 입력 중인 검색 조건과 마지막 조회 조건을 분리했습니다. 조회 버튼을 다시 누르기 전에는 화면과 CSV에 같은 조건을 적용했습니다.

**PostgreSQL 쿼리 비교 · 가상 데이터**

| 제가 변경한 부분 | 실행 계획 | 실행 시간 중앙값 |
| --- | --- | ---: |
| 조회 기간에 해당하는 데이터를 먼저 추출한 뒤 조인 | 인덱스 탐색 1,002회 → 1회 | 265.076 → 9.275 ms |
| 항목별 수량을 먼저 합산한 뒤 조인 | 해시 조인 결과 120,000행 → 4,000행 | 62.365 → 51.863 ms |

PostgreSQL 16.15에서 쿼리별로 7회 실행했습니다. 첫 회를 제외한 6회의 중앙값을 비교했습니다. `EXCEPT ALL`로 대조한 결과, 값과 중복 횟수가 모두 일치했습니다.

날짜를 미리 변환하고 통계를 수집한 조건에서도 첫 번째 쿼리를 비교했습니다. 인덱스 탐색은 두 방식 모두 1회였습니다. 변경 후 실행 시간이 10.563ms에서 14.960ms로 늘어 이 조건에서는 기존 쿼리를 유지했습니다.

React · TypeScript · Spring Boot · ECharts<br>
[가상 데이터 화면 보기](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · [코드 저장소](https://github.com/Paengnyeon/distribution-analytics) (비공개)

### [모먹지](https://paengnyeon.github.io/Paengnyeon/#momeogji) · 팀 프로젝트

React로 모임 조건 입력부터 식당 추천, 투표, 최종 공지까지 구현했습니다. 카카오맵을 연동해 장소 검색 결과와 지도 위치를 함께 표시했습니다.

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 입력하고 식당을 선택하는 과정" width="100%">

React · JavaScript · Vite · Kakao Map<br>
[팀 저장소](https://github.com/kanell0304/thein_teamProj) · [프로젝트 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9)

### [Spring B](https://github.com/Paengnyeon/spring-shoppingmall-project) · 5인 팀 프로젝트

회원가입과 로그인을 맡았습니다. 아이디 중복 확인 버튼을 누르면 가입 양식까지 제출되는 문제를 수정했습니다. 버튼의 기본 동작을 막고 Ajax로 중복 여부만 확인하도록 했습니다.

Java · Spring MVC · MyBatis · MariaDB · jQuery<br>
[데이터베이스 구조](https://raw.githubusercontent.com/Paengnyeon/spring-shoppingmall-project/main/assets/img/SpringB%20ERD.png)

### [Share Diary](https://github.com/Paengnyeon/jsp-share-diary-project) · 5인 팀 프로젝트

로그인과 세션 관리를 구현했습니다. Figma로 공통 메뉴를 설계하고 JSP와 CSS로 페이지 레이아웃을 구현했습니다.

Java · JSP · Servlet · JDBC · MariaDB<br>
[시스템 구성](https://raw.githubusercontent.com/Paengnyeon/jsp-share-diary-project/master/docs/share-diary/05_architecture.png)

## 개발과 검증

- **AI 활용**　업무용 훅이 작업 폴더와 대화가 속한 프로젝트를 함께 확인하도록 설정했습니다. 적용 범위는 오프라인 테스트 11건으로 검증했습니다.
- **테스트**　개인 프로젝트에서 GitHub Actions로 테스트 36건을 자동화했습니다. 프론트엔드 14건, 서버 16건, Chrome 통합 테스트 6건입니다.

## 학력 및 교육

| 기간 | 과정 |
| --- | --- |
| 2026.11.26 | Claude Academy — AI Fluency: Framework and foundations 수료 배지 발급 |
| 2026.04.30 ~ 2026.07.31 | 한국핀테크산업협회(KORFIN), 서울시 매력일자리 AI 활용 웹퍼블리셔 & UI개발 과정 · 480시간 |
| 2021.05.17 ~ 2021.11.02 | 중앙정보기술인재개발원, 디지털 데이터융합 JAVA응용 SW개발자 전문과정 · 900시간 |
| 2014.03 ~ 2019.02 | 동원대학교 컴퓨터정보과 졸업 · 전문학사 |
