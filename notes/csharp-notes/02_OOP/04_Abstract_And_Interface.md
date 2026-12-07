# 04. 추상 클래스와 인터페이스

> **학습 목표:** 추상 클래스(`abstract`)와 인터페이스(`interface`)의 차이점을 이해하고, 상황에 맞는 설계 도구를 선택할 수 있다.

---

## 1. 추상 클래스 (`abstract`)

미완성 설계도 역할을 하는 클래스로, **직접 인스턴스(`new`)를 생성할 수 없으며** 반드시 상속을 통해서만 사용할 수 있다. 일반 메서드(구현부 있음)와 추상 메서드(구현부 없음)를 함께 가질 수 있다.

```csharp
abstract class Shape
{
    public string Color { get; set; } = "Black"; // 일반 프로퍼티 가능

    // 추상 메서드: 자식 클래스에서 반드시 override 해야 함
    public abstract double GetArea();

    public void PrintInfo() => Console.WriteLine($"색상: {Color}, 넓이: {GetArea()}");
}

class Circle : Shape
{
    public double Radius { get; set; }
    public override double GetArea() => Math.PI * Radius * Radius;
}
```

---

## 2. 인터페이스 (`interface`)

클래스가 반드시 구현해야 할 **기능(계약, Contract)의 목록**만 정의한 명세서다. C#은 클래스 다중 상속이 불가능하지만, **인터페이스는 여러 개를 동시에 구현(다중 구현)** 할 수 있다.

* 관례적으로 인터페이스 이름은 대문자 **`I`** 로 시작한다. (예: `IDisposable`, `IComparable`)

```csharp
interface IDamageable
{
    void TakeDamage(int amount);
}

interface IInteractable
{
    void Interact();
}

// 하나의 클래스가 여러 인터페이스를 동시에 구현 가능
class TreasureChest : IDamageable, IInteractable
{
    public void TakeDamage(int amount) => Console.WriteLine($"상자가 {amount}의 피해를 입었습니다.");
    public void Interact() => Console.WriteLine("상자를 열어 보물을 획득했습니다!");
}
```

---

## 3. 추상 클래스 vs 인터페이스 비교

| 비교 기준 | 추상 클래스 (`abstract class`) | 인터페이스 (`interface`) |
| :--- | :--- | :--- |
| **핵심 개념** | **"~는 ~이다" (IS-A)** 관계의 계층적 상속 | **"~할 수 있다" (CAN-DO)** 관계의 기능 부여 |
| **다중 상속/구현** | **단일 상속**만 가능 | **다중 구현** 가능 |
| **멤버 구성** | 필드, 생성자, 일반 메서드, 추상 메서드 모두 가능 | 메서드, 프로퍼티, 이벤트 시그니처 (인스턴스 필드 불가) |
| **접근 제한자** | `public`, `protected`, `private` 등 자유롭게 사용 | 기본적으로 모두 `public`으로 취급 |

---

## 💡 핵심 요약 (Key Takeaways)

1. 여러 클래스가 **공통된 상태(필드)와 기본 로직을 공유**해야 할 때는 **추상 클래스**를 사용한다.
2. 서로 관련 없는 클래스들에 **공통된 행동 규약(기능)을 부여**하거나 다중 상속의 효과가 필요할 때는 **인터페이스**를 사용한다.