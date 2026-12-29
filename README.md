# 이준호 (leebape92) | Backend Developer

> **도전을 기회로 바꾸고, 시행착오를 성장으로 연결하는 백엔드 개발자입니다.**  
> 낯선 기술도 직접 부딪혀 보고, 원리를 이해할 때까지 끝까지 파고드는 과정을 좋아합니다.

---

## Projects

### 💳 결제 · 동시성 · 트랜잭션

<table>
  <tr>
    <th width="155" align="left">프로젝트</th>
    <th width="145" align="left">핵심 주제</th>
    <th width="155" align="left">주요 기술</th>
    <th width="385" align="left">구현 포인트</th>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-pay"><b>spring-pay</b></a></td>
    <td>카드·간편결제 연동</td>
    <td>Spring Boot, JPA, MySQL</td>
    <td>비관적 락으로 중복 승인 방지, 서버 금액 계산, 단계별 결제 이력</td>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-redis"><b>spring-redis</b></a></td>
    <td>선착순 쿠폰 동시성 제어</td>
    <td>Redis, Redisson, JPA</td>
    <td><code>@DistributedLock</code> AOP, <code>MultiLock</code>, 분산 락과 <code>DECR</code> 방식 비교</td>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-transaction"><b>spring-transaction</b></a></td>
    <td>트랜잭션과 공통 응답 표준화</td>
    <td>Spring AOP, JPA, MySQL</td>
    <td>메서드 이름 기반 트랜잭션, 공통 예외 처리, DB 메시지 코드 관리</td>
  </tr>
</table>

### 🔐 보안

<table>
  <tr>
    <th width="155" align="left">프로젝트</th>
    <th width="145" align="left">핵심 주제</th>
    <th width="155" align="left">주요 기술</th>
    <th width="385" align="left">구현 포인트</th>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-security"><b>spring-security</b></a></td>
    <td>인증·인가와 로그인 보호</td>
    <td>Spring Security, Thymeleaf</td>
    <td>커스텀 <code>Provider</code>, 로그인 5회 실패 계정 잠금, 동시 세션 제어</td>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-cipher"><b>spring-cipher</b></a></td>
    <td>설정·업무 데이터 암호화</td>
    <td>Jasypt, AES-256-GCM</td>
    <td><code>EnvironmentPostProcessor</code>로 기동 시점에 DB 비밀번호 복호화</td>
  </tr>
</table>

### ⚙️ 배치 · 배포 자동화

<table>
  <tr>
    <th width="155" align="left">프로젝트</th>
    <th width="145" align="left">핵심 주제</th>
    <th width="155" align="left">주요 기술</th>
    <th width="385" align="left">구현 포인트</th>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-batch"><b>spring-batch</b></a></td>
    <td>배치 처리 방식 비교</td>
    <td>Spring Batch, MySQL</td>
    <td>DB·CSV 대상 Tasklet / Chunk 구현, 결과 파일 분할, Job별 테스트</td>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-jenkins"><b>spring-jenkins</b></a></td>
    <td>CI/CD 자동화와 무중단 배포</td>
    <td>Jenkins, Docker, Nginx</td>
    <td>커밋 감지 시 자동 빌드·테스트, Nginx 블루-그린 무중단 배포, 상태 확인 실패 시 기존 버전 유지, 빌드 실패·복구 메일 알림</td>
  </tr>
</table>

### 🤖 AI 연동

<table>
  <tr>
    <th width="155" align="left">프로젝트</th>
    <th width="145" align="left">핵심 주제</th>
    <th width="155" align="left">주요 기술</th>
    <th width="385" align="left">구현 포인트</th>
  </tr>
  <tr>
    <td><a href="https://github.com/leebape92/spring-mcp"><b>spring-mcp</b></a></td>
    <td>LLM용 MCP 서버</td>
    <td>Spring AI, Ollama, JPA</td>
    <td>외부 날씨 API와 상품 DB 조회·등록을 LLM Tool로 제공</td>
  </tr>
</table>

---

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Security, Spring Batch, JPA, MyBatis
- **Database & Search:** Oracle, PostgreSQL, MySQL, MariaDB, Redis, Elasticsearch
- **Infra & Tools:** Docker, Jenkins, Nginx, Git, Gradle

---

## About Me

### 🗣 언어를 좋아해서 개발자가 되었습니다
일본 여행을 계기로 일본어에 빠져 공부를 시작했고, 연고 없는 일본으로 건너가 약 2년 6개월간 일하며 생활했습니다.
낯선 환경과 새로운 언어로 소통하는 즐거움을 알게 되면서, 자연스럽게 컴퓨터 언어에도 매력을 느꼈습니다.
사람과 대화하던 언어에서 컴퓨터와 대화하는 언어로 영역을 넓혀 개발자의 길을 걷고 있습니다.

### 📚 궁금한 것은 직접 구현하고, 전체 흐름까지 파고듭니다
모르는 기술을 만나면 미루지 않고 작은 단위로 직접 구현해 보며 제 것으로 만듭니다.
실무에서도 마찬가지였습니다. 보험사 수납 업무를 맡았을 때, 앞뒤 데이터 흐름을 정확히 이해하고 싶어 가입설계부터 계약 체결, 배서, 계약취소까지 직접 테스트할 수 있도록 테스트 환경을 개선했습니다.
담당 영역 너머의 전체 프로세스를 직접 검증해 본 덕분에 수납 도메인의 문제도 훨씬 깊이 있게 해결할 수 있었습니다.

### 🏃 실패를 과정으로 삼아 정한 목표는 끝까지 완주합니다
목표를 세울 때 '해낼 수 있는 것'보다 '꼭 이루고 싶은 것'을 선택합니다.
처음에는 5km도 쉬지 않고 달리기 어려웠지만, 실패할 때마다 부족한 원인을 돌아보며 1년간 준비해 2026년 11월 1일 마라톤 풀코스(42.195km) 결승선을 통과했습니다.
개발에서도 한 번에 풀리지 않는 문제를 만나면, 실패를 단서 삼아 원인을 끝까지 추적해 해결합니다.

---

## Note on Security & Contact

- 공개된 저장소는 로컬 학습 및 아키텍처 검증을 목적으로 재구성한 독립 프로젝트이며, 실제 운영 정보나 기업의 업무 데이터는 포함되어 있지 않습니다.
- **Email:** leebape92@gmail.com
