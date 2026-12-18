[← dev-docs 홈](../README.md) | [concepts](../concepts/README.md) | **guides** | [notes](../notes/README.md) | [TIL](../TIL/README.md) | [templates](../templates/README.md)

---

# 🛠️ Guides (실용 가이드)

개발 환경 구축, 도구 사용법, 협업 워크플로우, 문서 작성, 트러블슈팅 등 단계별로 따라 할 수 있는 가이드를 정리하는 공간입니다.

## 📚 문서 목록

- [🛠️ Git 설치 및 초기 설정 가이드](./git-installation.md) — OS별 Git 설치, 사용자/인코딩/줄바꿈 기본 설정 및 GitHub 인증 가이드
- [🛠️ Git 사용 방법 가이드](./git-usage.md) — 저장소 생성/복제, 커밋, 브랜치 생성·병합(CLI & GitHub Desktop), 원격 동기화 및 트러블슈팅 가이드
- [🛠️ Git 커밋 컨벤션 및 `.gitignore` · `.gitattributes` 가이드](./git-history-and-ignore.md) — Conventional Commits 규칙, 부분 스테이징, 엔진/언어별 무시 패턴 및 줄바꿈 통일
- [🛠️ Git 충돌 해결 및 이력 복구 심화 가이드](./git-conflict-and-recovery.md) — 3-Way Merge, GitHub Desktop/VS Code·CLI 충돌 해결, Merge Tool 연동, `reflog` 복구 및 `bisect` 추적
- [🛠️ Git LFS (Large File Storage) 가이드](./git-lfs.md) — 대용량 바이너리 에셋 분리 관리, 추적 설정, File Locking 및 마이그레이션
- [🛠️ GitHub 협업 워크플로우 가이드](./github-collaboration.md) — 팀원 초대·권한 설정, Branch/Fork 협업, Issue·PR 생성(Web & Desktop), 코드 리뷰 반영 및 보호 규칙
- [🛠️ GitHub 템플릿 · CLI(`gh`) · Actions 기초 가이드](./github-templates-and-actions.md) — Issue/PR 템플릿 작성, GitHub CLI 활용 및 GitHub Actions 기본 CI 자동화 가이드
- [🛠️ 터미널 기본 사용법 가이드 (Bash & PowerShell)](./terminal-basics.md) — 파일·폴더 탐색, 검색, 파이프/리다이렉션, 프로세스·포트 확인 및 단축키 가이드
- [🛠️ 셸 스크립팅 기초 가이드 (Bash & PowerShell)](./shell-scripting-basics.md) — `.sh` / `.ps1` 기본 문법, 안전 옵션(`set -euo pipefail`), 실행 권한·실행 정책 및 자동화 기초
- [🛠️ 디자인 패턴 실전 적용 및 리팩토링 가이드](./design-patterns-in-practice.md) — `switch` 분기 리팩토링(Strategy/Factory), State, Object Pool 실전 적용 및 주의사항
- [🛠️ Unity와 Cursor AI 연동 가이드](./unity-cursor-setup.md) — Unity 외부 에디터 설정, Cursor C#/Unity 필수 확장 3종 및 Unity MCP 연결 가이드
- [🛠️ 마크다운(Markdown) 작성 가이드](./markdown-guide.md) — 제목·표·코드 블록·접기·각주·LaTeX 수식 등 기술 문서용 마크다운 문법 정리
- [🛠️ TIL 작성 가이드](./til-writing-guide.md) — 경험을 재현 가능한 설명으로 바꾸는 판단 빈칸 5개·서술형 트러블슈팅·PR 리뷰 기준 정리

---

## ✍️ 작성 기준

- 사전 준비물, 단계별 절차, 자주 발생하는 오류와 해결 방법을 포함합니다.
- 명령어나 설정 파일 예시는 바로 복사해 실행할 수 있는 형태로 작성합니다.
