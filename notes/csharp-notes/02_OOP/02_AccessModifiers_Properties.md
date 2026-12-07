# 02. 접근 제한자와 프로퍼티

> **학습 목표:** 정보 은닉(캡슐화)을 위한 접근 제한자의 범위를 이해하고, 필드를 안전하게 노출하는 프로퍼티(Property) 문법을 익힌다.

---

## 1. 접근 제한자 (Access Modifiers)

외부로부터 객체 내부의 민감한 데이터를 보호(캡슐화)하기 위해 접근 범위를 제한한다.

| 접근 제한자 | 접근 가능 범위 |
| :--- | :--- |
| **`public`** | 제한 없음 (모든 외부 코드에서 접근 가능) |
| **`private`** | **같은 클래스 내부**에서만 접근 가능 (클래스 멤버의 기본값) |
| **`protected`** | 같은 클래스 내부 + **파생(자식) 클래스**에서 접근 가능 |
| **`internal`** | **같은 어셈블리(프로젝트)** 내부에서만 접근 가능 (클래스 자체의 기본값) |
| **`protected internal`** | 같은 프로젝트 내부 또는 다른 프로젝트의 자식 클래스에서 접근 가능 |

---

## 2. 프로퍼티 (Property)

필드는 `private`으로 숨기고, 외부에는 `get`(읽기)과 `set`(쓰기) 접근자를 통해 안전하게 값을 읽고 쓸 수 있게 해주는 기능이다.

### 기본 프로퍼티와 유효성 검사
```csharp
class Character
{
    private int _hp; // 실제 데이터를 담는 private 필드 (Backing Field)

    public int Hp
    {
        get { return _hp; }
        set 
        { 
            // 잘못된 값이 들어오는 것을 방어 (캡슐화의 핵심)
            _hp = (value < 0) ? 0 : value; 
        }
    }
}
```

### 자동 구현 프로퍼티 (Auto-Implemented Property)
별도의 유효성 검사 로직이 필요 없을 때는 컴파일러가 숨겨진 필드를 자동으로 생성하도록 축약할 수 있다.

```csharp
class Item
{
    // 읽기와 쓰기 모두 가능
    public string Name { get; set; }

    // 외부에서는 읽기만 가능, 내부에서만 수정 가능
    public int Price { get; private set; }

    // init 접근자 (C# 9.0+): 객체 초기화 시점에만 값을 설정하고 이후 불변(Read-only)
    public int Id { get; init; }

    public Item(int price)
    {
        Price = price;
    }
}

// 객체 이니셜라이저와 init 활용
var sword = new Item(500) { Id = 1, Name = "철검" };
// sword.Id = 2; // 컴파일 에러! 초기화 이후 수정 불가
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 객체의 상태(필드)는 원칙적으로 **`private`** 으로 감추고, 외부 소통 창구만 **`public` 프로퍼티**로 열어두어야 한다.
2. `set` 접근자 내부의 **`value`** 키워드는 외부에서 대입하려는 값을 의미하며, 이를 통해 데이터 무결성을 검증할 수 있다.
3. 불변 객체를 만들 때는 `private set`이나 **`init`** 접근자를 적극 활용한다.