[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](../concepts/git.md) | [Git 사용 가이드](./git-usage.md)

---

# 🛠️ Git 설치 및 초기 설정 가이드

> **목적:** Windows, macOS, Linux 환경에 Git을 설치하고, 사용자 정보 및 기본 환경 설정과 원격 저장소(GitHub) 인증까지 완료합니다.

* **대상 환경:** Windows 10/11, macOS, Linux (Ubuntu/Debian, Fedora/RHEL)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] 터미널 실행 권한 (Windows: PowerShell / Git Bash, macOS/Linux: Terminal)
- [ ] 관리자 권한 (패키지 관리자 또는 설치 프로그램 실행용)
- [ ] (원격 저장소 연동 시) GitHub / GitLab 등 원격 저장소 계정

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. OS별 Git 설치

사용 중인 운영체제에 맞는 방법을 선택해 Git을 설치합니다.

#### Windows

* **방법 A: `winget` 패키지 관리자 사용 (권장)**

```powershell
winget install --id Git.Git -e --source winget
```

* **방법 B: 공식 설치 프로그램 사용**
  1. [Git 공식 다운로드 페이지](https://git-scm.com/downloads/win)에서 64-bit 설치 파일(`.exe`)을 다운로드합니다.
  2. 설치 마법사 진행 중 아래 옵션을 확인합니다.
     * 기본 에디터 선택: VS Code 등 선호 에디터 선택 (기본값: Vim)
     * 기본 브랜치 이름: `Override the default branch name for new repositories` → `main` 권장
     * 줄바꿈 설정: `Checkout Windows-style, commit Unix-style line endings` (Windows 기본 권장)
     * 인증 도우미: `Git Credential Manager` 활성화 유지

#### macOS

* **방법 A: Homebrew 사용 (권장)**

```bash
brew install git
```

* **방법 B: Xcode Command Line Tools 사용**

```bash
xcode-select --install
```

#### Linux

* **Ubuntu / Debian 계열**

```bash
sudo apt update
sudo apt install -y git
```

* **Fedora / RHEL 계열**

```bash
sudo dnf install -y git
```

---

### Step 2. 사용자 정보 및 기본 환경 설정

설치 직후 커밋 작성자 정보와 자주 쓰는 기본 옵션을 전역(`--global`)으로 설정합니다.

```bash
# 1. 커밋에 기록될 이름과 이메일 설정 (GitHub 계정 이메일과 일치 권장)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 2. git init 시 기본 브랜치 이름을 main으로 설정
git config --global init.defaultBranch main

# 3. 한글 파일명이 \354\262\230럼 이스케이프되어 깨져 보이지 않도록 설정
git config --global core.quotepath false
```

* **OS별 줄바꿈(Line Ending) 설정**

```bash
# Windows 환경 (체크아웃 시 CRLF, 커밋 시 LF로 변환)
git config --global core.autocrlf true

# macOS / Linux 환경 (커밋 시 CRLF를 LF로 변환)
git config --global core.autocrlf input
```

* **(선택) 기본 커밋 메시지 에디터 변경 (예: VS Code)**

```bash
git config --global core.editor "code --wait"
```

---

### Step 3. 원격 저장소(GitHub) 인증 설정

원격 저장소에 `push` / `pull` 하려면 인증 방식(HTTPS 또는 SSH) 중 하나를 설정해야 합니다.

* **방법 A: HTTPS + Git Credential Manager (가장 간편)**
  * Windows용 Git 및 최신 Git for Mac에는 `Git Credential Manager(GCM)`가 포함되어 있습니다.
  * 처음 `git push` 또는 `git clone` 시 브라우저 로그인 창이 뜨며, 로그인을 완료하면 자격 증명이 안전하게 캐시됩니다.

* **방법 B: SSH 키 등록**

```bash
# 1. Ed25519 방식의 SSH 키 생성
ssh-keygen -t ed25519 -C "your.email@example.com"

# 2. 공개키 내용 복사 후 GitHub Settings > SSH and GPG keys에 등록
cat ~/.ssh/id_ed25519.pub
```

---

## 3. 동작 확인 (Verification)

터미널을 새로 연 뒤 Git 버전과 설정값, SSH 연결(사용 시)을 확인합니다.

```bash
# Git 버전 확인 (예: git version 2.4x.x)
git --version

# 전역 설정 목록 및 설정 파일 경로 확인
git config --list --show-origin

# (SSH 방식 사용 시) GitHub SSH 연결 테스트
ssh -T git@github.com
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `git: command not found` 또는 `'git'은(는) 내부 또는 외부 명령...` | 설치 직후 기존 터미널 세션에 `PATH`가 반영되지 않음 | 터미널을 완전히 닫고 재시작한 뒤 다시 `git --version` 실행 |
| `Author identity unknown` (`Please tell me who you are`) | `user.name` 또는 `user.email` 미설정 | `git config --global user.name`, `user.email` 명령어로 작성자 정보 등록 |
| `git status`에서 한글 파일명이 `\354\225...` 형태로 출력됨 | Git 기본값(`core.quotepath = true`)이 비ASCII 문자를 8진수로 인코딩함 | `git config --global core.quotepath false` 실행 |
| `warning: LF will be replaced by CRLF` | Windows/Unix 간 줄바꿈 문자 차이 | 개인/팀 규칙에 맞춰 `core.autocrlf` 설정 또는 저장소에 `.gitattributes` 추가 |
| HTTPS 푸시 시 `Support for password authentication was removed` | GitHub가 일반 비밀번호 인증을 중단함 | Git Credential Manager 로그인 또는 Personal Access Token(PAT) / SSH 키 사용 |

---

## 🔗 참고 자료

- [Git 공식 다운로드](https://git-scm.com/downloads)
- [GitHub Docs - Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- 관련 문서: [Git 개념 정리](../concepts/git.md) · [Git 사용 방법 가이드](./git-usage.md)
