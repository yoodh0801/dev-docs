[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [터미널·셸 개념](../concepts/terminal-and-shell.md) | [셸 스크립팅 가이드](./shell-scripting-basics.md)

---

# 🛠️ 터미널 기본 사용법 가이드 (Bash & PowerShell)

> **목적:** 파일·디렉터리 탐색, 텍스트 검색, 파이프/리다이렉션, 프로세스 및 네트워크 확인 등 개발자가 매일 사용하는 핵심 CLI 명령어를 익힙니다.

* **대상 환경:** Windows PowerShell 5.1+ / PowerShell 7, macOS Zsh, Linux Bash (Git Bash 포함)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] 터미널 앱 실행 (Windows: Windows Terminal / PowerShell / Git Bash, macOS/Linux: Terminal)
- [ ] 터미널·셸·경로 기본 개념 이해 ([터미널·셸 개념 정리](../concepts/terminal-and-shell.md) 참고)

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 디렉터리 이동 및 탐색하기

현재 위치를 파악하고 폴더 간 이동 및 목록 조회를 수행합니다.

| 작업 | Bash / Zsh (Linux · macOS · Git Bash) | Windows PowerShell |
| :--- | :--- | :--- |
| 현재 경로 출력 | `pwd` | `Get-Location` (`pwd`) |
| 파일/폴더 목록 | `ls -la` (숨김·상세 포함) | `Get-ChildItem -Force` (`ls -Force`) |
| 폴더 이동 | `cd path/to/dir`, `cd ..`, `cd ~` | `Set-Location path\to\dir` (`cd ..`) |
| 폴더 생성 | `mkdir -p a/b/c` | `New-Item -ItemType Directory -Path a\b\c` (`mkdir a\b\c`) |

---

### Step 2. 파일 생성, 복사, 이동, 삭제 및 내용 확인

```bash
# === Bash / Zsh ===
touch note.txt                   # 빈 파일 생성
cp note.txt note_backup.txt      # 파일 복사 (폴더는 cp -r)
mv note_backup.txt archive/      # 파일 이동 또는 이름 변경
rm note.txt                      # 파일 삭제 (폴더는 rm -rf 주의!)
cat README.md                    # 파일 전체 내용 출력
head -n 20 app.log               # 앞 20줄 보기
tail -f app.log                  # 실시간 로그 추가분 추적
```

```powershell
# === PowerShell ===
New-Item -ItemType File note.txt              # 빈 파일 생성
Copy-Item note.txt note_backup.txt            # 파일 복사 (폴더는 -Recurse)
Move-Item note_backup.txt archive\            # 파일 이동 또는 이름 변경
Remove-Item note.txt                          # 파일 삭제 (폴더는 -Recurse -Force)
Get-Content README.md                         # 파일 전체 내용 출력
Get-Content app.log -TotalCount 20            # 앞 20줄 보기
Get-Content app.log -Wait -Tail 20            # 실시간 로그 추가분 추적
```

> **주의:** `rm -rf`나 `Remove-Item -Recurse -Force`는 휴지통을 거치지 않고 즉시 영구 삭제하므로 실행 전 경로를 반드시 확인하세요.

---

### Step 3. 파일 및 문자열 검색하기 (`find` / `grep`)

로그에서 에러를 찾거나 프로젝트 내 특정 파일·코드를 빠르게 검색합니다.

```bash
# === Bash / Zsh ===
# 현재 폴더 이하에서 확장자가 .md인 파일 찾기
find . -name "*.md"

# 폴더 전체에서 "TODO" 문자열 대소문자 무시(-i) + 줄 번호(-n) 포함 검색
grep -rn -i "TODO" ./src
```

```powershell
# === PowerShell ===
# 현재 폴더 이하에서 확장자가 .md인 파일 찾기
Get-ChildItem -Recurse -Filter "*.md"

# 폴더 전체에서 "TODO" 문자열 검색
Select-String -Path ".\src\*" -Pattern "TODO" -CaseSensitive:$false
```

---

### Step 4. 파이프(`|`), 리다이렉션(`>`, `>>`), 환경 변수 다루기

```bash
# === Bash / Zsh ===
# 명령어 결과를 파일로 저장 (>) 및 이어쓰기 (>>)
ls -la > files.txt
echo "done" >> files.txt

# 파이프로 검색 결과 줄 수 세기
grep -i "error" app.log | wc -l

# 현재 세션 환경 변수 확인 및 임시 설정
printenv PATH
export API_ENV=dev
```

```powershell
# === PowerShell ===
# 명령어 결과를 UTF-8 파일로 저장 및 이어쓰기
Get-ChildItem | Out-File -Encoding utf8 files.txt
"done" | Add-Content -Encoding utf8 files.txt

# 파이프로 에러 줄 수 세기
(Select-String -Path app.log -Pattern "error").Count

# 현재 세션 환경 변수 확인 및 임시 설정
$env:PATH -split ';'
$env:API_ENV = "dev"
```

---

### Step 5. 프로세스, 포트 및 네트워크 상태 확인

개발 서버가 이미 포트를 점유하고 있거나 API 응답을 확인해야 할 때 자주 사용합니다.

```bash
# === Bash / Zsh ===
ps aux | grep dotnet              # 실행 중인 프로세스 찾기
kill -9 <PID>                     # 프로세스 강제 종료
lsof -i :8080                     # 8080 포트 사용 프로세스 확인 (macOS/Linux)
curl -I https://example.com       # HTTP 응답 헤더 확인
```

```powershell
# === PowerShell ===
Get-Process | Where-Object { $_.ProcessName -match "dotnet" }
Stop-Process -Id <PID> -Force
Get-NetTCPConnection -LocalPort 8080 | Select-Object LocalPort, State, OwningProcess
Invoke-WebRequest -Uri https://example.com -Method Head
```

---

### Step 6. 터미널 생산성 단축키 익히기

| 단축키 | 동작 |
| :--- | :--- |
| `Tab` | 파일명·폴더명·명령어 자동 완성 |
| `↑` / `↓` | 이전/다음 실행 명령어 히스토리 탐색 |
| `Ctrl + C` | 현재 실행 중인 명령어/프로세스 즉시 중단 |
| `Ctrl + R` | 과거 입력한 명령어 키워드 역방향 검색 (Bash/Zsh, 최신 PowerShell PSReadLine) |
| `Ctrl + L` / `clear` | 터미널 화면 정리 |

---

## 3. 동작 확인 (Verification)

```bash
# Bash: 현재 위치, 셸 종류, 명령어 실행 경로 확인
pwd && echo $SHELL && which git
```

```powershell
# PowerShell: 현재 위치, 버전, 명령어 실행 경로 확인
Get-Location; $PSVersionTable.PSVersion; Get-Command git
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `No such file or directory` / 경로를 찾을 수 없음 | 현재 작업 폴더 위치 착각 또는 공백 포함 경로 미인용 | `pwd`로 위치 확인 후 공백이 있는 경로는 `"..."`로 감싸기 |
| `Permission denied` (Linux/macOS) | 관리자 권한이 필요하거나 파일 실행 권한(`+x`)이 없음 | 필요 시 `sudo` 사용 또는 스크립트에 `chmod +x <파일>` 부여 |
| PowerShell에서 `&&` 사용 시 문법 오류 | Windows PowerShell 5.1은 `&&` 체이닝을 지원하지 않음 | `;`로 구분하고 `$LASTEXITCODE` 또는 `$?` 확인 (또는 PowerShell 7+ 사용) |
| `command not found` / 인식되지 않는 명령 | 프로그램이 설치되지 않았거나 `PATH` 환경 변수에 없음 | 설치 확인 후 실행 파일 경로를 시스템 `PATH`에 추가하고 터미널 재시작 |
| `Address already in use` (포트 충돌) | 이전 서버 프로세스가 백그라운드에서 해당 포트를 점유 중 | `lsof -i :<포트>`(Unix) 또는 `Get-NetTCPConnection -LocalPort <포트>`(Windows)로 PID 확인 후 종료 |

---

## 🔗 참고 자료

- [Missing Semester - The Shell (MIT)](https://missing.csail.mit.edu/2020/course-shell/)
- [Microsoft Learn - PowerShell 기본 명령어](https://learn.microsoft.com/powershell/scripting/learn/ps101/01-getting-started)
- 관련 문서: [터미널·셸 개념 정리](../concepts/terminal-and-shell.md) · [셸 스크립팅 기초 가이드](./shell-scripting-basics.md)
