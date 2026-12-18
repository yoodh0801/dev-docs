[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](../concepts/git.md) | [Git 설치 가이드](./git-installation.md)

---

# 🛠️ Git 사용 방법 가이드

> **목적:** 저장소 생성/복제부터 커밋, 이력 조회, 되돌리기, 브랜치 병합, 원격 저장소 협업까지 실무에서 자주 사용하는 Git 명령어와 워크플로우를 익힙니다.

* **대상 환경:** Git 2.23 이상 (`git switch`, `git restore` 지원)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 설치 및 사용자 정보(`user.name`, `user.email`) 설정 완료 ([Git 설치 가이드](./git-installation.md) 참고)
- [ ] (원격 협업 시) 원격 저장소 URL 및 접근 권한

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 저장소 시작하기 (`init` / `clone`)

새 프로젝트를 시작하거나 기존 원격 저장소를 로컬로 내려받습니다.

```bash
# 현재 폴더를 새 Git 저장소로 초기화
git init

# 기존 원격 저장소를 로컬로 복제
git clone https://github.com/username/repository.git
```

> **팁:** 커밋에서 제외할 임시 파일, 빌드 산출물, 환경 변수 파일(`.env`) 등은 프로젝트 루트의 `.gitignore` 파일에 등록해 둡니다.

---

### Step 2. 변경 사항 추적 및 커밋하기 (`status` / `add` / `commit`)

작업한 파일을 스테이징 영역에 올리고 하나의 논리적 작업 단위로 커밋합니다.

```bash
# 현재 작업 상태(수정/스테이징/미추적 파일) 확인
git status

# 특정 파일만 스테이징 영역에 추가
git add README.md

# 현재 디렉터리 이하의 모든 변경 사항 추가
git add .

# 스테이징된 변경 사항을 메시지와 함께 커밋
git commit -m "feat: add user login validation"
```

---

### Step 3. 변경 내용과 이력 확인하기 (`diff` / `log`)

커밋 전후로 무엇이 바뀌었는지 확인하고 커밋 히스토리를 조회합니다.

```bash
# Working Directory에서 아직 스테이징하지 않은 변경 내용 보기
git diff

# 스테이징 영역에 올라간 변경 내용 보기
git diff --staged

# 커밋 이력을 한 줄 그래프로 깔끔하게 보기
git log --oneline --graph --all --decorate

# 최근 5개 커밋의 변경 파일 목록까지 보기
git log -n 5 --stat
```

---

### Step 4. 브랜치 생성, 이동 및 병합 (`branch` / `switch` / `merge`)

기능 개발이나 버그 수정을 위해 `main`을 직접 수정하지 않고, 목적별 접두사(`feature/기능명`, `fix/버그명`, `docs/문서명`)를 붙인 독립 브랜치를 만들어 작업한 뒤 병합합니다.

#### 방법 A: CLI (터미널) 사용

```bash
# 1. 브랜치 생성 전 기준 브랜치(main)를 최신 상태로 동기화
git switch main
git pull origin main

# 2. 브랜치 목록 확인 (원격 포함 시 -a)
git branch -a

# 3. 새 브랜치를 생성하고 즉시 이동 (현재 위치 확인: git branch 의 * 표시)
git switch -c feature/login

# 4. 원격 저장소(GitHub)에 새 브랜치 첫 업로드
git push -u origin feature/login

# 5. 작업 완료 후 기준 브랜치(main)로 이동해 병합 (병합 방향 주의!)
git switch main
git pull origin main
git merge feature/login

# 6. 병합 완료 후 더 이상 필요 없는 로컬 브랜치 삭제
git branch -d feature/login
```

#### 방법 B: GitHub Desktop (GUI) 사용

명령어 없이 시각적 화면으로 브랜치 생성·병합을 진행할 때도 기준은 동일합니다.

1. **기준 브랜치 최신화:** 상단 `Current branch` 탭에서 `main` 선택 후 우측 상단 **`Fetch origin`** (또는 **`Pull origin`**) 클릭
2. **새 브랜치 생성 및 원격 반영:**
   * `Current branch` 드롭다운 우측 상단 **`New branch`** 클릭 (단축키: `Ctrl + Shift + N` / Mac: `Cmd + Shift + N`)
   * 이름 입력 후 **`Create branch`** 클릭 시 즉시 해당 브랜치로 전환되며, 우측 상단 **`Publish branch`** 버튼으로 GitHub에 업로드할 수 있습니다.
3. **로컬 병합 및 정리:**
   * 작업 브랜치의 변경 사항을 모두 커밋한 뒤, 반드시 **`Current branch`를 병합 대상(`main`)으로 먼저 전환**하고 최신화합니다.
   * 상단 메뉴 **`Branch` → `Merge into current branch...`** (`Ctrl + Shift + M` / Mac: `Cmd + Shift + M`)에서 `feature/...`를 선택해 **`Create a merge commit`** 클릭 → **`Push origin`**으로 반영합니다.
   * 병합이 끝난 브랜치는 `Current branch` 목록에서 우클릭 → **`Delete...`**로 정리할 수 있습니다.

> **주의 (Best Practices):**
> * `main` 브랜치에서 직접 작업하지 말고 항상 새 브랜치를 분기하세요.
> * 작업 브랜치에 **커밋하지 않은 변경 사항**이 남아 있으면 브랜치 전환이나 병합 중 오류가 날 수 있으므로 항상 커밋(`Commit`) 또는 임시 저장(`Stash`) 상태를 먼저 확인하세요.

#### 병합 충돌(Merge Conflict)이 발생했을 때

1. `git status`로 충돌이 발생한 파일(`both modified`)을 확인합니다.
2. 파일을 열어 `<<<<<<<`, `=======`, `>>>>>>>` 마커 부분을 원하는 코드로 정리하고 마커를 삭제합니다.
3. 수정한 파일을 다시 스테이징하고 병합 커밋을 완료합니다. (GUI 해결 방법과 `diff3`·`rebase` 충돌 심화 절차는 [Git 충돌 해결 및 이력 복구 가이드](./git-conflict-and-recovery.md) 참고)

```bash
git add <충돌_해결한_파일>
git commit
```

---

### Step 5. 원격 저장소 동기화 및 협업 (`remote` / `fetch` / `pull` / `push`)

로컬 커밋을 원격 저장소에 올리고 다른 사람의 변경 사항을 내려받습니다.

```bash
# 연결된 원격 저장소 목록 및 URL 확인
git remote -v

# 새 로컬 저장소에 원격 저장소(origin) 연결 후 첫 푸시
git remote add origin https://github.com/username/repository.git
git push -u origin main

# 원격 저장소의 최신 커밋 정보만 가져오기 (로컬 브랜치 병합은 하지 않음)
git fetch origin

# 원격 변경 사항을 현재 로컬 브랜치에 내려받아 반영하기
git pull origin main

# 현재 로컬 브랜치의 커밋을 원격 저장소에 업로드하기
git push origin feature/login
```

---

### Step 6. 작업 임시 저장 및 되돌리기 (`stash` / `restore` / `reset` / `revert`)

상황에 맞게 안전하게 작업을 임시 보관하거나 실수를 되돌립니다.

```bash
# 아직 커밋하기 애매한 작업 내용을 임시 저장소에 보관하고 워킹 트리 비우기
git stash push -m "wip: login form"

# 보관해 둔 작업 목록 확인 및 다시 꺼내 적용하기
git stash list
git stash pop

# [주의] Working Directory의 특정 파일 수정 사항을 마지막 커밋 상태로 폐기
git restore path/to/file

# git add로 스테이징한 파일을 스테이징 취소(Unstage)만 하기 (수정 내용은 유지)
git restore --staged path/to/file

# 직전 커밋 메시지(또는 빠뜨린 스테이징 파일) 수정 (로컬 전용 커밋일 때만 권장)
git commit --amend -m "fix: update commit message"

# 이미 공유된 커밋을 취소하는 새로운 '되돌리기 커밋' 생성 (안전한 방법)
git revert <커밋_해시>

# 로컬 커밋 이력을 이전 시점으로 되돌리기 (--soft: 스테이징 유지, --mixed: 워킹트리 유지, --hard: 변경분 삭제)
git reset --soft HEAD~1
```

---

## 3. 동작 확인 (Verification)

일반적인 작업 사이클이 정상적으로 반영되었는지 아래 명령어로 점검합니다.

```bash
# 워킹 트리가 깨끗하고 원격 브랜치와 동기화되었는지 확인
git status

# 로컬과 원격(origin) 브랜치의 최신 커밋 위치가 일치하는지 확인
git log --oneline -n 5 --decorate
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `! [rejected] ... (non-fast-forward)` | 원격 브랜치에 로컬에 없는 새 커밋이 먼저 올라가 있음 | `git pull --rebase origin main` 또는 `git pull origin main`으로 먼저 동기화 후 다시 `git push` |
| `error: Your local changes to the following files would be overwritten by checkout/merge` | 커밋되지 않은 로컬 변경 사항이 대상 브랜치와 겹침 | 변경 사항을 `git commit` 하거나 `git stash`로 임시 보관한 뒤 이동/병합 수행 |
| `fatal: refusing to merge unrelated histories` | 서로 공통 조상 커밋이 없는 두 저장소(예: GitHub에서 README로 초기화한 저장소와 로컬 init 저장소) 병합 시도 | 의도한 병합이라면 `git pull origin main --allow-unrelated-histories` 실행 |
| `.gitignore`에 추가했는데도 계속 변경 사항이 잡힘 | `.gitignore` 등록 전에 이미 Git이 추적(Track) 중인 파일임 | `git rm --cached <파일명>`으로 인덱스 추적만 해제한 뒤 커밋 (로컬 파일은 유지됨) |
| `detached HEAD` 상태라는 경고 출력 | 브랜치가 아닌 특정 커밋 해시나 태그를 직접 체크아웃함 | 작업 내용을 보존하려면 `git switch -c <새_브랜치명>`으로 브랜치 생성 |

---

## 🔗 참고 자료

- [Pro Git Book (공식 한글판)](https://git-scm.com/book/ko/v2)
- [Git Cheat Sheet (GitHub Education)](https://education.github.com/git-cheat-sheet-education.pdf)
- 관련 문서: [Git 개념 정리](../concepts/git.md) · [Git 설치 방법 가이드](./git-installation.md) · [Git 충돌 해결 가이드](./git-conflict-and-recovery.md)
