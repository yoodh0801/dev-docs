[← 이전: 03. Unity 스킬 슬래시 템플릿](./03_Unity_Skill_Slash_Templates.md) | [목록으로](../README.md) | [다음: 05. 마일스톤 · 핸드오프 템플릿 →](./05_Project_Context_Milestone_Handoff_Templates.md)

---

# 04. 프로젝트 전용 커스텀 슬래시 명령어(`SKILL.md`) & `GEMINI.md` 제작 템플릿

> **사용 목적:** 유니티 프로젝트 루트의 `.agents/skills/<명령어명>/SKILL.md`에 커스텀 스킬을 등록해, 채팅창에 `/<명령어명>`만 입력해도 팀 규칙과 에디터 검증 절차가 자동 실행되는 **프로젝트 전용 슬래시 명령어** 및 상시 규칙(`GEMINI.md`) 템플릿을 제공한다.

---

## 1. Antigravity 커스텀 슬래시 명령어 배치 규칙

Antigravity에서는 기존 레거시 `.agents/workflows/*.md` 방식 대신 **Skill(`SKILL.md`)** 방식이 표준입니다. `SKILL.md`를 정해진 경로에 만들면 에이전트가 상황에 맞게 자동 발견할 뿐 아니라, 사용자가 채팅창에 **`/<name>`**으로 직접 호출할 수 있습니다.

```text
<UnityProjectRoot>/
├── GEMINI.md                              # 프로젝트 공통 상시 규칙 (버전·RP·입력·UI·금지사항)
└── .agents/
    └── skills/
        ├── unity-feature/
        │   └── SKILL.md                   # /unity-feature 로 호출
        ├── unity-verify/
        │   └── SKILL.md                   # /unity-verify 로 호출
        └── unity-bug-triage/
            └── SKILL.md                   # /unity-bug-triage 로 호출
```

| 적용 범위 | 저장 경로 | 용도 |
| :--- | :--- | :--- |
| **프로젝트 전용 (Git 공유 권장)** | `<UnityProjectRoot>/.agents/skills/<name>/SKILL.md` | 해당 유니티 프로젝트의 아키텍처·네이밍·테스트 규약에 맞춘 슬래시 명령어 |
| **개인 전역 (모든 프로젝트 공통)** | `%USERPROFILE%\.gemini\config\skills\<name>\SKILL.md` (macOS/Linux: `~/.gemini/config/skills/<name>/SKILL.md`) | 내 컴퓨터의 모든 유니티 프로젝트에서 공통으로 쓸 개인 명령어 |

* **`name` 작성 규칙:** 소문자와 하이픈(`-`)만 사용 (예: `unity-verify`) → 채팅창에서 `/unity-verify`로 실행됩니다.
* **`description` 작성 규칙:** 에이전트가 언제 이 명령어를 자동/수동으로 써야 하는지 3인칭으로 명확히 적습니다.

---

## 2. 범용 커스텀 슬래시 명령어(`SKILL.md`) 마스터 뼈대

새 커스텀 명령어를 직접 만들고 싶을 때 아래 골격을 복사해 수정하세요.

```markdown
---
name: <command-name>
description: >-
  <What this Unity slash command does and when the agent should run it.>
---

# <Command Title>

## Context & Preconditions
- 대상 프로젝트가 Unity 에디터로 열려 있다면 `--project-path`를 명확히 맞춰 `unity-cli` / `unity-pipeline`으로 확인한다.
- `.unity` 씬과 `.prefab` YAML 파일은 텍스트로 직접 수정하지 않는다.

## Workflow Steps
1. **사전 확인:** <확인할 파일, 폴더 또는 git status 조건>
2. **핵심 실행:** <구현 / 진단 / 리팩토링 / 정리 절차>
3. **검증:** <재컴파일, 필터링된 테스트 실행, 콘솔 에러 0건 확인>

## Hard Constraints
- <하지 말아야 할 금지 규칙 1>
- <임시 Debug.Log 또는 테스트 오브젝트 잔존 금지>

## Output Format
- 변경/점검한 파일 목록, 실행한 검증 명령과 결과, 남은 수동 작업(있다면)을 간결히 보고한다.
```

---

## 3. 바로 복붙해 쓰는 유니티 커스텀 슬래시 템플릿 5종

### 3.1 `/unity-feature` — 프로젝트 컨벤션 준수 기능 구현 + 검증

> 저장 위치: `.agents/skills/unity-feature/SKILL.md`

```markdown
---
name: unity-feature
description: >-
  Implements a new Unity gameplay or UI feature while strictly following existing
  project architecture, input/UI conventions, and Pipeline compile/test verification.
---

# Unity Feature Implementation

## Steps
1. **아키텍처·컨벤션 파악:** 수정 대상 폴더와 인접 스크립트를 먼저 읽어 기존 패턴(`EventChannelSO`, `IStateMachine`, `ServiceLocator`, 네이밍 규칙)을 확인한다.
2. **환경 일관성 유지:** `Packages/manifest.json`과 기존 스크립트 기준으로 Input System(Actions) 및 UI 프레임워크(UI Toolkit 또는 uGUI)를 그대로 따른다.
3. **최소 범위 구현:** 요청된 기능에 필요한 C# 스크립트만 작성/수정하고, 요청받지 않은 씬(`.unity`)이나 프리팹(`.prefab`)은 손대지 않는다.
4. **에디터 검증:** `unity-pipeline`이 연결되어 있으면 `script recompile` → 관련 EditMode/PlayMode 테스트 → 콘솔 에러 0건을 확인한다.
5. **정리:** 검증용 임시 `Debug.Log`를 남기지 않는다.
```

### 3.2 `/unity-verify` — 수정 없이 컴파일 · 테스트 · 콘솔 상태만 검증

> 저장 위치: `.agents/skills/unity-verify/SKILL.md`

```markdown
---
name: unity-verify
description: >-
  Verifies the current Unity project state without editing source files: checks
  Editor connection/Safe Mode, recompilation, targeted tests, and console errors.
---

# Unity Editor Verification Only

## Rules
- 이 명령 실행 중에는 사용자 승인 없이 C# 코드나 에셋을 수정하지 않는다.

## Steps
1. `unity status`로 에디터 연결 상태와 Safe Mode(`safeMode.compileErrors`) 여부를 확인한다.
2. `unity command script recompile` 및 `recompile_status`로 컴파일 에러 0건인지 확인한다.
3. 요청된 범위의 EditMode/PlayMode 테스트(`unity command test run`)를 실행한다.
4. `unity command console status` 및 필요 시 `console get -- --level error`로 에러 로그 유무를 보고한다.
```

### 3.3 `/unity-bug-triage` — 추측 금지형 버그 원인 진단 및 보고

> 저장 위치: `.agents/skills/unity-bug-triage/SKILL.md`

```markdown
---
name: unity-bug-triage
description: >-
  Diagnoses a Unity bug from code, scene/prefab settings, and runtime/console
  state before making edits. Reports root cause and minimal fix options first.
---

# Unity Bug Triage (Diagnose Before Edit)

## Steps
1. **수정 금지 원칙:** 원인을 확정해 사용자 승인을 받기 전까지 프로덕션 코드를 수정하지 않는다.
2. **체크리스트 점검:**
   - 물리/충돌 버그라면 Collider·IsTrigger·Rigidbody·Layer Matrix·이동 방식을 순서대로 확인한다.
   - 런타임 상태 확인이 필요하면 임시 로그를 심지 말고 `unity command script eval`과 콘솔 로그를 활용한다.
   - 꼼수 우회(Update 폴링, 무분별한 try-catch)는 제안하지 않는다.
3. **보고 형식:** (1) 확인된 사실과 근거 (2) 가장 유력한 근본 원인 (3) 가장 안전한 최소 수정안 순으로 보고하고 승인 대기한다.
```

### 3.4 `/unity-scene-safe` — 씬 · 프리팹 안전 점검 및 에디터 API 작업

> 저장 위치: `.agents/skills/unity-scene-safe/SKILL.md`

```markdown
---
name: unity-scene-safe
description: >-
  Safely inspects or modifies Unity scenes and prefabs via Editor CLI/API rather
  than hand-editing YAML, and checks for Missing Scripts or broken references.
---

# Unity Scene & Prefab Safe Workflow

## Hard Rules
- `.unity`, `.prefab`, `.asset`의 YAML 텍스트를 수동으로 직접 편집해 GUID/직렬화 구조를 깨뜨리지 않는다.
- 씬/오브젝트 생성·배치·컴포넌트 점검은 실행 중인 에디터(`unity command` 또는 Editor 스크립트)를 우선 사용한다.

## Steps
1. 작업 전 `git status`로 현재 씬/프리팹 변경 상태를 확인한다.
2. 요청된 변경은 `unity command` 또는 단발성 `script run` 빌더로 처리한다.
3. Missing Script, 비어 있는 SerializeField 참조, 콘솔 경고/에러 여부를 점검해 보고한다.
```

### 3.5 `/unity-pr-prep` — 커밋 · PR 전 유니티 위생 점검

> 저장 위치: `.agents/skills/unity-pr-prep/SKILL.md`

```markdown
---
name: unity-pr-prep
description: >-
  Runs pre-commit and pre-PR hygiene checks on a Unity project: stray debug logs,
  missing or orphaned .meta files, compile/test status, and concise change summary.
---

# Unity Pre-Commit / PR Hygiene Check

## Steps
1. `git status` 및 `git diff`를 확인해 의도치 않은 `.unity`/`.prefab`/ProjectSettings 변경이 섞이지 않았는지 점검한다.
2. `Assets/` 아래 새로 추가된 파일/폴더의 `.meta` 파일 누락 여부와 삭제된 에셋의 고아 `.meta` 파일 잔존 여부를 확인한다.
3. 검증용으로 남겨둔 임시 `Debug.Log`나 테스트 오브젝트가 없는지 검색한다.
4. 마지막으로 컴파일·테스트 통과 여부를 확인하고, PR 본문에 넣을 변경 요약을 작성한다.
```

---

## 4. 프로젝트 공통 맥락 고정용 `GEMINI.md` 템플릿

유니티 프로젝트 루트(`<UnityProjectRoot>/GEMINI.md`)에 아래 규칙을 두면, `/plan`, `/boost`, `/unity-feature` 등 **모든 슬래시 명령어를 쓸 때마다 프로젝트 환경을 다시 입력하지 않아도 자동으로 반영**됩니다. (단, 단일 규칙 파일은 `24 KB` 제한 내에서 간결하게 유지하며, 로드·예산 원리는 [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md)을 참고하세요.)

```markdown
# Unity Project Rules (Antigravity Context)

## 1. Project Environment
- **Unity Version:** <예: Unity 6 (6000.3.x)>
- **Dimension & RP:** <2D / 3D> · <URP / BiRP / HDRP>
- **Input System:** <New Input System (Actions 기반, 구형 `Input.*` 사용 금지)>
- **UI Framework:** <UI Toolkit (UXML/USS) / uGUI + TextMeshPro>
- **Target Platforms:** <예: Windows Desktop (추후 모바일 확장 가능하도록 입력 추상화 유지)>

## 2. Architecture & Code Conventions
- 상태 관리는 `<IState / IStateMachine>` 패턴을 따르고, 시스템 간 통신은 직접 참조 대신 `<EventChannelSO / C# Event>`를 사용한다.
- 신규 싱글톤 남용을 금지하고 `<ServiceLocator / Bootstrap>`을 통해 의존성을 주입한다.
- 코드 스타일: `private` 필드는 `_camelCase`, `public` 프로퍼티/메서드는 `PascalCase`.

## 3. Safety & Verification Rules
- `.unity`, `.prefab`, `.meta` 파일의 YAML 내용을 임의로 텍스트 편집하지 않는다.
- 코드 수정 후에는 `unity-pipeline`이 연결된 경우 재컴파일 및 관련 테스트 통과, 콘솔 에러 0건을 확인한다.
- 검증 목적의 임시 `Debug.Log` 코드는 커밋 전 반드시 제거한다.
```

---

## 🔗 참고 자료

* [02. Antigravity 기본 슬래시 명령어 유니티 템플릿](./02_Core_Slash_Command_Templates.md)
* [03. Unity 전용 스킬 슬래시 명령어 템플릿](./03_Unity_Skill_Slash_Templates.md)
* [05. 프로젝트 마일스톤 · 아키텍처 현황 · 핸드오프 템플릿 →](./05_Project_Context_Milestone_Handoff_Templates.md)
* [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md)
* [07. 주의점 & 트러블슈팅 총정리](../01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md)
* [src/Unity/Framework 구조](../../../src/Unity/Framework)
