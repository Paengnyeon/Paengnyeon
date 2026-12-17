# 박진원 | 웹 개발자

공공기관 포털에서 유통 화면과 조회 API를 맡았습니다. React와 TypeScript로 화면을 만들고 Spring Boot와 MyBatis로 데이터를 조회합니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [경력](https://paengnyeon.github.io/Paengnyeon/#experience) · [모먹지 React 커밋](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32) · [Screen Guard 수정 내역](https://github.com/Paengnyeon/AgentScreenGuard/commit/4b856aa265b9b753a7e540317b57679e092425b9)

## 유통 화면과 대시보드

실무에서 다룬 문제를 가상 데이터로 재현한 개인 프로젝트입니다. 코드는 비공개입니다. [화면과 테스트 결과](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics)는 로그인 없이 볼 수 있습니다.

| 문제 | 구현과 검증 |
| --- | --- |
| [표가 지도보다 먼저 바뀌는 경우](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) | 현재 지역과 다음 지역을 분리했습니다. 두 지도와 표가 같은 요청 번호로 준비돼야 화면을 바꿉니다. 지도 요청을 끊어 재시도와 다음 지역 전환을 확인했습니다. |
| [같은 설정을 두 창에서 저장하는 경우](https://paengnyeon.github.io/Paengnyeon/#verification) | 설정에 버전을 붙였습니다. 두 스레드가 같은 버전으로 저장을 시도했을 때 한 건만 성공했습니다. 나머지 한 건은 409 오류로 거절됐습니다. 단일 서버 메모리에서 시험했습니다. |
| [SQL 변경 후 오히려 느려진 경우](https://paengnyeon.github.io/Paengnyeon/#sql) | 조회 기간에 맞는 행을 먼저 추리자 인덱스 탐색이 1,002회에서 1회로 줄었습니다. 기존 쿼리도 인덱스를 한 번만 읽는 조건에서는 실행 시간이 10.563ms에서 14.960ms로 늘어 기존 쿼리를 유지했습니다. |

## 모먹지 | React 프론트엔드

[팀 저장소](https://github.com/kanell0304/thein_teamProj) · [제가 수정한 드래그 처리 코드](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32) · [화면 보기](https://paengnyeon.github.io/Paengnyeon/#momeogji) · [프로젝트 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9)

채팅방에서 모임 장소를 정하는 서비스입니다. 카카오맵을 연동하고 모임 조건 입력부터 식당 투표, 결과 공지까지 구현했습니다.

지도를 보려고 설정 창을 아래로 끌었다가 놓으면 클릭까지 발생할 수 있습니다. 세로 이동 거리가 4px를 넘으면 드래그로 처리하고 뒤따르는 클릭을 무시했습니다. 창을 접으면 손잡이만 남고 그 뒤의 지도를 움직일 수 있습니다.

<details>
<summary>모임 조건 입력부터 투표까지 화면 보기</summary>

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 입력하고 식당을 선택하는 과정" width="100%">

</details>

## AI로 개발할 때 직접 확인한 것

**합계가 비어 있던 이유**

유통 화면에서 음수가 하나라도 있으면 합계 대신 `-`가 나왔습니다. 처음엔 음수만 제외하려고 했고 Codex도 같은 방법을 제안했습니다. 그런데 차감분을 무시하면 합계가 실제보다 커집니다.

수정은 보류하고 Codex에 음수를 포함한 합계를 먼저 조회해 달라고 했습니다. 그 결과를 원본과 대조했습니다. SQL과 React 양쪽에서 음수를 부호 그대로 더하도록 수정했습니다. 이후 API 응답과 화면의 합계를 다시 확인했습니다.

**CSV 테스트에서 일부러 조회 버튼을 누르지 않은 이유**

목록 2쪽에서 조건만 바꾸고 파일을 받으면 입력창과 화면에 보이는 자료의 조건이 다릅니다. 저는 파일이 마지막 조회 조건을 따라야 한다고 정하고 Codex로 테스트 초안을 작성했습니다. 개인 프로젝트의 Chrome 테스트는 파일을 열어 가상 데이터 104행의 주차와 분류를 검사합니다.

[업무용 하네스 설정과 검증 과정](https://paengnyeon.github.io/Paengnyeon/#ai-work) · [테스트 구성](https://paengnyeon.github.io/Paengnyeon/#skills)

## 그 밖의 공개 코드

| 프로젝트 | 제가 맡은 부분 |
| --- | --- |
| [Screen Guard](https://github.com/Paengnyeon/AgentScreenGuard/commit/4b856aa265b9b753a7e540317b57679e092425b9) | 원격에서 Ctrl을 놓아도 눌린 상태로 남는 오류 수정. 개인 포크의 작업 브랜치에서 좌우 Ctrl과 Alt를 로컬로 검증 |
| [Spring B](https://github.com/Paengnyeon/spring-shoppingmall-project/blob/main/B/src/main/webapp/WEB-INF/views/join.jsp) | 회원가입과 로그인 화면. 아이디가 중복되면 입력값을 유지하고 가입에 성공하면 로그인 화면으로 이동 |
| [Share Diary](https://github.com/Paengnyeon/jsp-share-diary-project/blob/master/shareDiary/src/main/webapp/index.jsp) | JSP 메인 화면과 공통 메뉴. 공개 일기와 게시판의 최근 글을 나눠 표시하고 사진이 없는 글에는 기본 이미지 적용 |

<details>
<summary>경력, 교육 및 팀 프로젝트 자료</summary>

**㈜티티엠소프트**　2026.08.01 ~ 현재<br>
공공기관 포털 개발, 데이터 예측 기능 개발

**디엔시티㈜**　2022.11.03 ~ 2023.06.02<br>
공장 관리 시스템 운영, 원격 및 현장 기술지원

| 기간 | 과정 |
| --- | --- |
| 2026.11.26 | Claude Academy — AI Fluency: Framework and foundations 수료 배지 발급 |
| 2026.04.30 ~ 2026.07.31 | 한국핀테크산업협회(KORFIN), 서울시 매력일자리 AI 활용 웹퍼블리셔 & UI개발 과정 · 480시간 |
| 2021.05.17 ~ 2021.11.02 | 중앙정보기술인재개발원, 디지털 데이터융합 JAVA응용 SW개발자 전문과정 · 900시간 |
| 2014.03 ~ 2019.02 | 동원대학교 컴퓨터정보과 졸업 · 전문학사 |

[Spring B 데이터베이스 구조](https://raw.githubusercontent.com/Paengnyeon/spring-shoppingmall-project/main/assets/img/SpringB%20ERD.png) · [Share Diary 시스템 구성](https://raw.githubusercontent.com/Paengnyeon/jsp-share-diary-project/master/docs/share-diary/05_architecture.png)

</details>
