[← notes 목록](../README.md) | [dev-docs 홈](../../README.md) | [AI Notes](../AI-notes/README.md) | [Unity · Cursor 연동 가이드](../../guides/unity-cursor-setup.md)

---

# 🎮 Unity Prompt Notes (Antigravity 유니티 개발 프롬프트 가이드)

**Antigravity**를 활용해 Unity 프로젝트를 생성·구현·디버깅·폴리싱·최적화할 때, 원하는 품질의 결과를 한 번에 이끌어 내고 토큰과 재수정 왕복을 줄이기 위한 실전 프롬프트 가이드 및 슬래시 명령어 템플릿 모음입니다.

---

## 📚 학습 · 템플릿 목차

### 📖 프롬프트 가이드 (`00_Guides`)

- [01. 유니티 프롬프트 기본 원칙 & Antigravity 워크플로우](./00_Guides/01_Prompt_Principles_And_Antigravity_Workflow.md) — 맥락 5요소, 범용 요청 템플릿, 슬래시 명령어(`/plan`, `/grill-me`, `/boost`, `/compact` 등) 및 에디터 제어 연동 원칙
- [02. 프로젝트 초기 구축 · 아키텍처 · 에디터 제어 프롬프트](./00_Guides/02_Project_Setup_And_Architecture_Prompts.md) — 새 프로젝트 생성(`Paved`/`Guided`/`--bare`), UPM 패키지, C# 구조 설계, Input System·UI·실시간 Editor/Play Mode 검증 프롬프트
- [03. 디버깅 · 게임 완성도 보강 · 최적화 · 확장 프롬프트](./00_Guides/03_Debugging_Optimization_And_Polish_Prompts.md) — Safe Mode·물리/충돌 디버깅, 비주얼/사운드/게임 필(`score it` 평가 vs 적용), 성능 감사·빌드 최적화 및 멀티/라이브/현지화 프롬프트
- [04. 상황별 복사용 프롬프트 치트시트](./00_Guides/04_Prompt_CheatSheet_By_Situation.md) — 착수·구현·리팩토링·버그 추적·폴리싱·성능 점검까지 바로 복사해 쓰는 실전 프롬프트 모음과 체크리스트

### 🧩 Antigravity 전용 슬래시 명령어 템플릿 (`01_Templetes`)

- [01. Antigravity 기본 슬래시 명령어 유니티 템플릿](./01_Templetes/01_Core_Slash_Command_Templates.md) — `/plan`, `/grill-me`, `/boost`, `/teamwork`, `/swarm`, `/goal`, `/compact`, `/learn`, `/schedule`, `/automation`, `/browser`, `/plugin` 유니티 복사용 템플릿
- [02. Unity 전용 스킬 슬래시 명령어 템플릿](./01_Templetes/02_Unity_Skill_Slash_Templates.md) — `/new-unity-project`, `/unity-pipeline`, `/create-ui`, `/fix-3d-physics-collisions`, `/craft-game-floors`, `/project-auditor-fixes`, `/build-multiplayer-game` 등 단계별 스킬 슬래시 템플릿
- [03. 프로젝트 전용 커스텀 슬래시 명령어(`SKILL.md`) 제작 템플릿](./01_Templetes/03_Custom_Slash_Skill_Authoring_Templates.md) — `.agents/skills/<name>/SKILL.md`로 `/unity-feature`, `/unity-verify`, `/unity-bug-triage` 등 커스텀 슬래시 명령어를 만드는 양식 및 공통 `GEMINI.md` 규칙 템플릿
- [04. 프로젝트 마일스톤 · 아키텍처 현황 · 대화 압축(핸드오프) 문서 템플릿](./01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md) — `ROADMAP.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `HANDOFF.md`, `PROGRESS_LOG.md` 양식 및 `/unity-handoff` 자동화 템플릿

---

## 📁 디렉터리 구조

```text
unity-prompt-notes/
├── README.md
├── 00_Guides/
│   ├── 01_Prompt_Principles_And_Antigravity_Workflow.md
│   ├── 02_Project_Setup_And_Architecture_Prompts.md
│   ├── 03_Debugging_Optimization_And_Polish_Prompts.md
│   └── 04_Prompt_CheatSheet_By_Situation.md
└── 01_Templetes/
    ├── 01_Core_Slash_Command_Templates.md
    ├── 02_Unity_Skill_Slash_Templates.md
    ├── 03_Custom_Slash_Skill_Authoring_Templates.md
    └── 04_Project_Context_Milestone_Handoff_Templates.md
```
