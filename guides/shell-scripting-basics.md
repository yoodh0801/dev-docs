[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [터미널·셸 개념](../concepts/terminal-and-shell.md) | [터미널 기본 사용법](./terminal-basics.md)

---

# 🛠️ 셸 스크립팅 기초 가이드 (Bash & PowerShell)

> **목적:** 반복적인 빌드, 파일 정리, 환경 점검 작업을 Bash(`.sh`) 및 PowerShell(`.ps1`) 스크립트로 작성해 안전하게 자동화합니다.

* **대상 환경:** Bash 4+ (Linux / macOS / Git Bash), PowerShell 5.1+ / 7+ (Windows)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] 기본 CLI 탐색 및 명령어 실행 방법 숙지 ([터미널 기본 사용법 가이드](./terminal-basics.md) 참고)
- [ ] 텍스트 에디터 (VS Code 등 — 줄바꿈 LF/CRLF 확인 가능)

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. Bash 스크립트(`.sh`) 기본 구조 작성

Linux/macOS 서버나 CI(GitHub Actions 등)에서 가장 널리 쓰이는 형식입니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. 변수 선언 (= 양옆에 공백이 있으면 안 됨!)
PROJECT_NAME="dev-docs"
TARGET_DIR="${1:-./dist}"   # 첫 번째 인자($1)가 없으면 기본값 ./dist 사용

echo "=== [$PROJECT_NAME] 빌드 준비 시작 ==="

# 2. 조건문: 디렉터리 존재 여부 확인 (-d: 디렉터리, -f: 파일)
if [ ! -d "$TARGET_DIR" ]; then
  echo "폴더가 없어 새로 생성합니다: $TARGET_DIR"
  mkdir -p "$TARGET_DIR"
fi

# 3. 반복문: 현재 폴더의 .md 파일 개수 세기
COUNT=0
for file in *.md; do
  [ -e "$file" ] || continue
  echo "확인됨: $file"
  COUNT=$((COUNT + 1))
done

echo "총 ${COUNT}개의 마크다운 파일 확인 완료"
```

* **`set -euo pipefail` 의미 (실수 방지용 안전장치):**
  * `-e`: 명령어가 0이 아닌 종료 코드를 반환하면 즉시 스크립트 중단
  * `-u`: 정의되지 않은 변수 사용 시 에러 처리
  * `-o pipefail`: 파이프(`|`) 중간 단계에서 발생한 오류도 실패로 간주

---

### Step 2. Bash 스크립트 실행 권한 부여 및 실행

```bash
# 실행 권한(+x) 부여 (최초 1회)
chmod +x ./build_check.sh

# 스크립트 실행 (인자 전달 가능)
./build_check.sh ./output
```

---

### Step 3. PowerShell 스크립트(`.ps1`) 기본 구조 작성

Windows 로컬 개발 환경(Unity/Unreal 빌드 자동화, 파일 일괄 처리 등)에서 유용합니다.

```powershell
# 파일 경로: build_check.ps1
param(
    [string]$TargetDir = ".\dist"
)

$ErrorActionPreference = "Stop"
$ProjectName = "dev-docs"

Write-Host "=== [$ProjectName] 점검 시작 ==="

# 1. 조건문: 폴더 존재 확인 후 생성
if (-not (Test-Path $TargetDir)) {
    Write-Host "폴더를 생성합니다: $TargetDir"
    New-Item -ItemType Directory -Path $TargetDir | Out-Null
}

# 2. 반복문: 현재 폴더의 .md 파일 목록 처리
$mdFiles = Get-ChildItem -File -Filter "*.md"
foreach ($file in $mdFiles) {
    Write-Host "확인됨: $($file.Name) ($($file.Length) bytes)"
}

Write-Host "총 $($mdFiles.Count)개의 마크다운 파일 확인 완료"
```

---

### Step 4. PowerShell 실행 정책 확인 및 실행

Windows 기본 설정에서는 `.ps1` 스크립트 실행이 제한되어 있을 수 있습니다.

```powershell
# 현재 사용자 범위에서 로컬 스크립트 실행 허용 (최초 1회)
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

# 스크립트 실행
.\build_check.ps1 -TargetDir ".\output"
```

---

## 3. 동작 확인 (Verification)

```bash
# Bash 문법 오류 사전 검사 (실행하지 않고 구문만 체크)
bash -n ./build_check.sh

# 실행 시 각 줄이 어떻게 확장되어 실행되는지 디버깅 트레이스 출력
bash -x ./build_check.sh
```

```powershell
# PowerShell 스크립트 실행 후 직전 종료 성공 여부($?) 확인
.\build_check.ps1
$?
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `/usr/bin/env: 'bash\r': No such file or directory` 또는 `^M: bad interpreter` | `.sh` 파일이 Windows 줄바꿈(`CRLF`)으로 저장됨 | 에디터에서 줄바꿈을 **`LF`**로 변경해 저장하거나 `.gitattributes`에 `*.sh text eol=lf` 설정 |
| `Permission denied` (`./script.sh` 실행 시) | 파일에 실행 권한(`x`)이 없음 | `chmod +x ./script.sh` 실행 (또는 `bash ./script.sh`로 실행) |
| `이 시스템에서 스크립트를 실행할 수 없으므로...` (PowerShell) | PowerShell `ExecutionPolicy`가 `Restricted` 상태 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 실행 |
| Bash에서 `VAR = "abc"` 작성 시 `command not found` | 변수 대입 `=` 앞뒤에 공백이 들어감 | `VAR="abc"`처럼 `=` 양옆 공백 제거 |
| 공백이 있는 경로/파일명을 반복문으로 돌릴 때 파일이 쪼개짐 | 변수 확장 시 큰따옴표(`"$file"`)를 생략함 | 항상 `"$var"` 형태로 쌍따옴표를 감싸서 사용 |

---

## 🔗 참고 자료

- [ShellCheck (Bash 스크립트 정적 분석 도구)](https://www.shellcheck.net/)
- [Microsoft Learn - about_Scripts (PowerShell)](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scripts)
- 관련 문서: [터미널·셸 개념 정리](../concepts/terminal-and-shell.md) · [터미널 기본 사용법 가이드](./terminal-basics.md)
