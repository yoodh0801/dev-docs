# 02. 복사·이동 시맨틱과 Rule of 3 / 5 / 0

> **학습 목표:** 얕은 복사의 위험과 깊은 복사 구현, C++11 우측값 참조(`&&`) 기반 이동 시맨틱(`std::move`), 그리고 Rule of 3/5/0 원칙을 이해한다.

---

## 1. 얕은 복사 vs 깊은 복사 & 이동 시맨틱

클래스가 raw 포인터 자원을 직접 소유할 때, 컴파일러가 만들어 주는 기본 복사 생성자는 포인터 주소만 복사(**얕은 복사**)하므로 소멸 시 **이중 해제(Double Free)** 버그가 발생한다.
* **복사(Copy):** 자원을 새로 할당해 내용까지 복제(깊은 복사).
* **이동(Move, `&&`):** 곧 사라질 임시 객체(우측값, R-value)의 포인터 소유권만 훔쳐오고 원본 포인터는 `nullptr`로 비워 **복사 비용 없이(`O(1)`)** 소유권을 이전한다.

---

## 2. Rule of 3 / 5 / 0

* **Rule of 3:** 소멸자, 복사 생성자, 복사 대입 연산자 중 하나라도 직접 구현해야 한다면 셋 다 구현하라.
* **Rule of 5 (C++11+):** 여기에 **이동 생성자**와 **이동 대입 연산자**까지 5개를 함께 정의하라.
* **Rule of 0 (현대 C++ 최선):** 클래스가 직접 `new`/`delete`로 자원을 관리하지 말고 `std::string`, `std::vector`, `std::unique_ptr` 같은 **표준 RAII 타입**에만 맡겨 5가지 특수 멤버 함수를 하나도 직접 쓰지 마라.

```cpp
class Buffer
{
    int* m_data = nullptr;
    size_t m_size = 0;

public:
    explicit Buffer(size_t n) : m_data(new int[n]{}), m_size(n) {}
    ~Buffer() { delete[] m_data; }

    // 이동 생성자 (소유권 이전)
    Buffer(Buffer&& other) noexcept
        : m_data(other.m_data), m_size(other.m_size)
    {
        other.m_data = nullptr;
        other.m_size = 0;
    }

    // 복사 금지 예시 (= delete)
    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;
};
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `std::move`는 객체를 실제로 이동시키는 것이 아니라 **이동 가능한 상태(우측값 참조)로 캐스팅**해 이동 생성자/대입을 호출하게 한다.
2. 자원을 직접 관리하면 5대 특수 멤버 함수를 챙겨야(**Rule of 5**) 하므로, 가급적 표준 컨테이너/스마트 포인터에 위임하는 **Rule of 0**을 지향한다.
3. 이동 생성자와 이동 대입에는 `noexcept`를 붙여야 `std::vector` 재할당 시 복사가 아닌 이동이 선택된다.
