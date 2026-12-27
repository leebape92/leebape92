# 이준호 (leebape92) | Backend Developer

> **도전을 기회로 바꾸고, 시행착오를 성장으로 연결하는 백엔드 개발자입니다.**  
> 낯선 기술도 직접 부딪혀 보고, 원리를 이해할 때까지 끝까지 파고드는 과정을 좋아합니다.

---

## Projects

### 💳 결제 · 동시성 · 트랜잭션

| 프로젝트 | 핵심 주제 | 주요 기술 | 구현 포인트 |
| :--- | :--- | :--- | :--- |
| **[spring-pay](https://github.com/leebape92/spring-pay)** | 카드·간편결제 연동 | Spring Boot, JPA, MySQL | 비관적 락으로 중복 승인 방지, 서버 금액 계산, 단계별 결제 이력 |
| **[spring-redis](https://github.com/leebape92/spring-redis)** | 선착순 쿠폰 동시성 제어 | Redis, Redisson, JPA | `@DistributedLock` AOP, `MultiLock`, 분산 락과 `DECR` 방식 비교 |
| **[spring-transaction](https://github.com/leebape92/spring-transaction)** | 트랜잭션과 공통 응답 표준화 | Spring AOP, JPA, MySQL | 메서드 이름 기반 트랜잭션, 공통 예외 처리, DB 메시지 코드 관리 |

### 🔐 보안

| 프로젝트 | 핵심 주제 | 주요 기술 | 구현 포인트 |
| :--- | :--- | :--- | :--- |
| **[spring-security](https://github.com/leebape92/spring-security)** | 인증·인가와 로그인 보호 | Spring Security, Thymeleaf | 커스텀 `AuthenticationProvider`, 5회 실패 시 계정 잠금, 동시 세션 제어 |
| **[spring-cipher](https://github.com/leebape92/spring-cipher)** | 설정·업무 데이터 암호화 | Jasypt, AES-256-GCM | `EnvironmentPostProcessor`로 기동 시점에 DB 비밀번호 복호화 |

### ⚙️ 배치 · 배포 자동화

| 프로젝트 | 핵심 주제 | 주요 기술 | 구현 포인트 |
| :--- | :--- | :--- | :--- |
| **[spring-batch](https://github.com/leebape92/spring-batch)** | 배치 처리 방식 비교 | Spring Batch, MySQL | DB·CSV 대상 Tasklet / Chunk 구현, 결과 파일 분할, Job별 테스트 |
| **[spring-jenkins](https://github.com/leebape92/spring-jenkins)** | CI/CD 자동화 | Jenkins, Docker | 빌드 → 테스트 → 배포 → 상태 확인, 실패 시 이전 이미지로 롤백 |

### 🤖 AI 연동

| 프로젝트 | 핵심 주제 | 주요 기술 | 구현 포인트 |
| :--- | :--- | :--- | :--- |
| **[spring-mcp](https://github.com/leebape92/spring-mcp)** | LLM용 MCP 서버 | Spring AI, Ollama, JPA | 외부 날씨 API와 상품 DB 조회·등록을 LLM Tool로 제공 |

---

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Security, Spring Batch, JPA, MyBatis
- **Database & Search:** Oracle, PostgreSQL, MySQL, MariaDB, Redis, Elasticsearch
- **Infra & Tools:** Docker, Jenkins, Nginx, Git, Gradle

---

## About Me

### 🗣 언어를 좋아해서 개발자가 되었습니다
일본 여행을 계기로 일본어에 빠져 공부를 시작했고, 연고 없는 일본으로 건너가 취업비자로 약 3년간 일했습니다.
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
- **GitHub:** https://github.com/leebape92 | **Email:** leebape92@gmail.com
