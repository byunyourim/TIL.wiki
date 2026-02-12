# 🪙 StableCoinBC Adapter Wiki

---

<details>
<summary> ### <strong>1. Overview</strong></summary>

- [프로젝트 개요](./Overview)
- [시스템 구성도](./System-Architecture)
- [전체 처리 흐름](./System-Flow)
- [아키텍처 요약](./Architecture-Summary)

</details>

---

<details>
<summary><strong>2. Architecture</strong></summary>

- [Hexagonal Architecture](./Hexagonal-Architecture)
- [레이어 구조 설명](./Layer-Structure)
- [의존성 규칙](./Dependency-Rule)
- [포트 및 어댑터 설계](./Port-And-Adapter-Design)
- [시퀀스 다이어그램](./Sequence-Diagram)

</details>

---

<details>
<summary><strong>3. Domain</strong></summary>

- [도메인 모델](./Domain-Model)
- [Entity 및 Value Object](./Entity-And-ValueObject)
- [상태 정의](./State-Definition)
- [상태 전이 다이어그램](./State-Machine)
- [도메인 이벤트](./Domain-Event)

</details>

---

<details>
<summary><strong>4. Application</strong></summary>

- [유스케이스 목록](./Use-Cases)
- [UserOperation 처리 흐름](./UserOp-Flow)
- [번들링 전략](./Bundling-Strategy)
- [실패 처리 정책](./Failure-Handling)
- [멱등성 처리 전략](./Idempotency-Strategy)

</details>

---

<details>
<summary><strong>5. Integration</strong></summary>

### Kafka
- [토픽 목록](./Kafka-Topics)
- [메시지 스키마](./Kafka-Message-Schema)
- [재처리 전략](./Kafka-Retry-Policy)
- [DLQ 정책](./Kafka-DLQ)

### Blockchain
- [ERC-4337 개요](./ERC-4337)
- [EntryPoint 설명](./EntryPoint)
- [Confirmations 정책](./Confirmations-Policy)
- [RPC 설정](./RPC-Configuration)

### Database
- [테이블 구조](./Database-Schema)
- [인덱스 설계](./Database-Index)
- [마이그레이션 전략](./Migration-Strategy)

### KMS
- [키 관리 전략](./KMS-Strategy)
- [서명 처리 흐름](./Signing-Flow)
- [보안 정책](./KMS-Security)

</details>

---

<details>
<summary><strong>6. Development</strong></summary>

- [브랜치 전략](./Git-Branch-Strategy)
- [커밋 컨벤션](./Commit-Convention)
- [Rebase 규칙](./Rebase-Rule)
- [PR 가이드](./PR-Guide)
- [로컬 실행 방법](./Local-Setup)

</details>

---

<details>
<summary><strong>7. Operations</strong></summary>

- [배포 전략](./Deployment-Strategy)
- [CI/CD 설명](./CI-CD)
- [로그 정책](./Logging-Policy)
- [모니터링 지표](./Monitoring-Metrics)
- [장애 대응 가이드](./Incident-Response)

</details>

---

<details>
<summary><strong>8. Security</strong></summary>

- [비밀 정보 관리](./Secret-Management)
- [접근 제어 정책](./Access-Control)
- [의존성 취약점 관리](./Dependency-Security)

</details>

---

<details>
<summary><strong>9. Appendix</strong></summary>

- [용어 정리](./Glossary)
- [ADR 기록](./ADR)
- [참고 자료](./References)

</details>
