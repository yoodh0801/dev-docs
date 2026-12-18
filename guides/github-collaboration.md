[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 브랜치 전략](../concepts/git-branching-strategies.md) | [Git 사용 가이드](./git-usage.md)

---

# 🛠️ GitHub 협업 워크플로우 가이드 (팀 초대 · PR · Code Review · Issue)

> **목적:** GitHub 저장소에 협업자·팀을 초대해 권한을 설정하는 것부터 Issue 등록, 브랜치 작업, Pull Request(PR) 생성·리뷰·병합, `upstream` 동기화까지 팀 협업의 전체 절차를 익힙니다.

* **대상 환경:** Git + GitHub 계정 (팀 저장소 또는 오픈소스 Fork 저장소)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 설치 및 GitHub 인증(HTTPS GCM 또는 SSH) 완료 ([Git 설치 가이드](./git-installation.md) 참고)
- [ ] 협업 대상 GitHub 저장소 접근 권한 (팀 멤버 권한 또는 Fork 권한)

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 협업 방식 선택 및 저장소 팀원 초대·권한 설정

#### 1) 협업 방식 선택 (Branch vs Fork)

| 방식 | 설명 | 적합한 경우 |
| :--- | :--- | :--- |
| **Branch 기반 (Shared Repo)** | 같은 저장소에 쓰기 권한을 가진 팀원들이 직접 기능 브랜치를 푸시하고 PR 생성 | 사내 팀, 소규모~중규모 팀 프로젝트 |
| **Fork 기반 (Fork & PR)** | 원본 저장소(`upstream`)를 내 계정(`origin`)으로 복제(Fork)한 뒤 PR 전송 | 오픈소스 기여, 외부 컨트리뷰터 협업 |

#### 2) 협업자(Collaborator) / 팀 초대 및 권한 부여

Branch 기반 협업을 시작하려면 저장소 관리자가 팀원에게 접근 권한을 부여해야 합니다.

* **개인 계정(Personal) 저장소:** 저장소 상단 **`Settings`** → 좌측 **`Collaborators`** → **`Add people`** 클릭 후 GitHub Username·이름·이메일로 검색해 초대 발송 → 팀원이 이메일 또는 GitHub 알림에서 **`Accept invitation`** 클릭
* **조직(Organization) 저장소:** **`Settings`** → **`Collaborators and teams`** → **`Add people`**(개별/외부 협업자) 또는 **`Add teams`**(팀 단위)로 추가 후 역할(Role) 지정

| 권한(Role) | 주요 가능 작업 | 권장 대상 |
| :--- | :--- | :--- |
| **Read** | 코드 열람, 이슈 및 PR 조회·코멘트 작성 | 이해관계자, 외부 참고 인원 |
| **Triage** | 이슈·PR 라벨링, 담당자 지정, 닫기·재오픈 관리 | 이슈 트리아지·커뮤니티 운영 담당 |
| **Write** | 코드 푸시(`push`), 브랜치 생성·관리, PR 병합 | 일반 개발자, 핵심 기여 팀원 |
| **Maintain** | 민감 설정을 제외한 저장소 설정·워크플로우 관리 | 프로젝트 리드, 릴리즈 관리자 |
| **Admin** | 저장소 삭제, 권한 부여·회수, 보안·브랜치 보호 규칙 설정 | 저장소 소유자, 관리자 |

> **권한 관리 주의사항:** 처음부터 `Admin` 대신 최소 권한 원칙에 따라 `Write` 등 필요한 권한만 부여하세요. 발송된 초대 링크는 기본 **7일** 후 만료되며, 협업 종료·팀 이탈 인원은 `Collaborators`에서 **`Remove`**로 즉시 회수해야 합니다.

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

작업을 마친 뒤 원격에 브랜치를 푸시하고 GitHub 웹, GitHub Desktop 또는 `gh` CLI에서 PR을 생성합니다.

```bash
git add .
git commit -m "feat: implement player dash cooldown"
git push -u origin feat/12-player-dash
```

* **PR 생성 진입 경로:**
  * **GitHub 웹:** 저장소 상단 노란색 배너의 **`Compare & pull request`** 클릭
  * **GitHub Desktop:** `Publish branch` / `Push origin` 후 상단 메뉴 **`Branch` → `Create Pull Request`** (`Ctrl + R` / Mac: `Cmd + R`) 클릭
* **PR 작성 및 검수 체크리스트:**
  * **브랜치 방향 확인:** 상단 설정이 `base: main` ← `compare: feat/12-player-dash`인지 반드시 확인합니다.
  * **제목과 본문:** 제목은 변경 사항이 드러나게(예: `[Feat] 대시 쿨타임 구현`) 쓰고, 본문에 **변경 이유, 주요 수정 사항, 테스트 방법, 관련 Issue 연결(`Closes #12`)**을 적습니다(PR 템플릿이 있으면 양식 준수).
  * **리뷰어·셀프 리뷰·단위 분리:** 우측 **`Reviewers`**에 검토자를 지정하고, 작업 중 공유 목적이면 **Draft PR**로 생성합니다. 한 PR에 수십 개 파일을 몰아넣지 말고 작은 단위로 쪼개 올리며, 생성 직후 **`Files changed`** 탭에서 불필요한 주석·디버깅 로그가 없는지 셀프 리뷰합니다.

---

### Step 4. 코드 리뷰 반영 및 안전한 재푸시

리뷰어가 특정 코드 라인에 남긴 코멘트를 확인한 뒤, **로컬의 동일한 작업 브랜치**에서 수정·커밋하고 다시 푸시하면 기존 PR에 내역이 자동으로 반영됩니다.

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

모든 리뷰 승인(Approve)과 체크가 끝나면 PR을 병합하고 로컬 환경을 최신화합니다.

1. **PR 병합 및 원격 브랜치 삭제:** GitHub PR 하단 **`Merge pull request`** → **`Confirm merge`** 클릭 후 표시되는 **`Delete branch`** 버튼으로 사용 완료된 원격 작업 브랜치를 삭제합니다.
2. **로컬 환경 최신화:** 로컬에서 `main` 브랜치로 이동해 `git pull origin main` (GitHub Desktop: `Current branch: main` 선택 후 **`Fetch origin` → `Pull origin`**)을 실행하고 불필요한 로컬 브랜치를 삭제합니다.
3. **권장 보호 규칙 (`Settings > Branches`):**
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
