# 01. 클래스와 객체

> **학습 목표:** 객체지향 프로그래밍의 기본 단위인 클래스와 인스턴스(객체)의 관계를 이해하고, 생성자와 `this` 키워드를 올바르게 사용한다.

---

## 1. 클래스(Class)와 객체(Object)

* **클래스 (Class):** 객체를 생성하기 위한 **설계도**다. 데이터(필드)와 기능(메서드)을 하나로 묶어 정의한다.
* **객체 / 인스턴스 (Instance):** 클래스를 바탕으로 `new` 키워드를 통해 **힙(Heap) 메모리에 실체화된 데이터**다.

```csharp
class Player
{
    // 필드 (Field): 객체의 상태 데이터
    public string Name;
    public int Hp;

    // 메서드 (Method): 객체의 동작
    public void Attack()
    {
        Console.WriteLine($"{Name}이(가) 공격합니다! (현재 체력: {Hp})");
    }
}

// 객체 생성 및 사용
Player p1 = new Player();
p1.Name = "전사";
p1.Hp = 100;
p1.Attack();
```

---

## 2. 생성자(Constructor)와 소멸자(Finalizer)

### 생성자 (Constructor)
객체가 생성될 때(`new`) **가장 먼저 자동 호출되는 특수 메서드**로, 주로 필드를 초기화하는 역할을 한다.
* 클래스 이름과 동일하며 반환형이 없다.
* 생성자를 하나도 작성하지 않으면 컴파일러가 매개변수 없는 **기본 생성자**를 자동으로 만들어 준다.

```csharp
class Monster
{
    public string Type;
    public int Level;

    // 생성자 오버로딩
    public Monster() : this("슬라임", 1) // 아래 생성자를 호출하여 코드 중복 방지
    {
    }

    public Monster(string type, int level)
    {
        this.Type = type;   // this: 현재 인스턴스 자신을 가리킴
        this.Level = level;
    }
}
```

### 소멸자 (Finalizer)
객체가 가비지 컬렉터(GC)에 의해 메모리에서 수거될 때 호출된다(`~클래스명()`). C#에서는 GC가 메모리를 자동 관리하므로 직접 구현하는 일은 드물며, 비관리 리소스(파일, 네트워크 핸들 등) 해제가 필요할 때는 `IDisposable` 인터페이스와 `using` 문을 사용하는 것이 표준이다.

---

## 3. 정적 멤버 (`static`)

`static` 키워드가 붙은 필드나 메서드는 개별 인스턴스가 아닌 **클래스 자체에 소속**된다. 프로그램 시작 시 메모리에 한 번만 할당되며 모든 인스턴스가 공유한다.

```csharp
class GameManager
{
    public static int TotalPlayers = 0; // 모든 객체가 공유하는 정적 필드

    public GameManager()
    {
        TotalPlayers++;
    }

    public static void PrintStatus()
    {
        // 정적 메서드 내부에서는 인스턴스 멤버(this)에 접근할 수 없다.
        Console.WriteLine($"현재 접속자 수: {TotalPlayers}");
    }
}

// 객체 생성 없이 클래스 이름으로 직접 접근
GameManager.PrintStatus();
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 클래스는 설계도이며, `new` 연산자를 통해 힙 메모리에 할당된 실체가 **인스턴스**다.
2. 생성자 체이닝(`: this(...)`)을 활용하면 여러 생성자 간의 초기화 코드 중복을 깔끔하게 제거할 수 있다.
3. **`static` 멤버**는 인스턴스 생성 없이 클래스명으로 직접 접근하며, 모든 객체가 하나의 값을 공유한다.