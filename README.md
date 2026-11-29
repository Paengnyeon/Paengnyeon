# 박진원

공공 SI 프로젝트에서 화면 정의와 웹 개발을 담당하는 개발자입니다.
고객 요구사항을 조회 조건과 화면 구성으로 구체화하고, 설계 산출물 작성과 수정 요청에 대응합니다.
시스템 운영·기술지원 경험과 Java / Spring, React 팀 프로젝트 경험을 바탕으로 사용자 업무 흐름을 이해하며 개발합니다.

[포트폴리오](https://paengnyeon.github.io/Paengnyeon/)

---

## 경력

### ㈜티티엠소프트 · 사원

**2026.08.01 ~ 현재 | 공공기관 석유통합관제시스템 구축 · 유통 파트**

- 상황판·내부포털·대국민포털의 담당 화면 및 기능 개발
- 유통종합현황의 통계·상세 목록, 공급·판매 검색 조건 검토
- 유가보조금 비교·월별 통계, 탱크로리 차량 조회 요구사항 정리
- 화면설계서(PPT·HTML), 기능목록, 인터페이스설계서, 프로그램명세서 작성·수정
- 고객 요구사항 변경 및 QA·감리 관련 수정 요청 대응
- 담당 작업의 진행 현황과 개발 이슈 공유

**개발 현황**

- 상황판: 담당 화면 및 기능 개발 완료
- 내부포털: 유통 파트 화면 정의 및 개발 진행 중
- 대국민포털: 담당 영역 개발 진행 중

업무 시스템의 실제 화면, 데이터, DB 구조와 소스 코드는 공개하지 않습니다.

### 디엔시티㈜ · 기술연구소 연구원

**2022.11.03 ~ 2023.06.02**

- 제지공장 차량 계근·MW 수분측정 시스템 운영 및 고객사 원격·현장 기술지원
- 측정 데이터 조회, 검수표 출력 및 사용 문의 대응
- 계근 데이터 동기화와 확정 수분율 계산의 데이터 흐름 확인
- 공급망 관리 테이블 작성, ERP 연동 데이터 구조 검토 및 관련 부서 협의 지원
- 깨끗한나라 청주공장 수분측정 시스템 도입 프로젝트 참여

---

## 프로젝트

### 모먹지(Momeogji) · 교육 팀 프로젝트

모임 조건 입력부터 음식점 추천, 후보 투표와 최종 공지까지 이어지는 서비스입니다.
서울시·KORFIN(THEIN) 핀테크 교육 팀 프로젝트에서 **React 기반 프론트엔드 화면 구성·구현**을 맡았습니다.

**담당 기능**

- 채팅방 내 기능 제안 및 모임 조건 설정 화면 구성
- 날짜·시간·장소·인원·목적·음식 선호의 단계별 입력 화면 구현
- 단계별 입력값과 진행 상태를 관리하는 화면 흐름 구성
- 카카오맵을 활용한 장소 검색·지도 확인 화면 구성
- 음식점 후보와 추천 이유를 보여주는 결과 카드 UI 구성
- 음식점 후보 투표·재추천 및 최종 약속 공지 화면 구성
- 공통 컴포넌트와 화면 전환 흐름 정리

**기술 구성**

- 담당 화면: React, Vite, JavaScript, HTML, CSS
- 프로젝트 구성: Spring Boot, PostgreSQL
- 화면 연계: Kakao Map
- 협업: Git / GitHub

**주요 화면**

<img src="docs/momeogji/momeogji_ui_flow.png" alt="모먹지 주요 화면 전체 흐름" width="100%">

**개발 경험**

여러 단계에서 입력한 값과 진행 상태를 관리하고, 장소 확인부터 추천 결과·투표·최종 공지까지 이어지는 화면을 구성했습니다.
공통 컴포넌트를 활용해 반복되는 UI와 화면 전환 흐름을 정리했습니다.

[팀 저장소](https://github.com/kanell0304/thein_teamProj) · [프로젝트 문서](https://app.notion.com/p/39cdb803401e80439ff5ebceceaffdc9)

### Share Diary · 5인 팀 프로젝트

개인·공유·교환 일기와 게시판을 갖춘 JSP/Servlet 기반 웹 프로젝트입니다.

**담당 기능**

- 로그인 및 DB·세션 연동 관련 화면·서버 기능 구현
- 메인 화면과 공통 레이아웃 구성 및 CSS 작업
- JSP 페이지 간 이동 경로 정리
- 배너·메뉴·내비게이션 구성
- Figma를 활용한 공통 UI 디자인

**프로젝트 기술**

Java, JSP / Servlet, JavaScript, HTML / CSS, MariaDB, JDBC, JSTL, Apache Tomcat

**Architecture**

<img src="https://raw.githubusercontent.com/Paengnyeon/jsp-share-diary-project/master/docs/share-diary/05_architecture.png" alt="Share Diary Architecture" width="100%">

[저장소](https://github.com/Paengnyeon/jsp-share-diary-project)

### Spring B · 가구 쇼핑몰 / 5인 팀 프로젝트

회원가입·로그인, 상품 조회·주문 흐름을 갖춘 Spring MVC 기반 온라인 가구 쇼핑몰입니다.

**담당 기능**

- 로그인·회원가입 화면 구성 및 스타일 조정
- Ajax를 활용한 아이디 중복 확인 기능 구현
- 로그인 처리 및 세션 기반 로그인 상태 유지 기능 구현 참여
- 회원 정보 DB 연동과 Controller·Service·DAO·Mapper 연결 흐름 확인
- 인증 상태에 따른 페이지 이동 구조 구성

**프로젝트 기술**

Java, Spring MVC, JSP / Servlet, MyBatis, MariaDB, JavaScript, jQuery, Ajax, HTML / CSS, Apache Tomcat

**문제 해결 경험**

Ajax 처리 중 버튼을 누르면 폼이 바로 전송되는 문제를 확인했습니다.
버튼의 기본 동작, JavaScript 함수 호출과 Ajax 요청 흐름을 점검하고 수정·테스트를 반복했습니다.

**Architecture / ERD**

<img src="https://raw.githubusercontent.com/Paengnyeon/spring-shoppingmall-project/main/assets/img/SpringB%20ERD.png" alt="Spring Shopping Mall ERD" width="100%">

[저장소](https://github.com/Paengnyeon/spring-shoppingmall-project)

---

## 기술 활용 경험

| 기술 | 활용 경험 |
| --- | --- |
| React · JavaScript · Vite | 모먹지 단계별 입력, 지도 확인, 추천 결과·투표 UI 및 화면 상태 관리 |
| Java · JSP · Spring MVC | 교육 프로젝트 로그인·회원가입, Ajax 중복 확인 및 세션 흐름 |
| HTML · CSS · Figma | 프로젝트 화면 구성, 공통 레이아웃과 UI 스타일 작업 |
| MariaDB · Git / GitHub | 교육 프로젝트 회원 데이터 연동 및 팀 소스 관리 |

---

## 학력 및 교육

| 기간 | 과정 |
| --- | --- |
| 2026.11.26 | Claude Academy — AI Fluency: Framework and foundations 수료 배지 발급 |
| 2026.04.30 ~ 2026.07.31 | 한국핀테크산업협회(KORFIN), 서울시 매력일자리 AI 활용 웹퍼블리셔 & UI개발 과정 · 480시간 |
| 2021.05.17 ~ 2021.11.02 | 중앙정보기술인재개발원, 디지털 데이터융합 JAVA응용 SW개발자 전문과정 · 900시간 |
| 2014.03 ~ 2019.02 | 동원대학교 컴퓨터정보과 졸업 · 전문학사 |

