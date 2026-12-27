<div align="center">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&text=RASIT&fontColor=ffffff&fontSize=60"/>
</div>

<div align="center">
    <h3>배포와 운영까지 맡아 온 백엔드 개발자</h3>
    <p>프레임워크 아래 계층도 직접 구현해 보았습니다</p>
    <a href="mailto:shjh0815@naver.com"><img src="https://img.shields.io/badge/shjh0815@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white"/></a>
</div>

<br>

## 💻 Projects

### 찐막 | 게임 중고상품 경매 플랫폼

> 프로그래머스 데브코스 백엔드 단기심화 8기 팀 프로젝트 · 2026.09 ~ 2026.11 · [GitHub](https://github.com/prgrms-be-adv-devcourse/beadv8_8_AHJB_BE)

- **역할** : 장바구니·주문·배송, 추천 (백엔드 6인)
- **기술** : Java, Spring Boot, Spring Data JPA, PostgreSQL(pgvector), Apache Kafka, Flyway, Spring AI, Docker
- **주요 작업**
  - 낙찰 이후 결제 요청부터 배송 추적·자동 구매확정까지의 주문 흐름
  - Kafka 이벤트 발행·수신(폴링 아웃박스, 중복 수신 멱등 처리, 재시도 뒤 DLT 보관)
  - 임베딩(pgvector) 기반 경매 추천
  - 팀의 MSA 전환에서 주문·배송 서비스 분리
- **트러블 슈팅**
  <details>
  <summary>동시 결제 요청으로 같은 상품이 세 번 결제됨</summary>

  - **문제** : 배포 서버 테스트에서 같은 상품의 결제 요청 5건이 동시에 들어오자 주문 그룹 3개가 생기고 세 번 결제됨
  - **원인** : 결제 대기 그룹을 조회하고 없으면 만드는 사이에 요청을 줄 세우는 장치가 없었음
  - **해결** : 장바구니 항목 행을 비관적 잠금으로 읽어 같은 상품의 요청을 줄 세우고, 주문의 경매 id에 유니크 제약을 걸어 경매당 주문 하나를 보장
  - **결과** : 같은 상황을 재현한 통합 테스트에서 수정 전 주문 그룹 4개·결제 3번 → 수정 후 그룹 1개·결제 1번

  </details>
  <details>
  <summary>결제 결과를 주문하기 응답에 실을 수 없던 구조</summary>

  - **문제** : 결제 연동이 결제창 정보를 돌려주는 동기 호출로 바뀌었으나, 결제 결과를 주문하기 응답에 실을 수 없었음
  - **원인** : 주문이 장바구니 이벤트의 리스너에서 만들어지는 구조였음
  - **해결** : 장바구니·주문·배송을 나눈 채 맞추면 연쇄 동기 호출이나 클라이언트의 결제 재요청이 필요해 흐름이 지나치게 복잡해지므로, 장바구니를 주문 컨텍스트로 통합하고 주문 생성을 이벤트 대신 같은 트랜잭션 안의 호출로 변경

  </details>
  <details>
  <summary>부하 테스트로 확인한 조회·이벤트 전송 병목</summary>

  - **문제** : 판매자 주문 목록이 쓰지 않는 개수 쿼리까지 실행하고, 주문 아웃박스는 한 건씩 Kafka 응답을 기다려 보내 이벤트가 몰리면 반영이 밀림
  - **해결** : 주문 테이블 인덱스 추가와 개수 쿼리 제거, 아웃박스를 100건 묶음 비동기 전송으로 변경
  - **결과** : 판매 주문 24,000건 판매자의 목록 응답 12.12ms → 1.27ms, 초당 100건 부하에서 정산서 반영 지연 최대 48.35초 → 1.07초(모두 로컬 측정)

  </details>

### Hater | 타워 디펜스 웹 게임 서비스

> SSAFY 2학기 자율프로젝트 · 2026.04 ~ 2026.05 · [GitHub](https://github.com/Rasit-NP/Hater)

- **역할** : 백엔드 전담 (6인: 백엔드 1, 프론트·인프라 1, Unity 4)
- **기술** : Java, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Redis, JWT
- **주요 작업**
  - JWT·Redis 인증(Refresh Token 회전·탈취 감지, Access Token 블랙리스트)
  - RSA로 교환한 AES 세션키로 게임 API 본문을 암복호화하는 통신 암호화
  - 위험 정찰 요청을 효과 8종 조립에서 세 값으로 줄이고, 효과·수치는 서버 DB에서 결정
  - 밸런스 조정용 플레이 로그(BattleLog) jsonb 저장, 배포 기간 609건 수집
- **트러블 슈팅**
  <details>
  <summary>통신 암호화 연동 중 반복된 복호화 실패</summary>

  - **문제** : Unity 클라이언트와 연동 테스트 중 복호화 실패가 반복됨
  - **원인** : 개인키 로더가 헤더 없는 Base64 한 줄만 읽고 있었음. 이를 고친 뒤에도 실패가 이어져 코드 밖의 배포 설정을 확인했고, develop의 `.gitlab-ci.yml`·`docker-compose.deploy.yml`에 개인키를 서버로 넘기는 항목이 빠져 있었음
  - **해결** : 키 로더가 PEM 헤더·푸터와 줄바꿈을 지우고 읽도록 수정, 두 배포 파일에 키 항목 추가, 배포 전 필수 변수 확인 목록에 키 변수 추가
  - **결과** : 배포 직후 클라이언트와의 암복호화 정상화

  </details>

### 커튼콜 | 공연 좌석 예매 서비스

> 개인 프로젝트 · 2026.11 ~ 2026.12 · [GitHub](https://github.com/Rasit-NP/curtain-call)

- **역할** : 기획·설계부터 배포까지 전체 (1인)
- **기술** : Java, Spring Boot, Spring Data JPA, PostgreSQL, Redis, SSE, React, Docker Compose, GitHub Actions, AWS Lightsail
- **주요 작업**
  - 회차별 대기열 → 좌석 1~4석 5분 선점 → 토스페이먼츠(테스트 모드) 결제 → 입장 QR로 이어지는 예매 흐름
  - Redis Lua 스크립트 기반 입장 대기열(회차별 입장 인원 제한, 입장 5분 유효, 2분 무응답 시 줄에서 제외)
  - 예매 취소와 좌석 골라 선물하기(예매 나누기): 나뉜 예매마다 그 좌석 금액만 토스 부분 취소, 선물·나누기 때 입장 코드를 바꿔 예전 QR 거절
  - 선점 만료는 화면 시계 없이 서버 응답(409)으로만 판정
  - JVM 락 없이 DB로 동시성 보장: 잠금 순서를 사용자 → 선점 → 예매 → 좌석(id 오름차순)으로 고정하고 `FOR NO KEY UPDATE`로 잠금
  - CI와 CD 분리, develop 브랜치 도입으로 스테이징(develop)·운영(main) 서버 자동 배포, 상태 확인 실패 시 직전 판으로 자동 되돌림
  - Testcontainers 통합 테스트, Playwright E2E, PIT 뮤테이션 테스트(핵심 35개 클래스 98%, CI 러너), k6 부하 테스트
- **설계와 트러블 슈팅**
  <details>
  <summary>예매 취소 도입과 좌석 중복 예매 방지</summary>

  - **문제** : 좌석 유니크 제약이 취소된 예매의 좌석까지 막아, 예매 취소를 넣으면 취소된 좌석을 다시 예매할 수 없었음
  - **해결** : 예매 좌석 행에 예매 상태를 두고(복합 외래 키, `ON UPDATE CASCADE`), 확정된 예매만 대상으로 하는 부분 유니크 인덱스 `UNIQUE (seat_id) WHERE reservation_status = 'CONFIRMED'`로 변경. 같은 예매의 동시 취소는 환불 호출 전에 예매 행을 잠가 환불을 한 번만 하도록 보장
  - **결과** : k6로 같은 예매에 취소 10건을 동시에 보내 모두 204, 환불 1회 확인

  </details>
  <details>
  <summary>직전 판으로 되돌릴 때 기동에 실패하는 마이그레이션</summary>

  - **문제** : 배포가 실패하면 직전 판으로 자동 되돌리는데, 시연용 직원 계정을 반복 마이그레이션으로 넣으면 직전 판의 Flyway가 기동에 실패함
  - **원인 확인** : 직전 판을 실제로 띄워 보고 되돌림 경로에서 기동이 실패하는 것을 확인
  - **해결** : 직원 계정을 버전 마이그레이션(V15.1)으로 바꾸고 이를 막는 테스트를 추가. 새 열은 직전 판의 INSERT와 맞도록 기본값을 두는 등 롤백 호환 규칙을 둠

  </details>
  <details>
  <summary>실시간 좌석 반영의 전송 방식</summary>

  - **문제** : 바뀐 좌석을 그때마다 보내면 선점과 선점 취소가 몰릴 때 전송 횟수가 크게 늘어남
  - **판단** : 2초마다 전체 상황을 보내는 방식, 바뀐 좌석을 1초씩 모아 보내는 방식과 비교함(100명 시청 가정 추정). 변화가 없는 1시간 동안 주기 전송은 18만 건, 모아 보내기는 0건. 오픈 직후 10초에 선점 40건이 몰리면 즉시 전송은 4,000건, 모아 보내기는 최대 1,000건이어서 모아 보내기를 고름
  - **해결** : SSE와 PostgreSQL LISTEN/NOTIFY로 커밋된 변경만 받아, 공연별로 모아 한 연결에 1초에 한 번 이하로 전송

  </details>
  <details>
  <summary>대기열 나가기 처리에 덧댄 장치 걷어 내기</summary>

  - **문제** : 좌석 선택 화면을 떠날 때 보내는 나가기 요청이 줄 서기보다 먼저 처리되면, 떠난 사람이 줄에 남거나 입장함
  - **원인** : 이를 막으려 화면 쪽에 두 번째 나가기 요청, 떠난 순간의 토큰 잡기, 같은 회차 재진입 여부 기억을 덧댔으나, 화면은 서버가 무엇을 먼저 처리했는지 알 수 없어 덧댈 때마다 새 틈이 생김(리뷰 다섯 번째까지 반복)
  - **해결** : 나가기는 떠날 때 한 번만 보내고 세 장치를 걷어 냄. 뒤집혀 남은 사람은 말없이 떠난 사람과 같이 서버의 자동 정리(대기 2분 무응답, 입장 5분)에 맡김

  </details>
  <details>
  <summary>측정 결과를 기준값으로 삼던 대기열 측정 스크립트</summary>

  - **문제** : 대기열 효과를 재는 k6 스크립트가 큰 회차의 입장 인원을 정해진 값이 아니라 측정 결과에서 추정함. 검사 대상인 측정 결과를 다시 기준값으로 삼는 구조였음
  - **해결** : 정해진 입장 인원을 기준값으로 쓰게 고치고, 판정을 스스로 하는 도구·검사는 구현 전에 설계 메모(기준값의 출처, 오류·중단 데이터의 판정, 일부러 망가뜨려 볼 방법)를 먼저 쓰도록 규칙을 둠
  - **결과** : 이후 판정 도구 두 개(가짜 토스 서버의 부분 취소, E2E의 가짜 카메라)가 설계 메모부터 작성됨

  </details>

### Building HTTP Server | epoll 기반 HTTP/1.1 서버

> 개인 프로젝트 · 2026.05 ~ 2026.08 · [GitHub](https://github.com/Rasit-NP/building-http-server)

- **역할** : 전체 설계 및 구현 (1인)
- **기술** : C++(표준 라이브러리만 사용), Linux epoll, CMake, GoogleTest/CTest, Docker(Ubuntu), GitHub Actions
- **주요 작업**
  - 단일 스레드 epoll reactor(동시성은 I/O 다중화와 파싱을 완결한 뒤 별도 단계로 분리)
  - 입력이 임의 지점에서 쪼개져 들어와도 같은 결과를 내는 HTTP/1.1 점진적 파싱
  - 정적 파일 서빙, self-pipe trick 기반 graceful shutdown
  - 단위·블랙박스 통합 테스트와 GitHub Actions CI
- **트러블 슈팅**
  <details>
  <summary>document root 밖 파일 노출</summary>

  - **문제** : `/../` 요청에 200을 반환해 루트 밖 파일이 노출됨
  - **원인** : 일치 시 0을 반환하는 문자열 비교 결과를 그대로 논리곱에 쓴 것, 반대 방향 분기, 비어 있는 분기 본문의 세 결함이 겹쳐 있어, 하나씩 고치는 동안 정상 파일은 400, 상위 경로만 200으로 증상이 뒤집히기도 함
  - **해결** : 세 결함을 모두 고쳐 차단하고, 차단 응답은 404로 통일

  </details>
  <details>
  <summary>non-blocking 부분 쓰기 처리 결함</summary>

  - **문제** : 송신 버퍼를 넘는 응답을 이어 보내는 구조에서 쓰기 알림이 등록되지 않고, 내부 플래그와 실제 epoll 상태가 어긋남
  - **원인** : 관심 집합에 `EPOLLOUT` 대신 트리거 모드 수식자인 `EPOLLET`을 넣었고, 이미 등록된 fd에 `EPOLL_CTL_ADD`를 다시 호출해 생긴 `EEXIST` 실패를 확인하지 않음
  - **해결** : 두 결함을 고치고, 4MB 전송으로 `EAGAIN` → `EPOLLOUT` → 재전송 경로를 실제로 밟게 해 검증
  - **결과** : 손실·중복 없는 왕복 확인

  </details>
  <details>
  <summary>통과하지만 검증하지 않던 정적 파일 테스트</summary>

  - **문제** : mutation testing에서 디렉터리 검사·경로 차단·MIME 매핑을 통째로 지워도 테스트가 모두 통과함
  - **원인** : 경로 차단 테스트는 검증 대상 파일 미생성, flush 누락, 부정형 단언, 경로 기준 불일치가 겹쳐 있었고, MIME을 확인하는 단언은 없었음
  - **해결** : 루트 밖 파일을 실제로 만들고 상태 코드를 확인하는 긍정형 단언, 경로 기준 통일, 디렉터리 테스트 수정, MIME 형식 테스트 추가
  - **결과** : 같은 측정의 변이 4건 모두 검출

  </details>

### Jupasu | 와인 추천 서비스

> SSAFY 2학기 특화프로젝트 · 2026.02 ~ 2026.03 · 우수상 · [GitHub](https://github.com/Rasit-NP/Jupasu)

- **역할** : 인프라(CI/CD, 모니터링), 추천 점수 계산과 메인 페이지 추천 API (6인)
- **기술** : Spring Boot, PostgreSQL, Docker Compose, Jenkins, Nginx, Prometheus, Grafana
- **주요 작업**
  - Jenkins·GitLab Webhook CI/CD, Prometheus·Grafana 모니터링
  - 단일 EC2에서 개발·운영 서버를 Nginx로 분리
  - 빌드와 배포 분리: Jenkins 서버에서 이미지를 빌드해 Docker Hub에 올리고 배포 서버는 받아서 실행만 해, 배포 중인 서버의 빌드 시간을 최대 10분에서 1분 이내로 단축

<br>

## 🛠️ Tech Stacks

**Language**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Backend**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)

**Messaging**

![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

**Infra & CI/CD**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

<br>

## ⏳ Timeline

| 기간 | 내용 |
| --- | --- |
| 2026.09 ~ 2026.11 | 프로그래머스 데브코스 백엔드 단기심화 8기 |
| 2025.07 ~ 2026.06 | 삼성 청년 SW 아카데미 14기 |
| 2016.03 ~ 2025.02 | 연세대학교 이과대학 물리학과 학사 졸업 |

<br>

## 🧩 Daily Problem Solving

- **백준** Platinum II · 1,000 solved
- **플랫폼** 백준, LeetCode, Codeforces, 프로그래머스
- **풀이 저장소** [Algorithm-Solutions](https://github.com/Rasit-NP/Algorithm-Solutions)

<div align="left">
    <a href="https://solved.ac/profile/shjh0815"><img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=shjh0815"/></a>
</div>

<!--
================================================================
🏅 GitHub Stats — 일시 비활성화

github-readme-stats 공개 인스턴스가 503 DEPLOYMENT_PAUSED 상태라
카드가 깨진 이미지로 표시되어 잠시 숨겨 둡니다.
서비스가 정상화되면 이 주석의 여는/닫는 기호만 지우면 복구됩니다.

확인: curl -s -o /dev/null -w "%{http_code}\n" \
      "https://github-readme-stats.vercel.app/api?username=Rasit-NP"

top-langs에는 exclude_repo로 PS 저장소를 제외해 두었습니다.
(바이트 수 기준 집계라 제외하지 않으면 C++/Python이 상위를 차지합니다.)
================================================================

## 🏅 GitHub Stats

<div align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Rasit-NP&show_icons=true&hide_border=true&theme=github_dark"/>
        <img src="https://github-readme-stats.vercel.app/api?username=Rasit-NP&show_icons=true&hide_border=true&theme=default"/>
    </picture>
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Rasit-NP&layout=compact&hide_border=true&exclude_repo=Algorithm-Solutions&theme=github_dark"/>
        <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Rasit-NP&layout=compact&hide_border=true&exclude_repo=Algorithm-Solutions&theme=default"/>
    </picture>
</div>

-->

