[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [TCP](./tcp.md)

---

# 💡 UDP & TCP vs UDP 비교

> **핵심 요약:** UDP는 연결 수립·순서 보장·재전송 없이 최소한의 오버헤드(8바이트 헤더)로 **데이터그램(Datagram)**을 전송하는 비연결형 프로토콜이며, 실시간성과 제어권이 중요한 게임·스트리밍 서버에서는 TCP와의 구조적 트레이드오프를 이해하고 UDP 또는 RUDP를 선택합니다.

* **분류:** CS / Network / Transport Layer (L4)
* **관련 키워드:** `#UDP` `#Datagram` `#RUDP` `#TCPvsUDP` `#HoLBlocking` `#Broadcast` `#Unreliable`

---

## 1. 개요 및 등장 배경 (Why)

TCP는 완벽한 신뢰성과 순서를 보장하지만, 이를 위해 연결 수립 지연(Handshake), 재전송 대기, 혼잡 제어에 따른 급격한 대역폭 축소를 감수해야 합니다.

* **실시간 서비스의 딜레마:** FPS·MOBA·레이싱 게임의 캐릭터 위치 동기화나 음성 통화(VoIP)에서는 0.5초 전의 유실된 좌표를 뒤늦게 재전송받는 것보다, **최신 좌표를 지연 없이 즉시 받는 것**이 훨씬 중요합니다.
* **UDP의 등장:** IP 계층 위에 **포트 번호로 프로세스를 구분**하고 **최소한의 오류 검출(Checksum)**만 추가한 초경량 전송 프로토콜이 UDP(User Datagram Protocol)입니다. 신뢰성이나 순서가 필요하다면 커널에 맡기지 않고 애플리케이션이 직접 원하는 수준만 구현(RUDP)할 수 있는 자유도를 제공합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 UDP 패킷 구조 (`Packet Structure`)

UDP 헤더는 **고정 8바이트**로 매우 단순합니다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

* **Source / Destination Port (16bit × 2):** 출발지·목적지 포트 번호 (Source Port는 응답이 불필요하면 0 가능)
* **Length (16bit):** UDP 헤더(8바이트) + 데이터 페이로드의 전체 바이트 길이
* **Checksum (16bit):** 헤더, 데이터, IP 가상 헤더(Pseudo Header)에 대한 오류 검출값. IPv4에서는 0으로 두어 생략할 수도 있으나 데이터 손상 방지를 위해 활성화가 권장되며, **IPv6에서는 필수**입니다.

### 2.2 UDP의 핵심 동작 특성

* **비연결형 데이터그램 (`Datagram`):** Handshake 없이 `sendto()` 호출 즉시 패킷을 내보냅니다. TCP처럼 바이트가 이어 붙거나 쪼개지지 않고, 송신 측이 보낸 **메시지 1개 = 수신 측 `recvfrom()` 1개**의 경계가 그대로 보존됩니다(단, MTU를 초과하면 IP 계층 단편화가 발생해 유실 위험이 커지므로 보통 MTU 이하로 전송).
* **혼잡 제어 부재 (`Congestion Control`):** UDP 프로토콜 자체에는 `cwnd` 같은 혼잡 제어가 없습니다. 애플리케이션이 속도를 조절하지 않고 무제한 송신하면 네트워크 버퍼가 차올라 패킷 드롭과 지연 폭증(Bufferbloat)을 일으키므로, 실시간 서버·QUIC·WebRTC 등은 애플리케이션 레벨에서 자체 송신률/혼잡 제어를 구현합니다.
* **신뢰성 부재와 RUDP (`Reliability` & `RUDP`):** UDP는 패킷 유실·중복·순서 역전을 허용합니다. 이를 보완하기 위해 게임 서버에서는 UDP 위에 **RUDP(Reliable UDP)** 계층을 얹어 사용합니다.
  * **신뢰성 비순서(Reliable Unordered):** 도착은 보장하되 먼저 도착한 패킷을 즉시 처리
  * **비신뢰성 순서(Unreliable Sequenced):** 오래된 시퀀스 패킷은 폐기하고 최신 상태만 반영(이동 동기화)
  * **멀티 채널/스트림:** 채팅(신뢰성)과 이동 좌표(비신뢰성)를 서로 다른 채널로 분리해 독립 처리 (예: `ENet`, `KCP`, `QUIC`)

### 2.3 Head-of-Line Blocking (HoL Blocking) 문제

TCP가 실시간 게임에서 가장 기피되는 결정적 이유 중 하나가 **HoL Blocking**입니다.

```text
[TCP 수신 버퍼]
송신 순서:  [Pkt 1] [Pkt 2 (유실!)] [Pkt 3 (도착)] [Pkt 4 (도착)]
TCP 동작:   Pkt 1 전달 ─▶ Pkt 2 재전송 완료까지 Pkt 3, Pkt 4를 앱에 넘기지 못하고 대기(Blocking)!

[UDP / RUDP]
송신 순서:  [Pkt 1] [Pkt 2 (유실!)] [Pkt 3 (도착)] [Pkt 4 (도착)]
UDP 동작:   Pkt 1 전달 ─▶ Pkt 3, Pkt 4 즉시 앱에 전달(최신 좌표 즉시 반영, 지연 없음)
```

---

## 3. 특징 및 비교

### 3.1 TCP vs UDP 5대 핵심 비교

| 비교 항목 | TCP | UDP |
| :--- | :--- | :--- |
| **신뢰성 (`Reliable vs Unreliable`)** | **Reliable:** ACK · 재전송 · 체크섬으로 데이터 100% 전달 보장 | **Unreliable:** 전달 여부·재전송을 보장하지 않음 (유실 가능) |
| **순서 (`Ordered vs Not Ordered`)** | **Ordered:** 시퀀스 번호 기반 엄격한 순서 보장 (HoL Blocking 발생) | **Not Ordered:** 패킷이 보낸 순서와 다르게 도착할 수 있음 |
| **무게 (`Heavyweight vs Lightweight`)** | **Heavyweight:** 20~60B 헤더, 3-Way Handshake, 연결 상태(TCB)·버퍼 유지 | **Lightweight:** 8B 고정 헤더, 무연결(Stateless), CPU·메모리 부하 최소 |
| **전송 단위 (`Packet vs Datagram`)** | **Byte Stream (Segment):** 메시지 경계 없음, 앱에서 프레이밍 필수 | **Datagram:** 호출 단위 메시지 경계가 그대로 유지됨 |
| **전송 방식 (`Streaming vs Broadcast`)** | **1:1 Streaming:** 유니캐스트 연결 지향 스트림만 지원 | **Datagram / Broadcast / Multicast:** 1:1뿐 아니라 1:N 브로드캐스트·멀티캐스트 지원 |

### 3.2 주 사용처 비교

| 구분 | TCP | UDP (및 RUDP) |
| :--- | :--- | :--- |
| **장점** | 구현이 단순하고 데이터 정합성이 완벽함 | 초저지연, HoL Blocking 회피, 맞춤형 신뢰성/재전송 제어 가능 |
| **단점** | Handshake/재전송/HoL Blocking으로 지연 편차(Jitter) 큼 | 유실·순서·혼잡 제어·NAT 세션을 직접 다루어야 함 |
| **주 사용처** | 웹(HTTP/1.1·2), DB, 파일 전송, 턴제 게임, MMORPG 일부, 결제/로그인 | FPS/액션/레이싱 게임 동기화, VoIP, 실시간 스트리밍, DNS, HTTP/3(QUIC) |

---

## 4. 예제 코드 (UDP 시퀀스 번호 기반 최신 상태 필터링 & 에코)

UDP 데이터그램의 경계 보존 특성과, 게임 서버에서 오래된 패킷을 버리는(Unreliable Sequenced) 기본 패턴을 보여주는 C++ 의사 코드입니다.

```cpp
#include <cstdint>
#include <cstring>
#include <iostream>
#include <arpa/inet.h> // recvfrom, sendto (Windows는 winsock2.h)

struct MovePacket {
    uint32_t sequence; // 네트워크 바이트 오더(htonl)로 송신 권장
    float x;
    float y;
};

// 수신 측에서 오래된(역전된) UDP 데이터그램 필터링
void HandleIncomingMove(const uint8_t* data, size_t len, uint32_t& lastSequence) {
    if (len != sizeof(MovePacket)) {
        return; // 데이터그램 크기 불일치 시 폐기
    }

    MovePacket pkt{};
    std::memcpy(&pkt, data, sizeof(MovePacket));
    uint32_t seq = ntohl(pkt.sequence);

    // 이미 처리한 시퀀스보다 이전 패킷이 뒤늦게 도착하면 무시 (Unreliable Sequenced)
    if (seq <= lastSequence) {
        std::cout << "[Drop] Outdated packet seq=" << seq << "\n";
        return;
    }

    lastSequence = seq;
    std::cout << "[Apply] seq=" << seq << " pos=(" << pkt.x << ", " << pkt.y << ")\n";
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **"UDP는 무조건 빠르고 TCP는 무조건 느리다"는 오해:** 대용량 파일 전송처럼 100% 신뢰성과 대역폭 최적화가 필요한 경우 커널에서 고도로 최적화된 TCP가 직접 만든 어설픈 RUDP보다 훨씬 빠르고 안정적입니다. UDP의 강점은 **평균 처리량**이 아니라 **패킷 손실 시의 낮은 지연 시간(Tail Latency)과 제어권**입니다.
* **UDP 단편화(Fragmentation) 주의:** UDP 데이터그램이 경로 MTU(보통 1500B, 안전 마진 약 1200~1400B)를 넘으면 IP 계층에서 여러 조각으로 쪼개집니다. 조각 중 **단 하나만 유실되어도 전체 UDP 데이터그램이 통째로 폐기**되므로 애플리케이션 페이로드 크기를 보수적으로 제한해야 합니다.
* **방화벽 및 NAT 타임아웃:** UDP는 연결 개념이 없어 공유기(NAT)나 방화벽이 일정 시간(보통 30~60초) 트래픽이 없으면 매핑 테이블을 삭제합니다. 연결을 유지하려면 주기적인 **Heartbeat / Keep-Alive 패킷**을 보내야 합니다.
* **UDP Flooding / 증폭 공격(Amplification):** 출발지 IP 검증이 없는 비연결 특성상 스푸핑된 IP로 작은 요청을 보내고 서버가 큰 응답을 보내게 만드는 DDoS 증폭 공격에 악용될 수 있습니다. 게임 핸드셰이크 시 Challenge-Response 토큰 검증이 권장됩니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. UDP는 **8바이트 고정 헤더**만 가지는 비연결형 데이터그램 프로토콜로, **경계가 보존**되지만 **신뢰성·순서·혼잡 제어**를 직접 책임지지 않습니다.
2. TCP와 UDP는 **Reliable vs Unreliable, Ordered vs Not Ordered, Heavyweight vs Lightweight, Stream vs Datagram, 1:1 vs Broadcast**라는 근본적 차이가 있습니다.
3. 실시간 게임 서버에서는 **Head-of-Line Blocking**을 피하기 위해 UDP를 사용하되, 필요한 메시지에만 시퀀스·ACK·선택적 재전송을 결합한 **RUDP** 형태로 활용하는 것이 핵심입니다.

---

## 🔗 참고 자료

* [RFC 768 - User Datagram Protocol](https://datatracker.ietf.org/doc/html/rfc768)
* [RFC 9000 - QUIC: A UDP-Based Multiplexed and Secure Transport](https://datatracker.ietf.org/doc/html/rfc9000)
* 관련 문서: [TCP](./tcp.md) · [IP 및 네트워크 보조 프로토콜](./ip-and-network-protocols.md) · [소켓 프로그래밍](./socket-programming.md)
