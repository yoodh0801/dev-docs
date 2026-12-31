[← 목록으로](../README.md) | [노트 홈](../../README.md) | [상황별 프롬프트 치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) | [다음: 01. Unity · VS Code · Antigravity 연동 →](./01_Unity_VSCode_Antigravity_Setup.md)

---

# 00. Antigravity × Unity 개발 전체 흐름 한눈에 보기

> **이 문서의 목적:** Unity와 Antigravity를 함께 사용해 게임을 **환경 연동 → 프로젝트 착수 → 마일스톤 구현 → 검증·디버깅 → 최적화·빌드·배포**까지 매끄럽게 진행하는 전체 여정과, 각 단계에서 읽어야 할 문서·템플릿의 위치를 한눈에 안내합니다.

---

## 1. 전체 개발 라이프사이클 한눈에 보기

Unity 프로젝트는 일반 웹/앱과 달리 **C# 스크립트(`*.cs`)와 바이너리·YAML 에셋(`.unity`, `.prefab`, `.meta`)**이 얽혀 있습니다. 따라서 **"환경 연결 → 맥락 고정 → 단계별 구현 → 에디터 실시간 검증 → 최적화·출시"**라는 흐름을 순서대로 밟아야 AI와 사람 모두 시행착오 없이 속도를 낼 수 있습니다.

```text
[1단계: 환경 연동]        01. VS Code 확장 · Antigravity IDE · Antigravity App 방식 중 선택 연결
         │
         ▼
[2단계: 착수 & 메모리]     02. 프로젝트 착수(Paved/Guided/Bare) · 프롬프트 5요소 · GEMINI.md/ROADMAP/HANDOFF 세팅
         │
         ▼
[3단계: 마일스톤 & 품질]   03. Prototype(재미 검증) → Vertical Slice(Craft Floors 14단계) → Alpha(양산)
         │
         ├──── (구현 중 수시 참조) 04. AI 친화적 아키텍처(EventChannelSO/StateMachine) & 스킬 라우팅
         │
         ▼
[4단계: 자율 검증·디버깅]  05. unity-pipeline 재컴파일 → 필터 테스트 → [MethodReload]/script eval → 추측 금지 디버깅
         │
         ▼
[5단계: 최적화·빌드·배포]  06. 데이터 시뮬레이션 → Project Auditor 배치 감사 → 실기기 프로파일링 → IL2CPP/L10n/TRC 빌드·배포
         │
         ▼
[상시 안전장치]            07. 주의점 · 안티패턴 · Golden Rules 체크리스트 · 긴급 트러블슈팅 총정리
```

---

## 2. 문서 읽는 순서 & 흐름별 가이드 (`01_Methodologies`)

처음부터 순서대로 따라오면 하나의 게임을 완성하고 출시하는 전체 파이프라인을 자연스럽게 익힐 수 있습니다.

| 순서 | 문서 | 이 단계에서 해결하는 핵심 질문 | 바로 이어지는 템플릿 (`02_Templates`) |
| :---: | :--- | :--- | :--- |
| **00** | **전체 개발 흐름 한눈에 보기** *(현재 문서)* | 전체 제작 파이프라인과 문서 맵은 어떻게 구성되어 있는가? | - |
| **01** | [Unity 연동 가이드: VS Code · Antigravity IDE · Antigravity App](./01_Unity_VSCode_Antigravity_Setup.md) | `Unity + VS Code`, `Unity + Antigravity IDE`, `Unity + Antigravity App` 3가지 연동 방식 및 `unity-cli`·`Pipeline`·`MCP` 연결 | - |
| **02** | [프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](./02_Project_Kickoff_Prompts_And_Memory.md) | 새 프로젝트를 어떤 전략으로 시작하고, 에이전트가 헛발질하지 않게 프롬프트와 `GEMINI.md`·`HANDOFF.md`를 어떻게 짜나? | [치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) · [기본 슬래시](../02_Templates/02_Core_Slash_Command_Templates.md) · [커스텀 스킬/`GEMINI.md`](../02_Templates/04_Custom_Slash_Skill_Authoring_Templates.md) · [문서 템플릿](../02_Templates/05_Project_Context_Milestone_Handoff_Templates.md) |
| **03** | [마일스톤별 개발 흐름 & 게임 완성도(Craft Floors)](./03_Milestone_Flow_And_Game_Craft.md) | 프로토타입부터 알파까지 단계별로 무엇을 만들고 버려야 하며, "프로그래머 아트"를 어떻게 벗어나는가? | [Unity 스킬 슬래시](../02_Templates/03_Unity_Skill_Slash_Templates.md) |
| **04** | [AI 친화적 Unity 아키텍처 & 스킬 라우팅](./04_AI_Friendly_Architecture_And_Skills.md) | AI가 코드를 고칠 때 다른 씬·시스템이 안 깨지게 구조를 어떻게 나누고, 상황마다 어떤 Unity 스킬·병렬 전략을 고르나? | [Unity 스킬 슬래시](../02_Templates/03_Unity_Skill_Slash_Templates.md) |
| **05** | [구현 · 자율 검증 · 실시간 디버깅 루프](./05_Autonomous_Dev_And_Debugging_Loop.md) | 에디터 재컴파일·테스트·`[MethodReload]`·`script eval` 루프를 어떻게 자동화하고, 물리/픽셀/Safe Mode 버그는 어떻게 잡나? | [Unity 스킬 슬래시](../02_Templates/03_Unity_Skill_Slash_Templates.md) |
| **06** | [데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포](./06_Data_Audit_Optimization_And_Release.md) | 밸런스 시뮬레이션, `Project Auditor` 배치 정리, GC/URP/오디오/TMP/WebGL 최적화 후 `IL2CPP/L10n/TRC` 출시 게이트는 어떻게 통과하나? | [Unity 스킬 슬래시](../02_Templates/03_Unity_Skill_Slash_Templates.md) |
| **07** | [주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md) | 절대 하면 안 되는 실수(YAML/메타 손상, 우회 꼼수, 토큰 낭비)와 막혔을 때의 복구 방법은 무엇인가? | [치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) |

---

## 3. 역할 분담의 큰 원칙 (Human Director vs AI Engineer)

전체 흐름 내내 일관되게 유지해야 하는 협업 원칙은 단 하나입니다. **방향 결정·재미 판정·최종 승인은 사람이, 구조화·구현·정량 검증은 Antigravity가 담당**합니다.

| 단계 | 사람 (Game Director) | Antigravity (AI Engineer & Verifier) |
| :--- | :--- | :--- |
| **연동 · 착수** | • Unity/Google 로그인, 라이선스·모달 창 승인<br>• `Core Pillars` 3~4개 및 `Out of Scope` 확정 | • 환경 점검, `Paved`/`Guided`/`Bare` 부트스트랩<br>• `GEMINI.md`·`ROADMAP.md`·`ARCHITECTURE.md` 초안 구성 |
| **구현 · 폴리싱** | • 플레이테스트 조작감("손맛")·비주얼 톤 판정<br>• `"score it"` 평가 결과에서 적용할 항목 승인 | • 디커플링된 C# 스크립트·SO·UI·테스트 작성<br>• `craft-game-floors` 기준 라이팅·게임 필·오디오·HUD 보강 |
| **검증 · 출시** | • 실기기 체감 및 리스크 `Priority` 결정<br>• 스토어 퍼블리싱 최종 승인 | • 재컴파일·콘솔 에러 0건·몬테카를로 시뮬레이션 검증<br>• `Project Auditor` 배치 수정 및 `IL2CPP/L10n/TRC` 점검 |

---

## 4. 지금 내 상황별 빠른 진입점

* **완전 처음 세팅할 때:** [01. Unity 연동 가이드 (VS Code · IDE · App)](./01_Unity_VSCode_Antigravity_Setup.md) → [02. 착수 · 프롬프트 · 메모리](./02_Project_Kickoff_Prompts_And_Memory.md)
* **바로 프롬프트만 복사해서 쓰고 싶을 때:** [01. 상황별 치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) · [02. 기본 슬래시 템플릿](../02_Templates/02_Core_Slash_Command_Templates.md)
* **기존 프로젝트에 AI를 안전하게 붙일 때:** [04. AI 친화적 아키텍처](./04_AI_Friendly_Architecture_And_Skills.md) → [07. 주의점 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)
* **빌드·최적화·출시 전 최종 점검이 필요할 때:** [06. 데이터 · 감사 · 최적화 · 빌드 & 배포](./06_Data_Audit_Optimization_And_Release.md)

---

## 🔗 다음 단계

* [01. Unity 연동 가이드: VS Code · Antigravity IDE · Antigravity App →](./01_Unity_VSCode_Antigravity_Setup.md)
* [02. AI 토큰 절약 실전 전략](../../AI-notes/02_Token_Optimization_Strategies.md)
* [게임 개발 수명주기 & 직군 방법론 (엔진 무관)](../../game-development-methodology-notes/README.md)
