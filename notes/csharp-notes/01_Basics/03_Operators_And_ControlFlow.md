# 03. 연산자 및 흐름 제어

> **학습 목표:** C#의 주요 연산자(특히 Null 처리 연산자)의 동작 방식을 익히고, 조건문과 반복문을 활용해 프로그램의 실행 흐름을 제어한다.

---

## 1. 주요 연산자 (Operators)

기본적인 산술(`+`, `-`, `*`, `/`, `%`), 비교(`==`, `!=`, `>`, `<`), 논리(`&&`, `||`, `!`) 연산자 외에 C#에서 실무 빈도가 높은 핵심 연산자들이다.

### 삼항 조건 연산자 (`?:`)
간단한 `if-else` 조건문을 한 줄로 간결하게 표현할 때 사용한다.

```csharp
int score = 85;
string result = (score >= 60) ? "합격" : "불합격";
Console.WriteLine(result); // 출력: 합격
```

### Null 병합 연산자 (`??` 및 `??=`)
변수가 `null`일 경우 대체할 기본값을 지정할 때 매우 유용하다.

* **`a ?? b`**: `a`가 `null`이 아니면 `a`를 반환하고, `null`이면 `b`를 반환한다.
* **`a ??= b`**: `a`가 `null`일 때만 `a`에 `b`를 대입한다. (C# 8.0 이상)

```csharp
string? userName = null;

// userName이 null이므로 기본값 "Guest" 반환
string displayName = userName ?? "Guest"; 

// userName이 null이므로 "Anonymous"가 대입됨
userName ??= "Anonymous"; 
```

---

## 2. 조건문 (Conditional Statements)

### `if - else if - else` 문
조건식의 참(`true`)/거짓(`false`) 여부에 따라 분기한다. C#에서는 조건식 결과로 반드시 `bool` 타입만 허용된다. (C/C++처럼 `1`이나 `0` 사용 불가)

```csharp
int temperature = 28;

if (temperature >= 30)
{
    Console.WriteLine("폭염 주의보");
}
else if (temperature >= 20)
{
    Console.WriteLine("활동하기 좋은 날씨");
}
else
{
    Console.WriteLine("쌀쌀한 날씨");
}
```

### `switch` 문과 모던 `switch` 식 (Switch Expression)
하나의 변수 값을 여러 경우(Case)와 비교할 때 사용한다. C#에서는 각 `case` 블록 끝에 `break`나 `return`이 반드시 있어야 한다.

```csharp
// 1. 전통적인 switch 문
string day = "Mon";
switch (day)
{
    case "Mon":
    case "Tue":
        Console.WriteLine("주초입니다.");
        break;
    case "Fri":
        Console.WriteLine("불금입니다.");
        break;
    default:
        Console.WriteLine("평범한 날입니다.");
        break;
}

// 2. 모던 C#의 switch 식 (간결한 값 반환에 최적화)
string message = day switch
{
    "Mon" or "Tue" => "주초입니다.",
    "Fri" => "불금입니다.",
    _ => "평범한 날입니다." // default 역할 (Discard 패턴)
};
```

---

## 3. 반복문 (Loops)

### `for` 문 vs `while` 문
* **`for` 문:** 반복 횟수가 명확할 때 주로 사용한다.
* **`while` / `do-while` 문:** 특정 조건이 만족되는 동안 계속 반복할 때 사용한다. `do-while`은 조건과 무관하게 최소 1회 실행을 보장한다.

```csharp
// for 문 예시 (0부터 4까지 출력)
for (int i = 0; i < 5; i++)
{
    Console.Write($"{i} ");
}

// while 문 예시
int count = 3;
while (count > 0)
{
    Console.WriteLine($"카운트다운: {count}");
    count--;
}
```

### `foreach` 문 (컬렉션 순회)
배열이나 리스트 같은 컬렉션의 모든 요소를 처음부터 끝까지 차례대로 꺼내 읽을 때 사용한다. 인덱스 실수를 방지할 수 있어 가장 권장되는 순회 방식이다.

```csharp
string[] fruits = { "Apple", "Banana", "Cherry" };

foreach (string fruit in fruits)
{
    Console.WriteLine(fruit);
    // 주의: foreach 내부에서는 순회 중인 요소(fruit)의 값을 직접 수정할 수 없다.
}
```

---

## 4. 흐름 제어 키워드 (`break`, `continue`)

반복문 내부에서 실행 흐름을 강제로 조절할 때 사용한다.

| 키워드 | 동작 방식 |
| :--- | :--- |
| **`break`** | 현재 실행 중인 **반복문(또는 `switch`)을 즉시 완전히 탈출**한다. |
| **`continue`** | 현재 반복 회차의 나머지 코드를 건너뛰고 **다음 반복 회차로 즉시 이동**한다. |

```csharp
for (int i = 1; i <= 10; i++)
{
    if (i % 2 == 0)
        continue; // 짝수는 출력하지 않고 다음 숫자로 건너뜀

    if (i > 7)
        break;    // 7보다 커지면 반복문 완전 종료

    Console.WriteLine(i); // 출력 결과: 1, 3, 5, 7
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `??`(Null 병합 연산자)와 `switch` 식을 활용하면 불필요한 `if-else` 중첩을 크게 줄일 수 있다.
2. C#의 `if` 조건식에는 오직 `bool` 형식만 들어갈 수 있으며, `switch` 문의 각 `case`에는 반드시 `break`가 필요하다.
3. 배열이나 컬렉션을 단순히 조회할 때는 `for` 문보다 안전하고 가독성이 좋은 **`foreach`** 문을 우선 사용한다.