# 조문희 | 신입 백엔드 개발자

Java와 Spring Boot로 서비스를 구현하고, 데이터베이스와 트랜잭션까지 살펴 안정적인 백엔드를 만드는 개발자입니다. 기능을 나열하기보다 문제를 어떻게 재현하고 해결했는지, 제가 맡은 부분과 결과를 구분해 기록합니다.

[🌐 포트폴리오](https://munhee777.github.io) · [GitHub 저장소](https://github.com/munhee777?tab=repositories) · [Velog](https://velog.io/@velog_mh)

## 기술 스택

**Backend**
<br><img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=OpenJDK&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=Spring%20Boot&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=Spring%20Security&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=flat-square&logo=Hibernate&logoColor=white"/>

**Data**
<br><img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=databricks&logoColor=white"/> <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=Oracle&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=Redis&logoColor=white"/>

**Supporting**
<br><img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=React&logoColor=black"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=Spring&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=GitHub%20Actions&logoColor=white"/>

## 프로젝트

### [제주 야호 | 숙소 예약 및 관광 큐레이션](https://github.com/munhee777/jeju-yaho)

제주 숙소 예약과 주변 관광 정보를 제공하는 팀 프로젝트입니다. 현재 코드 기준 기술은 Java 21, Spring Boot 4.1, Oracle, JPA, QueryDSL, Redis/Redisson, Spring AI, Testcontainers입니다.

**제가 담당한 백엔드**
- 호스트·예약 도메인의 핵심 REST API
- 카카오 OAuth2/JWT, 이메일 인증 기반 비밀번호 재설정
- Redisson 분산 락을 활용한 예약 동시성 제어
- AI 챗봇 및 가상결제 구현
- 숙소 대량 삭제 쿼리 개선, 메인페이지 조회성능 개선

**팀 프로젝트 이후 개인 리팩토링**
- **예약 동시성:** 분산 락이 있어도 초과 판매가 나는 상황을 재현해, 락 자동 연장(watchdog)과 DB 조건부 UPDATE로 수정. 재고 10개에 동시 1,000건을 보낸 로컬 측정에서 초과 판매가 처리 지연 시 10건, 락 우회 시 745건에서 모두 0건으로 감소
- **결제·캐시 정합성:** 결제 전 재고 선점, 서버 금액 검증, 환불 정책을 적용하고, 예약 후에도 목록에 예전 재고가 보이던 캐시 문제 해결
- **AI 챗봇:** Spring AI Tool Calling으로 전환해 고정 답변 대신 DB의 숙소·재고를 조회해 답변
- **보안·테스트:** 액세스 토큰은 메모리에, 리프레시 토큰은 HttpOnly 쿠키로 보관하고 로그아웃 시 폐기. Testcontainers(Oracle·Redis) 통합 테스트 구성

**팀에서 함께 구현한 기능**에는 React 기반 화면, 지도·관광 큐레이션, 날씨, 리뷰 등이 있습니다. 팀 전체 기능을 개인 기여와 구분해 적었습니다.

[ERD · 제안서 · 발표 자료](https://github.com/munhee777/jeju-yaho/tree/develop/docs) · [시연 영상](https://drive.google.com/file/d/1aLvJOjhpbnPIAw_CgQL5NRQCfP8i47C7/view?usp=share_link)

### [CineHub | 영화 커뮤니티](https://github.com/munhee777/cinehub)

첫 팀 프로젝트를 진행하며 게시판 CRUD 중심의 백엔드 기능과 REST API를 구현했습니다. JDBC 연결 기반과 DAO에서 SQL CRUD를 다루며 요청과 데이터 처리 흐름을 익혔습니다. 


## 학력 및 자격

- 한국방송통신대학교 컴퓨터과학과 졸업
- SQLD · 리눅스마스터 2급
- Oracle DBA 과정 수료
- Spring AI 기반 멀티 에이전트 서비스 개발 과정 수강 중
