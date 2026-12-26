[← notes 목록](../README.md) | [dev-docs 홈](../../README.md) | [Unity Prompt Notes](../unity-prompt-notes/README.md) | [게임 개발 방법론 & 규격](../game-development-methodology-notes/README.md)

---

# 🚀 Antigravity × Unity 게임 개발 접근 방법론 (Antigravity + Unity Game Dev Approach)

[게임 개발 수명주기 & 직군 방법론](../game-development-methodology-notes/README.md)과 [Unity 실전 프롬프트 가이드](../unity-prompt-notes/README.md)를 실제 제작 공정으로 연결하여, **Antigravity 에이전트와 Unity 에디터를 결합해 게임을 설계 · 구현 · 디버깅 · 최적화 · 출시하는 체계적인 접근 방법**을 정리한 실무 플레이북입니다.

> **타 문서와의 역할 구분**
> * **[game-development-methodology-notes](../game-development-methodology-notes/README.md):** 엔진과 무관한 게임 개발 수명주기, 직군 간 핸드오프 규격, 복사용 스펙 시트
> * **[unity-prompt-notes](../unity-prompt-notes/README.md):** 바로 복사해 붙여넣을 수 있는 Unity용 프롬프트·슬래시·스킬 템플릿 모음
> * **`antigravity-unity-game-dev-notes` (본 문서군):** Antigravity의 CLI·Pipeline 제어·스킬 체계와 Unity 아키텍처를 결합해 **어떤 순서와 판단 기준으로 프로젝트를 운영할 것인가**에 대한 개발 방법론

---

## 🧭 전체 협업 흐름 구조

```text
[사람(디렉터): Core Pillars · 재미 판정 · 최종 승인 게이트]
         │
         ├──▶ 문서 계층: GEMINI.md (불변 규칙) + ROADMAP.md / ARCHITECTURE.md / HANDOFF.md
         ▼
[Antigravity: 설계(/plan) · C# 구현 · 스킬 라우팅 · 정적 감사 · 테스트 자동화]
         │
         │  unity-cli & com.unity.pipeline (Editor Server 7800~ / Runtime Server 7900~)
         ▼
[Unity Editor / Dev Player: 실시간 컴파일 · PlayMode · script eval · MethodReload · Build]
```

---

## 📚 권별 학습 및 적용 목차 (총 6권)

| 권 | 문서 | 핵심 다루는 주제 | 연계 문서 |
| :---: | :--- | :--- | :--- |
| **01** | [Antigravity × Unity 협업 모델과 안전 원칙](./01_Antigravity_Unity_Collaboration_Model.md) | 역할 분담(Human Director vs AI), Unity 특유 사고 방지(`.unity`/`.meta`/Safe Mode), Paved·Guided·Bare 착수 전략, 컨텍스트 계층화 | [01. 프롬프트 원칙](../unity-prompt-notes/00_Guides/01_Prompt_Principles_And_Antigravity_Workflow.md) · [토큰 절약 전략](../AI-notes/02_Token_Optimization_Strategies.md) |
| **02** | [마일스톤 단계별 Antigravity 개발 접근법](./02_Milestone_Workflow_With_Antigravity.md) | Concept → Prototype → First Playable → Vertical Slice(`craft-game-floors`) → Alpha(Scope 통제) → Beta/Gold Master 단계별 에이전트 운용 전략 | [01. 수명주기 & 마일스톤](../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md) |
| **03** | [AI 친화적 Unity 아키텍처 & 스킬 라우팅](./03_Unity_Architecture_And_Skill_Pipeline.md) | 에이전트 오작동을 줄이는 디커플링 구조(`src/Unity/Framework`), Input System 모바일 대비 규율, 씬/프리팹 충돌 격리, 상황별 Unity 스킬·서브에이전트 선택표 | [02. 핸드오프 워크플로우](../game-development-methodology-notes/01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md) · [Framework 코드](../../src/Unity/Framework) |
| **04** | [자율 수정 · 디버깅 · 실시간 검증 루프](./04_Autonomous_Dev_Debug_And_Verification_Loop.md) | `unity-cli`·`com.unity.pipeline` 기반 편집-재컴파일-테스트 루프, `[MethodReload]`·`script run`·`script eval` 실시간 진단, Exit Code 분기 및 Safe Mode 복구 | [02. Unity 스킬 템플릿](../unity-prompt-notes/01_Templetes/02_Unity_Skill_Slash_Templates.md) |
| **05** | [데이터 주도 밸런싱 · 정적 감사 · 성능/출시 파이프라인](./05_Data_Balance_Audit_And_Release_Workflow.md) | Master/Dynamic 스키마 검증 & 몬테카를로 시뮬레이션, `project-auditor-fixes` 배치 리팩토링, Zero-Alloc·실기기 프로파일링, Release Gate & LiveOps | [03. 데이터 & 밸런스](../game-development-methodology-notes/01_Methodologies/03_Data_Driven_And_Balance_Methodology.md) · [04. 성능 예산 & QA](../game-development-methodology-notes/01_Methodologies/04_Performance_Budget_And_QA_Verification.md) |
| **06** | [프로젝트 메모리와 세션 핸드오프 문서 운용법](./06_Project_Memory_And_Session_Handoff_Docs.md) | `GEMINI.md`(불변 규칙) vs `@ROADMAP`/`@ARCHITECTURE`/`@HANDOFF` 4계층 분리 원리, 규칙 예산(`24KB`/`20k tokens`), 장기 세션 인계 및 `/compact` 루틴 | [04. 마일스톤 · 핸드오프 템플릿](../unity-prompt-notes/01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md) · [토큰 절약 전략](../AI-notes/02_Token_Optimization_Strategies.md) |

---

## 🎯 상황별 빠른 진입 가이드

* **완전 새 게임을 처음부터 시작할 때:** [01권](./01_Antigravity_Unity_Collaboration_Model.md) 착수 모드 선택 → [02권](./02_Milestone_Workflow_With_Antigravity.md) Prototype ~ Vertical Slice 순서 진행
* **프로그래머 아트와 밋밋한 조작감을 끌어올릴 때:** [02권](./02_Milestone_Workflow_With_Antigravity.md) 14단계 Craft Floors 적용 순서 참고
* **기존 프로젝트에 AI가 씬·코드를 망가뜨리지 않게 도입할 때:** [03권](./03_Unity_Architecture_And_Skill_Pipeline.md) 디커플링·스킬 라우팅 기준 적용
* **매번 `Debug.Log`를 넣고 다시 컴파일하느라 느릴 때:** [04권](./04_Autonomous_Dev_Debug_And_Verification_Loop.md) `script eval` · `[MethodReload]` · `script run` 루프 도입
* **Beta 이후 최적화·경고 정리·출시 검증이 필요할 때:** [05권](./05_Data_Balance_Audit_And_Release_Workflow.md) Project Auditor 배치 감사 및 Release Gate 체크
* **장기 프로젝트 맥락을 여러 대화로 깔끔히 이어갈 때:** [06권](./06_Project_Memory_And_Session_Handoff_Docs.md) `GEMINI.md` · `ROADMAP` · `ARCHITECTURE` · `HANDOFF` 계층 운용법 참고

---

## 📁 디렉터리 구조

```text
antigravity-unity-game-dev-notes/
├── README.md
├── 01_Antigravity_Unity_Collaboration_Model.md
├── 02_Milestone_Workflow_With_Antigravity.md
├── 03_Unity_Architecture_And_Skill_Pipeline.md
├── 04_Autonomous_Dev_Debug_And_Verification_Loop.md
├── 05_Data_Balance_Audit_And_Release_Workflow.md
└── 06_Project_Memory_And_Session_Handoff_Docs.md
```
