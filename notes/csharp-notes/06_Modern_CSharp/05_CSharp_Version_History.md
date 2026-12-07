# 05. C# 버전별 주요 변경 사항 (C# 1.0 ~ C# 15)

> **학습 목표:** C# 언어의 발전 흐름(객체지향 → 제네릭/LINQ → 비동기 → 모던 C# 및 성능 최적화)을 파악하고, 각 버전에서 도입된 핵심 기능들을 정리한다.

---

## 📊 한눈에 보는 버전 타임라인

| 버전 | 출시 연도 | 동반 .NET 버전 | 핵심 패러다임 및 키워드 |
| :--- | :---: | :--- | :--- |
| **C# 1.0** | 2002 | .NET Framework 1.0 | 순수 객체지향 언어의 탄생 (클래스, 인터페이스, 델리게이트) |
| **C# 2.0** | 2005 | .NET Framework 2.0 | **제네릭(`Generic`)**, Nullable 값 형식(`int?`), `yield` 반복기 |
| **C# 3.0** | 2007 | .NET Framework 3.5 | **LINQ**, 람다식(`=>`), `var`, 확장 메서드, 자동 구현 프로퍼티 |
| **C# 4.0** | 2010 | .NET Framework 4.0 | `dynamic`, 명명된 인수 및 선택적 매개변수, 제네릭 공변성/반공변성 |
| **C# 5.0** | 2012 | .NET Framework 4.5 | **`async` / `await` 비동기 프로그래밍**, 호출자 정보 애트리뷰트 |
| **C# 6.0** | 2015 | .NET Framework 4.6 | 문자열 보간(`$""`), Null 조건부 연산자(`?.`), `nameof`, 식 본문 멤버 |
| **C# 7.x** | 2017~2018 | .NET Core 2.0 | 패턴 매칭 기초(`is`), 값 튜플과 분해, `out` 변수 인라인 선언, `Span<T>` |
| **C# 8.0** | 2019 | .NET Core 3.0 | **Nullable 참조 형식**, `switch` 식, 비동기 스트림(`await foreach`), 인덱스/범위(`^`, `..`) |
| **C# 9.0** | 2020 | .NET 5 | **`record`**, `init` 전용 세터, 최상위 문(Top-level statements), 관계/논리 패턴 |
| **C# 10** | 2021 | .NET 6 (LTS) | `record struct`, 파일 범위 네임스페이스(`namespace X;`), `global using` |
| **C# 11** | 2022 | .NET 7 | **목록 패턴(`List patterns`)**, `required` 멤버, 원시 문자열 리터럴(`"""`) |
| **C# 12** | 2023 | .NET 8 (LTS) | **주 생성자(Primary constructors)**, **컬렉션 식(`[1, 2, ..arr]`)**, 람다 기본 매개변수 |
| **C# 13** | 2024 | .NET 9 | **`params` 컬렉션(`Span<T>` 등 지원)**, 새로운 `System.Threading.Lock` 객체, `\e` 이스케이프 |
| **C# 14** | 2025 | .NET 10 (LTS) | **`field` 키워드**, **확장 멤버(Extension members)**, Null 조건부 할당(`?.=`) |
| **C# 15** | 2026 | .NET 11 | **유니온 타입(`union`)**, 닫힌 계층 구조(Closed hierarchies), 확장 인덱서, 레이블 `break`/`continue` |

---

## 🕰️ 초기 ~ 중기 C# (1.0 ~ 6.0): 현대 언어의 기틀 마련

### C# 1.0 (2002) & C# 2.0 (2005)
* **C# 1.0:** 클래스, 구조체, 인터페이스, 이벤트, 델리게이트 등 기본적인 객체지향 문법 확립.
* **C# 2.0:**
  * **제네릭 (`List<T>`, `Dictionary<K, V>`):** 박싱/언박싱 없는 타입 안전 자료구조 도입.
  * **Nullable 값 형식 (`int?`):** 값 형식에 `null`을 할당할 수 있도록 지원.
  * **반복기 (`yield return`)** 및 **익명 메서드 (`delegate { ... }`)**.

### C# 3.0 (2007) — 데이터 처리의 혁명
* **LINQ (Language Integrated Query):** 컬렉션과 DB를 동일한 쿼리 문법으로 다루는 기능 도입.
* **람다식 (`=>`) & 확장 메서드 (`this` 매개변수):** 함수형 프로그래밍 스타일의 기틀 마련.
* **암시적 형식 지역 변수 (`var`)**, **자동 구현 프로퍼티 (`{ get; set; }`)**, **익명 타입 (`new { Name = "A" }`)**.

### C# 4.0 (2010) & C# 5.0 (2012)
* **C# 4.0:** 런타임 동적 바인딩(`dynamic`), 선택적 매개변수(`int x = 10`) 및 명명된 인수(`Print(age: 20)`).
* **C# 5.0:** **`async` / `await`** 도입으로 복잡한 콜백 지옥 없이 동기 코드처럼 직관적인 비동기 프로그래밍 가능.

### C# 6.0 (2015) — 문법적 설탕(Syntactic Sugar) 대거 추가
* **문자열 보간:** `$"이름: {name}, 나이: {age}"`
* **Null 조건부 연산자:** `user?.Profile?.Email`
* **`nameof` 연산자:** 변수나 멤버 이름을 문자열로 안전하게 추출 (`nameof(User.Id)`)
* **식 본문 멤버 (Expression-bodied members):** `public int Double(int x) => x * 2;`

---

## 🚀 모던 C# (7.0 ~ 11): 생산성과 안전성의 도약

### C# 7.0 ~ 7.3 (2017~2018)
* **`out` 변수 인라인 선언:** `if (int.TryParse(str, out int result))`
* **값 튜플 & 분해:** `var (min, max) = GetMinMax();`
* **패턴 매칭 시작:** `if (obj is string s)`
* **`ref` 반환 및 `ref struct` (`Span<T>`):** 메모리 복사 없는 고성능 저수준 제어 강화.

### C# 8.0 (2019)
* **Nullable 참조 형식 (`#nullable enable`):** `string`과 `string?`을 구분하여 컴파일 타임에 `NullReferenceException` 경고.
* **`switch` 식 (Switch Expressions):** `var result = x switch { 1 => "One", _ => "Other" };`
* **비동기 스트림:** `await foreach (var item in GetStreamAsync())`
* **인덱스와 범위 연산자:** 끝에서부터 접근(`arr[^1]`), 슬라이싱(`arr[1..4]`).

### C# 9.0 (2020)
* **레코드 (`record`) & `with` 식:** 불변 데이터 모델과 값 기반 동등성 비교 지원.
* **`init` 전용 세터:** 객체 초기화 시점에만 값을 설정하고 이후 불변 유지.
* **최상위 문 (Top-level Statements):** `Main` 메서드 보일러플레이트 생략 가능.
* **관계/논리 패턴:** `score is >= 90 and <= 100`

### C# 10 (2021) & C# 11 (2022)
* **C# 10:** 파일 범위 네임스페이스(`namespace MyApp;`), `global using`, `record struct`.
* **C# 11:**
  * **목록 패턴 (List Patterns):** `arr is [1, 2, .. var rest]`
  * **`required` 멤버:** 객체 초기화 시 특정 프로퍼티 할당을 컴파일러가 강제.
  * **원시 문자열 리터럴 (`"""`):** 이스케이프 문자 없이 여러 줄 JSON/SQL 텍스트 작성.

---

## ⚡ 최신 C# (12 ~ 15): 간결함과 고성능의 극대화

### C# 12 (2023, .NET 8)
* **주 생성자 (Primary Constructors):** `record`뿐만 아니라 일반 `class`와 `struct`에서도 클래스 선언부에 생성자 매개변수를 직접 정의.
* **컬렉션 식 (Collection Expressions):** 배열, `List<T>`, `Span<T>` 등을 통일된 대괄호 문법(`int[] a = [1, 2, 3];`)과 스프레드 연산자(`[..a, 4, 5]`)로 초기화.
* **람다 식의 기본 매개변수:** `var add = (int a, int b = 1) => a + b;`

```csharp
// C# 12 주 생성자 & 컬렉션 식 예시
public class Person(string name, int age)
{
    public string Info => $"{name} ({age})";
}

int[] row1 = [1, 2];
int[] combined = [..row1, 3, 4]; // [1, 2, 3, 4]
```

### C# 13 (2024, .NET 9)
* **`params` 컬렉션 확장:** 기존에는 배열(`params int[]`)만 가능했으나, `List<T>`, `IEnumerable<T>`, `Span<T>`, `ReadOnlySpan<T>` 등 다양한 컬렉션에 `params` 적용 가능 (힙 할당 제거로 성능 향상).
* **새로운 `System.Threading.Lock` 객체:** 기존 `object` 기반 `lock`보다 빠르고 효율적인 전용 동기화 객체 지원.
* **새로운 이스케이프 시퀀스 `\e`:** 터미널 ANSI 컬러 코드 등에서 쓰이는 ESC 문자(`U+001B`)를 `\e`로 간결하게 표현.

```csharp
// C# 13 params Span<T> 예시 (배열 할당 없이 스택에서 처리)
void PrintNumbers(params ReadOnlySpan<int> numbers)
{
    foreach (var n in numbers) Console.Write($"{n} ");
}
PrintNumbers(10, 20, 30);
```

### C# 14 (2025, .NET 10)
* **`field` 키워드:** 자동 구현 프로퍼티 내부에서 별도의 `private` 백킹 필드를 선언하지 않고 `field` 키워드로 숨겨진 필드에 직접 접근하여 유효성 검사 로직 추가.
* **확장 멤버 (Extension Members):** 기존 확장 메서드뿐만 아니라 확장 프로퍼티, 정적 확장 멤버까지 깔끔한 `extension` 블록으로 정의.
* **Null 조건부 할당 (`?.=`):** 대상 객체가 `null`이 아닐 때만 프로퍼티나 필드에 값을 대입.

```csharp
// C# 14 field 키워드 & Null 조건부 할당 예시
public class User
{
    public string Name
    {
        get => field;
        set => field = value ?? throw new ArgumentNullException(nameof(value));
    }
}

User? user = GetUser();
user?.Name = "새 이름"; // user가 null이 아닐 때만 할당 실행
```

### C# 15 (2026, .NET 11)
* **유니온 타입 (`union`):** 여러 지정된 타입 중 하나의 값을 가질 수 있는 구별된 공용체(Discriminated Union)를 언어 차원에서 기본 지원.
* **닫힌 계층 구조 (Closed Hierarchies):** 특정 어셈블리 외부에서 상속할 수 없는 닫힌 상속 구조를 정의하여, `switch` 식에서 모든 하위 타입을 처리했는지 컴파일러가 완전성(Exhaustiveness) 검사.
* **확장 인덱서 (Extension Indexers):** 기존 타입에 외부에서 인덱서(`obj[i]`) 문법을 확장 추가 가능.
* **레이블 `break` 및 `continue`:** 중첩된 반복문에서 불필요한 플래그 변수 없이 바깥쪽 루프를 한 번에 탈출하거나 건너뛰기 지원.

```csharp
// C# 15 유니온 타입(Union) & 레이블 break 예시
public union Result<T>(T Success, Exception Error);

Result<int> res = 42;
string message = res switch
{
    int value => $"성공: {value}",
    Exception ex => $"실패: {ex.Message}"
};

outerLoop:
for (int i = 0; i < 5; i++)
{
    for (int j = 0; j < 5; j++)
    {
        if (i * j > 6) break outerLoop; // 바깥쪽 루프 즉시 탈출
    }
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. **C# 1.0 ~ 5.0**은 객체지향, 제네릭, LINQ, `async/await`라는 C#의 거대한 4대 기둥을 완성한 시기다.
2. **C# 6.0 ~ 11**은 Null 안전성, 패턴 매칭, `record` 불변성을 도입하며 버그를 줄이고 선언적 코드 스타일로 진화했다.
3. **C# 12 ~ 15**는 주 생성자, 컬렉션 식, `params Span<T>`, `field` 키워드, `union` 타입 등을 통해 **보일러플레이트 코드를 최소화하고 런타임 메모리 성능(Zero-allocation)을 극대화**하는 방향으로 발전하고 있다.