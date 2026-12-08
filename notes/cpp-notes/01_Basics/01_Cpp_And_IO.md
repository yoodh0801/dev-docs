# 01. C와의 차이, 입출력(`iostream`), 네임스페이스

> **학습 목표:** C++의 기본 프로그램 구조와 `<iostream>` 스트림 입출력, `namespace`를 통한 이름 충돌 방지 방법을 익힌다.

---

## 1. C++ 기본 구조와 입출력

C++은 C의 문법적 토대 위에 **객체지향(OOP)**, **제네릭 프로그래밍(Templates)**, **RAII 기반 자원 관리**를 결합한 멀티 패러다임 언어다.

```cpp
#include <iostream>

namespace GameEngine
{
    void Log(const char* msg)
    {
        std::cout << "[Log] " << msg << '\n';
    }
}

int main()
{
    int level = 0;
    std::cout << "레벨 입력: ";
    std::cin >> level;
    std::cout << "현재 레벨은 " << level << "입니다.\n";

    GameEngine::Log("초기화 완료");
    return 0;
}
```

---

## 2. `std::endl` vs `'\n'` & `using namespace std;` 주의점

* **`std::endl` vs `'\n'`:** `std::endl`은 줄바꿈과 동시에 출력 버퍼를 강제로 비우기(`flush`) 때문에 반복문에서 사용하면 I/O 성능이 크게 저하된다. 일반적인 줄바꿈에는 **`'\n'`**을 사용한다.
* **헤더 파일에서 `using namespace std;` 금지:** 헤더(`.h`/`.hpp`)에 `using namespace std;`를 쓰면 해당 헤더를 포함하는 모든 파일에 `std` 이름이 풀려 이름 충돌(예: `std::count`, `std::distance`)을 유발한다.

---

## 💡 핵심 요약 (Key Takeaways)

1. `std::cout` / `std::cin`은 타입을 자동으로 판별하므로 `printf`의 서식 지정자(`%d`) 실수를 줄여준다.
2. 대량 출력 시에는 `std::endl` 대신 **`'\n'`**을 사용해 불필요한 버퍼 플러시를 피한다.
3. `namespace`로 모듈을 분리하고, 헤더 파일에서는 `using namespace` 사용을 피한다.
