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
<ul aria-label="주요 업무" style="padding-left:1.25em;line-height:1.95;margin:12px 0 30px">
<li>공공기관·기업 웹서비스 개발 및 운영, <strong>1,000건 이상의 기능 개선 및 유지보수</strong></li>
<li><strong>300여 고객사 대상 B2B 통합 유지관리 플랫폼</strong> 개발</li>
<li>동적 게시판 시스템 및 CMS 기능 고도화</li>
<li>인증서 기반 폐쇄망 데이터 연계 및 ETL 자동화</li>
<li>Elasticsearch 기반 통합 검색 및 Redis Streams 기반 감사 로그 시스템 구현</li>
</ul>
<h4>주요 프로젝트</h4>
<details><summary>동적 게시판 시스템 개발</summary><p>관리자가 유형과 필드를 정의하면 런타임에 테이블을 생성하고 JdbcTemplate 기반 동적 SQL로 데이터를 처리합니다. 목록·상세·작성 화면은 테마 컴포넌트를 조합해 라우터와 빌드 설정을 변경하지 않고 게시판 유형을 추가할 수 있게 했습니다.</p></details>
<details><summary>Redis Streams 기반 비동기 감사 로그 처리</summary><p>로그인·데이터 변경·권한 변경 이벤트를 Redis Streams에 적재하고 별도 소비자가 검색 가능한 형태로 저장하도록 구현했습니다. 최대 300명의 가상 사용자를 설정한 k6 부하 테스트에서 API p95 응답 시간 증가폭은 5ms 이내였습니다.</p></details>
<details><summary>폐쇄망 데이터 연계 및 자동화</summary><p>폐쇄망의 조직·회계 데이터를 외부 시스템으로 옮길 때 두 시스템의 데이터 구조가 달랐습니다. 인증서 기반 암호화 통신을 적용하고 대상 시스템의 스키마에 맞춰 데이터를 정제·변환하는 ETL을 구현해 수동 이관 작업을 자동화했습니다.</p></details>
<details><summary>B2B 통합 유지관리 플랫폼 개발</summary><p>공공기관 약 60곳을 포함한 300여 고객사의 요청을 접수하고 담당자 배정·재배정 이력을 추적할 수 있도록 구현했습니다. 역할별 대시보드와 협업 기능을 개발하고 월간 보고서를 PDF와 Excel로 자동 생성하도록 했습니다.</p></details>
<details><summary>강진군청 홈페이지 개편</summary><p>웹 접근성과 브라우저 호환성을 고려해 메뉴와 정보 구조를 재설계하고, 여러 화면에서 일관되게 사용할 템플릿과 공통 컴포넌트를 설계했습니다.</p><p>PHP · Python · jQuery · MySQL · Apache</p></details>
<h3>㈜유니컴퍼니 <em>사원 · 2022.08 – 2023.02</em></h3>
<ul aria-label="주요 업무" style="padding-left:1.25em;line-height:1.95;margin:12px 0 30px">
<li>ERP 연동 바코드 기반 <strong>통합 생산·물류 관리 시스템(MES/WMS) 구축</strong></li>
<li>입출고·생산계획·품질검사 관리 화면 개발 및 데이터 시각화</li>
<li>ERP 연동 데이터 정합성 검증</li>
<li><strong>데이터 수집·정제·라벨링 및 데이터베이스 구축</strong></li>
</ul>
</section>
<section id="projects"><small>02 / PROJECTS</small><h2>팀 프로젝트</h2>
<article><figure><img src="/p6.webp" alt="YAMU 카드 혜택 앱"></figure>
<div><em>2026.10.13 – 11.18 · 6인 · 백엔드</em><h3>YAMU</h3><b>카드 혜택 추천 및 모의 결제 서비스</b><p>통합 바코드와 POS 연동부터 승인·취소, 청구·환급까지 담당했습니다. 가장 큰 과제는 동시 요청을 제어하고 실제 출금 내역과 결제 기록을 일치시키는 일이었습니다. DB 트랜잭션만으로는 Redis의 바코드 상태와 외부 금융 API의 출금 결과를 함께 되돌릴 수 없어 단계별로 처리 방식을 나눴습니다.</p>
<span>동시성 제어를 통한 중복 결제 방지 및 데이터 정합성 검증</span>
</div><div class="cases"><h4>트러블슈팅</h4>
<details open>
<summary>동시 스캔과 중복 승인 요청을 단계별로 제어</summary>
<dl>
<dt>문제와 원인</dt><dd>바코드 조회와 상태 변경 사이에 다른 스캔 요청이 들어오면 두 요청 모두 같은 바코드를 사용 가능하다고 판단할 수 있었습니다. 승인 단계에서는 서로 다른 멱등 키로 요청이 들어오면 키 비교만으로 중복 승인을 막기 어려웠습니다.</dd>
<dt>해결 과정</dt><dd>Redis Lua 스크립트로 바코드의 상태와 유효기간을 확인한 뒤 스캔 상태로 바꾸는 작업을 원자적으로 처리했습니다. POS 재전송은 멱등 키와 요청 지문으로 판별하고 DB 유니크 제약으로 중복 생성을 막았습니다. 같은 결제에 대한 동시 승인은 Redis 잠금과 JPA 낙관적 락(@Version)으로 제어했습니다.</dd>
<dt>검증 결과</dt><dd>통합 테스트에서 서로 다른 키로 승인 요청 5건을 동시에 보내자 1건만 성공하고 4건은 충돌 응답을 받았습니다. 바코드 동시 발급 10건 중 유효한 코드는 1개만 남았습니다. 같은 바코드를 10개 스레드가 동시에 스캔할 때도 1건만 성공해야 한다는 테스트를 작성했습니다.</dd>
</dl>
</details>
<details open>
<summary>금융 API 응답 유실 시 거래 내역으로 결제 결과 복구</summary>
<dl>
<dt>문제와 원인</dt><dd>실제 출금이 끝나도 응답이 도착하지 않을 수 있습니다. 이때 재출금하면 이중 출금이 발생하고 실패로 확정하면 원장에 거래가 누락됩니다.</dd>
<dt>해결 과정</dt><dd>출금 전에 요청 번호를 DB에 저장했습니다. 응답이 없으면 거래 내역에서 결제별 태그와 금액을 대조해 일치할 때만 승인했습니다. 조회가 완전하고 30초가 지나도 태그가 없으면 거절하고, 금액이 다르거나 조회가 불완전하면 판단을 보류했습니다.</dd>
<dt>결과</dt><dd>같은 키로 5회 재요청한 복구 테스트에서 승인은 한 번만 확정됐습니다.</dd>
</dl>
</details>
<details open>
<summary>취소 시점에 따른 청구·환급 처리</summary>
<dl>
<dt>문제와 원인</dt><dd>청구 확정 전과 납부 후에 같은 취소 로직을 적용하면 이미 납부한 금액을 환급해야 하는 거래가 누락될 수 있습니다.</dd>
<dt>해결 과정</dt><dd>확정 전에는 청구 항목에서 제외하고 확정 후에는 환급 대기로 전환했습니다. 납부가 끝난 건은 취소일로부터 3영업일 뒤에 환급하도록 일정을 등록했습니다.</dd>
<dt>결과</dt><dd>청구서, 회차, 환급 순으로 잠금을 획득하고 JobLocks로 정기 작업의 중복 실행을 방지했습니다.</dd>
</dl>
</details>
<p class="review"><b>회고</b> 청구 상태별 취소와 환급 경로의 자동 검증을 확대하고 처리량과 지연 시간을 측정할 계획입니다.</p></div></article>
<article><figure><img class="wide" src="/p10.webp" alt="GitJob 로그인 화면"></figure><div><em>2026.08.25 – 09.28 · 6인 · 백엔드</em><h3>GitJob</h3><b>GitHub 저장소 분석 및 채용 수요 비교 서비스</b><p>GitHub OAuth2 로그인과 JWT 쿠키 인증, 분석 요청·상태·이력 API를 구현했습니다. 프론트엔드 공통 API 호출 모듈과 응답 타입을 정의하고 Kafka·HDFS·Spark 상태 지표를 운영 화면에 연동했습니다.</p><span>분석 상태 5종으로 통일 · SSAFY 프로젝트 우수상</span>
</div><div class="cases"><h4>트러블슈팅</h4>
<details open>
<summary>분석이 끝나도 화면에서 상태 조회가 계속되는 문제</summary>
<dl>
<dt>문제와 원인</dt><dd>분석 워커가 API 명세에 없는 상태를 저장하면 화면에서 분석이 진행 중인지, 일부만 완료됐는지 판단할 수 없었습니다. 폴링도 제때 종료되지 않았습니다.</dd>
<dt>해결 과정</dt><dd>DB 원본을 유지한 채 API 응답을 대기·진행·완료·부분 완료·실패로 통일했습니다. 수집과 분석, 호출 제한 상태는 진행 중으로 묶고 처리 건수를 함께 반환했습니다. 취소와 알 수 없는 상태는 실패로 처리했습니다.</dd>
<dt>결과</dt><dd>종료 상태에서는 pollAfterSeconds를 null로 반환해 추가 조회를 멈추도록 했습니다. 배치 분석에도 같은 응답 규칙을 적용했습니다.</dd>
</dl>
</details>
<p class="review"><b>회고</b> 다음 연동에서는 개발 초기에 상태별 응답을 합의하고 종료 조건을 연동 테스트에 포함하겠습니다.</p></div></article>
<article><figure><img src="/p24.webp" alt="프로젝트 피드"><img src="/p25.webp" alt="활동 프로필"><img src="/p26.webp" alt="게시글"></figure><div><em>2026.07.16 – 08.10 · 6인 · 백엔드</em><h3>Hello World</h3><b>개발 프로젝트 공유 커뮤니티</b><p>Redis Lua로 좋아요 상태와 개수를 한 번에 변경하고 Docker와 Jenkins로 배포를 자동화했습니다. STOMP·MinIO 초기화 오류와 배포 직후 발생한 502 오류를 해결했습니다.</p><span>좋아요 저장과 집계에 단일 트랜잭션 적용</span>
</div><div class="cases"><h4>트러블슈팅</h4>
<details open>
<summary>배포 직후 앱 재시작 반복과 API 502 오류</summary>
<dl>
<dt>문제와 원인</dt><dd>기동 로그에서 SQS 리스너가 큐 생성 권한 부족으로 403 응답을 받은 것을 확인했습니다. 백엔드가 기동하지 못해 Nginx에서 502 오류가 발생했습니다.</dd>
<dt>해결 과정</dt><dd>리스너를 기본 비활성화하고 도메인별로 켜고 끌 수 있게 설정을 분리했습니다.</dd>
<dt>결과</dt><dd>이벤트 발행이 실패하면 관계형 DB에 동기 방식으로 저장하도록 대체 경로를 마련했습니다.</dd>
</dl>
</details>
<details open>
<summary>GitHub 활동 이력 조회 실패</summary>
<dl>
<dt>문제와 원인</dt><dd>GraphQL로 366일치 활동을 한 번에 조회하면서 요청 기간 상한을 초과했습니다. 날짜 형식이 잘못된 요청도 있었습니다.</dd>
<dt>해결 과정</dt><dd>조회 기간을 최대 92일씩 네 구간으로 나누고 잘못된 설정값은 앱 기동 시점에 검증했습니다.</dd>
<dt>결과</dt><dd>네 구간의 응답을 모은 뒤 월별 합산은 한 번만 수행하도록 했습니다.</dd>
</dl>
</details>
<details open>
<summary>좋아요 저장 시 트랜잭션 미적용</summary>
<dl>
<dt>문제와 원인</dt><dd>같은 클래스 안에서 @Transactional 메서드를 직접 호출해 Spring AOP 프록시를 거치지 않았습니다. 좋아요 기록과 개수 갱신이 하나의 트랜잭션으로 묶이지 않았습니다.</dd>
<dt>해결 과정</dt><dd>관계형 DB에 반영하는 로직을 별도 Spring 빈으로 분리해 프록시를 통해 호출하도록 수정했습니다.</dd>
<dt>결과</dt><dd>좋아요 기록 추가와 개수 갱신이 함께 커밋되거나 함께 롤백되도록 처리했습니다.</dd>
</dl>
</details>
<p class="review"><b>회고</b> 외부 연동이 실패해도 핵심 기능이 동작하는지 배포 전에 점검할 필요를 느꼈습니다.</p></div></article></section>
<section id="profile"><small>03 / PROFILE</small><h2>기술과 이력</h2>
<div class="bio"><div><h4>기술</h4><b>Java · Spring Boot · Spring Security</b><p>결제 처리와 OAuth2 인증, 상태 조회 API</p><b>JPA · MyBatis · MySQL · PostgreSQL</b><p>원장 갱신, 낙관적 잠금과 분석 이력 관리</p><b>Redis · Docker · Jenkins</b><p>멱등 키 관리, Lua 스크립트와 배포 자동화</p></div>
<div><h4>교육 및 학력</h4><p>2026.01 – 11　삼성 청년 SW·AI 아카데미 15기<br>2022.02 – 07　스마트인재개발원<br>순천대학교 중어중문학과 · 경영학 복수전공</p><h4>자격 및 수상</h4><p>정보처리기사 · SQLD · 컴퓨터활용능력 1급<br>2026　SSAFY 프로젝트 우수상 · GitJob<br>2022　AI Hub 해커톤 장려상</p></div></div></section>
<footer><a href="mailto:yoonseo0084@gmail.com">yoonseo0084@gmail.com ↗</a><a href="#top">맨 위로 ↑</a></footer>
</main>
</template>
