# 01. 클래스, 접근 제어자, 생성자 초기화 리스트, 소멸자

> **학습 목표:** C++ 클래스의 기본 구조와 `struct` vs `class` 차이, 멤버 초기화 리스트의 중요성, 소멸자의 결정적 호출 시점을 이해한다.

---

## 1. `class` vs `struct` 및 접근 제어자

C++에서 `struct`와 `class`의 문법적 차이는 단 하나, **기본 접근 제어자와 기본 상속 방식**뿐이다.
* `class`: 기본 `private`
* `struct`: 기본 `public` (주로 단순 데이터 묶음 DTO에 사용)

---

## 2. 멤버 초기화 리스트 (Member Initializer List)

생성자 본문 `{ ... }` 안에서 대입하는 대신 `: member(value)` 형태로 초기화하면 **기본 생성 → 대입** 2단계 비용을 피할 수 있고, `const` 멤버나 참조(`&`) 멤버도 초기화할 수 있다.

```cpp
#include <iostream>
#include <string>

class Monster
{
private:
    std::string m_name;
    int m_hp;

public:
    // 멤버 초기화 리스트 사용 (권장)
    Monster(std::string name, int hp)
        : m_name(std::move(name)), m_hp(hp)
    {
        std::cout << m_name << " 생성\n";
    }

    ~Monster()
    {
        // 스코프 종료 또는 delete 시 즉시 자동 호출 (결정적 소멸)
        std::cout << m_name << " 소멸\n";
    }
};
```

---

## 💡 핵심 요약 (Key Takeaways)

1. C++에서 `struct`와 `class`의 차이는 기본 접근 지정자(`public` vs `private`)뿐이다.
2. 생성자에서는 본문 대입보다 **멤버 초기화 리스트(`: a(x), b(y)`)**를 사용하는 것이 성능과 문법(`const`/참조) 면에서 유리하다.
3. C++ 소멸자는 GC에 의존하지 않고 **객체 수명이 끝나는 즉시 결정적(Deterministic)으로 호출**된다.
