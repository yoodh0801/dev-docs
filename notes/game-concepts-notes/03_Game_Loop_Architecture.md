[← 이전: 02. 엔진 만들기](./02_Building_Engines.md) | [라이브러리 홈](./README.md) | [다음: 04. 게임 수학 →](./04_Game_Math.md)

---

# 03. 게임 루프 & 아키텍처 (`Game Loop & Architecture`) — 11개 개념

> **분야 설명:** 게임이 매 프레임 살아 움직이게 만드는 뼈대와 코드 구조

---

## 1. 루프와 시간 (`Loop & Time`)

### 1. 게임 루프 (`Game Loop`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있어요
- **배우는 것:** 입력 · 갱신 · 렌더, 프레임, V-Sync 페이싱, C# 루프 코드

#### 문제와 핵심 아이디어
- **이벤트 구동의 한계:** 메모장 같은 일반 앱은 입력이 올 때까지 잠들어 있다가 이벤트가 오면 반응한다. 반면 게임은 플레이어가 가만히 있어도 적이 움직이고 비가 내리며 시간이 흘러야 하므로 스스로 계속 도는 반복문(Game Loop)이 필요하다.
- **한 프레임 = 입력 → 갱신 → 렌더:**
  - **입력 (`Input`):** 키보드·패드 상태를 읽어 이번 프레임에 쓸 값으로 확정(프레임 도중 입력이 변하지 않도록 스냅샷).
  - **갱신 (`Update`):** 입력과 규칙대로 위치·체력·AI·충돌 같은 게임 상태를 진행.
  - **렌더 (`Render`):** 바뀐 상태를 읽어 화면에 그리기만 함(**절대 게임 상태를 변경하지 않는다**).
  - 60fps 기준 한 바퀴 예산은 약 `16.67ms`.
- **페이싱 (Pacing):** 제한 없는 `while (true)`(busy loop)는 CPU를 100% 소모하며 모니터 주사율(60Hz)을 초과하는 버려지는 프레임을 만든다. `Present()` 시 V-Sync 대기나 프레임 제한으로 주사율에 맞춘다. (단, 단순 모델에서 60Hz V-Sync 시 작업이 20ms 걸려 16.67ms 예산을 넘기면 30fps로 계단식 하락한다.)

#### 엔진 속 게임 루프 (할리우드 원칙)
| 엔진 | 매 프레임 (가변 `dt`) | 고정 간격 (물리) | 프레임 끝 쪽 |
| :--- | :--- | :--- | :--- |
| **Unity** | `Update()` · `Time.deltaTime` | `FixedUpdate()` (기본 `0.02`초) | `LateUpdate()` → 렌더링 |
| **Unreal** | `Tick(float DeltaSeconds)` | 물리 서브스테핑 · 비동기 물리 틱 | `TG_PostUpdateWork` |
| **Godot (C#)** | `_Process(double delta)` | `_PhysicsProcess(double delta)` (기본 `60Hz`) | 렌더링 서버가 그리기 |

#### 대표 코드
```csharp
// 직접 짠 게임 루프: while + Stopwatch
var keys = new HashSet<Key>();      // 이벤트가 채우는 '원본' 입력
window.KeyDown += key => keys.Add(key);
window.KeyUp += key => keys.Remove(key);

var clock = Stopwatch.StartNew();
double last = clock.Elapsed.TotalSeconds;
while (window.IsOpen)
{
    window.PollEvents();            // OS 메시지 → 위 이벤트 실행
    double now = clock.Elapsed.TotalSeconds;
    float dt = (float)Math.Min(now - last, 0.1); // 경과 시간(초)
    last = now;

    var cmd = ReadInput(keys);      // 입력: 이번 프레임 값 확정
    Update(world, cmd, dt);         // 갱신: 세계를 dt만큼 진행
    Render(world);                  // 렌더: 상태를 읽어 그리기만

    window.Present();               // 화면에 내보내기 (V-Sync 대기)
}
```

```csharp
// Unity 예시 — 루프는 엔진 몫, 개발자는 Update만 채운다
class Mover : MonoBehaviour
{
    void Update()   // 엔진이 매 프레임 호출
    {
        float x = Input.GetAxis("Horizontal"); // 입력
        float dx = x * 5f * Time.deltaTime;
        transform.Translate(dx, 0f, 0f);       // 갱신
    }   // 렌더링은 엔진이 이어서 처리
}
```

#### 흔한 함정 (주의)
- **프레임마다 고정량 이동:** `x += 4`처럼 쓰면 60fps에 맞춘 속도가 144Hz 모니터에서 2.4배 빨라진다. 속도에 `dt`를 곱해야 한다.
- **루프를 막는 작업:** 동기 파일 로딩, `Thread.Sleep`, 무거운 계산이 루프를 점유하면 끝날 때까지 입력과 화면이 모두 멈춘다.
- **렌더에서 상태 변경:** 그리기 함수가 게임 상태를 변경하면 프레임을 건너뛰거나 화면을 끌 때 게임 결과가 달라진다.

#### 정리 및 한 줄 요약
- **정리:** 게임 루프는 입력 확정 → 상태 갱신 → 읽기 전용 렌더 → 페이싱 대기를 반복하며, 상용 엔진에서는 `Update`/`Tick`/`_Process` 콜백으로 루프에 끼워 넣는다.
- **한 줄 요약:** “읽고, 바꾸고, 그린다 — 그리고 다시.”

---

### 2. 델타 타임 (`Delta Time`)
- **난이도:** 입문 | **선수 개념:** 게임 루프
- **배우는 것:** 초당 단위, 타이머와 쿨다운, 프레임 독립 감쇠, `dt` 상한, 타임 스케일, `float` 누적 오차

#### 핵심 원리와 공식
- **“프레임당”이 아니라 “초당”으로 계산:**
  - 단위 검산: $\text{거리(px)} = \text{속도(px/s)} \times dt\text{(s)}$, $\text{속도(px/s)} += \text{가속도(px/s}^2\text{)} \times dt\text{(s)}$.
  - `dt`를 곱하면 프레임 간격이 흔들려도 계단 모서리가 항상 이상적 직선 $x = v \cdot t$ 위에 놓인다.
- **타이머와 쿨다운 — 넘친 시간 보존:**
  - `timer = 0;`으로 버리면 24fps(`dt ≈ 0.0417초`)에서 `0.1초` 간격 발사가 매 3프레임(`0.125초`)마다 나가 초당 8발로 줄어든다.
  - `while (_timer >= Interval) { _timer -= Interval; Fire(age: _timer); }`처럼 초과분을 남겨야 평균 발사율이 정확히 초당 10발이 된다.
- **프레임 독립 감쇠와 보간:**
  - `Lerp(a, b, 0.1f)`는 “매 프레임 남은 거리의 10%”라 30fps에서는 1초 뒤 $0.9^{30} \approx 4\%$, 144fps에서는 $0.9^{144} \approx 0.00003\%$만 남는다.
  - 해결 공식:
    $$a = \text{lerp}\left(a, b, 1 - e^{-k \cdot dt}\right), \quad k = -\ln(1 - f) \times 60$$
  - 곱셈 감쇠 `v *= 0.98f` 역시 `v *= MathF.Pow(0.98f, dt * 60f)`로 고쳐야 프레임 독립이 된다.
- **`dt` 상한(`MaxDt`)과 타임 스케일:**
  - 로딩·GC·중단점 등으로 `0.5초` 스파이크가 올 때 그대로 곱하면 벽을 뚫고 물리가 폭발한다. `MathF.Min(rawDt, MaxDt)`(예: `0.1f`)로 잘라 폭주를 막는다(대가: 그 순간 실제보다 느려짐).
  - `dt = rawDt * timeScale`: `timeScale = 0.25f`(슬로 모션), `0f`(일시정지). 단, **UI·HUD 연출·히트 스톱 복귀 타이머는 `rawDt`(비스케일 시간)를 써야** 일시정지 중에도 메뉴가 동작한다(Unity `Time.unscaledDeltaTime`).
- **장시간 `float` 누적 오차:** `float32`는 유효 숫자 약 7자리라서 약 `19시간` 이상 누적하면 `time += dt`에서 `dt`가 반올림되어 시계가 틀어진다. 누적 시간은 `double`(Unity `Time.timeAsDouble`)이나 정수 틱(`TimeSpan`)으로 관리하고, 셰이더에 넘길 주기적 시간은 주기로 나눈 나머지로 작게 유지한다.

#### 대표 코드
```csharp
// dt를 재고, 다듬고, 나눠 준다
const float MaxDt = 0.1f;   // 이보다 긴 프레임은 잘라 낸다
float timeScale = 1f;       // 0 = 일시정지, 0.25 = 슬로 모션
var clock = Stopwatch.StartNew();
double last = 0;

while (running)
{
    double now = clock.Elapsed.TotalSeconds;
    float rawDt = MathF.Min((float)(now - last), MaxDt); // 초
    last = now;
    float dt = rawDt * timeScale;              // 게임 세계의 시간

    player.Velocity += input * Accel * dt;     // px/s² × s = px/s
    player.Position += player.Velocity * dt;   // px/s × s = px
    turret.Angle += TurnSpeed * dt;            // rad/s × s = rad
    cooldown = MathF.Max(0f, cooldown - dt);   // 초 단위 타이머
    camera.X += (player.Position.X - camera.X)
              * (1f - MathF.Exp(-Follow * dt)); // 프레임 독립 추적

    ui.Update(rawDt);                          // UI는 비스케일 시간
    Render();
}
```

#### 흔한 함정 (주의)
- **순간 변화나 마우스 델타에 `dt` 곱하기:** 점프 초기 속도(`vy = JumpSpeed`), 넉백 임펄스, 피해 `-10`이나 이미 지난 프레임 이동 거리인 **마우스 델타**에 `dt`를 곱하면 fps가 높을수록 약해진다. 반대로 아날로그 스틱 기울기(속도)에는 `dt`를 곱한다.
- **`dt`로 나누기:** 일시정지(`timeScale = 0`) 등으로 `dt == 0`일 때 `dx / dt`는 `Infinity`/`NaN`을 만든다.
- **프레임 수로 시간 재기 (`++frames >= 60`):** 60fps에서만 1초다.
- **시스템마다 시계 다시 읽기:** 프레임 시작에 한 번만 재서 모든 시스템에 같은 `dt`를 넘겨야 한다.

#### 정리 및 한 줄 요약
- **정리:** 초당 단위, `timer -= Interval`, $1 - e^{-k \cdot dt}$ 감쇠, `MaxDt` 클램핑, 스케일/비스케일 시간 분리, `double`/정수 틱 누적으로 프레임 레이트와 무관한 시간 처리를 구현한다.
- **한 줄 요약:** “프레임이 아니라 시간을 센다 — 초당으로 정하고 `dt`를 곱한다.”

---

### 3. 고정 타임스텝 (`Fixed Timestep`)
- **난이도:** 중급 | **선수 개념:** 게임 루프, 델타 타임
- **배우는 것:** 누적기(Accumulator), 재현성, 죽음의 나선(Spiral of Death), 렌더 보간(Render Interpolation)

#### 핵심 원리와 “Fix Your Timestep” 구조
- **가변 `dt`의 한계:** `v += g * dt; y += v * dt`는 속도는 맞춰도 오일러 적분 오차가 `dt` 크기마다 달라져 프레임 레이트에 따라 점프 높이가 달라진다(예: 20fps와 60fps에서 `1.90m` 턱을 넘는지 여부가 갈림).
- **누적기 (Accumulator) 패턴:**
  - 렌더러가 실제 경과 시간 `frameTime`을 생산해 `accumulator`에 더하고, 시뮬레이션은 `while (accumulator >= Dt)` 동안 항상 일정한 `Dt`(예: `1/60초`)만큼 소비한다. 한 프레임에 물리 스텝이 0번 실행될 수도, 여러 번 실행될 수도 있다.
- **죽음의 나선 (Spiral of Death):**
  - `update` 1회 비용이 `Dt`보다 오래 걸리면(또는 100ms 렉이 걸리면), 밀린 시간을 따라잡으려고 여러 번 `update`를 도느라 다음 프레임 시간이 더 길어져 끝없이 밀린다.
  - 방지책: `frameTime = Math.Min(frameTime, 0.25)`처럼 한 프레임에 소비할 최대 시간(또는 최대 스텝 수)에 상한을 둔다. 그 결과 게임이 멈추는 대신 슬로 모션이 된다.
- **렌더 보간 (Render Interpolation):**
  - 물리는 30Hz, 화면은 144Hz일 때 보간 없이 그리면 물체가 몇 프레임 제자리에 머물다 툭 튀어 끊겨 보인다.
  - 직전 상태 `previous`와 최신 상태 `current`를 보관해 두고, 남은 시간 비율 $\alpha = \text{accumulator} / Dt$ ($0 \le \alpha < 1$)로 `State.Lerp(previous, current, alpha)`를 그린다.
  - 대가: 보간된 화면은 최신 물리 상태보다 최대 `Dt`만큼 과거다(외삽은 지연은 없지만 벽 충돌 예측이 틀리면 튄다).

#### 엔진 속 고정 타임스텝
| 엔진 | 고정 갱신 함수 | 기본 간격 | 한 프레임 상한 | 렌더 보간 |
| :--- | :--- | :--- | :--- | :--- |
| **Unity** | `FixedUpdate()` | `Time.fixedDeltaTime = 0.02`초 (`50Hz`) | `Maximum Allowed Timestep 0.333`초 | `Rigidbody`의 `Interpolate` / `Extrapolate` |
| **Godot (C#)** | `_PhysicsProcess(double delta)` | 초당 `60`틱 | `Max Physics Steps per Frame = 8` | `Physics Interpolation` 설정 |
| **Unreal** | 물리 서브스테핑 · 비동기 물리 틱 | 프로젝트 설정 | `Max Substeps` | 모드에 따라 다름 |

#### 대표 코드
```csharp
// “Fix Your Timestep” 루프
const float Dt = 1f / 60f;             // 고정 시뮬레이션 간격(초)
double accumulator = 0;
State previous = State.Initial, current = previous;
var clock = Stopwatch.StartNew();
double last = clock.Elapsed.TotalSeconds;

while (running)
{
    double now = clock.Elapsed.TotalSeconds;
    double frameTime = now - last;      // 실제로 흐른 시간
    last = now;
    frameTime = Math.Min(frameTime, 0.25); // 죽음의 나선 방지

    accumulator += frameTime;           // 렌더러가 시간을 생산
    while (accumulator >= Dt)           // 시뮬레이션이 Dt씩 소비
    {
        previous = current;
        current = Integrate(current, Dt); // 항상 같은 Dt
        accumulator -= Dt;
    }

    float alpha = (float)(accumulator / Dt); // 0 ≤ alpha < 1
    Render(State.Lerp(previous, current, alpha));
}
```

#### 흔한 함정 (주의)
- **고정 갱신에서 “눌린 순간”(`GetKeyDown`) 읽기:** 한 프레임에 0번 실행되면 입력을 놓치고, 2번 실행되면 중복 처리된다. 입력은 매 프레임 읽어 버퍼에 담고 고정 갱신에서 소비한다.
- **보간 없이 따라가는 카메라:** 대상이 고정 틱으로 움직이는데 카메라가 매 프레임 갱신되면 대상이 미세하게 떨린다. 보간된 위치를 따라가게 한다.
- **고정 `dt`만으로 완전한 결정론 기대:** 부동소수점 연산 순서, 컴파일러/CPU 차이까지 통제해야 리플레이·락스텝이 어긋나지 않는다.

#### 정리 및 한 줄 요약
- **정리:** 누적기로 고정 간격 `Dt`를 유지하고, `frameTime` 상한으로 죽음의 나선을 막으며, $\alpha = \text{accumulator} / Dt$ 보간으로 매끄러운 화면을 그린다.
- **한 줄 요약:** “화면은 기기 속도로, 세계는 언제나 같은 박자로.”

---

## 2. 구조 패턴 (`Architecture Patterns`)

### 4. 컴포넌트 패턴 (`Component Pattern`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있어요
- **배우는 것:** 상속의 한계, 조합, 컴포넌트 통신, 갱신 순서, 프리팹

#### 문제와 핵심 아이디어: “is-a”에서 “has-a”로
- **상속 트리의 붕괴:** “날아다니면서 총을 쏘는 부서지는 문”처럼 기능이 분류 기준을 가로지르면, 복사-붙여넣기(사본 증가)·다중 상속(모호한 멤버)·기반 클래스로 올리기(안 쓰는 기능을 가진 거대 클래스) 중 하나로 무너진다.
- **조합 (Composition):** `Entity`는 이름표와 부품 목록만 가진 그릇이고, `Sprite`, `Collider`, `Health`, `Mover`, `Flyer`, `Shooter` 같은 `Component` 부품을 붙여 새 종류의 오브젝트를 조립한다.
- **컴포넌트 통신 세 가지 방식:**
  1. **직접 참조 (Start에서 `GetComponent` 캐싱):** 빠르지만 상대 컴포넌트 타입에 직접 의존하며 없으면 `NullReferenceException` 위험.
  2. **매번 찾기 (`Owner.GetComponent<T>()?.`):** 느슨하지만 호출마다 목록을 순회한다.
  3. **메시지/인터페이스 (`Owner.Send<IDamageListener>(...)`):** 누가 받는지 모르고 알림을 보내 결합도를 낮춘다(단, 인터페이스로 보내야 컴파일러가 오타를 잡는다).
- **갱신 순서 의존성:** 플레이어 `Mover`보다 카메라 `CameraFollow`가 먼저 돌면 한 프레임 전 위치를 따라가 화면 가운데서 어긋난다. 붙인 순서에 기대지 말고 명시적 실행 순서(Unity `LateUpdate`/Script Execution Order, Godot `process_priority`, Unreal 틱 그룹)를 지정한다.
- **데이터 주도 프리팹 (Prefab):** “부품 목록 + 초기값”을 JSON 등으로 적어 두고 팩토리(레지스트리 `Dictionary<string, Func<JsonElement, Component>>`)가 읽어 조립하면 코드 없이 새 적을 정의할 수 있다.

#### 엔진 속 컴포넌트 비교
| 구분 | Unity | Unreal Engine | Godot |
| :--- | :--- | :--- | :--- |
| **그릇** | `GameObject` | `AActor` | `Node` (씬 트리의 한 칸) |
| **부품** | `Component`, `MonoBehaviour` | `UActorComponent` / `USceneComponent` | 기능별 자식 노드 (`Sprite2D` 등) |
| **위치** | `Transform` (항상 존재) | `RootComponent` 트랜스폼 | `Node2D`/`Node3D` 자신의 트랜스폼 |
| **찾기** | `GetComponent<T>()` | `FindComponentByClass<T>()` | `get_node()`, `$자식` |
| **통신** | C# 이벤트, `UnityEvent`, `SendMessage` | 델리게이트, 인터페이스 | 시그널(`signal`) |
| **템플릿** | 프리팹, Prefab Variant | 블루프린트 클래스 | 씬(`.tscn`) 인스턴스 |

#### 대표 코드
```csharp
// Entity와 Component 기본 골격
public abstract class Component
{
    public Entity Owner { get; internal set; } = null!;
    public virtual void Start() { }           // 붙은 뒤 한 번
    public virtual void Update(float dt) { }  // 매 프레임
}

public sealed class Entity
{
    readonly List<Component> _parts = new();

    public void Add(Component part)
    {
        part.Owner = this;       // 부품이 주인을 안다
        _parts.Add(part);
        part.Start();
    }
    public T? GetComponent<T>() where T : Component
        => _parts.OfType<T>().FirstOrDefault(); // 앞에서부터 훑기
    public void Update(float dt)
    {
        foreach (var part in _parts) part.Update(dt);
    }
}

sealed class Mover(float speed) : Component
{
    Transform _tf = null!;      // 한 번 찾아 둠
    public override void Start() => _tf = Owner.GetComponent<Transform>()!;
    public override void Update(float dt) => _tf.X += speed * dt;
}
```

```csharp
// 데이터로 정의하는 프리팹 조립
static Entity Spawn(JsonElement def)   // System.Text.Json
{
    var e = new Entity();
    foreach (var c in def.GetProperty("components").EnumerateObject())
        e.Add(Registry[c.Name](c.Value));   // 이름 → 부품
    return e;
}
```

#### 흔한 함정 (주의)
- **만능 컴포넌트:** `PlayerController` 하나에 이동·사격·UI·사운드를 다 넣는 것은 상속 덩어리를 컴포넌트라고 부르는 것뿐이다.
- **매 프레임 `GetComponent` 호출:** `Start`에서 한 번 찾아 필드에 캐싱한다.
- **숨은 의존성 & 지나친 쪼개기:** 필수 부품 의존성은 `[RequireComponent]` 등으로 명시하고, “따로 켜고 끌 일이 있는가”를 기준으로 분할한다.
- **규모의 한계:** 객체가 수만 개로 늘어나면 포인터 흩어짐으로 캐시 효율이 떨어진다(→ ECS 전환 고려).

#### 정리 및 한 줄 요약
- **정리:** 기능 조각을 `Component`로 분리해 `Entity`에 조합하고, 명시적 실행 순서와 데이터 기반 프리팹으로 확장한다.
- **한 줄 요약:** “무엇인지 묻지 말고, 무엇을 가졌는지 물어라.”

---

### 5. 이벤트 시스템 (`Event System (Observer)`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있어요
- **배우는 것:** 결합도, 발행 · 구독, 페이로드, 즉시 전달 vs 큐, 구독 해제

#### 핵심 개념과 아키텍처
- **직접 호출의 거미줄:** `Player.Die()` 안에서 UI·오디오·업적·저장을 직접 부르면 `Player`가 모든 외부 시스템을 알아야 해 결합도(coupling)가 높아진다.
- **발행-구독(Publish-Subscribe) & 이벤트 버스:**
  - **발행자(Publisher):** 듣는 쪽을 모른 채 `bus.Publish(new PlayerDied(...))`로 사실만 알린다.
  - **구독자(Subscriber):** `bus.Subscribe<PlayerDied>(handler)`로 관심 있는 이벤트 타입만 등록한다.
  - **페이로드(Payload):** 이벤트에 실어 보내는 스냅숏 데이터(`record struct` 등). 구독자가 필요한 값(`Pos`, `Cause`, `Score`)을 담아야 다시 발행자 객체를 찾아가는 결합이 생기지 않는다(객체 통째보다 값·ID가 안전).
- **즉시 전달 vs 이벤트 큐:**
  - **즉시 전달 (Immediate Dispatch):** `Publish` 안에서 핸들러를 바로 실행한다. 단순하지만 핸들러가 다시 `Publish`하는 **재진입(Reentrancy)**이나 순회 중 구독 해제 시 원소를 건너뛰는 문제가 생긴다(`list.ToArray()` 복사본 순회로 순회 중 수정 방어 가능, 대가는 배열 할당).
  - **이벤트 큐 (Event Queue):** `Publish`는 큐에 넣기만 하고, 루프의 정해진 시점에 FIFO 순서로 한꺼번에 비운다. 일관된 세계 상태에서 처리할 수 있지만 반응이 지연되므로 낡은 페이로드(이미 파괴된 객체) 확인과 프레임당 처리 상한이 필요하다.

#### 엔진 속 이벤트 비교
| 환경 | 선언 | 구독 | 발행 | 해제 |
| :--- | :--- | :--- | :--- | :--- |
| **C# (Unity 스크립트)** | `event Action<DeathInfo> Died;` | `player.Died += OnDied;` | `Died?.Invoke(info);` | `-=` (`OnDisable`) |
| **Unity `UnityEvent`** | `public UnityEvent onDied;` | 인스펙터 · `AddListener` | `onDied.Invoke();` | `RemoveListener` |
| **Godot 시그널** | `signal died(cause)` | `player.died.connect(...)` | `died.emit(cause)` | `disconnect` |
| **Unreal** | 멀티캐스트 델리게이트 | `OnDied.AddDynamic(...)` | `OnDied.Broadcast(...)` | `RemoveDynamic` |

#### 대표 코드
```csharp
public sealed class EventBus
{
    readonly Dictionary<Type, List<Delegate>> _handlers = new();

    public Action Subscribe<T>(Action<T> handler)
    {
        if (!_handlers.TryGetValue(typeof(T), out var list))
            _handlers[typeof(T)] = list = new List<Delegate>();
        list.Add(handler);
        return () => Unsubscribe(handler);  // 해제 함수를 돌려준다
    }

    public void Unsubscribe<T>(Action<T> handler) =>
        _handlers.GetValueOrDefault(typeof(T))?.Remove(handler);

    public void Publish<T>(T evt)
    {
        if (!_handlers.TryGetValue(typeof(T), out var list)) return;
        foreach (var h in list.ToArray())   // 복사본을 순회
            ((Action<T>)h)(evt);
    }
}

public record struct PlayerDied(Vector2 Pos, string Cause, int Score);
```

#### 흔한 함정 (주의)
- **구독 해제 누락 (Dangling Listener & 메모리 누수):** 버스가 구독자를 참조로 붙잡고 있으므로 파괴·비활성화 시 해제(`stop()` / `-=`)하지 않으면 좀비 핸들러가 계속 불리고 GC가 수거하지 못한다.
- **추적성 저하 (트레이드오프):** 발행 코드만 보고는 누가 듣는지 바로 알 수 없으므로 이벤트 추적 로그 도구를 함께 두어야 한다.
- **잘못된 사용처:** 답이 필요한 질의(“이 문 열 수 있어?”), 매 프레임 대량 위치 동기화, 엄격한 실행 순서가 중요한 로직 사슬에는 직접 호출이 더 명확하다.

#### 정리 및 한 줄 요약
- **정리:** 이벤트 버스로 발행자와 구독자를 분리하고, 복사본 순회나 큐로 재진입을 방어하며, 구독과 해제는 반드시 짝으로 관리한다.
- **한 줄 요약:** “누가 듣는지 모른 채 알리고, 필요한 쪽이 알아서 듣는다.”

---

### 6. 커맨드 패턴 (`Command Pattern`)
- **난이도:** 중급 | **선수 개념:** 없음 — 게임 루프를 알면 더 쉬워요
- **배우는 것:** 키 → 커맨드 표, `Execute` · `Undo`, 다시 하기 가지, 결정론적 리플레이, AI · 네트워크 공용

#### 핵심 아이디어와 활용
- **행동을 객체로 캡슐화:** `if (key == Key.Space) _hero.Jump()`처럼 키와 메서드 호출을 직접 묶으면 실행 즉시 사라져 키 재설정, 되돌리기, 리플레이, AI/네트워크 공용화가 불가능하다. 요청을 `Execute()`를 가진 `ICommand` 객체로 만든다.
- **키 → 커맨드 바인딩 표 (`Dictionary<Key, ICommand>`):** 입력 처리기는 표를 찾아 `cmd.Execute(actor)`만 호출하고, 키 설정 메뉴는 `Rebind`로 표의 칸만 옮긴다.
- **Undo / Redo 스택 두 개 (`IUndoableCommand`):**
  - 실행 시 덮어쓸 칸의 **이전 값(`_before`)을 저장**해 `_done` 스택에 쌓고, `_undone` 스택은 비운다(되돌린 뒤 새 작업을 하면 기존 미래 갈래는 버림).
  - `Undo()`는 저장된 이전 값을 역순으로 복원하고 `_undone`으로 옮기며, `Redo()`는 같은 커맨드를 다시 `Execute()`한다.
- **리플레이 & 공용 인터페이스:**
  - 시작 상태 + 틱 번호가 붙은 커맨드 목록만 기록하면(고정 타임스텝·결정론적 시뮬레이션 전제) 용량 적게 완벽한 리플레이/고스트/락스텝 네트워킹이 가능하다.
  - 대상(`Actor`)을 인자로 받으면 플레이어 입력·AI 판단·원격 네트워크 입력이 모두 같은 `MoveCommand`를 사용한다.

#### 설계 선택 비교
| 선택 | 잘 맞는 곳 | 대가 |
| :--- | :--- | :--- |
| **함수·클로저 커맨드 (`Action`)** | 실행만 하면 되는 키 바인딩 | 되돌리기·저장·네트워크 전송 불가 |
| **데이터 커맨드 `{ type, args }`** | 리플레이 파일, 네트워크 전송, 세이브 | `type`으로 실행 코드를 매핑해야 함 |
| **되돌리기: 역연산** | `Move(+3)` ↔ `Move(-3)`처럼 역이 분명할 때 | 삭제·난수처럼 역이 없는 연산엔 불가 |
| **되돌리기: 이전 값 저장 (메멘토)** | 칠하기·삭제·속성 변경 | 메모리 사용 — 기록 개수 상한 필요 |
| **매크로 (복합 커맨드)** | 드래그 한 번, 정렬하기 | 되돌릴 때 하위 커맨드를 역순으로 `Undo` |

#### 대표 코드
```csharp
// 키 바인딩 & Undo/Redo 커맨드
interface ICommand { void Execute(Actor actor); }

sealed class MoveCommand : ICommand
{
    readonly int _dx;
    public MoveCommand(int dx) => _dx = dx;
    public void Execute(Actor actor) => actor.Move(_dx);
}

sealed class PaintCommand : IUndoableCommand
{
    readonly Grid _grid;
    readonly Cell[] _cells;
    readonly Tile _tile;
    Tile[] _before = Array.Empty<Tile>();

    public PaintCommand(Grid grid, Cell[] cells, Tile tile)
        => (_grid, _cells, _tile) = (grid, cells, tile);

    public void Execute()
    {
        _before = _cells.Select(c => _grid[c]).ToArray(); // 덮어쓰기 전 이전 값 저장
        foreach (var c in _cells) _grid[c] = _tile;
    }

    public void Undo()
    {
        for (int i = _cells.Length - 1; i >= 0; i--)
            _grid[_cells[i]] = _before[i];
    }
}

sealed class UndoHistory
{
    readonly Stack<IUndoableCommand> _done = new();
    readonly Stack<IUndoableCommand> _undone = new();

    public void Run(IUndoableCommand cmd) { cmd.Execute(); _done.Push(cmd); _undone.Clear(); }
    public void Undo() { if (_done.TryPop(out var c)) { c.Undo(); _undone.Push(c); } }
    public void Redo() { if (_undone.TryPop(out var c)) { c.Execute(); _done.Push(c); } }
}
```

#### 흔한 함정 (주의)
- **부분만 되돌리는 `Undo`:** 위치는 돌렸는데 코인·점수·선택 상태를 빼먹는 실수. 커맨드가 변경한 모든 상태를 기록해야 한다.
- **죽은 객체 참조 보유:** 삭제 후 Redo 시 새 객체가 생성되므로 직접 참조 대신 **고유 ID**로 대상을 가리킨다.
- **비결정론적 리플레이:** 가변 `dt`, 미공유 난수 시드, 해시맵 순회 순서 때문에 커맨드 리플레이가 어긋난다.
- **무한히 커지는 Undo 기록:** 최근 $N$개 상한을 두거나 연속 작업을 합친다.

#### 정리 및 한 줄 요약
- **정리:** 요청을 객체로 캡슐화해 키 바인딩 표, 이전 값 저장 기반 Undo/Redo, 결정론적 리플레이, 플레이어/AI/네트워크 통합 인터페이스를 구현한다.
- **한 줄 요약:** “하고 싶은 일을 객체로 적어 두면, 저장하고 바꾸고 되돌리고 보낼 수 있다.”

---

### 7. 게임 상태와 씬 관리 (`Game State & Scene Management`)
- **난이도:** 입문 | **선수 개념:** 유한 상태 기계
- **배우는 것:** 상태 스택, 갱신 · 그리기 분리, 씬 전환 · 비동기 로딩, 데이터 수명, 일시정지 버그

#### 핵심 아이디어: 평면 FSM에서 상태 스택(State Stack)으로
- **평면 FSM의 한계:** 타이틀 → 플레이 → 일시정지 → 설정처럼 중첩 화면이 생길 때, `previous` 변수 하나로는 2단계 이상 돌아갈 곳을 잃고 일시정지로 `Exit`되면 레벨 상태가 초기화된다.
- **상태 스택 (`StateStack`):**
  - 새 화면은 `Push`로 위에 얹고(아래 상태는 `Exit` 대신 `Pause()`), 닫을 때 `Pop`으로 걷어 낸다(아래 상태 `Resume()`).
  - 오버레이 상태마다 세 가지를 결정한다: **아래를 그릴지(`DrawsBelow`)**, **아래를 갱신할지(`UpdatesBelow`)**, **입력을 가로챌지**.
  - `Update`는 위에서 아래로 내려가다 `!UpdatesBelow`면 멈추고, `Render`는 `DrawsBelow`를 따라 내려가 보이는 가장 아래 상태부터 위로 그린다.
- **씬 전환 & 데이터 수명:**
  - 동기 로딩은 전환 동안 화면을 멈추므로 전환 자체를 상태로 두고 `Exit` → 페이드/비동기 로딩(`LoadSceneAsync` 등) → `Enter`로 처리한다.
  - 데이터 수명 분리: **씬**(적 위치, 부순 상자 등) / **세션**(체력, 골드, 열쇠) / **디스크**(세이브, 음량 설정).

#### 엔진 속 상태와 씬
| 엔진 | 씬 전환 · 비동기 로딩 | 화면 겹치기 | 씬을 넘어 사는 데이터 | 일시정지 |
| :--- | :--- | :--- | :--- | :--- |
| **Unity** | `SceneManager.LoadSceneAsync` · `allowSceneActivation` | `LoadSceneMode.Additive` + Canvas 순서 | `DontDestroyOnLoad`, `ScriptableObject` | `Time.timeScale = 0` · UI는 `unscaledDeltaTime` |
| **Godot** | `change_scene_to_file` · `load_threaded_request` | 자식 노드 추가/제거, `CanvasLayer` | `Autoload` (싱글턴) | `get_tree().paused` + `process_mode` |
| **Unreal** | `OpenLevel` · 레벨 스트리밍 | `AddToViewport(ZOrder)` | `UGameInstance` | `SetGamePaused` |

#### 대표 코드
```csharp
sealed partial class StateStack
{
    readonly List<GameState> _s = new();   // 끝이 맨 위
    GameState? Top => _s.Count > 0 ? _s[^1] : null;

    public void Push(GameState state)
    {
        Top?.Pause();           // 아래로 내려가는 상태에 알림
        _s.Add(state);
        state.Enter();          // 자원 불러오기, 음악 시작
    }

    public void Pop()
    {
        GameState top = _s[^1];
        _s.RemoveAt(_s.Count - 1);
        top.Exit();             // 자원 정리
        Top?.Resume();          // 다시 맨 위가 된 상태
    }

    public void Update(float dt)    // 위 → 아래, 막히면 멈춤
    {
        for (int i = _s.Count - 1; i >= 0; i--)
        {
            _s[i].Update(dt);
            if (!_s[i].UpdatesBelow) break;
        }
    }

    public void Render(Renderer r)  // 보이는 가장 아래 → 위
    {
        int i = _s.Count - 1;
        while (i > 0 && _s[i].DrawsBelow) i--;
        for (; i < _s.Count; i++) _s[i].Render(r);
    }
}
```

#### 흔한 함정 (주의)
- **새는 입력:** 일시정지 메뉴가 떠 있는데 입력이 아래 플레이 상태로 전달되어 캐릭터가 움직임 → 맨 위 상태만 입력 수신.
- **같은 상태 중복 `Push`:** 같은 프레임에 키보드 `Esc`와 패드 `Start`가 동시에 들어와 일시정지가 두 번 쌓임.
- **멈추지 않는 타이머:** 일시정지 중에도 폭탄 타이머가 실제 시간(`unscaled`)으로 돌아 터져 버림.

#### 정리 및 한 줄 요약
- **정리:** 상태 스택으로 중첩 화면을 관리하고, 상태별 `UpdatesBelow`/`DrawsBelow`/입력 차단 규칙과 데이터 수명(씬·세션·디스크)을 구분한다.
- **한 줄 요약:** “화면은 쌓고, 맨 위만 듣고, 보이는 만큼 그린다.”

---

### 8. 장면 전환과 메모리 (`Scene Transitions & Memory`)
- **난이도:** 입문 | **선수 개념:** 게임 상태와 씬 관리, 이벤트 시스템
- **배우는 것:** 객체의 수명, 메모리 칸과 위치표(참조), 가비지 컬렉터, 게임 세션, 구독 해지, 메모리 누수

#### 메모리 기초와 참조 그래프
- **메모리 칸과 위치표(참조):** 변수는 객체 자체가 아니라 객체가 놓인 메모리 칸 번호(참조)를 담는다. `p2 = player`는 위치표만 복사하며 `int` 같은 값 타입은 값 자체가 복사된다.
- **가비지 컬렉터 (GC) 도달 가능성:** GC는 `static` 변수, 실행 중인 메서드의 지역 변수 같은 **루트(시작점)**에서 화살표를 따라가 **닿는 객체만 남기고** 닿을 길이 없는 쓰레기를 수거한다.

#### 장면을 나눌 때 생기는 두 가지 사고와 하나의 규칙
- **사고 ① 다음 스테이지에서 체력·스탯 초기화:**
  - `PlayScene` 안에서 `readonly Player _player = new();`로 만들면 플레이어의 수명이 장면에 묶여, `NextStage()`로 새 장면을 만들 때 기존 플레이어는 GC에 수거되고 `Hp 100`으로 초기화된다.
  - **해결:** 장면보다 오래 사는 `GameSession` 객체를 만들어 `Game`이 들고 있게 하고, 장면 생성자에는 `session.Player`의 **위치표(참조)만 건넨다.**
- **사고 ② 오갈수록 쌓이는 씬 메모리 누수:**
  - `PlayScene.Enter()`에서 `static` 이벤트(`GameEvents.CoinPicked += OnCoin`)에 구독하면, 루트(`static`) → 이벤트 명단 → `PlayScene` → 큰 지도(`500×500 char`, 약 `488KB`)로 이어지는 화살표 사슬이 생긴다.
  - `Exit()`에서 `-=`로 구독을 해지하지 않으면 떠난 장면이 치워지지 않아 매번 ~488KB씩 쌓이고, 좀비 장면의 `OnCoin`까지 중복 호출된다(코인 하나에 골드 +30).
- **화살표 방향 규칙:**
  - **안전:** 짧게 사는 쪽(장면) → 오래 사는 쪽(세션). 장면이 내려가면 화살표도 같이 사라진다.
  - **거둔다:** 오래 사는 쪽(`static` 명단 등) → 짧게 사는 쪽(장면) 방향의 화살표가 꼭 필요하면 `Exit()`에서 반드시 직접 끊는다(`+=`와 `-=` 짝 맞추기).

#### 대표 코드
```csharp
// 사고 ① 해결: 세션에 두고 위치표만 건넨다
class GameSession                   // 장면보다 오래 산다
{
    public Player Player { get; } = new();
    public int Gold;
}

class PlayScene : Scene
{
    readonly Player _player;
    public PlayScene(GameSession s) => _player = s.Player; // 위치표만 받는다
    public void TakeHit(int damage) => _player.Hp -= damage;
}

class Game
{
    readonly GameSession _session = new();   // 새 게임에서 한 번
    public Scene Current { get; private set; }
    public Game() => Current = new PlayScene(_session);
    public void NextStage() => Current = new PlayScene(_session);
}
```

```csharp
// 사고 ② 해결: Enter에서 구독했으면 Exit에서 해지한다
static class GameEvents            // static: 프로그램 내내 산다
{
    public static event Action? CoinPicked;
    public static void PickCoin() => CoinPicked?.Invoke();
}

class PlayScene : Scene
{
    readonly GameSession _session;
    readonly char[,] _map = new char[500, 500];   // 큰 지도 (~488KB)

    public PlayScene(GameSession session) => _session = session;

    public override void Enter() => GameEvents.CoinPicked += OnCoin;   // 명단에 올림
    public override void Exit()  => GameEvents.CoinPicked -= OnCoin;   // 짝: 명단에서 내림

    void OnCoin() => _session.Gold += 10;
}
```

#### 흔한 함정 (주의)
- **“전부 `static`에 넣자”:** 새 게임 시작 시 초기화 누락 버그가 나며, `static`이 장면 내부 객체를 가리키면 장면 전체가 누수된다.
- **값(`int hp`)만 복사해 넘기기:** 값 타입은 복사본만 깎여 세션 원본에 반영되지 않는다.
- **`GC.Collect()` 강제 호출:** 루트에서 닿는 객체는 GC가 절대 치우지 않는다. 고칠 곳은 남아 있는 참조 화살표다.
- **일시정지 스택의 플레이 장면 오해:** 일시정지 중 아래 플레이 장면이 메모리에 있는 것은 스택이 붙잡고 있는 정상 상태다. 누수는 `Exit`된 장면이 남는 것이다.

#### 정리 및 한 줄 요약
- **정리:** 수명이 긴 데이터는 `GameSession`(`DontDestroyOnLoad`/`Autoload`/`UGameInstance`)에 두고, `static` 이벤트 등 오래 사는 곳에서 장면을 가리키는 구독 화살표는 `Exit`/`OnDisable`에서 반드시 해지한다.
- **한 줄 요약:** “오래 살 데이터는 오래 사는 곳에, 장면을 가리키는 화살표는 장면과 함께 거둔다.”

---

### 9. 오브젝트 풀링 (`Object Pooling`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있어요
- **배우는 것:** 미리 할당, 빌려주기와 반납, 프리 리스트, 풀 고갈 정책, 재사용 전 초기화

#### 핵심 구조와 관리 기법
- **목적:** 초당 수십 발 쏘는 총알·파티클을 매번 `new`/`Destroy`할 때 발생하는 메모리 할당 비용과 GC 멈춤 스파이크를 로딩 시점으로 옮겨 없앤다.
- **프리 리스트(Free List) vs `swap-remove`:**
  - **프리 리스트(스택):** 빈 자리 번호/참조를 `Stack<T>`에 쌓아 `Get()`·`Release()`가 $O(1)$이며, 객체의 배열 인덱스가 변하지 않아 번호로 조준·참조하기 안전하다. 대신 순회 루프가 빈칸도 확인해야 한다.
  - **`swap-remove`:** 제거된 칸에 마지막 살아 있는 객체를 옮겨 빽빽하게 유지한다. 순회가 빠르지만 인덱스가 바뀌므로 순서가 무관한 파티클에 적합하고, 외부 참조에는 `(번호, 세대)` 핸들이 필요하다.
- **풀 고갈 정책:** 필요 크기 $\approx \text{생성 속도} \times \text{수명}$. 풀이 바닥나면 ① **늘리기**(추가 할당), ② **버리기**(생성 무시), ③ **오래된 것 재활용** 중 게임 성격에 맞게 선택한다.
- **쓰기 좋은 대상 vs 쓰지 말아야 할 대상:**
  - **추천:** 총알, 파티클, 피격 숫자, 탄피, 자주 나오는 이펙트/오디오 소스, 웨이브 적.
  - **불필요/신중:** 보스·UI·레벨 전체(드물게 생성), 값 타입 구조체(스택/배열에 담기면 GC 대상 아님), 참조·구독이 복잡하게 얽힌 객체.

#### 대표 코드
```csharp
// 스무 줄 남짓한 범용 풀
public sealed class Pool<T> where T : class
{
    readonly Stack<T> _free = new();    // 빈 자리 목록 (프리 리스트)
    readonly Action<T> _reset;

    public Pool(Func<T> create, Action<T> reset, int size)
    {
        _reset = reset;
        for (int i = 0; i < size; i++)
            _free.Push(create());       // 시작할 때 한 번만 할당
    }

    public T? Get()
    {
        if (!_free.TryPop(out T? obj)) return null;
        _reset(obj);                    // 이전 생의 흔적을 지운다
        return obj;
    }

    public void Release(T obj)
    {
        Debug.Assert(!_free.Contains(obj), "이중 반납"); // 개발 빌드만
        _free.Push(obj);
    }
}
```

```csharp
// UnityEngine.Pool.ObjectPool<T> 활용 예
using UnityEngine;
using UnityEngine.Pool;

public sealed class Gun : MonoBehaviour
{
    [SerializeField] Bullet _prefab;
    ObjectPool<Bullet> _pool;

    void Awake() => _pool = new ObjectPool<Bullet>(
        createFunc:      () => Instantiate(_prefab),
        actionOnGet:     b => b.gameObject.SetActive(true),
        actionOnRelease: b => b.gameObject.SetActive(false),
        actionOnDestroy: b => Destroy(b.gameObject),
        collectionCheck: true,
        defaultCapacity: 64,
        maxSize: 256);

    void Fire()
    {
        Bullet bullet = _pool.Get();
        bullet.transform.position = transform.position;
    }
}
```

#### 흔한 함정 (주의)
- **초기화 누락 (중고 오염):** 체력, 상태 이상(화상/빙결), 속도, 예약된 타이머·코루틴·이벤트 구독을 초기화하지 않으면 태어나자마자 죽거나 불타는 적이 나온다. 생성자와 `reset` 콜백이 같은 `Init()`을 공유하게 한다.
- **이중 반납 & 반납 후 참조 보유:** `Debug.Assert`나 `collectionCheck: true`로 이중 반납을 잡고, 반납 후에는 참조를 비운다.
- **반납 경로 누락:** 화면 밖, 씬 전환, 주인 사망 중 한 경로만 빠져도 풀이 고갈된다.
- **과도한 풀 크기 & 비활성 비용:** 프로파일러 측정 없이 크게 잡으면 메모리만 낭비한다.

#### 정리 및 한 줄 요약
- **정리:** 프리 리스트(`Stack`)로 $O(1)$ 대여/반납을 구현하고, `생성 속도 × 수명` 기준으로 크기를 산정하며, 재사용 전 `Init()`으로 지난 생의 상태와 구독을 완전히 비운다.
- **한 줄 요약:** “만들지 말고 빌려라 — 단, 돌려받을 때 깨끗이.”

---

## 3. 상태와 흐름도 (`States & Flow Diagrams`)

### 10. 캐릭터 상태 변화 (`Character State Machine (FSM)`)
- **난이도:** 입문 | **선수 개념:** 유한 상태 기계, 스프라이트 애니메이션
- **배우는 것:** 상태 = 애니메이션, 전이 조건 세 종류, 한 번 재생 클립, `Exit`에서 정리, 전이 우선순위, 한 프레임의 순서

#### 핵심 설계: 불리언 플래그 지옥 벗어나기
- **플래그 방식의 문제:** `_isGrounded`, `_isAttacking`, `_isHurt`를 따로 두면 애니메이션은 `if` 순서로 하나만 고르더라도 이동·점프·공격 로직은 각자 플래그를 보고 동시에 돌아 “맞으면서 칼을 휘두르는” 버그가 생긴다.
- **상태 하나 = 애니메이션 클립 하나:** `HeroState` 열거형(`Idle`, `Run`, `Jump`, `Fall`, `Attack`, `Hurt`)으로 현재 상태는 단 하나만 존재한다. 상태 진입(`Enter`) 시 해당 클립을 처음부터 재생한다.
- **전이 조건 세 종류 + 끼어들기 사건:**
  1. **입력(요청):** 점프·공격·이동 키. 현재 상태에서 나가는 화살표가 없으면 무시된다(예: 공중에서 공격 키 무시).
  2. **물리(사실):** 꼭대기(`Velocity.Y >= 0`), 착지(`OnGround`).
  3. **애니메이션(시간):** 공격(`0.30초`), 피격(`0.30초`)처럼 **한 번 재생(non-loop)** 클립이 끝날 때(`IsDone`) 나간다. 클립 길이가 곧 후딜레이 규칙이 된다.
  4. **끼어들기 사건:** `WasHit`처럼 어느 상태에서든 즉시 전이(Unity Animator의 `Any State`).
- **`Enter` · `Update` · `Exit` 책임과 전이 우선순위:**
  - `Attack` 상태에서 클립 끝으로 나갈 수도, 도중에 맞아 `Hurt`로 나갈 수도 있으므로 **칼 판정 끄기(`HitBox.Enabled = false`)는 반드시 `Exit`에 둔다.**
  - 한 프레임에 전이는 1회만 일어나며 먼저 검사한 화살표가 이긴다. `WasHit`·키 누름 같은 1프레임짜리 사건은 맨 위에 배치한다.
- **한 프레임 실행 순서:** `행동(Act)` → `물리(Move)` → `전이 검사(ChangeState)` → `애니메이션(Advance)` → `그리기(Render)`. (물리 뒤에 전이를 검사해야 방금 착지한 사실을 이번 프레임에 반영한다.)

#### 대표 코드
```csharp
enum HeroState { Idle, Run, Jump, Fall, Attack, Hurt }

public void Tick(InputState input, float dt)
{
    Act(input);                     // ① 행동
    _body.Move(dt);                 // ② 물리
    ChangeState(NextState(input));  // ③ 전이
    _anim.Advance(dt);              // ④ 클립
}

HeroState NextState(InputState input) => State switch
{
    _ when input.WasHit => HeroState.Hurt,      // 어느 상태에서든
    HeroState.Idle or HeroState.Run
        when input.JumpPressed => HeroState.Jump,
    HeroState.Idle or HeroState.Run
        when input.AttackPressed => HeroState.Attack,
    HeroState.Idle when input.MoveX != 0 => HeroState.Run,
    HeroState.Run when input.MoveX == 0 => HeroState.Idle,
    HeroState.Jump when _body.Velocity.Y >= 0 => HeroState.Fall,
    HeroState.Fall when _body.OnGround => HeroState.Idle,
    HeroState.Attack when _anim.IsDone => HeroState.Idle,
    HeroState.Hurt when _anim.IsDone =>
        _body.OnGround ? HeroState.Idle : HeroState.Fall,
    _ => State,                                 // 그대로 머문다
};

void ChangeState(HeroState next)
{
    if (next == State) return;   // 같은 상태: 클립을 다시 틀지 않는다
    Exit(State);
    State = next;
    Enter(next);
}

void Enter(HeroState s)
{
    _anim.Play(s);
    if (s == HeroState.Jump) _body.Velocity.Y = -JumpSpeed;
    if (s == HeroState.Hurt) _body.Velocity.X = -Facing * 220f;
}

void Exit(HeroState s)
{
    if (s == HeroState.Attack) HitBox.Enabled = false;
}
```

#### 흔한 함정 (주의)
- **`if (next == State) return;` 누락:** 매 프레임 `Enter`가 불려 클립이 첫 장에 고정되고 점프가 매 프레임 속도를 받아 끝없이 솟아오른다.
- **공격 클립을 ‘반복(Loop)’으로 설정:** `IsDone`이 영영 오지 않아 공격 상태에서 빠져나오지 못한다.
- **`WasHit` 화살표를 `Idle`·`Run`에만 연결:** 공격 중이나 공중에서 맞아도 무시된다.

#### 정리 및 한 줄 요약
- **정리:** 단일 상태 변수로 애니메이션과 로직을 일치시키고, `Exit`에서 판정을 정리하며, `행동 → 물리 → 전이 → 애니메이션 → 그리기` 순서와 우선순위 기반 전이 표로 구현한다.
- **한 줄 요약:** “상태가 애니메이션을 고르고, 화살표가 상태를 고른다.”

---

### 11. 상태도·흐름도 그리기 실습 (`State & Flow Diagram Lab`)
- **난이도:** 입문 | **선수 개념:** 캐릭터 상태 변화
- **배우는 것:** 표기 약속, 명세 → 상태 뽑기, 화살표 잇기, 시나리오 확인, 한 프레임 흐름도, 그림 → 코드

#### 두 다이어그램의 질문과 표기 약속
- **상태 다이어그램 (“무엇이 될 수 있나”):** 시간에 걸친 상태와 전이.
  - `● →` 시작 상태 하나 / 둥근 상자 = 지금 하는 일(‘달리기’ 등 상태 이름; 조건 금지) / 화살표마다 조건 라벨 필수 / 점선 상자 ‘어느 상태든’.
- **로직 흐름도 (“한 프레임에 무엇을 하나”):** 게임 루프 한 바퀴의 실행 순서와 판단.
  - 타원 = 시작·끝 / 사각형 = 처리 / 마름모 = 판단(예·아니오 두 갈래가 다시 합쳐짐) / 루프 끝에서 프레임 시작으로 되돌아감.

#### 용사 v2 명세 실습: 상태 7개, 화살표 14개 & 한 프레임 순서
- **명세에서 상태와 화살표 추출:**
  - 상태 7개: `대기(Idle)`, `달리기(Run)`, `점프(Jump)`, `낙하(Fall)`, `착지(Land, 0.15초 한 번 재생)`, `공격(Attack)`, `피격(Hurt)`.
  - `착지` 상태에서 `클립 끝 → 대기` 외에 **`점프 키 → 점프`** 화살표를 빠뜨리면 “착지 중 바로 다시 점프” 시나리오가 실패한다.
  - `점프`·`낙하`에서 나가는 공격 화살표가 **없는 것** 역시 명세(“공중 공격은 없다”)를 반영한 의도적 설계다.
- **한 프레임 흐름도 순서 (정보는 위에서 아래로만 흐른다):**
  1. **입력 → 행동:** 행동이 먼저면 지난 프레임 키로 움직여 키를 뗀 뒤 1프레임 더 미끄러짐.
  2. **행동 → 물리:** 물리가 먼저면 지난 프레임 속도로 움직여 공격 진입 후에도 1프레임 미끄러짐.
  3. **물리 → 전이 검사:** 전이가 먼저면 방금 땅에 닿은 사실을 몰라 땅 위에서 1프레임 낙하 포즈가 보임.
  4. **전이 검사 → 그리기 (+ 애니메이션 진행):** 그리기가 마지막이 아니면 화면이 늘 1프레임 늦음.

#### 그림에서 코드로 변환
```csharp
HeroState NextState(InputState input) => State switch
{
    _ when input.WasHit => HeroState.Hurt,
    HeroState.Idle or HeroState.Run or HeroState.Land
        when input.JumpPressed => HeroState.Jump,
    HeroState.Idle or HeroState.Run
        when input.AttackPressed => HeroState.Attack,
    HeroState.Idle when input.MoveX != 0 => HeroState.Run,
    HeroState.Run when input.MoveX == 0 => HeroState.Idle,
    HeroState.Jump when _body.Velocity.Y >= 0 => HeroState.Fall,
    HeroState.Fall when _body.OnGround => HeroState.Land,
    HeroState.Land or HeroState.Attack
        when _anim.IsDone => HeroState.Idle,
    HeroState.Hurt when _anim.IsDone =>
        _body.OnGround ? HeroState.Idle : HeroState.Fall,
    _ => State,
};
```

#### 그리기 점검표 (흔한 실수 5가지)
1. **상자에 조건을 쓰지 않았나:** `[점프 키]`(X) → `[대기] —점프 키→ [점프]`(O).
2. **라벨 없는 화살표는 없나:** 조건이 없으면 언제 전이되는지 알 수 없다.
3. **나갈 수 없는 상태는 없나:** 한 번 재생 상태(`[착지]`)에는 반드시 `클립 끝` 화살표가 필요하다.
4. **마름모에 갈래가 둘인가:** `예`·`아니오` 두 갈래가 다음 칸에서 다시 합쳐져야 한다.
5. **루프가 되돌아가나:** 게임 루프 흐름도는 `(끝)` 대신 프레임 시작으로 화살표가 되돌아간다.

#### 정리 및 한 줄 요약
- **정리:** 명세서에서 상태와 전이(없는 화살표 포함)를 뽑아 시나리오로 검증하고, 데이터 흐름 순서에 맞게 한 프레임 흐름도를 그린 뒤 `switch` 식과 `Tick` 메서드로 1:1 번역한다.
- **한 줄 요약:** “명세 문장 하나가 화살표 하나, 흐름도 한 칸이 코드 한 줄.”
