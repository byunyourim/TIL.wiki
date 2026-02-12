# 🌿 브랜치 전략

---

## 1. 브랜치 구조

본 프로젝트는 다음 3단계 브랜치 구조를 사용한다.

- **`main`** : 운영(배포) 브랜치  
- **`develop`** : 통합 개발 브랜치  
- **`feature/*`** : 기능 개발 브랜치  

```
main
  └── develop
         ├── feature/123-application-userop
         └── feature/124-chain-poller
```

<br>

---

## 2. 브랜치 역할

### 2.1 main
- 운영 배포 기준 브랜치
- 항상 배포 가능한 상태 유지
- 직접 push 금지
- PR을 통해서만 병합

<br>

### 2.2 develop
- feature 브랜치가 병합되는 통합 브랜치
- 다음 릴리즈 준비 상태
- 직접 기능 개발 금지

<br>

### 2.3 feature
- 반드시 **develop**에서 분기
- 하나의 이슈 단위로 생성
- 작업 완료 후 **develop**으로 PR
- 병합 후 브랜치 삭제

<br>

---

## 3. feature 브랜치 네이밍

### 권장 형식

```
feature/{issueNumber}-{layer}-{keyword}
feature/{issueNumber}
```

### 네이밍 규칙

- 소문자 사용
- 단어는 하이픈(-)으로 구분
- 하나의 기능 단위로 생성

<br>

---

## 4 작업 흐름

1. 이슈 생성
2. develop에서 feature 브랜치 생성
3. 기능 개발 및 커밋
4. 원격 저장소에 푸시
5. develop 대상으로 PR 생성
6. 리뷰 및 승인
7. develop 병합

<br>

---

## 5. 요약

- 기능은 feature 브랜치에서 개발한다.
- 통합은 develop에서 수행한다.
- 배포는 main 기준으로 한다.
- main에는 직접 커밋하지 않는다.






