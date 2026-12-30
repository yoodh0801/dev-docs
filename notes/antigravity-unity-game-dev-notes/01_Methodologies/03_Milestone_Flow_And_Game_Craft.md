[← 이전: 02. 착수 · 프롬프트 · 메모리](./02_Project_Kickoff_Prompts_And_Memory.md) | [목록으로](../README.md) | [03. Unity 스킬 슬래시 템플릿](../02_Templates/03_Unity_Skill_Slash_Templates.md) | [다음: 04. AI 친화적 아키텍처 & 스킬 →](./04_AI_Friendly_Architecture_And_Skills.md)

---

# 03. 마일스톤별 개발 흐름 & 게임 완성도(Craft Floors)

> **목적:** [01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](../../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md)의 각 단계(`Concept` → `Prototype` → `First Playable` → `Vertical Slice` → `Horizontal Slice` → `Alpha`)마다 Antigravity를 어떻게 다르게 운용해야 **일정 파탄(`Scope Creep`)과 "프로그래머 아트"**를 동시에 피할 수 있는지 정리합니다. *(Beta·최적화·출시 단계는 [06권](./06_Data_Audit_Optimization_And_Release.md)으로 이어집니다.)*

---

## 1. 마일스톤별 Antigravity 역할 전환 흐름

마일스톤이 넘어가는데도 AI에게 계속 같은 방식으로 *"기능 더 추가해 줘"*라고 지시하면 프로젝트가 무너집니다. 단계마다 **검증 목표(Gate)**와 **운용 방식**이 전환되어야 합니다.

```text
[Concept / Prototype] ──▶ [First Playable / VS] ──▶ [Horizontal Slice / Alpha] ──▶ [Beta / GM (06권)]
 빠른 실험 · 폐기 용이      14층 Craft 품질 바닥선      UI 셸 통합 · Scope 통제       기능 동결 · 감사 · 출시
 (Greybox · 핵심 재미)     (아트바이블/주스/사운드)    (Plan→Impl→Test→Commit)       (Auditor · IL2CPP · TRC)
```

---

## 2. 탐색기 (`Concept` → `Prototype` → `First Playable`)

### 2.1 Concept & Pitch 단계
* **목표:** `One-Pager`와 **Core Pillars 3~4개** 확정, `Out of Scope` 명시.
* **Antigravity 활용법:**
  * 코딩에 들어가기 전에 `/grill-me`로 핵심 루프, 시점(2D/3D), 타깃 플랫폼(PC vs 모바일 터치), 세이브/네트워크 요구사항의 모순을 먼저 걸러냅니다.
  * 확정된 내용을 `ROADMAP.md`와 `DECISIONS.md`에 기록해 이후 스코프 판단 기준으로 삼습니다.

### 2.2 Prototype 단계 ("재미만 48시간 내에 검증하기")
* **핵심 게이트:** Temp Art / Primitive / Greybox만으로 **핵심 조작과 메커니즘이 손에 붙고 재미있는가?**
* **운용 전략:**
  * 별도 격리 폴더(`_Placeholder/` 또는 `Temp_` 접두사)에서 Primitive(큐브/캡슐/단색 스프라이트)와 `placeholder-assets` 개념으로 움직임·충돌·타이밍부터 검증합니다.
  * **시안용 `image-generator` 활용:** UI 아이콘 시안 4종이나 2D 타일/배경 컨셉 이미지가 필요하면 `image-generator`로 시안 1~2장만 뽑아 빠르게 시험해 볼 수 있습니다. *(단, 실제 게임용 다량 에셋은 프로젝트 톤·팔레트를 먼저 고정한 뒤 생성합니다.)*
  * **이 단계에서 피할 일:** 처음부터 완벽한 저장 시스템, 업적, 상점, 라이트맵 베이킹, 과도한 패턴 추상화를 요구하지 마세요. 재미가 없으면 바로 폐기·피벗해야 합니다.

### 2.3 First Playable (FP) 단계 ("한 판이 끊김 없이 완주되는가?")
* **핵심 게이트:** `Character Metrics`(점프 높이, 이동 속도, 문 폭/타일 크기) 확정 + **시작 → 플레이 → 승패 → 재시작** 코어 루프 연결.
* **운용 전략:**
  * `playable-loop` 기준에 따라 **동사 1개(행동) · 목표 1개(Goal) · 압박 요소 1개(Pressure: 체력/시간/적)**가 명확히 맞물리게 닫습니다.
  * 조작 체감을 확인한 뒤 즉시 수치를 조정할 수 있도록 이동 속도·중력·쿨타임을 인스펙터 노출 필드나 `ScriptableObject`로 분리해 둡니다.

---

## 3. 품질 기준선 확립 (`Vertical Slice` & `craft-game-floors`)

프로토타입 이후 가장 흔한 문제는 **"기능은 도는데 화면이 밋밋하고, 조명이 칙칙하며, 타격감·사운드가 없는(프로그래머 아트) 상태"**입니다. `Vertical Slice` 단계에서는 `craft-game-floors` 방법론에 따라 **최종 출시 품질의 1개 조각**을 아래 순서대로 적층합니다.

### 3.1 Craft Floors 권장 적층 순서

```text
[1~2. Art Bible(3줄 팔레트) & Lighting]  ← 색감과 톤을 먼저 고정 (나중에 전체 재채색은 비용 3배)
              ▼
[3~5. Camera Rig · Placeholder · Motion] ← 2D/3D 카메라 추적, 캐릭터 이동 감각 확립
              ▼
[6~8. Playable Loop · Game Feel · VFX]   ← Hitstop, 넉백, Screen Shake, 타격 전조(Telegraph) & 파티클
              ▼
[9~10. Game Audio · Game Shell(UI/HUD)]  ← AudioMixer(MusicVol/SFXVol) 핸드셰이크, 타이틀·일시정지·Safe Area
              ▼
[11~13. Live Floor · Telemetry · Visual Scorecard] ← 익명 계정/저장, 핵심 이벤트 계측, 6축 3점 이상 통과 게이트
```

1. **Art Bible 선고정 원칙:** 머티리얼이나 UI를 꾸미기 전에 3줄 스타일 문장과 색상 팔레트(`Palette`)를 먼저 고정합니다. 기존 프로젝트에 개발자가 정한 컨트롤러·셰이더·팔레트가 이미 있다면 임의로 덮어쓰지 않고 기존 톤에 맞춥니다.
2. **Game Feel(조작감/주스) 분리 적용:** 승패 루프(`playable-loop`)가 동작한 직후 `game-feel`·`vfx`·`game-audio`를 붙여 타격 전조(`Telegraph`)·경직(`Hitstop`)·음향 피드백을 묶어 검증합니다.
3. **모바일 확장성 선반영:** 당장 PC 빌드만 돌리더라도 이후 Android/iOS 포팅 시 입력 시스템을 뜯어고치지 않도록 `InputActions` + 모바일 토글 가능한 온스크린 컨트롤, 단일 화면 방향(Orientation), `Safe Area` 기준을 이 단계에서 잡아 둡니다.
4. **평가(`score it`)와 적용의 분리:** 먼저 파일 수정 없이 점수만 매기게 하고, 3점 미만 축이나 원하는 항목만 골라 적용을 지시하면 전체 씬이 망가지는 일을 막을 수 있습니다.

### 3.2 `craft-game-floors` 실전 2단계 프롬프트 & 세부 비주얼/오디오 지시문

```text
[Step 1: 평가 전용 프롬프트 — 파일 수정 없음]
"현재 프로젝트 파일을 수정하지 말고, 내 게임의 완성도를
비주얼(아트 방향·라이팅·카메라), 코어 루프(목표·승패·재시작), 게임 필/VFX, 사운드, UI 셸 기준으로
평가(score it)하고 가장 시급한 개선 우선순위 TOP 5만 정리해 줘."

[Step 2: 선택적 폴리싱 프롬프트]
"먼저 git 커밋으로 롤백 지점을 확인한 뒤,
기존 캐릭터 컨트롤러와 팔레트는 유지하면서 다음 3가지만 보강해 줘:
1. URP 씬 라이팅과 볼륨 포스트 프로세싱(과하지 않은 Bloom + Tonemapping)
2. 타격 시 히트스톱, 카메라 셰이크, 피격 플래시·파티클(게임 필/VFX)
3. Audio Mixer에 BGM/SFX 그룹을 분리해 노출 파라미터(MusicVol, SFXVol)와 옵션 슬라이더 연동"
```

| 분야 | 실전 프롬프트 예시 | 연계 스킬 |
| :--- | :--- | :--- |
| **씬 라이팅** | `"현재 URP 씬이 너무 평면적으로 보여. 주 광원·환경광·림 라이팅·포그 구성을 조정하고 라이트맵 베이크 여부까지 검토해 줘."` | `light-scene` |
| **URP 포스트 프로세싱** | `"URP Volume의 Bloom과 Depth of Field가 게임 뷰에서 전혀 안 먹혀. Camera의 Post Processing 체크와 URP Asset 설정을 점검해 줘."` | `urp-postprocessing` |
| **BiRP → URP 전환** | `"Built-in 렌더 파이프라인 프로젝트를 URP로 마이그레이션하고, 분홍색으로 깨진 머티리얼과 커스텀 셰이더 변환 목록을 정리해 줘."` | `migrate-birp-to-urp` |
| **오디오 믹서 정리** | `"씬과 프리팹의 모든 AudioSource를 탐색해서 재생하는 사운드 성격(BGM/SFX/UI/Voice)에 맞게 기존 Audio Mixer 그룹으로 라우팅해 줘."` | `route-audio-to-mixer-groups` |

---

## 4. 양산 및 통합기 (`Horizontal Slice` → `Alpha`)

### 4.1 Horizontal Slice (전체 흐름 연결)
* **목표:** 타이틀 → 스테이지 선택/로딩 → 인게임 → 보상/세이브 → 결과 화면까지 **전체 화면과 씬 플로우** 연결.
* **접근법:** `create-ui` 스킬로 프로젝트 기존 UI 방식(`UI Toolkit` vs `uGUI + TMP`)을 먼저 확인한 뒤 통일된 메뉴/HUD 셸을 구축하고, `EventChannelSO`를 통해 UI와 게임플레이를 느슨하게 연결합니다.

### 4.2 Alpha (Feature Complete & `Scope Creep` 방어)
* **목표:** 기획된 모든 핵심 시스템 구현 및 데이터/현지화 파이프라인 가동.
* **Antigravity 기반 Feature 단위 표준 사이클 (2주 Sprint 내부 루프):**
  1. **설계 합의 (`/plan`):** `@ROADMAP.md`와 `@ARCHITECTURE.md`를 참조시켜 이번 기능이 `Core Pillars`에 기여하는지 검증하고 수정 파일 목록을 확정. *(Scope 외 요구가 섞이면 Trade-off 항목 지목 요청)*
  2. **데이터 테이블 분리:** 수치를 코드에 하드코딩하지 않고 `ScriptableObject` / JSON/CSV Master Data로 분리해 생성.
  3. **구현 및 컴파일 (`unity-pipeline`):** C# 작성 → `script recompile` → `console status` 에러 0건.
  4. **핸드오프 DoD 검증:** 아트/사운드 에셋 합류 시 [02. 다직군 협업 & 핸드오프](../../game-development-methodology-notes/01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md) 규격(`1m 스케일`, `Pivot`, `ORM`, `LOD`, `Mono 48kHz`, `LUFS`, `Anim Notify`)과 `Art Pass`(`Blockout → First Pass → Polish`) 준수.
  5. **자동 테스트 & 커밋:** 핵심 로직에 `EditMode/PlayMode` 테스트를 함께 작성해 회귀를 막고, 작업 단위로 Git 커밋(및 `HANDOFF.md` 갱신).

---

## 🔗 다음 단계

* [← 02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](./02_Project_Kickoff_Prompts_And_Memory.md)
* [04. AI 친화적 Unity 아키텍처 & 스킬 라우팅 →](./04_AI_Friendly_Architecture_And_Skills.md)
* [06. 데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포](./06_Data_Audit_Optimization_And_Release.md) (Beta ~ Gold Master 단계)
