[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 브랜치 전략](../concepts/git-branching-strategies.md) | [Git 사용 가이드](./git-usage.md)

---

# 🛠️ GitHub 협업 워크플로우 가이드 (PR · Code Review · Issue)

> **목적:** GitHub에서 Issue 등록부터 브랜치 작업, Pull Request(PR) 생성, 코드 리뷰 반영, 원격 저장소 동기화(`upstream`)까지 팀 협업의 표준 절차를 익힙니다.

* **대상 환경:** Git + GitHub 계정 (팀 저장소 또는 오픈소스 Fork 저장소)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 설치 및 GitHub 인증(HTTPS GCM 또는 SSH) 완료 ([Git 설치 가이드](./git-installation.md) 참고)
- [ ] 협업 대상 GitHub 저장소 접근 권한 (팀 멤버 권한 또는 Fork 권한)

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 협업 방식 선택하기 (Branch vs Fork)

| 방식 | 설명 | 적합한 경우 |
| :--- | :--- | :--- |
| **Branch 기반 (Shared Repo)** | 같은 저장소에 쓰기 권한을 가진 팀원들이 직접 기능 브랜치를 푸시하고 PR 생성 | 사내 팀, 소규모~중규모 팀 프로젝트 |
| **Fork 기반 (Fork & PR)** | 원본 저장소(`upstream`)를 내 계정(`origin`)으로 복제(Fork)한 뒤 PR 전송 | 오픈소스 기여, 외부 컨트리뷰터 협업 |

---

### Step 2. Issue 생성 및 작업 브랜치 분기

작업을 시작하기 전 무엇을 구현/수정할지 Issue로 남기면 맥락 추적과 PR 연결이 쉬워집니다.

```bash
# 1. 최신 main 기준으로 작업 브랜치 생성
git switch main
git pull origin main
git switch -c feat/12-player-dash
```

---

### Step 3. 작업 커밋 및 Pull Request(PR) 생성

작업을 마친 뒤 원격에 브랜치를 푸시하고 GitHub 웹(또는 `gh` CLI)에서 PR을 생성합니다.

```bash
git add .
git commit -m "feat: implement player dash cooldown"
git push -u origin feat/12-player-dash
```

* **좋은 PR 작성 팁:**
  * 제목은 변경 사항이 드러나게 명확히 작성합니다.
  * 본문에 **변경 이유, 핵심 구현 내용, 테스트/확인 방법, 관련 Issue 연결(`Closes #12`)**을 적습니다.
  * 아직 작업 중이지만 미리 공유하고 싶다면 **Draft PR**로 생성합니다.

---

### Step 4. 코드 리뷰 반영 및 안전한 재푸시

리뷰어 피드백을 반영할 때는 새 커밋을 추가하거나, 로컬 브랜치 커밋을 정리한 뒤 안전하게 푸시합니다.

```bash
# 방법 A: 수정 사항을 일반 커밋으로 추가 (리뷰어가 변경 이력을 보기 쉬움)
git add .
git commit -m "refactor: extract dash speed constant per review"
git push

# 방법 B: 직전 커밋 정리(amend/rebase) 후 푸시할 때는 --force 대신 --force-with-lease 사용
git commit --amend --no-edit
git push --force-with-lease
```

> **주의:** `--force-with-lease`는 원격 브랜치에 내가 모르는 다른 사람의 커밋이 추가되었을 때 강제 덮어쓰기를 막아 주므로 `--force`보다 훨씬 안전합니다.

---

### Step 5. (Fork 협업 시) 원본 저장소(`upstream`) 최신화하기

Fork한 저장소는 시간이 지나면 원본 저장소와 차이가 벌어지므로 주기적으로 동기화해야 합니다.

```bash
# 1. 원본 저장소를 upstream으로 등록 (최초 1회)
git remote add upstream https://github.com/original-owner/repository.git

# 2. upstream의 최신 main을 가져와 내 로컬과 내 Fork(origin)에 반영
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

---

### Step 6. PR 병합 후 브랜치 정리 및 보호 규칙

PR이 병합되면 원격/로컬의 작업 브랜치를 삭제하고, `main` 브랜치는 **Branch Protection Rules**로 보호하는 것이 좋습니다.

* **권장 보호 규칙 (`Settings > Branches`):**
  * `Require a pull request before merging` (직접 `main` 푸시 차단)
  * `Require approvals` (최소 1명 이상 코드 리뷰 승인 필수)
  * `Require status checks to pass` (CI 빌드/테스트 통과 필수)

---

## 3. 동작 확인 (Verification)

```bash
# 1. origin과 upstream 원격 주소가 올바르게 연결되었는지 확인
git remote -v

# 2. 병합 완료 후 로컬에 불필요한 원격 추적 브랜치 정보 정리
git fetch --prune
git branch -a
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| PR 화면에 `This branch has conflicts that must be resolved` 표시 | PR을 여는 사이 `main`에 다른 변경 사항이 먼저 병합됨 | 로컬에서 `git switch main && git pull`, 작업 브랜치로 돌아와 `git merge main` 또는 `git rebase main`으로 충돌 해결 후 푸시 |
| `remote: error: GH006: Protected branch update failed` | 보호 설정된 `main` 브랜치에 직접 푸시 시도 | 새 작업 브랜치를 만들어 푸시하고 Pull Request를 통해 병합 |
| PR에 이전 작업 커밋까지 불필요하게 함께 포함됨 | 이전 기능 브랜치에서 새 브랜치를 잘못 분기함 | 항상 최신 `main`에서 분기하거나 `git rebase --onto main <이전브랜치> <현재브랜치>`로 기준점 재설정 |
| `git push --force-with-lease`가 `stale info`로 거부됨 | 원격 브랜치에 로컬이 모르는 새 커밋이 있음 | `git fetch`로 원격 상태를 먼저 확인하고 통합한 뒤 다시 푸시 |

---

## 🔗 참고 자료

- [GitHub Docs - Collaborating with pull requests](https://docs.github.com/en/pull-requests)
- [GitHub CLI (`gh`) 공식 문서](https://cli.github.com/)
- 관련 문서: [Git 브랜치 전략](../concepts/git-branching-strategies.md) · [Git 충돌 해결 및 이력 복구 가이드](./git-conflict-and-recovery.md)
