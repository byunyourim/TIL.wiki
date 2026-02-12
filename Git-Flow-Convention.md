# 브랜치 전략
```
main
 └── develop
      ├── feature/123-application-userop
      └── feature/124-chain-poller
```
- **main** : 운영/배포 기준 브랜치
  - 직접 푸시 금지
- **develop** : 통합 개발 브랜치
  - 기능 브랜치가 병합되는 통합 브랜치
- **feature** : 기능 개발 브랜치
  - develop에서 분기
  - 기능 단위로 생성
  - 작업 완료 후 develop으로 PR

---

# 브랜치 네이밍 규칙
```
feature/{issueNumber}-{layer}-{keyword} -> 고민중
feature/{issueNumber}
```
#### 규칙
- 소문자
- 하이픈 사용
- 기능 단위로


---
# 작업 흐름
개발 흐름
main 최신 pull
새 브랜치 생성
기능 개발
PR 생성
리뷰 통과
squash merge → main



# 머지 
✅ Squash Merge 권장
이유:
커밋 히스토리 깔끔
feature 브랜치 중간 커밋 정리
릴리즈 로그 관리 쉬움
main 히스토리는 이런 식으로 유지:



# PR 규칙
PR에는 반드시:
What (무엇을 변경했는지)
Why (왜 필요한지)
How to test (검증 방법)
Risk (영향 범위)
작은 PR 권장:
200~400줄 이내
기능 하나당 PR 하나



# 커밋 규칙
### 형식
```
type(scope): subject
```
### 예시
```
feat(application): handle userop request
feat(chain): add erc20 transfer polling
fix(kafka): add idempotent processing
refactor(domain): centralize status transitions
```



# 주의