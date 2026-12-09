[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [데이터베이스](./database.md)

---

# 💡 웹 프레임워크 · RPC · 메시지 큐 (REST · gRPC · Apache Kafka)

> **핵심 요약:** 게임 서버 아키텍처에서는 실시간 인게임 소켓 서버 외에 인증·상점·운영 API를 담당하는 **웹 프레임워크**, 마이크로서비스 간 고성능 통신을 위한 **RPC(`REST` / `gRPC`)**, 그리고 대용량 로그와 비동기 이벤트를 느슨하게 연결하는 **메시지 큐(`Apache Kafka`)**가 함께 사용됩니다.

* **분류:** Network / Backend / Distributed Systems
* **관련 키워드:** `#Spring` `#ASPNETCore` `#NodeJS` `#REST` `#gRPC` `#HTTP2` `#Protobuf` `#MessageQueue` `#ApacheKafka`

---

## 1. 개요 및 등장 배경 (Why)

게임 서비스는 플레이어끼리 패킷을 주고받는 인게임 서버만으로 운영되지 않습니다. 로그인·결제·공지사항·친구 목록·운영 툴(GM Tool), 그리고 하루 수억 건씩 쏟아지는 전투·재화 로그 처리가 필요합니다.

* **웹 프레임워크의 필요성:** 인증이나 상점처럼 상시 TCP 연결이 필요 없는 요청-응답(Request-Response) 기능은 HTTP 기반 웹 서버로 분리하는 편이 오토스케일링과 보안(HTTPS, CDN, WAF) 적용에 유리합니다.
* **고성능 내부 통신(RPC):** 서비스가 로그인/매칭/길드/결제 등으로 쪼개지면(MSA), JSON 기반 `REST`보다 직렬화 크기와 파싱 비용이 적은 바이너리 기반 **`gRPC`**가 필요해집니다.
* **비동기 결합 분리(Message Queue):** 인게임 서버가 로그 DB나 보상 서버가 느려질 때까지 기다리면 게임이 멈춥니다. 중간에 **`Apache Kafka`** 같은 메시지 큐를 두어 서버 간 결합도를 끊고 트래픽 스파이크를 완충합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 주요 웹 프레임워크 (`Web`)

* **`Spring` (Java):** Spring Boot와 강력한 DI/AOP, Spring Security, JPA 생태계를 바탕으로 대규모 엔터프라이즈 백엔드 및 게임 플랫폼(계정·결제·빌링 서버)에서 가장 널리 쓰입니다.
* **`ASP.NET Core` (C#):** 고성능 크로스 플랫폼 웹 서버(Kestrel)와 내장 DI·미들웨어 파이프라인을 제공합니다. 인게임 서버나 Unity 클라이언트가 **C#**을 사용하는 팀에서는 DTO·유효성 검증·로직 코드를 그대로 공유할 수 있다는 큰 장점이 있습니다.
* **`Node.js` (JavaScript):** V8 엔진과 `libuv` 기반 싱글 스레드 이벤트 루프로 동작합니다. 가벼운 웹 API, 실시간 웹소켓 게이트웨이, 빠른 프로토타이핑 및 운영 백오피스 개발에 강점이 있습니다.

### 2.2 `REST`와 `gRPC` (`HTTP/2` + `Protobuf`)

```text
[REST (주로 HTTP/1.1 + JSON)]
  Client ──(GET /players/101, JSON 텍스트)──▶ Server  (직관적, 디버깅 쉬움, 페이로드 큼)

[gRPC (HTTP/2 + Protocol Buffers)]
  Client ──(HTTP/2 단일 TCP 멀티플렉싱 + 바이너리 프레임)──▶ Server  (초저지연, 스키마 강제)
```

* **`REST`:** URL로 자원을 표현하고 HTTP 메서드(`GET`, `POST`, `PUT`, `DELETE`)와 JSON으로 통신하는 표준 웹 API 스타일입니다. 외부 클라이언트/브라우저 연동에 최적입니다.
* **`gRPC`:** Google이 만든 고성능 RPC 프레임워크입니다.
  * **`HTTP/2` 기반:** 하나의 TCP 연결 위에서 여러 요청/응답을 동시에 주고받는 **멀티플렉싱(Multiplexing)**과 헤더 압축(HPACK), 양방향 스트리밍을 지원합니다.
  * **`Protobuf` (Protocol Buffers) 기반:** `.proto` 파일로 인터페이스와 메시지 스키마를 정의하면 각 언어(C++, C#, Java, Go 등)의 클라이언트/서버 스텁 코드가 자동 생성되며, JSON보다 훨씬 작은 바이너리로 고속 직렬화합니다.

### 2.3 메시지 큐 (`Message Queue`) — `Apache Kafka`

`Apache Kafka`는 대용량 실시간 이벤트 스트리밍에 특화된 분산 메시지 브로커입니다.

```text
[게임 서버 (Producer)] ──▶ [Kafka Broker]
                              └─ Topic: "game-logs"
                                   ├─ Partition 0: [msg0][msg1][msg2]... ──▶ [Consumer Group A - Consumer 1] (ES 적재)
                                   └─ Partition 1: [msg0][msg1]...       ──▶ [Consumer Group A - Consumer 2]
                                                                         ──▶ [Consumer Group B - Consumer 1] (Spark 분석)
```

* **핵심 구성 요소:**
  * **`Producer`:** 게임 서버 등 이벤트를 발행하는 주체(예: 매치 종료 이벤트, 골드 소비 로그).
  * **`Broker`:** 메시지를 디스크(OS 페이지 캐시 활용 순차 I/O)에 저장하고 중계하는 Kafka 서버 노드.
  * **`Topic` & `Partition`:** 논리적 채널인 `Topic`은 병렬 처리를 위해 여러 `Partition`으로 나뉩니다. 각 메시지에는 순번인 **`Offset`**이 붙습니다.
  * **`Consumer Group`:** 같은 목적을 가진 컨슈머 묶음입니다. 하나의 파티션은 동일 그룹 내 1개의 컨슈머에만 할당되어 병렬 소비가 가능하며, 다른 그룹(예: 로그 적재 그룹 vs 이상 탐지 그룹)은 동일 메시지를 독립적으로 재소비할 수 있습니다.
* **게임 서버 활용처:**
  * **게임 로깅 파이프라인:** 각 게임 서버의 유저 행동/재화 로그를 Kafka로 비동기 전송한 뒤, 별도 컨슈머가 Elasticsearch나 데이터 웨어하우스로 일괄 적재합니다.
  * **비동기 서버 분리 (Decoupling):** 인게임 서버가 매치 종료 후 전적 갱신·업적 달성·우편함 보상 지급을 직접 HTTP/RPC로 호출하는 대신 Kafka에 이벤트를 발행하면, 각 후처리 서버가 독립적으로 장애 격리된 상태에서 처리합니다.

---

## 3. 특징 및 비교

### 3.1 주요 웹 프레임워크 비교

| 구분 | `Spring` (Java) | `ASP.NET Core` (C#) | `Node.js` (JavaScript / TypeScript) |
| :--- | :--- | :--- | :--- |
| **런타임 모델** | JVM 멀티스레드 (서블릿 / WebFlux 선택) | .NET CLR 비동기(`async-await`) + Kestrel | 싱글 스레드 이벤트 루프 (`libuv`) |
| **강점** | 방대한 생태계, 안정적인 플랫폼/빌링 구축 | 매우 높은 처리량, Unity/C# 게임 서버와 코드 공유 | 빠른 개발 속도, JSON/비동기 I/O 처리 용이 |
| **주의점** | 초기 메모리 점유 및 부팅 시간 상대적으로 큼 | Linux 배포 시 .NET 런타임/컨테이너 최적화 필요 | CPU 집약적 연산 시 이벤트 루프 블로킹 위험 |

### 3.2 `REST` vs `gRPC`

| 구분 | `REST` | `gRPC` |
| :--- | :--- | :--- |
| **프로토콜** | 주로 HTTP/1.1 (HTTP/2도 가능) | **HTTP/2** 필수 |
| **데이터 포맷** | JSON / XML (텍스트 기반, 가독성 높음) | **Protobuf** (바이너리 기반, 경량·고속) |
| **계약(Contract)** | OpenAPI(Swagger) 문서 선택적 사용 | `.proto` 파일 기반 강제 스키마 + 코드 자동 생성 |
| **스트리밍** | 제한적 (SSE, WebSocket 별도 조합) | 네이티브 양방향 스트리밍 지원 |
| **주 사용처** | 게임 클라이언트-웹 API, 외부 연동, 운영 툴 | 마이크로서비스 간 내부 통신(매칭↔로비↔인벤토리) |

---

## 4. 예제 코드

`gRPC`의 `.proto` 인터페이스 정의와 `Kafka` Producer/Consumer 개념 예제입니다.

```protobuf
// match_service.proto: gRPC 서비스와 Protobuf 메시지 정의
syntax = "proto3";
package game.match;

service MatchService {
  rpc RequestMatch (MatchRequest) returns (MatchResponse);
}

message MatchRequest {
  int64 player_id = 1;
  int32 mmr = 2;
}

message MatchResponse {
  bool accepted = 1;
  string ticket_id = 2;
}
```

```csharp
// C# (Confluent.Kafka 스타일) 게임 서버 로그 비동기 발행 개념 예제
using var producer = new ProducerBuilder<string, string>(config).Build();

// playerId를 Key로 지정해 동일 플레이어 이벤트가 같은 Partition에 순서대로 쌓이도록 보장
await producer.ProduceAsync("player-economy-logs", new Message<string, string>
{
    Key = playerId.ToString(),
    Value = "{\"event\":\"BUY_ITEM\",\"itemId\":5002,\"gold\":-1000}"
});
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **인게임 실시간 동기화에 REST/Kafka 오용 금지:** 캐릭터 이동, 타격 판정처럼 수십 $\text{ms}$ 단위 실시간 동기화가 필요한 인게임 패킷은 TCP/UDP 커스텀 소켓 서버가 담당해야 하며, 웹(`REST`)이나 `Kafka`를 직접 연결해서는 안 됩니다.
* **`gRPC`의 브라우저 및 로드밸런싱 제약:** 웹 브라우저는 `gRPC`의 HTTP/2 저수준 프레임을 직접 제어할 수 없어 `gRPC-Web` 프록시가 필요합니다. 또한 HTTP/2는 단일 TCP 연결을 오래 유지하므로, L4 로드밸런서만 쓰면 특정 서버로 트래픽이 쏠릴 수 있어 L7(Envoy 등) 기반 부하 분산이 필요합니다.
* **`Kafka`의 순서 보장 범위:** `Kafka`는 토픽 전체가 아니라 **동일한 Partition 내부에서만** 메시지 순서를 보장합니다. 플레이어나 거래 단위의 순서가 중요하다면 반드시 동일한 `Key`를 지정해 같은 파티션으로 라우팅해야 합니다.
* **메시지 중복 처리와 멱등성(Idempotency):** 네트워크 재시도나 Consumer Rebalancing 과정에서 동일 메시지가 2번 이상 전달될 수 있습니다(At-least-once). 따라서 보상 지급 같은 컨슈머는 고유 이벤트 ID를 체크해 두 번 적용되지 않도록 **멱등성**을 보장해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 게임 서비스는 역할에 따라 **`Spring`**, **`ASP.NET Core`**, **`Node.js`** 같은 웹 프레임워크로 로그인·상점·운영 API를 분리해 운영합니다.
2. **`REST`**는 범용성과 디버깅 편의성이 뛰어나 외부/클라이언트 API에 적합하고, **`gRPC`**는 **`HTTP/2` + `Protobuf`**를 통해 내부 마이크로서비스 간 초저지연·타입 안전한 통신을 제공합니다.
3. **`Apache Kafka`**는 `Producer → Broker(Topic/Partition) → Consumer Group` 구조로 게임 로그 파이프라인과 서버 간 비동기 결합 분리(Decoupling)를 구현하는 핵심 인프라입니다.

---

## 🔗 참고 자료

* [Spring Framework 공식 문서](https://spring.io/projects/spring-framework)
* [ASP.NET Core 공식 문서](https://learn.microsoft.com/en-us/aspnet/core/)
* [gRPC 공식 문서](https://grpc.io/docs/)
* [Apache Kafka 공식 문서](https://kafka.apache.org/documentation/)
