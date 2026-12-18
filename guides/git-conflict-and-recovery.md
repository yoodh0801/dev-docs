[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](../concepts/git.md) | [Git 사용 가이드](./git-usage.md)

---

# 🛠️ Git 충돌 해결 및 이력 복구 심화 가이드

> **목적:** 병합(Merge)·리베이스(Rebase) 중 발생하는 충돌의 구조를 이해하고 해결하며, 실수로 삭제한 커밋·브랜치를 `reflog`로 복구하거나 `bisect`로 버그 원인을 추적합니다.

* **대상 환경:** Git 2.23 이상 (VS Code 등 에디터 연동 가능 환경)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 기본 사용법(`commit`, `branch`, `merge`, `rebase`) 이해 ([Git 사용 가이드](./git-usage.md) 참고)
- [ ] (시각적 병합 시) VS Code 또는 선호하는 Merge Tool 설치

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 3-Way Merge와 충돌 마커 구조 이해하기

Git은 두 브랜치가 갈라지기 직전의 **공통 조상(`base`)**, 내 브랜치(`ours`), 가져올 브랜치(`theirs`) 세 지점을 비교해 병합합니다. 같은 파일의 같은 줄을 양쪽에서 서로 다르게 수정하면 충돌(Conflict)이 발생합니다.

* **`diff3` 스타일 활성화 (강력 권장):** 공통 조상(`|||||||`) 코드까지 함께 보여 주어 왜 충돌했는지 파악하기 훨씬 쉬워집니다.

```bash
git config --global merge.conflictstyle diff3
```

* 충돌 마커 읽는 법 (`diff3` 기준):

```text
<<<<<<< HEAD (ours: 현재 내 브랜치의 변경 내용)
int maxHp = 120;
||||||| merged common ancestors (base: 분기 직전 원래 코드)
int maxHp = 100;
=======
int maxHp = 150;
>>>>>>> feature/balance (theirs: 병합할 브랜치의 변경 내용)
```

---

### Step 2. Merge 충돌 vs Rebase 충돌 해결하기

#### 경우 A: `git merge` 중 충돌 발생

```bash
# 1. 충돌 파일 목록 확인 (both modified)
git status

# 2. 파일을 열어 충돌 마커 정리 후 저장 (또는 VS Code Merge Editor 사용)

# 3. 해결한 파일 스테이징 및 병합 커밋 완료
git add <해결한_파일>
git commit

# (참고) 병합 자체를 중단하고 충돌 전 상태로 되돌리고 싶을 때
git merge --abort
```

#### 경우 B: `git rebase` 중 충돌 발생

Rebase는 커밋을 하나씩 차례로 재적용하므로, 여러 커밋에서 순차적으로 충돌이 날 수 있습니다.

```bash
# 1. 충돌 파일 수정 후 스테이징 (주의: commit이 아니라 rebase --continue 실행!)
git add <해결한_파일>
git rebase --continue

# (참고) 현재 커밋을 건너뛰거나 / Rebase 전체를 중단하고 원복할 때
git rebase --skip
git rebase --abort
```

* **반복 충돌 기억시키기 (`rerere`):** 같은 충돌 패턴을 매번 다시 풀지 않도록 Git이 해결 이력을 기억하게 할 수 있습니다.

```bash
git config --global rerere.enabled true
```

---

### Step 3. GUI(GitHub Desktop · VS Code) 및 Merge Tool 활용하기

#### 방법 A: GitHub Desktop + VS Code로 직관적으로 해결하기

GUI 환경에서는 충돌 알림 팝업과 에디터 편의 버튼을 활용해 실수 없이 마커를 제거할 수 있습니다.

1. **충돌 확인:** 병합(`Merge into current branch`) 또는 최신화(`Pull origin`) 중 충돌이 나면 *"Resolve conflicts before merging"* 팝업과 충돌 파일 수(`X conflicted files`)가 표시됩니다.
2. **에디터에서 코드 선택:** 충돌 파일 우측의 **`Open in Visual Studio Code`** 버튼을 누른 뒤, 코드 상단의 **`Accept Current Change`**(현재 브랜치 코드), **`Accept Incoming Change`**(가져온 코드), **`Accept Both Changes`**(둘 다 반영) 중 하나를 클릭하거나 직접 수정·마커 제거 후 **반드시 저장(`Ctrl + S` / Mac: `Cmd + S`)**합니다.
3. **병합 확정 또는 취소:** GitHub Desktop 팝업에서 모든 파일이 초록색 체크(**`No conflicts remaining`**)로 바뀌면 **`Continue merge`**(또는 `Commit merge`) → **`Push origin`**을 클릭합니다. 수정을 되돌리려면 하단 **`Abort merge`**를 눌러 충돌 직전 상태로 복구합니다.

#### 방법 B: Git `mergetool` (CLI) 연동하기

터미널에서 `git mergetool`로 VS Code 3-way 병합 편집기를 바로 띄우려면 아래 전역 설정을 등록합니다.

```bash
# VS Code를 기본 merge tool / diff tool로 등록
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'

# 충돌 상태에서 실행하면 VS Code 3-way 병합 편집기가 열림
git mergetool
```

---

### Step 4. 실수로 지운 커밋·브랜치 복구하기 (`git reflog`)

`git reset --hard`나 `git branch -D`로 커밋이나 브랜치를 잘못 지웠더라도, 로컬 저장소의 `HEAD` 이동 기록(`reflog`)은 기본적으로 일정 기간(기본 90일/접근 불가 객체 30일) 보존됩니다.

```bash
# 1. HEAD가 이동했던 모든 이력 조회 (해시값 확인)
git reflog

# 예시 출력:
# a1b2c3d HEAD@{0}: reset: moving to HEAD~2
# f9e8d7c HEAD@{1}: commit: feat: implement boss AI   <-- 복구하고 싶은 시점!

# 2. 해당 해시(f9e8d7c)로 브랜치를 새로 만들거나 reset으로 복원
git switch -c recover/boss-ai f9e8d7c
# 또는 현재 브랜치를 그 시점으로 복구:
git reset --hard f9e8d7c
```

---

### Step 5. 버그가 시작된 커밋 빠르게 찾기 (`git bisect`)

이전에 잘 되던 기능이 어느 커밋부터 망가졌는지 모를 때, 이진 탐색으로 범인 커밋을 찾습니다.

```bash
# 1. 이진 탐색 시작
git bisect start

# 2. 현재 커밋은 버그가 있음(bad), 과거 특정 커밋/태그는 정상이었음(good) 표시
git bisect bad
git bisect good v1.0.0

# 3. Git이 중간 커밋을 체크아웃해 줌 → 테스트 후 결과 입력 반복
git bisect good   # 정상인 경우
git bisect bad    # 버그가 재현되는 경우

# 4. 원인이 된 첫 번째 bad 커밋을 찾으면 탐색 종료 및 원래 브랜치로 복귀
git bisect reset
```

---

## 3. 동작 확인 (Verification)

```bash
# 충돌 마커(<<<<<<<, =======, >>>>>>>)가 코드에 남아있지 않은지 검사
git diff --check

# 현재 진행 중인 merge / rebase 상태가 남아있지 않고 깨끗한지 확인
git status
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 충돌 해결 후 `git commit` 했는데 마커(`<<<<<<<`)가 그대로 들어감 | 파일을 저장하지 않았거나 일부 마커를 남긴 채 스테이징함 | `git diff --check`로 잔여 마커 확인 후 수정, 로컬 커밋이면 `git commit --amend`로 정리 |
| `git mergetool` 실행 시 `*.orig` 백업 파일이 생김 | Git이 충돌 해결 전 원본 백업 파일을 생성함 | `git config --global mergetool.keepBackup false` 설정 (기존 파일은 삭제) |
| `git reset --hard` 후 커밋이 완전히 사라진 것 같음 | 브랜치 포인터만 뒤로 이동했고 객체는 아직 `.git`에 남아 있음 | `git reflog`에서 직전 커밋 해시를 찾아 브랜치 생성 또는 `reset`으로 복구 |
| 파일 하나만 상대방(또는 내) 버전 전체로 바로 덮어쓰고 싶음 | 파일 전체를 한쪽 기준으로 선택하는 편이 나은 경우 | `git checkout --ours <파일>`(내 변경) 또는 `git checkout --theirs <파일>`(상대 변경) 후 `git add` *(주의: Rebase 중에는 `ours`/`theirs` 의미가 반대로 바뀜)* |
| 팀 프로젝트에서 동일한 병합 충돌이 자꾸 반복됨 | 기준 브랜치(`main`)와 작업 격차가 크거나 동일 파일을 동시 수정함 | 작업 시작 전·중간에 수시로 `main` 최신 변경 사항을 반영하고, 팀원 간 작업 파일·기능 영역을 사전에 분리 |

---

## 🔗 참고 자료

- [Git 공식 문서 - git-mergetool](https://git-scm.com/docs/git-mergetool)
- [Git 공식 문서 - git-reflog](https://git-scm.com/docs/git-reflog)
- [Git 공식 문서 - git-bisect](https://git-scm.com/docs/git-bisect)
- 관련 문서: [Git 개념 정리](../concepts/git.md) · [Git 사용 방법 가이드](./git-usage.md)
