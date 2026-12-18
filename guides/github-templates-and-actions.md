[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [GitHub 개념](../concepts/github.md) | [GitHub 협업 가이드](./github-collaboration.md)

---

# 🛠️ GitHub 템플릿 · CLI(`gh`) · Actions 기초 가이드

> **목적:** GitHub 저장소에 Issue/PR 템플릿을 배치해 협업 품질을 높이고, GitHub CLI(`gh`)와 GitHub Actions를 통해 기본 CI(자동 빌드/검사) 파이프라인을 구축합니다.

* **대상 환경:** GitHub 저장소, Git + (선택) GitHub CLI (`gh`)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] GitHub 저장소 및 기본 PR 협업 흐름 이해 ([GitHub 협업 가이드](./github-collaboration.md) 참고)
- [ ] (CLI 사용 시) [GitHub CLI (`gh`)](https://cli.github.com/) 설치 및 `gh auth login` 완료

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. Pull Request 템플릿 만들기

저장소의 `.github/pull_request_template.md` 경로에 파일을 두면, 새 PR을 열 때마다 본문이 자동으로 채워집니다.

```markdown
<!-- 파일 경로: .github/pull_request_template.md -->
## 변경 사항 요약
- 어떤 기능/버그를 수정했는지 간단히 작성합니다.

## 관련 이슈
- Closes #이슈번호

## 테스트 및 확인 사항
- [ ] 로컬 빌드 및 실행 확인
- [ ] 관련 문서/테스트 업데이트 완료
```

---

### Step 2. Issue 템플릿 만들기

`.github/ISSUE_TEMPLATE/` 폴더에 목적별 마크다운(또는 YAML Form) 파일을 추가합니다.

```markdown
<!-- 파일 경로: .github/ISSUE_TEMPLATE/bug_report.md -->
---
name: 버그 리포트
about: 재현 가능한 오류나 예상과 다른 동작을 제보합니다.
title: "[Bug] "
labels: bug
---

## 문제 현상
- 

## 재현 방법
1. 
2. 

## 기대 동작 vs 실제 동작
- 기대: 
- 실제: 

## 환경 정보
- OS / 엔진·런타임 버전:
```

---

### Step 3. GitHub Actions로 기본 CI 워크플로우 추가하기

`.github/workflows/` 아래에 YAML 파일을 작성하면 `push`나 `pull_request` 시 자동으로 빌드·테스트를 실행할 수 있습니다.

```yaml
# 파일 경로: .github/workflows/ci.yml
name: CI Check

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore & Build & Test
        run: |
          dotnet restore
          dotnet build --no-restore --configuration Release
          dotnet test --no-build --configuration Release
```

---

### Step 4. GitHub CLI(`gh`)로 터미널에서 빠르게 Issue/PR 다루기

브라우저를 열지 않고도 터미널에서 바로 Issue와 PR을 조회·생성할 수 있습니다.

```bash
# 1. GitHub 로그인 (최초 1회)
gh auth login

# 2. 현재 저장소의 열린 이슈 / PR 목록 보기
gh issue list
gh pr list

# 3. 현재 브랜치에서 대화형으로 PR 생성하기
gh pr create --fill

# 4. PR 체크(Actions CI) 상태 확인 및 브라우저로 열기
gh pr checks
gh pr view --web
```

---

## 3. 동작 확인 (Verification)

```bash
# 1. .github 아래에 템플릿 및 워크플로우 파일이 올바른 경로에 있는지 확인
ls -la .github/ .github/ISSUE_TEMPLATE/ .github/workflows/

# 2. GitHub 웹 저장소의 [Actions] 탭에서 워크플로우 실행 성공(녹색 체크) 여부 확인
gh run list --limit 5
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| PR을 열어도 템플릿이 자동 적용되지 않음 | 파일 경로 또는 파일명 오타 | 정확히 `.github/pull_request_template.md` 경로인지 확인 (기본 브랜치에 커밋되어 있어야 함) |
| GitHub Actions 워크플로우가 실행되지 않음 | YAML 문법 들여쓰기 오류 또는 `.github/workflows/` 경로 오류 | 탭(Tab) 대신 스페이스 2칸 들여쓰기 사용, 확장자 `.yml` / `.yaml` 확인 |
| Actions 실행 중 권한 오류 (`Resource not accessible by integration`) | 워크플로우의 `GITHUB_TOKEN` 쓰기 권한 부족 | 저장소 `Settings > Actions > General`에서 Workflow permissions 확인 |
| 비밀 키/토큰이 워크플로우에 필요함 | 코드에 하드코딩하면 보안 노출됨 | `Settings > Secrets and variables > Actions`에 등록 후 `${{ secrets.MY_KEY }}`로 참조 |

---

## 🔗 참고 자료

- [GitHub Docs - About issue and pull request templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests)
- [GitHub Docs - Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- 관련 문서: [GitHub 개념 정리 (`.github` · `CODEOWNERS` 구조 포함)](../concepts/github.md) · [GitHub 협업 워크플로우 가이드](./github-collaboration.md)
