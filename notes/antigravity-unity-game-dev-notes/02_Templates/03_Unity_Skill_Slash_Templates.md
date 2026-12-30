[← 이전: 02. 기본 슬래시 명령어](./02_Core_Slash_Command_Templates.md) | [목록으로](../README.md) | [다음: 04. 커스텀 슬래시 제작 →](./04_Custom_Slash_Skill_Authoring_Templates.md)

---

# 03. Unity 전용 스킬 슬래시 명령어 템플릿

> **사용 목적:** Antigravity에 탑재된 Unity 전용 스킬을 `/<스킬명>` 슬래시 명령어로 직접 호출해, 프로젝트 생성·패키지 관리·에디터 실시간 제어·물리/UI/비주얼 폴리싱·최적화·멀티플레이어까지 단계별로 바로 실행할 수 있는 템플릿을 제공한다. 각 스킬을 언제 선택할지는 [04. AI 친화적 Unity 아키텍처 & 스킬 라우팅](../01_Methodologies/04_AI_Friendly_Architecture_And_Skills.md)을 참고하세요.

---

## 1. 스킬 슬래시 명령어 호출 기본 규칙

Antigravity에서는 설치된 스킬 이름 앞에 `/`를 붙여 `/<스킬명>` 형태로 바로 호출할 수 있습니다. 필요에 따라 `/plan /<스킬명>`처럼 기본 슬래시 명령어와 조합하거나, 아래 템플릿처럼 프로젝트 경로·제약 조건을 함께 적어 오작동을 방지하세요.

---

## 2. 프로젝트 초기 구축 · 패키지 · 에디터 제어

### 2.1 `/new-unity-project` — 새 유니티 프로젝트 생성

```text
[빠른 기본 구축 (Paved 경로)]
/new-unity-project
장르: <2D 탑다운 액션 | 3D 플랫포머>
타깃 플랫폼: <Desktop | Android/iOS | WebGL>
렌더 파이프라인: URP
요청: 로컬 Git(`.gitignore` 포함)을 세팅하고, <핵심 조작 1가지 + 목표 + 승패/재시작>이 동작하는 첫 플레이 가능 루프까지 한 번에 구성해 줘.
```

```text
[단계별 질문형 (Guided) / 최소 뼈대 (--bare)]
/new-unity-project
진행 방식: <설정을 단계별로 나에게 물어가며 진행해 줘 | 게임 루프 없이 최소 빈 URP 프로젝트와 .gitignore만(`--bare`) 만들어 줘>
대상 경로: <C:\Projects\MyNewGame>
```

### 2.2 `/unity-package-management` — UPM 패키지 조회 · 설치 · 업그레이드

```text
/unity-package-management
프로젝트 경로: <C:\Projects\MyUnityGame>
요청:
1. 현재 `Packages/manifest.json`에 <Cinemachine / Input System / Localization 등> 최신 호환 버전이 설치돼 있는지 확인해 줘.
2. 없거나 구버전이면 설치/업그레이드하고, 변경된 `manifest.json` 내역과 재컴파일 오류 0건 여부까지 보고해 줘.
```

### 2.3 `/unity-cli` & `/unity-pipeline` — 에디터 제어 · 컴파일 · 테스트 · 라이브 검증

```text
[수정 후 재컴파일 + 필터링된 테스트 검증]
/unity-pipeline
프로젝트 경로: <C:\Projects\MyUnityGame>
<Assets/Scripts/Player/PlayerHealth.cs> 수정 후 아래 순서대로 검증해 줘:
1. `unity status --until-ready`로 에디터 연결 확인 (Safe Mode라면 `safeMode.compileErrors` 먼저 보고)
2. `unity command script recompile` 및 `recompile_status`로 컴파일 오류 0건 확인
3. `unity command test run --mode editor --filter <TestFixtureName>` 실행 및 통과 확인
4. Play Mode 진입 후 콘솔 에러가 없는지 `console status`로 확인하고 Play Mode 종료
(임시 디버그 코드는 절대 남기지 마.)
```

```text
[도메인 리로드 없는 실시간 테스트 (`MethodReload` / `script eval`)]
/unity-pipeline
프로젝트 경로: <C:\Projects\MyUnityGame>
- <CombatCalculator.CalculateDamage>에 `[MethodReload]`를 적용해 Play Mode 유지 상태에서 수치를 튜닝하거나,
- 새 테스트 스크립트 파일을 만들지 말고 `unity command script eval`로 현재 씬의 <EnemySpawner> 런타임 상태를 점검해 줘.
```

### 2.4 `/generate-editor-search-query` — 에디터 Search 창 쿼리 생성

```text
/generate-editor-search-query
프로젝트 경로: <C:\Projects\MyUnityGame>
찾고 싶은 대상: <예: Missing Script가 붙어 있는 씬 오브젝트 또는 Convex가 꺼진 MeshCollider 프리팹>
요청: 정확한 Unity Search 쿼리 문법을 만들고, 가능하면 에디터 Search 창을 열어 바로 확인할 수 있게 해 줘.
```

---

## 3. 게임플레이 · UI · 물리 · AI · 2D/셰이더 구현

### 3.1 `/create-ui` — UI Toolkit / uGUI + TMP 일관 UI 구축

```text
/create-ui
프로젝트 경로: <C:\Projects\MyUnityGame>
대상 UI: <예: 일시정지 메뉴(계속하기·볼륨 설정·메인으로) 또는 인게임 HUD 체력/스태미나 바>
규칙:
- 먼저 프로젝트가 `UI Toolkit(UXML/USS)`인지 `uGUI`인지 확인하고 같은 프레임워크로 작성해 줘.
- 텍스트는 깨지지 않게 TMP 폰트 설정을 점검하고, 버튼/슬라이더 이벤트는 직접 참조 대신 <EventChannelSO / C# 이벤트>에 연결해 줘.
```

### 3.2 `/create-2d-physics` & `/fix-3d-physics-collisions` — 2D/3D 물리

```text
[2D 물리 구현/수정]
/create-2d-physics
프로젝트 경로: <C:\Projects\MyUnityGame>
요청: 기존 2D Physics 시스템(2D Physics Core vs 레거시 Rigidbody2D)을 먼저 확인한 뒤, <가변 점프 / 코요테 타임 / 경사로 미끄러짐 방지 / 원웨이 플랫폼>을 적용해 줘.
```

```text
[3D 충돌 · 트리거 · 레이캐스트 진단 (추측 금지)]
/fix-3d-physics-collisions
증상: <예: Enemy의 OnTriggerEnter가 Player를 감지하지 못하거나 고속 투사체가 벽을 통과함>
점검 순서:
1. 양쪽 Collider / IsTrigger / Rigidbody(Kinematic 포함) 조합
2. Physics Layer Collision Matrix 설정
3. 이동 방식(`Transform.position` 직접 대입 vs `Rigidbody.MovePosition`) 및 Collision Detection 모드
원인을 먼저 보고하고, 승인하면 최소 범위로 수정해 줘.
```

### 3.3 `/initialize-ai-navigation` · `/build-gtk` · 2D/셰이더 스킬

```text
[AI Navigation 세팅]
/initialize-ai-navigation
<씬/구간>에 `NavMeshSurface`를 구성·베이크하고, 적 캐릭터가 <웨이포인트 순찰 → 시야/거리 내 플레이어 추적>을 하도록 `NavMeshAgent`와 동적 장애물(`NavMeshObstacle`)을 설정해 줘.
```

```text
[Unity 6.6+ Graph Toolkit 커스텀 에디터]
/build-gtk
Unity 6.6+ 환경에서 Graph Toolkit(GTK)을 사용해 디자이너가 <대화/퀘스트/스킬 트리>를 편집하는 커스텀 노드 에디터와 런타임 `ScriptableObject` 임포터를 만들어 줘. (Shader Graph/Animator 아님)
```

```text
[2D 픽셀 퍼펙트 / 스프라이트 / 타일 / 커스텀 셰이더 노드]
- 픽셀 아트 깨짐: `/configure-2d-pixel-perfect` — URP 2D에서 카메라 이동 시 타일 틈새 실선과 흐림 원인을 점검·수정해 줘.
- 스프라이트 슬라이싱: `/sprite-editor` — `<Assets/Sprites/Hero.png>`를 `64x64` 그리드, Pivot Bottom으로 슬라이싱하는 Editor 스크립트를 작성해 줘.
- 룰 타일: `/create-tile-palette-or-rule-tiles` — `<Assets/Tiles/Ground.png>` 기반으로 8방향 자동 연결 Rule Tile과 Tile Palette를 생성해 줘.
- 커스텀 셰이더 노드: `/shader-graph-create-custom-node` — `<Assets/Shaders/CustomRim.hlsl>` 함수를 리플렉션 기반 Shader Graph 커스텀 노드로 변환해 줘.
```

---

## 4. 완성도 보강 · 비주얼 · 사운드 · 최적화

### 4.1 `/craft-game-floors` — 평가(`score it`)와 선택적 폴리싱 분리

```text
[Step 1: 수정 없이 냉정한 평가만 받기]
/craft-game-floors
프로젝트 경로: <C:\Projects\MyUnityGame>
아직 파일을 수정하지 말고(`score it`), 비주얼·코어 루프·게임 필/VFX·사운드·UI 셸 기준으로 현재 완성도를 평가하고 가장 효과가 큰 개선 우선순위 TOP 5만 정리해 줘.
```

```text
[Step 2: 원하는 영역만 선택 적용]
/craft-game-floors
프로젝트 경로: <C:\Projects\MyUnityGame>
먼저 `git status`로 롤백 지점을 확인한 뒤, 기존 캐릭터 조작과 색감은 유지하면서 아래 3가지만 적용해 줘:
1. <URP 씬 라이팅 및 과하지 않은 Bloom + Tonemapping>
2. <피격 히트스톱·카메라 셰이크·타격 VFX>
3. <Audio Mixer `MusicVol`/`SFXVol` 노출 파라미터 및 옵션 UI 슬라이더 연동>
```

### 4.2 비주얼 · 오디오 · 감사 · 최적화 전용 슬래시 템플릿

```text
[프로젝트 정적 감사 후 배치 수정]
/project-auditor-fixes
프로젝트 경로: <C:\Projects\MyUnityGame>
1. Project Auditor 스캔을 실행해 Code / Assets / Settings 이슈를 심각도 순으로 요약해 줘.
2. 한 번에 전부 고치지 말고, 가장 영향이 큰 상위 5건만 1차 배치로 수정한 뒤 전후 변화와 테스트 결과를 보고해 줘.
```

| 목적 | 슬래시 명령어 | 복붙용 핵심 지시문 |
| :--- | :--- | :--- |
| **씬 라이팅** | `/light-scene` | `"현재 URP 씬의 주 광원·환경광·림 라이팅·포그 구성을 개선하고 라이트맵 베이크 필요 여부를 점검해 줘."` |
| **URP 후처리** | `/urp-postprocessing` | `"URP Volume의 Bloom/Tonemapping/DoF가 게임 뷰에 안 보임. Camera Post Processing 체크와 URP Asset 설정을 점검해 줘."` |
| **BiRP → URP 전환** | `/migrate-birp-to-urp` | `"Built-in 프로젝트를 URP로 마이그레이션하고, 분홍색으로 깨진 머티리얼과 커스텀 셰이더 변환 대상을 정리해 줘."` |
| **URP Render Graph** | `/validate-urp-render-graph-renderer-feature` | `"Unity 6 URP ScriptableRendererFeature의 Render Graph 리소스 연결, 머티리얼 바인딩, 패스 구조를 리뷰해 줘."` |
| **오디오 라우팅** | `/route-audio-to-mixer-groups` | `"씬과 프리팹의 모든 AudioSource를 재생 사운드 성격(BGM/SFX/UI/Voice)에 맞게 Audio Mixer 그룹으로 라우팅해 줘."` |
| **오디오 메모리/CPU** | `/optimize-audio` | `"Assets/Audio 클립 길이를 점검해 BGM은 Streaming(Vorbis), 짧은 SFX는 Decompress/Compressed, 3D 사운드는 Force To Mono로 최적화해 줘."` |
| **TMP 폰트 최적화** | `/optimize-text-mesh-pro` | `"한글/CJK 폰트 용량·메모리를 줄이도록 TMP Font Asset 아틀라스 크기, Dynamic/Static 및 Fallback 폰트 스택을 최적화해 줘."` |
| **Sprite Atlas** | `/manage-sprite-atlas` | `"UI와 인게임 스프라이트 드로우 콜을 줄이기 위해 Master/Variant SpriteAtlas 구성과 프리빌드 패킹 설정을 정리해 줘."` |
| **WebGL/WebGPU 최적화** | `/optimize-web` | `"WebGL 빌드 용량과 초기 로딩·프레임 드롭을 줄이도록 압축(Brotli/Gzip), 코드 스트리핑, 텍스처/오디오 임포트, 셰이더 배리언트를 최적화해 줘."` |

---

## 5. 멀티플레이어 · 라이브 서비스 · 수익화 · 빌드 · XR

| 확장 분야 | 슬래시 명령어 | 복붙용 핵심 지시문 |
| :--- | :--- | :--- |
| **온라인 멀티플레이어** | `/build-multiplayer-game` | `"2~4인 협동 게임을 Netcode for GameObjects + Relay/Lobby로 구성하고, 호스트/조인 흐름과 상태 동기화 데싱크 방지 구조를 잡아 줘."` |
| **라이브 백엔드 (UGS)** | `/build-live-game` | `"Unity Gaming Services로 익명 로그인, Cloud Save, Cloud Code 서버 검증 보상, Remote Config, 리더보드 연동을 구성해 줘."` |
| **음성·텍스트 채팅** | `/setup-vivox-voice-chat` | `"로비/팀 채널, 거리 기반 근접 음성(Positional Voice) 및 음소거 제어 기능을 Unity Vivox로 연동해 줘."` |
| **게임 텔레메트리** | `/instrument-game-telemetry` | `"스테이지 클리어율, 이탈 구간, 재화 수급 밸런스를 추적할 수 있게 Insights Events 텔레트리 이벤트를 설계하고 심어 줘."` |
| **다국어 로컬라이제이션** | `/localize-unity-project` | `"Unity Localization 패키지를 세팅하고 한국어·영어·일본어 Locale, String Table, CJK 폰트 폴백까지 연결해 줘."` |
| **인앱 결제 (IAP)** | `/implement-in-app-purchases` | `"Unity IAP로 소비성 상품과 구독 상품 및 영수증 검증(또는 Stripe/Coda 직접 결제) 구조를 구현해 줘."` |
| **광고 미디에이션** | `/levelplay-unity-integration` | `"LevelPlay 미디에이션으로 보상형/전면/배너 광고 배치 설계와 프라이버시·빌드 설정을 연동해 줘."` |
| **클라우드 빌드** | `/manage-cloud-build` | `"Unity Build Automation에서 Windows/Android 빌드 타깃을 구성하거나 최근 클라우드 빌드 실패 로그를 분석해 줘."` |
| **XR / OpenXR** | `/create-xr` | `"OpenXR / Meta Quest 타깃 XR Rig와 그래픽 최적화 설정으로 프로젝트를 세팅해 줘."` |
| **CAD / Transform** | `/import-and-optimize-cad-models` · `/transform-cli` | `"CAD/포인트 클라우드 임포트, RuleSet/LOD 최적화 또는 Transform CLI(`pxz`) 변환 파이프라인을 구성해 줘."` |

> **참고:** 스프라이트 3x3 색상 패턴 분석이 필요할 때는 `/sprite-segment-3x3grid` 스킬도 동일한 방식으로 호출할 수 있습니다.

---

## 🔗 참고 자료

* [02. Antigravity 기본 슬래시 명령어 유니티 템플릿](./02_Core_Slash_Command_Templates.md)
* [04. 프로젝트 전용 커스텀 슬래시 명령어(SKILL.md) 제작 템플릿 →](./04_Custom_Slash_Skill_Authoring_Templates.md)
* [04. AI 친화적 Unity 아키텍처 & 스킬 라우팅](../01_Methodologies/04_AI_Friendly_Architecture_And_Skills.md)
* [05. 구현 · 자율 검증 · 실시간 디버깅 루프](../01_Methodologies/05_Autonomous_Dev_And_Debugging_Loop.md)
* [06. 데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포](../01_Methodologies/06_Data_Audit_Optimization_And_Release.md)
