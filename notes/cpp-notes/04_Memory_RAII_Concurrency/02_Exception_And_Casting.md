# 02. 예외 처리와 C++ 4대 캐스트 연산자

> **학습 목표:** C++ 예외 처리(`try`/`catch`/`noexcept`)의 동작과, C 스타일 캐스팅 대신 쓰는 4가지 명시적 캐스트 연산자의 차이를 구분한다.

---

## 1. 예외 처리 (`try` / `catch` / `noexcept`)

```cpp
#include <iostream>
#include <stdexcept>

int Divide(int a, int b)
{
    if (b == 0)
        throw std::invalid_argument("0으로 나눌 수 없습니다.");
    return a / b;
}

int main()
{
    try
    {
        std::cout << Divide(10, 0) << '\n';
    }
    catch (const std::exception& e) // 예외는 const 참조로 잡아야 객체 잘림(Slicing) 방지
    {
        std::cerr << "예외 발생: " << e.what() << '\n';
    }
    return 0;
}
```

* **`noexcept`:** 이 함수는 예외를 던지지 않음을 컴파일러에 약속한다(이동 생성자·소멸자에 중요).

---

## 2. C++ 4대 캐스트 연산자

C 스타일 `(Type)expr` 캐스팅은 의도가 불분명하고 위험한 변환도 조용히 통과시키므로 아래 4가지를 구분해 사용한다.

| 캐스트 연산자 | 용도 | 검사 시점 |
| :--- | :--- | :---: |
| **`static_cast<T>`** | 논리적으로 허용되는 일반 형 변환 (`int` ↔ `double`, 업캐스팅 등) | 컴파일 타임 |
| **`dynamic_cast<T>`** | 상속 계층에서 안전한 다운캐스팅 (실패 시 포인터는 `nullptr`, 참조는 예외) | **런타임 (RTTI)** |
| **`const_cast<T>`** | `const` 또는 `volatile` 속성 제거/추가 (레거시 C API 연동 등 특수 목적) | 컴파일 타임 |
| **`reinterpret_cast<T>`** | 포인터 ↔ 정수, 무관한 포인터 간 비트 단위 저수준 재해석 (위험) | 컴파일 타임 |

---

## 💡 핵심 요약 (Key Takeaways)

1. 예외를 잡을 때는 값 복사로 인한 객체 잘림을 막기 위해 **`const std::exception&`** 형태로 받는다.
2. C 스타일 `(Type)` 캐스트 대신 **`static_cast`**를 기본으로 쓰고, 다형성 다운캐스팅에는 **`dynamic_cast`**를 사용한다.
3. `const_cast`로 원래 `const`였던 객체의 값을 수정하면 미정의 동작(UB)이 된다.
