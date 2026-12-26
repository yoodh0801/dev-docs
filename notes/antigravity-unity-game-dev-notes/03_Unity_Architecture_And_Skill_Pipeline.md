[← 이전: 02. 마일스톤별 개발 접근법](./02_Milestone_Workflow_With_Antigravity.md) | [목록으로](./README.md) | [다음: 04. 자율 수정 · 디버깅 · 검증 루프 →](./04_Autonomous_Dev_Debug_And_Verification_Loop.md)

---

# 03. AI 친화적 Unity 아키텍처 & 스킬 라우팅

> **학습 목표:** AI 에이전트가 코드를 고칠 때 다른 시스템·씬·프리팹을 연쇄적으로 망가뜨리지 않도록 **Unity 프로젝트 구조를 디커플링하는 설계 원칙**과, 작업 성격에 맞는 **Antigravity Unity 스킬 · 서브에이전트 라우팅 방법**을 익힌다.

---

## 1. 왜 아키텍처가 AI 개발 속도와 안정성을 결정하는가?

에이전트는 한 번에 읽을 수 있는 컨텍스트 창이 제한되어 있고, 한 수정이 여러 파일과 직렬화된 씬에 걸쳐 번질수록 오류 확률과 토큰 소모가 급격히 커집니다. 따라서 **AI 시대의 Unity 아키텍처 핵심은 "수정 영향 반경의 격리(Isolation)"**입니다.

### 1.1 AI 친화적 디커플링 4원칙 (저장소 [src/Unity/Framework](../../src/Unity/Framework) 연계)

```text
[UI Layer (HUD / Menu)] ──구독──▶ [Events (EventChannelSO / EventBus)] ◀──발행── [Gameplay Layer]
                                                                                     │
                                                                                     ▼
                                                  [Data (ScriptableObject / DataContext)] + [Core (StateMachine / ServiceLocator)]
```

1. **거대 MonoBehaviour 분리 (`StateMachine` + `EventChannelSO`):**
   * 플레이어 스크립트 1,000줄 안에 이동·공격·피격·UI 갱신·사운드를 다 넣으면, UI 수치 하나를 고칠 때도 플레이어 전체를 읽고 씬 참조를 건드려야 합니다.
   * [State Machine (`IState`, `IStateMachine`)](../../src/Unity/Framework/State%20Machine/IStateMachine.cs)로 상태별 클래스를 분리하고, UI·오디오·카메라는 [Event Channel (`GenericEventChannelSO`)](../../src/Unity/Framework/Event%20Channel/Scriptable%20Objects/GenericEventChannelSO.cs) 또는 [Event Bus](../../src/Unity/Framework/Event%20Bus/EventBus.cs)를 통해 간접 연결하면 에이전트가 **단 1~2개 `.cs` 파일만 수정**해 기능을 완성할 수 있습니다.
2. **구현 대신 인터페이스 계약 (`SerializeInterface` · `ServiceLocator`):**
   * [InterfaceReference](../../src/Unity/Framework/SerializeInterface/InterfaceReference.cs)와 [IServiceLocator](../../src/Unity/Framework/ServiceLocator/IServiceLocator.cs)를 활용하면 구체 클래스를 바꾸거나 Mock 테스트(`EditMode`)를 붙일 때 인스펙터 직렬화 참조가 깨지지 않습니다.
3. **데이터와 로직 분리 (`ScriptableObject` · `DataContext`):**
   * 전투 계수, 웨이브, 스탯을 코드 내부 상수에 하드코딩하지 않고 `ScriptableObject`와 [DataContext](../../src/Unity/Framework/Data%20Context/DataContext.cs)로 빼두면, 코드 재컴파일 없이 데이터만 조정하거나 밸런스 테스트를 자동화하기 쉽습니다.
4. **씬 동시 편집 및 YAML 손상 원천 차단:**
   * 거대한 단일 씬 하나에 모든 오브젝트를 몰아넣지 말고 **역할별 Additive Sub-scene과 Prefab Variant**로 쪼갭니다.
   * 새 오브젝트나 씬 구조를 대량으로 배치할 때는 `.unity` 텍스트를 직접 수정하지 말고 `unity command scene/gameobject/prefab` 명령이나 `Assets/` 밖의 `script run` 빌더 패턴을 사용합니다.

---

## 2. 입력 · 모바일 확장성 · UI 일관성 규율

### 2.1 "모바일 포팅 시 처음부터 다시 짜지 않는 입력 규율"
`craft-game-floors` 방법론에서는 데스크톱 전용으로 먼저 만들더라도 **입력 시스템이 터치 이식을 막지 않도록** 다음 규율을 지킵니다.
1. **프로젝트 기존 입력 백엔드 먼저 확인:** `Packages/manifest.json`의 `com.unity.inputsystem` 존재 여부와 `ProjectSettings/ProjectSettings.asset`의 `activeInputHandler`(`0` Legacy, `1` Input System, `2` Both)를 먼저 읽고 기존 방식을 존중합니다. *(에디터를 재시작시키는 설정 전환을 임의로 강행하지 않습니다.)*
2. **직접 장치 폴링 금지 → InputActions 콜백 구독:**
   * 게임플레이 스크립트 안에서 `Keyboard.current`, `Mouse.current`, `Touchscreen.current` 또는 `Input.GetKey`를 직접 읽지 말고, 프로젝트의 공용 `InputActions` 에셋의 `performed`/`canceled` 콜백을 `OnEnable`/`OnDisable`에서 구독·해제해 공개 메서드로 전달합니다.
3. **터치/온스크린 경로 분리:**
   * 모바일 대응이 필요할 때는 온스크린 스틱과 UI 버튼을 두고 `Application.isMobilePlatform` 기반 스위치로 감싸, 데스크톱 화면을 어지럽히지 않으면서 PlayMode/Eval에서 스위치를 켜 검증할 수 있게 구성합니다.

### 2.2 UI 프레임워크 일관성 (`create-ui` 원칙)
* 프로젝트가 **UI Toolkit(`UXML`/`USS`)**, **uGUI(`Canvas` + `TMP`)**, **IMGUI**(에디터 툴) 중 무엇을 쓰는지 먼저 확인하고, 같은 화면에서 두 프레임워크를 뒤섞지 않습니다.
* TextMeshPro 텍스트를 처음 추가할 때는 **TMP Essentials 임포트 여부**를 확인해 누락 폰트 오류를 방지하고, 다국어 대응 예정이라면 처음부터 [localize-unity-project](../../notes/unity-prompt-notes/01_Templetes/02_Unity_Skill_Slash_Templates.md) 및 `optimize-text-mesh-pro` 규칙에 맞춰 폰트 폴백 스택을 구성합니다.

---

## 3. 작업 단계별 Antigravity Unity 스킬 라우팅 맵

범용 코딩 지시 대신 작업 영역에 맞는 전문 스킬을 결합하면, 최신 Unity 6 API와 검증 절차(에디터 문서 버전 일치, Done Gate)를 자동으로 밟게 할 수 있습니다.

| 개발 영역 | 활용할 Antigravity 스킬 | 언제 / 어떤 판단으로 선택하나? |
| :--- | :--- | :--- |
| **초기 생성 · 패키지 · CLI** | `new-unity-project`, `unity-cli`, `unity-package-management` | 프로젝트 부트스트랩(Paved/Guided/Bare), 에디터 버전/모듈 확인, UPM 패키지 조회 및 안전한 `package add` *(manifest.json 수동 편집 금지)* |
| **품질 바닥선 마감 (Craft)** | `craft-game-floors` | 코어 루프·아트 바이블·조명·카메라·조작감(Feel)·사운드·타이틀 셸·세이브/Telemetry·6축 Visual Scorecard가 필요할 때 |
| **게임플레이 · 물리 · UI · AI** | `create-ui`, `create-2d-physics`, `fix-3d-physics-collisions`, `initialize-ai-navigation`, `build-gtk` | UXML/uGUI 제작, 2D 물리/코요테 타임, 3D Trigger/Raycast 원인 진단, NavMesh 경로 탐색, Unity 6.6+ Graph Toolkit/상태머신 에디터 |
| **2D · 스프라이트 · 픽셀 아트** | `sprite-editor`, `sprite-segment-3x3grid`, `manage-sprite-atlas`, `create-tile-palette-or-rule-tiles`, `configure-2d-pixel-perfect` | 시트 슬라이싱/피벗/보더, Rule Tile & Tile Palette, 프리빌드 SpriteAtlas, PixelPerfectCamera 블러/지터 해결 |
| **라이팅 · 포스트 · 셰이더 · CAD** | `light-scene`, `urp-postprocessing`, `shader-graph-create-custom-node`, `validate-urp-render-graph-renderer-feature`, `import-and-optimize-cad-models`, `transform-cli` | 씬 라이팅/무드 베이킹, Volume 블룸/톤매핑, HLSL 리플렉션 커스텀 노드, Unity 6 Render Graph 리뷰, Pixyz CAD 최적화 |
| **사운드 · 폰트 · 현지화** | `route-audio-to-mixer-groups`, `optimize-audio`, `optimize-text-mesh-pro`, `localize-unity-project` | AudioSource 믹서 그룹 라우팅, Load Type/Mono 최적화, TMP SDF/CJK 폴백, 다국어 String/Asset Table |
| **멀티 · 라이브 · 수익화 · XR** | `build-multiplayer-game`, `setup-vivox-voice-chat`, `build-live-game`, `instrument-game-telemetry`, `implement-in-app-purchases`, `create-xr` | Netcode 동기화/매치메이킹, Vivox 음성/텍스트 채팅, UGS 인증/저장/리더보드, Insights Telemetry, IAP 영수증 검증, OpenXR/Quest 세팅 |
| **검증 · 검색 · 감사 · 빌드** | `unity-pipeline`, `generate-editor-search-query`, `project-auditor-fixes`, `optimize-web`, `manage-cloud-build` | 실시간 컴파일·테스트·Eval·캡처, Search 창 쿼리, Project Auditor 정적 스캔, WebGL/WebGPU 축소, Unity Build Automation |

---

## 4. 서브에이전트와 병렬 분업(`/teamwork`)의 올바른 경계

Antigravity에서는 복잡한 작업을 `research` 서브에이전트나 `/teamwork`(또는 `invoke_subagent`)로 나눌 수 있지만, **Unity 프로젝트에서는 병렬화할 수 있는 일과 직렬화해야 하는 일을 반드시 구분**해야 합니다.

| 구분 | 병렬 처리 권장 (Parallel Safe) | 단일 세션 순차 처리 권장 (Serialize Required) |
| :--- | :--- | :--- |
| **대표 작업** | • 여러 폴더의 레거시 코드·의존성 조사 (`research` 읽기 전용)<br>• 서로 독립된 순수 C# 모듈/테스트(`CombatFormula`, `SaveSerializer`, `EditMode Test`)<br>• 로컬/웹 문서 API 스펙 확인 | • **동일 `.unity` 씬 또는 공용 `.prefab` 수정**<br>• **`Packages/manifest.json` / ProjectSettings 변경**<br>• 하나의 실행 중인 Unity 에디터를 구동(`unity command`)하는 단계 |
| **핵심 이유** | 읽기 탐색이나 순수 `.cs` 테스트 작성은 파일 충돌·Domain Reload 경합이 없음 | 한 에디터에 여러 에이전트가 동시에 `recompile`·`scene` 명령을 쏘면 상태가 뒤섞이고 씬이 손상됨 *(동시 에디터 구동 시 반드시 별도 Worktree + `--project-path` 핀 격리 필요)* |

---

## 💡 핵심 요약

1. AI 에이전트 실수를 줄이는 가장 확실한 방어는 코드가 아니라 **디커플링된 구조(`StateMachine` + `EventChannelSO` + `ScriptableObject`)**와 **Additive 씬 분리**입니다.
2. 패키지 설치나 씬/컴포넌트 배치는 YAML/JSON 손수 편집을 피하고 `unity-package-management`와 `unity-pipeline`을 통해 에디터 API로 수행합니다.
3. 탐색과 독립 C# 모듈은 병렬로 처리하되, **실행 중인 Unity 에디터 제어와 `.unity`/`.prefab` 수정은 단일 창구로 직렬화**하세요.

---

## 🔗 관련 문서

* [← 02. 마일스톤 단계별 Antigravity 개발 접근법](./02_Milestone_Workflow_With_Antigravity.md)
* [04. 자율 수정 · 디버깅 · 실시간 검증 루프 →](./04_Autonomous_Dev_Debug_And_Verification_Loop.md)
* [02. 다직군 협업 & 핸드오프 파이프라인 방법론](../game-development-methodology-notes/01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md)
