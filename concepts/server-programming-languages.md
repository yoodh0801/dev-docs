[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [멀티스레드 & 동기화](./multithreading-and-synchronization.md)

---

# 💡 서버 프로그래밍 언어 (Server Programming Languages)

> **핵심 요약:** 서버 프로그래밍 언어는 메모리 제어 방식, 런타임(네이티브·VM·인터프리터), 동시성 모델에 따라 지연 시간(Latency)과 개발 생산성 사이의 트레이드오프가 뚜렷하게 갈리며, 게임 서버와 웹/백엔드 서버의 요구사항에 맞춰 선택됩니다.

* **분류:** Programming Languages / Server Architecture
* **관련 키워드:** `#C` `#C++` `#CSharp` `#JavaScript` `#TypeScript` `#Java` `#Kotlin` `#Scala` `#Erlang` `#Elixir`

---

## 1. 개요 및 등장 배경 (Why)

서버 애플리케이션은 수천~수백만 명의 동시 접속자를 처리하면서 **안정성(Availability)**, **낮은 지연 시간(Low Latency)**, **높은 처리량(Throughput)**, 그리고 **빠른 개발·유지보수 생산성**을 동시에 요구받습니다.

* **고성능 실시간 서버의 요구:** MMORPG·FPS 같은 실시간 게임 서버는 프레임(Tick) 단위로 물리·전투·동기화 연산을 수행하므로, 예측 불가능한 GC(Garbage Collection) 멈춤(Stop-the-World)을 피하거나 극단적으로 제어할 수 있는 언어가 필요합니다 (`C/C++`, `C#`).
* **웹/API·비즈니스 서버의 요구:** 로그인, 매칭, 결제, 채팅, 백오피스처럼 I/O 대기 비중이 높고 비즈니스 규칙이 빠르게 변하는 서비스에서는 타입 안전성과 풍부한 프레임워크 생태계, 비동기 I/O 생산성이 중요합니다 (`TypeScript`, `Java`/`Kotlin`).
* **대규모 분산·무중단 통신 서버의 요구:** 수백만 개의 독립적인 세션과 장애 격리(Fault Isolation), 무중단 핫 스왑이 중요한 메신저·프록시·분산 백엔드에서는 액터 모델(Actor Model) 기반 언어(`Erlang`/`Elixir`)가 강점을 발휘합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 런타임 및 메모리 모델 계보

```text
[네이티브 컴파일]      [관리형 VM (CLR / JVM)]           [이벤트 루프 런타임]         [BEAM VM (액터 모델)]
   C / C++                 C# (.NET) / Java              JavaScript / TypeScript        Erlang / Elixir
      │                        │     └─► Kotlin, Scala             │                         │
      ▼                        ▼                                   ▼                         ▼
수동 메모리 / RAII       가상 머신 + GC (JIT/AOT)            V8 싱글 스레드 + Libuv      프로세스별 독립 힙
직접 OS 스레드 제어      스레드 풀 + async/Task / 가상 스레드  논블로킹 이벤트 루프        경량 프로세스 + 메시지 패싱
```

### 2.2 주요 언어 그룹별 구조와 진화

1. **`C / C++` (네이티브 시스템 & 실시간 게임 코어)**
   * **런타임/메모리:** VM이나 GC 없이 기계어로 직접 컴파일됩니다. 포인터, 값 타입, RAII(`unique_ptr`, `shared_ptr`), 커스텀 메모리 풀(Object/Slab Allocator)로 메모리 레이아웃과 캐시 지역성(Cache Locality)을 바이트 단위까지 제어합니다.
   * **동시성:** OS 스레드(`std::thread`), 락/아토믹(`std::mutex`, `std::atomic`), `IOCP`(Windows)/`epoll`(Linux) 기반 비동기 네트워크(Boost.Asio 등), C++20 코루틴을 활용합니다.
2. **`C#` (.NET — 고생산성 관리형 & 게임 서버)**
   * **런타임/메모리:** CLR(.NET) 위에서 JIT/NativeAOT로 실행되며 세대별(Generational) GC를 사용합니다. 동시에 `struct`(값 타입), `Span<T>`, `Memory<T>`, `ArrayPool<T>` 등을 통해 힙 할당과 GC 압력을 크게 줄일 수 있습니다.
   * **동시성:** `async`/`await`, `Task`(TPL), `Channel<T>` 기반의 비동기 프로그래밍이 언어와 표준 라이브러리에 깊이 통합되어 있습니다.
3. **`JavaScript` → `TypeScript` (이벤트 루프 & 웹/API 생산성)**
   * **진화:** 동적 타이핑으로 인해 대규모 서버 코드에서 런타임 타입 오류가 잦았던 `JavaScript`에 **정적 타입 시스템**과 컴파일 타임 검증을 더한 `TypeScript`가 사실상 표준으로 자리 잡았습니다.
   * **런타임/동시성:** Node.js(V8 + `libuv`)는 단일 메인 스레드의 이벤트 루프에서 논블로킹 I/O 콜백/`Promise`/`async-await`를 처리하고, CPU 집약 작업은 `Worker Threads`로 분리합니다.
4. **`Java` → `Kotlin` / `Scala` (엔터프라이즈 백엔드 & JVM 생태계)**
   * **진화:** 방대한 라이브러리와 검증된 JVM 성능 위에, `Java`의 장황한 보일러플레이트와 Null 위험(`NullPointerException`)을 개선한 **`Kotlin`**(Null Safety, 코루틴)과 객체지향+함수형 하이브리드 및 액터 생태계(Akka)를 갖춘 **`Scala`**로 확장되었습니다.
   * **동시성:** 기존 OS 스레드 매핑 모델과 Netty 기반 논블로킹 I/O에 더해, Java 21의 **Virtual Threads(Project Loom)** 및 Kotlin **Coroutines**로 적은 메모리로 수십만 개의 동시 I/O 작업을 처리합니다.
5. **`Erlang` → `Elixir` (분산 내결함성 & 액터 모델)**
   * **진화:** 통신 장비의 99.9999999% 가용성을 목표로 만든 `Erlang`(BEAM VM + OTP)의 강력한 분산·동시성 엔진을 그대로 유지하면서, Ruby 스타일의 현대적 문법과 매크로·패키지 도구(`Mix`, `Hex`)를 더한 언어가 **`Elixir`**입니다.
   * **동시성:** 상태를 공유하지 않는 수십~수백만 개의 경량 프로세스(액터)가 각자 독립된 힙과 GC를 가지며, 비동기 메시지 패싱과 Supervisor 트리("Let it crash")로 장애를 격리·복구합니다.

---

## 3. 특징 및 비교

| 언어 (계보) | 메모리 / 런타임 모델 | 동시성 모델 | 대표 생태계 | 게임 서버 vs 웹/백엔드 적합성 |
| :--- | :--- | :--- | :--- | :--- |
| **`C / C++`** | 네이티브 컴파일, 수동/RAII, GC 없음 | OS 스레드, `IOCP`/`epoll`, C++20 코루틴 | Unreal Dedicated Server, Boost.Asio, gRPC | **게임 코어/엔진 서버 최강** (극저지연·틱 기반), 웹 API는 생산성 낮음 |
| **`C#`** | .NET CLR (GC + `struct`/`Span<T>` 최적화) | `async/await`, `Task`, `Channel`, TPL | Unity 서버, ASP.NET Core, SignalR, Orleans | **게임 서버·웹 백엔드 모두 우수** (Unity 클라이언트와 코드 공유 용이) |
| **`JS` → `TS`** | V8 JIT + GC (단일 힙 중심) | 싱글 스레드 이벤트 루프 + 논블로킹 I/O | Node.js, NestJS, Express, Fastify | **웹 API·채팅·실시간 게이트웨이 최적**, CPU 연산 게임 코어엔 부적합 |
| **`Java` → `Kotlin`/`Scala`** | JVM (고성능 GC, JIT 최적화) | 스레드 풀, Virtual Threads, 코루틴, Akka | Spring Boot, Netty, Ktor, Kafka, Play | **대규모 웹/플랫폼 백엔드 표준** (인증·결제·매칭·데이터 파이프라인) |
| **`Erlang` → `Elixir`** | BEAM VM (프로세스별 초소형 독립 힙/GC) | 액터 모델, 경량 프로세스, OTP Supervisor | Phoenix, LiveView, RabbitMQ, EMQX | **대규모 채팅·프레즌스·분산 세션 라우팅 특화**, 3D 물리 연산엔 비효율 |

> [!TIP]
> 실무 게임 서비스는 단일 언어만 고집하지 않고 **Polyglot(다중 언어) 아키텍처**를 자주 택합니다. 예: 실시간 전투·이동 룸 서버는 `C++`/`C#`, 로그인·상점·랭킹 웹 API는 `TypeScript` 또는 `Kotlin`/`Spring`, 실시간 채팅·알림 게이트웨이는 `Elixir` 또는 `Go`/`C#`으로 분리합니다.

---

## 4. 예제 코드

동일한 "비동기 동시 처리"를 각 언어 계보의 관용적 모델로 표현한 비교입니다.

```cpp
// [C++20 / Native] 값·참조 수명과 스레드를 명시적으로 제어
#include <iostream>
#include <thread>
#include <vector>

void process_tick(int shard_id) {
    // 락 경합을 피하기 위해 샤드별 독립 상태만 갱신
    std::cout << "Shard " << shard_id << " tick processed\n";
}

int main() {
    std::vector<std::jthread> workers;
    for (int i = 0; i < 4; ++i) {
        workers.emplace_back(process_tick, i);
    }
}
```

```csharp
// [C# / .NET] async/await와 ValueTask/Task 기반 비동기 I/O 처리
public async Task<PlayerDto> LoadPlayerAsync(long playerId, CancellationToken ct)
{
    var profile = await _db.GetProfileAsync(playerId, ct);
    var inventory = await _cache.GetInventoryAsync(playerId, ct);
    return new PlayerDto(profile, inventory);
}
```

```typescript
// [TypeScript / Node.js] 정적 타입으로 I/O 결과를 컴파일 타임에 검증
interface PlayerSession {
  playerId: string;
  zoneId: number;
}

async function handleLogin(token: string): Promise<PlayerSession> {
  const user = await verifyJwt(token);
  return { playerId: user.sub, zoneId: 101 };
}
```

```kotlin
// [Kotlin / JVM] Null Safety와 구조적 동시성(Coroutines)
suspend fun fetchMatchInfo(matchId: String): MatchSummary = coroutineScope {
    val playersDeferred = async { playerRepo.findByMatch(matchId) }
    val serverDeferred = async { serverRegistry.findHost(matchId) }
    MatchSummary(playersDeferred.await(), serverDeferred.await())
}
```

```elixir
# [Elixir / BEAM] 액터(경량 프로세스) 간 상태 비공유 메시지 패싱
defmodule RoomActor do
  def loop(players) do
    receive do
      {:join, player_id} ->
        loop([player_id | players])
      {:broadcast, msg} ->
        Enum.each(players, &send(&1, {:chat, msg}))
        loop(players)
    end
  end
end
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **"C++가 무조건 제일 빠르니 모든 서버를 C++로 짜야 한다"는 오해:** 네트워크 I/O나 DB 쿼리가 병목인 웹 API 서버에서는 언어 자체의 연산 속도보다 DB/캐시 설계와 개발 속도가 훨씬 중요합니다. 메모리 버그(UAF, Buffer Overflow)와 빌드 시간 비용을 감당할 이유가 있는 코어(실시간 물리·전투·대규모 패킷 처리)에만 집중하는 것이 합리적입니다.
* **"GC 언어는 실시간 게임 서버에 절대 쓸 수 없다"는 오해:** 현대 `.NET(C#)`이나 `JVM`은 객체 풀링(`ObjectPool`), 구조체(`struct`), 제로 알로케이션 패턴(`Span<T>`)을 적절히 적용하면 GC Pause를 수 밀리초 이하로 억제해 다수의 MMORPG/액션 게임 서버에서도 충분히 실전 투입됩니다.
* **"Node.js(TypeScript)는 싱글 스레드라서 멀티코어를 못 쓴다"는 오해:** Node.js의 JS 실행 루프가 단일 스레드일 뿐, 파일/DNS/암호화 등 내부 작업은 `libuv` 스레드 풀을 사용하며, 클러스터 모드(PM2/컨테이너 다중 인스턴스)나 `Worker Threads`로 멀티코어를 활용할 수 있습니다. 단, 한 요청 안에서 무거운 동기 CPU 루프를 돌리면 전체 이벤트 루프가 블로킹되므로 주의해야 합니다.
* **"TypeScript는 런타임에도 타입을 검사한다"는 오해:** TypeScript의 타입 정보는 트랜스파일(컴파일) 후 JavaScript가 되면 완전히 사라집니다. 외부 API 요청 본문이나 JSON 입력은 `zod` 같은 런타임 스키마 검증기를 별도로 둬야 안전합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **`C/C++`**은 GC 없는 메모리 제어와 극저지연으로 **실시간 게임 서버 코어**에 적합하고, **`C#`**은 `.NET` 성능과 Unity 연계 생산성으로 **게임 서버와 웹 백엔드를 모두 아우릅니다**.
2. **`JavaScript → TypeScript`**는 정적 타입과 비동기 이벤트 루프 생태계로 **웹 API·게이트웨이** 생산성이 뛰어나고, **`Java → Kotlin/Scala`**는 성숙한 JVM 생태계와 코루틴·가상 스레드로 **엔터프라이즈 백엔드 표준**을 담당합니다.
3. **`Erlang → Elixir`**는 BEAM VM의 상태 비공유 액터 모델을 통해 **대규모 동시 연결, 장애 격리, 고가용성 분산 통신 서버**에서 독보적인 강점을 가집니다.

---

## 🔗 참고 자료

- [03. 게임 서버 로드맵 정리](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md)
- [다음 개념: 멀티스레드 & 동기화](./multithreading-and-synchronization.md)
- [Microsoft .NET 문서 (ASP.NET Core & C#)](https://learn.microsoft.com/dotnet/)
- [TypeScript 공식 핸드북](https://www.typescriptlang.org/docs/)
- [Kotlin Coroutines 공식 가이드](https://kotlinlang.org/docs/coroutines-overview.html)
- [Elixir 공식 문서 (Processes & OTP)](https://elixir-lang.org/getting-started/processes.html)
