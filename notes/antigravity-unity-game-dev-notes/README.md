[← notes 목록](../README.md) | [dev-docs 홈](../../README.md) | [게임 개발 방법론 & 규격](../game-development-methodology-notes/README.md) | [AI Notes](../AI-notes/README.md) | [Unity · Cursor 연동 가이드](../../guides/unity-cursor-setup.md)

---

# 🚀 Antigravity × Unity 게임 개발 방법론 & 프롬프트 템플릿

[게임 개발 수명주기 & 직군 방법론](../game-development-methodology-notes/README.md)을 기반으로, **Unity · VS Code · Antigravity 연동부터 프로젝트 착수, 마일스톤 구현, 자율 검증·디버깅, 최적화·빌드·배포, 주의점 총정리까지 흐름 순서대로 정리한 개발 방법론(`01_Methodologies`)**과 **바로 복사해 쓰는 프롬프트·슬래시·문서 템플릿(`02_Templates`)**을 통합한 실무 플레이북입니다.

> **타 문서와의 역할 구분**
> * **[game-development-methodology-notes](../game-development-methodology-notes/README.md):** 엔진과 무관한 게임 개발 수명주기, 직군 간 핸드오프 규격, 복사용 스펙 시트
> * **`antigravity-unity-game-dev-notes` (본 문서군):** 환경 연동(`Unity · VS Code · Antigravity`) → 착수/구현/검증 → 빌드·배포로 이어지는 **실전 제작 흐름(1부)**과 **즉시 복붙하는 템플릿(2부)**

---

## 🧭 전체 협업 흐름 구조

```text
[01. 환경 연동]  Unity ↔ VS Code (C# Dev Kit) ↔ Antigravity (Plugin · unity-cli · Pipeline / MCP)
         │
         ▼
[02~05. 제작]    착수/프롬프트/메모리(GEMINI.md/HANDOFF) → 마일스톤/Craft → 아키텍처/스킬 → 자율 검증·디버깅
         │
         ▼
[06. 빌드·배포]  밸런스 시뮬레이션 → Project Auditor 배치 감사 → 실기기 프로파일링 → IL2CPP/L10n/TRC 배포
         │
         └──── [07. 상시 안전장치]  YAML/메타 손상 방지 · Golden Rules · 안티패턴 · 긴급 진단 트리
```

---

## 📚 구성 목차

### 🧭 1부. 흐름 중심 개발 가이드 & 주의점 (`01_Methodologies`)

| 번호 | 문서 | 핵심 다루는 주제 | 연계 문서 |
| :---: | :--- | :--- | :--- |
| **00** | [Antigravity × Unity 개발 전체 흐름 한눈에 보기](./01_Methodologies/00_Overview_End_To_End_Workflow.md) | 연동 → 착수 → 구현 → 검증 → 빌드·배포 전체 흐름 요약, 상황별 진입 가이드, Human Director vs AI 역할 원칙 | [AI 토큰 절약 전략](../AI-notes/02_Token_Optimization_Strategies.md) |
| **01** | [Unity · VS Code · Antigravity 연동 가이드](./01_Methodologies/01_Unity_VSCode_Antigravity_Setup.md) | Unity ↔ VS Code(`com.unity.ide.visualstudio` 2.0.20+ · Microsoft `Unity` 확장 · F5 디버깅), VS Code `Google Antigravity` 확장/App, 공식 Unity Plugin·`unity-cli`·`com.unity.pipeline` 및 MCP 연동 | [Unity · Cursor 연동 가이드](../../guides/unity-cursor-setup.md) |
| **02** | [프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](./01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md) | `new-unity-project`(Paved/Guided/Bare), 프롬프트 맥락 5요소·기본 슬래시 선택, `GEMINI.md`(`24KB`/`20k tokens`) vs `ROADMAP`/`ARCHITECTURE`/`HANDOFF` 4계층 세팅 | [치트시트](./02_Templates/01_Prompt_CheatSheet_By_Situation.md) · [문서 템플릿](./02_Templates/05_Project_Context_Milestone_Handoff_Templates.md) |
| **03** | [마일스톤별 개발 흐름 & 게임 완성도(Craft Floors)](./01_Methodologies/03_Milestone_Flow_And_Game_Craft.md) | Concept → Prototype(`image-generator`) → First Playable → Vertical Slice(`craft-game-floors` 14층 · `"score it"` 평가/적용·라이팅·BiRP→URP·오디오) → Alpha(`Scope Creep` 통제) | [01. 수명주기 & 마일스톤](../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md) |
| **04** | [AI 친화적 Unity 아키텍처 & 스킬 라우팅](./01_Methodologies/04_AI_Friendly_Architecture_And_Skills.md) | 디커플링 4원칙([src/Unity/Framework](../../src/Unity/Framework)), 패키지·GTK·UI/물리/AI/멀티/라이브 프롬프트, 모바일 대비 Input System 규율, **전체 Unity 스킬 라우팅 맵**, `/teamwork`·`/swarm` 병렬/직렬 경계 | [Unity 스킬 슬래시](./02_Templates/03_Unity_Skill_Slash_Templates.md) · [02. 핸드오프](../game-development-methodology-notes/01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md) |
| **05** | [구현 · 자율 검증 · 실시간 디버깅 루프](./01_Methodologies/05_Autonomous_Dev_And_Debugging_Loop.md) | `unity-pipeline` 편집-재컴파일-필터 테스트 루프, `[MethodReload]`·`script run`·Search 쿼리·`script eval`, Play Mode/MPPM 검증 및 **3D 충돌·2D Pixel Perfect·Safe Mode 디버깅 프롬프트** | [Unity 스킬 슬래시](./02_Templates/03_Unity_Skill_Slash_Templates.md) |
| **06** | [데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포](./01_Methodologies/06_Data_Audit_Optimization_And_Release.md) | Master/Dynamic 스키마 검증 & 몬테카를로 시뮬레이션, `Beta Feature Lock`·`Project Auditor` 소규모 배치, 실기기 `IL2CPP`/GC/URP/오디오/TMP/WebGL 최적화, `L10n/A11y/TRC`·심볼 아카이빙·`LiveOps` 출시 게이트 | [03. 데이터 & 밸런스](../game-development-methodology-notes/01_Methodologies/03_Data_Driven_And_Balance_Methodology.md) · [04. 성능 예산 & QA](../game-development-methodology-notes/01_Methodologies/04_Performance_Budget_And_QA_Verification.md) |
| **07** | [주의점 & 트러블슈팅 총정리](./01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md) | `.unity`/`.meta`/Safe Mode 5대 함정, 안전 제어 6원칙 & Golden Rules 체크리스트, 단계별 안티패턴, 메모리 실수 예방법, **Exit Code(`2`/`6`/`12`) 및 증상별 긴급 진단·복구 치트표** | [커스텀 슬래시(`/unity-pr-prep`)](./02_Templates/04_Custom_Slash_Skill_Authoring_Templates.md) |

### 🧩 2부. 복사용 프롬프트 · 슬래시 · 문서 템플릿 (`02_Templates`)

| 번호 | 템플릿 문서 | 포함된 복사용 양식 |
| :---: | :--- | :--- |
| **01** | [상황별 복사용 프롬프트 치트시트](./02_Templates/01_Prompt_CheatSheet_By_Situation.md) | 범용 요청 골격 및 착수·설계·기능 추가·리팩토링·버그 추적·`script eval`·`"score it"`·배치 감사 치트시트 8종 |
| **02** | [Antigravity 기본 슬래시 명령어 유니티 템플릿](./02_Templates/02_Core_Slash_Command_Templates.md) | `/plan`, `/grill-me`, `/plan /grill-me`, `/boost`, `/teamwork`, `/swarm`, `/goal`, `/compact`, `/learn`, `/schedule`, `/automation`, `/browser`, `/plugin` 유니티 복사용 템플릿 |
| **03** | [Unity 전용 스킬 슬래시 명령어 템플릿](./02_Templates/03_Unity_Skill_Slash_Templates.md) | `/new-unity-project`, `/unity-pipeline`, `/create-ui`, `/fix-3d-physics-collisions`, `/craft-game-floors`, `/project-auditor-fixes`, `/build-multiplayer-game` 등 전 영역 스킬 슬래시 템플릿 |
| **04** | [커스텀 슬래시(`SKILL.md`) & `GEMINI.md` 제작 템플릿](./02_Templates/04_Custom_Slash_Skill_Authoring_Templates.md) | `.agents/skills/<name>/SKILL.md` 작성 규칙, `/unity-feature`, `/unity-verify`, `/unity-bug-triage`, `/unity-scene-safe`, `/unity-pr-prep` 및 `GEMINI.md` 규칙 템플릿 |
| **05** | [프로젝트 마일스톤 · 아키텍처 현황 · 핸드오프 템플릿](./02_Templates/05_Project_Context_Milestone_Handoff_Templates.md) | `ROADMAP.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `HANDOFF.md`, `PROGRESS_LOG.md` 양식 및 `/unity-handoff` 자동화 템플릿 |

---

## 🎯 상황별 빠른 진입 가이드

* **처음 흐름을 파악하고 도구를 연결할 때:** [00. 전체 흐름 요약](./01_Methodologies/00_Overview_End_To_End_Workflow.md) → [01. Unity · VS Code · Antigravity 연동 가이드](./01_Methodologies/01_Unity_VSCode_Antigravity_Setup.md)
* **새 게임 착수 · 프롬프트 · 프로젝트 메모리 세팅:** [02. 프로젝트 착수 · 프롬프트 · 메모리](./01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md) + [01. 상황별 치트시트](./02_Templates/01_Prompt_CheatSheet_By_Situation.md)
* **프로그래머 아트를 탈피해 게임 완성도를 끌어올릴 때:** [03. 마일스톤 · Craft Floors](./01_Methodologies/03_Milestone_Flow_And_Game_Craft.md)
* **기존 프로젝트 구조 설계 · 스킬 선택 · 실시간 디버깅:** [04. AI 친화적 아키텍처 · 스킬](./01_Methodologies/04_AI_Friendly_Architecture_And_Skills.md) → [05. 자율 검증 · 디버깅 루프](./01_Methodologies/05_Autonomous_Dev_And_Debugging_Loop.md)
* **밸런스 감사 · 성능 최적화 · 빌드 & 배포 점검:** [06. 데이터 · 감사 · 최적화 · 빌드 & 배포](./01_Methodologies/06_Data_Audit_Optimization_And_Release.md)
* **사고 예방 체크리스트 · 에러가 나서 막혔을 때:** [07. 주의점 & 트러블슈팅 총정리](./01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md)

---

## 📁 디렉터리 구조

```text
antigravity-unity-game-dev-notes/
├── README.md
├── 01_Methodologies/
│   ├── 00_Overview_End_To_End_Workflow.md
│   ├── 01_Unity_VSCode_Antigravity_Setup.md
│   ├── 02_Project_Kickoff_Prompts_And_Memory.md
│   ├── 03_Milestone_Flow_And_Game_Craft.md
│   ├── 04_AI_Friendly_Architecture_And_Skills.md
│   ├── 05_Autonomous_Dev_And_Debugging_Loop.md
│   ├── 06_Data_Audit_Optimization_And_Release.md
│   └── 07_Cautions_And_Troubleshooting_Playbook.md
└── 02_Templates/
    ├── 01_Prompt_CheatSheet_By_Situation.md
    ├── 02_Core_Slash_Command_Templates.md
    ├── 03_Unity_Skill_Slash_Templates.md
    ├── 04_Custom_Slash_Skill_Authoring_Templates.md
    └── 05_Project_Context_Milestone_Handoff_Templates.md
```
