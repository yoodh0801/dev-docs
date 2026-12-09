[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [IP 프로토콜](./ip-and-network-protocols.md)

---

# 💡 소켓 프로그래밍 (Socket Programming)

> **핵심 요약:** 소켓(Socket)은 애플리케이션(유저 공간)이 운영체제 커널의 TCP/UDP/IP 네트워크 스택에 접근하기 위해 사용하는 **표준 프로그래밍 인터페이스(Endpoint)**이며, OS별 API(`BSD Socket` vs `Winsock`), 디스크립터 모델, 바이트 오더·주소 변환 규칙을 정확히 이해하는 것이 서버 개발의 출발점입니다.

* **분류:** CS / Network / System Programming
* **관련 키워드:** `#Socket` `#BSDSocket` `#Winsock` `#WSAStartup` `#FileDescriptor` `#inet_pton` `#htons` `#TCP` `#UDP`

---

## 1. 개요 및 등장 배경 (Why)

초기 네트워크 환경에서는 OS와 하드웨어마다 네트워크 카드 드라이버를 제어하는 방식이 제각각이었습니다.

* **추상화의 필요성:** 애플리케이션 개발자가 이더넷 카드 레지스터나 IP/TCP 패킷 조립을 직접 구현하지 않고, 파일을 읽고 쓰는 것처럼 일관된 함수 호출만으로 데이터를 송수신할 수 있는 계층이 필요했습니다.
* **소켓의 등장:** 1983년 UC 버클리의 4.2BSD 유닉스에서 **BSD 소켓(Berkeley Sockets)** API가 도입되었고, 이후 Linux·macOS 등 POSIX 계열의 사실상 표준이 되었습니다. Windows 역시 이를 수용하되 자체 커널 구조에 맞춰 확장한 **Winsock(Windows Sockets)** API를 제공합니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 API 차이 (`BSD Socket` vs `Winsock`)

| 구분 | BSD Socket (Linux / macOS / POSIX) | Winsock (Windows `winsock2.h`) |
| :--- | :--- | :--- |
| **초기화 / 정리** | 별도 초기화 불필요 | **`WSAStartup()`**으로 DLL 초기화 필수, 종료 시 **`WSACleanup()`** 호출 |
| **소켓 닫기** | `close(fd)` (일반 파일 닫기와 동일) | **`closesocket(sock)`** 전용 함수 사용 (`close` 불가) |
| **에러 코드 확인** | 전역/스레드 변수 `errno` | **`WSAGetLastError()`** 함수 호출 |
| **링크 라이브러리** | 표준 C 라이브러리(`libc`)에 포함 | `Ws2_32.lib` 링크 필요 |
| **고성능 I/O 멀티플렉싱** | `select`, `poll`, **`epoll`** (Linux), `kqueue` (BSD/macOS) | `select`, WSAAsyncSelect, **`IOCP`** (Completion Port) |

### 2.2 디스크립터 모델 (`Descriptor`: `File Descriptor` vs `SOCKET`)

* **POSIX File Descriptor (`int`):** 유닉스의 *"Everything is a file"* 철학에 따라 소켓도 일반 파일·파이프와 동일한 **정수형 파일 디스크립터(`int`)**로 관리됩니다. 프로세스별 FD 테이블의 인덱스이며, 실패 시 `-1`을 반환합니다. 따라서 `read()`/`write()`/`close()`를 그대로 쓸 수 있습니다.
* **Windows `SOCKET` (`UINT_PTR`):** Windows에서는 소켓이 일반 파일 핸들과 분리된 커널 객체 핸들(`SOCKET`, 64비트 환경에서 64비트 부호 없는 정수)로 표현됩니다. 실패 시 음수 비교(`< 0`)를 하면 안 되며 반드시 **`INVALID_SOCKET`**(및 함수 오류 반환값 **`SOCKET_ERROR`**) 상수와 비교해야 합니다.

### 2.3 주소 변환 및 네트워크 바이트 오더 (`Address Conversion`)

네트워크 장비와 프로토콜 헤더(IP, Port)는 **Big-Endian(Network Byte Order)**을 표준으로 사용하는 반면, 대부분의 PC·서버 CPU(x86/x64)는 **Little-Endian(Host Byte Order)**을 사용합니다. 따라서 소켓 주소 구조체(`sockaddr_in`, `sockaddr_in6`)를 채울 때는 반드시 변환 함수를 거쳐야 합니다.

* **정수 바이트 오더 변환:**
  * `htons(uint16_t)` / `ntohs(uint16_t)`: 16비트 정수(주로 **포트 번호**)를 Host ↔ Network 변환
  * `htonl(uint32_t)` / `ntohl(uint32_t)`: 32비트 정수(IPv4 주소, 패킷 길이 등)를 Host ↔ Network 변환
* **IP 문자열 ↔ 바이너리 변환 (현대 표준):**
  * `inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr)`: 사람이 읽는 문자열(Presentation) → 네트워크 바이너리(Numeric). IPv4(`AF_INET`)와 IPv6(`AF_INET6`) 모두 지원하므로 구형 `inet_addr`/`inet_ntoa` 대신 사용합니다.
  * `inet_ntop(AF_INET, &addr.sin_addr, buf, sizeof(buf))`: 바이너리 → IP 문자열 변환 (스레드 안전).

### 2.4 TCP / UDP 소켓 통신 흐름

```text
[TCP 서버]                                  [TCP 클라이언트]
socket() ──▶ bind() ──▶ listen()            socket()
                            │                   │
                        accept() ◀── 3-Way ─── connect()
                            │      Handshake    │
                      recv() / send() ◀───────▶ send() / recv()
                            │                   │
                      closesocket()           closesocket()

[UDP 서버]                                  [UDP 클라이언트]
socket() ──▶ bind()                         socket()
                │                               │
            recvfrom() ◀── 데이터그램 ──────── sendto()
            sendto()   ─── 데이터그램 ───────▶ recvfrom()
                │                               │
            closesocket()                   closesocket()
```

* **TCP 리스닝 소켓 vs 클라이언트 소켓:** TCP 서버에서 `listen()`까지 수행하는 소켓은 신규 접속을 수락(`accept()`)하기 위한 전용 소켓이며, `accept()`가 반환하는 **새로운 소켓 디스크립터**를 통해 실제 클라이언트와 `send()`/`recv()`를 수행합니다.
* **UDP는 `listen()`과 `accept()`가 없음:** 비연결형이므로 단일 소켓을 `bind()`한 뒤 `recvfrom()`으로 도착하는 모든 클라이언트의 주소(`sockaddr_in`)와 데이터그램을 바로 수신합니다.

---

## 3. 특징 및 비교

### 3.1 블로킹(Blocking) vs 논블로킹(Non-Blocking) 소켓

| 구분 | Blocking Socket (기본값) | Non-Blocking Socket (`O_NONBLOCK` / `FIONBIO`) |
| :--- | :--- | :--- |
| **동작 방식** | 데이터가 도착하거나 송신 버퍼 공간이 날 때까지 스레드 대기 | 즉시 반환 (준비되지 않으면 `EAGAIN`/`EWOULDBLOCK` 반환) |
| **장점** | 코드 흐름이 직관적이고 학습·프로토타이핑에 적합 | 단일/소수 스레드로 수만 개 소켓 상태를 감시 가능 |
| **단점** | 동시 접속자 수만큼 스레드가 필요해 C10K 문제 발생 | 이벤트 통지 모델(`epoll`/`IOCP`)과 상태 머신 구현 필요 |
| **주 사용처** | 간단한 툴, 소규모 동기 클라이언트 | 대규모 게임 서버, 웹 서버, 비동기 네트워크 엔진 |

---

## 4. 예제 코드 (크로스플랫폼 TCP 에코 서버 & UDP 송수신)

BSD Socket(Linux/macOS)과 Winsock(Windows)의 차이를 전처리기로 통합 처리한 C++ TCP/UDP 기본 예제입니다.

```cpp
// Windows: cl /EHsc server.cpp ws2_32.lib
// Linux:   g++ -std=c++17 server.cpp -o server
#include <iostream>
#include <cstring>

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib")
    using SocketHandle = SOCKET;
    #define CLOSE_SOCKET closesocket
    inline bool IsInvalidSocket(SocketHandle s) { return s == INVALID_SOCKET; }
#else
    #include <sys/socket.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    using SocketHandle = int;
    #define INVALID_SOCKET (-1)
    #define SOCKET_ERROR   (-1)
    #define CLOSE_SOCKET close
    inline bool IsInvalidSocket(SocketHandle s) { return s < 0; }
#endif

int main() {
#ifdef _WIN32
    WSADATA wsaData{};
    if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0) {
        std::cerr << "WSAStartup failed\n";
        return 1;
    }
#endif

    // 1. TCP 리스닝 소켓 생성
    SocketHandle listenSock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    if (IsInvalidSocket(listenSock)) {
        std::cerr << "socket() failed\n";
        return 1;
    }

    // TIME_WAIT 포트 재사용 허용
    int opt = 1;
    setsockopt(listenSock, SOL_SOCKET, SO_REUSEADDR, reinterpret_cast<const char*>(&opt), sizeof(opt));

    // 2. 주소 구조체 바인딩 (Address Conversion + Network Byte Order)
    sockaddr_in serverAddr{};
    serverAddr.sin_family = AF_INET;
    serverAddr.sin_port = htons(9000);                  // Host -> Network (16bit)
    inet_pton(AF_INET, "0.0.0.0", &serverAddr.sin_addr); // 모든 인터페이스 바인딩

    if (bind(listenSock, reinterpret_cast<sockaddr*>(&serverAddr), sizeof(serverAddr)) == SOCKET_ERROR) {
        std::cerr << "bind() failed\n";
        CLOSE_SOCKET(listenSock);
        return 1;
    }

    // 3. 연결 대기열 설정 및 클라이언트 수락
    if (listen(listenSock, SOMAXCONN) == SOCKET_ERROR) {
        std::cerr << "listen() failed\n";
        CLOSE_SOCKET(listenSock);
        return 1;
    }

    std::cout << "TCP Echo Server listening on port 9000...\n";

    sockaddr_in clientAddr{};
    socklen_t clientLen = sizeof(clientAddr);
    SocketHandle clientSock = accept(listenSock, reinterpret_cast<sockaddr*>(&clientAddr), &clientLen);

    if (!IsInvalidSocket(clientSock)) {
        char ipStr[INET_ADDRSTRLEN]{};
        inet_ntop(AF_INET, &clientAddr.sin_addr, ipStr, sizeof(ipStr));
        std::cout << "Connected: " << ipStr << ":" << ntohs(clientAddr.sin_port) << "\n";

        char buf[1024]{};
        int received = recv(clientSock, buf, sizeof(buf), 0);
        if (received > 0) {
            send(clientSock, buf, received, 0); // Echo 응답
        }
        CLOSE_SOCKET(clientSock);
    }

    CLOSE_SOCKET(listenSock);
#ifdef _WIN32
    WSACleanup();
#endif
    return 0;
}
```

> **UDP 서버 핵심 차이점:** `socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)` → `bind()` 후 `listen()`/`accept()` 없이 `recvfrom(udpSock, buf, sizeof(buf), 0, (sockaddr*)&clientAddr, &clientLen)`로 바로 수신하고 `sendto()`로 응답합니다.

---

## 5. 주의사항 및 오해하기 쉬운 점

* **부분 송수신(Partial Send/Recv) 처리 누락:** TCP 소켓에서 `send(sock, buf, 1000, 0)`을 호출해도 커널 버퍼 여유분에 따라 `400`만 반환될 수 있습니다. 특히 논블로킹 소켓에서는 반환 바이트 수를 확인해 남은 바이트를 이어 보내는 루프와, 프레이밍 기반 수신 버퍼 처리가 필수입니다.
* **`recv()` 반환값 `0`의 의미:** `recv()`가 `0`을 반환하면 오류가 아니라 **상대방이 `FIN`을 보내 정상적으로 연결을 종료(Graceful Shutdown)**했다는 신호입니다. 반면 `-1`(`SOCKET_ERROR`)은 실제 오류(또는 논블로킹의 `EWOULDBLOCK`)입니다.
* **Windows에서 `SOCKET`을 `int`로 캐스팅하는 실수:** 64비트 Windows에서 `SOCKET`은 64비트 `UINT_PTR`이므로 `int`로 캐스팅하거나 `< 0`으로 에러를 검사하면 잘못된 비교가 발생합니다. 반드시 `INVALID_SOCKET`과 비교해야 합니다.
* **`SO_REUSEADDR` 동작 차이:** Linux/BSD에서는 `TIME_WAIT` 상태 포트 재바인딩을 허용하는 용도이지만, Windows에서는 이미 다른 프로세스가 사용 중인 포트에도 바인딩이 허용될 수 있어 보안상 Windows에서는 `SO_EXCLUSIVEADDRUSE`를 함께 고려해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 소켓 API는 POSIX 계열의 **BSD Socket**(`int` File Descriptor, `close`, `errno`)과 Windows의 **Winsock**(`SOCKET` 핸들, `WSAStartup`/`WSACleanup`, `closesocket`, `WSAGetLastError`)으로 나뉩니다.
2. IP·포트 주소 변환 시에는 **`htons`/`htonl`**로 네트워크 바이트 오더(Big-Endian)를 맞추고, IPv4/IPv6 호환과 스레드 안전성을 위해 **`inet_pton`/`inet_ntop`**을 사용합니다.
3. TCP는 `socket → bind → listen → accept → send/recv` 흐름으로 연결마다 소켓이 생성되고, UDP는 `socket → bind → recvfrom/sendto` 흐름으로 단일 소켓에서 데이터그램을 주고받습니다.

---

## 🔗 참고 자료

* [Microsoft Learn - Windows Sockets 2 (Winsock) 공식 문서](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2)
* [Beej's Guide to Network Programming](https://beej.guide/guide/bgnet/)
* [Linux man7 - socket(2) / ip(7)](https://man7.org/linux/man-pages/man2/socket.2.html)
* 관련 문서: [TCP](./tcp.md) · [UDP & TCP 비교](./udp-and-tcp-comparison.md) · [IP 및 네트워크 보조 프로토콜](./ip-and-network-protocols.md)
