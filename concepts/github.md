[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](./git.md) | [GitHub 협업 가이드](../guides/github-collaboration.md)

---

# 💡 GitHub (원격 저장소 호스팅 및 협업 플랫폼)

> **핵심 요약:** GitHub는 분산 버전 관리 도구인 Git 저장소를 클라우드에 호스팅하고, Pull Request·Issue·코드 리뷰·`.github` 템플릿·CI/CD(GitHub Actions) 등 팀 협업 기능을 제공하는 웹 기반 개발 플랫폼입니다.

* **분류:** 개발 도구 / 협업 플랫폼
* **관련 키워드:** `#GitHub` `#PullRequest` `#Issue` `#Fork` `#CodeReview` `#GitHubActions` `#DotGithub` `#CODEOWNERS`

---

## 1. 개요 및 등장 배경 (Why)

로컬에서 Git으로 버전 관리를 하더라도 다른 사람과 코드를 공유하고, 변경 사항을 검토한 뒤 안전하게 합치려면 **중앙 허브 역할의 원격 저장소 플랫폼**이 필요합니다.

* **핵심 비유:** 개발자들의 **클라우드형 공동 작업실**이자 온라인 프로젝트 관리 허브입니다.
* **통합 워크플로우:** 단순히 Git 파일을 올려두는 서버를 넘어, **이슈 추적 → 코드 변경 제안(PR) → 코드 리뷰 → 자동 테스트/배포(Actions) → 릴리즈**까지 소프트웨어 개발 생명주기 전체를 하나의 워크플로우로 묶어 줍니다.

---

## 2. 핵심 구성 요소와 동작 구조 (How)

### 2.1 협업 워크플로우와 주요 기능

```text
[Issue] 할 일/버그 정의
   │
   ▼
[Branch / Fork] 작업 공간 분리 및 로컬 Git 커밋
   │
   ▼
[Pull Request (PR)] 변경 사항 반영 요청
   │
   ├──▶ [Code Review] 팀원 피드백 및 수정
   └──▶ [GitHub Actions (CI)] 자동 빌드/테스트 검증
   │
   ▼
[Merge to main] 메인 브랜치 반영 및 Issue 자동 종료 (Closes #번호)
```

* **Repository (저장소):** 프로젝트 파일과 Git 커밋 히스토리를 보관하는 단위 (`Public` / `Private`).
* **Fork (포크):** 타인 또는 조직의 저장소를 내 계정으로 통째로 복제해 오는 기능(주로 오픈소스 기여 시 사용).
* **Issue (이슈):** 버그 리포트, 기능 제안, 작업 할 일을 기록하고 담당자(`Assignee`)와 라벨(`Label`)로 관리합니다.
* **Pull Request (PR):** "내가 작업한 브랜치(또는 Fork)의 변경 사항을 대상 브랜치에 병합해 주세요"라고 공식적으로 요청하고, diff를 보며 줄 단위로 코드 리뷰를 주고받는 공간입니다.
* **GitHub Actions:** 푸시·PR 같은 이벤트가 발생할 때 빌드, 테스트, 린트, 배포를 자동으로 실행하는 내장 CI/CD 도구입니다.
* **Releases & Tags:** 특정 Git 태그(예: `v1.0.0`) 시점의 변경 이력과 빌드 결과물(실행 파일 등)을 패키지로 배포합니다.

### 2.2 `.github` 디렉터리와 협업 양식 표준화

팀원마다 버그 제보나 PR 설명 형식이 제각각이면 맥락 누락으로 코드 리뷰가 지연됩니다. 저장소 최상단(또는 `docs/`)에 **`.github/` 숨김 디렉터리**를 두고 정해진 규칙대로 파일을 배치하면 GitHub UI와 자동화 이벤트가 이를 자동으로 인식해 반영합니다.

```text
.github/
├── ISSUE_TEMPLATE/          # 이슈(버그 제보, 기능 요청 등) 선택 양식 (.md / .yml 폼)
├── PULL_REQUEST_TEMPLATE.md # PR 생성 시 본문에 자동 채워지는 체크리스트 양식
├── workflows/               # GitHub Actions 자동화 워크플로우 (.yml)
└── CODEOWNERS               # 특정 경로/파일 변경 시 코드 리뷰어 자동 지정 규칙
```

* **커뮤니케이션 일관성 및 루트 격리:** 재현 경로, 환경 정보, 테스트 체크리스트 등 필수 정보 누락을 방지하면서 협업용 설정 파일을 실제 소스 코드와 분리할 수 있습니다.
* **온보딩 효율화:** 신규 참여자나 외부 기여자도 별도 교육 없이 `New Issue` / `New Pull Request` 화면에서 팀의 협업 규칙을 자연스럽게 따르게 됩니다.

---

## 3. Git vs GitHub 비교

| 구분 | Git | GitHub |
| :--- | :--- | :--- |
| **정체** | 로컬에 설치해 쓰는 분산 버전 관리 **프로그램(CLI)** | Git 저장소를 온라인에 호스팅하는 **웹 플랫폼/서비스** |
| **네트워크** | 오프라인에서도 커밋·브랜치·이력 조회 가능 | 원격 공유, PR, 이슈 등 협업 기능에 인터넷 필요 |
| **핵심 기능** | 스냅샷 커밋, 브랜치, 병합, diff, 로그 추적 | PR 코드 리뷰, Issue 관리, Actions(CI/CD), 권한/보안 관리 |
| **대안** | (버전 관리 도구 영역) Mercurial, SVN 등 | GitLab, Bitbucket, Gitea 등 |

---

## 4. 예제 흐름 (PR과 Issue 연결)

```markdown
<!-- PR 본문에 아래 키워드를 포함하면 main에 병합될 때 해당 Issue가 자동으로 닫힙니다 -->
Closes #15
Fixes #23
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **민감 정보 업로드 절대 금지:** `Public` 저장소는 물론 `Private` 저장소라도 API 키, DB 비밀번호, 개인 인증서를 커밋해 푸시하면 히스토리에 영구히 남습니다. 반드시 `.gitignore`와 GitHub Secrets를 사용하세요.
* **GitHub 저장소 용량 제한:** GitHub는 단일 파일 `100MB` 초과 푸시를 차단하며, `50MB` 이상부터 경고를 띄웁니다. 대용량 에셋은 [Git LFS](../guides/git-lfs.md)를 사용해야 합니다.
* **클라우드 의존성 및 폐쇄망 한계:** 인터넷 연결이 끊기거나 GitHub 장애가 발생하면 PR·이슈 등 원격 협업 기능을 사용할 수 없습니다. 외부 망이 차단된 폐쇄망 환경에서는 온프레미스 솔루션(GitHub Enterprise Server, 자체 구축 GitLab 등)이 필요하며, 엔터프라이즈 고급 보안·대규모 사용에는 유료 플랜이 요구됩니다.
* **`.github` 양식 피로도와 플랫폼 종속성:** `.github/` 템플릿·Actions 규약은 GitHub 전용이므로 타 플랫폼 이전 시 마이그레이션이 필요합니다. 또한 혼자 실험하는 개인 토이 프로젝트에 과도한 템플릿을 도입하거나(오버엔지니어링), 필수 입력 항목을 지나치게 복잡하게 설계하면 작성자가 양식 기입을 회피하는 역효과가 납니다.
* **기본 브랜치 보호:** 혼자 쓰는 저장소가 아니라면 `main` 직접 푸시를 막고 PR + 최소 1개 리뷰/CI 체크를 통과하도록 설정하는 것이 안전합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **Git**이 버전 관리 엔진이라면, **GitHub**는 그 위에서 **Issue·PR·코드 리뷰·CI/CD**로 협업을 굴리는 클라우드 개발 플랫폼입니다.
2. **`.github/` 디렉터리**(`ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `workflows/`, `CODEOWNERS`)를 활용하면 팀 규모에 맞춰 협업 양식과 자동화 규칙을 표준화할 수 있습니다.
3. 민감 정보는 커밋하지 않고, `100MB` 이상의 대용량 파일은 **Git LFS**로 분리 관리하며, 팀 프로젝트에서는 기본 브랜치 보호 규칙을 적용해야 합니다.

---

## 🔗 참고 자료

- [GitHub 공식 문서 (Get Started)](https://docs.github.com/en/get-started)
- 관련 가이드: [GitHub 협업 워크플로우 가이드](../guides/github-collaboration.md) · [GitHub 템플릿 및 Actions 기초 가이드](../guides/github-templates-and-actions.md)
