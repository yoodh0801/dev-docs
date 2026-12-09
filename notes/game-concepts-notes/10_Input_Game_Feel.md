[← 이전: 09. 게임 AI](./09_Game_AI.md) | [라이브러리 홈](./README.md) | [다음: 11. 게임 디자인 →](./11_Game_Design.md)

---

# 10. 입력 & 조작감 (`Input & Game Feel`) — 11개 개념

> **분야 설명:** 플레이어의 손끝과 화면 반응 사이의 감각을 다듬는 기술

---

## 1. 입력 (`Input`)

### 1.1 입력 처리 (`Input Handling: Polling vs Events`)
- **난이도:** 입문 | **선수 개념:** 게임 루프
- **핵심 질문:** 키 상태를 매 프레임 물어볼까(폴링), 눌린 순간 알림을 받을까(이벤트)? “지금 눌려 있다”와 “방금 눌렸다”는 어떻게 다를까?

#### 상태(State)와 사건(Event)의 구분
- **상태 (`Held`):** “지금 눌려 있나?” — 걷기, 달리기, 조준처럼 누르고 있는 동안 계속 유지되는 동작.
- **사건 (`Pressed` / `Released`):** “방금 눌렸나 / 떼어졌나?” — 점프, 발사, 메뉴 선택, 가변 점프 컷, 차지 공격 발사처럼 전환 순간에 한 번만 반응해야 하는 동작.
- 둘을 혼동하면 꾹 누른 점프가 계속 뛰거나(토끼 점프), 60fps에서 발사가 1초에 60발씩 나가는 버그가 발생한다.

#### 폴링(Polling) vs 이벤트(Events)
| 구분 | 폴링 (Polling) | 이벤트 (Event) |
| :--- | :--- | :--- |
| **동작 방식** | 매 프레임 “지금 눌려 있나?”를 장치에 직접 조회 | 키가 눌리고 떼어진 순간 OS가 메시지(`KeyDown`, `KeyUp`) 전달 |
| **장단점** | 구현이 단순하지만 프레임과 프레임 사이의 짧은 누름(예: 30ms 탭, 200ms 로딩 스파이크 중 입력)을 통째로 놓침 | 짧은 입력도 놓치지 않지만, 언제 게임 로직에 반영할지는 직접 정해야 함 |

#### 지난 프레임과 지금의 비교: 눌림 · 유지 · 뗌
- 상태(`cur`)만 읽더라도 지난 프레임의 값(`prev`)을 기억해 두면 세 판정을 모두 구할 수 있다.
  - `Pressed = cur && !prev`
  - `Held = cur`
  - `Released = !cur && prev`
- **엔진 대응 API:**

| 판정 | Unity (기존 Input Manager) | Godot (C#) |
| :--- | :--- | :--- |
| `Pressed` | `GetKeyDown` | `IsActionJustPressed` |
| `Held` | `GetKey` | `IsActionPressed` |
| `Released` | `GetKeyUp` | `IsActionJustReleased` |

#### 이벤트 큐와 프레임 시작 확정 (`InputState`)
- OS 이벤트 핸들러 안에서 바로 캐릭터 위치를 바꾸면 갱신/충돌 순서가 꼬이고 고정 틱·리플레이와도 어긋난다.
- **올바른 흐름:** `PollEvents()`(콜백은 큐에 적기만 함) → `input.BeginFrame()`(큐를 비우며 이번 프레임의 입력 확정) → `Update()` → `Render()`.
- **최종 상태만 비교할 때의 구멍:** 한 프레임 안에 눌렀다 떼면 큐를 다 비운 뒤의 상태가 다시 “안 눌림”이 되어 `prev`도 `cur`도 거짓으로 눌림이 사라진다. 따라서 이벤트를 꺼내는 그 자리에서 `_pressed`와 `_released`를 따로 기록해야 한다.
- `HashSet.Add`는 이미 들어 있으면 `false`를 반환하므로, 키를 꾹 누를 때 OS가 반복해 보내는 `KeyDown`(키 반복)이 `Pressed`로 중복 집계되지 않는다.

```csharp
public sealed class InputState
{
    private readonly HashSet<Key> _down = new();     // 지금 눌린 키
    private readonly HashSet<Key> _pressed = new();  // 이번 프레임에 눌림
    private readonly HashSet<Key> _released = new(); // 이번 프레임에 뗌
    private readonly Queue<(Key Key, bool Down)> _events = new();

    // OS 이벤트 콜백: 큐에 적기만 한다
    public void OnKeyDown(Key key) => _events.Enqueue((key, true));
    public void OnKeyUp(Key key) => _events.Enqueue((key, false));

    // 프레임 시작에 한 번: 큐를 비우며 이번 프레임 입력 확정
    public void BeginFrame()
    {
        _pressed.Clear();
        _released.Clear();
        while (_events.TryDequeue(out var e))
        {
            if (e.Down && _down.Add(e.Key)) _pressed.Add(e.Key);
            else if (!e.Down && _down.Remove(e.Key)) _released.Add(e.Key);
        }
    }

    public bool IsHeld(Key key) => _down.Contains(key);
    public bool WasPressed(Key key) => _pressed.Contains(key);
    public bool WasReleased(Key key) => _released.Contains(key);
}
```

#### 액션 매핑과 키 리바인딩
- 게임 코드에 `Key.Space`를 직접 쓰지 말고 `GameAction → Key` 매핑 표를 사이에 둔다. 키 바꾸기(이미 다른 행동이 쓰면 맞바꾸기), 게임패드 지원, 한 행동에 여러 키 매핑을 게임 코드 수정 없이 처리할 수 있다.

```csharp
var keys = new Dictionary<GameAction, Key>
{
    [GameAction.Jump] = Key.Space,
    [GameAction.Fire] = Key.X,
};
bool Pressed(GameAction a) =>
    input.WasPressed(keys[a]);

// 게임 코드: 키 이름이 나오지 않는다
if (Pressed(GameAction.Jump)) player.Jump();

// 키 바꾸기: 표만 고친다
keys[GameAction.Jump] = Key.Z;
```

#### 고정 틱(`FixedUpdate`)에서 단발성 눌림 읽기
- `WasPressed`는 렌더 프레임 하나 동안만 참이다. 예컨대 렌더 144fps, 물리 50Hz면 약 35%(50 ÷ 144)의 프레임에만 틱이 돌아 눌림을 놓치고, 반대로 렌더 30fps, 물리 60Hz면 같은 눌림을 두 번 읽어 2단 점프가 된다.
- **해결:** 렌더 프레임에서 눌림을 ‘요청’ 플래그로 보관해 두고, 고정 틱이 꺼내 쓸 때 지운다.

```csharp
// 렌더 프레임마다: 눌림을 '요청'으로 바꿔 둔다
if (input.WasPressed(Key.Space))
    _jumpRequested = true;

// 고정 틱마다: 꺼내 쓴 틱 하나만 처리하고 지운다
if (_jumpRequested)
{
    _jumpRequested = false;
    Jump();
}
```

#### 흔한 함정
- **창 포커스 상실 시 눌린 채로 고정:** 키를 누른 채 `Alt+Tab`을 누르면 `KeyUp`이 다른 창으로 가 캐릭터가 계속 걸어간다. 포커스를 잃는 순간 모든 키를 뗀 것으로 초기화한다.
- **키 반복을 눌림으로 세기:** 문자 입력용 OS 반복 `KeyDown`을 무시하지 않으면 의도치 않은 연사가 발생한다.
- **핸들러에서 바로 게임 상태 변경:** 갱신/충돌 순서, 고정 틱, 리플레이가 모두 어긋난다.
- **글자 기준으로 이동 키 고르기:** AZERTY 자판 등 배열 차이를 고려해 이동 키는 물리적 위치(스캔 코드)로 정하고, UI 표시는 해당 자판 글자로 보여 준다.
- **게임 입력과 텍스트 입력(IME) 섞기:** 채팅 중 캐릭터가 움직이지 않도록 입력 대상이 바뀌면 게임 입력을 끄고, 한글 IME 조합은 문자 이벤트로 분리한다.
- **UI와 게임이 같은 눌림을 둘 다 처리:** `Esc` 한 번에 메뉴가 닫히자마자 일시정지가 다시 열리지 않도록 앞 계층(UI)이 처리한 입력은 소비(consume)한다.

#### 정리
> **한 줄 요약:** “이벤트로 빠짐없이 기록하고, 프레임마다 한 번 확정해, 행동 이름으로 묻는다.”

---

### 1.2 입력 지연 (`Input Latency`)
- **난이도:** 중급 | **선수 개념:** 프레임 페이싱과 V-Sync
- **핵심 질문:** 버튼을 누르고 화면이 바뀌기까지 지연이 어디에 쌓이며, 어느 칸을 줄여야 효과가 가장 큰가?

#### 지연 사슬 (End-to-End / Click-to-Photon Latency)
- 60fps 게임의 전체 지연은 흔히 대략 50~100ms 안팎이며, 설정에 따라 두 배 넘게 차이 난다.
- **60Hz · V-Sync · 렌더 대기열 1장 예시(총 약 88ms) 사슬:**
  1. **장치·OS (예: 3 + 1ms):** 장치는 일정 주기로 상태를 보고한다(폴링: 125Hz는 8ms마다라 평균 4ms, 1000Hz는 평균 0.5ms 대기). OS/드라이버 전달 약 1ms.
  2. **게임 읽기 대기 (예: 7ms):** 프레임 시작에 입력을 한 번 읽으면 0~1프레임, **평균 반 프레임**($\frac{T}{2}$, 60fps에서 약 8.3ms, 120fps에서 약 4.2ms) 대기한다. 이벤트로 받아도 처리는 다음 프레임이므로 동일.
  3. **CPU → 렌더 대기열 → GPU (예: 13 + 16 + 14ms):** CPU 갱신/렌더 명령, 앞 프레임이 GPU를 쓰는 동안 줄 서는 렌더 대기열(줄 선 프레임 수 × 프레임 시간), GPU 렌더링.
  4. **화면 경로 (예: 7 + 8 + 5ms):** V-Sync 시 다음 VBlank까지 대기, 위에서 아래로 스캔아웃(1080p60 표준 타이밍은 1125줄 주기 중 1080줄을 그리므로 맨 아랫줄은 맨 윗줄보다 약 16.0ms 늦음, 가운데 줄 약 8ms), 패널 화소 응답 및 TV 영상 후처리.
- 구간마다 일하는 시간과 기다리는 시간이 섞여 있으며, **줄일 수 있는 것은 대부분 기다리는 시간**이다.

#### 언제 읽느냐: 읽기 대기와 늦게 읽기 (Late Input Polling)
- 프레임 페이싱(fps 상한) 때문에 쉬는 시간이 있다면 **쉰 다음에 입력을 읽어야** 입력이 묵지 않는다.
- 로직/물리용 입력은 프레임당 한 번 일관되게 읽되, **카메라 회전이나 마우스 커서처럼 보이기만 하는 값**은 렌더 직전에 한 번 더 읽어(`late`) 최신 이동량을 반영하면 갱신에 걸린 시간만큼 카메라 지연이 빠진다(VR의 경우 GPU가 그리기 직전 머리 방향을 갱신하는 **레이트 래칭(late latching)**까지 사용).

```csharp
static readonly TimeSpan FrameTime = TimeSpan.FromSeconds(1) / 60;
readonly Stopwatch _clock = Stopwatch.StartNew();
TimeSpan _nextStart;     // _input·_world·_camera 등은 생략

void Frame()
{
    WaitUntil(_nextStart);              // 기다림은 읽기 '전'에
    _nextStart = _clock.Elapsed + FrameTime;

    InputState input = _input.Poll();   // 게임 로직용 입력
    _camera.Turn(input.MouseDelta);
    _world.Update(input, (float)FrameTime.TotalSeconds);

    InputState late = _input.Poll();    // 렌더 직전에 한 번 더
    _camera.Turn(late.MouseDelta);      // 보이기만 하는 값만

    _renderer.Draw(_world, _camera);
    _swapChain.Present();

    TimeSpan age = _clock.Elapsed - late.Timestamp;
    _stats.Record(age);                 // 입력이 묵은 시간
}
```

#### 지터(Jitter)와 측정 방법
- **지연 vs 지터:** 지연이 일정하면 손이 금방 적응하지만, 프레임마다 지연이 들쭉날쭉 변하는 **지터(Jitter)**는 예측할 수 없어 훨씬 거슬린다. 평균과 함께 표준편차/분포를 같이 봐야 한다.
- **끝에서 끝까지(End-to-End) 측정:** 코드 내부 측정(`_clock.Elapsed - late.Timestamp`)은 장치·GPU·화면 구간이 빠진다. 실제 측정은 **고속 카메라**(240fps 이상, 칸당 4.2ms 정밀도로 버튼 LED와 화면을 동시 촬영) 또는 **LED + 광센서** 측정기를 사용해 수십~수백 번 재서 평균과 분포를 확인한다.

#### 지연 줄이기 우선순위 (큰 칸부터)
1. **렌더 대기열 비우기 (-17ms 예시):** 줄 선 프레임 × 프레임 시간이 통째로 사라진다. 대기열 1장 이하(`DXGI SetMaximumFrameLatency(1)`), fps 상한을 GPU 한계보다 살짝 낮추기, 또는 NVIDIA Reflex / AMD Anti-Lag 활용.
2. **프레임 레이트 올리기 (88 → 44ms 예시):** 읽기 대기, CPU, GPU, 대기열, VBlank, 스캔아웃이 모두 프레임·주사 시간에 비례하므로 60→144fps·144Hz 시 해당 칸들이 약 0.4배로 줄어든다.
3. **늦게 읽기:** 쉬는 시간을 읽기 전에 배치하고, 카메라·커서는 렌더 직전에 재읽기.
4. **화면 경로 줄이기 (-8~52ms 예시):** VRR 또는 V-Sync 끔(대가: 티어링), TV 게임 모드로 영상 후처리 끄기. (참고: 1000Hz 마우스로 바꿔도 125Hz 대비 약 3.5ms만 줄어듦.)

#### 흔한 함정
- **트리플 FIFO로 부드러움만 추구:** 평균 fps는 지키지만 줄 설 자리가 늘어나 GPU가 빠를 때 지연이 1프레임 늘어난다. 반응이 중요한 게임은 메일박스, VRR, 작은 대기열을 고려한다.
- **선딜레이(Startup Frames) 간과:** 시스템 지연이 작아도 버튼을 누른 뒤 몇 프레임 동안 준비 동작만 보이면 플레이어는 늦다고 느낀다. 점프·회피 같은 즉시성 동작은 첫 프레임에 반응을 보여 준다.

#### 정리
> **한 줄 요약:** “누름에서 빛까지, 기다리는 칸을 찾아 큰 것부터 없앤다.”

---

## 2. 조작감 (`Game Feel`)

### 2.1 코요테 타임 (`Coyote Time`)
- **난이도:** 입문 | **선수 개념:** 없음
- **핵심 질문:** 발판 끝을 막 벗어난 직후 눌린 점프가 왜 씹히며, 어떻게 자연스럽게 구제할까?

#### 핵심 원리: 유예 창(Jump Grace Time)
- 사람 손은 프레임(60fps 기준 16.7ms) 단위로 정확하지 않고, 화면에 보이는 장면도 입력 지연만큼 과거다. 발판을 1ms만 벗어나도 점프를 거부하면 “분명히 눌렀는데 떨어졌다”고 느낀다.
- **공식:** `점프 가능 = 땅 위 || 떠난 지 t < C`
- 발판을 걸어서 떠난 순간부터 짧은 유예 시간 $C$ 동안 점프를 허용한다(예: **셀레스트(Celeste)** 공개 코드의 `JumpGraceTime = 0.1`초). 일찍 누른 실패는 받아 주지 않는다(그것은 입력 버퍼의 역할).

#### 동작 원리: 타이머 하나와 소진(Consume)
1. **땅 위:** 매 프레임 `_coyoteTimer = CoyoteTime`으로 가득 채운다.
2. **걸어서 떠남(공중):** 매 프레임 `dt`만큼 줄인다(`_coyoteTimer -= dt`). 0 이하가 되면 창이 닫힌다.
3. **창 안에서 점프:** `Velocity.Y = JumpSpeed`로 속도를 **설정(=)** 하고, 즉시 `_coyoteTimer = 0`으로 **소진**해 연타로 인한 2단 점프를 막는다.

```csharp
using System.Numerics;

public sealed class CoyoteJump
{
    public float CoyoteTime = 0.1f;   // 유예 시간 (초)
    public float JumpSpeed = 14.3f;   // 점프 초기 속도 (칸/s)
    public Vector2 Velocity;          // 필드라야 .Y를 바꿀 수 있다
    float _coyoteTimer;               // 남은 유예 시간

    // 매 프레임: grounded = 접지 판정, jumpPressed = 이번에 눌림
    public void Tick(bool grounded, bool jumpPressed, float dt)
    {
        if (grounded)
            _coyoteTimer = CoyoteTime;    // 땅 위: 가득 채운다
        else
            _coyoteTimer -= dt;           // 공중: 흐른 시간만큼 줄인다

        bool canJump = grounded || _coyoteTimer > 0;
        if (jumpPressed && canJump)
        {
            Velocity.Y = JumpSpeed;       // 떨어지던 속도를 덮어쓴다
            _coyoteTimer = 0;             // 한 번 쓰면 소진
        }
        // ... 이어서 중력 적용과 이동
    }
}
```

#### 유예 시간 길이 튜닝
- 유예 시간 $C$ 동안 캐릭터는 계속 아래로 떨어진다: $\text{낙하 거리} \approx \frac{1}{2} g_{\text{낙하}} C^2$.
- 창이 너무 길면(예: 200~500ms) 발판 끝에서 조금 늦게 뛴 것이 아니라 공중에서 2단 점프를 한 것처럼 보이고, 레벨에서 넘을 수 있는 틈 크기도 달라진다. 보통 **0.1초 안팎**에서 시작해 레벨 간격과 함께 조정한다.

#### 거울 짝: 입력 버퍼(Input Buffering)와의 비교
| 구분 | 코요테 타임 (Coyote Time) | 입력 버퍼 (Input Buffer) |
| :--- | :--- | :--- |
| **받아 주는 실수** | 늦게 누름 (이미 발판을 떠남) | 일찍 누름 (아직 공중) |
| **기준 순간** | 땅을 떠난 순간 | 땅에 닿는 순간 |
| **기억하는 것** | 남은 유예 시간 | 눌린 입력과 그 시각 |
| **점프 실행** | 누르는 즉시 | 착지하는 순간 |
| **지나치면** | 공중 점프처럼 보임 | 뜻밖의 점프가 늦게 나감 |

- **엔진 연동:** Unity는 `CharacterController.isGrounded`나 지면 검사 + `Time.deltaTime`, Godot(C#)은 `CharacterBody2D`의 `_PhysicsProcess(double delta)` + `IsOnFloor()`로 직접 타이머를 구현한다.

#### 흔한 함정
- **`CoyoteTime = 0`일 때 지상 점프 차단:** 조건을 `_coyoteTimer > 0`만으로 쓰면 $C=0$일 때 지상 점프도 막힌다. 반드시 `grounded || _coyoteTimer > 0`을 유지한다.
- **점프 후 타이머 미소진:** 점프 순간 `_coyoteTimer = 0`을 빼먹으면 상승 중 연타가 2단 점프가 된다.
- **속도 덧셈(`+=`):** `Velocity.Y += JumpSpeed`를 하면 떨어지던 음수 속도가 남아 늦게 누를수록 낮게 뛴다(예: 100ms 늦을 때 높이가 2.5칸 → 0.46칸). 반드시 `=`로 덮어쓴다.
- **점프 직후 접지 유지:** 발밑 검사 범위가 넉넉해 뛴 다음 프레임에도 `grounded`가 참이면 타이머가 다시 찬다. 상승 중(`Velocity.Y > 0`)에는 접지로 보지 않도록 처리한다.
- **프레임 수로 세기:** `coyoteFrames = 6`은 60fps에서 0.1초지만 144fps에서 0.04초, 30fps에서 0.2초가 된다. 초 단위 타이머와 `dt`를 사용한다.

#### 정리
> **한 줄 요약:** “떠난 뒤 잠깐은 아직 땅 위로 쳐 준다. 단, 한 번만.”

---

### 2.2 점프 설계 (`Jump Design`)
- **난이도:** 입문 | **선수 개념:** 운동학 기초
- **핵심 질문:** “높이 $h$칸, $t$초 만에 정점”이라는 기획자의 말을 물리 값($g$, $v_0$)으로 바꾸고, 기분 좋은 체공감과 가변 점프를 어떻게 만드는가?

#### 높이와 시간으로 물리 값 역산하기
- $g$와 $v_0$를 감으로 조절하면 서로 엉켜 있어 하나를 바꿔도 높이와 체공 시간이 같이 변한다.
- 등가속도 운동 $y(t) = v_0 t - \frac{1}{2} g t^2$에서 정점($v = 0$) 조건 $v_0 = g t$를 대입하면 $h = \frac{1}{2} g t^2$가 된다. 따라서 설계값 $(h, t)$로부터 다음 공식을 유도한다:
  $$g = \frac{2h}{t^2}, \quad v_0 = \frac{2h}{t}$$

#### 비대칭 중력 · 가변 점프 · 공중 제어
- **비대칭 중력 (낙하 가속):** 상승과 하강 중력이 같으면 둥둥 뜨는 느낌이 난다. 하강 중(`Velocity.Y <= 0`)에만 중력에 낙하 배수 $m$을 곱하면 높이는 유지한 채 착지가 빨라진다:
  $$t_{\text{하강}} = \frac{t_{\text{상승}}}{\sqrt{m}}$$
- **가변 점프 높이 (Variable Jump Height):** 점프는 항상 최대 속도 $v_0$로 시작하되, **플레이어가 시작한 점프가 상승 중일 때** 버튼을 떼면 두 가지 중 하나로 상승을 끊는다.
  1. **속도 자르기 (`v * c`):** 상승 속도에 배수 $c$를 한 번 곱한다. 점프 직후 곧바로 떼었을 때 최저 높이는 $c^2 \cdot h$가 되므로 $c = \sqrt{\text{최저 높이} / \text{최대 높이}}$로 역산할 수 있다.
  2. **중력 키우기 (`g * k`):** 버튼을 뗀 동안 중력 배수 $k$를 키운다.
- **공중 제어 (Air Control):** 공중에서 목표 가로 속도로 다가가는 가속 변화량을 지상 대비 비율(`AirControl`)로 제한한다(0이면 고전 액션처럼 궤적 고정, 1이면 자유 조작).

```csharp
public sealed class JumpController
{
    public float JumpHeight = 3, TimeToApex = 0.36f;        // 설계 값
    public float FallMultiplier = 2, JumpCut = 0.45f;
    public float AirControl = 0.85f;        // ... 나머지 필드 생략
    // 설계 값 → 물리 값: g = 2h / t², v₀ = 2h / t
    float Gravity => 2 * JumpHeight / (TimeToApex * TimeToApex);
    float JumpSpeed => 2 * JumpHeight / TimeToApex;
    public void Tick(float moveX, bool pressed, bool released, float dt)
    {
        if (pressed && (Grounded || CoyoteTimer > 0))
        {
            Velocity.Y = JumpSpeed;          // 더하지 않고 설정한다
            _jumping = true;                 // 플레이어가 시작한 점프
            Grounded = false;
        }
        if (released && _jumping && Velocity.Y > 0)
        {
            Velocity.Y *= JumpCut;           // 상승 중에, 한 번만
            _jumping = false;
        }
        float a = -Gravity * (Velocity.Y > 0 ? 1 : FallMultiplier);
        float maxDv = (Grounded ? 1 : AirControl) * RunAccel * dt;
        float dv = moveX * MaxSpeed - Velocity.X;
        Velocity.X += Math.Clamp(dv, -maxDv, maxDv);    // 목표 속도로
        Position.Y += Velocity.Y * dt + 0.5f * a * dt * dt; // 정확한 식
        Velocity.Y = MathF.Max(Velocity.Y + a * dt, -MaxFallSpeed);
        Position.X += Velocity.X * dt;
    }
}
```

#### 느낌별 튜닝 출발점 & 엔진 연결
| 느낌 | 높이 | 정점 시간 | 낙하 배수 | 점프 컷 | 공중 제어 | 특징 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **둥실** | 3칸 | 0.60s | ×1.0 | 없음 | 100% | 오래 떠 있어 조정이 쉽지만 느슨하고 둔함 |
| **경쾌** | 3칸 | 0.36s | ×2.0 | ×0.45 | 85% | 빠른 상승·빠른 착지, 짧은 탭으로 낮은 점프 |
| **묵직** | 2.2칸 | 0.28s | ×2.8 | ×0.6 | 35% | 무게감이 크고 점프 전 각을 재게 됨 |
| **고정 궤적** | 2.5칸 | 0.40s | ×1.0 | 없음 | 0% | 뛰는 순간 궤적이 확정되는 고전 액션 스타일 |

- **엔진 연결:** Unity(`Rigidbody2D`의 `gravityScale` 조절 또는 커스텀 속도 계산), Godot C#(`CharacterBody2D` + `MoveAndSlide()`, 단 y가 아래로 증가하므로 점프 속도는 음수), Unreal(`CharacterMovementComponent`의 `JumpZVelocity`, `GravityScale`, `AirControl`, `Character.JumpMaxHoldTime`).

#### 흔한 함정
- **프레임레이트마다 다른 높이:** `v += a * dt; y += v * dt`(반암시적 오일러)는 정점이 약 $\frac{v_0 \Delta t}{2}$만큼 낮아진다($v_0=15$, 30fps면 0.25칸 차이). 고정 타임스텝이나 정확한 적분식($y += v \cdot dt + \frac{1}{2} a \cdot dt^2$)을 사용한다.
- **낙하 중 컷 / 스프링 점프 컷:** `Velocity.Y > 0` 조건이 없으면 낙하 중 버튼을 뗄 때 공중에서 멈칫하며, `_jumping` 플래그가 없으면 발사대/스프링으로 튀어 오를 때도 컷이 걸린다.
- **천장에 붙기 / 터널링 / y축 부호 오류:** 천장에 닿으면 `Velocity.Y = 0`으로 초기화하고, 낙하 속도는 `MaxFallSpeed`로 제한해 얇은 발판 터널링을 막는다. 화면 좌표·Godot 2D처럼 y가 아래로 증가할 때는 점프 속도가 음수, 중력이 양수다.

#### 정리
> **한 줄 요약:** “높이와 시간으로 설계하고, 떨어질 땐 무겁게, 떼면 낮게, 실수는 너그럽게.”

---

### 2.3 히트 스톱과 화면 흔들림 (`Hit Stop & Screen Shake`)
- **난이도:** 입문 | **선수 개념:** 델타 타임(권장)
- **핵심 질문:** 규칙(피해량, 체력)은 그대로인데 타격이 묵직하게 느껴지려면 시간과 카메라를 어떻게 다뤄야 할까?

#### 핵심 아이디어 ①: 히트 스톱 (Hit Stop)과 두 개의 시계
- **히트 스톱:** 타격 순간 게임 속 **규칙 시계(이동·충돌·애니메이션)** 의 `dt`만 `0`으로 멈춰 같은 접촉 프레임을 몇 프레임 더 보여 주는 기법(예: 60fps에서 2~6프레임, 약 33~100ms).
- **연출 시계는 실제 시간으로 흐른다:** 번쩍임, 화면 흔들림, 파편은 실제 시간(`realDt`, Unity라면 `Time.unscaledDeltaTime`)으로 흘러야 멈춘 순간이 살아 보인다.
- **입력 버퍼링:** 멈춘 동안 누른 다음 입력을 버리면 조작이 씹히므로 반드시 기억해 두었다가 풀릴 때 처리한다.

| 멈추는 범위 | 느낌 | 쓰는 곳 |
| :--- | :--- | :--- |
| **게임 전체** | 세상이 한순간 정지. 가장 강렬함 | 1대1 전투, 강한 일격, 처치 |
| **때린 쪽과 맞은 쪽만** | 둘만 굳고 주변은 계속 움직임 | 적이 여럿인 난전, 멀티플레이 |
| **맞은 쪽만** | 내 조작이 끊기지 않음 | 빠른 연타, 원거리 공격 |

#### 핵심 아이디어 ②: 화면 흔들림 (Trauma & 감쇠)
- 흔들림 정도를 `0..1` 범위의 `_trauma` 숫자로 관리한다. 충격이 올 때마다 더하되 상한(`1`)을 넘지 않게 하고, 시간이 지나면 일정 속도로 감쇠한다.
- 실제 카메라 오프셋 크기는 제곱(또는 세제곱)으로 계산한다:
  $$\text{흔들림 크기} = \text{최대 크기} \times \text{trauma}^2$$
  제곱을 쓰면 약한 충격(예: `0.3² = 0.09`)은 티가 덜 나고 강한 충격이나 연속 타격이 쌓일 때만 크게 흔들려 자연스럽게 강약 차이가 난다.
- **흔들림 방식:** 무작위 오프셋(날카로운 충격), 부드러운 노이즈(지진·폭발), 방향성 킥(타격 방향 강조).

```csharp
public sealed class HitFeel
{
    public float MaxOffset = 8f;     // 최대 흔들림 (픽셀)
    public float Decay = 3f;         // 1초에 줄어드는 흔들림 양
    float _freeze;                   // 남은 히트 스톱 (초)
    float _trauma;                   // 흔들림 양 0..1
    readonly Random _rng = new();

    public void Hit(float freezeSeconds, float trauma)
    {
        _freeze = MathF.Max(_freeze, freezeSeconds);  // 겹치면 긴 쪽
        _trauma = MathF.Min(1f, _trauma + trauma);    // 더하되 1까지
    }

    // 실제 dt를 받아, 게임 규칙에 넘길 dt를 돌려준다
    public float Tick(float realDt)
    {
        _trauma = MathF.Max(0f, _trauma - Decay * realDt); // 연출은 흐른다
        if (_freeze <= 0f) return realDt;
        _freeze -= realDt;
        return 0f;                                    // 규칙은 멈춘다
    }

    public Vector2 CameraOffset()
    {
        float amount = MaxOffset * _trauma * _trauma; // 제곱
        return new Vector2(Rand() * amount, Rand() * amount);
    }

    float Rand() => _rng.NextSingle() * 2f - 1f;      // -1..1
}
```

#### 흔한 함정
- **연출까지 함께 정지 / 입력 폐기:** `timeScale = 0`에 모든 것을 묶으면 번쩍임과 흔들림도 굳고 다음 공격 입력이 증발한다.
- **모든 타격에 같은 값 / 겹칠 때 무한 누적:** 약공격·강공격·처치에 차등을 두어야 중요한 타격이 돋보인다. 적 다섯을 한 번에 벨 때 히트 스톱이 5배가 되지 않도록 `Max`로 취하고, 트라우마는 `1`로 상한을 건다.
- **UI 흔들림 & 멀미 접근성:** 체력 바와 글자는 흔들리지 않게 HUD를 분리하고, 설정에서 흔들림 세기 조절이나 끄기를 제공한다. 프레임률 독립을 위해 멈춤은 프레임 수가 아닌 **초** 단위로 관리한다.

#### 정리
> **한 줄 요약:** “규칙은 잠깐 멈추고 연출은 흐르게, 흔들림은 중요한 만큼만.”

---

### 2.4 주스: 피드백 연출 (`Juice / Game Feedback`)
- **난이도:** 입문 | **선수 개념:** 히트 스톱과 화면 흔들림
- **핵심 질문:** 규칙 코드는 한 줄도 바꾸지 않고, 여러 피드백 레이어를 겹쳐 조작의 손맛을 극대화하는 원리는 무엇인가?

#### 주스(Juice)와 반응의 타임라인
- **정의:** 게임의 규칙(시뮬레이션/상태)은 그대로 두고, 상태 변화를 과장된 다중 반응 레이어로 즉시 알려 주는 연출(Steve Swink의 『Game Feel』에서는 폴리시, Martin Jonasson & Petri Purho의 「Juice it or lose it」에서 널리 퍼짐).
- **타임라인(모두 첫 프레임에 시작해 끝나는 시점만 다름):**
  1. **즉시 인정 (첫 프레임, ~16.7ms):** 히트 플래시, 히트 스톱, 효과음, 찌그러짐 시작. 여기서 1~2프레임만 늦어도 “안 맞았나?”라는 느낌이 든다.
  2. **충격 (~0.1초):** 정지와 플래시처럼 짧고 강한 반응이 먼저 끝나며 무게를 남긴다.
  3. **여운 (~0.8초):** 감쇠 스프링 출렁임, 파티클, 숫자 팝업이 천천히 사라진다(단, 다음 입력은 언제든 막지 않고 받는다).

#### 핵심 재료: 이징(Easing)과 스쿼시 앤 스트레치(Squash & Stretch)
- **트윈과 이징:** $\text{value} = a + (b - a) \cdot \text{ease}(t / d)$. 입력 반응은 첫 프레임부터 크게 움직여 즉시 반응하고 부드럽게 멈추는 **`ease-out`** 을 주로 쓴다.
- **스쿼시 앤 스트레치 + 감쇠 스프링:** 부딪히면 납작하게, 빠르면 길쭉하게 변형하되 **넓이 보존**($s_y = \frac{1}{s_x}$, 3D는 부피 보존 $1/\sqrt{s_x}$)을 지켜야 쪼그라들지 않고 말랑해 보인다. 되돌림은 감쇠 스프링($a = -k x - c v$, 감쇠비 $\zeta = \frac{c}{2\sqrt{k}}$)으로 처리한다.

#### 이벤트 기반 연출 분리 (`HitFeedback`)
- 규칙은 `Damaged` 이벤트를 발행할 뿐 연출을 모르고, `HitFeedback`은 이를 구독해 연출 상태만 갱신한 뒤 **그릴 때만** 배율과 플래시를 적용한다.

```csharp
public sealed class HitFeedback
{
    public float Stiffness = 300f, Damping = 12f;   // 스프링 튜닝 값
    public float Trauma, Freeze;                    // 흔들림 0..1, 정지 시간
    float _flash, _squash, _squashVel;              // 연출 상태만 가진다
    public void OnHit(Vector2 at, bool killed)      // 이벤트가 부른다
    {
        float power = killed ? 1f : 0.4f;           // 중요도만큼 세게
        _flash = 0.08f;                             // 80ms 흰색
        _squashVel += 8f * power;                   // 스프링을 툭 친다
        Trauma = MathF.Min(1f, Trauma + 0.5f * power);
        Freeze = killed ? 0.09f : 0.04f;            // 히트 스톱
        Particles.Burst(at, count: (int)(24 * power));
    }
    public void Update(float realDt)                // 실제 시간으로 감쇠
    {
        Freeze = MathF.Max(0f, Freeze - realDt);
        _flash = MathF.Max(0f, _flash - realDt);
        float a = -Stiffness * _squash - Damping * _squashVel;
        _squashVel += a * realDt;                   // 감쇠 스프링
        _squash += _squashVel * realDt;
        Trauma = MathF.Max(0f, Trauma - 1.5f * realDt);
    }
    // 그릴 때만 읽는다: 위치·충돌 상자는 그대로
    float S => Math.Clamp(_squash, -0.5f, 0.5f);
    public Vector2 Scale => new(1f + S, 1f / (1f + S));
    public bool Flashing => _flash > 0f;
}
// 연결: enemy.Damaged += feedback.OnHit;
```

#### 레이어별 역할표 & 엔진 대응
| 레이어 | 알려 주는 것 | 흔한 길이 | 조심할 점 |
| :--- | :--- | :--- | :--- |
| **히트 플래시** | 누가 맞았나 | 2–5프레임 (33–80ms) | 큰 면적 번쩍임은 1초 3회 이하(WCAG 2.3.1) |
| **스쿼시·스프링** | 충격의 방향과 세기 | 0.1–0.4초 | 충돌 상자는 건드리지 않음 |
| **히트 스톱** | 타격의 무게 | 2–6프레임 | 길면 끊겨 보임 |
| **화면 흔들림** | 큰 사건 | 0.1–0.5초 | 멀미 유발, 끄기 옵션 필요 |
| **파티클** | 어디서, 얼마나 크게 | 0.2–1초 | 적 탄환 등 판단 정보를 가리지 않게 |
| **효과음** | 확인, 재질 | 첫 프레임에 시작 | 반복 피로 → 피치·샘플 변주 |
| **숫자·UI 팝업** | 얼마나 | 0.5–1초 | 겹치면 못 읽음 |
| **진동 (햅틱)** | 손에 전해지는 충격 | 수십–수백 ms | 끌 수 있게 |

- **엔진 연결:** Unity(`AnimationCurve`, `Particle System`, `Cinemachine Impulse`, `Time.unscaledDeltaTime`), Godot C#(`CreateTween()`, `GpuParticles2D`, `Camera2D.Offset`), Unreal(`Timeline`, `Niagara`, `UCameraShakeBase`, `Force Feedback`, `CustomTimeDilation`).

#### 흔한 함정
- **연출이 규칙/판정을 바꿈:** 흔들림을 월드 위치에 더하거나 스쿼시를 콜라이더에 적용하면 조준·판정이 틀어진다.
- **프레임률 의존 감쇠:** 매 프레임 `x *= 0.9f` 대신 `x *= MathF.Exp(-rate * dt)`처럼 `dt`를 반영한다.
- **기관총 효과 & 입력 차단:** 같은 효과음을 변주 없이 연타하거나, 반응 애니메이션이 끝날 때까지 다음 입력을 막으면 조작감이 망가진다.
- **강약 조절 실패 및 정보 가림:** 모든 타격이 최대 강도면 구분이 안 되고, 파티클이 피해야 할 적 탄환을 덮으면 정보를 지우게 된다.

#### 정리
> **한 줄 요약:** “규칙은 그대로, 반응은 겹겹이. 즉시 알리고, 중요한 만큼만 크게.”

---

## 3. 2D 카메라 (`2D Camera`)

### 3.1 카메라 추적 (`Camera Follow & Smoothing`)
- **난이도:** 입문 | **선수 개념:** 선형 보간
- **핵심 질문:** 고정 카메라와 하드 락의 한계를 넘어, 편안하면서도 앞이 잘 보이는 추적 카메라는 어떤 부품으로 조립하는가?

#### 월드 좌표와 화면 좌표
- 물체는 월드 좌표 $w$에 그대로 있고 카메라 위치 $c$만 바뀐다. 화면 가운데 기준 카메라는 다음 공식으로 그린다(왼쪽 위 기준이면 $+ \frac{V}{2}$ 생략):
  $$s = (w - c) \times z + \frac{V}{2}$$

#### 좋은 추적 카메라의 네 부품: 리드 → 데드존 → 스무딩 → 경계
1. **리드 (Look-Ahead):** `목표 = 플레이어 + 속도 × 리드 시간`. 스무딩만 쓰면 카메라가 늘 뒤처져 앞 시야가 좁아진다. 리드로 진행 방향 앞을 더 비춰 준다(점프 시 출렁임을 막으려면 플랫폼 게임에서는 가로 속도만 넘김).
2. **데드존 (Deadzone):** 화면 가운데 보이지 않는 상자 안에 목표가 있으면 카메라는 움직이지 않고, 상자를 벗어난 초과분(`Excess`)만큼만 따라간다. 플랫폼 게임은 세로를 길게 잡아 일반 점프를 무시한다.
3. **프레임 독립 스무딩 (반감기 Half-Life):** 매 프레임 상수 비율로 보간하면 fps가 높은 기기에서 더 빨리 붙는다. 남은 거리가 절반이 되는 시간 $h$를 써서 `dt`에 따라 비율을 계산한다:
   $$c = \text{lerp}(c, g, 1 - 2^{-\text{dt} / h})$$
   (참고: 리드 없이 반감기 $h$로 등속 이동 $v$를 따라가면 $v \cdot h / \ln 2$만큼 뒤처진다. 리드 시간을 $h / \ln 2$로 두면 이 뒤처짐이 상쇄된다.)
4. **경계 클램핑 (Bounds):** 스무딩 **뒤에** 카메라 중심을 $[\min + \text{half}, \max - \text{half}]$로 잘라 세계 밖이 보이지 않게 한다. 세계가 화면보다 작아 최솟값이 최댓값보다 커지면 `Math.Clamp` 예외를 피하고 가운데에 고정한다.

```csharp
// 반폭 half를 넘은 만큼 (안쪽이면 0)
static float Excess(float offset, float half)
{
    if (offset > half) return offset - half;
    if (offset < -half) return offset + half;
    return 0f;
}

// 작은 세계는 가운데, 아니면 [min + half, max − half]
static float ClampAxis(float v, float min, float max, float half)
{
    if (max - min < half * 2) return (min + max) / 2;
    return Math.Clamp(v, min + half, max - half);
}

public sealed class FollowCamera
{
    public Vector2 Position { get; set; }       // 화면 가운데가 보는 월드 좌표
    public Vector2 ViewSize { get; set; } = new(480, 270);
    public Vector2 DeadZone { get; set; } = new(120, 100);
    public float LeadTime { get; set; } = 0.25f;    // 0.25초 뒤를 미리 본다
    public float HalfLife { get; set; } = 0.15f;    // 남은 거리가 절반이 되는 시간

    public void Update(Vector2 target, Vector2 velocity, float dt,
                       Vector2 min, Vector2 max)  // min·max: 세계 경계
    {
        Vector2 aim = target + velocity * LeadTime;           // 1) 리드
        Vector2 goal = Position + new Vector2(                 // 2) 데드존
            Excess(aim.X - Position.X, DeadZone.X / 2),
            Excess(aim.Y - Position.Y, DeadZone.Y / 2));
        float t = 1f - MathF.Pow(2f, -dt / HalfLife);          // 3) 스무딩
        Vector2 p = Vector2.Lerp(Position, goal, t);
        Position = new Vector2(                                // 4) 경계
            ClampAxis(p.X, min.X, max.X, ViewSize.X / 2),
            ClampAxis(p.Y, min.Y, max.Y, ViewSize.Y / 2));
    }
}
```

#### 흔한 함정
- **상수 비율 lerp:** `Lerp(cam, target, 0.1f)`는 20fps, 60fps, 144fps에서 추적 속도가 완전히 달라진다.
- **업데이트 순서 오류:** 카메라가 플레이어보다 먼저 갱신되면 지난 프레임 위치를 따라가 떨린다. 순서: `입력 → 이동 → 카메라 → 그리기`.
- **고정 간격 물리 그대로 추적 / 픽셀 아트 떨림:** 물리는 50Hz고 화면은 144Hz면 보간된 그리기 위치를 따라가야 하며, 픽셀 아트는 카메라는 실수로 계산하되 그릴 때만 정수 픽셀로 반올림한다.
- **작은 방에서 `Math.Clamp` 예외 & HUD 월드 좌표 그리기:** HUD는 카메라 변환 없이 화면 좌표로 그린다.

#### 정리
> **한 줄 요약:** “조금 앞을 겨누고, 상자를 넘은 만큼만, 반감기로 부드럽게, 세계 안에서.”

---

### 3.2 패럴랙스 스크롤링 (`Parallax Scrolling`)
- **난이도:** 입문 | **선수 개념:** 카메라 추적
- **핵심 질문:** 평평한 2D 그림 몇 장을 겹쳐 어떻게 깊은 공간감과 무한 배경을 만드는가?

#### 속도 비율과 거리 공식
- **원리:** 배경을 여러 레이어로 나누고, 멀리 있는 레이어일수록 카메라 이동량의 작은 비율(`parallax factor`)만 따라 움직이게 한다.
  $$\text{화면 } x = \text{그림 } x - \text{카메라 } x \times \text{비율}$$
- **비율 구간:**
  - `0`: 카메라가 움직여도 고정 (하늘, 해, 달)
  - `0 ~ 1`: 카메라보다 덜 밀리는 배경 (작을수록 멀어 보임)
  - `1`: 플레이어와 발판이 있는 플레이 층
  - `> 1`: 카메라보다 더 빠르게 스쳐 지나가는 전경 (풀, 기둥 — 화면 가장자리에만 어둡게 배치해 시야 방해 최소화)
- **물리적 근원:** 시선 기하학상 $\text{속도 비율} = \frac{1}{\text{거리}}$(플레이 층 거리를 1로 둔 배수)이지만, 2D 게임에서는 보기 좋은 비율을 직접 튜닝한다.

#### 무한 반복 배경 타일링
- 배경 그림 한 장으로 긴 세계를 덮으려면 밀린 거리를 그림 폭으로 나눈 나머지만큼 밀고 화면을 채울 때까지 이어 그린다:
  $$\text{offset} = (\text{카메라} \times \text{비율}) \bmod \text{폭}$$
- C#의 `%` 연산자는 피제수가 음수면 음수 나머지를 반환하므로 `if (offset < 0) offset += tileWidth;` 보정이 필수다.

```csharp
var layers = new List<Layer>
{
    new("하늘", 0.0f),
    new("먼 산", 0.2f),
    new("나무", 0.6f),
    new("땅", 1.0f),
};
const float TileWidth = 512, ViewWidth = 480;
float cameraX = 1000;

foreach (Layer layer in layers)            // 먼 것부터 그린다
{
    Console.Write($"{layer.Name}:");
    float first = Parallax.FirstTileX(cameraX, layer.Ratio, TileWidth);
    for (float x = first; x < ViewWidth; x += TileWidth)
        Console.Write($" {x}");            // 실제 게임에서는 여기서 그린다
    Console.WriteLine();
}

record Layer(string Name, float Ratio);

static class Parallax
{
    // 반복 배경의 첫 장을 그릴 화면 x (0 이하)
    public static float FirstTileX(float cameraX, float ratio, float tileWidth)
    {
        float scroll = cameraX * ratio;      // 레이어가 밀린 거리
        float offset = scroll % tileWidth;   // 한 장 안에서의 위치
        if (offset < 0) offset += tileWidth; // C#의 %는 음수일 수 있다
        return 0 - offset;                   // 왼쪽으로 offset만큼
    }
}
```

#### 변형
- **세로 패럴랙스:** 점프마다 지평선이 출렁이면 어지러우므로 세로 비율은 가로보다 작게 둔다.
- **스스로 흐르는 레이어(구름 등):** 밀린 거리에 `시간 × 속도`를 더한다.
- **픽셀 아트 정수 스냅 / 원근 카메라 활용:** 픽셀 아트는 그리기 직전에 `MathF.Floor`로 정수 스냅하고, Unity·Godot에서 원근 카메라와 실제 z 깊이를 쓰면 자동 패럴랙스가 적용된다(단, 크기도 함께 작아짐).

#### 흔한 함정
- **발판을 배경 레이어에 배치:** 충돌은 월드 좌표인데 그림은 비율만큼 덜 밀려 보이는 자리와 밟히는 자리가 어긋난다. 닿을 수 있는 것은 모두 비율 `1`에 둔다.
- **음수 나머지 누락 / 이음매 불일치 / 깊이 순서 역전:** 먼 레이어가 앞 레이어보다 빨리 흐르면 눈이 거리를 반대로 읽는다.
- **HUD 패럴랙스 적용 / 무분별한 오버드로(Overdraw):** 큰 이미지를 여러 겹 덮어 그리므로 성능 비용 대비 시각 차이를 확인하며 레이어 수를 정한다.

#### 정리
> **한 줄 요약:** “멀수록 덜 따라오게 — 비율 하나가 평평한 그림에 거리를 만든다.”

---

### 3.3 실크송 카메라 연출 실습: 카메라 매니저 설계 (`Silksong Camera Lab: Designing a CameraManager`)
- **난이도:** 입문 | **선수 개념:** 카메라 추적
- **핵심 질문:** 방향 리드, 위·아래 보기, 방 경계, 전투 구역 잠금, 방 넘기, 흔들림이 한 프레임에 어떤 순서로 실행되어야 하며, 각 객체의 책임을 어떻게 나눌까?

#### 6가지 연출 기능과 모형 동작
1. **방향 리드 (`Facing` 기반):** 속도 기반과 달리 멈춰 서도 바라보는 방향(`Facing`)으로 앞(예: 2.5칸)을 비춰 주고, 몸을 돌리면 정해진 속도(예: 초속 6칸)로 부드럽게 넘긴다.
2. **위·아래 보기 (`Look`):** `↑` 키는 벤치 앉기·문 들어가기와 겹치므로, 제자리에서 일정 시간(예: 0.5초) 이상 누르고 있을 때만 `Player`가 판단해 카메라에 `Look(dir)`을 요청한다.
3. **방 경계 (`SetRoom`):** 스무딩 **뒤에** 위치를 방 안으로 잘라 어떤 경우에도 방 밖 빈 곳이 보이지 않게 감춘다.
4. **구역 잠금 (`LockTo` / `Unlock`):** 전투 구역 진입 시 스무딩 **앞에서** 목표를 구역 안으로 자른다(미끄러지듯 구역에 자리 잡음). 구역 높이가 화면과 같으면 세로가 고정되어 점프해도 출렁이지 않는다.
5. **방 넘기 (`SetRoom` + `SnapTo`):** 화면 암전 뒤 플레이어를 순간이동시키고 새 방 경계를 알린 다음 `SnapTo`로 리드·보기를 초기화하고 스무딩 없이 즉시 카메라를 옮긴다.
6. **흔들림 (`Shake` + `ViewPosition`):** 그릴 때만 오프셋을 더해 `Position` 자체는 오염되지 않게 한다.

#### 한 프레임 실행 순서와 책임 분리
- **실행 순서:** `입력 → 이동 → 구역·문 검사 → CameraManager.LateUpdate(dt) → 그리기(ViewPosition)`
  - `LateUpdate` 내부 순서: `1·2. 리드·보기 오프셋 갱신 → 3. 구역 클램프(목표) → 4. 반감기 스무딩 → 5. 방 경계 클램프(위치) → 6. 그릴 때 ViewPosition에 흔들림 합산`.
- **설계 원칙:** `CameraManager.Position`은 `private set`으로 잠그고, 다른 객체는 자신이 아는 사건이 일어났을 때 창구 메서드로 요청만 한다.

| 창구 메서드 | 부르는 쪽 | 호출 시점 |
| :--- | :--- | :--- |
| `Follow(target)` | 게임 시작 코드 | 주인공 생성 시 |
| `Look(dir)` | `Player` | 서서 0.5초 넘게 `↑`/`↓` 유지 시 |
| `LockTo` / `Unlock` | `CameraZone` | 구역 들어온 순간 / 나간 순간 |
| `Shake(amount)` | `Boss`, 공격 판정 | 포효, 큰 타격 순간 |
| `SetRoom`, `SnapTo` | `RoomDoor` | 암전 뒤 도착할 때 |

```csharp
public readonly record struct Area(float Left, float Top,
                                   float Right, float Bottom);
public interface ICameraTarget
{
    Vector2 Position { get; }   // 카메라가 따라갈 점
    int Facing { get; }         // 오른쪽 1, 왼쪽 -1
}

public sealed class CameraManager
{
    public Vector2 Position { get; private set; } // 화면 가운데
    public Vector2 ViewSize { get; } = new(16f, 9f); // 보이는 칸 수
    public float LeadDistance { get; set; } = 2.5f;
    public float LookDistance { get; set; } = 3.5f;
    public float HalfLife { get; set; } = 0.12f;

    ICameraTarget? _target;
    Area _room;
    Area? _zone;
    float _lead, _look, _lookGoal, _trauma, _time;

    public void Follow(ICameraTarget target) => _target = target;
    public void SetRoom(Area room) => _room = room;
    public void LockTo(Area zone) => _zone = zone;
    public void Unlock() => _zone = null;
    public void Look(int dir) => _lookGoal = dir * LookDistance;
    public void Shake(float amount) =>
        _trauma = MathF.Min(1f, _trauma + amount);
    public void SnapTo(Vector2 point)    // 순간이동 직후
    {
        _lead = (_target?.Facing ?? 1) * LeadDistance;
        _look = _lookGoal = 0f;
        Position = Clamp(point + new Vector2(_lead, 0f), _room);
    }

    public void LateUpdate(float dt)
    {
        if (_target is null) return;
        _lead = MoveTowards(_lead, _target.Facing * LeadDistance, 6f * dt);
        _look = MoveTowards(_look, _lookGoal, 8f * dt);

        Vector2 goal = _target.Position + new Vector2(_lead, _look); // 1·2
        if (_zone is Area zone) goal = Clamp(goal, zone);            // 3
        float k = 1f - MathF.Pow(2f, -dt / HalfLife);
        Position = Vector2.Lerp(Position, goal, k);                   // 4
        Position = Clamp(Position, _room);                            // 5

        _time += dt;
        _trauma = MathF.Max(0f, _trauma - 1.2f * dt);
    }

    // 6. 그릴 때만 흔들림을 더한다 — Position은 그대로
    public Vector2 ViewPosition => Position + _trauma * _trauma * 0.5f *
        new Vector2(MathF.Sin(_time * 47f), MathF.Sin(_time * 53f + 1.7f));
}
```

#### 흔한 함정
- **여러 객체가 `Position` 직접 수정:** 한 프레임에 여럿이 덮어쓰면 순서에 따라 결과가 깨진다.
- **순간이동 뒤 `SnapTo` 누락 / 흔들림을 `Position`에 누적:** `SnapTo`가 없으면 카메라가 새 방을 가로질러 미끄러지고, `Position`에 흔들림을 더하면 스무딩에 섞여 어긋난다.
- **구역 잠금 해제 누락 / 겹친 구역 처리 누락:** 겹치는 구역은 스택이나 우선순위로 관리한다.
- **`CameraManager`가 키보드를 직접 읽음:** 문맥(앉기, 문 열기)을 아는 `Player`가 판단해 `Look`을 호출해야 한다.

#### 정리
> **한 줄 요약:** 방향 리드·보기로 목표를 정하고(구역 클램프), 스무딩 후 방 경계로 자르며(흔들림은 뷰에만), 수정 창구는 `CameraManager` 하나로 모은다.

---

### 3.4 방 카메라와 카메라 구역 (`Room Cameras & Camera Zones`)
- **난이도:** 입문 | **선수 개념:** 카메라 추적
- **핵심 질문:** 벽으로 나뉜 레벨에서 옆방과 비밀 공간을 감추고, 방 전환과 방 내부 구역 규칙을 떨림 없이 처리하려면 어떻게 해야 할까?

#### 화면 넘김(Flip-Screen)과 전환 방식
- **화면 넘김:** 세계를 화면 크기(예: 16×9칸) 격자로 나누어 플레이어가 있는 칸 가운데에 고정한다(`젤다의 전설` 등 고전 방식):
  $$i = \lfloor x \div 16 \rfloor, \quad j = \lfloor y \div 9 \rfloor, \quad \text{카메라} = (16i + 8, \, 9j + 4.5)$$
- **세 가지 전환 방식 (전환 중에는 게임 갱신을 멈춘다!):**
  - **즉시 (Cut):** 0초 전환. 캐릭터가 화면 끝에서 반대 끝으로 튀어 시선이 흩어진다.
  - **스크롤 (Scroll):** 두 화면이 이어진 느낌을 주며 일정 시간(예: 0.4~0.5초) 이징으로 이동.
  - **암전 (Fade):** 순간이동과 로딩 시간을 가린다. 전환 중 게임이 돌면 플레이어가 보이지 않는 가시를 밟으므로 전환 중에는 갱신을 정지한다.

#### 방 경계 고정과 방 사이 전환
- 방 경계(`cx = clamp(x, L + halfW, R - halfW)`)는 스무딩 뒤에 자르고, 방이 화면보다 작으면 가운데 고정한다.
- **방 넘을 때 튐 방지:** 방 경계만 새 방으로 바꾸면 스무딩 뒤 클램프가 한 프레임에 카메라를 새 방으로 확 튀게 한다(예: 16칸 점프). 따라서 넘는 순간 **새 방 기준 도착 자리를 먼저 구하고(`_to = ClampTo(p, next)`), 게임을 멈춘 채 이징(`smoothstep`)으로 `_from → _to`를 스크롤**해야 한다.

#### 카메라 구역(Camera Zone) · 우선순위 · 히스테리시스
- **카메라 구역:** 방 안에 놓인 사각형과 규칙(`LockY` 축 잠금, `Offset` 오프셋, `Confine` 가두기) 묶음.
- **겹친 구역 선택:** 목록 순서에 의존하면 레벨 편집 시 동작이 바뀐다. `Priority`가 높은 것을 고르고, 같으면 현재 구역(`_zone`)을 유지한다.
- **히스테리시스(Hysteresis):** 구역 경계 위에서 머뭇거릴 때 카메라가 왔다 갔다 떨리지 않게 **들어갈 때는 원래 경계, 나갈 때는 여유 폭(`margin`)만큼 넓힌 경계**를 검사한다(또는 최소 유지 시간 적용).

```csharp
public sealed record CameraZone(
    Area Area, int Priority,
    float? LockY = null,             // 축 잠금
    Vector2 Offset = default,        // 더 보여 줄 쪽
    bool Confine = false);           // 구역 안에 가두기

// Area 안 — 지금 구역이면 margin만큼 넓혀 검사
public bool Contains(Vector2 p, float margin = 0f) =>
    p.X >= Left - margin && p.X <= Right + margin &&
    p.Y >= Top - margin && p.Y <= Bottom + margin;

public sealed class RoomCamera
{
    public Vector2 Position { get; private set; }      // 화면 가운데
    public float HalfLife { get; set; } = 0.12f;
    public float Margin { get; set; } = 0.6f;           // 나갈 때 여유 폭
    public Area Room { get; set; }                      // 지금 방
    public List<CameraZone> Zones { get; } = new();
    CameraZone? _zone;
    public void LateUpdate(Vector2 player, float dt)
    {
        _zone = Zones
            .Where(z => z.Area.Contains(player, z == _zone ? Margin : 0f))
            .OrderByDescending(z => z.Priority)
            .ThenByDescending(z => z == _zone)          // 같으면 지금 것
            .FirstOrDefault();
        Vector2 goal = player + (_zone?.Offset ?? Vector2.Zero);
        if (_zone?.LockY is float y) goal.Y = y;          // 축 잠금
        if (_zone is { Confine: true } zone)              // 가두기
            goal = ClampTo(goal, zone.Area);
        float k = 1f - MathF.Pow(2f, -dt / HalfLife);
        Position = ClampTo(Vector2.Lerp(Position, goal, k), Room);
    }
}
```

#### 흔한 함정
- **경계 위 왕복 / 전환 중 게임 진행 / 방 경계만 변경해 튐 발생.**
- **구역 판정에 카메라 위치 사용:** 구역이 카메라를 옮기고 옮겨진 카메라 때문에 구역을 벗어나는 피드백 루프가 생긴다. 반드시 **따라갈 점(플레이어)** 으로 판정한다.
- **목록 순서로 구역 선택 / 화면보다 작은 방에서 `Math.Clamp` 예외.**

#### 정리
> **한 줄 요약:** “화면은 방 단위로, 넘을 때는 도착 자리부터, 구역은 우선순위와 두 문턱으로.”

---

### 3.5 플랫폼 스냅과 수직 추적 (`Platform Snapping & Vertical Tracking`)
- **난이도:** 입문 | **선수 개념:** 카메라 추적, 점프 설계
- **핵심 질문:** 점프할 때마다 화면이 위아래로 출렁이지 않게 하면서, 계단 오르기와 깊은 낙하를 어떻게 모두 놓치지 않을까?

#### 기준선(Baseline)과 세로 데드존과의 차이
- **세로 데드존**은 상자를 넘은 만큼만 따라가므로 멈추는 화면 높이가 직전 움직임에 따라 매번 달라진다(예: 계단을 오른 뒤 캐릭터가 화면 위쪽에 붙어 앞이 안 보임).
- **플랫폼 스냅(Platform Snapping, 예: 슈퍼 마리오 월드):**
  - 땅에 서 있을 때만 `기준선 = 발 높이`를 갱신한다.
  - 공중에 뜬 동안(일반 점프)에는 기준선을 그대로 두므로 화면이 꿈쩍하지 않는다.
  - 새 발판에 착지하면 그 발판이 항상 화면 위에서 같은 높이 $F$(예: 화면 높이 270 중 위에서 190px)에 오도록 스무딩한다($y$는 아래로 증가):
    $$\text{목표 } y = \text{기준선} + \frac{V}{2} - F$$

#### 두 가지 예외: 화면 밖 한계선 · 낙하 추적
1. **위로 솟을 때(화면 밖 한계선):** 스프링이나 높은 점프로 화면 밖으로 나가려 하면, 스무딩 **뒤** 위치(방 경계보다는 앞)에 위·아래 여백 한계선을 걸어 넘은 만큼 즉시 따라간다.
2. **아래로 떨어질 때(낙하 추적):** 턱에서 떨어져 **`!grounded && feet.Y > _baseline`** (기준선 아래로 내려감) 상태가 되면 떨어지는 중으로 판단한다. 반감기를 짧게(예: 0.15초 → 0.05초) 줄이고, 초점을 `발 + 낙하 속도 × 리드`로 옮겨 착지 지점을 미리 보여 준다. (제자리/상승 점프는 기준선 아래로 내려가지 않으므로 이 조건에 걸리지 않는다.)

#### 스냅 반감기 튜닝
- 남은 거리가 5%가 되는 시간은 $h \times \log_2 20 \approx 4.3 h$. 보통 `0.1 ~ 0.25초` 근처를 사용하며, 너무 작으면 덜컥거리고 너무 크면 계단을 오를 때 뒤처진다.

```csharp
public sealed class PlatformCamera
{
    public float Y { get; private set; }         // 화면 가운데의 월드 y
    public float ViewHeight = 270f;              // y는 아래로 증가
    public float FootScreenY = 190f;             // 발판을 둘 화면 높이 F
    public float HalfLife = 0.15f;               // 착지 스냅 반감기
    public float FallHalfLife = 0.05f, FallLead = 0.2f; // 떨어질 때
    public float TopMargin = 40f, BottomMargin = 30f;   // 한계선 여백
    float _baseline;                             // 마지막으로 선 발판 높이

    public void Update(Vector2 feet, Vector2 velocity, bool grounded,
                       float bodyHeight, float dt)
    {
        if (grounded) _baseline = feet.Y;                 // 1) 땅에서만
        bool falling = !grounded && feet.Y > _baseline;   // 2) 기준선 아래
        float focus = falling
            ? feet.Y + MathF.Max(velocity.Y, 0f) * FallLead
            : _baseline;
        float goal = focus + ViewHeight / 2 - FootScreenY; // 3) 목표
        float h = falling ? FallHalfLife : HalfLife;      // 4) 스무딩
        float y = Y + (goal - Y) * (1f - MathF.Pow(2f, -dt / h));
        float half = ViewHeight / 2;                      // 5) 한계선
        y = MathF.Min(y, feet.Y - bodyHeight - TopMargin + half);
        Y = MathF.Max(y, feet.Y + BottomMargin - half);
    }
    // ... SnapTo(feetY): 시작·순간이동 때 _baseline과 Y를 바로 맞춘다
}
```

#### 흔한 함정
- **세로 속도 0을 착지로 오판:** 점프 정점에서 `velocity.Y == 0`을 지나므로, 반드시 충돌 검사가 판정한 `grounded`만 사용한다.
- **`velocity.Y > 0`으로 낙하 추적 발동:** 속도로 판단하면 제자리 점프도 정점 직후부터 낙하 추적이 켜져 화면이 100px 가까이 출렁인다. 기준선보다 아래일 때만 낙하로 본다.
- **한계선을 목표에 걺:** 스무딩 앞의 목표를 자르면 카메라가 따라가는 동안 머리가 화면 밖으로 나간다.
- **사다리/수영/움직이는 발판/순간이동:** 사다리·수영에서는 기준선을 계속 갱신하거나 일반 추적으로 전환하고, 부활·문 이동 시에는 `SnapTo`로 기준선과 `Y`를 한 번에 맞춘다.

#### 정리
> **한 줄 요약:** “공중에선 그대로, 착지하면 발판 높이로, 화면 밖은 안 되고, 떨어질 땐 빨리.”

---

[← 이전: 09. 게임 AI](./09_Game_AI.md) | [라이브러리 홈](./README.md) | [다음: 11. 게임 디자인 →](./11_Game_Design.md)
