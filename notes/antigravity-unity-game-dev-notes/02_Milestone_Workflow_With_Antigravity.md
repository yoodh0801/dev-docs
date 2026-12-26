[← 이전: 01. 협업 모델과 안전 원칙](./01_Antigravity_Unity_Collaboration_Model.md) | [목록으로](./README.md) | [다음: 03. AI 친화적 아키텍처 & 스킬 라우팅 →](./03_Unity_Architecture_And_Skill_Pipeline.md)

---

# 02. 마일스톤 단계별 Antigravity 개발 접근법

> **학습 목표:** [01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md)의 각 마일스톤(`Concept` → `Prototype` → `First Playable` → `Vertical Slice` → `Alpha` → `Beta` → `Gold Master`)마다 **Antigravity와 Unity를 어떻게 다르게 운용해야 일정 파탄(`Scope Creep`)과 품질 저하("프로그래머 아트")를 동시에 피할 수 있는지** 정리한다.

---

## 1. 마일스톤별 Antigravity 역할 전환 전략

마일스톤이 넘어가는데도 AI에게 계속 같은 방식("기능 계속 추가해 줘")으로 지시하면 프로젝트가 망가집니다. 단계마다 **검증 질문(Gate)**과 **에이전트 금지 사항(Anti-Pattern)**이 완전히 바뀌어야 합니다.

```text
[Concept / Prototype] ──▶ [First Playable / VS] ──▶ [Alpha (양산기)] ──────▶ [Beta / Gold Master]
 빠른 실험 · 폐기 용이      14층 Craft 품질 바닥선      Scope 통제 · Feature 팀   기능 동결 · 감사 · 빌드 검증
 (도형/Greybox 우선)       (아트바이블/주스/사운드)    (Plan→Impl→Test→Commit)  (Auditor · IL2CPP · Soak)
```

---

## 2. 탐색기 (`Concept` → `Prototype` → `First Playable`)

### 2.1 Concept & Pitch 단계
* **목표:** `One-Pager`와 **Core Pillars 3~4개** 확정, `Out of Scope` 명시.
* **Antigravity 활용법:**
  * 코딩에 들어가기 전에 `/grill-me`로 핵심 루프, 시점(2D/3D), 타깃 플랫폼(PC vs 모바일 터치), 세이브/네트워크 요구사항의 모순을 먼저 걸러냅니다.
  * 결과물을 바로 `ROADMAP.md`와 `DECISIONS.md`에 기록해 이후 마일스톤 판단 기준으로 삼습니다.

### 2.2 Prototype 단계 ("재미만 48시간 내에 검증하기")
* **핵심 게이트:** Temp Art / Primitive / Greybox만으로 **핵심 조작과 메커니즘이 손에 붙고 재미있는가?**
* **Unity + Antigravity 접근법:**
  * `new-unity-project`의 빠른 프로토타이핑 또는 기존 프로젝트의 별도 격리 폴더(`_Placeholder/` 또는 `Temp_` 접두사)에서 작업합니다.
  * **이 단계의 핵심 전략 — "프로그래머 아트 시안은 최소 비용으로":** 3D 모델링·고해상도 UI에 시간을 쓰지 말고 Primitive(큐브/캡슐/단색 스프라이트)와 `placeholder-assets` 개념으로 움직임·충돌·타이밍부터 검증합니다. (아이디어 시안이 꼭 필요하면 `image-generator`로 컨셉 스케치 1~2장만 뽑아 참고)
  * **금기(Anti-Pattern):** 초기 프로토타입부터 완벽한 저장 시스템, 업적, 상점, 고해상도 라이트맵 베이킹, 과도한 디자인 패턴 추상화를 요구하지 마세요. 재미가 없으면 바로 버리고 피벗해야 합니다.

### 2.3 First Playable (FP) 단계 ("한 판이 끊김 없이 완주되는가?")
* **핵심 게이트:** `Character Metrics`(점프 높이, 이동 속도, 문 폭/타일 크기) 확정 + **시작 → 플레이 → 승패 → 재시작** 코어 루프 연결.
* **접근법:**
  * `playable-loop` 기준에 따라 **동사 1개(행동) · 목표 1개(Goal) · 압박 요소 1개(Pressure: 체력/시간/적)**가 명확히 맞물리게 닫습니다.
  * 이 시점에 조작 체감을 확인한 뒤(`script eval` / Play Mode 루프), 만족스럽지 않으면 **즉시 수치를 조정할 수 있도록** 이동 속도·중력·쿨타임을 인스펙터 노출 필드나 `ScriptableObject`로 분리해 둡니다.

---

## 3. 품질 기준선 확립 (`Vertical Slice` & `craft-game-floors`)

프로토타입 이후 많은 팀과 AI 프로젝트가 겪는 가장 큰 문제가 **"기능은 다 돌아가는데 화면이 밋밋하고, 조명이 칙칙하며, 때려도 아무 느낌이 없는(프로그래머 아트) 상태"**입니다. `Vertical Slice` 단계에서는 `craft-game-floors` 방법론에 따라 **최종 출시 품질의 1개 조각**을 아래 순서대로 쌓아 올립니다.

### 3.1 왜 순서가 중요한가? (Craft Floors 권장 적층 순서)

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

1. **Art Bible 선고정 원칙:** 머티리얼이나 UI를 하나라도 꾸미기 전에 3줄 스타일 문장과 색상 팔레트(`Palette`)를 먼저 고정합니다. 기존 프로젝트에 개발자가 정한 컨트롤러·셰이더·팔레트가 이미 있다면 AI가 임의로 덮어쓰지 않고 기존 톤에 맞춥니다.
2. **Game Feel(조작감/주스) 분리 적용:** 승패 루프(`playable-loop`)가 동작한 직후 `game-feel`과 `vfx`, `game-audio`를 붙여 타격 전조(`Telegraph`)·경직(`Hitstop`)·음향 피드백을 묶어 검증합니다.
3. **모바일 확장성 선반영:** 당장 PC 빌드만 돌리더라도, 이후 Android/iOS로 포팅할 때 입력 시스템을 통째로 뜯어고치지 않도록 `InputActions` + 모바일 토글 가능한 온스크린 컨트롤, 단일 화면 방향(Orientation) 및 `Safe Area` 기준을 이 단계에서 잡아 둡니다.
4. **평가와 수정의 분리 (`visual-scorecard`):** `"현재 상태가 어떤지 점수(6축)만 매겨 줘"`와 `"3점 미만 축만 고쳐 줘"`를 분리하면 불필요한 전체 씬 개편을 막을 수 있습니다.

---

## 4. 양산 및 통합기 (`Horizontal Slice` → `Alpha`)

### 4.1 Horizontal Slice (전체 흐름 연결)
* **목표:** 타이틀 → 스테이지 선택/로딩 → 인게임 → 보상/세이브 → 결과 화면까지 **전체 화면과 씬 플로우** 연결.
* **접근법:** `create-ui` 스킬로 프로젝트 기존 UI 방식(`UI Toolkit` vs `uGUI + TMP`)을 확인한 뒤 통일된 메뉴/HUD 셸을 구축하고, `EventChannelSO`를 통해 UI와 게임플레이를 느슨하게 연결합니다.

### 4.2 Alpha (Feature Complete & Scope Creep 방어)
* **목표:** 기획된 모든 핵심 시스템 구현 및 데이터/현지화 파이프라인 가동.
* **Antigravity 기반 Feature 단위 표준 사이클 (2주 Scrum Sprint 내부 루프):**
  1. **설계 합의 (`/plan`):** `@ROADMAP.md`와 `@ARCHITECTURE.md`를 참조시켜 이번 기능이 `Core Pillars`에 기여하는지 검증하고 수정 파일 목록을 확정. *(Scope 외 요구가 섞이면 Trade-off 항목 지목 요청)*
  2. **데이터 테이블 분리:** 수치를 코드에 하드코딩하지 않고 `ScriptableObject` / JSON/CSV Master Data로 분리해 생성.
  3. **구현 및 컴파일 (`unity-pipeline`):** C# 작성 → `script recompile` → `console status` 에러 0건.
  4. **핸드오프 DoD 검증:** 아트/사운드 에셋이 합류할 때는 [02. 다직군 협업 & 핸드오프](../game-development-methodology-notes/01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md)의 규격(`1m 스케일`, `Pivot`, `ORM`, `LOD`, `Mono 48kHz`, `LUFS`, `Anim Notify`)과 `Art Pass` 단계(`Blockout → First Pass → Polish`)를 준수.
  5. **자동 테스트 & 커밋:** 핵심 로직에 `EditMode/PlayMode` 테스트를 함께 작성해 회귀를 막고, 작업 단위로 Git 커밋(및 `HANDOFF.md` 갱신).

---

## 5. 안정화 및 출시 (`Beta` → `Gold Master` → `LiveOps`)

### 5.1 Beta (Content Complete & Feature Lock)
* **전환 선언:** 이 시점부터는 **`GEMINI.md` 최상단에 `[FEATURE LOCK] 신규 시스템 추가 금지`**를 명시합니다.
* **Antigravity 운용 전환 (Scrum → Kanban 트리아지 + 감사):**
  * 대형 기능 분업(`/teamwork`) 대신 `Bug Triage`(`Severity` vs `Priority`), 회귀 수정, 성능 최적화에 집중합니다.
  * **`/project-auditor-fixes`**로 코드·에셋·프로젝트 설정 스캔을 돌린 뒤 한 번에 다 고치지 말고 **작고 리뷰 가능한 배치**로 테스트와 함께 수정합니다.
  * **최악 시나리오(Worst-Case) & Soak 검증:** 빈 테스트 씬이 아니라 *"보스 + 다수 적 + 다중 VFX + UI"* 상태에서 GC Alloc 0B 목표와 장시간 메모리 누수(`Soak Test`)를 점검합니다.

### 5.2 Gold Master (GM) & 출시 게이트
* **출시 전 최종 점검 루프:**
  1. `IL2CPP (AOT)` 빌드에서 Managed Code Stripping으로 직렬화/리플렉션 코드가 누락되지 않는지 확인
  2. `localize-unity-project` 및 `optimize-text-mesh-pro` 기준 CJK 폰트·150% 길이·UI 잘림(`Truncation`) 검증
  3. 접근성(`A11y`: 색맹 대응, 자막, 키 리매핑, 화면 흔들림 끄기) 및 플랫폼 심의 규정(`TRC/XR/Safe Area/저장 중 종료 안내`) 점검
  4. 빌드 아티팩트 검증 및 크래시 추적용 심볼(`.pdb` / `dSYM`) 아카이빙 확인

---

## 💡 핵심 요약

1. **Prototype/FP**에서는 Temp Art로 코어 루프 재미만 검증하고, **Vertical Slice**에서 `craft-game-floors` 순서대로 팔레트·조명·감각·오디오·HUD 바닥선을 세웁니다.
2. **Alpha**에서는 `Core Pillars` 필터링·`Trade-off`와 `Plan → Recompile → Test → Commit` 미니 루프로 `Scope Creep`을 차단합니다.
3. **Beta/GM**에서는 신규 기능을 동결하고, 정적 감사(`Project Auditor`)와 `IL2CPP/L10n/Worst-Case` 출시 게이트 검증에 에이전트를 집중시킵니다.

---

## 🔗 관련 문서

* [← 01. Antigravity × Unity 협업 모델과 안전 원칙](./01_Antigravity_Unity_Collaboration_Model.md)
* [03. AI 친화적 Unity 아키텍처 & 스킬 라우팅 →](./03_Unity_Architecture_And_Skill_Pipeline.md)
* [01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md)
