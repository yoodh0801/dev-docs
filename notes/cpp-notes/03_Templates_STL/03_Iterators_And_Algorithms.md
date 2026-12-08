# 03. 반복자, STL 알고리즘(`<algorithm>`), 람다 표현식

> **학습 목표:** 컨테이너와 알고리즘을 연결하는 반복자(Iterator) 개념과 `<algorithm>` 주요 함수, C++ 람다 표현식을 조합해 사용한다.

---

## 1. 반복자 (Iterator)와 `<algorithm>`

STL은 데이터 저장(컨테이너)과 처리 로직(알고리즘)을 **반복자(`begin()`, `end()`)**를 통해 분리한다.

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> scores = { 40, 95, 70, 85, 60 };

    // 1. 정렬 (내림차순 람다 비교자 전달)
    std::sort(scores.begin(), scores.end(), [](int a, int b) {
        return a > b;
    });

    // 2. 조건에 맞는 첫 원소 찾기
    int threshold = 80;
    auto it = std::find_if(scores.begin(), scores.end(), [threshold](int s) {
        return s < threshold;
    });

    if (it != scores.end())
        std::cout << "80 미만 첫 점수: " << *it << '\n'; // 70

    // 3. Erase-Remove 관용구 (또는 C++20 std::erase_if)로 조건 원소 삭제
    std::erase_if(scores, [](int s) { return s < 70; });
    return 0;
}
```

---

## 2. 람다 표현식 캡처 목록 (`[]`)

```text
[캡처](매개변수) -> 반환형 { 본문 }
```

| 캡처 표기 | 의미 |
| :--- | :--- |
| `[]` | 외부 변수 캡처 안 함 |
| `[x]` / `[=]` | 외부 변수를 값(복사)으로 캡처 (람다 기본은 `const`이므로 수정 시 `mutable` 필요) |
| `[&x]` / `[&]` | 외부 변수를 참조로 캡처 *(람다가 변수 수명보다 오래 살면 댕글링 참조 주의!)* |

---

## 💡 핵심 요약 (Key Takeaways)

1. 직접 `for` 루프로 정렬·탐색을 구현하기보다 `<algorithm>`(`std::sort`, `std::find_if`, `std::count_if`)을 활용하면 의도가 명확하고 성능도 최적화된다.
2. 람다에서 `[&]` 참조 캡처를 쓸 때는 캡처한 지역 변수가 람다 실행 시점까지 살아 있는지 수명을 반드시 확인한다.
3. C++20부터는 `std::ranges::sort(scores)`처럼 반복자 쌍 없이 컨테이너를 직접 넘기는 Ranges 문법도 사용할 수 있다.
