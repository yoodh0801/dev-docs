# 03. 문자열(`std::string` / `string_view`)과 `new` / `delete`

> **학습 목표:** 안전한 문자열 클래스 `std::string`과 복사 없는 읽기 전용 뷰 `std::string_view`, 그리고 `new`/`delete` 및 `nullptr`을 이해한다.

---

## 1. `std::string`과 `std::string_view` (C++17)

C 스타일 `char*` 대신 길이를 자동 관리하는 `std::string`을 사용하고, 문자열을 읽기만 하는 함수 매개변수에는 메모리 할당/복사가 없는 **`std::string_view`**가 효율적이다.

```cpp
#include <iostream>
#include <string>
#include <string_view>

void Greet(std::string_view name) // 리터럴이든 std::string이든 복사 없이 참조
{
    std::cout << "Hello, " << name << '\n';
}

int main()
{
    std::string player = "Knight";
    player += "_01";
    Greet(player);
    Greet("Archer"); // 임시 std::string 할당 없음
    return 0;
}
```

---

## 2. `nullptr`과 `new` / `delete`

* **`nullptr` (C++11):** `NULL`(`0` 정수)과 달리 진짜 널 포인터 전용 타입(`std::nullptr_t`)이므로 함수 오버로딩 모호성을 없애준다.
* **`new` / `delete` vs `malloc` / `free`:** `new`/`delete`는 단순 메모리 할당 외에 **생성자와 소멸자를 자동으로 호출**한다.
* 배열 할당(`new int[10]`)은 반드시 **`delete[]`**로 해제해야 한다. *(단, 모던 C++에서는 raw `new`/`delete` 대신 `std::vector`나 [스마트 포인터](../04_Memory_RAII_Concurrency/01_RAII_And_SmartPointers.md)를 사용한다.)*

---

## 💡 핵심 요약 (Key Takeaways)

1. 문자열은 `std::string`으로 관리하고, 읽기 전용 전달에는 복사 없는 **`std::string_view`**를 우선 활용한다.
2. C++에서 널 포인터는 `NULL`이나 `0` 대신 **`nullptr`**을 사용한다.
3. 동적 할당은 직접 `new`/`delete`를 쓰기보다 컨테이너(`vector`)와 스마트 포인터(`unique_ptr`)에 맡기는 것이 표준이다.
