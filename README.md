# 박진원 · 웹 개발자

시스템 운영과 현장 기술지원을 거쳐 지금은 React와 Spring으로 웹 서비스를 개발합니다.

포털 제작에 참여하면서 팀의 AI 개발 도구를 프로젝트에 맞게 설정했습니다. Codex가 수정을 시작하기 전에 실제로 쓰이는 화면과 API를 추적하도록 하고, 제가 정한 기준에 따라 테스트를 작성했습니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [프로젝트](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · [경력과 기술](https://paengnyeon.github.io/Paengnyeon/#experience)

## 경력

**㈜티티엠소프트 · 사원**　2026.08.01 ~ 현재

공공기관 포털 제작에 참여해 유통 화면을 개발합니다. 화면 설계부터 React와 TypeScript를 활용한 UI 구현, Java와 Spring 기반 조회 API 개발, SQL 최적화까지 맡고 있습니다. 요구사항이 바뀌면 설계서와 테스트 항목도 함께 수정합니다.

**디엔시티㈜ · 기술연구소 연구원**　2022.11.03 ~ 2023.06.02

공장 관리 시스템을 운영하며 원격과 현장에서 사용자 문의를 처리했습니다. 신규 시스템 도입을 지원하고 ERP와 연동할 데이터 구조를 검토했습니다.

## 프로젝트

### [유통 화면 개발](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · 개인 프로젝트

가상 데이터로 조회 화면을 만들면서 한 가지 기준을 정했습니다. 사용자가 검색 조건을 바꿔도 조회 버튼을 다시 누르기 전까지는 화면에 보이는 결과를 그대로 내려받을 수 있어야 했습니다. 입력 중인 조건과 마지막 조회 조건을 구분하고, Codex와 함께 작성한 브라우저 테스트로 CSV 내용을 확인했습니다.

React · TypeScript · Spring Boot · ECharts<br>
[가상 데이터 화면 보기](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) · [코드 저장소](https://github.com/Paengnyeon/distribution-analytics) (비공개)

### [모먹지](https://paengnyeon.github.io/Paengnyeon/#momeogji) · 팀 프로젝트

채팅방에서 모임 장소와 선호 음식을 정하고, 추천받은 식당에 투표하는 서비스입니다. 장소 검색부터 투표 결과 공지까지 React 화면을 개발했습니다. 각 단계에서 입력한 값과 투표 진행 상태를 관리했습니다.

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 입력하고 식당을 선택하는 과정" width="100%">

React · JavaScript · Vite · Kakao Map<br>
[팀 저장소](https://github.com/kanell0304/thein_teamProj) · [프로젝트 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9)

### [Spring B](https://github.com/Paengnyeon/spring-shoppingmall-project) · 5인 팀 프로젝트

가구 쇼핑몰의 회원가입과 로그인 화면을 개발했습니다. 아이디 중복 확인 버튼을 누르면 가입 양식이 곧바로 제출되는 문제를 찾아 버튼의 기본 동작과 Ajax 요청 순서를 점검하고 수정했습니다.

Java · Spring MVC · MyBatis · MariaDB · jQuery<br>
[데이터베이스 구조](https://raw.githubusercontent.com/Paengnyeon/spring-shoppingmall-project/main/assets/img/SpringB%20ERD.png)

### [Share Diary](https://github.com/Paengnyeon/jsp-share-diary-project) · 5인 팀 프로젝트

개인 일기와 교환 일기를 쓸 수 있는 웹 서비스입니다. 로그인과 세션 처리를 구현하고 Figma로 설계한 공통 메뉴와 레이아웃을 JSP와 CSS로 옮겼습니다.

Java · JSP · Servlet · JDBC · MariaDB<br>
[시스템 구성](https://raw.githubusercontent.com/Paengnyeon/jsp-share-diary-project/master/docs/share-diary/05_architecture.png)

## 개발과 검증

- **SQL**　실행계획에서 반복 조회가 일어나는 구간을 찾고, 쿼리를 수정한 뒤에는 중복된 행까지 포함해 결과를 비교합니다.
- **AI 활용**　Codex와 Claude Code를 쓸 때 프로젝트별 지침에 수정 범위와 검증 절차를 명시합니다. 관련 코드를 찾고 테스트 초안을 작성하는 데 AI를 활용한 뒤 브라우저에서 동작을 확인합니다.
- **테스트**　개인 프로젝트에서는 GitHub Actions로 서버 테스트와 브라우저 테스트를 실행합니다. 응답 순서가 바뀌거나 저장 도중 연결이 끊기는 경우도 확인합니다.

## 학력 및 교육

| 기간 | 과정 |
| --- | --- |
| 2026.11.26 | Claude Academy — AI Fluency: Framework and foundations 수료 배지 발급 |
| 2026.04.30 ~ 2026.07.31 | 한국핀테크산업협회(KORFIN), 서울시 매력일자리 AI 활용 웹퍼블리셔 & UI개발 과정 · 480시간 |
| 2021.05.17 ~ 2021.11.02 | 중앙정보기술인재개발원, 디지털 데이터융합 JAVA응용 SW개발자 전문과정 · 900시간 |
| 2014.03 ~ 2019.02 | 동원대학교 컴퓨터정보과 졸업 · 전문학사 |
