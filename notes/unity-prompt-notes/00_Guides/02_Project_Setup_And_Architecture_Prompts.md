[← 이전: 01. 원칙 & 워크플로우](./01_Prompt_Principles_And_Antigravity_Workflow.md) | [Unity Prompt Notes 목록](../README.md) | [다음: 03. 디버깅·폴리싱·최적화 →](./03_Debugging_Optimization_And_Polish_Prompts.md)

---

# 02. 프로젝트 초기 구축 · 아키텍처 · 에디터 제어 프롬프트

> **학습 목표:** Antigravity에게 새 유니티 프로젝트 생성, UPM 패키지 관리, C# 프레임워크 설계, UI·물리·내비게이션 구현, 그리고 실행 중인 Unity 에디터 실시간 제어를 정확히 지시하는 프롬프트 패턴을 익힌다.

---

## 1. 새 프로젝트 시작 프롬프트 (`new-unity-project` 흐름)

Antigravity에 새 프로젝트를 요청할 때는 **진행 방식(자동 기본 경로 vs 질문형)**과 **장르·2D/3D·타깃 플랫폼·최소 루프**를 함께 적으면 시행착오 없이 바로 실행 가능한 상태로 만들어 줍니다.

| 원하는 진행 방식 | 프롬프트에 넣을 핵심 표현 | 동작 특징 |
| :--- | :--- | :--- |
| **빠른 기본 생성 (Paved)** | `"URP 3D 탑다운 액션 프로토타입 프로젝트 새로 만들어 줘. 데스크톱 타깃, 로컬 Git 포함, 기본 플레이어블 루프까지 구성해 줘."` | 전제 조건(Assumptions)을 한 번 요약한 뒤 생성·패키지·기본 루프까지 일관되게 구축 |
| **단계별 확인 (Guided)** | `"새 Unity 2D 프로젝트 만들 건데, 설정이나 패키지 선택할 때마다 나한테 질문하면서 단계별로 진행해 줘."` | 에디터 버전·플랫폼·수익화·패키지를 단계별로 확인받은 뒤 진행 |
| **빈 뼈대만 생성 (`--bare`)** | `"다른 샘플 코드나 루프 없이 최소한의 빈 URP 3D 프로젝트와 .gitignore만 만들어 줘."` | 프로젝트 생성·Git·요청한 패키지만 구성하고 게임 루프/추가 플로어는 생략 |

> **모바일/터치 확장 팁:** PC 프로토타입으로 시작하더라도 추후 iOS/Android 출시 가능성이 있다면 `"Input System의 Actions 기반으로 입력을 분리하고 직접 Keyboard.current 폴링은 쓰지 마"`라고 명시해 두는 것이 안전합니다. 반대로 키보드 전용 전략 게임이라면 `"PC 키보드/마우스 전용이라 터치 대응은 제외해"`라고 명확히 알려 주세요.

---

## 2. 패키지 관리 & C# 아키텍처 설계 프롬프트

### 2.1 UPM 패키지 설치·확인 (`unity-package-management`)

```text
[패키지 설치/업그레이드 요청]
"현재 프로젝트에 Cinemachine이랑 Input System 최신 호환 버전이 설치돼 있는지 확인하고,
없으면 UPM으로 추가해 줘. 설치 후 Packages/manifest.json 변경 사항과 재컴파일 오류 없는지까지 알려 줘."
```

### 2.2 저장소 프레임워크 패턴 반영 요청 (`src/Unity/Framework` 스타일)

현재 `dev-docs` 저장소의 [src/Unity/Framework](../../../src/Unity/Framework)에는 `Event Channel`, `Event Bus`, `State Machine`, `ServiceLocator`, `SerializeInterface`, `ReadOnly` 등의 설계 패턴이 포함되어 있습니다. 새 스크립트를 맡길 때 참고할 패턴을 짚어 주면 결합도가 낮은 코드를 얻을 수 있습니다.

```text
[아키텍처 규칙 지정 프롬프트]
"플레이어 상태 머신과 데미지 피드백 시스템을 만들어 줘.
- 상태 전환은 IState / IStateMachine 패턴(OnEnter, OnExit, Update 분리)으로 구현하고
- UI 체력바/사운드 연동은 직접 참조 대신 ScriptableObject 기반 EventChannelSO로 발행해 줘
- 인스펙터에서 인터페이스 의존성을 연결해야 할 때는 InterfaceReference / RequireInterface를 쓰고
- 싱글톤 남용 대신 Bootstrap 또는 ServiceLocator를 통해 의존성을 주입해 줘."
```

### 2.3 에디터 그래프/상태머신 툴 제작 (`build-gtk`)

```text
[Unity 6.6+ Graph Toolkit 에디터 툴 요청]
"Unity 6.6 이상에서 Unity Graph Toolkit(GTK)을 사용해
디자이너가 퀘스트/대화 분기를 편집할 수 있는 커스텀 노드 에디터와
런타임 ScriptableObject 에셋 임포터를 만들어 줘. (Shader Graph/Animator는 아님)"
```

---

## 3. 게임플레이 · UI · 물리 · AI 네비게이션 프롬프트

| 분야 | 실전 프롬프트 예시 | 효과적인 이유 |
| :--- | :--- | :--- |
| **UI 생성/수정** (`create-ui`) | `"현재 프로젝트가 UI Toolkit(UXML/USS)을 쓰는지 uGUI를 쓰는지 먼저 확인하고, 같은 방식으로 일시정지 메뉴(계속하기·설정·나가기)를 만들어 줘. TMP 폰트 설정도 깨지지 않게 확인해 줘."` | 프로젝트 UI 프레임워크를 자동으로 맞춰 일관성 유지 |
| **2D 물리** (`create-2d-physics`) | `"2D 횡스크롤 점프 캐릭터에 가변 점프, 지면 레이어 체크, 경사로 미끄러짐 방지(2D Physics)를 적용해 줘. 기존 Rigidbody2D/Physics 설정을 먼저 읽고 맞춰 줘."` | 레거시 Rigidbody 2D / 2D Physics Core 환경에 맞춰 구현 |
| **AI 길찾기** (`initialize-ai-navigation`) | `"AI Navigation 패키지로 NavMeshSurface를 베이크하고, 적 캐릭터가 웨이포인트를 순찰하다 플레이어를 감지하면 추적하도록 NavMeshAgent와 장애물(NavMeshObstacle)을 설정해 줘."` | NavMesh Surface·Agent·Obstacle·Link 구성을 누락 없이 처리 |
| **타일맵/스프라이트** | `"이 캐릭터 스프라이트 시트(Assets/Sprites/Hero.png)를 64x64 그리드로 슬라이싱하고 Pivot을 Bottom으로 맞추는 Editor 스크립트를 만들어 줘."` | `sprite-editor` 워크플로우로 반복 수작업 제거 |

---

## 4. 실행 중 Unity Editor 제어 & 라이브 테스트 프롬프트

Unity 에디터가 켜져 있고 `com.unity.pipeline` 및 `unity-cli`가 준비된 상태라면, Antigravity에게 코드 수정뿐 아니라 **실제 에디터 상태 확인과 테스트 검증**까지 한 번에 맡길 수 있습니다.

```text
[에디터 연동 수정 + 검증 요청]
"프로젝트 경로는 C:\Projects\MyGame 이야.
PlayerHealth.cs의 무적 시간 버그를 수정한 뒤:
1. unity-pipeline으로 스크립트를 재컴파일하고 컴파일 오류가 0건인지 확인해 줘.
2. EditMode 테스트 중 PlayerHealthTests만 필터링해 실행해 줘.
3. 테스트가 통과하면 Play Mode에 진입해 콘솔 에러가 없는지 확인한 뒤 Play Mode를 종료해 줘.
(임시 디버그 로그 코드는 남기지 말고 정리해 줘.)"
```

### 알아두면 좋은 에디터 제어 활용 프롬프트 3가지

1. **도메인 리로드 없이 실시간 메서드 테스트 (`MethodReload`):**
   * `"Play Mode를 끄지 않고 빠르게 수치/로직을 시험할 수 있게 CombatCalculator.CalculateDamage 메서드에 [MethodReload]를 적용해 두고, 내가 OK할 때까지 수정 후 methodreload로 바로 반영해서 동작을 확인해 줘."`
2. **에디터 내 씬/에셋 검색 쿼리 (`generate-editor-search-query`):**
   * `"Unity Search 창에서 'MeshCollider를 쓰면서 Convex가 꺼져 있는 프리팹'이나 'Missing Script가 있는 씬 오브젝트'를 찾는 검색 쿼리를 만들고 Search 창을 열어 줘."`
3. **실행 중 임의 C# 점검 (`script eval`):**
   * `"Play Mode 실행 중에 새 테스트 스크립트를 만들지 말고, unity command script eval로 현재 씬의 EnemySpawner 활성 개체 수와 풀 상태를 확인해 줘."`

---

## 💡 핵심 요약 (Key Takeaways)

1. 새 프로젝트 요청 시 **Paved(빠른 기본 구축)**, **Guided(단계별 질문)**, **`--bare`(최소 뼈대)** 중 원하는 진행 방식을 먼저 말하면 흐름이 어긋나지 않는다.
2. UI·입력·물리 구현을 맡길 때는 **"프로젝트가 이미 사용 중인 방식을 먼저 확인하고 맞춰 달라"**고 지정해 중복/불일치를 막는다.
3. 에디터가 실행 중이라면 **"재컴파일 → 필터링된 테스트 실행 → 콘솔 에러 확인 → 임시 로그 제거"**까지 완료 조건에 묶어 한 번에 검증받을 수 있다.

---

## 📝 오늘의 메모 / 트러블슈팅

* `unity-cli` 명령은 프로젝트 경로(`--project-path`)가 명확할 때 가장 빠르고 안전하게 동작합니다. 여러 유니티 에디터를 동시에 열어 두었다면 프롬프트에 **대상 프로젝트 폴더 경로**를 꼭 명시하세요.

---

## 🔗 참고 자료

- [01. 유니티 프롬프트 기본 원칙 & Antigravity 워크플로우](./01_Prompt_Principles_And_Antigravity_Workflow.md)
- [src/Unity/Framework 구조](../../../src/Unity/Framework)
- [03. 디버깅 · 게임 완성도 보강 · 최적화 · 확장 프롬프트 →](./03_Debugging_Optimization_And_Polish_Prompts.md)
