# 01. 대리자와 이벤트

> **학습 목표:** 메서드를 변수처럼 전달하는 대리자(`delegate`)와 내장 대리자(`Action`, `Func`), 그리고 발행-구독 패턴을 구현하는 `event`를 익힌다.

---

## 1. 대리자 (`delegate`)

대리자는 **메서드의 참조(메모리 주소)를 저장할 수 있는 타입**이다. C/C++의 함수 포인터와 유사하지만 타입 안전(Type-safe)하며, 여러 메서드를 연결(멀티캐스트)할 수 있다.

```csharp
// 1. 델리게이트 형식 선언 (반환형과 매개변수가 일치하는 메서드를 담을 수 있음)
delegate void LogHandler(string message);

class Logger
{
    public static void ConsoleLog(string msg) => Console.WriteLine($"[Console] {msg}");
    public static void FileLog(string msg) => Console.WriteLine($"[File] {msg}");
}

// 2. 멀티캐스트 델리게이트: += 연산자로 여러 메서드를 체인처럼 연결
LogHandler logger = Logger.ConsoleLog;
logger += Logger.FileLog;

logger?.Invoke("시스템 시작"); // 연결된 두 메서드가 순서대로 모두 호출됨
```

---

## 2. 내장 대리자 (`Action`, `Func`, `Predicate`)

매번 `delegate`를 직접 선언하는 번거로움을 줄이기 위해 .NET이 기본으로 제공하는 제네릭 대리자들이다. **실무에서는 99% 이것들을 사용한다.**

| 내장 대리자 | 반환형 | 용도 및 예시 |
| :--- | :--- | :--- |
| **`Action<T1, ...>`** | **`void`** (반환값 없음) | `Action<string>` → `string`을 받아 실행하고 끝나는 메서드 |
| **`Func<T1, ..., TResult>`** | **`TResult`** (마지막 제네릭 타입) | `Func<int, int, string>` → 두 `int`를 받아 `string`을 반환 |
| **`Predicate<T>`** | **`bool`** | `Predicate<int>` → 조건을 검사해 참/거짓 반환 (`Func<T, bool>`과 동일) |

```csharp
// Action 예시
Action<string> greet = name => Console.WriteLine($"안녕하세요, {name}님!");
greet("홍길동");

// Func 예시 (마지막 타입 int가 반환형)
Func<int, int, int> multiply = (x, y) => x * y;
Console.WriteLine(multiply(3, 4)); // 출력: 12
```

---

## 3. 이벤트 (`event`)

`event`는 델리게이트를 기반으로 **발행-구독(Publisher-Subscriber) 패턴**을 안전하게 구현하기 위한 키워드다.

* **일반 `delegate`와 `event`의 결정적 차이:**
  * 일반 `delegate`는 외부 클래스에서 `=` 연산자로 기존 구독자를 전부 덮어쓰거나, 직접 호출(`Invoke`)할 수 있는 위험이 있다.
  * **`event`** 한정자를 붙이면 외부 클래스에서는 오직 **`+=`(구독)** 와 **`-=`(구독 해지)** 만 가능하고, 이벤트 발생(호출)은 오직 이벤트를 소유한 클래스 내부에서만 할 수 있다.

```csharp
class Button
{
    // 이벤트 선언 (표준 EventHandler 또는 Action 사용)
    public event Action? OnClicked;

    public void Click()
    {
        Console.WriteLine("버튼이 눌렸습니다.");
        OnClicked?.Invoke(); // 구독자가 있을 때만 안전하게 알림 발송
    }
}

// 사용 예시
var btn = new Button();
btn.OnClicked += () => Console.WriteLine("창을 닫습니다.");
btn.Click();
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 콜백(Callback) 메서드를 전달할 때는 커스텀 `delegate` 대신 반환값이 없으면 **`Action`**, 반환값이 있으면 **`Func`** 을 사용한다.
2. 객체의 상태 변화를 외부에 알릴 때는 캡슐화를 위해 반드시 **`event`** 키워드를 붙여 외부의 임의 호출과 덮어쓰기를 차단한다.