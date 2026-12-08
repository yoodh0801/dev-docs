# 01. 모던 C++ 핵심 기능 (`auto`, 구조적 바인딩, `optional`, `span`, Concepts)

> **학습 목표:** 모던 C++(C++11 ~ C++20)에서 코드의 안전성과 가독성을 크게 높여주는 핵심 문법과 유틸리티 타입을 익힌다.

---

## 1. 타입 추론(`auto`), 범위 기반 `for`, 구조적 바인딩

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> items = { {"Potion", 3}, {"Elixir", 1} };

    // C++17 구조적 바인딩(Structured Bindings) + 범위 기반 for
    for (const auto& [name, count] : items)
    {
        std::cout << name << ": " << count << '\n';
    }
    return 0;
}
```

* **`auto` 사용 시 주의:** 참조(`&`)와 `const`는 기본 추론에서 벗겨지므로 복사를 피하려면 **`const auto&`**를 명시해야 한다.

---

## 2. `std::optional`, `std::variant`, `std::span`, Concepts

* **`std::optional<T>` (C++17):** "값이 있을 수도, 없을 수도 있음"을 표현 (`-1`이나 `nullptr` 같은 매직 넘버 대체).
* **`std::variant<Ts...>` (C++17):** 타입 안전한 공용체(`union` 대체).
* **`std::span<T>` (C++20):** 배열, `std::vector`, `std::array` 등 **연속 메모리 구간**을 소유권/복사 없이 `(포인터 + 길이)`로 전달하는 뷰 (`std::string_view`의 일반화 버전).
* **Concepts (C++20):** 템플릿 매개변수가 만족해야 할 조건을 명확히 제한하여 난해한 템플릿 컴파일 에러를 방지한다.

```cpp
#include <concepts>
#include <optional>
#include <span>

template <std::integral T> // 정수형만 허용하는 Concept 제약
T Add(T a, T b) { return a + b; }

std::optional<int> FindIndex(std::span<const int> arr, int target)
{
    for (size_t i = 0; i < arr.size(); i++)
        if (arr[i] == target) return static_cast<int>(i);
    return std::nullopt;
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 맵/튜플 순회에는 **구조적 바인딩(`const auto& [k, v]`)**을 쓰면 `.first`/`.second`보다 훨씬 읽기 좋다.
2. 검색 실패 가능성이 있는 반환값에는 **`std::optional`**, 연속 배열 읽기 전달에는 **`std::span`**을 활용한다.
3. **Concepts(C++20)**를 적용하면 템플릿 타입 조건을 코드로 명시해 오류 메시지를 극적으로 개선할 수 있다.
