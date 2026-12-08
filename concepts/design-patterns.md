[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [디자인 패턴 실전 가이드](../guides/design-patterns-in-practice.md) | [공통 필수 역량](../notes/game-developer-roadmap-notes/01_Introduction_Common.md)

---

# 💡 디자인 패턴 (Design Patterns) & SOLID 원칙

> **핵심 요약:** 디자인 패턴은 객체지향 설계에서 자주 반복되는 문제에 대해 검증된 재사용 가능한 해결 구조이며, 변경에 유연하고 읽기 쉬운 코드를 작성하기 위한 공통 어휘 역할을 합니다.

* **분류:** 소프트웨어 공학 / 객체지향 설계 (OOP)
* **관련 키워드:** `#DesignPatterns` `#SOLID` `#Singleton` `#Factory` `#Observer` `#State` `#Strategy` `#ObjectPool`

---

## 1. 개요 및 등장 배경 (Why)

초기에는 단순하던 코드도 기능이 추가되면서 거대한 `if-else` 분기문과 강하게 얽힌 클래스(강결합)로 변질되기 쉽습니다.

* GoF(Gang of Four) 디자인 패턴과 SOLID 설계 원칙은 **"변하는 부분과 변하지 않는 부분을 분리"**하여, 기존 코드를 최소한으로 건드리면서 새 기능을 확장할 수 있는 설계 구조를 제시합니다.
* 또한 팀원 간에 "여기 Observer 패턴으로 빼자", "투사체는 Object Pool 쓰자"처럼 **설계 의도를 한 단어로 소통**할 수 있게 해 줍니다.

---

## 2. SOLID 원칙과 대표 디자인 패턴 (How)

### 2.1 객체지향 설계 5원칙 (SOLID)

| 원칙 | 의미 | 핵심 요약 |
| :--- | :--- | :--- |
| **S (단일 책임, SRP)** | Single Responsibility | 클래스는 **변경되어야 할 이유(책임)**가 하나뿐이어야 함 |
| **O (개방-폐쇄, OCP)** | Open-Closed | 확장에는 열려 있고, 기존 코드 수정에는 닫혀 있어야 함 |
| **L (리스코프 치환, LSP)** | Liskov Substitution | 자식 타입은 부모 타입을 완전히 대체해 동작할 수 있어야 함 |
| **I (인터페이스 분리, ISP)** | Interface Segregation | 거대한 하나의 인터페이스보다 역할별 작은 인터페이스로 분리 |
| **D (의존관계 역전, DIP)** | Dependency Inversion | 구체 클래스가 아니라 추상(인터페이스)에 의존해야 함 |

### 2.2 자주 쓰이는 핵심 패턴 (생성 · 구조 · 행동)

#### 1) 생성 패턴 (Creational) — 객체 생성 방식 캡슐화
* **싱글톤 (Singleton):** 인스턴스가 단 하나만 존재함을 보장하고 전역 접근점을 제공 (예: 사운드/설정 매니저). *남용 시 전역 상태와 테스트 난이도가 높아지므로 주의.*
* **팩토리 메서드 / 추상 팩토리 (Factory):** 생성할 구체 클래스의 결정을 서브클래스나 팩토리에 위임해 호출부의 결합도를 낮춤 (예: 몬스터/아이템 타입별 스폰).
* **빌더 (Builder):** 복잡한 생성 인자를 단계별로 가독성 있게 조립.
* **오브젝트 풀 (Object Pool, 게임 필수 패턴):** 총알, 이펙트, 적 유닛을 매번 생성(`new`)·파괴(`Destroy`)하지 않고 미리 만들어 재사용함으로써 **GC(가비지 컬렉션) 스파이크를 방지**합니다.

#### 2) 구조 패턴 (Structural) — 클래스·객체 조합
* **어댑터 (Adapter):** 호환되지 않는 두 인터페이스를 중간에서 변환해 연결 (예: 서드파티 SDK 래핑).
* **데코레이터 (Decorator):** 상속 없이 객체를 감싸 새로운 기능/버프를 동적으로 덧붙임.
* **퍼사드 (Facade):** 복잡한 서브시스템 집합에 대해 단순화된 단일 창구 인터페이스 제공.

#### 3) 행동 패턴 (Behavioral) — 객체 간 책임 분배와 통신
* **옵저버 (Observer):** 한 객체의 상태 변화를 구독 중인 여러 객체에 자동 통지 (예: 체력 변화 → UI 체력바, 사운드, 업적 시스템 갱신).
* **상태 (State):** 객체의 내부 상태(Idle, Move, Attack, Dead)에 따라 행동을 별도 상태 객체로 분리해 거대한 `switch`문 제거.
* **전략 (Strategy):** 알고리즘/행동(예: AI 공격 패턴, 정렬·할인 정책)을 인터페이스로 캡슐화해 런타임에 교체 가능하게 함.
* **커맨드 (Command):** 요청을 객체로 캡슐화하여 실행 취소(Undo/Redo), 입력 리매핑, 리플레이 기록을 구현.

---

## 3. 자주 혼동되는 패턴 비교

| 비교 대상 | 차이점 |
| :--- | :--- |
| **Strategy vs State** | **Strategy**는 외부에서 알맞은 알고리즘을 선택·주입해 교체하고, **State**는 상태 자체(또는 컨텍스트)가 조건에 따라 다음 상태로 전이함 |
| **Factory vs Builder** | **Factory**는 어떤 종류의 객체를 만들지 결정해 반환하고, **Builder**는 많은 옵션을 가진 하나의 복합 객체를 단계적으로 조립함 |
| **Observer vs Event/Pub-Sub** | **Observer**는 주제(Subject)가 옵저버 목록을 직접 알고 통지하며, **Pub-Sub(메시지 버스)**는 중간 브로커를 두어 발행자와 구독자가 서로를 전혀 모름 |

---

## 4. 예제 코드 (Observer 패턴 — C# 이벤트 활용)

```csharp
using System;

public class PlayerHealth
{
    public event Action<int>? OnHealthChanged;
    private int _hp = 100;

    public void TakeDamage(int amount)
    {
        _hp = Math.Max(0, _hp - amount);
        OnHealthChanged?.Invoke(_hp); // UI, 사운드 등 구독자들에게 알림
    }
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **과잉 설계(Over-Engineering) 경계:** 모든 코드에 패턴을 억지로 끼워 넣으면 클래스 파일만 늘어나고 오히려 읽기 어려워집니다. **"지금 실제로 자주 변하거나 중복되는 지점"**이 보일 때 도입하는 것이 맞습니다.
* **싱글톤 남용 문제:** 편하다는 이유로 모든 매니저를 싱글톤으로 만들면 의존성이 숨겨져 단위 테스트와 멀티플레이어/다중 씬 확장이 어려워집니다. 가능하면 **생성자/인터페이스 주입(DI)**이나 명시적 참조 전달을 우선 고려하세요.
* **Observer 구독 해제 누락:** 이벤트/옵저버를 등록하고 객체 파괴 시 해제(`-=`)하지 않으면 메모리 누수(Memory Leak)와 파괴된 객체 참조 오류가 발생합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 디자인 패턴의 본질은 암기가 아니라 **결합도를 낮추고 변경되는 부분을 캡슐화(SOLID)**하는 데 있습니다.
2. 게임·애플리케이션 실무에서는 **Observer, State, Strategy, Factory, Command, Object Pool**이 특히 자주 활용됩니다.
3. 단순한 코드에는 단순한 구조를 유지하고, **변화와 확장의 고통이 실제로 발생했을 때** 패턴을 적용하는 것이 가장 좋습니다.

---

## 🔗 참고 자료

- [Refactoring.Guru - 디자인 패턴 카탈로그 (한글)](https://refactoring.guru/ko/design-patterns)
- [Game Programming Patterns (원서 무료 웹북)](https://gameprogrammingpatterns.com/)
- 관련 문서: [디자인 패턴 실전 적용 및 리팩토링 가이드](../guides/design-patterns-in-practice.md) · [C# 대리자와 이벤트](../notes/csharp-notes/04_Delegates_LINQ/01_Delegates_And_Events.md)
