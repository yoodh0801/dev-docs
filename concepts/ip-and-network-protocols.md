[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [소켓 프로그래밍](./socket-programming.md)

---

# 💡 IP 및 네트워크 보조 프로토콜 (IP · TLS · ARP · DNS · DHCP)

> **핵심 요약:** IP(Internet Protocol)는 서로 다른 물리 네트워크를 넘어 목적지 호스트까지 패킷을 **최선형(Best-Effort)**으로 라우팅하는 네트워크 계층(L3) 핵심 프로토콜이며, 실무에서는 주소 변환·해석·보안을 담당하는 **ARP · DNS · DHCP · TLS**와 결합하여 동작합니다.

* **분류:** CS / Network / Internet Layer (L3) & Supporting Protocols
* **관련 키워드:** `#IPv4` `#IPv6` `#BestEffort` `#MTU` `#Fragmentation` `#Subnet` `#NAT` `#Routing` `#ARP` `#DNS` `#DHCP` `#TLS`

---

## 1. 개요 및 등장 배경 (Why)

서로 다른 제조사와 물리 매체(이더넷, Wi-Fi, 광케이블 등)로 이루어진 수많은 로컬 네트워크(LAN)를 하나로 연결해 전 세계 단위로 패킷을 배달하려면, 물리 주소(MAC)와 독립적인 **논리적 주소 체계**와 **경로 탐색 규칙**이 필요했습니다.

* **데이터 링크 계층(L2)의 한계:** MAC 주소는 동일 로컬 네트워크 내 통신만 가능하며, 전 세계 수십억 장비의 MAC 주소를 계층 없이 라우팅하는 것은 불가능합니다.
* **IP의 역할:** 네트워크 계층(L3)에서 전 세계 호스트에 **논리 주소(IP Address)**를 부여하고, 패킷을 **데이터그램(Datagram)**으로 캡슐화해 라우터들을 거쳐 목적지까지 전달(Routing)합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 IP의 핵심 특성 (`Capability`, `Reliability`, `Link Capacity`)

* **역할과 능력 (`Capability`):** 비연결형(Connectionless) 방식으로 패킷(데이터그램)의 주소 지정과 라우팅을 담당합니다.
* **신뢰성 (`Reliability` - Best-Effort):** IP는 패킷을 전달하려 최선을 다할 뿐, **도착 보장·순서 보장·중복 제거·오류 복구를 수행하지 않는 Best-Effort(최선형) 프로토콜**입니다. 패킷 유실이나 순서 역전 처리는 상위 전송 계층(TCP 또는 RUDP)의 몫입니다.
* **링크 용량과 단편화 (`Link Capacity` - MTU & Fragmentation):** 각 물리 링크가 한 번에 실어 나를 수 있는 최대 크기를 **MTU(Maximum Transmission Unit)**라고 합니다(이더넷 표준 **1500바이트**).
  * IP 패킷이 중간 경로의 MTU보다 크면 라우터가 패킷을 여러 조각으로 쪼개는 **IP 단편화(Fragmentation)**를 수행하고, 최종 목적지 호스트가 이를 재조립(Reassembly)합니다.
  * 단편화된 조각 중 하나라도 유실되면 전체 패킷이 폐기되고 라우터 CPU 부하가 커지므로, 현대 네트워크에서는 헤더의 `DF(Don't Fragment)` 플래그를 켜고 **PMTUD(Path MTU Discovery)**로 경로상 최소 MTU를 사전에 파악해 단편화를 회피합니다.

### 2.2 IP의 주요 기능 (`Function`)

1. **데이터그램 구성 (`Datagram Construction`):** 상위 계층(TCP/UDP) 데이터 앞에 20바이트(기본) IPv4 헤더를 붙여 IP 패킷을 생성합니다.
   * 주요 필드: `Version`(4/6), `IHL`(헤더 길이), `Total Length`, `Identification / Flags(DF·MF) / Fragment Offset`(단편화 제어), `TTL`(라우터 경유 시 1씩 감소, 0이 되면 폐기해 무한 루프 방지), `Protocol`(상위 프로토콜: TCP=6, UDP=17), `Header Checksum`, `Source/Destination IP`
2. **주소 지정 · 서브넷 · NAT (`IP Addressing` / `Subnet` / `NAT`):**
   * **IP 주소와 서브넷(Subnet):** 32비트 IPv4 주소는 **네트워크 ID + 호스트 ID**로 구성되며, 서브넷 마스크(CIDR 표기 예: `192.168.1.0/24`)를 이용해 같은 네트워크 대역인지 외부 네트워크인지 판별합니다.
   * **사설 IP와 NAT(Network Address Translation):** IPv4 주소 고갈 문제를 해결하기 위해 내부망에서는 사설 IP(`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)를 쓰고, 공유기/게이트웨이에서 포트 번호와 함께 공인 IP로 변환(**PAT/NAPT**)해 외부와 통신합니다. (게임 P2P 통신에서는 NAT 장벽을 넘기 위해 STUN/TURN 및 **UDP Hole Punching**이 필요해집니다.)
3. **라우팅 (`Routing`):** 라우터는 목적지 IP와 자신의 **라우팅 테이블(Routing Table)**을 대조하여 **가장 길게 일치하는 접두사(Longest Prefix Match)** 규칙으로 다음 경로(**Next Hop**)를 결정해 패킷을 전달합니다.

### 2.3 보안 (`Security` - `TLS`)

IP 패킷은 기본적으로 **암호화되지 않은 평문**이며, 출발지 IP 변조(IP Spoofing)나 중간자 스니핑에 취약합니다.

* L3 계층 자체를 암호화하는 IPsec도 존재하지만, 설정 복잡도와 NAT 통과 이슈로 일반 애플리케이션·웹·게임 서버에서는 전송 계층 위에 동작하는 **TLS(Transport Layer Security)**(UDP 기반일 때는 **DTLS**)를 사용해 **기밀성(대칭키 암호화), 무결성(MAC/AEAD), 서버/클라이언트 인증(X.509 인증서)**을 보장합니다.

### 2.4 네트워크 트랜잭션 및 보조 프로토콜 (`Transaction`: `ARP`, `DNS`, `DHCP`)

실제 패킷 하나가 출발지 호스트에서 목적지 서버까지 도착하려면 IP 외에 다음 3가지 보조 프로토콜의 트랜잭션이 선행됩니다.

```text
[단말 부팅]  ──(1. DHCP: DORA)──▶  내 IP, 서브넷 마스크, 기본 게이트웨이 IP, DNS 서버 IP 자동 획득
[도메인 접속] ──(2. DNS 질의)───▶  "game.example.com" ──▶ 목적지 IP (예: 203.0.113.10) 획득
[패킷 송출]  ──(3. ARP 요청)───▶  기본 게이트웨이 IP의 실제 MAC 주소를 브로드캐스트로 조회 후 프레임 전송
```

* **DHCP (Dynamic Host Configuration Protocol):** 새 단말이 네트워크에 접속할 때 IP, 서브넷 마스크, 게이트웨이, DNS 주소를 자동으로 임대받는 프로토콜입니다. **DORA 4단계**(Discover → Offer → Request → Acknowledge)로 동작합니다.
* **DNS (Domain Name System):** 사람이 읽는 도메인 이름을 IP 주소로 변환하는 분산 계층 데이터베이스입니다. 로컬 캐시 → 재귀 리졸버(ISP/8.8.8.8) → Root → TLD(`.com`) → Authoritative 네임서버 순으로 질의하여 `A`(IPv4), `AAAA`(IPv6), `SRV` 레코드를 조회합니다.
* **ARP (Address Resolution Protocol):** 목적지(또는 기본 게이트웨이)의 논리적 IP 주소를 동일 LAN 상의 물리적 **MAC 주소**로 변환합니다. 로컬 네트워크 전체에 브로드캐스트(`Who has 192.168.1.1?`)를 보내 응답을 받아 **ARP 캐시 테이블**에 저장합니다.

---

## 3. 특징 및 비교 (`Category`: `IPv4` vs `IPv6`)

| 구분 | IPv4 | IPv6 |
| :--- | :--- | :--- |
| **주소 길이 및 개수** | **32비트** (약 43억 개, 주소 고갈 상태) | **128비트** (약 $3.4 \times 10^{38}$개, 사실상 무한) |
| **주소 표기법** | 10진수 점 구분 (`192.168.0.1`) | 16진수 콜론 구분 (`2001:0db8::1`) |
| **헤더 구조** | 20~60바이트 가변 크기, 헤더 체크섬 포함 | **40바이트 고정 크기**, 헤더 체크섬 제거(라우팅 고속화) |
| **단편화 처리** | 송신자 및 **중간 라우터** 모두 단편화 수행 | **송신자(End-Host)**만 수행 (라우터 부하 제거) |
| **NAT 필요성** | 사설 IP + NAT/PAT 사실상 필수 | 충분한 주소로 End-to-End 직접 연결 가능 |
| **전송/탐색 방식** | Unicast, Multicast, Broadcast (ARP 사용) | Unicast, Multicast, **Anycast** (Broadcast 제거, NDP 사용) |

---

## 4. 예제 코드 (IP 주소 · 서브넷 판별 및 DNS 조회 흐름)

C++ 또는 Python 환경에서 CIDR 서브넷 포함 여부 판별과 DNS 이름 해석이 IP 주소로 매핑되는 원리를 확인하는 최소 예제입니다.

```python
import ipaddress
import socket

# 1. IP Addressing & Subnet 판별 (IPv4 / IPv6 지원)
network = ipaddress.ip_network("192.168.10.0/24")
client_ip = ipaddress.ip_address("192.168.10.42")
gateway_ip = ipaddress.ip_address("10.0.0.1")

print(f"동일 서브넷 여부 ({client_ip}): {client_ip in network}")   # True -> 직접 ARP 후 전달
print(f"동일 서브넷 여부 ({gateway_ip}): {gateway_ip in network}") # False -> 기본 게이트웨이로 라우팅

# 2. DNS 조회 트랜잭션 (도메인 -> IPv4/IPv6 주소 목록)
addr_info = socket.getaddrinfo("example.com", 443, type=socket.SOCK_STREAM)
for family, _, _, _, sockaddr in addr_info:
    proto = "IPv6" if family == socket.AF_INET6 else "IPv4"
    print(f"[{proto}] Resolved Address: {sockaddr}")
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **IP는 호스트 간 전달, 포트는 프로세스 간 전달:** IP 주소는 목적지 컴퓨터(네트워크 인터페이스)까지만 안내하며, 그 안에서 어떤 서버 프로세스(웹 서버, 게임 서버, DB)가 패킷을 받을지는 L4(TCP/UDP)의 **포트 번호**가 결정합니다.
* **IP 기반 사용자 식별의 위험성:** NAT, 공용 Wi-Fi, 모바일 통신망(CGNAT) 환경에서는 수많은 사용자가 하나의 공인 IP를 공유하고, DHCP에 의해 IP가 수시로 바뀝니다. 어뷰징 차단이나 세션 유지를 IP 주소에만 의존하면 무고한 다수 사용자가 차단될 수 있습니다.
* **DNS 캐싱과 서버 이전:** DNS 레코드는 `TTL` 동안 OS, 브라우저, 리졸버에 캐시되므로 게임 서버 점검이나 IP 변경 시 즉시 전파되지 않습니다. 변경 전 미리 TTL을 낮춰두는 작업이 필요합니다.
* **MTU 블랙홀(Black Hole):** 중간 네트워크 방화벽이 ICMP(`Fragmentation Needed`) 패킷을 차단하면 PMTUD가 실패해 작은 패킷은 가는데 큰 패킷(예: TLS 인증서 체인)만 멈추는 현상이 생길 수 있습니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. IP는 **비연결형 · Best-Effort** 방식으로 패킷을 **주소 지정(Addressing) 및 라우팅(Routing)**하며, 신뢰성과 암호화는 상위 계층(**TCP/RUDP**, **TLS/DTLS**)이 담당합니다.
2. 링크 용량 한계인 **MTU**를 넘으면 **IP 단편화**가 발생해 성능과 손실 내성이 급감하므로 **PMTUD**와 페이로드 크기 제한이 중요합니다.
3. 실제 네트워크 통신은 **DHCP**(IP 자동 할당) → **DNS**(도메인 해석) → **ARP**(IP→MAC 변환) 트랜잭션과 **서브넷·NAT** 구조 위에서 동작합니다.

---

## 🔗 참고 자료

* [RFC 791 - Internet Protocol (IPv4)](https://datatracker.ietf.org/doc/html/rfc791)
* [RFC 8200 - Internet Protocol, Version 6 (IPv6)](https://datatracker.ietf.org/doc/html/rfc8200)
* [RFC 8446 - The Transport Layer Security (TLS) Protocol Version 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
* 관련 문서: [TCP](./tcp.md) · [UDP & TCP 비교](./udp-and-tcp-comparison.md) · [소켓 프로그래밍](./socket-programming.md)
