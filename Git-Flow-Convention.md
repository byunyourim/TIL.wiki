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
1. 이슈 생성
2. 브랜치 생성
3. 커밋 & 푸시
4. PR 생성
5. 리뷰 및 승인
6. merge


---
# 머지 
Squash Merge 권장
- 커밋 히스토리 깔끔
- feature 브랜치 중간 커밋 정리


---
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


---
# 주의
### 1. 푸시 전 커밋 정리
- 한 이슈/한 작업에서 커밋이 여러 개 쌓였으면 푸시 전에 가능한 한 커밋을 합쳐서(squash) 올린다.
- 단, 협업 중인 브랜치(다른 사람이 이미 pull한 브랜치)에 대해 force push로 히스토리를 바꾸는 행위는 금지한다.

### 2. 다른 사람이 먼저 develop에 머지한 경우 작업 이어가기
- 작업 중 다른 사람이 develop에 머지했다면, 내 feature 브랜치를 계속 작업하기 전에 최신 develop을 동기화한다.

### 3. 

