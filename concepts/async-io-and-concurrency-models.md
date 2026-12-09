[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [멀티스레드 & 동기화](./multithreading-and-synchronization.md)

---

# 💡 비동기 I/O 및 현대적 동시성 모델 (Reactor · Proactor · Task · Reactive · Actor)

> **핵심 요약:** 수만 명의 동시 접속자를 처리하는 고성능 서버는 스레드-당-연결(Thread-per-Connection)의 한계를 극복하기 위해 커널 수준의 **비동기 I/O(`Reactor` / `Proactor`)**, 런타임 스케줄러 기반 **태스크 동시성(`Task-based`)**, 스트림 중심 **반응형 프로그래밍(`Reactive`)**, 그리고 메시지 패싱 기반 **액터 모델(`ActorModel`)**을 활용합니다.

* **분류:** OS / Network / Concurrency / Game Server Architecture
* **관련 키워드:** `#AsynchronousIO` `#Reactor` `#Proactor` `#IOCP` `#RegisteredIO` `#io_uring` `#epoll` `#kqueue` `#WSAPoll` `#TaskBased` `#Reactive` `#ActorModel`

---

## 1. 개요 및 등장 배경 (Why)

초기 네트워크 서버는 클라이언트 1명당 스레드 1개를 할당하는 블로킹 모델을 사용했습니다. 하지만 접속자가 1만 명을 넘어가면(C10K 문제) 다음과 같은 병목이 발생합니다.

* **메모리 및 컨텍스트 스위칭 폭증:** 스레드마다 기본 스택 메모리($1\text{MB}$ 내외)를 점유하고, 수천 개 스레드 간 컨텍스트 스위칭(Context Switching)으로 CPU가 실제 연산 대신 스케줄링에 소모됩니다.
* **동기화 락 경합:** 여러 스레드가 게임 월드나 유저 상태를 동시에 수정하면서 `Mutex` 경합과 데드락 위험이 급증합니다.
* **진화 방향:** 소수의 워커 스레드로 수만 개의 소켓 이벤트를 처리하는 **I/O 멀티플렉싱·비동기 I/O**가 등장했고, 애플리케이션 레벨에서는 개발자가 스레드를 직접 관리하지 않고 작업 단위로 위임하거나(**Task-based**), 상태 공유 자체를 없애는(**Reactive**, **ActorModel**) 패러다임으로 발전했습니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 비동기 I/O 모델 (`Asynchronous`): `Reactor` vs `Proactor`

OS 커널이 소켓 I/O를 처리하고 애플리케이션에 알리는 방식은 크게 **준비 완료 알림(Reactor)**과 **작업 완료 알림(Proactor)**으로 나뉩니다.

```text
[Reactor 패턴 (epoll, kqueue, select, WSAPoll)]
  App ──(감시 등록)──▶ Kernel (소켓에 읽을 데이터 도착 대기)
  App ◀──(Read 가능 이벤트)── Kernel
  App ──(직접 recv() 호출하여 커널 버퍼 → 유저 버퍼 복사)──▶ Kernel

[Proactor 패턴 (IOCP, Registered IO, io_uring)]
  App ──(비동기 Read 요청 + 유저 버퍼 주소 전달)──▶ Kernel
  Kernel (데이터 도착 시 직접 유저 버퍼로 복사 완료)
  App ◀──(I/O 완료 통지: Completion Queue)── Kernel
```

* **`Reactor` 패턴 (동기 논블로킹 I/O 멀티플렉싱):** 소켓이 "읽기/쓰기 가능한 상태"가 되었음을 통지받으면 애플리케이션이 직접 `recv`/`send`를 호출합니다.
  * **`select`:** 초기 POSIX/Windows 호환 API. 감시 가능한 파일 디스크립터 수 제한(보통 `FD_SETSIZE` 1024)과 매번 전체 목록을 커널로 복사·순회하는 $O(N)$ 한계가 있습니다.
  * **`WSAPoll`:** Windows에서 POSIX `poll`과 유사하게 동작하는 API로 개수 제한은 없으나 여전히 $O(N)$ 순회 비용이 있습니다.
  * **`epoll` (Linux):** 커널 내부 이벤트 테이블에 소켓을 한 번 등록하면 준비된 소켓만 반환해 $O(1)$에 가까운 성능을 냅니다(Level-Triggered / Edge-Triggered 지원).
  * **`kqueue` (BSD / macOS):** `epoll`과 유사하게 커널 이벤트 큐를 이용해 고성능 이벤트 감시를 제공합니다.
* **`Proactor` 패턴 (진정한 비동기 I/O):** I/O 요청과 유저 버퍼를 커널에 미리 넘기면 커널이 데이터 복사를 끝낸 뒤 완료를 알립니다.
  * **`IOCP` (I/O Completion Port, Windows):** Windows 게임 서버의 표준 고성능 모델입니다. 완료 큐와 워커 스레드 풀을 커널이 직접 조율해 컨텍스트 스위칭을 최소화합니다.
  * **`Registered IO` (`RIO`, Windows):** `IOCP`/소켓 호출 시 매번 발생하는 메모리 버퍼 페이지 잠금(Locking)·해제 및 커널 전환 오버헤드를 줄이기 위해 버퍼와 완료 큐를 **사전 등록(Pre-register)**해 초고속 패킷 처리(초저지연 UDP/TCP 서버)를 달성합니다.
  * **`io_uring` (Linux 5.1+):** 유저 공간과 커널 공간이 **Submission Queue(SQ)**와 **Completion Queue(CQ)**라는 링 버퍼를 공유하여 시스템 콜(`syscall`) 횟수 자체를 극적으로 줄이는 최신 리눅스 비동기 I/O 인터페이스입니다.

### 2.2 태스크 기반 동시성 (`Task-based`)

OS 스레드와 작업 단위를 분리해 런타임 스케줄러가 유휴 스레드에 태스크를 분배(주로 **Work-Stealing** 알고리즘)합니다.

* **`async-await` (C#):** 비동기 I/O 대기 중 스레드를 점유하지 않고 스레드 풀에 반납했다가, 작업이 완료되면 상태 머신(State Machine)을 통해 이어서 실행합니다.
* **`Concurrency` (Java):** `java.util.concurrent` 패키지의 `ExecutorService`, `ForkJoinPool`, `CompletableFuture` 및 최신 Java의 경량 스레드(`Virtual Threads`)로 비동기 작업 파이프라인을 구성합니다.
* **`Thread Building Block` (C++, Intel oneTBB):** 스레드 직접 생성 대신 병렬 루프(`parallel_for`), 태스크 그래프, 락-프리 컨테이너를 제공해 CPU 코어를 최적으로 활용합니다.
* **`goroutine` (Go):** 수 $\text{KB}$의 작은 스택으로 시작하는 유저 레벨 경량 스레드로, Go 런타임의 **M:N 스케줄러(GMP 모델)**가 수십만 개의 고루틴을 소수 OS 스레드에 효율적으로 다중화하고 `channel`로 통신합니다.

### 2.3 반응형 프로그래밍 (`Reactive`)

비동기 데이터 스트림과 상태 변화를 선언적으로 전파하는 패러다임입니다.

* **접근 방식 (`Approach`):**
  * **`OORP` (Object-Oriented Reactive Programming):** 객체(Observer/Observable 패턴, Rx.NET / RxJava 등)를 통해 이벤트 스트림을 구독·변환·조합하는 방식입니다.
  * **`FRP` (Functional Reactive Programming):** 시간의 흐름에 따라 변하는 값(Signal/Behavior)과 이산 이벤트(Event Stream)를 순수 함수형 합성으로 다루는 방식입니다.
* **핵심 모델 (`Model`):**
  * **`Determinism` (결정론):** 동일한 입력 이벤트 시퀀스와 타이밍이 주어지면 항상 동일한 출력 상태가 보장되어야 합니다(글리치·경합 방지).
  * **`Synchrony` (동기성):** 물리적 시간이 아니라 **논리적 틱(Step/Instant)** 안에서 반응이 일관되게 계산된다는 개념으로, 시뮬레이션이나 게임 상태 전파에서 예측 가능성을 높입니다.
  * **`Update Process` (갱신 프로세스):** 의존성 그래프를 위상 정렬 순서대로 한 번에 전파하여 중간 불일치 상태(Glitch)가 외부에 노출되지 않도록 상태를 갱신하는 메커니즘입니다.

### 2.4 액터 모델 (`ActorModel`)

스레드 간 메모리 공유와 락을 원천 제거하기 위해 **독립된 액터(Actor)**가 각자의 상태와 **메일박스(Mailbox)**를 갖는 모델입니다.

```text
[Actor A] ──(비동기 메시지)──▶ [Actor B의 Mailbox 큐] ──(순차 1개씩 처리)──▶ [Actor B 상태 갱신]
```

* 각 액터는 한 번에 하나의 메시지만 처리하므로 액터 내부 상태에는 락이 필요 없습니다.
* **`Akka` (Java / Scala):** JVM 생태계의 대표 액터 프레임워크로, 위치 투명성(로컬/원격 클러스터 액터 동일 호출)과 감독 전략(Supervision, 장애 시 자식 액터 재시작)을 제공합니다.
* **`Akka.NET` (C#):** .NET 환경으로 포팅된 액터 프레임워크로, 분산 게임 서버(유저 세션 액터, 방/매치 액터, 길드 액터 분리) 구축에 활용됩니다.

---

## 3. 특징 및 비교

### 3.1 `Reactor` vs `Proactor`

| 구분 | `Reactor` (`select`, `WSAPoll`, `epoll`, `kqueue`) | `Proactor` (`IOCP`, `Registered IO`, `io_uring`) |
| :--- | :--- | :--- |
| **통지 시점** | I/O가 **가능할 때** (Readiness) | I/O가 **완료되었을 때** (Completion) |
| **데이터 복사 주체** | 애플리케이션 스레드가 직접 `recv`/`send` 호출 | 커널이 유저 버퍼까지 비동기로 복사 완료 후 통지 |
| **주요 OS** | Linux (`epoll`), BSD/macOS (`kqueue`), 공통 (`select`/`poll`) | Windows (`IOCP`, `RIO`), Linux (`io_uring`) |
| **구현 난이도** | 상대적으로 직관적 | 비동기 생명주기(버퍼 수명 관리) 때문에 구현 난이도 높음 |

### 3.2 현대적 동시성 모델 비교

| 구분 | `Task-based` (`C#`, `Java`, `TBB`, `Go`) | `Reactive` (`OORP`, `FRP`) | `ActorModel` (`Akka`, `Akka.NET`) |
| :--- | :--- | :--- | :--- |
| **추상화 단위** | 비동기 작업(Task / Future / Goroutine) | 데이터 스트림 / 시그널(Stream / Observable) | 메시지 기반 독립 개체(Actor) |
| **상태 관리** | 공유 메모리(주의 필요) 또는 채널 | 불변 데이터 흐름 변환 | 액터 내부 캡슐화 (공유 없음) |
| **주 사용처** | 웹/DB 비동기 I/O, CPU 병렬 연산 | 복합 이벤트 조합(UI, 실시간 스트림, 텔레메트리) | 분산 룸/세션 서버, 상태 격리형 게임 로직 |

---

## 4. 예제 코드

C# `async-await` 기반 비동기 태스크와 Go `goroutine`의 동시성 모델 차이를 최소 예제로 비교합니다.

```csharp
// C# Task-based (async-await): 내부적으로 IOCP(Windows) / epoll(Linux) 위에서 동작
public async Task HandleClientAsync(NetworkStream stream, CancellationToken ct)
{
    var buffer = new byte[1024];
    while (!ct.IsCancellationRequested)
    {
        // I/O 대기 중 스레드를 점유하지 않고 반납
        int bytesRead = await stream.ReadAsync(buffer, ct);
        if (bytesRead == 0) break;

        await ProcessPacketAsync(buffer.AsMemory(0, bytesRead));
    }
}
```

```go
// Go goroutine + channel: M:N 경량 스레드와 메시지 전달
func startRoomActor(inbox <-chan Packet) {
    state := make(map[int]Player) // 룸 액터 내부 상태 (락 불필요)
    for pkt := range inbox {
        // 메일박스에서 패킷을 하나씩 순차 처리
        applyPacket(state, pkt)
    }
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **Non-blocking I/O와 Asynchronous I/O의 혼동:** `epoll`이나 `kqueue`는 흔히 비동기 네트워크 서버로 부르지만 엄밀히는 **논블로킹 I/O 멀티플렉싱(Reactor)**입니다. 반면 `IOCP`와 `io_uring`은 커널에 작업을 위임하는 **진정한 비동기 I/O(Proactor)**에 가깝습니다.
* **`async-await`의 `.Result` / `.Wait()` 블로킹:** 비동기 메서드를 동기로 강제 대기하면 스레드 풀 기아(Thread Pool Starvation)나 데드락이 발생해 서버 전체가 멈출 수 있습니다. 비동기 호출은 끝까지 `async`로 전파해야 합니다.
* **`Registered IO (RIO)`와 `io_uring`의 도입 조건:** `RIO`는 사전 등록 버퍼 풀 관리가 까다롭고, `io_uring`은 구형 커널 지원 여부와 보안 샌드박스(`seccomp`) 제한을 확인해야 하므로, 일반적인 게임 서버에서는 먼저 `IOCP`/`epoll`이나 검증된 네트워크 라이브러리(`Asio`, `libuv`, `DotNetty`)로 병목을 측정한 뒤 도입하는 것이 안전합니다.
* **액터 모델(`Akka` / `Akka.NET`)에서의 블로킹 금지:** 액터 내부에서 동기 DB 쿼리나 `Thread.Sleep`을 호출하면 해당 디스패처 스레드가 막혀 다른 수백 개 액터의 메일박스가 정체됩니다. 또한 메시지 폭주 시 메모리 고갈을 막기 위해 메일박스 크기 제한이나 백프레셔(Backpressure) 설계가 필요합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 고성능 네트워크 I/O는 준비 알림 기반 **`Reactor`**(`select`, `WSAPoll`, `epoll`, `kqueue`)와 완료 알림 기반 **`Proactor`**(`IOCP`, `Registered IO`, `io_uring`)로 나뉘며, 대규모 접속 처리에는 `epoll`/`kqueue`/`IOCP`/`io_uring`이 필수입니다.
2. **`Task-based`**(`async-await`, Java `Concurrency`, C++ `TBB`, Go `goroutine`)는 스레드 관리 부담을 런타임 스케줄러에 맡겨 비동기 코드의 가독성과 코어 활용률을 높입니다.
3. **`Reactive`**(`OORP`/`FRP`, `Determinism`/`Synchrony`/`Update Process`)와 **`ActorModel`**(`Akka`, `Akka.NET`)은 락 경합을 줄이고 예측 가능한 상태 전파 또는 메시지 격리 아키텍처를 제공합니다.

---

## 🔗 참고 자료

* [Microsoft Docs - I/O Completion Ports (IOCP)](https://learn.microsoft.com/en-us/windows/win32/fileio/i-o-completion-ports)
* [Linux Kernel - io_uring 공식 문서](https://kernel.dk/io_uring.pdf)
* [Intel oneAPI Threading Building Blocks (oneTBB)](https://oneapi-src.github.io/oneTBB/)
* [Akka 공식 문서](https://doc.akka.io/) · [Akka.NET 공식 문서](https://getakka.net/)
