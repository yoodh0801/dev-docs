[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [터미널 기본 사용법](../guides/terminal-basics.md) | [셸 스크립팅 기초](../guides/shell-scripting-basics.md)

---

# 💡 터미널(Terminal) · 셸(Shell) · CLI 기본 개념

> **핵심 요약:** 터미널은 사용자가 글자를 입력하고 결과를 화면에 띄우는 **입출력 창(도구)**이고, 셸은 그 입력을 해석해 운영체제 커널에 전달·실행하는 **명령어 해석기(프로그램)**입니다.

* **분류:** 개발 도구 / OS · CLI 환경
* **관련 키워드:** `#Terminal` `#Shell` `#CLI` `#Bash` `#PowerShell` `#PATH` `#StandardStreams`

---

## 1. 개요 및 등장 배경 (Why)

GUI(그래픽 사용자 인터페이스)는 직관적이지만 반복 작업 자동화, 원격 서버 제어, 빌드/배포 파이프라인 구성에는 한계가 있습니다.

* **CLI (Command Line Interface)**는 텍스트 명령어를 통해 OS와 프로그램에 직접 지시하는 방식입니다.
* 게임 개발에서도 빌드 자동화, Git 버전 관리, 패키지 설치, 리눅스 게임 서버 접속 및 로그 분석을 위해 CLI와 셸 이해가 필수적입니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 터미널, 셸, 커널의 관계

```text
[사용자 입력] ──▶ [터미널 에뮬레이터] ──▶ [셸 (Shell)] ──▶ [OS 커널 (Kernel)]
  키보드 입력       화면 출력/입력 전달      명령어 해석       파일/프로세스/하드웨어 제어
                  (Windows Terminal,      (Bash, Zsh,
                   iTerm2, GNOME 등)       PowerShell)
```

* **터미널 (Terminal Emulator):** 글자를 입력받고 실행 결과를 화면에 렌더링해 주는 껍데기 앱 (예: Windows Terminal, iTerm2, macOS Terminal).
* **셸 (Shell):** 사용자가 입력한 명령어를 파싱하고 실행 파일을 찾아 실행하는 프로그램 (예: `bash`, `zsh`, `PowerShell`, `cmd`).

### 2.2 표준 스트림 (Standard Streams)과 파이프라인

셸에서 실행되는 모든 프로그램은 기본적으로 3개의 입출력 통로를 가집니다.

| 스트림 | 번호(FD) | 역할 | 리다이렉션 예시 |
| :--- | :---: | :--- | :--- |
| **`stdin`** | `0` | 표준 입력 (키보드 또는 파일/파이프 입력) | `command < input.txt` |
| **`stdout`** | `1` | 표준 출력 (정상 실행 결과) | `command > out.txt` (덮어쓰기), `>>` (이어쓰기) |
| **`stderr`** | `2` | 표준 에러 (오류 메시지) | `command 2> err.log`, `> all.log 2>&1` |

* **파이프 (`|`):** 앞 명령어의 `stdout`을 다음 명령어의 `stdin`으로 곧바로 연결해 여러 도구를 조합할 수 있습니다.
* **종료 코드 (Exit Code):** 프로세스가 종료될 때 셸에 돌려주는 숫자 상태로, **`0`은 성공**, `0`이 아닌 값(`1`, `2`, `127` 등)은 오류를 뜻합니다.

### 2.3 경로(Path)와 환경 변수(`PATH`)

* **절대 경로:** 루트(`/`, `C:\`)부터 시작하는 전체 위치 (예: `/usr/local/bin`, `C:\My Repositories\dev-docs`)
* **상대 경로:** 현재 작업 디렉터리(`.`) 기준의 위치 (`.` 현재 폴더, `..` 상위 폴더, `~` 홈 폴더)
* **환경 변수 `PATH`:** 프로그램 이름을 입력했을 때 셸이 실행 파일을 찾아볼 디렉터리 목록입니다. `git`, `dotnet`, `python`을 전체 경로 없이 실행할 수 있는 이유도 해당 실행 파일 폴더가 `PATH`에 등록되어 있기 때문입니다.

---

## 3. 주요 셸 비교

| 구분 | Bash / Zsh (POSIX 계열) | PowerShell (Windows / 크로스플랫폼) | CMD (Windows 명령 프롬프트) |
| :--- | :--- | :--- | :--- |
| **주 사용 환경** | Linux, macOS, Git Bash, WSL | Windows 기본 셸 (`.NET` 기반) | 레거시 Windows 배치(`.bat`) |
| **파이프 전달 방식** | 텍스트(문자열 스트림) 전달 | **.NET 객체(Object)** 전달 | 텍스트 전달 |
| **스크립트 확장자** | `.sh` | `.ps1` | `.bat`, `.cmd` |
| **장점** | 서버/CI 환경의 사실상 표준, 간결한 조합 | Windows 시스템 관리·객체 필터링 강력 | 가볍고 구형 스크립트 호환 |

---

## 4. 예제 코드 (스트림·파이프·종료 코드 확인)

```bash
# 1. 현재 셸 프로그램과 PATH 환경 변수 확인
echo $SHELL
echo $PATH

# 2. 파이프(|)로 파일 목록 중 .md 파일만 필터링하여 저장
ls -la | grep "\.md" > markdown_list.txt

# 3. 직전 명령어의 종료 코드 확인 (0이면 성공)
echo $?
```

```powershell
# PowerShell: 현재 실행 중인 프로세스 중 CPU 상위 5개 객체 선택
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **터미널과 셸 혼동:** Windows Terminal(터미널 앱) 안에서 PowerShell, CMD, Git Bash, WSL(Bash) 중 원하는 **셸**을 골라 띄울 수 있습니다.
* **리다이렉션 덮어쓰기 주의:** `>`는 기존 파일 내용을 **완전히 지우고 새로 쓰므로**, 로그를 누적할 때는 반드시 `>>`를 사용해야 합니다.
* **경로에 공백 포함 시 따옴표 필수:** `C:\My Repositories\dev-docs`처럼 공백이 있는 경로를 따옴표 없이 넘기면 두 개의 인자로 잘못 분리됩니다. 항상 `"경로"`로 감싸는 습관이 안전합니다.
* **Windows vs Unix 명령어 차이:** PowerShell에서는 `ls`, `cd`, `cat` 등이 별칭(Alias)으로 제공되긴 하지만, 실제 동작과 옵션(`ls -la` 등)은 Linux/macOS Bash와 다르므로 혼용 시 주의해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **터미널**은 화면 입출력을 담당하는 창이고, **셸(Bash, Zsh, PowerShell)**은 명령어를 해석해 커널에 실행을 요청하는 프로그램입니다.
2. 명령어는 **`stdin`/`stdout`/`stderr`** 스트림과 **종료 코드(`0`=성공)**를 통해 서로 연결(`|`, `>`)되며 자동화의 기반이 됩니다.
3. 실행 파일을 이름만으로 부를 수 있는 것은 **`PATH` 환경 변수** 덕분이며, Windows와 Unix 계열 셸의 문법 차이를 구분해 사용해야 합니다.

---

## 🔗 참고 자료

- [GNU Bash 공식 매뉴얼](https://www.gnu.org/software/bash/manual/)
- [Microsoft Learn - PowerShell 문서](https://learn.microsoft.com/powershell/)
- 관련 가이드: [터미널 기본 사용법 가이드](../guides/terminal-basics.md) · [셸 스크립팅 기초 가이드](../guides/shell-scripting-basics.md)
