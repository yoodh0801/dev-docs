[← 이전: 03. 커스텀 슬래시 제작](./03_Custom_Slash_Skill_Authoring_Templates.md) | [Unity Prompt Notes 목록](../README.md) | [00_Guides: 기본 원칙 →](../00_Guides/01_Prompt_Principles_And_Antigravity_Workflow.md)

---

# 04. 프로젝트 마일스톤 · 아키텍처 현황 · 대화 압축(핸드오프) 문서 템플릿

> **사용 목적:** Antigravity와 여러 세션에 걸쳐 유니티 프로젝트를 진행할 때, **앞으로 할 작업(마일스톤)**, **현재 프로젝트 정보와 아키텍처 현황**, **이전 대화의 압축·인수인계(Handoff) 기록**을 마크다운 파일로 유지해 컨텍스트 손실과 토큰 낭비를 막는 복사용 템플릿을 제공한다.

---

## 1. 문서 계층 구조와 토큰 효율 설계

모든 프로젝트 정보를 상시 규칙 파일(`GEMINI.md`) 하나에 몰아넣으면 매 대화 턴마다 불필요한 토큰이 누적되고 규칙 예산(`24,000 bytes` / 전체 합산 `20,000 tokens`)을 소모합니다. 아래처럼 **항상 읽히는 규칙**과 **필요할 때만 `@` 멘션으로 읽히는 문서**를 분리하는 것이 가장 효율적입니다.

```text
<UnityProjectRoot>/
├── GEMINI.md                     # [상시 자동 로드] 버전·RP·입력/UI·금지 규칙만 최소 유지
└── docs/ (또는 프로젝트 루트)
    ├── ROADMAP.md                # [필요 시 @멘션] 마일스톤·할 일·Done Gate (/plan, /goal 기준)
    ├── ARCHITECTURE.md           # [필요 시 @멘션] 패키지·폴더·데이터 흐름·구현 현황
    ├── DECISIONS.md              # [필요 시 @멘션] 핵심 설계 결정 이유 (ADR - 뒤집기 방지)
    └── HANDOFF.md                # [새 대화 시작 시 @멘션] 직전 대화 압축·확정 사실·다음 첫 작업
```

| 문서 | 언제 읽히나? | 핵심 역할 |
| :--- | :--- | :--- |
| **`GEMINI.md`** | 모든 대화 턴 자동 로드 | 절대 어기면 안 되는 환경/코딩/안전 규칙 고정 |
| **`ROADMAP.md`** | 작업 착수 시 `@ROADMAP.md` | 전체 Phase, 이번 마일스톤 범위(In/Out), 완료 조건 관리 |
| **`ARCHITECTURE.md`** | 기능 추가·설계 시 `@ARCHITECTURE.md` | 프로젝트 현황, 시스템 간 의존 방향, 씬·에셋 제약 파악 |
| **`DECISIONS.md`** | 구조 리팩토링 시 `@DECISIONS.md` | 이미 확정된 기술 선택의 이유를 보존해 임의 변경 방지 |
| **`HANDOFF.md`** | 대화 전환·재개 시 `@HANDOFF.md` | 이전 세션 핵심 결론, 수정 파일, 실패한 시도, 다음 행동 전달 |

---

## 2. 마일스톤 · 작업 계획 문서 템플릿 (`ROADMAP.md`)

에이전트가 전체 일정과 현재 마일스톤의 완료 기준(Done Gate)을 벗어나지 않도록 관리할 때 사용합니다.

### 2.1 `ROADMAP.md` 복사용 템플릿

```markdown
# Project Milestone & Roadmap

> **프로젝트 한 줄 요약:** <예: Unity 6 URP 2D 탑다운 로그라이트 액션 프로토타입>
> **최종 수정일:** YYYY-MM-DD

---

## 1. 마일스톤 개요

| 마일스톤 | 목표 | 상태 | 목표 완료 기준 (Done Gate) |
| :--- | :--- | :---: | :--- |
| **M1. 코어 루프** | 이동·전투·승패·재시작 1차 루프 완성 | 진행 중 | 컴파일/에러 0건, 스테이지 1 클리어~재시작 PlayMode 통과 |
| **M2. 콘텐츠 확장** | 적 3종, 보상 선택 UI, 웨이브 스폰 | 대기 | ScriptableObject 테이블 기반 데이터 분리, EditMode 테스트 통과 |
| **M3. 폴리싱/빌드** | 타격감·사운드·옵션 UI·빌드 최적화 | 대기 | AudioMixer 라우팅, Project Auditor Critical 0건, 데스크톱 빌드 |

---

## 2. 현재 활성 마일스톤 상세: M1. 코어 루프

### ✅ 이번 마일스톤 포함 범위 (In Scope)
- [x] `InputActions` 기반 이동/회피/공격 입력 연결 (`Assets/Settings/Input/`)
- [/] 플레이어 상태 머신(`Idle`, `Move`, `Attack`, `Hit`, `Dead`) 구현 (`Assets/Scripts/Player/`)
- [ ] 적 기본 AI(순찰·추적·근접 공격) 및 `NavMesh` 또는 2D 이동
- [ ] 체력/게임오버 `EventChannelSO` 및 최소 HUD 연결

### 🚫 이번 마일스톤 제외 범위 (Out of Scope)
- 상점/영구 업그레이드/세이브 파일 암호화 (M2 이후 진행)
- 타이틀 씬 BGM/옵션 슬라이더/커스텀 셰이더 (M3 진행)

### ⚠️ 의존성 및 작업 주의사항
- `Player`와 `HUD`는 직접 참조하지 않고 `VoidEventChannelSO` / `IntEventChannelSO`로만 연결
- `SampleScene.unity`의 UI 바인딩 변경 시 에디터/CLI 명령만 사용하고 YAML 직접 수정 금지
```

### 2.2 Antigravity 호출 프롬프트 예시

```text
/plan
@ROADMAP.md 를 읽고 현재 활성 마일스톤(M1)에서 미완료 항목 중
다음 순서로 진행할 작업 1개를 골라 구현 계획을 세워 줘.
이번 마일스톤 Out of Scope 항목은 건드리지 말고, Done Gate 기준으로 검증 계획까지 포함해 줘.
```

---

## 3. 프로젝트 정보 · 아키텍처 · 진행 현황 문서 템플릿 (`ARCHITECTURE.md` & `DECISIONS.md`)

새 대화마다 에이전트가 프로젝트 전체를 다시 탐색하며 토큰을 낭비하지 않도록, 현재 기술 스택·폴더 구조·구현 상태·기술 결정 이유를 한곳에 정리합니다.

### 3.1 `ARCHITECTURE.md` 복사용 템플릿

```markdown
# Project Architecture & Current Status

> **최종 갱신일:** YYYY-MM-DD (기준 커밋/브랜치: `<branch-name>`)

---

## 1. 프로젝트 환경 & 패키지 현황
- **Unity 버전:** <예: Unity 6 (6000.3.x)>
- **렌더 파이프라인 / 차원:** <URP / BiRP / HDRP> · <2D / 3D>
- **입력 / UI:** <New Input System (Actions)> · <UI Toolkit / uGUI + TMP>
- **주요 UPM 패키지:**
  - `com.unity.inputsystem` (`<버전>`)
  - `com.unity.cinemachine` (`<버전>`)
  - `com.unity.pipeline` (에디터 CLI 연동용)
- **타깃 플랫폼:** <Windows Desktop (향후 Android/iOS 확장 대비 Actions 추상화 유지)>

---

## 2. 폴더 구조 및 계층 규칙

```text
Assets/
├── Art/             # 스프라이트, 모델, 머티리얼, 애니메이션
├── Audio/           # BGM, SFX, AudioMixer
├── Prefabs/         # Player, Enemy, UI 프리팹
├── Scenes/          # Boot.unity, Title.unity, Stage01.unity
├── ScriptableObjects/
│   ├── Events/      # EventChannelSO 에셋 모음
│   └── Data/        # 캐릭터/무기/적 스펙 SO
└── Scripts/
    ├── Core/        # StateMachine, ServiceLocator, Bootstrap (최상위 공용)
    ├── Events/      # EventChannelSO, Listener 정의
    ├── Gameplay/    # Player, Enemy, Combat (Core, Events 참조)
    └── UI/          # HUD, Menu (Events만 구독, Gameplay 직접 참조 금지)
```

* **의존 방향 규칙:** `UI` ──▶ `Events` ◀── `Gameplay` ──▶ `Core` (`UI`와 `Gameplay` 간 직접 참조 금지)

---

## 3. 현재 시스템 구현 현황 (Progress Matrix)

| 시스템 | 상태 | 핵심 경로 / 엔트리 포인트 | 비고 |
| :--- | :---: | :--- | :--- |
| **입력 래퍼** | 완료 | `Assets/Scripts/Gameplay/PlayerInputReader.cs` | `InputAction` 콜백 방식 |
| **상태 머신** | 완료 | `Assets/Scripts/Core/StateMachine/` | `IState` 인터페이스 기반 |
| **전투/피격** | 진행 중 | `Assets/Scripts/Gameplay/Combat/` | 넉백 물리 튜닝 필요 |
| **세이브/로드** | 미착수 | - | M2 마일스톤 예정 |

---

## 4. 알려진 제약 사항 및 기술 부채 (Known Constraints)
- **씬 수동 바인딩:** `Stage01.unity`의 `GameManager` 인스펙터에 `EventChannelSO` 에셋들이 연결되어 있으므로 임의로 스크립트 필드명(`SerializeField`)을 바꾸면 참조가 끊길 수 있음.
- **임시 에셋:** 현재 적 캐릭터는 플레이스홀더 캡슐/단색 머티리얼 사용 중 (M3에서 교체 예정).
```

### 3.2 `DECISIONS.md` (설계 결정 기록, ADR) 복사용 템플릿

에이전트가 "왜 이렇게 짰지? 내가 다른 패턴으로 바꿔버려야지"라고 임의 리팩토링하는 것을 막아 줍니다.

```markdown
# Architecture Decision Records (DECISIONS.md)

## ADR-001: 매니저 간 통신에 싱글톤 대신 EventChannelSO 사용
- **날짜 / 상태:** YYYY-MM-DD / 채택됨 (Accepted)
- **배경:** UI·사운드·게임플레이가 서로의 싱글톤 인스턴스를 직접 참조하면 씬 단위 테스트와 프리팹 분리가 어려움.
- **결정:** `ScriptableObject` 기반 이벤트 채널(`EventChannelSO`)을 중간 매개체로 사용한다.
- **트레이드오프:** 에셋 생성과 인스펙터 연결이 필요하지만, 씬/시스템 간 결합도가 크게 낮아진다.
- **금지:** 새 시스템에서 `GameManager.Instance` 같은 전역 싱글톤 직접 참조를 다시 추가하지 않는다.
```

---

## 4. 이전 대화 압축 · 세션 인수인계 문서 템플릿 (`HANDOFF.md` & `PROGRESS_LOG.md`)

긴 디버깅이나 여러 모듈 작업으로 컨텍스트가 무거워졌을 때, `/compact`로 현재 대화를 압축하거나 **새 대화를 열기 직전에 아래 파일에 현재 상태를 저장해 두면** 다음 세션이 맥락 손실 없이 즉시 이어서 달릴 수 있습니다.

### 4.1 `HANDOFF.md` (세션 인수인계서) 복사용 템플릿

```markdown
# Session Handoff Summary

- **갱신 일시:** YYYY-MM-DD HH:mm
- **기준 브랜치 / 최근 커밋:** `<branch-name>` (`<commit-hash or clean/dirty 여부>`)
- **직전 세션 목표:** <예: 적 피격 트리거 누락 해결 및 피격 넉백 구현>

---

## 1. 확정된 사실 및 완료 내역 (Verified Facts)
- **원인/결론:** <예: EnemyHitbox에 Rigidbody가 없고 Player가 Transform.position으로 이동해 OnTriggerEnter가 누락됨>
- **수정된 파일:**
  - `Assets/Scripts/Player/PlayerMovement.cs` (`Rigidbody2D.MovePosition` 방식으로 변경)
  - `Assets/Scripts/Combat/Hitbox.cs` (`LayerMask` 필터 추가)
- **현재 검증 상태:**
  - `unity command script recompile`: 성공 (오류 0건)
  - `EditMode 테스트`: `<TestName>` 통과 / `PlayMode`: 미실행

---

## 2. 시도했으나 폐기·보류한 접근 (Do Not Repeat)
- `Update()`에서 매 프레임 `Vector2.Distance`로 피격 판정하는 우회 방식은 다중 타격/투사체와 어긋나므로 사용하지 않기로 결정함.

---

## 3. 미완료 사항 & 다음 세션 첫 행동 (Next Action)
- **남은 작업:**
  1. `Assets/Tests/PlayMode/CombatHitTests.cs` 작성 및 실행
  2. 피격 시 카메라 셰이크 이벤트 연결
- **다음 대화 시작 프롬프트 (복사용):**
  > `@HANDOFF.md @ARCHITECTURE.md 를 읽고, 남은 작업 1번(PlayMode 테스트 작성 및 실행)부터 바로 진행해 줘.`
```

### 4.2 `PROGRESS_LOG.md` (날짜·세션별 압축 아카이브) 복사용 템플릿

`HANDOFF.md`는 매번 최신 상태로 덮어쓰고, 완료된 과거 세션 이력을 간단히 누적해 두고 싶을 때 사용합니다.

```markdown
# Development Progress Log

## [YYYY-MM-DD] 세션 #03 — 전투 피격 트리거 및 상태 전이 정리
- **완료:** `PlayerMovement` 물리 이동 전환, `PlayerHitState` 추가, EditMode 테스트 4건 통과
- **핵심 결정:** 넉백 중 입력 잠금은 `PlayerStateMachine`에서 타이머로 제어 (`Coroutine` 중첩 제거)
- **검증:** 재컴파일 성공, 콘솔 에러 0건

## [YYYY-MM-DD] 세션 #02 — 코어 이벤트 채널 구축
- **완료:** `IntEventChannelSO`, `VoidEventChannelSO` 및 HUD 리스너 연결
- **참고:** `Stage01.unity` Canvas 하위에 `HealthBarListener` 추가됨
```

---

## 5. Antigravity에게 문서 생성·갱신·이어받기를 시키는 실전 프롬프트

### ① 대화 끝내기 전: 현재 대화 압축 + `HANDOFF.md` & `ROADMAP.md` 자동 갱신
```text
지금까지 대화에서 확정된 원인, 수정한 파일, 테스트 검증 결과, 실패해서 버린 접근, 남은 작업을 정리해서
`docs/HANDOFF.md`를 최신 상태로 덮어써 줘.
완료된 항목이 있다면 `docs/ROADMAP.md`의 체크박스(`- [x]`)도 함께 반영해 줘.
(임시 디버그 로그는 코드에 남기지 말고, 마지막으로 `git status`만 확인해 줘.)
```

### ② 대화가 너무 길어졌을 때: 중간 저장 후 `/compact` 압축
```text
/compact
방금 갱신한 `docs/HANDOFF.md`와 현재 작업 중인 `<대상 파일 경로>`만 기준 맥락으로 유지하고
이전 탐색·에러 로그 내역은 압축해 줘. 이어서 `<남은 다음 작업 1개>`만 진행하자.
```

### ③ 완전히 새 대화를 열었을 때: 최소 토큰으로 바로 이어받기
```text
@docs/HANDOFF.md @docs/ARCHITECTURE.md
위 두 문서를 먼저 읽고 현재 프로젝트 상태와 직전 작업 맥락을 파악해 줘.
아직 코드를 바로 고치지 말고, 내가 지금 확인해야 할 1) 이어받을 핵심 요약 2) 바로 실행할 첫 작업 계획을 5줄 이내로 먼저 확인받은 뒤 진행하자.
```

---

## 6. 보너스: `/unity-handoff` 커스텀 슬래시 명령어(`SKILL.md`)로 자동화하기

[03. 커스텀 슬래시 제작 템플릿](./03_Custom_Slash_Skill_Authoring_Templates.md) 방식대로 `.agents/skills/unity-handoff/SKILL.md`를 만들어 두면, 세션을 끝낼 때마다 `/unity-handoff` 한 줄로 문서를 일관되게 정리할 수 있습니다.

```markdown
---
name: unity-handoff
description: >-
  Summarizes the current Unity work session into docs/HANDOFF.md, updates
  docs/ROADMAP.md checkboxes and docs/ARCHITECTURE.md status if changed, and
  checks git status/compile cleanliness before closing a conversation.
---

# Unity Session Handoff & Context Compression

## Steps
1. 현재 대화에서 확정된 원인/결정, 수정된 파일, 폐기한 시도, 남은 작업을 정리한다.
2. `unity-pipeline`이 연결되어 있다면 컴파일 상태(`recompile_status`)와 콘솔 에러 유무(`console status`)를 최종 확인한다.
3. `docs/HANDOFF.md`를 최신 인수인계 양식으로 갱신한다.
4. 마일스톤 진행이나 폴더/시스템 구조 변경이 있었다면 `docs/ROADMAP.md`와 `docs/ARCHITECTURE.md`를 최소 범위로 업데이트한다.
5. `git status`를 확인해 누락된 `.meta` 파일이나 임시 `Debug.Log`가 없는지 보고하고, 다음 대화에서 바로 붙여넣을 시작 프롬프트를 1줄 제시한다.
```

---

## 🔗 참고 자료

- [01. Antigravity 기본 슬래시 명령어 유니티 템플릿](./01_Core_Slash_Command_Templates.md)
- [03. 프로젝트 전용 커스텀 슬래시 명령어(SKILL.md) 제작 템플릿](./03_Custom_Slash_Skill_Authoring_Templates.md)
- [AI Notes - 02. AI 토큰 절약 실전 전략](../../AI-notes/02_Token_Optimization_Strategies.md)
- [01. 유니티 프롬프트 기본 원칙 & Antigravity 워크플로우](../00_Guides/01_Prompt_Principles_And_Antigravity_Workflow.md)
