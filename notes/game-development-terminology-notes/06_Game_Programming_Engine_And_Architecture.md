[← 이전: 05. 게임 사운드](./05_Game_Audio_And_Sound_Design.md) | [용어 백과사전 목록](./README.md) | [다음: 07. 최적화·네트워크 →](./07_Client_Rendering_Optimization_And_Network.md)

---

# 06. 게임 프로그래밍 · 엔진 구조 · 수학/물리/AI 용어

> **수록 범위:** 게임 루프와 엔진 코어, 메모리/GC·멀티스레딩·설계 패턴, 게임 수학·물리 충돌 처리, 게임 AI 의사결정/길찾기 실무 용어를 정리합니다.

---

## 1. 게임 루프 · 엔진 코어 구조

* **게임 루프 (Game Loop):** 게임이 종료될 때까지 `입력 처리 → 상태 갱신(Update/Physics) → 화면 렌더링(Render)`을 무한 반복하는 심장부 루프.
* **델타 타임 (Delta Time, `dt`):** 직전 프레임이 완료되어 현재 프레임이 시작되기까지 걸린 실제 경과 시간(초). 이동·회전량에 `dt`를 곱해야 30fps PC와 144fps PC에서 캐릭터 속도가 동일해진다.
* **가변 타임스텝 (Variable Timestep / `Update`) vs 고정 타임스텝 (Fixed Timestep / `FixedUpdate`):**
  * **Variable:** 렌더링 주사율에 맞춰 매 프레임 간격이 유동적으로 호출됨(입력·카메라·연출).
  * **Fixed:** 항상 일정한 시간 간격(예: `0.02초` = 초당 50회)으로 실행되어 물리 시뮬레이션의 결정론성과 안정성을 보장.
* **프레임 레이트 (FPS) vs 프레임 타임 (Frame Time / Budget):**
  * 1초당 화면이 갱신되는 횟수(`FPS`)보다 최적화 실무에서는 **1프레임을 그리는 데 걸린 시간(`ms`)**을 기준으로 본다. `60fps = 16.67ms`, `30fps = 33.33ms`, `120fps = 8.33ms`.
* **수직 동기화 (V-Sync) & 화면 찢어짐 (Screen Tearing):** GPU가 새 프레임을 버퍼에 그리는 도중에 모니터가 화면을 읽어 위아래가 어긋나는 현상이 `Screen Tearing`이며, 모니터 주사율 주기에 맞춰 프레임을 내보내 이를 막는 기능이 `V-Sync`다(단, 입력 지연 Input Lag이 소폭 증가하며, 이를 보완한 가변 주사율 기술이 `G-Sync / FreeSync`).
* **트랜스폼 계층 (Transform Hierarchy) & 월드/로컬 공간 (World vs Local Space):** 부모 오브젝트가 움직이면 자식 오브젝트가 함께 따라가는 트리 구조. `World Space`는 씬 절대 좌표, `Local Space`는 부모 기준 상대 좌표다.
* **컴포넌트 기반 아키텍처 (Component-Based) vs ECS (Entity Component System):**
  * **Component (MonoBehaviour 등):** 데이터와 로직을 가진 부품을 게임 오브젝트에 조립하는 방식(직관적, 단 객체가 수만 개가 되면 캐시 미스 증가).
  * **ECS / DOD (데이터 지향 설계):** 고유 ID(`Entity`), 순수 데이터(`Component`), 순수 로직(`System`)을 분리하고 같은 컴포넌트 배열을 연속 메모리(`SoA`)에 묶어 CPU 캐시 효율과 멀티스레드 병렬성을 극대화하는 구조.
* **직렬화 (Serialization) · GUID · `.meta` 파일:** 객체나 에셋 설정을 디스크에 저장하고 인스펙터에 노출하는 과정(`Serialization`). Unity에서는 모든 에셋과 스크립트의 고유 식별자(`GUID`)를 짝꿍 **`.meta` 파일**에 기록하므로, `.meta`가 누락되면 씬/프리팹 참조가 전부 끊긴다(`Missing Script`).
* **어드레서블 / 에셋 번들 (Addressables / AssetBundle):** 빌드 용량을 줄이고 메모리 점유를 통제하기 위해 씬·텍스처·프리팹을 원격/로컬 묶음으로 분리해 **비동기 로드/언로드(Reference Counting)**하는 리소스 관리 체계.
* **도메인 리로드 (Domain Reload):** 에디터에서 C# 스크립트를 수정해 컴파일한 뒤 정적 변수·어셈블리 상태를 초기화하고 재적재하는 과정. 대규모 프로젝트에서 플레이 진입 지연을 유발하는 주원인 중 하나다.

---

## 2. 메모리 · 멀티스레딩 · 게임 아키텍처 패턴

* **스택 (Stack) vs 힙 (Heap):** 값 타입·지역 변수가 빠르게 생성/소멸되는 메모리 영역(`Stack`) vs 참조 타입 객체가 동적 할당되는 영역(`Heap`).
* **가비지 컬렉션 (Garbage Collection, GC) & GC 스파이크 (GC Spike):** C#(.NET) 등 관리형 언어에서 더 이상 쓰이지 않는 힙 메모리를 수거하는 과정(`GC`). 수거 순간 실행 스레드가 잠시 멈춰(**Stop-the-World**) 프레임이 뚝 끊기는 현상을 `GC Spike`라고 하며, 고빈도 루프(`Update`)에서는 **Zero-Allocation** 패턴으로 힙 할당을 0으로 유지해야 한다.
* **오브젝트 풀링 (Object Pooling):** 총알·데미지 텍스트·이펙트·몬스터처럼 빈번히 생성/파괴되는 객체를 매번 `new/Destroy`하지 않고 미리 만들어 둔 풀에서 꺼내 쓰고 초기화해 반납(`Rent/Return`)함으로써 GC와 할당 비용을 없애는 필수 패턴.
* **메모리 누수 (Memory Leak):** 더 이상 필요 없는 객체나 이벤트 구독(`+=`), `Texture2D`, `NativeArray` 참조를 해제(`-=`, `Dispose`)하지 않아 RAM/VRAM 사용량이 계속 증가하다 결국 강제 종료(OOM)로 이어지는 결함.
* **잡 시스템 (Job System) & SIMD (Burst Compiler):** 메인 스레드 하나에 몰린 대량 계산(물리·부대 이동·메시 변형)을 여러 워커 코어에 안전하게 분산(`Job System`)하고, CPU 벡터 레지스터로 여러 데이터를 한 번의 명령으로 동시 연산(`SIMD`)하는 고속 병렬 기법.
* **경합 상태 (Race Condition) & 교착 상태 (Deadlock):** 여러 스레드가 동기화 없이 같은 데이터를 수정해 값이 꼬이는 문제(`Race Condition`)와, 서로 상대가 쥔 락(Mutex)이 풀리기를 영원히 기다리며 멈춰 버리는 문제(`Deadlock`).
* **실무 핵심 디자인 패턴 요약:**
  * **FSM / HFSM (State Machine):** 캐릭터의 `Idle/Move/Attack/Dead` 상태를 클래스로 분리해 조건문 난립 제거.
  * **Observer / Event Bus / Event Channel:** UI·사운드·업적 시스템이 플레이어 로직을 직접 참조하지 않고 이벤트 발행/구독으로 느슨하게 연결.
  * **Command:** 입력·스킬 요청을 객체로 감싸 **Undo/Redo, 입력 리매핑, 리플레이 재생** 구현.
  * **Service Locator / DI (Dependency Injection):** 전역 싱글톤(`Instance`) 남용 대신 인터페이스 기반 의존성 주입으로 테스트 가능성 확보.
  * **Dirty Flag / Flyweight:** 값이 실제로 바뀔 때만 비싼 재계산을 수행(`Dirty Flag`)하거나, 몬스터 1만 마리가 공유하는 변하지 않는 스펙 데이터(`Flyweight`, 예: ScriptableObject)를 한 개만 참조.

---

## 3. 게임 수학 · 물리 · 충돌 감지

* **벡터 내적 (Dot Product) vs 외적 (Cross Product):**
  * **Dot (`A · B`):** 두 단위 벡터의 각도 일치도(`-1 ~ +1`). **적 시야각(FOV) 판별, 정면/후면 피격 판정, 경사로 각도 계산**에 사용.
  * **Cross (`A × B`):** 두 벡터에 수직인 법선 벡터 산출. **좌/우 방향 판별, 회전축 계산, 폴리곤 면 노멀 계산**에 사용.
* **오일러 각 (Euler Angles) vs 쿼터니언 (Quaternion):**
  * **Euler (`x, y, z` 도):** 사람이 직관적으로 읽고 편집하기 쉽지만 특정 각도(90°)에서 두 회전축이 겹쳐 자유도를 잃는 **짐벌 락 (Gimbal Lock)**이 발생한다.
  * **Quaternion (`x, y, z, w` 사원수):** 4차원 복소수 확장으로 **Gimbal Lock이 없고** 두 회전 사이 최단 경로 보간(`Slerp`)이 매끄러워 엔진 내부 회전 연산 표준으로 쓴다.
* **선형 보간 (Lerp) vs 구면 선형 보간 (Slerp) vs SmoothDamp:** 직선 비율 보간(`Lerp`, 위치/색상) vs 각속도가 일정한 구면 회전 보간(`Slerp`) vs 목표를 향해 스프링처럼 부드럽게 감속 수렴하는 추종 함수(`SmoothDamp`, 카메라 추적).
* **브로드 페이즈 (Broad Phase) vs 내로우 페이즈 (Narrow Phase):** 수천 개 물체의 충돌을 다 검사하지 않고, 1단계로 거친 경계 상자/공간 분할로 충돌 후보 쌍만 빠르게 추린 뒤(`Broad Phase`), 2단계로 정밀한 다각형/캡슐 교차 검사(`Narrow Phase`)를 수행하는 2단 충돌 파이프라인.
* **공간 분할 (Spatial Partitioning):** `Quadtree`(2D), `Octree`(3D), `BVH`(Bounding Volume Hierarchy), `Spatial Hash Grid`(균일 격자 해시)로 주변 탐색과 충돌 검사 비용을 $O(N^2)$에서 $O(N \log N)$ 또는 $O(1)$ 수준으로 낮추는 자료구조.
* **AABB / OBB / Convex Mesh:**
  * **AABB (Axis-Aligned Bounding Box):** 월드 축에 정렬된 가장 빠른 충돌 박스.
  * **OBB (Oriented Bounding Box):** 회전을 반영하는 상자.
  * **Convex Mesh Collider:** 오목한 구멍 없이 볼록 껍질로 감싼 메시 콜라이더(동적 `Rigidbody`끼리 충돌하려면 반드시 `Convex` 활성화 필요).
* **터널링 (Tunneling) & 연속 충돌 감지 (CCD, Continuous Collision Detection):** 총알처럼 매우 빠른 물체가 한 프레임에 벽 두께를 건너뛰어 충돌 없이 통과해 버리는 현상이 `Tunneling`이다. 이전 프레임 위치와 현재 프레임 위치 사이 궤적을 훑어 교차를 잡는 기법이 `CCD`(또는 `Raycast` 기반 투사체)다.
* **레이캐스트 (Raycast) / 스피어캐스트 (SphereCast):** 한 점에서 광선을 쏴 처음 부딪히는 콜라이더와 충돌 지점을 찾는 기법(총탄 판정, 지면 체크, 시선 검사).
* **마찰 (Friction) & 반발 계수 (Restitution / Bounciness):** 접촉면의 미끄럼 저항과 튕겨 나가는 탄성 계수.
* **슬립 임계치 (Sleep Threshold):** 속도가 거의 0에 수렴해 정지한 강체(`Rigidbody`)의 물리 연산을 일시 중지시켜 CPU를 아끼는 물리 엔진 최적화 상태.

---

## 4. 게임 AI (의사결정 · 길찾기 · 조향)

| AI 기법 | 동작 구조 | 장단점 및 주 사용처 |
| :--- | :--- | :--- |
| **FSM (유한 상태 기계)** | 정해진 상태 노드와 전이 조건(`Idle ↔ Chase ↔ Attack`) | 직관적이고 디버깅이 쉬우나 상태가 많아지면 전이선(스파게티)이 폭증 |
| **HFSM (계층적 FSM)** | 상위 상태 안에 하위 상태를 중첩해 공통 전이(피격·사망) 재사용 | 중규모 액션 몬스터·보스 AI에 실용적 |
| **BT (행동 트리, Behavior Tree)** | `Selector`(OR), `Sequence`(AND), `Decorator`(조건), `Blackboard`(공유 메모리) 트리 구조 | 모듈 재사용성과 확장성이 뛰어나 AAA 액션·FPS 적 AI 표준으로 널리 사용 |
| **Utility AI (효용 기반 AI)** | 현재 상황별 후보 행동 점수(0~1)를 계산해 가장 높은 행동 선택 | 심즈·전략·생존 게임처럼 변수가 많은 자연스러운 자율 행동에 적합 |
| **GOAP (목표 지향 행동 계획)** | 목표(Goal)와 사전조건/결과를 가진 행동(Action)들을 플래닝 그래프 탐색으로 자동 조합 | 창발적 전술 행동(문 열기 → 엄폐 → 수류탄) 구현에 강점 |

* **내비메시 (NavMesh, Navigation Mesh):** 3D/2D 맵에서 캐릭터가 걸어 다닐 수 있는 지형 영역만 볼록 다각형 그래프 데이터로 미리 변환(베이크)해 둔 길찾기 지도.
* **오프메시 링크 (Off-Mesh Link / NavMeshLink):** 사다리, 절벽 점프, 순간이동 포탈처럼 끊어진 NavMesh 섬 사이를 AI가 건너갈 수 있게 연결하는 다리 데이터.
* **길찾기 알고리즘 (`Dijkstra` vs `A*` vs `JPS`):**
  * **A* (`f = g + h`):** 출발점 실제 비용(`g`)과 목적지 추정 휴리스틱(`h`)을 합쳐 가장 유망한 경로만 탐색하는 게임 길찾기 표준.
  * **JPS (Jump Point Search):** 장애물 없는 균일 격자 타일맵에서 불필요한 대칭 노드 탐색을 건너뛰어 `A*`보다 수~수십 배 빠른 길찾기 최적화 기법.
* **조향 행동 (Steering Behaviors):** 경로를 따라 이동할 때 단순 꺾임 대신 자연스러운 가속·회피 곡선을 만드는 벡터 조향 기법 (`Seek`, `Flee`, `Arrive`, `Obstacle Avoidance`, 떼 지어 이동하는 `Flocking / Boids`).
* **인지 시스템 (Perception System) & 시선 검사 (LoS, Line of Sight):** 시야각(FOV) + 거리 + 장애물 Raycast(`LoS`)와 청각 반경을 결합해 AI가 플레이어를 자연스럽게 인지·추적·포기하게 만드는 감각 모듈.

---

## 💡 직군 간 협업 핵심 포인트

1. Unity 프로젝트에서 **`.meta` 파일이나 에셋 참조**를 다룰 때는 반드시 파일 이동·이름 변경을 Unity 에디터(또는 `.meta` 동반 이동)로 수행해야 씬/프리팹 연결 유실을 막을 수 있다.
2. 물리 기반 투사체나 고속 이동 캐릭터를 기획할 때는 처음부터 **`FixedUpdate` 주기, `CCD`, `Raycast` 기반 판정** 중 무엇을 쓸지 정해야 테스트 단계에서 "벽 뚫림(`Tunneling`)" 재작업을 피한다.

---

## 🔗 관련 문서

* [← 05. 게임 사운드 · 오디오 디자인 · 미들웨어 용어](./05_Game_Audio_And_Sound_Design.md)
* [07. 클라이언트 최적화 · 그래픽스 · 게임 네트워크 용어 →](./07_Client_Rendering_Optimization_And_Network.md)
* [개념 정리: 자료구조](../../concepts/data-structures.md) · [알고리즘](../../concepts/algorithms.md) · [디자인 패턴](../../concepts/design-patterns.md) · [멀티스레드 & 동기화](../../concepts/multithreading-and-synchronization.md)
