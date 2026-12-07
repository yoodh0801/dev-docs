# 01. Null 안전성 (Null Safety)

> **학습 목표:** 악명 높은 `NullReferenceException`을 컴파일 타임에 예방하기 위한 Nullable 참조 형식(`?`)과 Null 관련 연산자들을 마스터한다.

---

## 1. Nullable 참조 형식 (Nullable Reference Types)

C# 8.0부터 도입된 기능으로, 참조 형식 변수에 `null`이 들어갈 수 있는지 없는지를 컴파일러가 추적하여 경고를 띄워준다.

```csharp
#nullable enable

string nonNullName = "홍길동";
// nonNullName = null; // ⚠️ 컴파일러 경고! null을 허용하지 않는 변수임

string? nullableName = null; // 타입 뒤에 '?'를 붙여 null 허용을 명시
```

---

## 2. Null 안전 연산자 총정리

| 연산자 | 이름 | 동작 설명 |
| :--- | :--- | :--- |
| **`?.`** | Null 조건부 연산자 | 왼쪽 피연산자가 `null`이 아니면 멤버에 접근하고, `null`이면 즉시 `null` 반환 (예외 방지) |
| **`?[]`** | Null 조건부 인덱서 | 배열이나 리스트가 `null`이 아닐 때만 요소에 접근 |
| **`??`** | Null 병합 연산자 | 왼쪽이 `null`이면 오른쪽 기본값을 반환 |
| **`??=`** | Null 병합 할당 연산자 | 왼쪽 변수가 `null`일 때만 오른쪽 값을 대입 |
| **`!`** | Null 용서 연산자 | 컴파일러에게 "이 값은 절대 null이 아님을 내가 보증한다"고 알림 (남용 주의) |

```csharp
class Order
{
    public Customer? Buyer { get; set; }
}

class Customer
{
    public string? Address { get; set; }
}

Order? order = new Order();

// ?. 와 ?? 를 체이닝하여 한 줄로 안전하게 접근
string city = order?.Buyer?.Address ?? "주소 미등록";
Console.WriteLine(city); // 출력: 주소 미등록 (NullReferenceException 발생 안 함)
```

---

## 3. 패턴 매칭을 활용한 Null 체크 (`is null`, `is not null`)

연산자 오버로딩(`==`)의 영향을 받지 않고 순수하게 `null` 여부를 검사할 수 있는 가장 명확한 현대적 문법이다.

```csharp
if (order is not null)
{
    Console.WriteLine("유효한 주문입니다.");
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 불필요한 `null` 허용(`?`)을 줄이고, `null`일 수 있는 객체에 접근할 때는 **`?.`** 와 **`??`** 연산자를 결합해 방어 코드를 간결하게 작성한다.
2. `null` 비교 시에는 `!= null` 대신 가독성과 정확성이 뛰어난 **`is not null`** 패턴을 사용한다.