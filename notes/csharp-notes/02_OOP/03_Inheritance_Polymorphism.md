# 03. 상속과 다형성

> **학습 목표:** 기존 클래스를 확장하는 상속의 원리를 익히고, `virtual`과 `override`를 활용한 다형성(Polymorphism)을 구현한다.

---

## 1. 상속 (Inheritance)

기존 클래스(부모/기반 클래스)의 필드와 메서드를 새로운 클래스(자식/파생 클래스)가 물려받아 재사용하고 확장하는 기법이다. C#은 **단일 상속**만 지원한다.

```csharp
class Unit // 부모 클래스 (Base Class)
{
    public string Name { get; set; }

    public Unit(string name)
    {
        Name = name;
    }

    public void Move() => Console.WriteLine($"{Name}이(가) 이동합니다.");
}

class Knight : Unit // 자식 클래스 (Derived Class)
{
    public int Armor { get; set; }

    // base()를 통해 부모 클래스의 생성자를 먼저 호출해야 함
    public Knight(string name, int armor) : base(name)
    {
        Armor = armor;
    }
}
```

---

## 2. 다형성과 메서드 오버라이딩 (`virtual`, `override`)

다형성은 **같은 타입(부모 클래스)으로 참조하더라도 실제 인스턴스(자식 클래스)에 따라 다르게 동작**하는 성질이다.

* **`virtual`:** 부모 클래스에서 "자식 클래스가 이 메서드를 재정의할 수 있다"고 허용하는 키워드.
* **`override`:** 자식 클래스에서 부모의 `virtual` 메서드를 자신의 방식대로 재정의하는 키워드.

```csharp
class Monster
{
    public virtual void Attack()
    {
        Console.WriteLine("몬스터가 기본 공격을 합니다.");
    }
}

class Dragon : Monster
{
    public override void Attack()
    {
        base.Attack(); // 필요하다면 부모의 원래 기능도 호출 가능
        Console.WriteLine("드래곤이 화염 브레스를 내뿜습니다!");
    }
}

class Goblin : Monster
{
    public override void Attack()
    {
        Console.WriteLine("고블린이 단검을 휘두릅니다!");
    }
}

// 다형성 활용: 부모 타입 배열 하나로 서로 다른 자식 객체들을 일괄 제어
Monster[] monsters = { new Dragon(), new Goblin() };
foreach (Monster m in monsters)
{
    m.Attack(); // 실제 객체 타입에 맞는 오버라이딩된 메서드가 호출됨
}
```

---

## 3. 상속 제한 (`sealed`)과 형식 변환 (`is`, `as`)

### `sealed` 키워드
클래스나 `override` 메서드 앞에 붙이면 **더 이상 상속하거나 재정의할 수 없도록 봉인**한다.

```csharp
sealed class FinalBoss : Monster { } // 다른 클래스가 FinalBoss를 상속받을 수 없음
```

### 안전한 형변환 (`is`, `as`)
* **`is`:** 객체가 특정 타입인지 확인하여 `bool`을 반환한다. (패턴 매칭과 결합 가능)
* **`as`:** 지정된 타입으로 형변환을 시도하고, 실패하면 예외 대신 **`null`** 을 반환한다.

```csharp
Monster m = new Dragon();

if (m is Dragon dragon) // 타입 확인과 동시에 변수 할당
{
    Console.WriteLine("드래곤 확인 완료!");
}

Goblin? g = m as Goblin; // 변환 실패 시 null 반환 (예외 발생 안 함)
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 자식 클래스 생성 시 **`base(...)`** 를 통해 부모 클래스의 생성자에 필요한 인수를 전달해야 한다.
2. 진정한 다형성을 구현하려면 부모 메서드에 **`virtual`**, 자식 메서드에 **`override`** 를 반드시 짝지어 사용해야 한다. (`new` 키워드로 숨기는 것과 구분)
3. 업캐스팅된 부모 참조를 다시 자식으로 다운캐스팅할 때는 강제 캐스팅 `(Type)` 대신 안전한 **`is`** 또는 **`as`** 연산자를 사용한다.