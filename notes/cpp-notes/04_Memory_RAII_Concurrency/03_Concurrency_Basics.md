# 03. 멀티스레딩 기초 (`thread`, `mutex`, `lock_guard`, `async`)

> **학습 목표:** `<thread>`, `<mutex>`, `<future>`를 이용해 스레드를 안전하게 생성·동기화하고 비동기 작업 결과를 받아오는 방법을 익힌다.

---

## 1. 스레드 생성과 `join()` (`std::thread`)

C++11부터 표준 라이브러리로 OS 독립적인 스레드를 지원한다. `std::thread` 객체가 소멸되기 전에 반드시 **`join()`**(종료 대기) 또는 `detach()`(분리)를 호출해야 한다(C++20 `std::jthread`는 소멸 시 자동 `join`).

```cpp
#include <iostream>
#include <mutex>
#include <thread>

std::mutex g_mtx;
int g_counter = 0;

void Worker()
{
    for (int i = 0; i < 1000; i++)
    {
        // RAII 락 가드: 스코프를 벗어나면 예외가 나도 자동 unlock()
        std::lock_guard<std::mutex> lock(g_mtx);
        g_counter++;
    }
}

int main()
{
    std::thread t1(Worker);
    std::thread t2(Worker);

    t1.join();
    t2.join();
    std::cout << "최종 카운트: " << g_counter << '\n'; // 2000 보장
    return 0;
}
```

---

## 2. 비동기 결과 받기 (`std::async` & `std::future`)

```cpp
#include <future>
#include <iostream>

int HeavyTask(int x) { return x * x; }

int main()
{
    std::future<int> fut = std::async(std::launch::async, HeavyTask, 12);
    // 다른 작업 수행...
    std::cout << "결과: " << fut.get() << '\n'; // 완료될 때까지 대기 후 144 반환
    return 0;
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 여러 스레드가 공유 데이터를 수정할 때는 경쟁 상태(Data Race)를 막기 위해 `std::mutex` 또는 `std::atomic`을 사용한다.
2. `mtx.lock()`/`unlock()`을 직접 부르기보다 **RAII 기반 `std::lock_guard` 또는 `std::scoped_lock`**을 써야 데드락 위험을 줄일 수 있다.
3. 단순 비동기 작업에서 반환값이나 예외를 받아오려면 `std::thread`보다 **`std::async` + `std::future`**가 훨씬 간결하다.
