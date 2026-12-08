# 01. RAII 원칙과 스마트 포인터 (`unique_ptr`, `shared_ptr`, `weak_ptr`)

> **학습 목표:** C++ 자원 관리의 핵심 철학인 RAII를 이해하고, `<memory>`의 스마트 포인터를 이용해 메모리 누수와 순환 참조를 원천 차단한다.

---

## 1. RAII (Resource Acquisition Is Initialization)

**자원 획득은 초기화다:** 동적 메모리, 파일 핸들, 뮤텍스 락 같은 자원을 객체의 생성자에서 획득하고, **소멸자에서 자동으로 해제**하도록 묶는 C++의 핵심 설계 원칙이다.
* 예외가 발생해 함수가 중간에 빠져나가더라도 스택 객체의 소멸자는 반드시 호출되므로 자원 누수가 일어나지 않는다.

---

## 2. 스마트 포인터 3종 (`<memory>`)

| 스마트 포인터 | 소유권 모델 | 특징 및 사용 기준 |
| :--- | :--- | :--- |
| **`std::unique_ptr<T>`** | **단독 소유** | 복사 불가, `std::move`로만 이동. raw 포인터와 성능 차이 거의 없음(**기본 선택 1순위**) |
| **`std::shared_ptr<T>`** | **공유 소유** | 참조 카운트(Reference Count)가 `0`이 될 때 자동 해제. 여러 곳에서 수명을 공유할 때만 사용 |
| **`std::weak_ptr<T>`** | **비소유 관찰** | 참조 카운트를 올리지 않음. **`shared_ptr` 순환 참조(Circular Reference) 끊기** 용도 |

```cpp
#include <iostream>
#include <memory>

struct Enemy
{
    int hp = 100;
    ~Enemy() { std::cout << "Enemy 자동 해제\n"; }
};

int main()
{
    // new 직접 호출 대신 make_unique / make_shared 사용 권장 (예외 안전성 + 성능)
    auto boss = std::make_unique<Enemy>();
    auto sharedBoss = std::make_shared<Enemy>();
    std::weak_ptr<Enemy> observer = sharedBoss;

    // weak_ptr은 직접 역참조 불가 -> lock()으로 생존 확인 후 임시 shared_ptr 획득
    if (auto locked = observer.lock())
    {
        std::cout << "생존 중 HP: " << locked->hp << '\n';
    }
    return 0;
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 모던 C++에서는 `new`/`delete`를 직접 쓰지 않고 **RAII 기반 스마트 포인터**를 사용한다.
2. 소유권이 명확하면 **`std::unique_ptr`**을 쓰고, 공유가 꼭 필요할 때만 **`std::shared_ptr`**을 쓴다.
3. 두 객체가 서로를 `shared_ptr`로 가리키면 참조 카운트가 0이 되지 않아 누수가 나므로, 한쪽을 반드시 **`std::weak_ptr`**로 바꾼다.
