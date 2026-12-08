[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [디자인 패턴 개념](../concepts/design-patterns.md) | [C# 추상 클래스와 인터페이스](../notes/csharp-notes/02_OOP/04_Abstract_And_Interface.md)

---

# 🛠️ 디자인 패턴 실전 적용 및 리팩토링 가이드

> **목적:** 거대한 `if-else` / `switch` 분기문, 강한 결합, 반복 생성 비용 등 실제 코드에서 자주 마주치는 문제를 **Strategy, State, Factory, Object Pool** 패턴으로 안전하게 리팩토링하는 방법을 익힙니다.

* **대상 환경:** C# / .NET (객체지향 언어 전반에 동일 원리 적용 가능)
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] 인터페이스, 다형성, SOLID 원칙 기초 이해 ([디자인 패턴 개념 정리](../concepts/design-patterns.md) 참고)
- [ ] 기존 동작을 검증할 수 있는 테스트 또는 실행 환경

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 패턴을 적용하기 전 판단 기준 확인하기

무작정 패턴을 먼저 고르기보다 아래 신호가 보일 때 리팩토링을 시작합니다.

| 코드 악취 (Code Smell) | 고려할 패턴 | 기대 효과 |
| :--- | :--- | :--- |
| 타입/모드별 `switch` 문이 여러 메서드에 복붙됨 | **Strategy** 또는 **Factory** | 새 타입 추가 시 기존 코드 수정 최소화(OCP) |
| 캐릭터 상태(`Idle`, `Attack`, `Stun`) 조건 플래그가 뒤엉킴 | **State** | 상태별 진입/갱신/종료 책임을 독립 클래스로 분리 |
| 한 이벤트 뒤에 UI·사운드·로그 호출 코드가 줄줄이 붙음 | **Observer (Event)** | 발행자와 반응자의 의존성 제거 |
| 프레임마다 총알/파티클을 `new`·`Destroy` 반복해 프레임 드롭 | **Object Pool** | 메모리 재할당 및 GC 부하 감소 |

---

### Step 2. `switch` 분기문을 Strategy + Factory로 리팩토링하기

#### 리팩토링 전 (새 무기 타입이 늘 때마다 `Attack` 수정 필요)

```csharp
public class WeaponSystem
{
    public int CalculateDamage(string weaponType, int baseAttack)
    {
        return weaponType switch
        {
            "Sword" => baseAttack + 10,
            "Bow"   => (int)(baseAttack * 1.2),
            "Staff" => baseAttack * 2,
            _ => baseAttack
        };
    }
}
```

#### 리팩토링 후 (인터페이스 분리 + 팩토리 매핑)

```csharp
public interface IAttackStrategy
{
    int CalculateDamage(int baseAttack);
}

public class SwordAttack : IAttackStrategy { public int CalculateDamage(int b) => b + 10; }
public class BowAttack   : IAttackStrategy { public int CalculateDamage(int b) => (int)(b * 1.2); }
public class StaffAttack : IAttackStrategy { public int CalculateDamage(int b) => b * 2; }

public static class AttackStrategyFactory
{
    private static readonly Dictionary<string, Func<IAttackStrategy>> Map = new()
    {
        ["Sword"] = () => new SwordAttack(),
        ["Bow"]   = () => new BowAttack(),
        ["Staff"] = () => new StaffAttack()
    };

    public static IAttackStrategy Create(string weaponType) =>
        Map.TryGetValue(weaponType, out var creator)
            ? creator()
            : throw new ArgumentException($"Unknown weapon: {weaponType}");
}
```

---

### Step 3. State 패턴으로 상태 전이 정리하기

플래그(`bool isJumping`, `bool isAttacking`, `bool isStunned`) 조합 대신 현재 상태 객체 하나만 유지합니다.

```csharp
public interface IPlayerState
{
    void Enter();
    void Update();
    void Exit();
}

public class PlayerStateMachine
{
    private IPlayerState? _current;

    public void ChangeState(IPlayerState nextState)
    {
        _current?.Exit();
        _current = nextState;
        _current.Enter();
    }

    public void Tick() => _current?.Update();
}
```

---

### Step 4. Object Pool로 반복 객체 생성 최적화하기

```csharp
public class SimplePool<T> where T : class, new()
{
    private readonly Stack<T> _pool = new();

    public T Rent() => _pool.Count > 0 ? _pool.Pop() : new T();

    public void Return(T item) => _pool.Push(item);
}
```

> **주의:** 풀에 반납(`Return`)할 때는 이전 사용 시 변경된 상태(체력, 위치, 속도, 활성화 플래그)를 반드시 초기화해야 버그를 막을 수 있습니다.

---

## 3. 동작 확인 (Verification)

1. **기존 동작 보존 확인:** 리팩토링 전후에 동일한 입력에 대해 같은 출력/상태가 나오는지 단위 테스트 또는 플레이 테스트로 검증합니다.
2. **확장 용이성 점검:** 새 무기(`Axe`)나 새 상태(`Dash`)를 하나 추가할 때 기존 핵심 로직(`Player`, `WeaponSystem`)을 건드리지 않고 새 클래스만 추가해 연결할 수 있는지 확인합니다.

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 문제 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 패턴을 적용했더니 클래스가 너무 많아지고 오히려 추적이 어려움 | 변경 가능성이 거의 없는 단순 로직에 과잉 설계(Over-Engineering) 적용 | 분기 2~3개 수준의 단순 코드는 `switch`/함수 하나로 유지하고, 실제 확장 수요가 생길 때 패턴 도입 |
| Singleton 매니저들 사이에 초기화 순서 꼬임(NullReference) | 전역 싱글톤들이 생성자/초기화 시점에 서로를 참조함 | 명시적 진입점(Bootstrap)에서 초기화 순서를 제어하거나 생성자 의존성 주입(DI)으로 전환 |
| Object Pool에서 꺼낸 오브젝트가 이전 위치/상태 그대로 나타남 | `Return` 시 상태 초기화 누락 또는 이미 반납된 객체를 중복 반납함 | `ResetState()` 호출 강제 및 반납 상태 체크 플래그/집합으로 중복 반납 방지 |
| Observer 이벤트 구독 후 씬 전환·객체 삭제 시 에러 발생 | 소멸 시점에 `event -= handler` 구독 해제를 누락함 | 생명주기 종료 메서드(`OnDestroy`, `Dispose`)에서 반드시 구독 해제 수행 |

---

## 🔗 참고 자료

- [Refactoring.Guru - 리팩토링 기법](https://refactoring.guru/ko/refactoring)
- [Game Programming Patterns - Design Patterns Revisited](https://gameprogrammingpatterns.com/contents.html)
- 관련 문서: [디자인 패턴 개념 정리](../concepts/design-patterns.md) · [자료구조 개념 정리](../concepts/data-structures.md)
