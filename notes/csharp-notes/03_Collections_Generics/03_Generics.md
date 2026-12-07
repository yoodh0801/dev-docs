# 03. 제네릭 (Generics)

> **학습 목표:** 데이터 타입에 의존하지 않고 코드를 재사용할 수 있는 제네릭 클래스와 메서드를 작성하고, `where` 제약 조건을 적용한다.

---

## 1. 제네릭(Generics)의 개념과 장점

제네릭은 클래스나 메서드를 정의할 때 구체적인 데이터 타입을 지정하지 않고, **형식 매개변수(`<T>`)** 로 비워두었다가 실제 사용할 때 타입을 결정하는 기능이다.

* **타입 안전성 (Type Safety):** 컴파일 시점에 타입 오류를 잡아내므로 잘못된 형변환 예외를 방지한다.
* **성능 향상:** `object`를 사용할 때 발생하는 박싱/언박싱(Boxing/Unboxing) 비용이 전혀 없다.
* **코드 재사용성:** 타입마다 동일한 로직을 중복 작성할 필요가 없다.

---

## 2. 제네릭 클래스와 제네릭 메서드

```csharp
// 제네릭 클래스 정의
class Box<T>
{
    private T _content;

    public void Pack(T item) => _content = item;
    public T Unpack() => _content;
}

// 사용 예시
var intBox = new Box<int>();
intBox.Pack(42);
int number = intBox.Unpack(); // 형변환 불필요

// 제네릭 메서드 정의
void Swap<T>(ref T a, ref T b)
{
    T temp = a;
    a = b;
    b = temp;
}
```

---

## 3. 형식 매개변수 제약 조건 (`where T : ...`)

제네릭 타입 `T`에 아무 타입이나 들어오지 못하도록 조건을 걸면, `T` 타입 객체의 특정 메서드나 생성자를 내부에서 안전하게 호출할 수 있다.

| 제약 조건 | 의미 |
| :--- | :--- |
| **`where T : struct`** | `T`는 반드시 값 형식(Non-nullable)이어야 함 |
| **`where T : class`** | `T`는 반드시 참조 형식이어야 함 |
| **`where T : new()`** | `T`는 매개변수 없는 기본 생성자를 가져야 함 (`new T()` 호출 가능) |
| **`where T : BaseClass`** | `T`는 지정된 기반 클래스이거나 그 파생 클래스여야 함 |
| **`where T : IInterface`** | `T`는 지정된 인터페이스를 반드시 구현해야 함 |

```csharp
// IComparable 인터페이스를 구현한 타입만 받을 수 있도록 제한
T GetMax<T>(T a, T b) where T : IComparable<T>
{
    // 제약 조건 덕분에 CompareTo() 메서드 호출 가능!
    return a.CompareTo(b) > 0 ? a : b;
}

Console.WriteLine(GetMax(10, 20));           // 출력: 20
Console.WriteLine(GetMax("Apple", "Zoo"));   // 출력: Zoo
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 제네릭(`<T>`)은 **`object` 기반 코드의 단점(런타임 캐스팅 에러, 박싱/언박싱 성능 저하)을 완벽히 해결**한다.
2. 제네릭 내부에서 `T`의 특정 기능을 호출해야 한다면 **`where T : 인터페이스`** 제약 조건을 추가한다.