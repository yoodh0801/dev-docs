[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [UDP & TCP 비교](./udp-and-tcp-comparison.md)

---

# 💡 TCP (Transmission Control Protocol)

> **핵심 요약:** TCP는 신뢰성 없는 IP 네트워크 위에서 **연결 지향(Connection-Oriented)** 방식과 **흐름·혼잡 제어·재전송 메커니즘**을 통해 데이터가 손실·중복·순서 뒤바뀜 없이 정확하게 전달되도록 보장하는 전송 계층(L4) 프로토콜입니다.

* **분류:** CS / Network / Transport Layer (L4)
* **관련 키워드:** `#TCP` `#3WayHandshake` `#TIME_WAIT` `#FlowControl` `#CongestionControl` `#SACK` `#Framing` `#SYNFlooding`

---

## 1. 개요 및 등장 배경 (Why)

네트워크 계층의 IP 프로토콜은 패킷을 목적지까지 전달하려는 **최선형(Best-Effort)** 노력만 할 뿐, 패킷 유실·지연·순서 역전·중복 도착을 막아주지 못합니다.

* **초기 네트워크의 문제:** 애플리케이션마다 직접 패킷 유실 검출, 재전송, 순서 재조립을 구현해야 한다면 개발 비용이 크고 네트워크 혼잡도 악화됩니다.
* **TCP의 해결책:** 운영체제 커널의 전송 계층에서 **연결 수립·해제**, **순서 보장(Sequence Number)**, **응답 확인(ACK) 기반 재전송**, **흐름 제어(Flow Control)**, **혼잡 제어(Congestion Control)**를 표준화하여, 애플리케이션에는 마치 **끊김 없는 양방향 바이트 스트림(Byte Stream)** 파이프처럼 보이게 합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 연결 수립과 종료 (`Connection`: 3-Way / 4-Way Handshake & `TIME_WAIT`)

TCP는 통신 전 양측의 초기 시퀀스 번호(ISN)와 윈도우 크기·옵션을 동기화하기 위해 **3-Way Handshake**로 연결을 맺고, 종료 시 각 방향의 스트림을 독립적으로 닫기 위해 **4-Way Handshake**를 수행합니다.

```text
[연결 수립: 3-Way Handshake]               [연결 종료: 4-Way Handshake]
Client                      Server         Client (Active Close)        Server (Passive Close)
  │ ─── SYN (seq=x) ──────────▶ │            │ ─── FIN (seq=u) ──────────▶ │  (FIN_WAIT_1 → CLOSE_WAIT)
  │ ◀── SYN+ACK (seq=y,ack=x+1) │            │ ◀── ACK (ack=u+1) ───────── │  (FIN_WAIT_2)
  │ ─── ACK (ack=y+1) ────────▶ │            │ ◀── FIN (seq=v) ─────────── │  (LAST_ACK)
  ▼    ESTABLISHED 상태          ▼            │ ─── ACK (ack=v+1) ─────────▶ │  (TIME_WAIT → CLOSED)
```

* **`TIME_WAIT` 상태:** 먼저 `FIN`을 보낸 측(Active Close)은 마지막 `ACK`를 보낸 뒤 바로 소켓을 닫지 않고 **`2 × MSL`(Maximum Segment Lifetime, 보통 60초~120초)** 동안 `TIME_WAIT` 상태로 대기합니다.
  * **이유 1:** 마지막 `ACK`가 유실되어 상대방이 `FIN`을 재전송할 때 다시 응답하기 위함입니다.
  * **이유 2:** 네트워크에 지연된 이전 연결의 잔여 패킷(Wandering Duplicate)이 같은 포트로 생성된 새 연결에 섞이는 것을 방지합니다.

### 2.2 리소스 사용량 (`Resource Usage`)

TCP는 연결 상태를 유지(Stateful)해야 하므로 연결 수에 비례해 커널 리소스를 소비합니다.

* **TCB (Transmission Control Block):** 연결마다 시퀀스 번호, 상태 머신, 타이머, 옵션 등을 기록하는 커널 구조체를 유지합니다.
* **송수신 버퍼:** 각 소켓마다 커널 송신 버퍼(`SO_SNDBUF`)와 수신 버퍼(`SO_RCVBUF`)가 할당되므로, 수만~수십만 동시 접속을 처리하는 게임 서버에서는 버퍼 크기 튜닝과 파일 디스크립터 한도(`ulimit -n`) 관리가 필수입니다.

### 2.3 세그먼트 구조 (`Segment Structure`)

TCP 헤더는 옵션이 없을 때 **최소 20바이트**이며, 최대 60바이트(옵션 40바이트)까지 확장됩니다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |       |C|E|U|A|P|R|S|F|                               |
| Offset| Rsrvd |W|C|R|C|S|S|Y|I|            Window             |
|       |       |R|E|G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (0 ~ 40 Bytes)                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

* **Source / Destination Port (16bit × 2):** 송신/수신 프로세스 식별용 포트 번호
* **Sequence Number (32bit):** 현재 세그먼트 첫 바이트의 누적 바이트 오프셋
* **Acknowledgment Number (32bit):** 다음에 수신하기를 기대하는 바이트 번호(누적 ACK)
* **Data Offset (4bit):** 헤더 길이(4바이트 단위, 기본값 `5` → 20바이트)
* **Flags:** `SYN`(연결 요청), `ACK`(응답 확인), `FIN`(정상 종료), `RST`(연결 강제 재설정), `PSH`(수신 버퍼 즉시 상위 전달), `URG`(긴급 포인터 유효)
* **Window (16bit):** 수신 측이 현재 추가로 받을 수 있는 버퍼 여유 공간(`rwnd`)
* **Checksum (16bit) & Urgent Pointer (16bit):** 오류 검출용 체크섬 및 긴급 데이터 끝 오프셋

### 2.4 데이터 전송 핵심 제어 (`Data Transfer`)

1. **신뢰성 있는 전송 (`Reliable Transmission`):** 모든 바이트에 시퀀스 번호를 부여하고, 수신 측이 반환한 `ACK`를 확인합니다. `RTO`(Retransmission Timeout) 내에 `ACK`가 오지 않거나 동일 `ACK`가 연속 3회(3 Dup ACK) 도착하면 손실로 간주해 재전송합니다.
2. **오류 검출 (`Error Detection` & `Checksum`):** 헤더·페이로드뿐만 아니라 IP 계층의 출발지/목적지 IP·프로토콜·TCP 길이를 포함한 **가상 헤더(Pseudo Header)**까지 합산해 16비트 1의 보수 체크섬을 계산합니다. 이를 통해 비트 손상과 잘못된 IP 라우팅 오류까지 검출합니다.
3. **흐름 제어 (`Flow Control`):** 송신 속도가 수신 측 처리 속도보다 빨라 수신 버퍼가 넘치는 것을 막습니다. 수신 측이 헤더의 `Window` 필드로 알려주는 `rwnd`(Receive Window) 범위 내에서만 **슬라이딩 윈도우(Sliding Window)** 방식으로 전송하며, `rwnd = 0`이 되면 송신을 멈추고 주기적으로 Window Probe 패킷으로 공간 회복을 확인합니다.
4. **혼잡 제어 (`Congestion Control`):** 네트워크 중간 라우터 큐가 포화되어 패킷 드롭이 발생하는 것을 방지합니다. 송신 측은 자체적으로 혼잡 윈도우(`cwnd`)를 유지하며, 실제 송신 가능량은 `min(rwnd, cwnd)`로 제한됩니다.
   * **Slow Start (느린 시작):** `cwnd`를 초기값에서 매 RTT마다 지수적(2배)으로 증가
   * **Congestion Avoidance (혼잡 회피):** 임계치(`ssthresh`) 도달 후 선형(+1 MSS/RTT) 증가 (AIMD)
   * **Fast Retransmit / Fast Recovery (빠른 재전송·회복):** 타임아웃 전 3 Dup ACK 감지 시 즉시 재전송하고 `cwnd`를 절반으로 줄여 급격한 처리량 하락 방지 (실무에서는 `CUBIC`, `BBR` 등 발전된 알고리즘 사용)

### 2.5 확장 동작 (`Operations #2`)

* **Maximum Segment Size (`MSS`):** TCP 세그먼트 하나에 담을 수 있는 순수 애플리케이션 데이터의 최대 크기입니다. 이더넷 표준 MTU(1500B)에서 IP 헤더(20B)와 TCP 헤더(20B)를 뺀 **1460바이트**가 일반적이며, 3-Way Handshake 시 옵션으로 협상합니다.
* **Window Scaling:** 기본 `Window` 필드는 16비트(최대 65,535바이트)에 불과해 고대역폭·고지연(LFN) 환경에서 속도가 제한됩니다. Handshake 시 0~14 사이의 시프트 값을 협상해 윈도우 크기를 최대 **1GB**까지 확장합니다.
* **Timestamp:** 세그먼트마다 송신 타임스탬프를 기록해 RTT(왕복 지연 시간)를 정밀 측정하고, 고속 회선에서 32비트 시퀀스 번호가 한 바퀴 돌아 재사용될 때 구 패킷과 혼동되는 것을 막는 **PAWS(Protect Against Wrapped Sequences)**에 활용됩니다.
* **Selective Acknowledgement (`SACK`):** 기본 누적 ACK는 중간 패킷 1개가 빠져도 그 뒤의 모든 패킷을 재전송해야 할 수 있습니다. `SACK` 옵션을 켜면 정상 수신된 비연속 블록 범위를 알려주어 **유실된 세그먼트만 선택적으로 재전송**합니다.
* **Out-of-Band Data (`OOB`):** `URG` 플래그와 Urgent Pointer로 일반 스트림보다 먼저 처리해야 할 긴급 데이터(1바이트)를 표시합니다. 구현체(BSD vs RFC) 간 해석 차이가 있어 현대 게임 서버·웹 서비스에서는 별도 제어 채널을 두는 편이 일반적입니다.

### 2.6 바이트 조작 및 패킷 프레이밍 (`Byte Manipulation`)

* **엔디안(Endianness):** 네트워크 바이트 오더는 **Big-Endian**이 표준이지만, x86/x64 서버와 클라이언트 CPU는 **Little-Endian**을 사용합니다. 포트 번호나 패킷 길이 헤더 같은 멀티바이트 정수는 송수신 시 `htons`/`htonl`/`ntohs`/`ntohl` 또는 합의된 직렬화 규칙으로 바이트 순서를 맞춰야 합니다.
* **프레이밍(Framing):** TCP는 메시지 경계가 없는 **바이트 스트림**이므로, 애플리케이션이 `send()`를 두 번 호출해도 수신 측 `recv()`에서는 하나로 합쳐지거나(Sticky Packet) 절반만 잘려서(Split Packet) 도착할 수 있습니다. 이를 복원하려면 패킷 맨 앞에 길이를 명시하는 **Length-Prefixed Framing**(게임 서버 표준) 또는 `\r\n` 같은 **구분자(Delimiter)** 방식의 수신 버퍼 파싱이 필수입니다.

```text
송신 측: [패킷 A (10B)] [패킷 B (15B)]  ──TCP 스트림──▶  수신 측 recv() 1회: [패킷 A 전체 + 패킷 B 앞 5B]
해결책:  [Length=10 | Body A (10B)] [Length=15 | Body B (15B)] 형태로 길이를 먼저 읽어 정확히 10B, 15B씩 분리
```

### 2.7 주요 보안 취약점 (`Vulnerability`)

* **Denial of Service / SYN Flooding:** 공격자가 출발지 IP를 위조한 `SYN` 패킷을 대량 전송하고 `ACK`를 보내지 않아, 서버의 `SYN Backlog` 큐를 `SYN_RECEIVED` 상태의 반개방(Half-Open) 연결로 가득 채워 정상 접속을 마비시킵니다. 커널에 상태 테이블을 저장하지 않고 암호화 해시 시퀀스 번호를 응답에 실어 검증하는 **SYN Cookie**로 방어합니다.
* **Connection Hijacking (연결 탈취):** 공격자가 진행 중인 TCP 세션의 4-tuple(IP/Port)과 다음 `Sequence Number`를 예측·스니핑해 위조 패킷을 먼저 주입함으로써 세션을 가로채거나 악성 명령을 삽입합니다. TLS 암호화와 예측 불가능한 랜덤 ISN 생성으로 방어합니다.
* **Veto / TCP Reset Attack (강제 종료 방해):** 공격자가 시퀀스 번호 추측을 통해 위조된 `RST` 패킷(또는 연결 상태를 깨는 잘못된 세그먼트)을 주입하여 정상 진행 중인 TCP 연결을 강제 종료(거부·방해)시키는 공격입니다. BGP 세션 마비 등에 악용되며, TCP MD5/TCP-AO 인증 및 엄격한 시퀀스 윈도우 검증(RFC 5961)으로 대응합니다.

---

## 3. 특징 및 비교

### 3.1 TCP 전송 제어 기법 비교

| 구분 | 흐름 제어 (`Flow Control`) | 혼잡 제어 (`Congestion Control`) |
| :--- | :--- | :--- |
| **보호 대상** | **수신 측 호스트**(애플리케이션/커널 수신 버퍼) | **네트워크 경로**(중간 라우터·링크 대역폭) |
| **핵심 지표** | `rwnd` (수신 측이 TCP 헤더로 통지) | `cwnd` (송신 측이 패킷 손실·RTT로 추정) |
| **주요 기법** | Sliding Window, Zero Window Probe | Slow Start, Congestion Avoidance, Fast Recovery |
| **한계 시 동작** | 송신량 `min(rwnd, cwnd)`로 제한 | `cwnd` 축소로 네트워크 유입량 감소 |

### 3.2 TCP가 적합한 환경 vs 부적합한 환경

| 구분 | TCP 사용 권장 | TCP 사용 시 주의 필요 |
| :--- | :--- | :--- |
| **장점** | 유실·손상·순서 역전 걱정 없는 안전한 데이터 전달 | 연결 수립 지연(1-RTT) 및 재전송 대기(HoL Blocking) |
| **단점** | 헤더가 크고(20B+) 커널 상태·버퍼 메모리 부담 | 실시간 동기화 시 과거 패킷 재전송으로 최신 상태 지연 |
| **주 사용처** | 로그인·결제·채팅·인벤토리·HTTP/HTTPS·DB 통신 | 초당 20~60틱 실시간 위치/전투 동기화(UDP/RUDP 선호) |

---

## 4. 예제 코드 (Length-Prefixed 프레이밍 & 엔디안 처리)

TCP의 바이트 스트림 특성상 `recv` 루프에서 패킷 경계를 복원하고 네트워크 바이트 오더(Big-Endian)를 변환하는 최소 C++ 의사 구현 예제입니다.

```cpp
#include <cstdint>
#include <cstring>
#include <vector>
#include <arpa/inet.h> // htons, ntohs (Windows는 winsock2.h)

// 패킷 헤더: [2바이트 전체 페이로드 길이(Network Byte Order)] + [Body]
struct Packet {
    std::vector<uint8_t> body;
};

// 송신 시 프레이밍: 길이(Big-Endian) + 본문 직렬화
std::vector<uint8_t> FramePacket(const std::vector<uint8_t>& body) {
    uint16_t len = static_cast<uint16_t>(body.size());
    uint16_t netLen = htons(len); // Host(Little-Endian) -> Network(Big-Endian)

    std::vector<uint8_t> buffer(sizeof(netLen) + body.size());
    std::memcpy(buffer.data(), &netLen, sizeof(netLen));
    std::memcpy(buffer.data() + sizeof(netLen), body.data(), body.size());
    return buffer;
}

// 수신 버퍼에서 완성된 패킷만 추출 (Sticky / Split Packet 처리)
bool TryPopPacket(std::vector<uint8_t>& recvBuffer, Packet& outPacket) {
    if (recvBuffer.size() < sizeof(uint16_t)) {
        return false; // 헤더 2바이트도 아직 도착하지 않음
    }

    uint16_t netLen = 0;
    std::memcpy(&netLen, recvBuffer.data(), sizeof(uint16_t));
    uint16_t bodyLen = ntohs(netLen); // Network -> Host Byte Order

    if (recvBuffer.size() < sizeof(uint16_t) + bodyLen) {
        return false; // 본문이 부분 도착(Split)했으므로 다음 recv()까지 대기
    }

    outPacket.body.assign(
        recvBuffer.begin() + sizeof(uint16_t),
        recvBuffer.begin() + sizeof(uint16_t) + bodyLen
    );
    recvBuffer.erase(recvBuffer.begin(), recvBuffer.begin() + sizeof(uint16_t) + bodyLen);
    return true;
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **`send()` 성공 ≠ 상대방 수신 완료:** `send()`가 반환되었다는 것은 데이터가 **로컬 커널 송신 버퍼**에 복사되었다는 뜻일 뿐, 상대방 애플리케이션이 읽었음을 의미하지 않습니다.
* **`TIME_WAIT` 대량 발생과 포트 고갈:** 서버가 클라이언트와의 연결을 능동적으로 먼저 끊는 구조(Active Close)가 반복되면 `TIME_WAIT` 소켓이 쌓여 임시 포트(Ephemeral Port)가 고갈될 수 있습니다. 가능한 클라이언트가 먼저 종료하도록 설계하거나, 리스닝 소켓에는 `SO_REUSEADDR` 옵션을 적절히 활용합니다.
* **Nagle 알고리즘과 지연 ACK 충돌:** 작은 패킷을 모아 보내는 Nagle 알고리즘(`TCP_NODELAY` 기본 비활성화)과 수신 측의 Delayed ACK가 맞물리면 최대 수백 ms의 불필요한 지연이 발생합니다. 실시간 게임·RPC 서버에서는 `TCP_NODELAY` 옵션을 켜고 애플리케이션 버퍼에서 직접 배칭(Batching)하는 것이 일반적입니다.
* **TCP 체크섬을 보안 무결성으로 오해 금지:** TCP Checksum은 우발적인 비트 오류 검출용이지 악의적 변조 방어용이 아닙니다. 데이터 기밀성과 변조 방지는 반드시 **TLS** 계층에서 처리해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. TCP는 **3-Way Handshake**로 연결을 맺고 **4-Way Handshake(`TIME_WAIT` 포함)**로 안전하게 종료하며, 연결별 TCB와 버퍼 리소스를 사용합니다.
2. **Sequence/ACK 재전송, Checksum, Sliding Window(흐름 제어), `cwnd`(혼잡 제어)**를 통해 신뢰성을 보장하며, **Window Scaling · Timestamp · SACK · MSS** 옵션으로 고속 네트워크 성능을 극대화합니다.
3. TCP는 **바이트 스트림**이므로 실무에서는 **엔디안 변환과 길이 기반 프레이밍**이 필수이며, **SYN Flooding · Connection Hijacking · Reset(Veto)** 같은 공격에 대비해 SYN Cookie 및 TLS를 적용해야 합니다.

---

## 🔗 참고 자료

* [RFC 9293 - Transmission Control Protocol (TCP)](https://datatracker.ietf.org/doc/html/rfc9293)
* [RFC 7323 - TCP Extensions for High Performance (Window Scaling & Timestamp)](https://datatracker.ietf.org/doc/html/rfc7323)
* [RFC 2018 - TCP Selective Acknowledgment Options (SACK)](https://datatracker.ietf.org/doc/html/rfc2018)
* 관련 문서: [UDP & TCP 비교](./udp-and-tcp-comparison.md) · [IP 및 네트워크 보조 프로토콜](./ip-and-network-protocols.md) · [소켓 프로그래밍](./socket-programming.md)
