# 01. 함수/클래스 템플릿 기초와 특수화

> **학습 목표:** 타입에 독립적인 제네릭 코드를 작성하는 C++ 템플릿의 동작 원리(컴파일 타임 인스턴스화)와 특수화 개념을 익힌다.

---

## 1. 함수 템플릿과 클래스 템플릿

C++ 템플릿은 실행 시점이 아니라 **컴파일 타임**에 실제 전달된 타입에 맞는 코드를 생성(Instantiation)하므로 런타임 오버헤드가 없다(Zero-cost Abstraction).

```cpp
#include <iostream>

template <typename T>
T Clamp(T value, T minVal, T maxVal)
{
    if (value < minVal) return minVal;
    if (value > maxVal) return maxVal;
    return value;
}

template <typename T, size_t N> // 비타입(Non-type) 템플릿 매개변수도 가능
class FixedBuffer
{
    T m_data[N]{};
public:
    constexpr size_t Size() const { return N; }
};
```

---

## 2. 템플릿 특수화 & 헤더 위치 규칙

* **템플릿 특수화 (Specialization):** 특정 타입(`const char*` 등)에 대해서만 다른 구현을 제공하고 싶을 때 사용한다.
* **템플릿 구현은 헤더에 작성:** 컴파일러가 호출 시점에 실제 타입의 코드를 생성해야 하므로, 템플릿 선언과 정의는 일반적으로 모두 **헤더 파일(`.h` / `.hpp`)**에 작성한다.

---

## 💡 핵심 요약 (Key Takeaways)

1. C++ 템플릿은 컴파일 타임에 타입별 코드를 생성하므로 C# 제네릭의 박싱이나 런타임 타입 비용이 없다.
2. 템플릿은 구현부까지 컴파일러가 볼 수 있어야 하므로 보통 **헤더 파일**에 함께 둔다.
3. C++20부터는 `requires` / `concept`를 통해 템플릿 타입 제약을 훨씬 깔끔하게 표현할 수 있다.
