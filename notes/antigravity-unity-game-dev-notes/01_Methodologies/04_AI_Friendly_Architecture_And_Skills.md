[← 이전: 03. 마일스톤 & Game Craft](./03_Milestone_Flow_And_Game_Craft.md) | [목록으로](../README.md) | [03. Unity 스킬 슬래시 템플릿](../02_Templates/03_Unity_Skill_Slash_Templates.md) | [다음: 05. 구현 · 자율 검증 · 디버깅 →](./05_Autonomous_Dev_And_Debugging_Loop.md)

---

# 04. AI 친화적 Unity 아키텍처 & 스킬 라우팅

> **목적:** 본격적인 시스템 구현 중 AI 에이전트가 코드를 수정할 때 다른 시스템·씬·프리팹을 연쇄적으로 깨뜨리지 않도록 **Unity 구조를 디커플링하는 설계 원칙**과, 작업 성격에 맞는 **Antigravity Unity 스킬 · 확장 프롬프트 · 병렬 분업 경계**를 정리합니다.

---

## 1. AI 친화적 디커플링 아키텍처 ([src/Unity/Framework](../../../src/Unity/Framework) 연계)

에이전트는 한 번에 읽을 수 있는 컨텍스트 창이 제한되어 있고, 한 수정이 여러 파일과 직렬화된 씬에 걸쳐 번질수록 오류 확률과 토큰 소모가 급격히 커집니다. 따라서 **AI 시대의 Unity 아키텍처 핵심은 "수정 영향 반경의 격리(Isolation)"**입니다.

```text
[UI Layer (HUD / Menu)] ──구독──▶ [Events (EventChannelSO / EventBus)] ◀──발행── [Gameplay Layer]
                                                                                     │
                                                                                     ▼
                                                  [Data (ScriptableObject / DataContext)] + [Core (StateMachine / ServiceLocator)]
```

### 1.1 디커플링 4원칙
1. **거대 MonoBehaviour 분리 (`StateMachine` + `EventChannelSO`):**
   * 플레이어 스크립트 1,000줄 안에 이동·공격·피격·UI 갱신·사운드를 다 넣으면 UI 수치 하나를 고칠 때도 전체를 읽고 씬 참조를 건드리게 됩니다.
   * [State Machine (`IState`, `IStateMachine`)](../../../src/Unity/Framework/State%20Machine/IStateMachine.cs)로 상태별 클래스를 분리하고, UI·오디오·카메라는 [Event Channel (`GenericEventChannelSO`)](../../../src/Unity/Framework/Event%20Channel/Scriptable%20Objects/GenericEventChannelSO.cs) 또는 [Event Bus](../../../src/Unity/Framework/Event%20Bus/EventBus.cs)로 간접 연결하면 에이전트가 **단 1~2개 `.cs` 파일만 수정**해 기능을 완성할 수 있습니다.
2. **구현 대신 인터페이스 계약 (`SerializeInterface` · `ServiceLocator`):**
   * [InterfaceReference](../../../src/Unity/Framework/SerializeInterface/InterfaceReference.cs)와 [IServiceLocator](../../../src/Unity/Framework/ServiceLocator/IServiceLocator.cs)를 쓰면 구체 클래스를 교체하거나 Mock 테스트(`EditMode`)를 붙일 때 인스펙터 직렬화 참조가 깨지지 않습니다.
3. **데이터와 로직 분리 (`ScriptableObject` · `DataContext`):**
   * 전투 계수, 웨이브, 스탯을 코드 상수에 하드코딩하지 않고 `ScriptableObject`와 [DataContext](../../../src/Unity/Framework/Data%20Context/DataContext.cs)로 분리해 코드 재컴파일 없이 수치를 조정하고 자동 검증하기 쉽게 만듭니다.
4. **씬 분리 및 에디터 API 우선 조작:**
   * 거대한 단일 씬 하나에 모든 오브젝트를 몰아넣지 말고 **역할별 Additive Sub-scene과 Prefab Variant**로 쪼갭니다. 씬·프리팹·패키지 수정은 YAML/JSON 수동 편집 대신 `unity command` 또는 `unity-package-management`를 통해 처리합니다.

### 1.2 패키지 · 프레임워크 · 커스텀 에디터 요청 프롬프트 예시

```text
[UPM 패키지 설치/업그레이드 요청 (`unity-package-management`)]
"현재 프로젝트에 Cinemachine이랑 Input System 최신 호환 버전이 설치돼 있는지 확인하고,
없으면 UPM으로 추가해 줘. 설치 후 Packages/manifest.json 변경 사항과 재컴파일 오류 없는지까지 알려 줘."

[아키텍처 규칙 지정 프롬프트 (`src/Unity/Framework` 스타일)]
"플레이어 상태 머신과 데미지 피드백 시스템을 만들어 줘.
- 상태 전환은 IState / IStateMachine 패턴(OnEnter, OnExit, Update 분리)으로 구현하고
- UI 체력바/사운드 연동은 직접 참조 대신 ScriptableObject 기반 EventChannelSO로 발행해 줘
- 인스펙터에서 인터페이스 의존성을 연결해야 할 때는 InterfaceReference / RequireInterface를 쓰고
- 싱글톤 남용 대신 Bootstrap 또는 ServiceLocator를 통해 의존성을 주입해 줘."

[Unity 6.6+ Graph Toolkit 에디터 툴 요청 (`build-gtk`)]
"Unity 6.6 이상에서 Unity Graph Toolkit(GTK)을 사용해
디자이너가 퀘스트/대화 분기를 편집할 수 있는 커스텀 노드 에디터와
런타임 ScriptableObject 에셋 임포터를 만들어 줘. (Shader Graph/Animator는 아님)"
```

---

## 2. 입력 · 모바일 확장성 · UI 일관성 규율

### 2.1 "모바일 포팅 시 처음부터 다시 짜지 않는 입력 규율"
1. **프로젝트 기존 입력 백엔드 먼저 확인:** `Packages/manifest.json`의 `com.unity.inputsystem` 존재 여부와 `ProjectSettings/ProjectSettings.asset`의 `activeInputHandler`(`0` Legacy, `1` Input System, `2` Both)를 먼저 읽고 기존 방식을 존중합니다. *(에디터 재시작을 유발하는 설정 전환을 임의로 강행하지 않습니다.)*
2. **직접 장치 폴링 금지 → InputActions 콜백 구독:** 게임플레이 스크립트에서 `Keyboard.current`, `Mouse.current`, `Touchscreen.current` 또는 `Input.GetKey`를 직접 읽지 말고, 공용 `InputActions` 에셋의 `performed`/`canceled` 콜백을 `OnEnable`/`OnDisable`에서 구독·해제해 공개 메서드로 전달합니다.
3. **터치/온스크린 경로 분리:** 모바일 대응 시 온스크린 스틱과 UI 버튼을 두고 `Application.isMobilePlatform` 기반 스위치로 감싸 데스크톱 화면을 어지럽히지 않으면서 PlayMode/Eval에서 스위치를 켜 검증할 수 있게 구성합니다.

### 2.2 UI 일관성 (`create-ui`) 및 게임플레이 실전 프롬프트
* 프로젝트가 **UI Toolkit(`UXML`/`USS`)**, **uGUI(`Canvas` + `TMP`)**, **IMGUI**(에디터 툴) 중 무엇을 쓰는지 먼저 확인하고 같은 화면에서 혼용하지 않습니다.
* TextMeshPro 텍스트 최초 추가 시 **TMP Essentials 임포트 여부**를 확인하고, 다국어 대응 예정이라면 처음부터 `localize-unity-project` · `optimize-text-mesh-pro` 규칙에 맞춰 폰트 폴백 스택을 구성합니다.

| 분야 | 실전 프롬프트 예시 | 효과적인 이유 |
| :--- | :--- | :--- |
| **UI 생성/수정** (`create-ui`) | `"현재 프로젝트가 UI Toolkit(UXML/USS)을 쓰는지 uGUI를 쓰는지 먼저 확인하고, 같은 방식으로 일시정지 메뉴(계속하기·설정·나가기)를 만들어 줘. TMP 폰트 설정도 깨지지 않게 확인해 줘."` | 프로젝트 UI 프레임워크를 자동으로 맞춰 일관성 유지 |
| **2D 물리** (`create-2d-physics`) | `"2D 횡스크롤 점프 캐릭터에 가변 점프, 지면 레이어 체크, 경사로 미끄러짐 방지(2D Physics)를 적용해 줘. 기존 Rigidbody2D/Physics 설정을 먼저 읽고 맞춰 줘."` | 레거시 Rigidbody 2D / 2D Physics Core 환경에 맞춰 구현 |
| **AI 길찾기** (`initialize-ai-navigation`) | `"AI Navigation 패키지로 NavMeshSurface를 베이크하고, 적 캐릭터가 웨이포인트를 순찰하다 플레이어를 감지하면 추적하도록 NavMeshAgent와 장애물(NavMeshObstacle)을 설정해 줘."` | NavMesh Surface·Agent·Obstacle·Link 구성을 누락 없이 처리 |
| **타일맵/스프라이트** (`sprite-editor`) | `"이 캐릭터 스프라이트 시트(Assets/Sprites/Hero.png)를 64x64 그리드로 슬라이싱하고 Pivot을 Bottom으로 맞추는 Editor 스크립트를 만들어 줘."` | `sprite-editor` 워크플로우로 반복 수작업 제거 |

---

## 3. 작업 단계별 Antigravity Unity 스킬 라우팅 맵

범용 코딩 지시 대신 작업 영역에 맞는 전문 스킬을 호출하면 최신 Unity 6 API와 Done Gate 검증 절차를 자동으로 밟게 할 수 있습니다. 각 스킬의 복사용 슬래시 템플릿은 [03. Unity 전용 스킬 슬래시 템플릿](../02_Templates/03_Unity_Skill_Slash_Templates.md)을 참고하세요.

| 개발 영역 | 활용할 Antigravity 스킬 | 언제 / 어떤 판단으로 선택하나? |
| :--- | :--- | :--- |
| **초기 생성 · 패키지 · CLI** | `new-unity-project`, `unity-cli`, `unity-package-management` | 프로젝트 부트스트랩(Paved/Guided/Bare), 에디터 버전/모듈 확인, UPM 패키지 조회 및 안전한 `package add` |
| **품질 바닥선 마감 (Craft)** | `craft-game-floors` | 코어 루프·아트 바이블·조명·카메라·조작감(Feel)·사운드·타이틀 셸·세이브/Telemetry·6축 Visual Scorecard 구축 |
| **게임플레이 · 물리 · UI · AI** | `create-ui`, `create-2d-physics`, `fix-3d-physics-collisions`, `initialize-ai-navigation`, `build-gtk` | UXML/uGUI 제작, 2D 물리/코요테 타임, 3D Trigger/Raycast 진단, NavMesh 경로 탐색, Unity 6.6+ Graph Toolkit 에디터 |
| **2D · 스프라이트 · 픽셀 아트** | `sprite-editor`, `sprite-segment-3x3grid`, `manage-sprite-atlas`, `create-tile-palette-or-rule-tiles`, `configure-2d-pixel-perfect` | 시트 슬라이싱/피벗, 3x3 색상 패턴 분할, Rule Tile & Tile Palette, 프리빌드 SpriteAtlas, PixelPerfectCamera 블러/지터 해결 |
| **라이팅 · URP · 셰이더 · CAD** | `light-scene`, `urp-postprocessing`, `migrate-birp-to-urp`, `shader-graph-create-custom-node`, `validate-urp-render-graph-renderer-feature`, `import-and-optimize-cad-models`, `transform-cli` | 씬 라이팅/무드, Volume 블룸/톤매핑, BiRP→URP 전환, HLSL 리플렉션 커스텀 노드, Unity 6 Render Graph 리뷰, Pixyz CAD/Transform CLI(`pxz`) |
| **사운드 · 폰트 · 현지화** | `route-audio-to-mixer-groups`, `optimize-audio`, `optimize-text-mesh-pro`, `localize-unity-project` | AudioSource 믹서 그룹 라우팅, Load Type/Mono 최적화, TMP SDF/CJK 폴백, 다국어 String/Asset Table |
| **멀티 · 라이브 · 수익화 · XR** | `build-multiplayer-game`, `setup-vivox-voice-chat`, `build-live-game`, `instrument-game-telemetry`, `implement-in-app-purchases`, `levelplay-unity-integration`, `create-xr` | Netcode 동기화/매치메이킹, Vivox 음성/텍스트 채팅, UGS 인증/저장/리더보드, Insights Telemetry, IAP 영수증 검증, LevelPlay 광고 미디에이션, OpenXR/Quest 세팅 |
| **검증 · 검색 · 감사 · 빌드** | `unity-pipeline`, `generate-editor-search-query`, `project-auditor-fixes`, `optimize-web`, `manage-cloud-build` | 실시간 컴파일·테스트·Eval·캡처, Search 창 쿼리, Project Auditor 정적 스캔, WebGL/WebGPU 축소, Unity Build Automation |

### 3.1 멀티플레이어 · 라이브 · 수익화 · 현지화 확장 프롬프트 예시

| 확장 영역 | 실전 프롬프트 예시 |
| :--- | :--- |
| **온라인 멀티플레이어** (`build-multiplayer-game`) | `"2~4인 협동 게임을 Netcode for GameObjects + Relay/Lobby로 구성하려 해. 호스트/조인 흐름과 플레이어 위치·체력 동기화에서 데싱크가 안 나게 구조를 잡고 구현해 줘."` |
| **라이브 백엔드** (`build-live-game`) | `"Unity Gaming Services로 익명 로그인, Cloud Save(플레이어 진행도), Cloud Code(서버 검증 보상 지급), Remote Config, 리더보드 연동 구조를 잡아 줘."` |
| **음성/텍스트 채팅** (`setup-vivox-voice-chat`) | `"멀티플레이어 로비와 팀 채널, 거리 기반 근접 음성(Positional Voice) 및 음소거 기능을 Unity Vivox로 추가해 줘."` |
| **게임 텔레메트리** (`instrument-game-telemetry`) | `"스테이지 클리어율, 이탈 구간, 재화 수급 밸런스를 파악할 수 있게 Insights Events 텔레트리 이벤트를 설계하고 게임 핵심 지점에 심어 줘."` |
| **다국어 로컬라이제이션** (`localize-unity-project`) | `"Unity Localization 패키지를 세팅하고 한국어·영어·일본어 Locale, String Table, CJK 폰트 폴백까지 연결해 줘."` |
| **인앱 결제 / 광고** (`implement-in-app-purchases` · `levelplay-unity-integration`) | `"Unity IAP로 소비성 젬 상품과 월정액 구독 + 영수증 검증 구조를 구현해 줘."` / `"LevelPlay 미디에이션으로 보상형 광고(리바이브)와 전면 광고 배치 지점을 설계하고 연동해 줘."` |
| **클라우드 빌드** (`manage-cloud-build`) | `"Unity Build Automation에서 Windows/Android 빌드 타깃을 구성하고 최근 클라우드 빌드 실패 로그 원인을 분석해 줘."` |

---

## 4. 서브에이전트와 병렬 분업(`/teamwork`, `/swarm`)의 올바른 경계

Antigravity에서는 복잡한 작업을 `research` 서브에이전트나 `/teamwork` · `/swarm`(또는 `invoke_subagent`)으로 나눌 수 있지만, **Unity 프로젝트에서는 병렬화할 수 있는 일과 직렬화해야 하는 일을 반드시 구분**해야 합니다.

| 구분 | 병렬 처리 권장 (Parallel Safe) | 단일 세션 순차 처리 권장 (Serialize Required) |
| :--- | :--- | :--- |
| **대표 작업** | • 여러 폴더의 레거시 코드·의존성 조사 (`research` 읽기 전용)<br>• 서로 독립된 순수 C# 모듈/테스트(`CombatFormula`, `SaveSerializer`, `EditMode Test`)<br>• 로컬/웹 문서 API 스펙 확인 | • **동일 `.unity` 씬 또는 공용 `.prefab` 수정**<br>• **`Packages/manifest.json` / ProjectSettings 변경**<br>• 하나의 실행 중인 Unity 에디터를 구동(`unity command`)하는 단계 |
| **핵심 이유** | 읽기 탐색이나 순수 `.cs` 테스트 작성은 파일 충돌·Domain Reload 경합이 없음 | 한 에디터에 여러 에이전트가 동시에 `recompile`·`scene` 명령을 쏘면 상태가 뒤섞이고 씬이 손상됨 *(동시 에디터 구동 시 별도 Worktree + `--project-path` 핀 격리 필수)* |

---

## 🔗 다음 단계

* [← 03. 마일스톤별 개발 흐름 & 게임 완성도(Craft Floors)](./03_Milestone_Flow_And_Game_Craft.md)
* [05. 구현 · 자율 검증 · 실시간 디버깅 루프 →](./05_Autonomous_Dev_And_Debugging_Loop.md)
* [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)
