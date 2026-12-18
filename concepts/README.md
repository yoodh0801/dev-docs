[← dev-docs 홈](../README.md) | **concepts** | [guides](../guides/README.md) | [notes](../notes/README.md) | [TIL](../TIL/README.md) | [templates](../templates/README.md)

---

# 💡 Concepts (개념 정리)

CS 기초, 프로그래밍 언어, 아키텍처, 네트워크, 데이터베이스, 개발 환경 등 핵심 개념과 동작 원리를 정리하는 공간입니다.

## 📚 문서 목록

- [💡 Git (분산 버전 관리 시스템)](./git.md) — Git의 등장 배경, 3가지 작업 영역, 스냅샷·브랜치·`HEAD` 동작 원리 및 비교 정리
- [💡 Git 브랜치 전략 (Git Flow · GitHub Flow · Trunk-Based)](./git-branching-strategies.md) — 주요 브랜치 전략과 병합 방식 비교, 프로젝트별 선택 기준 정리
- [💡 GitHub (원격 저장소 호스팅 · 협업 · `.github` 구조)](./github.md) — Git vs GitHub, Issue/PR/Actions 협업 흐름 및 `.github` 템플릿·`CODEOWNERS` 표준화 정리
- [💡 터미널(Terminal) · 셸(Shell) · CLI 기본 개념](./terminal-and-shell.md) — 터미널·셸·커널 구조, 표준 스트림(`stdin`/`stdout`/`stderr`), 파이프라인, `PATH` 및 주요 셸 비교
- [💡 IDE (통합 개발 환경)](./ide.md) — 5대 핵심 구성 요소, 정적 분석·빌드·디버깅 파이프라인 및 IDE vs 코드 에디터 비교
- [💡 MIT 라이선스 (MIT License)](./mit-license.md) — 허가형 오픈소스 라이선스의 권리·고지 의무·면책 조항 및 Apache 2.0 / GPL v3 비교
- [💡 C# 코드 구성 요소 (Tokens · Statements · Meta)](./csharp-code-structure.md) — 토큰(예약어·식별자·리터럴·연산자·구두점), 표현식/문/블록, 주석·전처리기·특성 정리
- [💡 자료구조 (Data Structures) & 시간 복잡도](./data-structures.md) — Big-O, 배열/리스트/스택/큐/해시 테이블/트리·힙/그래프 구조와 시간 복잡도 비교
- [💡 핵심 알고리즘 (탐색 · 정렬 · 그래프 · 최적화)](./algorithms.md) — 이진 탐색, 정렬, BFS/DFS, Dijkstra/`A*`, DP·그리디 핵심 개념 정리
- [💡 디자인 패턴 (Design Patterns) & SOLID 원칙](./design-patterns.md) — SOLID 원칙 및 생성·구조·행동 대표 패턴(Singleton, Factory, Observer, State, Strategy, Object Pool) 정리
- [💡 TCP (Transmission Control Protocol)](./tcp.md) — 연결 수립/종료, 세그먼트, 흐름/혼잡/오류 제어, Window Scaling/SACK, 엔디안 프레이밍 및 보안 취약점
- [💡 UDP & TCP vs UDP 비교](./udp-and-tcp-comparison.md) — 데이터그램 구조, RUDP 신뢰성 보완 및 TCP vs UDP 5대 핵심 차이점
- [💡 IP (Internet Protocol) & 네트워크 보조/보안 프로토콜](./ip-and-network-protocols.md) — IPv4/IPv6, MTU·단편화, 라우팅·NAT 및 TLS, ARP, DNS, DHCP 정리
- [💡 소켓 프로그래밍 (BSD Socket & Winsock)](./socket-programming.md) — BSD Socket vs Winsock, 디스크립터/핸들, 주소·엔디안 변환 및 TCP/UDP 소켓 흐름
- [💡 서버 프로그래밍 언어 비교](./server-programming-languages.md) — C/C++, C#, JS/TS, Java/Kotlin/Scala, Erlang/Elixir의 런타임·동시성·서버 적합성 비교
- [💡 멀티스레드 & 동기화 (TLS · 동기화 객체 · 샤딩 · Fiber)](./multithreading-and-synchronization.md) — TLS, Mutex/Spinlock/Semaphore/Condition Variable/Barrier, Future·Coroutine·Channel, 샤딩과 파이버
- [💡 데이터 직렬화 (JSON · Protobuf · XML · YAML · TOML)](./serialization.md) — 텍스트 vs 바이너리 직렬화, 스키마 진화 및 게임 패킷·설정 파일 선택 기준
- [💡 서버 프로그래밍 기법 (덤프 분석 · 함수형 · 암호화/SSL · TDD · DI)](./server-programming-techniques.md) — 크래시 덤프 분석, 함수형 프로그래밍, Cipher/SSL·TLS, 디자인 패턴, TDD, 의존성 주입
- [💡 데이터베이스 (RDBMS · SQL/ORM/DAL · NoSQL)](./database.md) — MS-SQL/MySQL/PostgreSQL/SQLite, ORM/DAL, Redis/Memcached/MongoDB/DynamoDB 및 Write-Back 캐싱
- [💡 비동기 I/O 모델 & 동시성 패러다임](./async-io-and-concurrency-models.md) — Proactor(IOCP/RIO/io_uring), Reactor(select/epoll/kqueue), Task 기반, Reactive(OORP/FRP), Actor 모델
- [💡 웹 프레임워크 · RPC · 메시지 큐 (Spring · REST/gRPC · Kafka)](./web-rpc-message-queue.md) — Spring/ASP.NET Core/Node.js, REST vs gRPC 및 Apache Kafka 아키텍처
- [💡 클라우드 · 데이터 클러스터링 · 컨테이너 · AI 인프라](./cloud-container-and-data-ai.md) — AWS/GCP/Azure/Serverless, Apache Spark, Docker/Kubernetes 및 TensorFlow/PyTorch/Cloud ML

---

## ✍️ 작성 기준

- "왜 필요한가?"와 "어떻게 동작하는가?" 중심으로 정리합니다.
- 가능한 경우 예제 코드나 다이어그램을 함께 작성합니다.
