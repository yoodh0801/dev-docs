[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [비동기 I/O & 동시성 모델](./async-io-and-concurrency-models.md)

---

# 💡 멀티스레드 & 동기화 (Multithreading & Synchronization)

> **핵심 요약:** 멀티스레드 서버 프로그래밍은 여러 CPU 코어를 활용해 처리량을 극대화하는 동시에, 스레드 로컬 저장소(TLS)·동기화 원시 객체·비동기 통신·샤딩·파이버를 적절히 조합하여 데이터 경합(Race Condition)과 락 경합(Lock Contention)을 통제하는 기술입니다.

* **분류:** OS / Concurrency / Game Server Architecture
* **관련 키워드:** `#Multithreading` `#TLS` `#Mutex` `#Spinlock` `#Semaphore` `#ConditionVariable` `#Barrier` `#Future` `#Promise` `#Coroutine` `#Channel` `#Sharding` `#Fiber`

---

## 1. 개요 및 등장 배경 (Why)

멀티코어 CPU 환경에서 단일 스레드만으로는 증가하는 동시 접속자와 연산량을 감당할 수 없습니다. 하지만 여러 스레드가 같은 메모리 공간(Heap, 전역 변수)을 공유하면 두 가지 치명적 문제가 발생합니다.

1. **데이터 경합 (Data Race):** 두 스레드가 동기화 없이 동일 데이터를 읽고 쓸 때 값이 오염되거나 크래시가 발생합니다.
2. **성능 저하 (Contention & Context Switch):** 안전을 위해 거친(Coarse-grained) 락을 남발하면 스레드들이 줄지어 대기하면서 결국 싱글 스레드보다 느려지고, 빈번한 커널 모드 컨텍스트 스위칭 비용이 누적됩니다.

이를 해결하기 위해 **공유 자체를 피하는 기법(`TLS`, `Sharding`, `Channel`)**, **임계 영역을 보호하는 동기화 도구(`Mutex`, `Spinlock`, `Semaphore`, `Condition Variable`, `Barrier`)**, 그리고 **스레드 블로킹을 줄이는 실행 추상화(`Future/Promise`, `Coroutine`, `Fiber`)**가 함께 사용됩니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 스레드 로컬 저장소 (`Thread Local Storage`, TLS)

모든 스레드가 각자 독립적인 복사본을 가지는 변수 저장 공간입니다. 락 없이 스레드별 메모리 풀, 난수 생성기, DB 커넥션 캐시, 현재 작업 컨텍스트를 보관할 때 사용합니다.

* **Windows TLS:** 동적 API(`TlsAlloc()`, `TlsSetValue()`, `TlsGetValue()`, `TlsFree()`) 또는 정적 키워드(`__declspec(thread)`)를 사용합니다. OS가 스레드마다 TEB(Thread Environment Block) 내 슬롯을 할당합니다.
* **POSIX `pthread`:** `pthread_key_create()`로 키를 생성하고 `pthread_setspecific()` / `pthread_getspecific()`으로 스레드별 포인터를 조회합니다(소멸자 콜백 등록 가능).
* **모던 C++ 표준 (`thread_local`):** C++11부터 플랫폼에 독립적인 `thread_local` 키워드로 TLS 변수를 선언합니다.

### 2.2 동기화 원시 객체 (`Synchronization`)

```text
[공유 자원 접근 제어]
 ├── 상호 배제 (Mutual Exclusion)
 │    ├── Mutex     : 획득 실패 시 스레드를 Sleep(커널 대기 큐) → 긴 작업에 유리
 │    └── Spinlock  : 획득할 때까지 CPU 루프(Busy Wait)로 대기 → 아주 짧은 작업에 유리
 ├── 개수/흐름 제어
 │    ├── Semaphore : N개의 카운트를 허용 (0/1 이진 세마포어 또는 리소스 풀 제한)
 │    ├── Condition Variable : 특정 조건이 참이 될 때까지 대기/통지 (생산자-소비자 큐)
 │    └── Barrier   : 지정한 N개 스레드가 모두 도착할 때까지 대기 후 동시에 출발
```

* **`Mutex` (Mutual Exclusion):** 소유권(Ownership) 개념이 있어 락을 건 스레드만 해제할 수 있습니다. Windows의 `CRITICAL_SECTION`은 처음엔 짧게 스핀하다 실패 시 커널 대기로 전환하는 하이브리드 락입니다.
* **`Spinlock`:** 커널 컨텍스트 스위칭 비용이 없는 대신 CPU 코어를 점유합니다. 임계 영역이 수 나노초~수십 명령어 수준으로 극히 짧고 코어 여유가 있을 때만 사용해야 합니다.
* **`Semaphore`:** 내부 카운터로 동시 접근 가능한 스레드 수(예: 최대 N개 DB 연결, 작업 큐 아이템 개수)를 제어하며, 소유권이 없어 다른 스레드가 `Signal(Release)`할 수 있습니다.
* **`Condition Variable`:** `Mutex`와 함께 사용하여 바쁜 대기 없이 상태 변화를 기다립니다. **Spurious Wakeup(허위 기상)** 때문에 반드시 `while (!condition)` 루프 안에서 `wait()`를 호출해야 합니다.
* **`Barrier`:** 병렬 시뮬레이션(예: 물리 스텝 1 완료 후 모든 워커가 스텝 2로 넘어감)에서 페이즈 동기화에 사용됩니다.

### 2.3 비동기 반환 및 통신 (`Future & Promise`, `Coroutine`, `Channel`)

* **`Future` & `Promise`:** 비동기 작업의 **생산자 측 핸들(`Promise`)**이 결과를 채우면, **소비자 측 핸들(`Future`)**이 나중에 결과를 꺼내거나 콜백(`.then()`)을 이어 붙입니다.
* **`Coroutine`:** 함수의 실행 상태를 저장해 일시 중단(`suspend`/`co_await`)하고 나중에 재개(`resume`)할 수 있는 경량 비동기 흐름입니다. 콜백 지옥 없이 동기 코드처럼 비동기 I/O를 작성합니다.
* **`Channel`:** 공유 메모리를 락으로 보호하는 대신, 스레드/코루틴 사이에 **메시지 큐(Channel)로 데이터를 주고받아 소유권을 전달**하는 CSP(Communicating Sequential Processes) 모델입니다. ("공유 메모리로 통신하지 말고, 통신으로 메모리를 공유하라.")

### 2.4 게임 서버 확장 개념 (`Sharding`, `Fiber`)

* **`Sharding` (락/메모리 샤딩):**
  전역 `PlayerManager` 하나에 거대한 `Mutex`를 걸면 모든 워커 스레드가 한 줄로 멈춥니다. 대신 `playerId % N` 또는 맵/존 단위로 데이터와 락을 N개의 **샤드(Shard)**로 분할하면, 서로 다른 샤드는 완전히 병렬로 실행되며 L1/L2 CPU 캐시 히트율도 올라갑니다.
* **`Fiber` (유저 모드 경량 스레드):**
  OS 커널이 스케줄링하는 스레드와 달리, **애플리케이션이 유저 모드에서 직접 스택과 레지스터(컨텍스트)를 전환**하는 협력형(Cooperative) 실행 단위입니다 (Windows `CreateFiber` / `SwitchToFiber`, 또는 Boost.Context).
  * 커널 진입(Syscall) 없이 수십 나노초 수준으로 전환할 수 있어, 게임 엔진의 Job System이나 대규모 코루틴 런타임에서 I/O·대기 작업이 걸렸을 때 현재 스레드를 놀리지 않고 다른 Fiber로 즉시 갈아타는 데 활용됩니다.

---

## 3. 특징 및 비교

### 3.1 Mutex vs Spinlock vs Semaphore

| 구분 | `Mutex` | `Spinlock` | `Semaphore` |
| :--- | :--- | :--- | :--- |
| **대기 방식** | Sleep (커널 대기 큐 전환) | Busy-Wait (CPU 루프 회전) | Sleep (카운터 0일 때 대기) |
| **소유권** | 있음 (잠근 스레드만 해제) | 있음 (논리적 소유) | 없음 (다른 스레드가 해제 가능) |
| **허용 수** | 1개 (배타적 접근) | 1개 (배타적 접근) | N개 (카운팅 리소스 제어) |
| **적합한 상황** | 파일/DB/큰 자료구조 등 긴 임계 영역 | 수십 클럭 내외의 극초단기 임계 영역 | 리소스 풀 제한, 작업 개수 신호 |

### 3.2 OS Thread vs Fiber vs Stackless Coroutine

| 구분 | OS Thread | `Fiber` (Stackful) | Stackless `Coroutine` |
| :--- | :--- | :--- | :--- |
| **스케줄링 주체** | OS 커널 (선점형, Preemptive) | 유저 코드 (협력형, Cooperative) | 런타임/이벤트 루프 (협력형) |
| **전환 비용** | 높음 (커널 모드 전환, 캐시 오염) | 매우 낮음 (유저 모드 레지스터 교체) | 극히 낮음 (상태 머신 프레임 전환) |
| **메모리 오버헤드** | 큼 (기본 1MB 내외 스택) | 중간 (개별 스택 할당 필요) | 매우 작음 (필요한 지역 변수만 힙 프레임 저장) |
| **중첩 호출 중단** | 언제든 선점됨 | 깊은 콜스택 어디서든 `Switch` 가능 | `co_await`/`await` 경계에서만 중단 가능 |

---

## 4. 예제 코드

### 4.1 TLS + Mutex/Condition Variable + Sharding (C++)

```cpp
#include <array>
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <queue>
#include <thread>
#include <unordered_map>

// 1) TLS: 스레드별 고유 ID/버퍼를 락 없이 유지
thread_local int tl_worker_id = -1;

// 2) Sharding: 단일 전역 락 대신 버킷별 독립 락으로 경합 분산
struct PlayerShard {
    std::mutex mtx;
    std::unordered_map<uint64_t, int> hp_map;
};

class ShardedWorld {
    static constexpr size_t kShardCount = 16;
    std::array<PlayerShard, kShardCount> shards_;
public:
    void AddDamage(uint64_t player_id, int dmg) {
        auto& shard = shards_[player_id % kShardCount];
        std::lock_guard<std::mutex> lock(shard.mtx);
        shard.hp_map[player_id] -= dmg;
    }
};

// 3) Condition Variable: 생산자-소비자 큐 대기
template <typename T>
class BlockingQueue {
    std::mutex mtx_;
    std::condition_variable cv_;
    std::queue<T> queue_;
public:
    void Push(T item) {
        {
            std::lock_guard<std::mutex> lock(mtx_);
            queue_.push(std::move(item));
        }
        cv_.notify_one();
    }
    T Pop() {
        std::unique_lock<std::mutex> lock(mtx_);
        cv_.wait(lock, [this] { return !queue_.empty(); }); // 허위 기상 방어
        T item = std::move(queue_.front());
        queue_.pop();
        return item;
    }
};
```

### 4.2 Future/Promise & Channel 패턴 (C#)

```csharp
using System.Threading.Channels;

// Channel을 이용한 스레드 간 안전한 메시지 패싱
var channel = Channel.CreateUnbounded<string>();

// Producer: Promise/Task처럼 비동기 기록
var producer = Task.Run(async () =>
{
    await channel.Writer.WriteAsync("Packet#1");
    channel.Writer.Complete();
});

// Consumer: 락을 직접 잡지 않고 순차 소비
var consumer = Task.Run(async () =>
{
    await foreach (var msg in channel.Reader.ReadAllAsync())
    {
        Console.WriteLine($"Handled: {msg}");
    }
});

await Task.WhenAll(producer, consumer);
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **데드락 (Deadlock)과 락 순서 규칙:** 두 개 이상의 샤드 락이나 뮤텍스를 동시에 잡아야 할 때(예: 플레이어 A ↔ 플레이어 B 아이템 거래), 스레드마다 잠그는 순서가 다르면 교착 상태에 빠집니다. 항상 `if (idA < idB)`처럼 **일관된 전역 순서(Lock Ordering)**로 획득하거나 `std::scoped_lock`을 사용해야 합니다.
* **False Sharing (거짓 공유):** 서로 다른 스레드가 각자 다른 변수를 수정하더라도, 두 변수가 같은 CPU 캐시 라인(보통 64바이트)에 놓여 있으면 캐시 무효화가 반복되어 성능이 급락합니다. 샤드 배열이나 TLS 집계 카운터에는 `alignas(64)` 패딩이 필요할 수 있습니다.
* **Fiber와 TLS의 충돌 위험:** OS 스레드 A에서 시작한 Fiber가 양보(Yield)한 뒤 OS 스레드 B에서 재개될 수 있습니다. 이때 `thread_local`이나 Windows `TlsGetValue`에 상태를 저장해 두면 **다른 스레드의 TLS를 읽는 버그**가 생기므로, Fiber 환경에서는 Fiber Local Storage(`FlsAlloc` 등)나 컨텍스트 객체를 명시적으로 넘겨야 합니다.
* **Spinlock을 싱글 코어나 긴 작업에 쓰는 실수:** CPU 코어 수가 적거나 OS 스케줄러가 스핀락 보유 스레드를 선점해 버리면, 대기 스레드가 100% CPU를 태우며 기아(Starvation) 상태에 빠집니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **`TLS`**는 스레드별 독립 데이터를 락 없이 다루게 해 주고, **`Sharding`**은 공유 자료구조를 파티셔닝해 멀티코어 락 경합을 근본적으로 낮춥니다.
2. **`Mutex`·`Spinlock`·`Semaphore`·`Condition Variable`·`Barrier`**는 임계 영역 길이, 리소스 수, 조건 대기, 페이즈 합류 목적에 맞게 선택해야 합니다.
3. **`Future/Promise`·`Coroutine`·`Channel`·`Fiber`**는 스레드를 블로킹하지 않고 비동기 흐름과 경량 전환을 구현해 높은 동시성 처리량을 끌어냅니다.

---

## 🔗 참고 자료

- [03. 게임 서버 로드맵 정리](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md)
- [이전 개념: 서버 프로그래밍 언어](./server-programming-languages.md)
- [C++ Reference: Thread support library (`<thread>`, `<mutex>`, `<future>`)](https://en.cppreference.com/w/cpp/thread)
- [Microsoft Learn: Thread Local Storage & Fibers](https://learn.microsoft.com/windows/win32/procthread/thread-local-storage)
- [POSIX Threads (`pthread_key_create`) 매뉴얼](https://man7.org/linux/man-pages/man3/pthread_key_create.3.html)
