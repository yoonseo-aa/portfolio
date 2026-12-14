<template>
<header><nav><a href="#top" class="brand">YS<span>.</span></a><a href="#work">실무 경력</a><a href="#projects">프로젝트</a><a href="#profile">기술·이력</a><a href="mailto:yoonseo0084@gmail.com">이메일 ↗</a></nav></header>
<main id="top">
<section class="hero">
<div><small>BACKEND DEVELOPER</small>
<h1>데이터 흐름과 안정성을<br>고민하는 백엔드 개발자<br><span>이윤서</span></h1>
<p>300여 고객사의 요청을 관리하는 B2B 플랫폼을 개발했습니다.<br>최근에는 결제 승인부터 청구·환급까지 이어지는 처리 과정을 설계했습니다.</p>
<div class="links"><a href="#projects">프로젝트 보기 ↓</a><a href="https://github.com/yoonseo-aa">GitHub ↗</a><a href="https://velog.io/@yoonseo0083">Velog ↗</a></div></div>
<img src="/p1.webp" alt="이윤서 프로필">
</section>
<section id="work"><small>01 / EXPERIENCE</small><h2>실무 경력</h2>
<h3>㈜아이디 <em>웹개발팀 연구원 · 2023.12 – 2025.04</em></h3>
<div class="grid">
<div><strong>01</strong><h4>폐쇄망 데이터 연동</h4><b>문제</b><p>폐쇄망의 조직·회계 데이터를 외부 시스템으로 옮길 때 두 시스템의 데이터 구조가 달랐습니다.</p><b>구현</b><p>인증서 기반 암호화 통신을 적용하고 스키마에 맞춰 데이터를 정제·변환하는 ETL을 구현했습니다.</p><span>수동 데이터 이관 자동화</span></div>
<div><strong>02</strong><h4>B2B 운영 플랫폼</h4><b>문제</b><p>관공서 약 60곳을 포함한 300여 고객사의 요청별 담당자와 처리 이력을 추적해야 했습니다.</p><b>구현</b><p>접수부터 담당자 배정·재배정까지 이력을 관리하고 역할별 대시보드와 협업 기능을 개발했습니다.</p><span>PDF·Excel 월간 보고서 자동 생성</span></div>
<div><strong>03</strong><h4>강진군청 홈페이지 개편</h4><b>문제</b><p>기존 메뉴 구조를 개선하고 웹 접근성과 브라우저 호환성을 함께 고려해야 했습니다.</p><b>구현</b><p>정보 구조를 재설계하고 여러 화면에서 일관되게 사용할 템플릿과 공통 컴포넌트를 설계했습니다.</p><span>PHP · Python · jQuery · MySQL · Apache</span></div>
</div>
<details><summary>동적 게시판 시스템</summary><p>관리자가 유형과 필드를 정의하면 런타임에 테이블을 생성하고 JdbcTemplate 기반 동적 SQL로 데이터를 처리합니다. 목록·상세·작성 화면은 테마 컴포넌트를 조합해 라우터와 빌드 설정을 변경하지 않고 게시판 유형을 추가할 수 있게 했습니다.</p></details>
<details><summary>Redis Streams 기반 감사 로그 처리</summary><p>로그인·데이터 변경·권한 변경 이벤트를 Redis Streams에 적재하고 별도 소비자가 검색 가능한 형태로 저장하도록 구현했습니다. 최대 300명의 가상 사용자를 설정한 k6 부하 테스트에서 API p95 응답 시간 증가폭은 5ms 이내였습니다.</p></details>
<h3>㈜유니컴퍼니 <em>사원 · 2022.08 – 2023.02</em></h3><p>ERP와 연동되는 MES·WMS에서 입출고, 생산계획, 품질검사 화면을 개발하고 연동 데이터가 화면에 정확히 반영되는지 확인했습니다.</p></section>
<section id="projects"><small>02 / PROJECTS</small><h2>팀 프로젝트</h2>
<article><figure><img src="/p6.webp" alt="YAMU 카드 혜택 앱"></figure>
<div><em>2026.10.13 – 11.18 · 6인 · 백엔드</em><h3>YAMU</h3><b>카드 혜택 추천 및 모의 결제 서비스</b><p>통합 바코드와 POS 연동부터 승인·취소, 청구·환급까지 담당했습니다. 앱 화면과 카드 추천은 팀원이 개발했습니다.</p>
<span>동시 승인 요청 5건 중 1건만 성공 · 통합 테스트</span>
<details><summary>중복 승인 방지와 출금 결과 복구</summary><p>멱등 키와 요청 지문으로 재전송을 판별했습니다. 서로 다른 키로 동시에 승인할 때는 DB 유니크 제약과 낙관적 잠금, Redis 잠금으로 충돌을 제어했습니다.</p><p>출금 전 요청 번호를 저장하고 응답이 끊기면 거래 태그와 금액을 대조했습니다. 일치하면 승인을 확정하고 조회가 불완전하면 판단을 보류했습니다. 같은 키로 5회 재요청한 테스트에서도 승인은 한 번만 확정됐습니다.</p><b>회고</b><p>청구 상태별 취소와 환급 경로의 자동 검증을 확대하고 처리량과 지연 시간을 측정할 계획입니다.</p></details></div></article>
<article><figure><img class="wide" src="/p10.webp" alt="GitJob 로그인 화면"></figure><div><em>2026.08.25 – 09.28 · 6인 · 백엔드</em><h3>GitJob</h3><b>GitHub 저장소 분석 및 채용 수요 비교 서비스</b><p>GitHub OAuth2 로그인과 JWT 쿠키 인증, 분석 요청·상태·이력 API를 구현했습니다. 분석 워커를 담당한 팀원과 결과 전달 방식을 조율했습니다.</p><span>분석 상태 5종으로 통일 · SSAFY 프로젝트 우수상</span>
<details><summary>분석 진행 상태와 폴링 종료 기준</summary><p>워커가 새로운 상태를 저장하면 화면이 반복 조회를 멈추지 못했습니다. DB 원본은 유지하고 API에서 대기·진행·완료·부분 완료·실패로 변환했습니다. 종료 시 pollAfterSeconds에 null을 반환해 조회를 멈추게 했습니다.</p><b>회고</b><p>다음 연동에서는 개발 초기에 상태별 응답을 합의하고 종료 조건을 연동 테스트에 포함하겠습니다.</p></details></div></article>
<article><figure><img src="/p24.webp" alt="프로젝트 피드"><img src="/p25.webp" alt="활동 프로필"><img src="/p26.webp" alt="게시글"></figure><div><em>2026.07.16 – 08.10 · 6인 · 백엔드</em><h3>Hello World</h3><b>개발 프로젝트 공유 커뮤니티</b><p>Redis Lua로 좋아요 상태와 개수를 한 번에 변경하고 Docker와 Jenkins로 배포를 자동화했습니다. STOMP·MinIO 초기화 오류와 배포 직후 발생한 502 오류를 해결했습니다.</p><span>좋아요 저장과 집계에 단일 트랜잭션 적용</span>
<details><summary>트랜잭션 누락과 배포 장애 해결</summary><p>같은 클래스 안에서 메서드를 호출해 Spring 프록시를 거치지 않는 문제를 확인했습니다. DB 저장 로직을 별도 빈으로 분리해 좋아요 추가와 개수 갱신을 한 트랜잭션으로 묶었습니다.</p><p>502 오류는 SQS 큐 생성 권한 부족으로 앱이 기동하지 못한 것이 원인이었습니다. 리스너를 기본 비활성화하고 이벤트 발행 실패 시 DB에 동기 반영하도록 변경했습니다.</p><b>회고</b><p>외부 연동이 실패해도 핵심 기능이 동작하는지 배포 전에 점검할 필요를 느꼈습니다.</p></details></div></article></section>
<section id="profile"><small>03 / PROFILE</small><h2>기술과 이력</h2>
<div class="bio"><div><h4>기술</h4><b>Java · Spring Boot · Spring Security</b><p>결제 처리와 OAuth2 인증, 상태 조회 API</p><b>JPA · MyBatis · MySQL · PostgreSQL</b><p>원장 갱신, 낙관적 잠금과 분석 이력 관리</p><b>Redis · Docker · Jenkins</b><p>멱등 키 관리, Lua 스크립트와 배포 자동화</p></div>
<div><h4>교육 및 학력</h4><p>2026.01 – 11　삼성 청년 SW·AI 아카데미 15기<br>2022.02 – 07　스마트인재개발원<br>순천대학교 중어중문학과 · 경영학 복수전공</p><h4>자격 및 수상</h4><p>정보처리기사 · SQLD · 컴퓨터활용능력 1급<br>2026　SSAFY 프로젝트 우수상 · GitJob<br>2022　AI Hub 해커톤 장려상</p></div></div></section>
<footer><a href="mailto:yoonseo0084@gmail.com">yoonseo0084@gmail.com ↗</a><a href="#top">맨 위로 ↑</a></footer>
</main>
</template>
