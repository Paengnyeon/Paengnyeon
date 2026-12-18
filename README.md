# 박진원 | 풀스택 웹 개발자

React와 Spring Boot로 공공기관 포털의 유통 화면과 조회 API를 개발합니다. 연구과제에서는 Python으로 구매 위험 예측 모델을 비교하고 부품 추천 결과를 검토했습니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [경력](https://paengnyeon.github.io/Paengnyeon/#experience) · [사용 기술](https://paengnyeon.github.io/Paengnyeon/#skills)

## 실무와 연구과제

| 맡은 일 | 구현과 검증 |
| --- | --- |
| [유통 현황 조회](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) | 합계가 0인 경우와 수량이 빠진 경우를 구분하고 [화면과 CSV의 조회 조건](https://paengnyeon.github.io/Paengnyeon/#csv-check)을 맞췄습니다. |
| [대시보드](https://paengnyeon.github.io/Paengnyeon/#verification) | 지도 두 개와 표에 서로 다른 지역이 보이던 문제를 고쳤습니다. 같은 요청의 결과가 모두 도착하면 화면을 바꿉니다. |
| [구매 위험 예측](https://paengnyeon.github.io/Paengnyeon/#research) | XGBoost와 LightGBM을 비교했습니다. 가격 조건이 없어도 납기와 공급 위험을 조회할 수 있게 구현했습니다. |
| [부품 추천 평가](https://paengnyeon.github.io/Paengnyeon/#recommendation) | 중복 추천과 빈칸의 채점 기준을 검토했습니다. 평가할 질문을 바꿨을 때 점수가 달라진 이유를 시험 협의안에 정리했습니다. |

업무 코드는 비공개로 관리합니다. 위 링크에서는 가상 데이터로 재현한 화면과 결과를 볼 수 있습니다.

## 공개 코드

- **모먹지** · [설정 창을 끌었다 놓을 때 발생하던 클릭 처리](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32) · [React 화면과 투표 과정](https://paengnyeon.github.io/Paengnyeon/#momeogji)
- **Screen Guard** · [원격 연결에서 Ctrl 키가 눌린 채 남는 문제 수정](https://github.com/Paengnyeon/AgentScreenGuard/commit/4b856aa265b9b753a7e540317b57679e092425b9) · 개인 포크에서 로컬 검증
- **Spring B** · [아이디가 중복돼도 다른 가입 항목을 유지하는 코드](https://github.com/Paengnyeon/spring-shoppingmall-project/blob/main/B/src/main/webapp/WEB-INF/views/join.jsp)
- **Share Diary** · [JSP 메인 화면의 공개 일기와 게시글 목록](https://github.com/Paengnyeon/jsp-share-diary-project/blob/master/shareDiary/src/main/webapp/index.jsp)

## AI로 코드를 검토한 사례

일부 지역의 합계가 비어 있어 처음에는 음수를 빼고 계산하려 했습니다. Codex도 같은 방법을 제안했습니다. 원본과 대조하니 음수는 실제 차감분이었습니다. [SQL과 화면 코드를 수정한 과정](https://paengnyeon.github.io/Paengnyeon/#ai-work)

<details>
<summary>팀 프로젝트와 교육 자료</summary>

[모먹지 팀 저장소](https://github.com/kanell0304/thein_teamProj) · [기획 및 개발 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9) · [교육 및 학력](https://paengnyeon.github.io/Paengnyeon/#education)

[Spring B 데이터베이스 구조](https://raw.githubusercontent.com/Paengnyeon/spring-shoppingmall-project/main/assets/img/SpringB%20ERD.png) · [Share Diary 시스템 구성](https://raw.githubusercontent.com/Paengnyeon/jsp-share-diary-project/master/docs/share-diary/05_architecture.png)

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 설정하고 식당을 고르는 과정" width="100%">

</details>
