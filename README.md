# 박진원 | 웹 개발자

공공기관 포털에서 유통 화면과 조회 API를 개발합니다. React와 TypeScript로 표와 지도를 만들고 Spring Boot로 수량을 집계합니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [경력](https://paengnyeon.github.io/Paengnyeon/#experience) · [모먹지 React 커밋](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32) · [Screen Guard 수정 내역](https://github.com/Paengnyeon/AgentScreenGuard/commit/4b856aa265b9b753a7e540317b57679e092425b9)

## 일부 지역의 합계가 비어 있던 이유

유통 화면에서 몇몇 지역의 합계만 `—`로 표시됐습니다. 원본에는 값이 있었지만, 코드에서 음수가 한 건이라도 섞인 지역은 합계 전체를 숨기고 있었습니다.

처음에는 음수를 제외하려 했습니다. Codex도 같은 방법을 제안했습니다. 코드를 바꾸기 전에 음수를 포함해 다시 계산해 보니 원본의 합계와 맞았습니다. 음수는 실제 차감분이라 제외하면 오히려 합계가 커졌습니다.

SQL과 React에서 차감분은 그대로 더하고 값이 없는 경우만 따로 처리했습니다. 같은 조건으로 다시 조회해 원본과 API 응답, 화면의 합계가 일치하는지 확인했습니다.

[코드를 고치기 전에 확인한 내용](https://paengnyeon.github.io/Paengnyeon/#ai-work)

## 유통 화면에서 맡은 일

제가 작성한 집계와 조회 코드를 두 프로젝트로 나눠 옮겼습니다. 두 저장소는 비공개입니다. 제목을 누르면 가상 데이터로 확인한 결과를 볼 수 있습니다.

### [유통 화면과 대시보드](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics)

같은 주차를 조회하면 포털의 표와 대시보드의 흐름도에 같은 비율이 나와야 합니다. 세 경로의 비율이 똑같을 때는 어느 경로를 33.4%로 표시할지 정해야 했습니다. 세 곳 모두 33.3%로 표시하면 합이 99.9%가 되기 때문입니다.

반올림 전 합계가 100%이고 중복 경로가 없을 때만 표시값을 조정했습니다. 오차가 같으면 도착지 이름이 가나다순으로 앞선 경로를 골랐습니다. Chrome에서 경로 10개를 대조한 결과, 두 화면의 비율이 모두 일치했습니다.

[지도와 표 전환, 설정 저장 테스트](https://paengnyeon.github.io/Paengnyeon/#verification) · [조회 조건과 CSV 104행 대조](https://paengnyeon.github.io/Paengnyeon/#csv-check)

### [지역별 수량 조회](https://paengnyeon.github.io/Paengnyeon/#regional-query)

Spring Boot에서 열 이름은 페이지마다 한 번만 보내고 각 행에는 열 번호와 값을 담았습니다. React에서 행을 복원할 때 값이 `null`인 열과 아예 빠진 열을 구분했습니다.

8건을 세 페이지로 나눠 받아 한 번에 조회한 결과와 대조했습니다. 7과 −7을 더한 합계는 0입니다. 수량이 빠져 합계를 알 수 없을 때는 표에 `—`를 표시하고 CSV의 해당 칸은 비웠습니다.

B 지역을 조회한 뒤 선택만 C 지역으로 바꾸고 파일을 내려받았습니다. CSV에는 표와 같은 B 지역 3건이 담겼습니다. 조회 버튼을 누른 뒤에야 표가 C 지역 2건으로 바뀌었습니다.

| 프로젝트 | 검증 환경 | 테스트 구성 | 통과 |
| --- | --- | --- | ---: |
| 유통 화면과 대시보드 | GitHub Actions | 프론트엔드 19건, 서버 23건, Chrome 8건 | 50건 |
| 지역별 수량 조회 | 로컬 | 프론트엔드 12건, 서버 18건, API 연동 1건 | 31건 |

## 모먹지 | React 프론트엔드

[팀 저장소](https://github.com/kanell0304/thein_teamProj) · [제가 수정한 드래그 처리 코드](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32) · [화면 보기](https://paengnyeon.github.io/Paengnyeon/#momeogji) · [프로젝트 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9)

채팅방에서 모임 장소를 정하는 서비스입니다. 카카오맵을 연동하고 모임 조건 입력부터 식당 투표, 결과 공지까지 구현했습니다.

지도를 보려고 설정 창을 아래로 끌었다가 놓으면 클릭까지 발생할 수 있습니다. 세로 이동 거리가 4px를 넘으면 드래그로 처리하고 뒤따르는 클릭을 무시했습니다. 창을 접으면 손잡이만 남고 그 뒤의 지도를 움직일 수 있습니다.

<details>
<summary>모임 조건 입력부터 투표까지 화면 보기</summary>

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 입력하고 식당을 선택하는 과정" width="100%">

</details>

## 그 밖의 공개 코드

| 프로젝트 | 제가 맡은 부분 |
| --- | --- |
| [Screen Guard](https://github.com/Paengnyeon/AgentScreenGuard/commit/4b856aa265b9b753a7e540317b57679e092425b9) | 원격에서 Ctrl을 놓아도 눌린 상태로 남는 오류 수정. 개인 포크의 작업 브랜치에서 좌우 Ctrl과 Alt를 로컬로 검증 |
| [Spring B](https://github.com/Paengnyeon/spring-shoppingmall-project/blob/main/B/src/main/webapp/WEB-INF/views/join.jsp) | 회원가입과 로그인 화면. 아이디가 중복되면 입력값을 유지하고 가입에 성공하면 로그인 화면으로 이동 |
| [Share Diary](https://github.com/Paengnyeon/jsp-share-diary-project/blob/master/shareDiary/src/main/webapp/index.jsp) | JSP 메인 화면과 공통 메뉴. 공개 일기와 게시판의 최근 글을 나눠 표시하고 사진이 없는 글에는 기본 이미지 적용 |

<details>
<summary>경력, 교육 및 팀 프로젝트 자료</summary>

**㈜티티엠소프트**　2026.08.01 ~ 현재<br>
공공기관 포털 3곳의 유통 화면과 조회 API 개발. MyBatis와 PostgreSQL로 집계 쿼리 수정 및 결과 검증. Python 예측 모델의 1차년도 성능 평가 완료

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
