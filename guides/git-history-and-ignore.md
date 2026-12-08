[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](../concepts/git.md) | [Git 사용 가이드](./git-usage.md)

---

# 🛠️ Git 커밋 컨벤션 및 `.gitignore` · `.gitattributes` 가이드

> **목적:** 읽기 좋은 커밋 이력을 남기는 컨벤션과, 불필요한 파일 제외(`.gitignore`) 및 OS 간 파일 속성 통일(`.gitattributes`) 설정을 프로젝트에 적용합니다.

* **대상 환경:** Git 전 버전 (Windows / macOS / Linux 팀 협업 환경)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 설치 및 기본 사용자 설정 완료 ([Git 설치 가이드](./git-installation.md) 참고)
- [ ] 버전 관리를 적용할 프로젝트 루트 디렉터리

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 커밋 메시지 컨벤션 정하기 (Conventional Commits)

커밋 메시지에 일관된 접두사(Type)를 붙이면 변경 목적을 빠르게 파악하고, 릴리즈 노트를 자동 생성할 수도 있습니다.

```text
<type>(선택적 scope): <subject>

(선택적 본문: 무엇을 왜 변경했는지 설명)

(선택적 푸터: Closes #12, BREAKING CHANGE 등)
```

| Type | 의미 | 예시 |
| :--- | :--- | :--- |
| `feat` | 새로운 기능 추가 | `feat(auth): add JWT refresh token endpoint` |
| `fix` | 버그 수정 | `fix(physics): prevent player falling through slope` |
| `docs` | 문서 추가 및 수정 | `docs: update Git installation guide` |
| `style` | 코드 포맷, 세미콜론 등 동작 변화 없는 수정 | `style: format scripts with dotnet-format` |
| `refactor` | 기능 변화 없는 코드 구조 개선 | `refactor: extract damage calculation helper` |
| `test` | 테스트 코드 추가 및 수정 | `test: add unit tests for inventory stack` |
| `chore` | 빌드 설정, 패키지, `.gitignore` 등 기타 작업 | `chore: update .gitignore for Unity 6` |

---

### Step 2. 의미 있는 단위로 나눠 스테이징하기 (`git add -p`)

한 번에 여러 작업을 수정했더라도 커밋은 **하나의 논리적 단위**로 분리하는 것이 좋습니다.

```bash
# 변경된 파일 내부의 블록(hunk) 단위로 대화형 스테이징 진행
git add -p
```

* 주요 입력 옵션: `y` (이번 블록 스테이징), `n` (건너뛰기), `s` (더 작은 단위로 쪼개기), `q` (종료)

---

### Step 3. `.gitignore` 작성 및 적용하기

빌드 산출물, 캐시, IDE 개인 설정, 민감 정보(`.env`, API 키)는 Git 추적에서 제외해야 합니다.

```gitignore
# 파일 경로: .gitignore (저장소 루트)

# 1. OS / 에디터 공통 임시 파일
.DS_Store
Thumbs.db
.vs/
.idea/
*.swp

# 2. 환경 변수 및 민감 정보
.env
.env.local
*.secrets

# 3. .NET / C# 빌드 산출물
bin/
obj/
*.user
*.suo

# 4. Unity 프로젝트 예시 (필요 시 포함)
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
*.csproj
*.sln

# 5. Unreal Engine 프로젝트 예시 (필요 시 포함)
Binaries/
DerivedDataCache/
Intermediate/
Saved/
```

> **팁:** 언어·엔진별 표준 템플릿은 [github/gitignore](https://github.com/github/gitignore) 저장소에서 바로 가져와 쓸 수 있습니다.

---

### Step 4. `.gitattributes`로 줄바꿈과 파일 속성 통일하기

Windows(CRLF)와 macOS/Linux(LF) 팀원이 함께 작업할 때 줄바꿈 차이로 불필요한 전체 파일 Diff가 생기는 것을 방지합니다.

```gitattributes
# 파일 경로: .gitattributes (저장소 루트)

# 모든 텍스트 파일의 줄바꿈 자동 정규화 (저장소 내부에는 LF로 저장)
* text=auto eol=lf

# Windows 전용 스크립트는 CRLF 유지
*.bat text eol=crlf
*.cmd text eol=crlf
*.ps1 text eol=crlf

# 셸 스크립트는 LF 강제
*.sh text eol=lf

# 바이너리 파일은 줄바꿈 변환 및 텍스트 diff 제외
*.png binary
*.jpg binary
*.wav binary
*.mp3 binary
*.fbx binary
*.dll binary
*.exe binary
```

---

## 3. 동작 확인 (Verification)

```bash
# 1. 특정 파일이 .gitignore의 어떤 규칙 때문에 무시되는지 확인
git check-ignore -v Library/test.txt

# 2. 현재 커밋 로그가 컨벤션에 맞게 깔끔히 기록되는지 확인
git log --oneline -n 10

# 3. .gitattributes 규칙이 파일에 어떻게 적용되는지 확인
git check-attr -a -- README.md
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `.gitignore`에 추가했는데도 `git status`에 계속 표시됨 | `.gitignore` 작성 전에 이미 Git이 추적(Track)한 적 있는 파일임 | `git rm -r --cached <경로>`로 인덱스 추적만 해제한 뒤 커밋 (로컬 파일은 유지됨) |
| 아무 코드도 안 바꿨는데 파일 전체가 수정(Modified)된 것으로 나옴 | 팀원 간 줄바꿈(CRLF vs LF) 설정 불일치 | `.gitattributes` 적용 후 `git add --renormalize .` 실행하여 줄바꿈 정규화 커밋 |
| 실수로 `.env`나 API 키 파일을 커밋·푸시함 | `.gitignore` 누락 상태에서 커밋 | `.gitignore` 등록 및 `git rm --cached` 처리 후, **노출된 키는 즉시 폐기·재발급** |
| 커밋 메시지가 너무 길거나 한 커밋에 여러 작업이 섞임 | 스테이징 전 작업 분리 미흡 | `git reset --soft HEAD~1` 후 `git add -p`로 작업별 커밋 분리 |

---

## 🔗 참고 자료

- [Conventional Commits 공식 명세](https://www.conventionalcommits.org/ko/)
- [GitHub 공식 .gitignore 템플릿 모음](https://github.com/github/gitignore)
- [Git 공식 문서 - gitattributes](https://git-scm.com/docs/gitattributes)
- 관련 문서: [Git 개념 정리](../concepts/git.md) · [Git LFS 가이드](./git-lfs.md)
