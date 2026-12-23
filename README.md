<div align="center">

# 이건희 · Leegonehee

**Java & Spring Boot 개발자**

기능을 변경할 때 다른 기능에 미치는 영향까지 살핍니다.  
최근에는 스터디 모집 서비스에서 동시 신청이 몰려도 정원을 지키는 방법을 공부하고 있습니다.

[![Email](https://img.shields.io/badge/Email-goenhee02%40gmail.com-316B68?style=flat-square)](mailto:goenhee02@gmail.com)

[프로젝트](#projects) · [기술](#skills) · [교육 및 수상](#education) · [자격증](#certifications)

</div>

## Projects

### 01　GrimGate · 공포 방탈출 예약 플랫폼

**2026.05 – 06**　/　4인 팀 · 팀장 및 백엔드　/　**데브코스 최우수팀**

여러 업체의 공포 방탈출 테마를 한곳에서 비교하고 예약하거나 함께 갈 사람을 찾는 서비스입니다.

<img width="100%" alt="GrimGate 서비스 화면" src="https://github.com/user-attachments/assets/d8aabaa3-bc5d-4069-ad6d-a565bd7b66de" />

`Java` `Spring Boot` `Spring Data JPA` `MySQL`

| 관심사 | 직접 맡은 작업 |
| :--- | :--- |
| 조회 성능 | 마이페이지 후기 조회에서 N+1 문제를 확인하고 Fetch Join을 적용해 SQL 실행 횟수를 **30회 이상에서 5회로** 줄였습니다. |
| 접근 권한 | 사업자가 본인 지점의 테마만 수정·삭제할 수 있도록 소속 지점을 검증했습니다. |
| API 설계 | 상세 화면에서 지점 ID를 바로 얻기 어려워 프론트엔드 담당자와 테마 ID로 위치를 조회하는 방식을 협의했습니다. |

### 02　Career Dungeon · AI 모의 면접 서비스

**2026.07**　/　4인 팀 · 백엔드　/　인턴 프로젝트

업로드한 이력서를 바탕으로 면접 질문을 받고 답변에 대한 평가를 확인하는 서비스입니다.
<img width="1919" height="821" alt="image16" src="https://github.com/user-attachments/assets/af54775a-d51d-4c4e-a528-0e5b86f0f487" />

`Java 17` `Spring Boot` `PDFBox` `Flyway`

- **비동기 처리** — 이력서를 업로드하면 처리 중 상태로 저장하고, PDF 텍스트 추출은 별도 작업으로 분리했습니다.
- **삭제 정책** — 삭제한 이력서 ID로 면접 생성을 요청하는 사례를 팀에 공유했습니다. 면접 담당자와 삭제되지 않은 본인 이력서만 조회하도록 검증 기준을 정했습니다.

### 03　MoIt · 스터디 및 프로젝트 팀원 모집

**2026.12 – 현재**　/　개인 프로젝트 · 개발 중

관심 분야와 모집 상태를 기준으로 참여할 스터디나 프로젝트를 찾는 서비스입니다.

<img width="100%" alt="MoIt 서비스 화면" src="https://github.com/user-attachments/assets/63ce2236-62e0-4bb2-9df7-310509af5cd5" />

`Java` `Spring Boot` `Spring Data JPA` `MySQL`

**현재 작업** · 모집글 등록·조회·수정과 작성자 권한 검증을 구현하고 있습니다.

**검증 계획** · 한 자리가 남았을 때 여러 명이 동시에 신청해도 한 명만 승인되는지 확인할 예정입니다. 잠금 방식별 처리량과 응답 시간을 비교하고, 모집 마감 일괄 처리와 검색 인덱스의 효과도 측정할 계획입니다.

<details>
<summary><strong>이전 프로젝트 4개 더 보기</strong></summary>

| 프로젝트 | 담당 내용 |
| :--- | :--- |
| **PICKKASSO** · 2026 | 스냅 작가 매칭 서비스에서 회원가입, 로그인, 카카오 인증 및 임시 비밀번호 발급 시 이메일 일치 검증 구현 |
| **AI 인테리어 추천** · 2024 | 사진 기반 인테리어 추천 웹 서비스의 프론트엔드 개발 · 교내 대회 은상 |
| **강원도 관광 안내** · 2023 | 강원도 관광지를 소개하는 웹사이트 제작 |
| **3D 좌표 변환** · 2023 | Python과 행렬 연산으로 이동·회전·확대 및 축소·전단 변환 시각화 |

</details>

## Skills

**Backend**  
![Java](https://img.shields.io/badge/Java-25465A?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-316B68?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-316B68?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/Spring_Data_JPA-316B68?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-25465A?style=flat-square&logo=mysql&logoColor=white)

**Frontend**　`JavaScript` `React` `Next.js` `HTML` `CSS`  
**Tools**　　　 `Git` `GitHub` `Figma` `VS Code`

## Education

| 기간 | 교육 및 수상 |
| :--- | :--- |
| 2026.01 – 07 | **프로그래머스 데브코스** 백엔드 과정 수료 · 최종 프로젝트 11개 팀 중 최우수팀 선정 |
| 2023.03 – 2026.08 | **한림대학교** 소프트웨어학부 졸업 · 캡스톤 프로젝트 교내 대회 은상 |
| 2020.03 – 2023.01 | **한림성심대학교** 전기정보과 졸업 |

## Certifications

| 취득일 | 자격증 | 시행처 |
| :--- | :--- | :--- |
| 2022.06 | 네트워크관리사 2급 | ICQA |
| 2020.12 | MOS · Word, Excel, Access | YBM |
| 2020.11 | 제한무선통신사 | KCA |
| 2020.02 | PC정비사 2급 | ICQA |
