# 03. 상속과 다형성 (`virtual`, `override`, `vtable`)

> **학습 목표:** C++ 가상 함수와 동적 바인딩(`vtable`), `override`/`final` 키워드, 가상 소멸자의 필요성, 순수 가상 함수(인터페이스)를 이해한다.

---

## 1. 가상 함수와 `override`

C++의 멤버 함수는 기본적으로 정적 바인딩(컴파일 타임 결정)되므로, 부모 포인터/참조를 통해 자식 메서드를 다형적으로 호출하려면 **`virtual`**을 붙여야 한다.

```cpp
#include <iostream>

class Character
{
public:
    // 다형성 기반 클래스의 소멸자는 반드시 virtual 이어야 함!
    virtual ~Character() = default;

    // 순수 가상 함수 (= 0): 자식 클래스에서 반드시 구현해야 하는 인터페이스 역할
    virtual void Attack() const = 0;
};

class Warrior : public Character
{
public:
    void Attack() const override
    {
        std::cout << "검으로 베기!\n";
    }
};
```

* **`override` (C++11):** 부모 가상 함수를 정확히 재정의하는지 컴파일러가 검증해 오타나 시그니처 불일치 버그를 막아준다.
* **`final`:** 더 이상 하위 클래스에서 오버라이딩하거나 상속하지 못하게 막는다.

---

## 2. 가상 함수 테이블 (`vtable`)과 가상 소멸자

* `virtual` 함수가 하나라도 있는 클래스는 객체 내부에 **`vptr`**(가상 테이블 포인터)을 숨겨 가지며, 런타임에 실제 객체 타입의 **`vtable`**을 조회해 함수를 호출한다.
* **가상 소멸자가 필수인 이유:** `Character* c = new Warrior(); delete c;` 실행 시 부모 소멸자가 `virtual`이 아니면 `Warrior`의 소멸자가 호출되지 않아 **자원 누수**가 발생한다.

---

## 💡 핵심 요약 (Key Takeaways)

1. 다형적 재정의가 필요한 메서드는 부모에 **`virtual`**, 자식에 **`override`**를 명시한다.
2. 상속용 기반 클래스의 소멸자는 반드시 **`virtual`**로 선언해야 파생 클래스 소멸자가 정상 호출된다.
3. 모든 메서드가 순수 가상 함수(`= 0`)이고 멤버 변수가 없는 클래스로 C++의 인터페이스를 표현한다.
