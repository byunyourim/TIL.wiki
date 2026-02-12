# 📚 StableCoinBC Adapter Wiki

---

<details>
<summary><strong>1. Overview</strong></summary>

- 프로젝트 개요
- 시스템 구성도
- 전체 처리 흐름
- 아키텍처 요약

</details>

---

<details>
<summary><strong>2. Architecture</strong></summary>

- Hexagonal Architecture 개요
- 레이어 구조 설명
- 의존성 규칙
- 포트 / 어댑터 설계
- 시퀀스 다이어그램

</details>

---

<details>
<summary><strong>3. Domain</strong></summary>

- 도메인 모델
- Entity / Value Object
- 상태 정의
- 상태 전이 다이어그램
- 도메인 이벤트

</details>

---

<details>
<summary><strong>4. Application</strong></summary>

- 유스케이스 목록
- UserOperation 처리 흐름
- 번들링 전략
- 실패 처리 정책
- 멱등성 처리 전략

</details>

---

<details>
<summary><strong>5. Integration</strong></summary>

### Kafka
- 토픽 목록
- 메시지 스키마
- 재처리 전략
- DLQ 정책

### Blockchain
- ERC-4337 개요
- EntryPoint 설명
- confirmations 정책
- RPC 설정

### Database
- 테이블 구조
- 인덱스 설계
- 마이그레이션 전략

### KMS
- 키 관리 전략
- 서명 처리 흐름
- 보안 정책

</details>

---

<details>
<summary><strong>6. Development</strong></summary>

- 브랜치 전략
- 커밋 컨벤션
- Rebase 규칙
- PR 가이드
- 로컬 실행 방법

</details>

---

<details>
<summary><strong>7. Operations</strong></summary>

- 배포 전략
- CI/CD 설명
- 로
