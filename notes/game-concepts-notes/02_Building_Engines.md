[← 이전: 01. C# 언어](./01_CSharp_Language.md) | [라이브러리 홈](./README.md) | [다음: 03. 게임 루프 & 아키텍처 →](./03_Game_Loop_Architecture.md)

---

# 02. 엔진 만들기 (`Building Engines`) — 16개 개념

> **분야 설명:** 직접 만든 콘솔 엔진에 기능을 하나씩 더하고 xUnit 자동 테스트를 붙여가며 게임 엔진의 구조를 익히는 단계별 실습 (v0.2.0 → v1.0.0 + 데이터 주도 확장)

---

## 1. 시작 (`Getting Started`)

### 1. 콘솔 엔진 실습 개요: 엔진·테스트·데모 준비 (`Console Engine Lab: Engine, Tests & Demo Setup`)
- **난이도:** 입문 | **버전:** `v0.2.0` → `v0.2.1` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 엔진 담당: 게임 루프 엔진, 일반화 컬렉션
- **핵심 목표:** 3인 협동 실습 콘솔 엔진 `v0.2.0`을 출발점으로 삼아, 엔진 라이브러리(`ConsoleEngine`), 콘솔 데모(`Demo`), xUnit 자동 테스트(`EngineTests`) 3개 프로젝트로 솔루션을 분리하고 `v1.0.0`까지 기능을 한 번에 하나씩 쌓아 올릴 기반을 만든다.

#### 솔루션 구조와 어셈블리 분리
- **`ConsoleEngine` (클래스 라이브러리 / DLL):** 게임 규칙이 하나도 없는 순수 엔진 코드. 다른 어떤 프로젝트도 참조하지 않는다.
- **`Demo` (콘솔 앱):** `ConsoleEngine`을 프로젝트 참조(`ProjectReference`)하여 엔진을 상속해 게임을 돌리고 새 기능을 눈으로 확인한다.
- **`EngineTests` (xUnit 테스트 프로젝트):** `ConsoleEngine`을 참조해 콘솔 창 없이 엔진 클래스만 불러와 예상값과 비교한다.
- **`InternalsVisibleTo`:** `internal`은 같은 프로젝트(어셈블리) 안에서만 보인다. 게임(`Demo`)에는 숨기고 테스트(`EngineTests`)에만 열어야 하는 멤버(`InputState.Add`, `Screen.Present` 등)를 위해 `ConsoleEngine.csproj`에 `<InternalsVisibleTo Include="EngineTests" />`를 추가한다.
  - 단, `Present()`·`Run()`처럼 콘솔 창에 직접 쓰거나 `Console.KeyAvailable`을 읽는 메서드는 테스트 실행기에서 돌리지 않고 콘솔과 떨어진 계산 로직만 테스트한다.

#### 자동 테스트 원칙과 버전 관리 규칙
- **준비-실행-확인(Arrange-Act-Assert) 패턴:** 검사할 객체를 만들고(`Arrange`), 메서드를 호출한 뒤(`Act`), `Assert.Equal(예상, 실제)`로 검증한다(`Assert`). `[Fact]`가 붙은 `public` 메서드 하나가 테스트 하나이며 테스트 클래스도 `public`이어야 한다.
- **테스트가 찾은 첫 버그 (`v0.2.1`):** `new char[height, width]`는 모든 칸을 `char`의 기본값인 널 문자(`'\0'`)로 채우므로, 생성자에서 `Clear()`를 호출하지 않으면 `NewScreen_IsBlank` 테스트가 `Expected: ' ', Actual: '\0'`로 실패한다. 기존 게임에서는 `Run()`이 매 프레임 그리기 전에 `Clear()`를 불러 우연히 가려져 있던 버그다.
- **진행 사이클 & 버전 올리기:** 개념 복습 → 엔진 클래스 구현 → xUnit 테스트 확인 → 데모 적용 → `EngineInfo.Version` 및 `CHANGELOG.md` 갱신. 새 기능 추가는 가운데 자리(`minor`), 버그 수정만 있으면 마지막 자리(`patch`)를 올린다.

#### 대표 코드
```xml
<!-- ConsoleEngine.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <InternalsVisibleTo Include="EngineTests" />
  </ItemGroup>

</Project>
```

```csharp
// ConsoleEngine/EngineInfo.cs
namespace ConsoleEngine;

/// <summary>엔진 정보. 기능을 더할 때마다 Version을 올린다.</summary>
public static class EngineInfo
{
    public const string Version = "0.2.1";
}
```

```csharp
// ConsoleEngine/Screen.cs — 생성자 및 GetChar(테스트용 읽기)
public Screen(int width, int height)
{
    Width = width;
    Height = height;
    _cells = new char[height, width];  // 모든 칸이 '\0'
    Clear();                           // v0.2.1: 처음부터 빈칸 (테스트가 찾은 버그)
}

/// <summary>(x, y)에 그려 둔 글자. 화면 밖이면 공백. (v0.2.1)</summary>
public char GetChar(int x, int y)
{
    if (x < 0 || x >= Width || y < 0 || y >= Height) return ' ';
    return _cells[y, x];
}
```

```csharp
// EngineTests/ScreenTests.cs
using ConsoleEngine;

namespace EngineTests;

public class ScreenTests
{
    [Fact]
    public void Draw_PutsCharAtPosition()
    {
        var screen = new Screen(10, 5);       // 준비 (Arrange)

        screen.Draw(3, 2, '@');               // 실행 (Act)

        Assert.Equal('@', screen.GetChar(3, 2));   // 확인 (Assert)
    }

    [Fact]
    public void NewScreen_IsBlank()
    {
        var screen = new Screen(10, 5);

        Assert.Equal(' ', screen.GetChar(0, 0));
    }

    [Fact]
    public void Draw_OutsideScreen_IsIgnored()
    {
        var screen = new Screen(10, 5);

        screen.Draw(-1, 0, '@');
        screen.Draw(10, 4, '@');

        Assert.Equal(' ', screen.GetChar(0, 0));
        Assert.Equal(' ', screen.GetChar(9, 4));
    }

    [Fact]
    public void DrawText_StopsAtRightEdge()
    {
        var screen = new Screen(5, 1);

        screen.DrawText(3, 0, "ABC");

        Assert.Equal('A', screen.GetChar(3, 0));
        Assert.Equal('B', screen.GetChar(4, 0));
    }

    [Fact]
    public void Clear_ErasesEverything()
    {
        var screen = new Screen(10, 5);
        screen.DrawText(0, 0, "HELLO");

        screen.Clear();

        Assert.Equal(' ', screen.GetChar(0, 0));
    }
}
```

#### 흔한 함정 (주의)
- **`CS0246` — 프로젝트 참조 누락:** `using ConsoleEngine;`만 적고 프로젝트 참조를 추가하지 않으면 네임스페이스를 찾을 수 없다.
- **`xUnit1000` — 테스트 클래스가 `public`이 아님:** xUnit 테스트 클래스와 메서드는 모두 `public`이어야 한다.
- **시작 프로젝트 설정 오류:** 클래스 라이브러리(`ConsoleEngine`)가 시작 프로젝트이면 DLL이라 단독 실행할 수 없다. `Demo`를 시작 프로젝트로 지정해야 한다.
- **실수를 `==`로 비교:** `0.1f`를 10번 더하면 `1.00000012`가 되어 `Assert.Equal(1f, time)`이 실패한다. 부동소수점은 `Assert.Equal(1f, time, 0.0001f)`처럼 허용 오차를 지정한다.
- **테스트에서 `Run()` 호출:** 테스트 실행기에는 콘솔 창이 없어 `Console.KeyAvailable`에서 예외가 발생하거나 무한 루프에 빠진다.
- **타 어셈블리 `internal` 호출 시 오류:** 보호 수준(`CS0122`)이 아니라 정의가 없다는 `CS1061` 오류가 난다.

#### 정리 및 한 줄 요약
- **정리:** `ConsoleEngine`(DLL) · `Demo`(콘솔 앱) · `EngineTests`(xUnit) 3개 프로젝트로 분리하고, `Clear()` 누락 버그를 수정한 `v0.2.1`에서 출발한다. 테스트 이름은 `메서드_상황_기대결과` 형태로 작성한다.
- **한 줄 요약:** “엔진은 라이브러리로, 확인은 테스트로, 보여 주기는 데모로.”

---

## 2. 엔진 뼈대 (`Engine Core`)

### 2. 실제 프레임 시간과 FPS 표시 (`Measured Frame Time & FPS Overlay`) — `v0.3.0`
- **난이도:** 중급 | **버전:** `v0.2.1` → `v0.3.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 콘솔 엔진 실습 개요, 프레임 예산, 델타 타임
- **핵심 목표:** 고정 `0.05`초 대신 `Stopwatch`로 실제 프레임 경과 시간을 측정해 `deltaTime`으로 넘기고, 긴 프레임은 상한(`MaxDeltaTime = 0.1f`)으로 자르며, 링 버퍼(`FrameStats`)로 최근 30프레임의 평균 FPS와 작업 시간을 화면에 표시한다.

#### 문제와 설계: 작업 시간 vs 프레임 시간
- **고정 `dt`의 문제 (`v0.2.1`):** 목표는 20 FPS(`_frameMs = 50ms`)이지만, Windows의 `Thread.Sleep`은 기본적으로 약 `15.6ms` 타이머 단위로 깨어나기 때문에 `Sleep(48)`이 다음 틱인 약 `62.5ms`(16 FPS) 뒤에 깨어난다. `Update`에 고정 `0.05f`를 넘기면 매 프레임 `12.5ms`씩 시간을 잃어 게임 시간 `TIME 60`에 도달하는 데 실제로 `75초`가 걸린다.
- **작업 시간(`work`) vs 프레임 시간(`frame`):**
  - **작업 시간 $W$ (`_workStats`):** 입력 → 갱신 → 렌더링 → `Present()`까지 엔진이 실제로 일한 시간. 프레임 예산(`50ms`) 초과 여부 확인용이다.
  - **프레임 시간 (`_frameStats`):** $W + \text{대기}(Thread.Sleep)$로, 한 프레임 시작부터 다음 프레임 시작까지 걸린 전체 시간. **이 값이 다음 프레임의 `deltaTime`이 된다.**
- **`MaxDeltaTime = 0.1f` 클램핑:** 디버거 중단점 등에서 `2초` 멈췄다 재개할 때 `dt = 2f`가 그대로 들어가면 초당 10칸 떨어지는 돌이 한 번에 20칸 이동해 `(int)rock.Y == Height - 1` 충돌 검사를 건너뛴다(터널링). `0.1f`로 자르면 한 프레임 최대 이동이 `1칸`이라 맨 아래 줄을 반드시 지나며, 10 FPS 미만에서는 순간이동 대신 게임이 느려지는 쪽을 택한다.
- **`FrameStats` 링 버퍼:** `_next = (_next + 1) % _samples.Length`로 오래된 샘플을 덮어쓰며 최근 $N$개(기본 30개)의 `Average`와 `Max`를 구한다. 합계를 나눌 때는 `_samples.Length`가 아니라 채운 개수 `_count`로 나누어야 초기 프레임에서 FPS가 과장되지 않는다.
- **xUnit `[Theory]`·`[InlineData]`와 허용 오차:** 여러 입력 케이스를 하나의 테스트 메서드로 검증하고, `float`는 `Assert.Equal(expected, actual, 0.0001f)`처럼 허용 오차를 둔다.

#### 대표 코드
```csharp
// ConsoleEngine/FrameStats.cs
namespace ConsoleEngine;

/// <summary>최근 샘플 N개(초)의 평균과 최댓값. 프레임 시간 통계에 쓴다. (v0.3.0)</summary>
public class FrameStats
{
    private readonly float[] _samples;
    private int _next;     // 다음에 쓸 자리 (끝까지 가면 0으로 돌아간다)
    private int _count;    // 채운 개수 (최대 _samples.Length)

    public FrameStats(int capacity = 30)
    {
        _samples = new float[capacity];
    }

    public int Count => _count;

    public void Add(float seconds)
    {
        _samples[_next] = seconds;
        _next = (_next + 1) % _samples.Length;   // 가장 오래된 칸을 덮는다
        if (_count < _samples.Length) _count++;
    }

    public float Average
    {
        get
        {
            if (_count == 0) return 0f;
            float sum = 0f;
            for (int i = 0; i < _count; i++) sum += _samples[i];
            return sum / _count;
        }
    }

    public float Max
    {
        get
        {
            float max = 0f;
            for (int i = 0; i < _count; i++)
                if (_samples[i] > max) max = _samples[i];
            return max;
        }
    }
}
```

```csharp
// ConsoleEngine/GameBase.cs — v0.3.0 Run 루프 및 ClampDeltaTime / DrawStats
public const float MaxDeltaTime = 0.1f;

private readonly FrameStats _frameStats = new FrameStats();   // 프레임 전체 (대기 포함)
private readonly FrameStats _workStats = new FrameStats();    // 일한 시간 (대기 빼고)
public bool ShowStats { get; set; }

public void Run()
{
    Console.CursorVisible = false;
    Console.Clear();
    var watch = Stopwatch.StartNew();
    float deltaTime = _frameMs / 1000f;          // 첫 프레임은 목표 시간으로
    while (true)
    {
        while (Console.KeyAvailable)               // ① 입력
            Input(Console.ReadKey(true).Key);
        if (_quitRequested) break;
        Update(deltaTime);                         // ② 갱신
        _screen.Clear();                           // ③ 렌더링
        Render(_screen);
        if (ShowStats) DrawStats(_screen);
        _screen.Present();

        float work = (float)watch.Elapsed.TotalSeconds;
        _workStats.Add(work);
        int wait = _frameMs - (int)(work * 1000f);
        if (wait > 0) Thread.Sleep(wait);          // ④ 대기

        float frame = (float)watch.Elapsed.TotalSeconds;
        watch.Restart();                           // 다음 프레임 재기 시작
        _frameStats.Add(frame);
        deltaTime = ClampDeltaTime(frame);         // 잰 시간을 다음 dt로
    }
    Console.CursorVisible = true;
}

/// <summary>잰 프레임 시간을 0 ~ MaxDeltaTime으로 자른다. (v0.3.0)</summary>
public static float ClampDeltaTime(float seconds)
{
    if (seconds < 0f) return 0f;
    if (seconds > MaxDeltaTime) return MaxDeltaTime;
    return seconds;
}

private void DrawStats(Screen screen)
{
    float average = _frameStats.Average;
    float fps = average > 0f ? 1f / average : 0f;
    string text = $"FPS {fps:0} W {_workStats.Average * 1000f:0.0}ms";
    screen.DrawText(screen.Width - text.Length, 0, text);
}
```

```csharp
// EngineTests/FrameStatsTests.cs
[Fact]
public void WhenFull_OldestSampleIsReplaced()
{
    var stats = new FrameStats(3);
    stats.Add(1f);
    stats.Add(2f);
    stats.Add(3f);
    stats.Add(4f);                      // 1을 덮는다 → 4, 2, 3

    Assert.Equal(3, stats.Count);
    Assert.Equal(3f, stats.Average, 0.0001f);
    Assert.Equal(4f, stats.Max);
}

[Theory]
[InlineData(0.016f, 0.016f)]           // 보통 프레임은 그대로
[InlineData(0.5f, 0.1f)]               // 긴 멈춤은 상한으로
[InlineData(-0.01f, 0f)]               // 음수는 0으로
public void ClampDeltaTime_LimitsRange(float measured, float expected)
{
    Assert.Equal(expected, GameBase.ClampDeltaTime(measured), 0.0001f);
}
```

#### 흔한 함정 (주의)
- **정수 나눗셈으로 `dt`가 항상 `0`:** `watch.ElapsedMilliseconds / 1000`은 `long / int` 정수 나눗셈이라 `54ms`를 재도 `0`이 된다. `/ 1000f` 또는 `Elapsed.TotalSeconds`를 사용한다.
- **`watch.Restart()` 누락:** 경과 시간이 누적되어 `wait`가 음수가 되고 대기가 사라지며 `dt`가 매번 `0.1f`로 고정된다(실측 시 초당 475프레임 폭주, FPS 표시 1).
- **작업 시간(`work`)을 `dt`로 넘김:** 대기(`~60ms`)가 빠져 게임이 실제의 1/30 속도로 기어간다.
- **평균을 배열 길이로 나눔:** `sum / _samples.Length`를 쓰면 30칸이 차기 전까지 평균이 작아져 FPS가 터무니없이 크게 나온다.
- **xUnit 특성 오류:** `[Fact]`에 매개변수를 주면 `xUnit1001`, `[Theory]`에 `[InlineData]`가 없으면 `xUnit1003`, 인수 개수가 안 맞으면 `xUnit1009` 컴파일/분석기 오류가 발생한다.

#### 정리 및 한 줄 요약
- **정리:** `Stopwatch`로 대기 포함 프레임 시간(`frame`)과 작업 시간(`work`)을 구분 측정하고, `ClampDeltaTime`으로 `0 ~ 0.1초` 범위로 제한한다. `FrameStats` 링 버퍼로 평균 FPS와 `W`를 출력하며 테스트는 누적 `11개`가 된다.
- **한 줄 요약:** “목표 시간을 믿지 말고, 흐른 시간을 재서 넘겨라 — 단, 너무 긴 시간은 잘라서.”

---

### 3. 입력 상태와 키 매핑 (`Input State & Key Mapping`) — `v0.4.0`
- **난이도:** 중급 | **버전:** `v0.3.0` → `v0.4.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 실제 프레임 시간과 FPS 표시, 커맨드 패턴
- **핵심 목표:** 게임 코드 안에 박힌 `if (key == ConsoleKey.LeftArrow)` 분기를 떼어내어, 프레임별 입력 기록(`InputState`), 동작 캡슐화(`ICommand`), 키→명령 바인딩 표(`KeyMap`)를 엔진에 도입한다.

#### 문제와 설계: 콘솔 입력의 한계와 커맨드 분리
- **기존 문제 (`v0.3.0`):** 조작 키와 행동이 한 줄에 섞여 있어 재설정(`Rebind`)이 불가능하고, `Update`에서 "이번 프레임에 `R`이 눌렸는가?"를 물을 방법이 없었으며, `Input`이 `abstract`라 키를 안 쓰는 게임도 빈 구현을 강요받았다.
- **콘솔 키 입력의 특성:** `Console.ReadKey`는 키가 눌린 사건만 알려주며 뗀 순간(KeyUp)은 오지 않는다. 길게 누르면 OS의 키 반복(약 0.5초 후 초당 ~30회)이 같은 키를 여러 번 보낸다. 따라서 콘솔 엔진의 `InputState`는 `WasPressed`(한 번이라도 눌렸나)와 `CountPressed`(이번 프레임에 몇 번 들어왔나)만 제공한다.
- **프레임 입력 흐름 (`GameBase.Run`):**
  1. `_keyboard.BeginFrame()`으로 지난 프레임 목록 비움.
  2. `Console.ReadKey(true).Key`로 읽은 키를 먼저 `_keyboard.Add(key)`로 기록 (`internal` 메서드 — `InternalsVisibleTo`로 테스트 가능).
  3. `!_keys.Handle(key)`일 때만 `Input(key)` 호출 (`abstract` → `virtual`로 변경). 묶인 키도 `Keyboard`에는 먼저 기록되므로 `Update`에서 조회 가능하다.
- **테스트 대역 (Test Double):** `EngineTests`는 `Demo`의 `MoveCommand`를 참조할 수 없으므로 `Execute()` 횟수만 세는 가짜 명령 `CountingCommand : ICommand`를 만들어 `KeyMap`을 독립 테스트한다.

#### 대표 코드
```csharp
// ConsoleEngine/ICommand.cs & InputState.cs
namespace ConsoleEngine;

/// <summary>키에 묶을 수 있는 동작 하나. (v0.4.0)</summary>
public interface ICommand
{
    void Execute();
}

/// <summary>이번 프레임에 눌린 키 목록. 엔진이 프레임마다 비우고 채운다. (v0.4.0)</summary>
public class InputState
{
    private readonly List<ConsoleKey> _pressed = new List<ConsoleKey>();

    public bool WasPressed(ConsoleKey key) => _pressed.Contains(key);

    public int CountPressed(ConsoleKey key)
    {
        int count = 0;
        foreach (ConsoleKey k in _pressed)
            if (k == key) count++;
        return count;
    }

    internal void BeginFrame() => _pressed.Clear();
    internal void Add(ConsoleKey key) => _pressed.Add(key);
}
```

```csharp
// ConsoleEngine/KeyMap.cs
namespace ConsoleEngine;

/// <summary>키 → 명령 표. 같은 키를 다시 묶으면 새 명령으로 바뀐다. (v0.4.0)</summary>
public class KeyMap
{
    private readonly Dictionary<ConsoleKey, ICommand> _bindings = new Dictionary<ConsoleKey, ICommand>();

    public void Bind(ConsoleKey key, ICommand command)
    {
        _bindings[key] = command;               // 있으면 바꾸고, 없으면 더한다
    }

    public void Unbind(ConsoleKey key) => _bindings.Remove(key);
    public bool IsBound(ConsoleKey key) => _bindings.ContainsKey(key);

    /// <summary>oldKey에 묶인 명령을 newKey로 옮긴다. 조작 바꾸기.</summary>
    public void Rebind(ConsoleKey oldKey, ConsoleKey newKey)
    {
        if (!_bindings.TryGetValue(oldKey, out ICommand? command)) return;
        _bindings.Remove(oldKey);
        _bindings[newKey] = command;
    }

    /// <summary>key에 묶인 명령이 있으면 실행하고 true, 없으면 false.</summary>
    public bool Handle(ConsoleKey key)
    {
        if (!_bindings.TryGetValue(key, out ICommand? command)) return false;
        command.Execute();
        return true;
    }
}
```

```csharp
// ConsoleEngine/GameBase.cs — v0.4.0 변경 부분
protected InputState Keyboard => _keyboard;
protected KeyMap Keys => _keys;

// Run() 안 ① 입력 단계:
_keyboard.BeginFrame();
while (Console.KeyAvailable)
{
    ConsoleKey key = Console.ReadKey(true).Key;
    _keyboard.Add(key);                    // 기록하고
    if (!_keys.Handle(key)) Input(key);    // 명령이 없으면 Input으로
}

protected virtual void Input(ConsoleKey key) { }
```

```csharp
// Demo/Commands.cs & DodgeGame.cs (Rebind 적용 예)
class MoveCommand : ICommand
{
    private readonly DodgeGame _game;
    private readonly int _dx;

    public MoveCommand(DodgeGame game, int dx) { _game = game; _dx = dx; }
    public void Execute() => _game.MovePlayer(_dx);
}

// DodgeGame 생성자:
Keys.Bind(ConsoleKey.LeftArrow, new MoveCommand(this, -1));
Keys.Bind(ConsoleKey.RightArrow, new MoveCommand(this, +1));

// DodgeGame.SwapControls() — K 키로 ←/→ ↔ A/D 전환:
if (_wasd)
{
    Keys.Rebind(ConsoleKey.A, ConsoleKey.LeftArrow);
    Keys.Rebind(ConsoleKey.D, ConsoleKey.RightArrow);
}
else
{
    Keys.Rebind(ConsoleKey.LeftArrow, ConsoleKey.A);
    Keys.Rebind(ConsoleKey.RightArrow, ConsoleKey.D);
}
_wasd = !_wasd;
```

#### 흔한 함정 (주의)
- **`Bind`에서 `Dictionary.Add` 사용:** 같은 키를 다시 묶는 순간 `ArgumentException`이 발생한다. 인덱서 대입(`_bindings[key] = command`)을 써야 덮어쓰기가 된다.
- **`Handle`에서 인덱서로 꺼내기:** 묶이지 않은 키에서 `KeyNotFoundException`이 난다. `TryGetValue`를 사용한다.
- **`CS8600` 경고:** `out ICommand command` 대신 `out ICommand? command`로 선언해야 nullable 경고가 나지 않는다.
- **`CS0114` — `override` 빠뜨림:** `protected void Input(ConsoleKey key)`처럼 `override`를 빠뜨리면 엔진은 여전히 빈 `virtual Input`을 호출하므로 키 입력이 먹통이 된다.
- **`CS0122` — 명령이 부를 메서드 접근 제한:** `MovePlayer`가 `private`이면 `MoveCommand`에서 호출할 수 없다.
- **묶은 키를 `Input`에서도 검사:** `Handle`이 `true`를 반환한 키는 `Input`으로 넘어가지 않는다.

#### 정리 및 한 줄 요약
- **정리:** `InputState`(BeginFrame·Add·WasPressed·CountPressed), `ICommand`, `KeyMap`(Bind·Unbind·Rebind·Handle)을 추가하고 `GameBase.Input`을 `virtual`로 완화했다. `CountingCommand` 테스트 대역을 포함해 테스트는 누적 `17개`가 된다.
- **한 줄 요약:** “게임은 ‘무엇을 할지’만 만들고, ‘어느 키로’는 표에 맡긴다.”

---

### 4. 장면 관리 (`Scene Management`) — `v0.5.0`
- **난이도:** 중급 | **버전:** `v0.4.0` → `v0.5.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 입력 상태와 키 매핑, 게임 상태와 씬 관리
- **핵심 목표:** `GameState` 열거형과 `if` 분기로 버티던 단일 게임 클래스를 `Scene` 추상 클래스와 `Stack<Scene>` 기반 `SceneManager`로 분리하여, 타이틀·플레이·결과 전환 및 일시정지 겹치기(Overlay)를 구현한다.

#### 문제와 설계: 상태 스택과 지연 전환 요청
- **평면 `enum`의 한계:** `DodgeGame` 안에 `_state`가 있으면 `MovePlayer`, `Update`, `Render`마다 상태 분기를 넣어야 하고, 일시정지처럼 아래 플레이 상태를 유지한 채 위에 화면만 덮는 흐름을 처리하기 어렵다.
- **세 클래스 설계:**
  1. **`Scene` (추상 클래스):** `Enter()`, `Exit()`, `Input(ConsoleKey)`, `Update(float)`, `Render(Screen)` 및 장면 전용 `KeyMap Keys`. 전환 메서드(`ChangeTo`, `PushScene`, `PopScene`, `QuitGame`)는 즉시 실행하지 않고 `internal` 필드(`Request`, `NextScene`)에 요청만 기록한다.
  2. **`SceneManager`:** `Stack<Scene>` 보관. 입력(`HandleKey`)과 갱신(`Update`)은 **맨 위(`Peek`) 장면만** 받고, 그리기(`Render`)는 **`_stack.ToArray()`를 뒤에서부터 순회해 맨 아래 장면부터 위로** 그린다.
  3. **`SceneGame : GameBase`:** `GameBase`와 `SceneManager`를 연결. `QuitRequested || Count == 0`이면 `Quit()`.
- **왜 전환 요청을 프레임 끝(`Update` 뒤)으로 미루는가?**
  - `PlayScene.Update` 한가운데에서 `ChangeTo(new ResultScene(...))`를 불렀을 때 즉시 `Pop()`/`Exit()`를 실행하면, 이미 `Exit()`된 장면의 나머지 코드가 계속 실행되는 버그가 생긴다.
  - 요청만 기록해 두었다가 `top.Update(deltaTime)`이 끝난 직후 `ApplyRequest(top)`에서 지역 변수로 꺼내고 필드를 비운 뒤 `Change`/`Push`/`Pop`을 수행하면, 장면은 항상 자기 `Update`를 안전하게 마친 뒤 내려간다.

#### 대표 코드
```csharp
// ConsoleEngine/Scene.cs
namespace ConsoleEngine;

public abstract class Scene
{
    internal SceneRequest Request;
    internal Scene? NextScene;

    protected KeyMap Keys { get; } = new KeyMap();

    public virtual void Enter() { }
    public virtual void Exit() { }
    public virtual void Input(ConsoleKey key) { }
    public abstract void Update(float deltaTime);
    public abstract void Render(Screen screen);

    protected void ChangeTo(Scene next) { Request = SceneRequest.Change; NextScene = next; }
    protected void PushScene(Scene next) { Request = SceneRequest.Push; NextScene = next; }
    protected void PopScene() { Request = SceneRequest.Pop; NextScene = null; }
    protected void QuitGame() { Request = SceneRequest.Quit; NextScene = null; }

    internal void HandleKey(ConsoleKey key)
    {
        if (!Keys.Handle(key)) Input(key);
    }
}

internal enum SceneRequest { None, Change, Push, Pop, Quit }
```

```csharp
// ConsoleEngine/SceneManager.cs
namespace ConsoleEngine;

public class SceneManager
{
    private readonly Stack<Scene> _stack = new Stack<Scene>();

    public int Count => _stack.Count;
    public Scene? Current => _stack.Count > 0 ? _stack.Peek() : null;
    public bool QuitRequested { get; private set; }

    public void Push(Scene scene)
    {
        _stack.Push(scene);
        scene.Enter();
    }

    public void Pop()
    {
        if (_stack.Count == 0) return;
        _stack.Pop().Exit();
    }

    public void Change(Scene scene)
    {
        Pop();
        Push(scene);
    }

    public void HandleKey(ConsoleKey key) => Current?.HandleKey(key);

    public void Update(float deltaTime)
    {
        Scene? top = Current;
        if (top == null) return;
        top.Update(deltaTime);
        ApplyRequest(top);                 // 입력·갱신 중에 받은 요청을 이제 처리
    }

    public void Render(Screen screen)
    {
        Scene[] scenes = _stack.ToArray();             // [0]이 맨 위
        for (int i = scenes.Length - 1; i >= 0; i--)   // 맨 아래부터 그려야 위 장면이 덮는다
            scenes[i].Render(screen);
    }

    private void ApplyRequest(Scene scene)
    {
        SceneRequest request = scene.Request;
        Scene? next = scene.NextScene;
        scene.Request = SceneRequest.None;
        scene.NextScene = null;
        if (request == SceneRequest.Change && next != null) Change(next);
        else if (request == SceneRequest.Push && next != null) Push(next);
        else if (request == SceneRequest.Pop) Pop();
        else if (request == SceneRequest.Quit) QuitRequested = true;
    }
}
```

```csharp
// ConsoleEngine/SceneGame.cs
namespace ConsoleEngine;

public class SceneGame : GameBase
{
    private readonly SceneManager _scenes = new SceneManager();

    public SceneGame(int width, int height, Scene firstScene, int framesPerSecond = 20)
        : base(width, height, framesPerSecond)
    {
        _scenes.Push(firstScene);
    }

    public SceneManager Scenes => _scenes;

    protected override void Input(ConsoleKey key) => _scenes.HandleKey(key);

    protected override void Update(float deltaTime)
    {
        _scenes.Update(deltaTime);
        if (_scenes.QuitRequested || _scenes.Count == 0) Quit();
    }

    protected override void Render(Screen screen) => _scenes.Render(screen);
}
```

```csharp
// EngineTests/SceneTests.cs — LogScene으로 호출 순서 검증
[Fact]
public void ChangeRequestedInUpdate_HappensAfterUpdate()
{
    var title = new LogScene("Title", _log);
    title.ChangeOnUpdate = new LogScene("Play", _log);
    _scenes.Push(title);
    _log.Clear();

    _scenes.Update(0.05f);

    Assert.Equal(new[] { "Title.Update", "Title.Exit", "Play.Enter" }, _log);
}
```

#### 흔한 함정 (주의)
- **`CS0507` — `protected override Input`:** `GameBase.Input`은 `protected`였지만 `Scene.Input`은 `public`이므로 자식 장면에서 `public override`로 써야 한다.
- **`CS0114` — `override` 누락:** `ResultScene.Input`에서 `override`를 빼면 빈 `Scene.Input`이 불려 키가 먹지 않는다.
- **`ToArray()`를 정방향(`0`부터) 순회:** `[0]`이 맨 위(`PauseScene`)라서 일시정지 상자를 먼저 그리고 `PlayScene`이 그 위를 덮어버린다.
- **일시정지를 `ChangeTo`로 엶:** `PlayScene`이 `Pop(Exit)`되어 돌아갈 곳이 없고 `PopScene()` 시 스택이 비어 게임이 종료된다. 겹치기는 반드시 `PushScene`.
- **`ChangeTo` 뒤 `return` 누락:** 요청만 기록될 뿐 나머지 코드가 계속 실행되므로, 60초 클리어 분기에서 `return`을 빼면 같은 프레임에 돌에 맞을 때 `GAME OVER`로 덮어써진다.

#### 정리 및 한 줄 요약
- **정리:** `Scene`, `SceneManager`, `SceneGame`을 추가하고 데모를 `TitleScene`, `PlayScene`, `PauseScene`, `ResultScene` 4개로 분리했다. `LogScene`으로 호출 순서를 검증하며 테스트는 누적 `23개`가 된다.
- **한 줄 요약:** “장면은 클래스로, 쌓기는 `Stack`으로, 바꾸기는 프레임 끝에.”

---

## 3. 오브젝트와 충돌 (`Objects & Collision`)

### 5. 게임 오브젝트와 컴포넌트 (`Game Objects & Components`) — `v0.6.0`
- **난이도:** 중급 | **버전:** `v0.5.0` → `v0.6.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 장면 관리, 컴포넌트 패턴
- **핵심 목표:** 종류마다 따로 목록과 루프를 두던 방식을 버리고, 이름·위치·부품 목록을 가진 그릇 `GameObject`와 행동을 담당하는 `Component`, 그리고 프레임 경계에서만 안전하게 추가·삭제하는 `World`를 구현한다.

#### 문제와 설계: 순회 중 수정 방지와 내림(`Floor`) 칸 선택
- **기존 문제 (`v0.5.0`):** 돌(`_rocks`) 하나에 필드·생성·이동/제거 루프·그리기 루프가 따로 존재하고 플레이어(`_playerX`)도 별도로 움직였다. 새 오브젝트 종류가 늘 때마다 네 군데를 수정해야 한다.
- **세 클래스와 기본 부품:**
  - **`Component` (추상 클래스):** `public GameObject Owner { get; internal set; } = null!;` (`= null!` 널 포기 연산자로 `CS8618` 경고를 끄고, `AddComponent`가 붙인 뒤에만 사용한다는 약속).
  - **`GameObject`:** `Name`, `X`, `Y`, `IsDestroyed`와 `AddComponent<T>(T)` / `GetComponent<T>()` (`where T : Component` 제약과 `c as T`), `Destroy()`(표시만).
  - **`World : IEnumerable<GameObject>`:** `_objects`와 대기 목록 `_added`를 분리한다. `foreach`로 도는 중에 바로 `Add`하면 `InvalidOperationException: Collection was modified`가 터지기 때문이다.
    - **`World.Update` 3단계 (`v0.6.0`):** ① `_added` 합류 (`AddRange` + `Clear`) → ② `!IsDestroyed`인 오브젝트 갱신 → ③ 뒤에서부터(`i = _objects.Count - 1; i >= 0; i--`) `IsDestroyed` 제거 (`RemoveAt`).
  - **내장 컴포넌트 (`BuiltInComponents.cs`):** `CharRenderer`(위치 내림 후 그리기), `Mover`(`VelocityX/Y * deltaTime` 이동).
- **칸 고르기 — `(int)` vs `MathF.Floor`:** `(int)x`는 0 쪽으로 소수점을 버리므로 `-0.5f`가 `0`이 되어 칸 0만 `-1 < x < 1`(두 칸 너비)이 된다. `(int)MathF.Floor(x)`를 써야 음수 영역에서도 모든 칸 너비가 일정한 1이 된다.
- **`Scene` & `SceneManager` 통합:** `Scene.World` 추가, `Scene.Update`/`Render`를 `abstract` → `virtual`로 완화. `SceneManager.Update`는 장면 `Update` 뒤 `top.World.Update`를 부르고, `Render`는 `World.Render` 뒤 장면 `Render`(HUD)를 그린다.

#### 대표 코드
```csharp
// ConsoleEngine/Component.cs & GameObject.cs
namespace ConsoleEngine;

public abstract class Component
{
    public GameObject Owner { get; internal set; } = null!;
    public virtual void Update(float deltaTime) { }
    public virtual void Render(Screen screen) { }
}

public class GameObject
{
    private readonly List<Component> _components = new List<Component>();

    public GameObject(string name, float x = 0f, float y = 0f)
    {
        Name = name; X = x; Y = y;
    }

    public string Name { get; }
    public float X { get; set; }
    public float Y { get; set; }
    public bool IsDestroyed { get; private set; }

    public T AddComponent<T>(T component) where T : Component
    {
        component.Owner = this;
        _components.Add(component);
        return component;
    }

    public T? GetComponent<T>() where T : Component
    {
        foreach (Component c in _components)
        {
            T? found = c as T;
            if (found != null) return found;
        }
        return null;
    }

    public void Destroy() => IsDestroyed = true;
    internal void Update(float deltaTime) { foreach (Component c in _components) c.Update(deltaTime); }
    internal void Render(Screen screen) { foreach (Component c in _components) c.Render(screen); }
}
```

```csharp
// ConsoleEngine/World.cs
using System.Collections;

namespace ConsoleEngine;

public class World : IEnumerable<GameObject>
{
    private readonly List<GameObject> _objects = new List<GameObject>();
    private readonly List<GameObject> _added = new List<GameObject>();

    public int Count => _objects.Count;

    public GameObject Add(GameObject obj)
    {
        _added.Add(obj);                     // 도는 중에 목록을 바꾸지 않으려고 미뤄 둔다
        return obj;
    }

    public GameObject? Find(string name)
    {
        foreach (GameObject obj in _objects)
            if (obj.Name == name && !obj.IsDestroyed) return obj;
        return null;
    }

    public void Update(float deltaTime)
    {
        _objects.AddRange(_added);                     // ① 새 오브젝트 합류
        _added.Clear();
        foreach (GameObject obj in _objects)           // ② 갱신
            if (!obj.IsDestroyed) obj.Update(deltaTime);
        for (int i = _objects.Count - 1; i >= 0; i--)  // ③ 지운 것 빼기 (뒤에서부터)
            if (_objects[i].IsDestroyed) _objects.RemoveAt(i);
    }

    public void Render(Screen screen)
    {
        foreach (GameObject obj in _objects)
            if (!obj.IsDestroyed) obj.Render(screen);
    }

    public void Clear() { _objects.Clear(); _added.Clear(); }

    public IEnumerator<GameObject> GetEnumerator()
    {
        foreach (GameObject obj in _objects) yield return obj;
    }
    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}
```

```csharp
// ConsoleEngine/BuiltInComponents.cs
public class CharRenderer : Component
{
    public CharRenderer(char glyph) { Glyph = glyph; }
    public char Glyph { get; set; }

    public override void Render(Screen screen)
    {
        // (int)는 0 쪽으로 자르므로 -0.5가 0이 된다. 내림(Floor)이라야 칸이 일정하다
        screen.Draw((int)MathF.Floor(Owner.X), (int)MathF.Floor(Owner.Y), Glyph);
    }
}

public class Mover : Component
{
    public Mover(float velocityX, float velocityY) { VelocityX = velocityX; VelocityY = velocityY; }
    public float VelocityX { get; set; }
    public float VelocityY { get; set; }

    public override void Update(float deltaTime)
    {
        Owner.X += VelocityX * deltaTime;
        Owner.Y += VelocityY * deltaTime;
    }
}
```

#### 흔한 함정 (주의)
- **`CS0413` — `where T : Component` 누락:** `as` 연산자는 참조 형식 제약이 있어야 컴파일된다.
- **`NullReferenceException` — 붙이기 전 호출:** `new Mover(0f, 10f).Update(0.05f)`처럼 `AddComponent` 전에 호출하면 `Owner`가 `null`이다.
- **앞에서부터 `RemoveAt`:** 연속된 `a`, `b`를 지울 때 `0`번을 지우면 `b`가 `0`번으로 당겨지고 인덱스 `i`는 `1`로 넘어가 `b`가 삭제되지 않고 남는다.
- **`DestroyBelow` 누락:** 화면 밖으로 나간 돌은 안 보일 뿐 `World`에 계속 남아 `OBJ` 수와 갱신 비용이 끝없이 증가한다.
- **`Add` 직후 `Count` 조회:** 대기 목록(`_added`)에 들어가므로 다음 `Update`가 돌기 전에는 `Count`에 포함되지 않는다.

#### 정리 및 한 줄 요약
- **정리:** `GameObject`, `Component`, `World`, `CharRenderer`, `Mover`를 추가하고 `Scene`마다 `World`를 두었다. 데모는 `DestroyBelow` 컴포넌트로 화면 밖 돌을 정리하며 테스트는 누적 `30개`가 된다.
- **한 줄 요약:** “오브젝트는 그릇, 행동은 부품, 목록은 프레임 경계에서만 바꾼다.”

---

### 6. 사각형 충돌과 벽 (`Box Collision & Walls`) — `v0.7.0`
- **난이도:** 중급 | **버전:** `v0.6.0` → `v0.7.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 게임 오브젝트와 컴포넌트, AABB 충돌
- **핵심 목표:** 장면이 좌표를 직접 비교하던 손 충돌을 없애고, 반열린 구간 사각형 `Box`, 컴포넌트 `BoxCollider`, 충돌 알림 인터페이스 `ICollisionListener`, 그리고 벽(`IsSolid`) 충돌 시 이동 취소(`UndoMove`)를 엔진에 구현한다.

#### 문제와 설계: 반열린 구간 `[X, Right)`와 이동 취소(`UndoMove`)
- **반열린 구간과 내림 일치:** 콘솔 칸 좌표 `x=2`인 1칸 오브젝트는 `[2, 3)`을 차지한다. 옆 칸 `[3, 4)`와 맞닿아도 겹치지 않으려면 `Overlaps`에서 `<=`가 아니라 **`<` 네 개**를 비교해야 한다. 또한 `BoxCollider.Bounds`는 `CharRenderer`와 똑같이 `MathF.Floor(Owner.X/Y)`로 시작해야 판정과 그려진 칸이 일치한다.
- **벽 응답 — 이동 취소(`UndoMove`) vs MTV 밀어내기:** 1칸 격자에서 1칸씩 움직여 벽에 들어가면 x 침투와 y 침투가 모두 `1`로 동점이라 MTV는 방향을 결정할 수 없다(실측 시 플레이어를 바닥 아래 `<0, 1>`로 밀어냄). 대신 프레임 끝(`Settle()`)에 지난 위치를 `PreviousX`/`PreviousY`로 기억해 두고, `IsSolid` 벽에 겹치면 `UndoMove()`로 되돌린다.
- **`World.Update` 5단계 (`v0.7.0`):**
  1. **합류:** `_added` → `_objects`
  2. **갱신:** 각 오브젝트 `Update`
  3. **충돌 (`Collide`):** `BoxCollider`를 모아 $n(n-1)/2$ 모든 쌍 비교. `IsDestroyed`가 된 것은 건너뛰고, 겹치면 한쪽만 `IsSolid`일 때 반대쪽 `UndoMove()`, 이어서 양쪽에 `NotifyCollision` 호출.
  4. **삭제:** 뒤에서부터 `IsDestroyed` 제거
  5. **기억 (`Settle`):** 충돌까지 끝나 겹치지 않음이 확정된 현재 위치를 `PreviousX/Y`에 저장.

#### 대표 코드
```csharp
// ConsoleEngine/Box.cs
namespace ConsoleEngine;

/// <summary>축 정렬 사각형. 칸 단위 반열린 구간 [X, Right) × [Y, Bottom). (v0.7.0)</summary>
public readonly struct Box
{
    public Box(float x, float y, float width, float height)
    {
        X = x; Y = y; Width = width; Height = height;
    }

    public float X { get; }
    public float Y { get; }
    public float Width { get; }
    public float Height { get; }
    public float Right => X + Width;
    public float Bottom => Y + Height;

    /// <summary>겹치면 true. 옆 칸에 맞닿기만 한 것은 겹침이 아니다 (&lt; 비교).</summary>
    public bool Overlaps(Box other)
    {
        return X < other.Right && other.X < Right
            && Y < other.Bottom && other.Y < Bottom;
    }
}
```

```csharp
// ConsoleEngine/BoxCollider.cs
namespace ConsoleEngine;

public class BoxCollider : Component
{
    public BoxCollider(int width = 1, int height = 1) { Width = width; Height = height; }

    public int Width { get; set; }
    public int Height { get; set; }
    public bool IsSolid { get; set; }

    public Box Bounds => new Box(MathF.Floor(Owner.X), MathF.Floor(Owner.Y), Width, Height);
}

public interface ICollisionListener
{
    void OnCollision(GameObject other);
}
```

```csharp
// ConsoleEngine/World.cs — Collide & 5단계 Update
public void Update(float deltaTime)
{
    _objects.AddRange(_added);                     // ① 새 오브젝트 합류
    _added.Clear();
    foreach (GameObject obj in _objects)           // ② 갱신
        if (!obj.IsDestroyed) obj.Update(deltaTime);
    Collide();                                     // ③ 충돌 (v0.7.0)
    for (int i = _objects.Count - 1; i >= 0; i--)  // ④ 지운 것 빼기 (뒤에서부터)
        if (_objects[i].IsDestroyed) _objects.RemoveAt(i);
    foreach (GameObject obj in _objects) obj.Settle();   // ⑤ 이번 위치를 기억
}

private void Collide()
{
    _colliders.Clear();
    foreach (GameObject obj in _objects)
    {
        if (obj.IsDestroyed) continue;
        BoxCollider? collider = obj.GetComponent<BoxCollider>();
        if (collider != null) _colliders.Add(collider);
    }
    for (int i = 0; i < _colliders.Count; i++)
    {
        for (int j = i + 1; j < _colliders.Count; j++)
        {
            BoxCollider a = _colliders[i];
            BoxCollider b = _colliders[j];
            if (a.Owner.IsDestroyed || b.Owner.IsDestroyed) continue;
            if (!a.Bounds.Overlaps(b.Bounds)) continue;
            if (a.IsSolid && !b.IsSolid) b.Owner.UndoMove();
            if (b.IsSolid && !a.IsSolid) a.Owner.UndoMove();
            a.Owner.NotifyCollision(b.Owner);
            b.Owner.NotifyCollision(a.Owner);
        }
    }
}
```

```csharp
// Demo/Hits.cs — 게임 쪽 충돌 반응
class PlayerHit : Component, ICollisionListener
{
    private readonly PlayScene _scene;
    public PlayerHit(PlayScene scene) => _scene = scene;
    public void OnCollision(GameObject other)
    {
        if (other.Name == "rock") _scene.GameOver();
    }
}

class RockHit : Component, ICollisionListener
{
    public void OnCollision(GameObject other)
    {
        if (other.Name == "wall") Owner.Destroy();
    }
}
```

#### 흔한 함정 (주의)
- **`<` 대신 `<=` 사용:** 옆 칸에 서기만 해도 벽에 막히고 대각선 스침에도 게임 오버가 된다.
- **`Bounds`에서 `MathF.Floor` 누락:** `y = 18.6`인 돌이 18행에 그려져 있는데 19행 플레이어가 맞는 현상이 생긴다.
- **`Settle()`을 `Collide()` 앞에 둠 / 빠뜨림:** 앞에 두면 현재 위치를 덮어써 벽을 통과하고, 아예 빠뜨리면 생성자 초기 위치로 순간이동한다.
- **`ICollisionListener` 인터페이스 구현 누락 or `CS0535`·`CS0737`:** 인터페이스 선언을 클래스 목록에 빠뜨리면 `c as ICollisionListener`가 `null`이 되어 알림이 오지 않고, `public`을 빠뜨리면 `CS0737` 오류가 난다.
- **충돌 상자 없이 리스너만 부착:** `BoxCollider`가 없으면 `Collide()` 수집 대상에서 빠져 오류 없이 무적이 된다.

#### 정리 및 한 줄 요약
- **정리:** `readonly struct Box`, `BoxCollider`, `ICollisionListener`, `GameObject`의 `PreviousX/Y`·`UndoMove`·`Settle`을 추가하고 데모에 기둥 2개(`#`)를 세웠다. 테스트는 누적 `36개`가 된다.
- **한 줄 요약:** “찾기는 `World`가, 할 일은 컴포넌트가, 벽에 막히면 왔던 칸으로.”

---

### 7. 기본 도형 샘플: 네 방향 피하기 (`Basic Shapes Sample: Four-Way Dodge`)
- **난이도:** 중급 | **버전:** 엔진 `v0.7.0` 응용 (`.NET 9`) | **실습 환경:** Visual Studio 2022 · .NET 9
- **선수 개념:** 사각형 충돌과 벽, 게임 오브젝트와 컴포넌트
- **핵심 목표:** 엔진 `v0.7.0` 코드는 한 줄도 고치지 않고 복사본(`net9.0` 타겟 변경)만 참조하여, 게임 프로젝트 `ShapeDodge` 안에서 여러 칸 문자 도형 `Shape`, `ShapeRenderer`, 2단계 충돌 판정(바깥 사각형 → 채운 칸), 네 변 생성 및 화면 밖 삭제를 구현한다.

#### 설계: 두 단계 판정과 네 변 생성/삭제
- **두 단계 충돌 판정 (광역 → 정밀):**
  - 엔진의 `World`는 오브젝트당 `BoxCollider(shape.Width, shape.Height)` 하나(바깥 사각형)만 검사해 `OnCollision`을 보낸다.
  - `LBlock`(`3×3`, 채운 칸 5개)이나 `Player`(`"<@>"`, `"^ ^"` — 아래 가운데 빈칸)처럼 빈 모서리/틈이 있는 모양은 바깥 사각형만 겹쳐도 `OnCollision`이 온다.
  - 따라서 `PlayerHit.OnCollision`은 바깥 사각형으로 걸러진 후보에 대해서만 `Shape.CellsOverlap`으로 실제 채워진 칸(`row[x] != ' '`)이 겹치는지 한 번 더 확인한다.
- **네 변 생성 및 완전 이탈 후 삭제:**
  - 위(`Y = -h`), 아래(`Y = H`), 왼쪽(`X = -w`), 오른쪽(`X = W`) 바로 바깥에서 태어나 화면 안으로 밀려 들어온다.
  - `DestroyOutside`는 `Owner.X > Arena.Width + 1 || Owner.X + _width < -1 || ...`처럼 **반대편으로 완전히 나간 뒤 1칸 여유**를 두고 지워야 태어난 자리(바깥)에서 즉시 삭제되지 않는다.
- **콘솔 글꼴/비율 보정 & 터널링 한계:**
  - 콘솔 칸은 세로가 가로의 약 2배이므로 가로 속도와 가로 이동 걸음을 `2배`(`AspectX = 2f`, 좌우 2칸 이동)로 맞춘다.
  - 한 프레임 최대 이동 거리(`속도 × 0.1초`) $\le \text{두께 합} - 1$칸이어야 건너뛰지 않는다(가로 최대 24, 세로 최대 12칸/초로 안전 범위 유지).
  - 한국어 콘솔 글꼴에서 백슬래시(`\`)는 `₩`로 보이므로 도형 문자열에 쓰지 않는다.

#### 대표 코드
```csharp
// ShapeDodge/Shape.cs
class Shape
{
    private readonly string[] _rows;

    public Shape(string[] rows)
    {
        _rows = rows;
        Height = rows.Length;
        int width = 0;
        foreach (string row in rows)
            if (row.Length > width) width = row.Length;
        Width = width;                     // 가장 긴 줄 = 바깥 사각형의 너비
    }

    public int Width { get; }
    public int Height { get; }

    public bool IsFilled(int x, int y)
    {
        if (y < 0 || y >= Height) return false;
        string row = _rows[y];
        if (x < 0 || x >= row.Length) return false;
        return row[x] != ' ';
    }

    public char GetChar(int x, int y) => _rows[y][x];

    /// <summary>두 모양을 각자의 왼쪽 위 칸에 놓았을 때, 채워진 칸이 하나라도 겹치면 true.</summary>
    public static bool CellsOverlap(Shape a, int ax, int ay, Shape b, int bx, int by)
    {
        for (int y = 0; y < a.Height; y++)
            for (int x = 0; x < a.Width; x++)
                if (a.IsFilled(x, y) && b.IsFilled(ax + x - bx, ay + y - by)) return true;
        return false;
    }
}
```

```csharp
// ShapeDodge/Components.cs — ShapeRenderer, DestroyOutside, PlayerHit
class ShapeRenderer : Component
{
    public ShapeRenderer(Shape shape) => Shape = shape;
    public Shape Shape { get; }

    public override void Render(Screen screen)
    {
        int left = (int)MathF.Floor(Owner.X);
        int top = (int)MathF.Floor(Owner.Y);
        for (int y = 0; y < Shape.Height; y++)
            for (int x = 0; x < Shape.Width; x++)
                if (Shape.IsFilled(x, y)) screen.Draw(left + x, top + y, Shape.GetChar(x, y));
    }
}

class DestroyOutside : Component
{
    private readonly int _width, _height;
    public DestroyOutside(int width, int height) { _width = width; _height = height; }

    public override void Update(float deltaTime)
    {
        if (Owner.X > Arena.Width + 1 || Owner.X + _width < -1
            || Owner.Y > Arena.Height + 1 || Owner.Y + _height < -1)
            Owner.Destroy();
    }
}

class PlayerHit : Component, ICollisionListener
{
    private readonly PlayScene _scene;
    public PlayerHit(PlayScene scene) => _scene = scene;

    public void OnCollision(GameObject other)
    {
        if (other.Name != "obstacle") return;
        ShapeRenderer? mine = Owner.GetComponent<ShapeRenderer>();
        ShapeRenderer? theirs = other.GetComponent<ShapeRenderer>();
        if (mine == null || theirs == null) return;
        if (Shape.CellsOverlap(mine.Shape, Cell(Owner.X), Cell(Owner.Y),
                               theirs.Shape, Cell(other.X), Cell(other.Y)))
            _scene.GameOver();
    }

    private static int Cell(float value) => (int)MathF.Floor(value);
}
```

#### 흔한 함정 (주의)
- **`NU1201` · `NETSDK1045` — 타겟 프레임워크 불일치:** `.NET 9` 앱은 `.NET 10` 라이브러리를 참조할 수 없다. 복사한 `ConsoleEngine.csproj`의 `<TargetFramework>`를 `net9.0`으로 낮춘다.
- **`CS0122` — 테스트가 `internal` 게임 클래스를 못 봄:** `ShapeDodge.csproj`에 `<InternalsVisibleTo Include="ShapeDodge.Tests" />`를 추가한다.
- **"화면 밖이면 바로 지움":** `Owner.X < 0 || Owner.X >= Arena.Width`로 조건을 짜면 위·왼쪽 바깥에서 태어난 도형은 즉시 지워지고, 오른쪽·아래에서 온 도형은 반대편 가장자리에 닿자마자 통째로 증발한다.
- **상자 충돌만 믿고 게임 오버:** `CellsOverlap`을 생략하면 빈칸에 스쳐도 죽는다(`PoleInPlayersGap_BoxesOverlap_NoHit` 테스트가 이를 검증).

#### 정리 및 한 줄 요약
- **정리:** 엔진 `v0.7.0` 수정 없이 `Shape`, `Shapes`, `ShapeRenderer`, `DestroyOutside`, `PlayerHit`을 게임 프로젝트에 추가해 네 방향 회피 게임과 `SpawnEnabled = false` 기반 결정적 테스트 9개를 완성했다.
- **한 줄 요약:** “상자는 바깥 사각형으로 고르고, 맞았는지는 칸으로, 태어나는 곳은 화면 바로 바깥.”

---

### 8. 오브젝트 풀 (`Object Pooling`) — `v0.8.0`
- **난이도:** 중급 | **버전:** `v0.7.0` → `v0.8.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 사각형 충돌과 벽, 오브젝트 풀링
- **핵심 목표:** 매번 `new`와 GC 쓰레기를 만들던 돌을 `Stack<T>` 기반 `Pool<T>`에서 대여·재사용하고, `World`가 오브젝트를 뺄 때 `ReturnToPool`을 통해 자동으로 풀에 반납하며, 꺼낼 때(`Revive`) 상태를 처음으로 되돌린다.

#### 문제와 설계: 풀 대여·자동 반납·상태 초기화
- **측정 배경:** 60초 한 판 동안 동시 돌 개수는 `6~7개`뿐인데 `172~192개`(돌당 `392바이트`, 총 `67~75KB`)를 매번 새로 할당하고 있었다. 게다가 `v1.0.0` 파티클까지 붙이면 할당량이 급증한다.
- **`Pool<T> where T : class`:**
  - `Stack<T> _free`로 쉬는 객체를 관리한다(후입선출, 꺼내기/반납 모두 맨 위만 건드림).
  - `Get()`: 비었으면 `null`을 반환한다(호출부에서 `_rockPool.Get() ?? CreateRock()` 형태로 생성 책임을 가짐). `where T : class` 제약 덕분에 `T?`로 `null` 반환 가능.
  - `Release(T item)`: `_free.Contains(item)`으로 이중 반납을 무시한다(돌 6~7개처럼 작은 풀에서는 $O(n)$ 검색이 무방).
- **생명 주기 훅 (`Component` & `GameObject` & `World`):**
  - `Component`에 `virtual OnRemoved()`, `virtual Reset()` 추가.
  - `GameObject.Revive(float x, float y)`: `IsDestroyed = false`, `X/Y`뿐 아니라 **`PreviousX/Y`까지 새 위치로 갱신**하고 모든 컴포넌트의 `Reset()`을 호출한다. (`PreviousX/Y`를 갱신하지 않으면 새 생애에서 벽에 부딪혔을 때 옛 생애의 마지막 위치로 순간이동함!)
  - `World.Update` ④ 삭제 단계에서 `_objects.RemoveAt(i)` 직후 `obj.NotifyRemoved()` 호출. `ReturnToPool : Component`가 `OnRemoved()`에서 `_pool.Release(Owner)`를 실행하므로, 기둥 충돌이든 화면 밖 이탈이든 어느 경로로 `Destroy()`되더라도 한곳에서 자동 반납된다(단, `World.Clear()`는 알림 없이 비움).
- **필요한 풀 크기:** $\text{풀 크기} \approx \text{생성 속도} \times \text{수명}$ (예: 초당 $1/0.3$개 × 2초 $\approx 7$개에서 `NEW`가 멈춤).

#### 대표 코드
```csharp
// ConsoleEngine/Pool.cs
namespace ConsoleEngine;

public class Pool<T> where T : class
{
    private readonly Stack<T> _free = new Stack<T>();

    public int FreeCount => _free.Count;
    public int ReuseCount { get; private set; }

    public T? Get()
    {
        if (_free.Count == 0) return null;
        ReuseCount++;
        return _free.Pop();
    }

    public void Release(T item)
    {
        if (_free.Contains(item)) return;    // 이중 반납 방지
        _free.Push(item);
    }
}

public class ReturnToPool : Component
{
    private readonly Pool<GameObject> _pool;
    public ReturnToPool(Pool<GameObject> pool) => _pool = pool;
    public override void OnRemoved() => _pool.Release(Owner);
}
```

```csharp
// ConsoleEngine/GameObject.cs — Revive & NotifyRemoved
public void Revive(float x, float y)
{
    IsDestroyed = false;
    X = x;
    Y = y;
    PreviousX = x;
    PreviousY = y;
    foreach (Component c in _components) c.Reset();
}

internal void NotifyRemoved()
{
    foreach (Component c in _components) c.OnRemoved();
}
```

```csharp
// Demo/PlayScene.cs — SpawnRock / CreateRock
private void SpawnRock(int x)
{
    GameObject rock = _rockPool.Get() ?? CreateRock();   // 쉬는 돌이 없을 때만 new
    rock.Revive(x, 0);
    World.Add(rock);
}

private GameObject CreateRock()
{
    _created++;
    var rock = new GameObject("rock");
    rock.AddComponent(new CharRenderer('*'));
    rock.AddComponent(new Mover(0f, RockSpeed));
    rock.AddComponent(new DestroyBelow(Arena.Height));
    rock.AddComponent(new BoxCollider());
    rock.AddComponent(new RockHit());
    rock.AddComponent(new ReturnToPool(_rockPool));      // 빠질 때 풀로
    return rock;
}
```

#### 흔한 함정 (주의)
- **`Reset()` 누락 — 지난 생의 흔적:** `Lifetime` 컴포넌트의 `_age`를 `Reset()`에서 `0f`로 돌리지 않으면, 2초 살고 반납된 객체가 다시 꺼내자마자 첫 프레임에 즉시 `Destroy()`된다.
- **이중 반납 & 반납 후 참조 보유:** `Contains` 검사가 없으면 같은 객체가 스택에 두 번 들어가 두 개로 쓰이며(한 프레임에 2배 이동), 반납한 뒤에도 `lastRock` 참조를 쥐고 `Destroy()`하면 새 생애의 엉뚱한 돌이 사라진다.
- **`CreateRock()` 안에 `World.Add` 남기기:** `SpawnRock`에서도 `Add`하므로 새 돌만 `World`에 두 번 들어가 2배 속도로 떨어진다.
- **`CS0114` — `OnRemoved`에서 `override` 누락:** `World`가 부모의 빈 메서드를 불러 풀이 영원히 비게 된다.

#### 정리 및 한 줄 요약
- **정리:** `Pool<T>`, `ReturnToPool`, `Component.OnRemoved/Reset`, `GameObject.Revive`, `World`의 `NotifyRemoved`를 구현했다. 데모 HUD에 `NEW`·`REUSE`가 표시되며 테스트는 누적 `42개`가 된다.
- **한 줄 요약:** “만들지 말고 꺼내 쓰고, 꺼낼 때는 처음처럼.”

---

## 4. 화면 표현 (`Presentation`)

### 9. 레이어와 색 (`Layers & Colors`) — `v0.9.0`
- **난이도:** 중급 | **버전:** `v0.8.0` → `v0.9.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 오브젝트 풀, 깊이 버퍼
- **핵심 목표:** `Screen`이 칸마다 글자(`_cells`)뿐 아니라 글자색(`_colors`)과 레이어(`_layers`)를 기억하게 해 그리는 순서와 무관하게 위아래가 정해지도록 하고, `Present()` 시 공백이 아닌 칸에서 색이 바뀔 때만 `Console.ForegroundColor`를 변경해 출력 비용을 줄인다.

#### 설계: 레이어 버퍼와 색 변경 최적화
- **레이어 버퍼 (깊이 버퍼 응용):**
  - `Screen`에 `_colors = new ConsoleColor[height, width]`와 `_layers = new int[height, width]`를 추가한다.
  - `Clear()`는 모든 칸을 `' '`, `DefaultColor`(`ConsoleColor.Gray`), **`int.MinValue`**로 초기화한다(음수 레이어도 그릴 수 있도록).
  - `Draw(x, y, c, color = DefaultColor, layer = 0)`: `if (layer < _layers[y, x]) return;` — 낮은 레이어는 높은 레이어를 덮지 못하며, **같은 레이어일 때는 나중에 그린 쪽이 이긴다**(화가 알고리즘).
  - 기본값 매개변수에 쓰이는 `DefaultColor`는 컴파일 타임 상수여야 하므로 `const`로 선언한다(`static readonly` 불가 → `CS1736`).
- **출력 비용 줄이기 (`Walk(bool output)`):**
  - 30×20 화면에서 칸마다 색을 바꾸면 한 프레임에 `600번` 콘솔 상태를 변경한다.
  - `Walk`로 버퍼를 왼쪽 위부터 훑으면서 `StringBuilder _frame`에 글자를 모으다가, **`c != ' ' && color != current`**일 때만 지금까지 모은 문자열을 `Console.Write`하고 `ForegroundColor`를 바꾼다. 공백(`' '`)은 어느 색으로 찍어도 똑같으므로 색을 바꾸지 않는다.
  - `CountColorChanges()`는 `Walk(false)`를 호출해 콘솔 출력 없이 테스트 가능하며, `Present()`는 `Walk(true)` 후 `Console.ResetColor()`로 원래 색을 복원한다.
- **데모 레이어 표:** `0`(타이틀/결과) → `1`(돌 `*` Yellow, 기둥 `#` DarkGray) → `2`(플레이어 `@` Cyan) → `10`(HUD) → `20`(일시정지 상자) → `int.MaxValue`(엔진 FPS 오버레이 DarkGray). 번호 사이를 띄워 두면 나중에 파티클(`5`) 등을 끼워 넣기 쉽다.

#### 대표 코드
```csharp
// ConsoleEngine/Screen.cs — v0.9.0 핵심 추가/수정
public const ConsoleColor DefaultColor = ConsoleColor.Gray;

private readonly ConsoleColor[,] _colors;
private readonly int[,] _layers;

public void Clear()
{
    for (int y = 0; y < Height; y++)
    {
        for (int x = 0; x < Width; x++)
        {
            _cells[y, x] = ' ';
            _colors[y, x] = DefaultColor;
            _layers[y, x] = int.MinValue;   // 어떤 레이어든 그릴 수 있게
        }
    }
}

public void Draw(int x, int y, char c, ConsoleColor color = DefaultColor, int layer = 0)
{
    if (x < 0 || x >= Width || y < 0 || y >= Height) return;
    if (layer < _layers[y, x]) return;                         // 낮은 레이어는 못 덮는다
    _cells[y, x] = c;
    _colors[y, x] = color;
    _layers[y, x] = layer;
}

public void DrawText(int x, int y, string text, ConsoleColor color = DefaultColor, int layer = 0)
{
    for (int i = 0; i < text.Length; i++) Draw(x + i, y, text[i], color, layer);
}

private int Walk(bool output)
{
    int changes = 0;
    ConsoleColor current = DefaultColor;
    if (output) Console.ForegroundColor = current;
    _frame.Clear();
    for (int y = 0; y < Height; y++)
    {
        for (int x = 0; x < Width; x++)
        {
            char c = _cells[y, x];
            ConsoleColor color = _colors[y, x];
            if (c != ' ' && color != current)
            {
                changes++;
                current = color;
                if (output)
                {
                    Console.Write(_frame.ToString());
                    _frame.Clear();
                    Console.ForegroundColor = color;
                }
            }
            _frame.Append(c);
        }
        _frame.Append('\n');
    }
    if (output) Console.Write(_frame.ToString());
    return changes;
}

public int CountColorChanges() => Walk(false);

internal void Present()
{
    Console.SetCursorPosition(0, 0);
    Walk(true);
    Console.ResetColor();
}
```

#### 흔한 함정 (주의)
- **`CS1736`:** `DefaultColor`를 `static readonly`로 만들면 선택적 매개변수 기본값으로 쓸 수 없다(`const` 필수).
- **`<=`로 비교하거나 `Clear` 시 레이어를 `0`으로 초기화:** `<=`면 같은 레이어에서 나중 그리기가 무시되고, `0`으로 지우면 음수 레이어가 그려지지 않는다.
- **`DrawText`에서 `color`·`layer` 전달 누락:** `Draw(x + i, y, text[i])`로 쓰면 컴파일은 되지만 글자판이 회색·레이어 `0`이 되어 돌(`1`)에 덮인다.
- **`Console.ResetColor()` 누락:** 게임 종료 후에도 마지막으로 그린 어두운 회색 등이 콘솔 창에 남는다.

#### 정리 및 한 줄 요약
- **정리:** `Screen`에 칸별 색·레이어 버퍼를 도입하고, `Walk`를 통해 공백을 제외한 색 변경 시점에만 콘솔 색을 전환하도록 최적화했다. 테스트는 누적 `46개`가 된다.
- **한 줄 요약:** “칸마다 누가 그렸는지 적어 두면, 그린 순서가 아니라 레이어가 위아래를 정한다.”

---

### 10. 픽셀 아트 콘솔에 찍기: BMP 폴더 뷰어 (`Pixel Art in the Console: BMP Folder Viewer`)
- **난이도:** 중급 | **버전:** 엔진 `v0.9.0` 응용 (`.NET 9`) | **실습 환경:** Visual Studio · .NET 9
- **선수 개념:** 레이어와 색, 콘솔 창에 픽셀 그리기
- **핵심 목표:** 엔진 `v0.9.0`은 고치지 않고 `PixelViewer` 프로젝트만 작성하여, 24비트 비압축 BMP 파일의 바이너리 헤더와 픽셀 바이트를 직접 파싱(`BmpLoader`)하고 콘솔 16색 중 가장 가까운 색으로 매핑(`ConsolePalette`)해 블록 문자 `'█'` 두 칸으로 출력하는 폴더 뷰어를 만든다.

#### 24비트 BMP 파일 구조와 파싱 규칙
- **헤더 54바이트 (리틀 엔디언 — `BitConverter` 사용):**
  - `bytes[0..1]`: `'B'`, `'M'` 서명
  - 오프셋 `10` (`Int32`): 픽셀 데이터 시작 위치 (`offset`)
  - 오프셋 `18` (`Int32`): 너비 (`width`, 이 실습 최대 `32`)
  - 오프셋 `22` (`Int32`): 높이 (`height` — **양수면 맨 아래 줄부터(Bottom-up)** 저장, 음수면 위에서 아래로(Top-down) 저장)
  - 오프셋 `28` (`Int16`): 픽셀당 비트 수 (`24`만 허용), 오프셋 `30` (`Int32`): 압축 방식 (`0`만 허용)
- **픽셀 줄 패딩과 바이트 순서:**
  - 한 줄 바이트 수 `stride = (width * 3 + 3) / 4 * 4` (4바이트 배수 정렬을 위한 0 채움 패딩 스킵).
  - 픽셀 1개는 **B, G, R** 순서의 3바이트: `new Rgb(bytes[i + 2], bytes[i + 1], bytes[i])`.
- **색 매핑과 출력:**
  - `ConsolePalette`: 마젠타 `(255, 0, 255)`는 투명(`null`), 나머지는 Windows 콘솔 기본 16색(Campbell 팔레트) RGB와 유클리드 거리 제곱($dr^2 + dg^2 + db^2$)이 최소인 `ConsoleColor`를 찾는다.
  - `PixelImage` 생성자에서 미리 변환해 두고, `Draw` 시 픽셀 하나를 `'█'` 가로 두 칸(`left + x * 2`, `left + x * 2 + 1`)으로 찍어 콘솔 종횡비(세로 약 2배)를 맞춘다.
  - 한국어 Windows 콘솔(코드 페이지 949)에서는 `'█'`가 `?`로 나오므로 `Program.cs`에서 `Console.OutputEncoding = Encoding.UTF8;`을 설정한다.
  - `ImageFolder.Load`는 `Directory.GetFiles(folder, "*.bmp")` 결과를 `Array.Sort(..., StringComparer.OrdinalIgnoreCase)`로 정렬해 일관된 순서를 보장하고, 깨진 파일도 `ImageEntry(FileName, null, Error)`로 남겨 화면에 오류 사유를 보여준다.

#### 대표 코드
```csharp
// PixelViewer/BmpLoader.cs
readonly record struct Rgb(byte R, byte G, byte B);

static class BmpLoader
{
    public const int MaxSize = 32;

    public static Rgb[,]? Read(byte[] bytes, out string error)
    {
        error = "";
        if (bytes.Length < 54 || bytes[0] != 'B' || bytes[1] != 'M')
        {
            error = "not a BMP file";
            return null;
        }
        int offset = BitConverter.ToInt32(bytes, 10);
        int width = BitConverter.ToInt32(bytes, 18);
        int height = BitConverter.ToInt32(bytes, 22);     // 음수면 위에서 아래로
        int bits = BitConverter.ToInt16(bytes, 28);
        int compression = BitConverter.ToInt32(bytes, 30);
        if (bits != 24 || compression != 0)
        {
            error = $"24-bit BMP only (this one is {bits}-bit)";
            return null;
        }
        bool bottomUp = height > 0;
        height = Math.Abs(height);
        if (width < 1 || height < 1 || width > MaxSize || height > MaxSize)
        {
            error = $"size {width}x{height} (up to {MaxSize}x{MaxSize})";
            return null;
        }
        int stride = (width * 3 + 3) / 4 * 4;              // 한 줄은 4바이트의 배수
        if (offset + stride * height > bytes.Length)
        {
            error = "file is cut short";
            return null;
        }
        var pixels = new Rgb[height, width];
        for (int row = 0; row < height; row++)
        {
            int y = bottomUp ? height - 1 - row : row;     // 파일의 첫 줄 = 그림의 맨 아래 줄
            int start = offset + row * stride;
            for (int x = 0; x < width; x++)
            {
                int i = start + x * 3;                     // B, G, R 순서
                pixels[y, x] = new Rgb(bytes[i + 2], bytes[i + 1], bytes[i]);
            }
        }
        return pixels;
    }
}
```

```xml
<!-- PixelViewer.csproj — .bmp 자동 복사 & 테스트 공개 -->
<ItemGroup>
  <InternalsVisibleTo Include="PixelViewer.Tests" />
</ItemGroup>
<ItemGroup>
  <None Update="Images\*.bmp" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

#### 흔한 함정 (주의)
- **UTF-8 인코딩 누락:** `Console.OutputEncoding = Encoding.UTF8;`을 빠뜨리면 `'█'`가 `?`로 출력된다.
- **`CopyToOutputDirectory` 누락:** 실행 파일이 도는 `bin\Debug\net9.0\Images`에 파일이 복사되지 않아 "No .bmp files"가 뜬다.
- **16·32px에서 숨는 `stride` 버그:** 16×3=48, 32×3=96은 4의 배수라 채움 바이트가 0이다. `stride` 계산을 틀리면 너비 3이나 10인 그림에서 줄마다 비스듬히 밀린다.
- **채도가 낮은 연두색의 회색화:** `(90, 200, 90)`은 RGB 유클리드 거리상 `Green(22, 198, 12)`보다 `DarkGray(118, 118, 118)`에 더 가깝다.
- **한글 파일명 줄 밀림:** 콘솔에서 한글은 2칸을 차지하므로 ASCII 범위(`> '~'`) 밖 문자는 `?`로 치환해 출력한다.

#### 정리 및 한 줄 요약
- **정리:** 24비트 BMP 바이트 파서, 16색 근사 매칭(`ConsolePalette`), 2칸 블록 렌더러(`PixelImage`), 폴더 로더(`ImageFolder`), 스크롤/리로드 지원 `ViewerScene`과 `TestBmp` 기반 단위 테스트 13개를 구현했다.
- **한 줄 요약:** “파일은 바이트, 바이트는 B G R, 색은 가장 가까운 16색, 픽셀은 블록 두 칸.”

---

### 11. 문자 스프라이트와 애니메이션 (`Text Sprites & Animation`) — `v0.10.0`
- **난이도:** 중급 | **버전:** `v0.9.0` → `v0.10.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 레이어와 색, 스프라이트와 아틀라스, 스프라이트 애니메이션
- **핵심 목표:** 한 글자만 그리던 한계를 넘어 공백을 투명 칸으로 처리하는 여러 줄 `Sprite`, 가로 시트를 균등 너비로 자르는 `SpriteSheet.Cut`, 흐른 시간으로 프레임을 고르는 `SpriteAnimation`과 `SpriteRenderer`·`Animator` 컴포넌트를 추가한다.

#### 설계: 투명 칸, 시트 올림 나눗셈, 시간 기반 프레임 선택
- **`Sprite` & `Screen.DrawSprite`:**
  - `Sprite(params string[] rows)`는 가장 긴 줄의 길이를 `Width`, 줄 수를 `Height`로 삼는다.
  - 읽기 전용 인덱서 `this[int x, int y]`는 범위 밖이거나 짧은 줄의 빈 자리를 `' '`(투명)으로 반환한다.
  - `DrawSprite`는 `c != ' '`인 칸만 `Draw(...)`하므로 `DrawText`와 달리 공백이 뒤 배경을 지우지 않는다.
- **`SpriteSheet.Cut(int frameWidth, params string[] sheet)`:**
  - 프레임 개수는 올림 나눗셈 `count = (width + frameWidth - 1) / frameWidth`로 구해 나누어떨어지지 않는 끝 조각도 남긴다.
  - 각 줄을 `Substring`으로 잘라 `Sprite[]`를 생성한다.
- **`SpriteAnimation` & `Animator`:**
  - `SpriteAnimation`은 프레임 배열과 `FrameTime`, `Loop` 여부만 들고 상태를 저장하지 않으므로 여러 오브젝트가 공유할 수 있다(`RockSpin` 하나를 돌 20개가 공유).
  - `index = (int)(time / FrameTime)`: `Loop == true`이면 `index % _frames.Length`, `false`이면 `Math.Min(index, _frames.Length - 1)`로 마지막 프레임에 멈추고 `IsFinishedAt`이 `true`가 된다.
  - `Animator`는 오브젝트별 `Time`을 관리한다. `Loop`일 때 `if (Time >= Animation.Duration) Time -= Animation.Duration;`으로 시간을 작게 유지하고(큰 `float` 정밀도 저하 방지), 풀 재사용을 위해 `Reset()`에서 `Time = 0f`로 초기화한다.
- **데모 적용:** 3칸 우주선(`"<@><o>"`, `0.4f`) + `BoxCollider(3, 1)` + 이동 경계 `Arena.Width - 3`, 도는 돌(`"+x"`, `0.1f`).

#### 대표 코드
```csharp
// ConsoleEngine/Sprite.cs — Sprite, SpriteSheet, SpriteAnimation
namespace ConsoleEngine;

public class Sprite
{
    private readonly string[] _rows;

    public Sprite(params string[] rows)
    {
        _rows = rows;
        Height = rows.Length;
        int width = 0;
        foreach (string row in rows)
            if (row.Length > width) width = row.Length;
        Width = width;
    }

    public int Width { get; }
    public int Height { get; }

    public char this[int x, int y]
    {
        get
        {
            if (y < 0 || y >= Height) return ' ';
            string row = _rows[y];
            if (x < 0 || x >= row.Length) return ' ';
            return row[x];
        }
    }
}

public static class SpriteSheet
{
    public static Sprite[] Cut(int frameWidth, params string[] sheet)
    {
        int width = 0;
        foreach (string line in sheet)
            if (line.Length > width) width = line.Length;
        int count = (width + frameWidth - 1) / frameWidth;    // 올림 나눗셈
        var frames = new Sprite[count];
        for (int f = 0; f < count; f++)
        {
            int start = f * frameWidth;
            var rows = new string[sheet.Length];
            for (int y = 0; y < sheet.Length; y++)
            {
                string line = sheet[y];
                rows[y] = start >= line.Length
                    ? ""
                    : line.Substring(start, Math.Min(frameWidth, line.Length - start));
            }
            frames[f] = new Sprite(rows);
        }
        return frames;
    }
}

public class SpriteAnimation
{
    private readonly Sprite[] _frames;

    public SpriteAnimation(Sprite[] frames, float frameTime, bool loop = true)
    {
        _frames = frames;
        FrameTime = frameTime;
        Loop = loop;
    }

    public int FrameCount => _frames.Length;
    public float FrameTime { get; }
    public bool Loop { get; }
    public float Duration => FrameTime * _frames.Length;

    public int FrameIndexAt(float time)
    {
        int index = (int)(time / FrameTime);
        if (Loop) return index % _frames.Length;
        return Math.Min(index, _frames.Length - 1);
    }

    public Sprite FrameAt(float time) => _frames[FrameIndexAt(time)];
    public bool IsFinishedAt(float time) => !Loop && time >= Duration;
}
```

```csharp
// ConsoleEngine/BuiltInComponents.cs — SpriteRenderer & Animator
public class SpriteRenderer : Component
{
    public SpriteRenderer(Sprite sprite, ConsoleColor color = Screen.DefaultColor, int layer = 0)
    {
        Sprite = sprite; Color = color; Layer = layer;
    }
    public Sprite Sprite { get; set; }
    public ConsoleColor Color { get; set; }
    public int Layer { get; set; }

    public override void Render(Screen screen) =>
        screen.DrawSprite((int)MathF.Floor(Owner.X), (int)MathF.Floor(Owner.Y), Sprite, Color, Layer);
}

public class Animator : Component
{
    public Animator(SpriteAnimation animation, ConsoleColor color = Screen.DefaultColor, int layer = 0)
    {
        Animation = animation; Color = color; Layer = layer;
    }
    public SpriteAnimation Animation { get; private set; }
    public float Time { get; private set; }
    public ConsoleColor Color { get; set; }
    public int Layer { get; set; }
    public bool IsFinished => Animation.IsFinishedAt(Time);

    public void Play(SpriteAnimation animation) { Animation = animation; Time = 0f; }

    public override void Update(float deltaTime)
    {
        Time += deltaTime;
        if (Animation.Loop && Time >= Animation.Duration)
            Time -= Animation.Duration;
    }

    public override void Render(Screen screen)
    {
        Sprite frame = Animation.FrameAt(Time);
        screen.DrawSprite((int)MathF.Floor(Owner.X), (int)MathF.Floor(Owner.Y), frame, Color, Layer);
    }

    public override void Reset() => Time = 0f;
}
```

#### 흔한 함정 (주의)
- **한국어 콘솔 글꼴의 백슬래시 `\`:** `"|/-\\"`에서 `\`가 `₩`로 표시되므로 `"+x"`처럼 ASCII 안전한 문자를 사용한다.
- **프레임 경계값 테스트:** `0.02f`를 10번 더하면 `0.19999997f`가 되어 경계(`0.2f`)에서 이전 프레임이 나온다. 테스트는 `0.05f`, `0.25f`처럼 프레임 한가운데 시각으로 검증한다.
- **그림만 3칸, 경계·상자는 1칸:** `BoxCollider`와 이동 경계(`Width - ShipWidth`)를 함께 맞추지 않으면 오른쪽 날개가 맞지 않거나 화면 밖으로 밀린다.
- **풀에서 꺼낸 `Animator` `Reset()` 누락:** 한 번 재생 애니메이션이 이미 `IsFinished == true` 상태로 나온다.
- **반복 시간 미감산:** `65536초` 이후 `0.05f`를 더하면 `float` 정밀도 한계로 `0.046875초`만 더해진다.

#### 정리 및 한 줄 요약
- **정리:** `Sprite`, `Screen.DrawSprite`, `SpriteSheet.Cut`, `SpriteAnimation`, `SpriteRenderer`, `Animator`를 구현하고 데모를 3칸 우주선과 회전하는 돌로 업그레이드했다. 테스트는 누적 `54개`가 된다.
- **한 줄 요약:** “그림은 공백이 투명한 문자열 몇 줄, 움직임은 흐른 시간으로 고른 프레임.”

---

### 12. 타일맵과 카메라 (`Tilemap & Camera`) — `v0.11.0`
- **난이도:** 중급 | **버전:** `v0.10.0` → `v0.11.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 문자 스프라이트와 애니메이션, 타일맵, 카메라 추적
- **핵심 목표:** 화면(30×20)보다 큰 60×24 세계를 494개의 벽 오브젝트 대신 글자 배열 `TileMap`으로 표현하고, `Camera`(데드존 추적 + 가장자리 클램핑)로 보이는 영역만 잘라 `DrawWorld`로 그린다.

#### 설계: 타일맵 판정, 데드존 카메라, 월드↔화면 좌표 분리
- **`TileMap`과 벽 판정:**
  - `params string[] rows`로 생성하며 짧은 줄은 `' '`로 채운다. **지도 밖 좌표는 `'#'`로 취급**해 걸어 나가지 못하게 막는다.
  - `Overlaps(Box box)`: 반열린 구간 `[X, Right)`의 마지막 칸은 **`(int)MathF.Ceiling(box.Right) - 1`**이다(`- 1`을 빼먹으면 벽 한 칸 앞에서 막힌다).
  - `Find(char tile)`: 이름 붙은 튜플 `(int X, int Y)`를 반환하며 못 찾으면 `(-1, -1)`.
- **`Camera`와 `Screen`의 월드 좌표:**
  - `Follow(targetX, targetY)`: 화면 중심 `(X + ViewWidth / 2f, Y + ViewHeight / 2f)`에서 대상까지의 거리가 데드존 반폭(`DeadZoneWidth / 2f`, 기본 8×4)을 넘은 만큼만(`Excess`) 카메라를 이동한다.
  - `ClampTo(worldWidth, worldHeight)`: `Math.Clamp(X, 0f, Math.Max(0f, worldWidth - ViewWidth))` — 세계가 화면보다 작을 때 최댓값이 음수가 되어 `ArgumentException`이 나는 것을 방지한다.
  - **좌표 변환 규칙:** `화면 = ⌊월드⌋ - ⌊카메라⌋`. 둘 다 먼저 `MathF.Floor`로 내린 뒤 빼야 카메라가 소수점일 때 칸이 떨리지 않는다.
  - `Screen`은 `SetView(camera)`로 `ViewX`/`ViewY`를 설정하고 `DrawWorld`/`DrawSpriteWorld`만 카메라를 뺀다. `Draw`/`DrawText`는 그대로 화면 좌표라서 HUD는 카메라와 무관하게 고정된다.
- **`TileMapRenderer`와 `SceneManager.Render`:**
  - `TileMapRenderer`는 지도 전체(1,440칸)를 돌지 않고 화면에 보이는 `[left, right) × [top, bottom)` 범위(최대 600칸)만 순회해 `DrawWorld`한다.
  - `CharRenderer`, `SpriteRenderer`, `Animator`를 모두 `DrawWorld`/`DrawSpriteWorld`로 바꾼다.
  - `SceneManager.Render`: 각 장면에 `Camera`가 있으면 `SetView` → `scene.World.Render` → **`ResetView()`** → `scene.Render`(화면 좌표 HUD). `ResetView()`를 빼먹으면 위 장면(`PauseScene` 등)까지 밀린다.

#### 대표 코드
```csharp
// ConsoleEngine/TileMap.cs — TileMap & TileMapRenderer
public class TileMap
{
    private readonly char[,] _tiles;

    public TileMap(params string[] rows)
    {
        Height = rows.Length;
        int width = 0;
        foreach (string row in rows)
            if (row.Length > width) width = row.Length;
        Width = width;
        _tiles = new char[Height, Width];
        for (int y = 0; y < Height; y++)
            for (int x = 0; x < Width; x++)
                _tiles[y, x] = x < rows[y].Length ? rows[y][x] : ' ';
    }

    public int Width { get; }
    public int Height { get; }
    public string SolidTiles { get; set; } = "#";

    public char GetTile(int x, int y)
    {
        if (x < 0 || x >= Width || y < 0 || y >= Height) return '#';   // 지도 밖은 벽
        return _tiles[y, x];
    }

    public void SetTile(int x, int y, char tile)
    {
        if (x < 0 || x >= Width || y < 0 || y >= Height) return;
        _tiles[y, x] = tile;
    }

    public bool IsSolid(int x, int y) => SolidTiles.Contains(GetTile(x, y));

    public bool Overlaps(Box box)
    {
        int left = (int)MathF.Floor(box.X);
        int right = (int)MathF.Ceiling(box.Right) - 1;     // 반열린 구간의 마지막 칸
        int top = (int)MathF.Floor(box.Y);
        int bottom = (int)MathF.Ceiling(box.Bottom) - 1;
        for (int y = top; y <= bottom; y++)
            for (int x = left; x <= right; x++)
                if (IsSolid(x, y)) return true;
        return false;
    }

    public (int X, int Y) Find(char tile)
    {
        for (int y = 0; y < Height; y++)
            for (int x = 0; x < Width; x++)
                if (_tiles[y, x] == tile) return (x, y);
        return (-1, -1);
    }
}
```

```csharp
// ConsoleEngine/Camera.cs
public class Camera
{
    public Camera(int viewWidth, int viewHeight) { ViewWidth = viewWidth; ViewHeight = viewHeight; }

    public float X { get; set; }
    public float Y { get; set; }
    public int ViewWidth { get; }
    public int ViewHeight { get; }
    public float DeadZoneWidth { get; set; } = 8f;
    public float DeadZoneHeight { get; set; } = 4f;

    public void Follow(float targetX, float targetY)
    {
        X += Excess(targetX - (X + ViewWidth / 2f), DeadZoneWidth / 2f);
        Y += Excess(targetY - (Y + ViewHeight / 2f), DeadZoneHeight / 2f);
    }

    private static float Excess(float offset, float half)
    {
        if (offset > half) return offset - half;
        if (offset < -half) return offset + half;
        return 0f;
    }

    public void ClampTo(int worldWidth, int worldHeight)
    {
        X = Math.Clamp(X, 0f, Math.Max(0f, worldWidth - ViewWidth));
        Y = Math.Clamp(Y, 0f, Math.Max(0f, worldHeight - ViewHeight));
    }

    public int ToScreenX(float worldX) => (int)MathF.Floor(worldX) - (int)MathF.Floor(X);
    public int ToScreenY(float worldY) => (int)MathF.Floor(worldY) - (int)MathF.Floor(Y);
}
```

```csharp
// ConsoleEngine/SceneManager.cs — Render
public void Render(Screen screen)
{
    Scene[] scenes = _stack.ToArray();
    for (int i = scenes.Length - 1; i >= 0; i--)
    {
        Scene scene = scenes[i];
        if (scene.Camera != null) screen.SetView(scene.Camera);
        scene.World.Render(screen);        // 오브젝트 먼저 — 월드 좌표
        screen.ResetView();
        scene.Render(screen);              // 그 위에 글자 — 화면 좌표
    }
}
```

#### 흔한 함정 (주의)
- **빼고 나서 자르기 (`(int)(x - camera)`):** 카메라가 `3.75`일 때 플레이어와 타일의 내림 경계가 어긋나 1칸 왼쪽에 그려진다. 반드시 각각 내림 후 뺀다.
- **`ClampTo`에서 `Math.Max(0f, ...)` 누락:** 지도가 화면보다 작으면 최댓값이 음수가 되어 `Math.Clamp`가 `ArgumentException`을 던진다.
- **`Overlaps`에서 `- 1` 누락:** 벽 바로 왼쪽에 닿기만 했는데도 겹침으로 판정되어 1칸 앞에서 막힌다.
- **HUD를 `GameObject`의 `CharRenderer`로 만듦:** 월드 좌표로 그려져 카메라 이동 시 화면 밖으로 흘러가 버린다. HUD는 `Scene.Render`에서 `DrawText`로 그린다.
- **지도에 `'S'` 누락:** `Find('S')`가 `(-1, -1)`을 반환해 플레이어가 지도 밖(사방이 벽 `#`)에서 시작하고 꼼짝 못 한다.

#### 정리 및 한 줄 요약
- **정리:** `TileMap`, `TileMapRenderer`, `Camera`, `Screen.SetView/ResetView/DrawWorld/DrawSpriteWorld`, `Scene.Camera`를 구현하고 데모에 60×24 탐험 장면(`ExploreScene`)과 타이틀 메뉴 선택(`1: dodge`, `2: explore`)을 추가했다. 테스트는 누적 `63개`가 된다.
- **한 줄 요약:** “세계는 지도에, 보이는 곳은 카메라에 — 그리기는 빼기 한 번.”

---

### 13. 파티클 (`Particles`) — `v1.0.0`
- **난이도:** 중급 | **버전:** `v0.11.0` → `v1.0.0` | **실습 환경:** Visual Studio · .NET 10
- **선수 개념:** 타일맵과 카메라, 파티클 시스템
- **핵심 목표:** 파편 8개를 무거운 `GameObject`로 만들지 않고 순수 데이터 클래스 `Particle`로 두며, `ParticleEmitter` 컴포넌트가 `Pool<Particle>`로 재사용하고 수명 비율에 따라 글자(`Ramp`)와 색(`Colors`)을 바꿔 그리는 엔진 `v1.0.0`을 완성한다.

#### 설계: 경량 데이터, 풀 재사용, 시드 기반 결정적 테스트
- **`Particle`:** `X`, `Y`, `VelocityX`, `VelocityY`, `Age`, `Life` 숫자 6개만 가진 일반 클래스(`World`는 파티클의 존재를 모름).
- **`ParticleEmitter : Component`:**
  - `List<Particle> _alive`, `Pool<Particle> _pool`, 그리고 외부에서 주입받는 `Random _random`을 가진다. 테스트에서는 `new Random(42)`로 시드를 고정해 매번 똑같은 결과를 검증하고, 데모에서는 `Random.Shared`를 넘긴다.
  - **`Burst(int count)`:** `_pool.Get()`으로 꺼내고 없을 때만 `new Particle()`(`CreatedCount++`). 각도는 $0 \sim 2\pi$, 속력은 `Speed`의 $50\% \sim 100\%$. 콘솔 글자 칸 종횡비 때문에 `VelocityY`에는 **`* 0.5f`**를 곱한다.
  - **`Update(float deltaTime)`:** `_alive`를 **뒤에서부터** 순회하며 `Age += deltaTime`. `Age >= Life`면 `RemoveAt(i)` 후 `_pool.Release(p)`. 살아남은 파티클은 중력 적용(`VelocityY += Gravity * dt`) 후 위치 갱신. `DestroyWhenDone && _alive.Count == 0`이면 `Owner.Destroy()`.
  - **`Render(Screen screen)`:** 수명 비율 `t = p.Age / p.Life` ($0 \to 1$)로 `Ramp`와 `Colors` 인덱스를 고르고(`Math.Min`으로 범위 클램프), `screen.DrawWorld`로 그려 카메라 이동에도 정확히 따라간다.

#### v0.2.1 → v1.0.0 한 프레임 전체 흐름 (완성된 콘솔 엔진)
1. **① 입력 (`GameBase.Run`):** `ReadKey`(v0.2) → `InputState`(v0.4) → `KeyMap`→`ICommand`(v0.4) → 맨 위 `Scene.Input`(v0.5)
2. **② 갱신 (`SceneManager.Update`):** `Scene.Update`(v0.5) → `World` 합류·`Update`(v0.6) → `Collide`(v0.7) → 삭제→`Pool`(v0.8) → `Settle`(v0.7) (`Mover` v0.6 · `Animator` v0.10 · `ParticleEmitter` v1.0)
3. **③ 그리기 (`SceneManager.Render`):** `Clear`(v0.2) → `SetView`(v0.11) → `World.Render`(v0.6) → `ResetView`(v0.11) → `Scene.Render`(v0.5) → FPS 오버레이(v0.3) → `Present`(v0.2·v0.9)
4. **④ 대기 (목표 20fps):** 작업 시간 재기(v0.3) → `Thread.Sleep`(v0.2) → 잰 시간→다음 `dt`(v0.3)
- 총 `public` 형식 30개, 엔진 파일 21개(1,358줄), xUnit 테스트 `68개` 통과.

#### 대표 코드
```csharp
// ConsoleEngine/Particles.cs
namespace ConsoleEngine;

public class Particle
{
    public float X { get; set; }
    public float Y { get; set; }
    public float VelocityX { get; set; }
    public float VelocityY { get; set; }
    public float Age { get; set; }
    public float Life { get; set; }
}

public class ParticleEmitter : Component
{
    private readonly List<Particle> _alive = new List<Particle>();
    private readonly Pool<Particle> _pool = new Pool<Particle>();
    private readonly Random _random;

    public ParticleEmitter(Random random) => _random = random;

    public float Speed { get; set; } = 10f;
    public float Life { get; set; } = 0.6f;
    public float Gravity { get; set; } = 12f;
    public string Ramp { get; set; } = "@*+.";
    public ConsoleColor[] Colors { get; set; } =
        { ConsoleColor.White, ConsoleColor.Yellow, ConsoleColor.Red, ConsoleColor.DarkRed };
    public int Layer { get; set; } = 5;
    public bool DestroyWhenDone { get; set; }

    public int AliveCount => _alive.Count;
    public int CreatedCount { get; private set; }
    public IEnumerable<Particle> Particles { get { foreach (Particle p in _alive) yield return p; } }

    public void Burst(int count)
    {
        for (int i = 0; i < count; i++)
        {
            Particle? p = _pool.Get();
            if (p == null) { p = new Particle(); CreatedCount++; }
            double angle = _random.NextDouble() * Math.PI * 2;
            float speed = Speed * (0.5f + (float)_random.NextDouble() * 0.5f);
            p.X = Owner.X;
            p.Y = Owner.Y;
            p.VelocityX = (float)Math.Cos(angle) * speed;
            p.VelocityY = (float)Math.Sin(angle) * speed * 0.5f;   // 콘솔 칸 비율 보정
            p.Age = 0f;
            p.Life = Life;
            _alive.Add(p);
        }
    }

    public override void Update(float deltaTime)
    {
        for (int i = _alive.Count - 1; i >= 0; i--)
        {
            Particle p = _alive[i];
            p.Age += deltaTime;
            if (p.Age >= p.Life)
            {
                _alive.RemoveAt(i);
                _pool.Release(p);
                continue;
            }
            p.VelocityY += Gravity * deltaTime;
            p.X += p.VelocityX * deltaTime;
            p.Y += p.VelocityY * deltaTime;
        }
        if (DestroyWhenDone && _alive.Count == 0) Owner.Destroy();
    }

    public override void Render(Screen screen)
    {
        foreach (Particle p in _alive)
        {
            float t = p.Age / p.Life;
            int index = Math.Min((int)(t * Ramp.Length), Ramp.Length - 1);
            ConsoleColor color = Colors[Math.Min(index, Colors.Length - 1)];
            screen.DrawWorld((int)MathF.Floor(p.X), (int)MathF.Floor(p.Y), Ramp[index], color, Layer);
        }
    }
}
```

#### 흔한 함정 (주의)
- **`CS0266` — `NextDouble()`은 `double`:** `(float)_random.NextDouble()`로 형 변환이 필요하다.
- **`CS8600` — 풀의 `null` 반환:** `Particle? p = _pool.Get();`으로 nullable로 받아 `null`일 때 새로 생성한다.
- **`foreach` 또는 정방향 `RemoveAt`:** `foreach` 안에서 삭제하면 `InvalidOperationException`, `i = 0`부터 삭제하면 뒤 원소가 당겨져 건너뛴다.
- **`DestroyWhenDone = true` 누락:** 파티클이 다 사라져도 `"fx"` 오브젝트가 `World`에 계속 쌓인다.
- **`* 0.5f` 누락:** 단위 테스트 68개는 모두 통과하지만 데모 콘솔에서 폭발이 세로로 길쭉하게 찌그러진다(눈으로 확인해야 잡히는 버그).

#### 정리 및 한 줄 요약
- **정리:** `Particle`과 `ParticleEmitter`를 추가해 데모 돌 충돌 파편(`Burst(8)`)과 동전 반짝임(`Sparkle`)을 적용하고 콘솔 엔진 `v1.0.0`을 완성했다. 테스트는 누적 `68개`다.
- **한 줄 요약:** “파편은 오브젝트가 아니라 숫자 몇 개 — 에미터가 풀에서 꺼내 쓰고, 나이로 그린다.”

---

## 5. 데이터로 키우기 (`Growing with Data`)

### 14. 숫자를 데이터 파일로: 설정과 돌 종류 JSON (`Numbers into Data Files: Settings & Rock Types in JSON`)
- **난이도:** 중급 | **버전:** 엔진 `v1.0.0` 응용 (`.NET 9`) | **실습 환경:** Visual Studio · .NET 9
- **선수 개념:** 파티클 (엔진 v1.0.0), 데이터와 기능 분리 설계
- **핵심 목표:** `PlayScene` 코드에 박혀 있던 상수(`GoalSeconds`, `SpawnInterval`, 기둥, 배, 돌 속도 등)를 `Data/game.json`과 `Data/rocks.json`으로 분리하고, `System.Text.Json` 엄격 옵션을 적용한 `DataLoader`로 읽어 종류별 풀과 `CreateRock(def)` 조립 구조를 만든다.

#### 표→JSON 매핑과 `DataLoader` 4대 옵션
- **코드 vs 데이터 분리 기준:**
  - 데이터로 이동: 기획자가 자주 고치고 종류가 늘어나는 수치(`goalSeconds`, `spawnInterval`, `pillars`, `ship`, `rocks` 목록).
  - 코드에 남김: `Arena` 크기(`30×20`, UI 배치 기준), 기둥 글자 `'#'`, 레이어 번호, `"rock"` 이름 충돌 규칙.
- **`JsonSerializerOptions` 네 가지 안전장치:**
  1. `PropertyNameCaseInsensitive = true`: JSON `camelCase`(`spawnInterval`) ↔ C# `PascalCase`(`SpawnInterval`) 매칭.
  2. `UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow` (.NET 8+): 오타 키(`"speeed"`)가 조용히 기본값 0으로 묻히지 않고 즉시 예외를 내게 함.
  3. `Converters = { new JsonStringEnumConverter(allowIntegerValues: false) }`: `"Cyan"` 같은 enum 이름만 허용하고 숫자(`14`, `99`)는 차단(잘못된 `ConsoleColor` 번호로 인한 그리기 시 `ArgumentException` 방지).
  4. `RespectNullableAnnotations = true` (.NET 9+): `string`/`List` 등 non-nullable 속성에 JSON `null`이 들어오면 즉시 예외.
- **오류 보고와 종류별 풀:**
  - `DataLoader.Load<T>`는 `JsonException`을 잡아 **파일명과 1-based 줄 번호(`ex.LineNumber + 1`)**를 붙여 `InvalidDataException`으로 다시 던진다. `Program.cs`는 게임 창을 열기 전에 `InvalidDataException`·`IOException`을 잡아 콘솔에 한 줄 오류를 출력하고 종료한다.
  - 풀에서 꺼낸 돌은 처음 조립된 모양·속도를 유지하므로 `Dictionary<string, Pool<GameObject>>`로 **돌 종류(`Id`)마다 풀을 하나씩** 둔다.

#### 대표 코드
```json
// Data/game.json
{
  "goalSeconds": 60,
  "spawnInterval": 0.3,
  "pillars": [6, 23],
  "ship": { "frames": "<@><o>", "width": 3, "frameTime": 0.4, "color": "Cyan" }
}
```

```json
// Data/rocks.json
[
  { "id": "pebble", "frames": "+x", "width": 1, "frameTime": 0.1, "color": "Yellow", "speed": 10 },
  { "id": "stone", "frames": "oO", "width": 1, "frameTime": 0.2, "color": "DarkYellow", "speed": 7 },
  { "id": "meteor", "frames": "*", "width": 1, "frameTime": 0.1, "color": "Red", "speed": 15 }
]
```

```csharp
// DataDodge/DataLoader.cs
using System.Text.Json;
using System.Text.Json.Serialization;

static class DataLoader
{
    private static readonly JsonSerializerOptions Options = new JsonSerializerOptions
    {
        PropertyNameCaseInsensitive = true,
        UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow,
        Converters = { new JsonStringEnumConverter(allowIntegerValues: false) },
        RespectNullableAnnotations = true,
    };

    public static T Parse<T>(string json)
    {
        T? value = JsonSerializer.Deserialize<T>(json, Options);
        if (value == null) throw new InvalidDataException("JSON is null");
        return value;
    }

    public static T Load<T>(string path)
    {
        string json = File.ReadAllText(path);
        try { return Parse<T>(json); }
        catch (JsonException ex)
        {
            string file = Path.GetFileName(path);
            throw new InvalidDataException($"{file} line {ex.LineNumber + 1}: {ex.Message}");
        }
    }
}
```

```csharp
// DataDodge/PlayScene.cs — 종류별 풀 & 정의 기반 조립
private void SpawnRock(RockDef def, int x)
{
    if (!_pools.TryGetValue(def.Id, out Pool<GameObject>? pool))
    {
        pool = new Pool<GameObject>();                   // 종류마다 풀 하나
        _pools.Add(def.Id, pool);
    }
    GameObject rock = pool.Get() ?? CreateRock(def, pool);
    rock.Revive(x, 0);
    World.Add(rock);
}

private GameObject CreateRock(RockDef def, Pool<GameObject> pool)
{
    _created++;
    var spin = new SpriteAnimation(SpriteSheet.Cut(def.Width, def.Frames), def.FrameTime);
    var rock = new GameObject("rock");
    rock.AddComponent(new Animator(spin, def.Color, 1));
    rock.AddComponent(new Mover(0f, def.Speed));
    rock.AddComponent(new DestroyBelow(Arena.Height));
    rock.AddComponent(new BoxCollider(def.Width, 1));
    rock.AddComponent(new RockHit(World));
    rock.AddComponent(new ReturnToPool(pool));
    return rock;
}
```

#### 흔한 함정 (주의)
- **`CopyToOutputDirectory` 누락 / 복사본 편집:** `Data/*.json`이 출력 폴더로 복사되지 않으면 `FileNotFoundException`이 나고, 반대로 `bin\Debug\net9.0\Data`의 복사본을 수정하면 다음 빌드 때 덮어써진다.
- **빠진 키는 오류가 아님:** `Disallow`는 모르는 키만 잡으므로 `"speed"`를 빼면 기본값 `0`이 들어가 돌이 맨 위에 멈춰 선다. 진짜 데이터 파일을 읽는 테스트(`RealDataFiles_Load`)로 검증해야 한다.
- **정의(`RockDef`)에 인스턴스 상태 넣기:** `RockDef`는 같은 종류 모든 돌이 공유하므로 위치나 남은 시간 같은 개별 상태를 넣으면 안 된다.
- **enum 표기 오류:** `"Dark Yellow"`(공백)나 `"Purple"`(16색에 없음), 숫자 `99`는 모두 파싱 실패 또는 런타임 오류를 유발한다.

#### 정리 및 한 줄 요약
- **정리:** `GameSettings`, `ShipDef`, `RockDef`, `DataLoader`, `GameData`를 도입해 코드 수정 없이 JSON만으로 배와 돌 3종을 구동하고, 원시 문자열 리터럴(`"""..."""`)을 활용한 xUnit 테스트 6개를 작성했다.
- **한 줄 요약:** “숫자는 파일에, 조립은 코드 한 곳에 — 종류 하나 더는 JSON 한 줄.”

---

### 15. 데이터만으로 키우기: 스테이지 표와 ID 참조 (`Growing by Data Alone: Stage Table & ID References`)
- **난이도:** 중급 | **버전:** `DataDodge` 확장 (`.NET 9`) | **실습 환경:** Visual Studio · .NET 9
- **선수 개념:** 숫자를 데이터 파일로: 설정과 돌 종류 JSON, 밸런싱: 수치 관계와 진행 곡선
- **핵심 목표:** 돌 2종(`boulder`, `dart`)을 코드 0줄로 추가하고, 스테이지 10개 표(`stages.json`)를 도입하여 표 사이를 줄 번호나 표시 이름이 아닌 `id`(외래 키)로 연결하며 로딩 시점(`GameData` 생성자)에 모든 참조와 치명적 값을 일괄 검증한다.

#### 설계: 값의 소속 표 분리, `id` 참조와 빈도, 로딩 시 일괄 검증
- **"값 하나가 무엇마다 하나인가?":**
  - 게임 전체에 하나 → `game.json` (`startStage`, `ship`)
  - 스테이지마다 하나 → `stages.json` (`id`, `name`, `seconds`, `spawnInterval`, `rocks`, `pillars`)
  - 돌 종류마다 하나 → `rocks.json` (`id`, `frames`, `width`, `frameTime`, `color`, `speed`)
- **`id` 기반 외래 키 & 가중치(빈도) 표현:**
  - 줄 번호(`[1, 4, 5]`)는 맨 위에 줄을 끼우면 어긋나고, 표시 이름은 기획 수정 시 바뀐다. 불변 `id`로 참조한다.
  - 스테이지의 `"rocks": ["pebble", "pebble", "stone"]`처럼 같은 `id`를 여러 번 적으면 균등 뽑기(`Next(Count)`)만으로 별도 확률 필드 없이 빈도 비율(2:1)을 조절할 수 있다.
- **로딩 시점 일괄 검증 (`GameData` 생성자):**
  1. `game.json`의 배 모양(`CheckShape`: `frames.Length > 0`, `width` $1 \sim 30$, `frameTime > 0`)
  2. 돌마다 `null` 줄 검사 → `CheckShape` → `_rockById` 사전에 넣으며 `id` 중복 검사
  3. 스테이지 0개 여부 → 스테이지마다 `null` 줄 · 빈 `Rocks` 목록 · `stage.Rocks[i]`가 `null`이 아니고 `_rockById`에 존재하는지 확인
  4. `settings.StartStage`가 실제 스테이지 `id` 목록에 존재하는지(`FindStageIndex(id) >= 0`) 확인
  - 하나라도 어긋나면 창을 열기 전에 파일·스테이지·`id`를 명시한 `InvalidDataException`을 던진다(단, `speed = 0`처럼 게임을 끄지 않는 밸런스 수치는 `RealStages_HaveSaneNumbers` 같은 데이터 테스트로 잡는다).
- **장면 흐름:** `PlayScene`과 `ResultScene`은 `_stageIndex`를 받아 `Stage`를 읽고, 클리어 시 `_stageIndex + 1`로 진행하며 마지막 스테이지면 `ALL CLEAR!`를 띄운다. (`R` 키는 다음 장의 핫 리로드를 위해 비워 두고 재시도는 `Enter`로 통일)

#### 대표 코드
```csharp
// DataDodge/StageDef.cs & GameSettings.cs
class StageDef
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public float Seconds { get; set; }
    public float SpawnInterval { get; set; }
    public List<string> Rocks { get; set; } = new List<string>();   // 같은 id 반복 = 더 자주
    public List<int> Pillars { get; set; } = new List<int>();
}

class GameSettings
{
    public int StartStage { get; set; } = 1;                // stages.json의 id를 가리킨다
    public ShipDef Ship { get; set; } = new ShipDef();
}
```

```csharp
// DataDodge/GameData.cs — 사전 구축 및 참조 검증
class GameData
{
    private readonly Dictionary<string, RockDef> _rockById = new Dictionary<string, RockDef>();

    public GameData(GameSettings settings, List<RockDef> rocks, List<StageDef> stages)
    {
        Settings = settings;
        Rocks = rocks;
        Stages = stages;
        ShipDef ship = settings.Ship;
        CheckShape("game.json", "ship", ship.Frames, ship.Width, ship.FrameTime);
        foreach (RockDef rock in rocks)
        {
            if (rock == null) throw new InvalidDataException("rocks.json: a row is null");
            CheckShape("rocks.json", $"'{rock.Id}'", rock.Frames, rock.Width, rock.FrameTime);
            if (_rockById.ContainsKey(rock.Id))
                throw new InvalidDataException($"rocks.json: id '{rock.Id}' appears twice");
            _rockById.Add(rock.Id, rock);
        }
        if (stages.Count == 0) throw new InvalidDataException("stages.json: no stages");
        foreach (StageDef stage in stages)
        {
            if (stage == null) throw new InvalidDataException("stages.json: a row is null");
            if (stage.Rocks.Count == 0)
                throw new InvalidDataException($"stages.json: stage {stage.Id} has no rocks");
            for (int i = 0; i < stage.Rocks.Count; i++)
            {
                string id = stage.Rocks[i];
                if (id == null || !_rockById.ContainsKey(id))
                    throw new InvalidDataException(
                        $"stages.json: stage {stage.Id} rocks[{i}] '{id}' is not in rocks.json");
            }
        }
        if (FindStageIndex(settings.StartStage) < 0)
            throw new InvalidDataException($"game.json: startStage {settings.StartStage} is not in stages.json");
    }

    private static void CheckShape(string file, string name, string frames, int width, float frameTime)
    {
        if (frames.Length == 0 || width < 1 || width > Arena.Width || frameTime <= 0f)
            throw new InvalidDataException(
                $"{file}: {name} needs frames, width 1-{Arena.Width}, frameTime > 0");
    }

    public GameSettings Settings { get; private set; }
    public List<RockDef> Rocks { get; private set; }
    public List<StageDef> Stages { get; private set; }

    public RockDef Rock(string id) => _rockById[id];

    public int FindStageIndex(int id)
    {
        for (int i = 0; i < Stages.Count; i++)
            if (Stages[i].Id == id) return i;
        return -1;
    }
}
```

#### 흔한 함정 (주의)
- **`game.json`에 이사 보낸 키 남기기:** `goalSeconds` 등을 남기면 `Disallow` 옵션이 즉시 오류를 낸다.
- **줄 번호로 참조하거나 `startStage`에 인덱스(`0`) 적기:** `startStage`는 1부터 시작하는 스테이지 `id`를 가리킨다.
- **참조 검증 미루기:** 로딩 시 검증을 안 하면 스테이지 8까지 플레이한 뒤에야 `KeyNotFoundException`으로 게임이 꺼진다.
- **JSON 배열 쉼표 실수:** 새 줄 앞에 쉼표를 빠뜨리거나 마지막 줄 끝에 trailing comma를 남기면 파서가 멈춘다.

#### 정리 및 한 줄 요약
- **정리:** 코드 0줄로 돌 5종과 스테이지 10개를 구성하고, `GameData` 생성자에서 외래 키 참조와 모양 제약을 일괄 검증하도록 확장했다. `StageTests` 7개를 더해 테스트는 총 `13개`다.
- **한 줄 요약:** “값은 속한 표에, 표 사이는 id로, id는 읽을 때 한 번 확인 — 그다음부터 게임은 데이터 줄로 커진다.”

---

### 16. 핫 리로드: 켠 채로 숫자 고치기 (`Hot Reload: Tuning Numbers While Running`)
- **난이도:** 중급 | **버전:** `DataDodge` 완성 (`.NET 9`) | **실습 환경:** Visual Studio · .NET 9
- **선수 개념:** 데이터만으로 키우기: 스테이지 표와 ID 참조, 예외 처리
- **핵심 목표:** 게임을 끄고 재빌드하지 않고도 실행 중에 JSON을 수정·저장하면 1초 안에(또는 `R` 키로 즉시) 새 데이터를 검증해 한꺼번에 교체(`ReplaceWith`)하고, 실패 시 기존 데이터를 안전하게 유지하는 핫 리로드 시스템을 구축한다.

#### 설계: 원본 Data 탐색, 폴링, 원자적 교체, 즉시 vs 다음 장면 반영
- **`DataFolder.Find` — 프로젝트 원본 폴더 찾기:**
  - `AppContext.BaseDirectory`(`bin\Debug\net9.0`)에서 `DirectoryInfo.Parent`로 올라가며 `DataDodge.csproj`가 있는 폴더의 `Data`를 반환한다. (배포된 게임처럼 `.csproj`가 없으면 실행 파일 옆 `Data`로 폴백). 덕분에 VS에서 편집·저장한 파일을 게임이 즉시 읽는다.
- **`DataWatcher` (1초 폴링) & `DataReloader` (전부 아니면 그대로):**
  - 1초마다(`CheckInterval = 1f`) 세 JSON 파일의 `File.GetLastWriteTimeUtc`를 비교한다.
  - `DataReloader.TryReload()`는 `GameData.LoadFrom(_folder)`가 세 파일 파싱 및 모든 `id` 참조 검증을 통과했을 때만 `_data.ReplaceWith(fresh)`로 속성을 통째로 교체하고 `Version++` 한다.
  - JSON 문법/참조 오류(`InvalidDataException`)나 편집기 저장 중 파일 잠금(`IOException`)이 발생하면 기존 `_data`를 전혀 건드리지 않으며, `Busy` 상태일 때는 `watcher.Forget()`으로 타임스탬프를 `DateTime.MinValue`로 초기화해 1초 뒤 다시 시도하게 한다.
- **`DataGame : SceneGame`:** 엔진 코드는 고치지 않고 `SceneGame`을 상속해 판 아래 3줄(`StatusRows = 3`)을 상태 표시줄로 추가하고, `Input`(`R` 키 가로채기)·`Update`(`_watcher.Tick`)·`Render`(성공 3초 초록 표시 / 실패 빨강+사유 2줄 래핑)를 확장한다.
- **무엇이 언제 바뀌나 (`PlayScene.ApplyNewData`):**
  - **바로 반영:** 매 프레임 `Stage`에서 읽는 `Seconds`, `SpawnInterval`, `Rocks` 목록.
  - **다시 만들어 반영 (`_version != _data.Version` 감지 시):** `_pools.Clear()`(풀에 쉬던 옛 정의 돌 비우기), 기존 `_walls` 파괴 후 `Stage.Pillars` 재생성, `_stageId`로 스테이지 인덱스 재탐색(줄이 삽입·삭제되어도 같은 스테이지 유지).
  - **다음 장면부터:** 플레이어 배 모양(`Ship`)과 `startStage`.
  - **그대로 유지:** 이미 떨어지는 중인 돌과 경과 시간 `_time`.

#### 대표 코드
```csharp
// DataDodge/DataFolder.cs & DataWatcher.cs
static class DataFolder
{
    public static string Find(string startFolder, string projectFile)
    {
        DirectoryInfo? dir = new DirectoryInfo(startFolder);
        while (dir != null)
        {
            if (File.Exists(Path.Combine(dir.FullName, projectFile)))
                return Path.Combine(dir.FullName, "Data");     // 개발 중: 프로젝트의 Data
            dir = dir.Parent;
        }
        return Path.Combine(startFolder, "Data");              // 배포한 게임: 실행 파일 옆의 Data
    }
}

class DataWatcher
{
    public const float CheckInterval = 1f;
    private readonly string[] _paths;
    private readonly DateTime[] _stamps;
    private float _timer;

    public DataWatcher(string folder, params string[] files)
    {
        _paths = new string[files.Length];
        _stamps = new DateTime[files.Length];
        for (int i = 0; i < files.Length; i++)
        {
            _paths[i] = Path.Combine(folder, files[i]);
            _stamps[i] = File.GetLastWriteTimeUtc(_paths[i]);
        }
    }

    public bool Tick(float deltaTime)
    {
        _timer += deltaTime;
        if (_timer < CheckInterval) return false;
        _timer = 0f;
        return CheckNow();
    }

    public bool CheckNow()
    {
        bool changed = false;
        for (int i = 0; i < _paths.Length; i++)
        {
            DateTime stamp = File.GetLastWriteTimeUtc(_paths[i]);
            if (stamp != _stamps[i]) { _stamps[i] = stamp; changed = true; }
        }
        return changed;
    }

    public void Forget()
    {
        for (int i = 0; i < _stamps.Length; i++) _stamps[i] = DateTime.MinValue;
    }
}
```

```csharp
// DataDodge/GameData.cs (ReplaceWith) & DataReloader.cs
public int Version { get; private set; }

public void ReplaceWith(GameData fresh)
{
    Settings = fresh.Settings;
    Rocks = fresh.Rocks;
    Stages = fresh.Stages;
    _rockById = fresh._rockById;
    Version++;
}

class DataReloader
{
    private readonly GameData _data;
    private readonly string _folder;
    public DataReloader(GameData data, string folder) { _data = data; _folder = folder; }

    public bool Failed { get; private set; }
    public bool Busy { get; private set; }
    public string Message { get; private set; } = "";

    public bool TryReload()
    {
        Failed = true;
        Busy = false;
        try
        {
            GameData fresh = GameData.LoadFrom(_folder);
            _data.ReplaceWith(fresh);
            Failed = false;
            Message = $"RELOADED  data #{_data.Version}";
        }
        catch (InvalidDataException ex) { Message = ex.Message; }
        catch (IOException ex) { Busy = true; Message = ex.Message; }
        return !Failed;
    }
}
```

```csharp
// DataDodge/PlayScene.cs — Version 변경 감지 및 ApplyNewData
public override void Update(float deltaTime)
{
    if (_version != _data.Version) ApplyNewData();      // 다시 읽은 뒤 첫 프레임
    // ...
}

private void ApplyNewData()
{
    _version = _data.Version;
    int index = _data.FindStageIndex(_stageId);         // 줄이 옮겨졌어도 id로 다시 찾는다
    _stageIndex = index >= 0 ? index : Math.Min(_stageIndex, _data.Stages.Count - 1);
    _stageId = Stage.Id;
    _pools.Clear();                                      // 쉬던 돌은 옛 정의로 조립됐다
    foreach (GameObject wall in _walls) wall.Destroy();
    _walls.Clear();
    foreach (int x in Stage.Pillars) AddPillar(x);
}
```

#### 흔한 함정 (주의)
- **출력 폴더 복사본 편집:** `bin\Debug\net9.0\Data`를 고치면 핫 리로드 대상(프로젝트 `Data`)이 아니라 반응하지 않고, 다음 빌드 때 덮어써진다.
- **저장 중 파일 잠금 후 `Forget()` 누락:** `IOException`이 났을 때 수정 시각은 이미 갱신되어 버렸으므로 `Forget()`을 안 부르면 다음 저장 전까지 다시 읽지 못한다.
- **`_pools.Clear()` 누락:** 풀에 남아 있던 옛 `RockDef` 돌이 꺼내져 수정 전 속도와 모양으로 떨어진다.
- **줄 번호로 스테이지 유지:** 앞에 스테이지가 추가되거나 줄 수가 줄면 다른 스테이지가 되거나 `ArgumentOutOfRangeException`이 난다(`_stageId` 재탐색 및 `Math.Min` 범위 클램핑 필수).

#### 정리 및 한 줄 요약
- **정리:** `DataFolder`, `DataWatcher`, `DataReloader`, `DataGame`, `GameData.ReplaceWith`, `PlayScene.ApplyNewData`를 구현하고 임시 폴더 파일 테스트 6개를 더해 총 `19개` 테스트 통과를 확인했다.
- **한 줄 요약:** “고치고, 저장하고, 1초 — 틀리면 옛 데이터로 계속.”
