[← 이전: 클라이언트 로드맵](./02_Client_Roadmap.md) | [로드맵 홈](./README.md)

---

# 03. 서버 개발자 로드맵 (Server Roadmap)

> **학습 목표:** 게임 서버 개발자가 **기초(Learn the Basics) → 심화(Getting Deeper) → 전문화(Maximize Your Skills!)** 3단계에 걸쳐 익혀야 할 네트워크, 소켓, 동시성, 데이터베이스, 비동기 I/O, 분산/클라우드 인프라 영역을 파악한다.

* 범례: ⭐ 핵심 추천 (`Personal Recommendation`) / ⚪ 선택 고려 (`Possibilities`) / 🔸 택1 (`Pick any`)

---

## 1단계. 기초 다지기 (`Learn the Basics`)

네트워크 프로토콜의 동작 원리와 소켓 프로그래밍, 서버 주력 언어를 익히는 단계입니다.

### 1.1 TCP ⭐
* **연결 및 기본 동작 (`Operations #1`)** ⭐
  * `Connection` ⭐, `Resource Usage` ⚪
* **세그먼트 구조 (`Segment Structure`)** ⭐
* **데이터 전송 (`Data Transfer`)** ⭐
  * `Flow Control` (흐름 제어) ⭐, `Error Detection` (오류 검출) ⭐
  * `Congestion Control` (혼잡 제어) ⭐, `Reliable Transmission` (신뢰성 있는 전송) ⭐
* **확장 동작 (`Operations #2`)** ⭐
  * `Window Scaling` ⭐, `Timestamp` ⭐, `Out-of-Band Data` ⭐, `Selective Acknowledgement` ⭐
  * `Maximum Segment Size` ⚪
* **무결성 및 보안**
  * `Checksum` ⭐, `Byte Manipulation` ⭐
  * `Vulnerability` ⭐ → `Denial of Service` ⭐, `Connection Hijacking` ⭐, `Veto` ⭐

### 1.2 UDP & TCP vs UDP ⭐
* **UDP** ⭐
  * `Packet Structure` ⭐, `Checksum` ⭐, `Congestion Control` ⭐, `Datagram` ⭐, `Reliability` ⭐
* **TCP vs UDP 비교** ⭐
  * `Reliable vs Unreliable` ⭐
  * `Ordered vs Not Ordered` ⭐
  * `Heavyweight vs Lightweight` ⭐
  * `Packet vs Datagram` ⭐
  * `Streaming vs Broadcast` ⭐

### 1.3 IP ⭐
* **특성:** `Capability` ⭐, `Reliability` ⭐, `Link Capacity` ⭐
* **보안 (`Security`)** ⭐ → `TLS` ⭐
* **종류 (`Category`)** ⭐ → `IPv4` ⭐, `IPv6` ⚪
* **기능 (`Function`)** ⭐ → `Datagram Construction` ⭐, `IP Addressing` ⭐, `Routing` ⭐
* **트랜잭션/보조 프로토콜 (`Transaction`)** ⭐ → `ARP` ⭐, `DNS` ⭐, `DHCP` ⭐

### 1.4 소켓 프로그래밍 (`Socket Programming`) ⭐
* `API` ⭐ → `BSD Socket` ⭐, `Winsock` ⭐
* `Descriptor` ⭐
* `Address Conversion` ⭐

### 1.5 프로그래밍 언어 (`Programming Languages`) ⭐
* `C/C++` ⭐, `C#` ⭐
* `JavaScript` ⭐ → `TypeScript` 🔸
* `Java` ⚪ → `Kotlin` ⚪, `Scala` ⚪
* `Erlang` ⚪ → `Elixir` ⚪

---

## 2단계. 깊이 파고들기 (`Getting Deeper`)

멀티스레드 동기화, 데이터 직렬화, 데이터베이스 설계와 서버 프로그래밍 기법을 익히는 단계입니다.

### 2.1 멀티스레드 #1 (`Multi-thread #1`) ⭐
* **스레드 로컬 저장소 (`Thread Local Storage`)** ⭐ → `Windows` ⭐, `pthread` ⭐
* **동기화 (`Synchronization`)** ⭐
  * `Semaphore` ⭐, `Spinlock` ⭐, `Mutex` ⭐, `Condition Variable` ⭐, `Barrier` ⚪
* **비동기 반환/통신 (`Future and Promise`)** ⭐
  * `Coroutine` ⭐, `Channel` ⚪
* **확장 개념**
  * `Sharding` ⭐, `Fiber` ⚪

### 2.2 직렬화 (`Serialization`) ⭐
* `JSON` ⭐, `Protobuf` ⭐
* `XML` ⚪
* `YAML` 🔸, `TOML` 🔸

### 2.3 프로그래밍 기법 (`Programming techniques`) ⭐
* `Dump analysis` (덤프 분석) ⭐
* `Functional Programming` (함수형 프로그래밍) ⭐
* `Cipher` ⭐ → `SSL` ⭐
* `Design Pattern` ⚪, `Test driven development` ⚪, `Dependency Injection` *(차트 표기: Dependancy Injection)* ⚪

### 2.4 데이터베이스 (`Database`) ⭐
* **관계형 DB (`RDBMS`)** ⭐
  * `MS-SQL Server` ⭐, `MySQL` ⭐ (`MariaDB` ⭐, `AuroraDB` ⚪)
  * `SQLite` ⚪, `PostgreSQL` 🔸
* **SQL 및 데이터 접근 (`SQL`)** ⭐
  * `ORM` ⭐, `DAL` ⭐
* **비관계형 DB (`NoSQL`)** ⭐
  * `Key-Value` ⭐ → `Redis` ⭐, `Memcached` ⚪
  * `Document` ⭐ → `MongoDB` ⭐, `Dynamo DB` ⚪, `CouchBase` ⚪

---

## 3단계. 역량 극대화 (`Maximize Your Skills!`)

고성능 비동기 I/O 모델, 분산 아키텍처, 웹/RPC/메시지 큐, 클라우드 및 컨테이너 인프라를 다루는 단계입니다.

### 3.1 멀티스레드 #2 (`Multi-thread #2`) ⭐
* **비동기 I/O 모델 (`Asynchronous`)** ⭐
  * `Proactor` ⭐ → `IOCP` ⭐, `Registered IO` ⭐, `io_uring` ⚪
  * `Reactor` ⭐ → `select` ⭐, `epoll` ⭐, `WSAPoll` ⚪, `kqueue` ⚪
* **태스크 기반 동시성 (`Task-based`)** ⭐
  * `async-await (C#)` ⭐, `Concurrency (Java)` 🔸, `Thread Building Block (C++)` ⚪, `goroutine (Go)` ⚪
* **반응형 프로그래밍 (`Reactive`)** ⭐
  * `Approach` ⚪ → `OORP` ⭐, `FRP` ⭐
  * `Model` ⚪ → `Determinism` ⭐, `Synchrony` ⚪, `Update Process` ⚪
* **액터 모델 (`ActorModel`)** ⭐
  * `Akka (Java)` ⚪, `Akka.net (C#)` ⚪

### 3.2 웹, RPC, 메시지 큐
* **웹 프레임워크 (`Web`)** ⭐
  * `Spring (Java)` ⭐, `ASP.NET Core (C#)` ⭐, `Node.js (JavaScript)` ⭐
* **RPC** ⭐
  * `REST` ⭐, `GRPC` ⚪
* **메시지 큐 (`Message Queue`)** ⭐
  * `Apache Kafka` ⭐

### 3.3 클라우드, 클러스터링, 컨테이너, AI
* **클라우드 (`Cloud`)** ⭐
  * `Microsoft Azure` ⭐, `Google Cloud Platform` ⭐, `Amazon Web Service` ⭐
  * `Serverless` ⭐
* **데이터 클러스터링 (`Data Clustering`)** ⭐
  * `Apache Spark` ⭐
* **컨테이너 (`Container`)** ⭐
  * `Docker` ⭐ (`Docker Compose` ⚪), `Kubernetes` ⭐, `Windows Container` ⚪
* **AI** ⭐
  * `Deep Learning` ⭐ → `TensorFlow` ⭐, `PyTorch` ⭐
  * `Cloud ML` ⚪ → `Amazon ML` ⚪, `Azure ML` ⚪

---

## 💡 핵심 요약 (Key Takeaways)

1. **1단계**에서는 **TCP/UDP/IP 프로토콜의 원리와 차이**, **소켓 프로그래밍(BSD Socket/Winsock)**, `C/C++`·`C#` 기반 서버 언어를 익힙니다.
2. **2단계**에서는 **Mutex/Spinlock/Semaphore 등 동기화 기법**, **JSON/Protobuf 직렬화**, **RDBMS(MySQL/MS-SQL)와 NoSQL(Redis/MongoDB)**, **덤프 분석** 역량을 기릅니다.
3. **3단계**에서는 **IOCP/epoll 기반 비동기 네트워크 모델**, **REST/gRPC/Kafka**, **Docker·Kubernetes 및 클라우드 인프라**까지 확장하여 대규모 서버를 설계할 수 있게 됩니다.
