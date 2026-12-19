# 박진원 | 풀스택 웹 개발자

조회 화면의 숫자가 원본과 맞는지 끝까지 확인합니다. 공공기관 포털 3곳에서 유통 화면과 조회 API를 맡았습니다. 한 곳은 담당 기능을 구현했고 두 곳은 개발 중입니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/) · [경력](https://paengnyeon.github.io/Paengnyeon/#experience) · [사용 기술](https://paengnyeon.github.io/Paengnyeon/#skills)

## 실무와 연구과제

| 맡은 일 | 구현과 검증 |
| --- | --- |
| [유통 현황 조회](https://paengnyeon.github.io/Paengnyeon/#distribution-analytics) | 합계가 0인 경우와 수량이 빠진 경우를 구분하고 [화면과 CSV의 조회 조건](https://paengnyeon.github.io/Paengnyeon/#csv-check)을 맞췄습니다. |
| [대시보드](https://paengnyeon.github.io/Paengnyeon/#verification) | 지도 두 개와 표에 서로 다른 지역이 보이던 문제를 고쳤습니다. 같은 요청의 결과가 모두 도착하면 화면을 바꿉니다. |
| [구매 위험 예측](https://paengnyeon.github.io/Paengnyeon/#research) | 가상 주문의 가격 상승을 예측한 결과, 가격 변화량만 쓴 기준값의 ROC-AUC가 XGBoost와 LightGBM보다 높았습니다. 가격 조건이 없어도 납기와 공급 위험을 조회할 수 있게 구현했습니다. |
| [부품 추천 평가](https://paengnyeon.github.io/Paengnyeon/#recommendation) | 중복 추천과 빈칸의 채점 기준을 검토했습니다. 평가할 질문을 바꿨을 때 점수가 달라진 이유를 시험 협의안에 정리했습니다. |

업무 코드는 비공개로 관리합니다. 위 링크에서는 가상 데이터로 재현한 화면과 결과를 볼 수 있습니다.

## 팀 프로젝트

- **[모먹지](https://github.com/kanell0304/thein_teamProj)** · 3인 팀에서 프론트엔드를 맡았습니다. [모임 설정과 식당 투표 화면](https://paengnyeon.github.io/Paengnyeon/#momeogji)
  - [재접속 시 개인 조건 입력 공지 복원](https://github.com/kanell0304/thein_teamProj/commit/93101f8a4df1c6d608fccada08ad94e6c4912c5c)
  - [새 모임 설정 취소 시 이전 투표 결과 복원](https://github.com/kanell0304/thein_teamProj/commit/d7b9b4e228576715fc10ef67a0e10549e18f07d6)
  - [설정 창을 끌었다 놓을 때 발생하던 클릭 처리](https://github.com/kanell0304/thein_teamProj/commit/a684b98f4194b7e81a443994c4945c5de4650b32)
- **[Spring B](https://github.com/joongang5/final-spring-b-team)** · 가구 쇼핑몰의 회원가입과 로그인 화면을 맡았습니다.

## AI로 코드를 검토한 사례

일부 지역의 합계가 비어 있어 처음에는 음수를 빼고 계산하려 했습니다. Codex도 같은 방법을 제안했습니다. 원본과 대조하니 음수는 실제 차감분이었습니다. [SQL과 화면 코드를 수정한 과정](https://paengnyeon.github.io/Paengnyeon/#ai-work)

<details>
<summary>모먹지 화면과 교육 이력</summary>

[모먹지 기획 및 개발 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9) · [교육 및 학력](https://paengnyeon.github.io/Paengnyeon/#education)

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지에서 모임 조건을 설정하고 식당을 고르는 과정" width="100%">

</details>
