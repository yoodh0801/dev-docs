[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [서버 로드맵](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md) | [데이터베이스](./database.md)

---

# 💡 직렬화 (Serialization)

> **핵심 요약:** 직렬화는 메모리 위의 객체나 구조체를 네트워크 전송이나 파일 저장이 가능한 바이트 열(텍스트 또는 바이너리)로 변환하는 과정이며, 서버 패킷 통신에서는 크기·속도가 뛰어난 바이너리(`Protobuf`)를, API·설정 파일에서는 가독성이 높은 텍스트(`JSON`, `XML`, `YAML`, `TOML`)를 주로 사용합니다.

* **분류:** Network / Data Format / Server Architecture
* **관련 키워드:** `#Serialization` `#JSON` `#Protobuf` `#XML` `#YAML` `#TOML` `#SchemaEvolution`

---

## 1. 개요 및 등장 배경 (Why)

프로그램 내부의 객체는 포인터 주소, 언어별 메모리 패딩, 엔디안(Endianness)에 종속되어 있기 때문에 메모리를 그대로 소켓으로 보내거나 디스크에 저장하면 다른 머신이나 다른 언어로 작성된 서버·클라이언트에서 해석할 수 없습니다.

* **이종 환경 간 데이터 교환:** C++ 게임 서버, C# Unity 클라이언트, TypeScript 웹 백엔드가 동일한 구조의 데이터를 주고받으려면 공통 규약(직렬화 포맷)이 필요합니다.
* **상충하는 두 가지 목표:**
  1. **사람의 가독성과 유연성** (API 디버깅, 인프라·애플리케이션 설정 파일) → `JSON`, `XML`, `YAML`, `TOML`
  2. **네트워크 대역폭 절감과 초고속 파싱** (초당 수만~수십만 패킷을 주고받는 게임·RPC 서버) → `Protobuf` 등 바이너리 포맷

---

## 2. 동작 원리 및 구조 (How)

### 2.1 직렬화와 역직렬화 흐름

```text
[송신 측 메모리 객체]                                   [수신 측 메모리 객체]
 Player { id: 1024, hp: 95 }                             Player { id: 1024, hp: 95 }
            │                                                        ▲
     (1) 직렬화 (Serialize / Marshal)                       (3) 역직렬화 (Deserialize / Unmarshal)
            ▼                                                        │
 [전송 포맷 (Wire / File)] ──── (2) 소켓 전송 또는 디스크 저장 ────▶ [수신 바이트 버퍼]
   • 텍스트: {"id":1024,"hp":95}
   • 바이너리: 08 80 08 10 5F (Protobuf Tag + Varint)
```

### 2.2 텍스트 직렬화 vs 바이너리 직렬화 (`Protobuf`)

1. **텍스트 포맷 (`JSON`, `XML`, `YAML`, `TOML`)**
   * 데이터를 UTF-8 문자열로 인코딩하며, 대부분 **필드 이름(Key)이 페이로드에 매번 포함(Self-describing)**됩니다.
   * 사람이 열어서 바로 읽고 수정할 수 있지만, 문자열 파싱(토크나이징, 숫자→문자열 변환) 비용이 크고 데이터 크기가 큽니다.
2. **바이너리 스키마 포맷 (`Protobuf` — Protocol Buffers)**
   * `.proto` 파일에 메시지와 **고유 필드 번호(Field Tag, 예: `1`, `2`, `3`)**를 미리 정의하고 컴파일러(`protoc`)로 각 언어별 직렬화 코드를 생성합니다.
   * 와이어 포맷에서는 긴 필드 이름 문자열 대신 **`(field_number << 3) | wire_type` 태그**만 기록하고, 작은 정수는 **Varint(가변 길이 정수)**로 1~2바이트로 압축해 전송합니다.
   * **스키마 진화 (Schema Evolution):** 기존 필드 번호를 재사용하거나 바꾸지 않고 새 필드를 추가하면, 구버전 클라이언트는 모르는 태그를 안전하게 건너뛰고 신버전 서버는 없는 필드를 기본값으로 처리해 **하위/상위 호환성(Backward/Forward Compatibility)**을 유지할 수 있습니다.

---

## 3. 특징 및 비교

### 3.1 주요 직렬화 포맷 종합 비교

| 포맷 | 형태 | 스키마 필요 | 페이로드 크기 | 파싱 속도 | 주 사용처 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Protobuf`** | 바이너리 | 필수 (`.proto`) | **매우 작음** | **매우 빠름** | **게임 서버 패킷**, gRPC, 내부 마이크로서비스 RPC |
| **`JSON`** | 텍스트 | 선택 (JSON Schema) | 중간~큼 | 보통~빠름 | REST API, 웹 백엔드, 구조화 로그, NoSQL 문서 |
| **`XML`** | 텍스트 | 선택 (XSD/DTD) | **매우 큼** (닫는 태그) | 느림 | 레거시 엔터프라이즈(SOAP), UI 레이아웃, `.csproj`/Maven |
| **`YAML`** | 텍스트 | 없음 | 중간 | 느림 (문법 복잡) | Kubernetes, Docker Compose, GitHub Actions 설정 |
| **`TOML`** | 텍스트 | 없음 | 중간 | 빠름 | Rust(`Cargo.toml`), Python(`pyproject.toml`), 앱 설정 |

### 3.2 게임 서버 패킷 vs 설정 파일 선택 기준

* **실시간 게임 패킷 (`Protobuf` 권장):** 초당 20~60틱으로 수많은 유저의 위치·스킬·상태 패킷을 브로드캐스팅할 때 `JSON`은 대역폭과 문자열 파싱 CPU/GC 부담이 큽니다. `Protobuf`는 정적 타입 코드 생성, 작은 바이트 크기, 스키마 진화 지원으로 게임 패킷과 내부 서버 통신의 사실상 표준입니다. (단, 0에 가까운 역직렬화 지연이 극한으로 필요하면 Zero-copy 포맷인 FlatBuffers를 병행 검토합니다.)
* **웹 API·운영 툴 (`JSON` 권장):** 브라우저·curl·Postman으로 즉시 확인 가능하고 모든 언어가 기본 지원합니다.
* **인프라·서버 설정 파일 (`YAML` / `TOML` / `JSON`):**
  * 중첩 구조가 깊고 DevOps 생태계와 연동한다면 `YAML` (단, 들여쓰기 실수 주의).
  * 서버 포트, DB 접속 정보, 타임아웃처럼 키-값 섹션 위주로 명확한 타입과 주석이 필요하다면 모호함이 적은 `TOML`이 안전합니다.
  * 주석 없이 기계가 자동 생성·수정하는 설정은 `JSON`이 깔끔합니다.

---

## 4. 예제 코드

동일한 서버 설정/플레이어 정보를 각 포맷으로 표현한 예시입니다.

**1) `Protobuf` (`.proto` 스키마 정의 — 바이너리 전송)**

```protobuf
syntax = "proto3";
package game.protocol;

message PlayerMovePacket {
  uint64 player_id = 1; // 필드 번호(1)로 식별 → 이름 변경해도 호환 유지
  float pos_x = 2;
  float pos_y = 3;
  int32 zone_id = 4;    // 신규 필드 추가 시 구버전은 기본값(0) 또는 스킵
}
```

**2) `JSON` (API 페이로드 — 주석 불가, 키 반복 포함)**

```json
{
  "server": {
    "name": "world-kr-01",
    "port": 7777,
    "maxPlayers": 2000
  },
  "features": ["pvp", "guild"]
}
```

**3) `YAML` (인프라/서비스 설정 — 들여쓰기 기반, 주석 가능)**

```yaml
# 게임 서버 배포 설정
server:
  name: world-kr-01
  port: 7777
  max_players: 2000
features:
  - pvp
  - guild
```

**4) `TOML` (애플리케이션 설정 — 명시적 테이블 섹션, 타입 모호성 최소화)**

```toml
# 게임 서버 런타임 설정
[server]
name = "world-kr-01"
port = 7777
max_players = 2000
features = ["pvp", "guild"]
```

**5) `XML` (계층 구조/레거시 설정 — 태그 기반, 속성 지원)**

```xml
<ServerConfig name="world-kr-01">
  <Port>7777</Port>
  <MaxPlayers>2000</MaxPlayers>
  <Features>
    <Feature>pvp</Feature>
    <Feature>guild</Feature>
  </Features>
</ServerConfig>
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **Protobuf 스키마 진화 규칙 위반 주의:** 한 번 배포된 `.proto`에서 필드 번호를 삭제한 뒤 다른 용도로 **재사용하면 구버전 클라이언트 데이터와 타입 충돌**이 발생합니다. 사용하지 않는 번호는 반드시 `reserved 5, 6;`으로 예약해야 합니다.
* **Protobuf에 길이 프레임(Framing)이 없다는 점:** Protobuf 바이트 열 자체에는 메시지 전체 길이를 알리는 헤더가 내장되어 있지 않습니다. TCP 스트림 위에서 사용할 때는 반드시 패킷 앞에 **길이 헤더(`[4바이트 길이][Protobuf 페이로드]`)**를 붙여 패킷 경계를 구분해야 합니다.
* **YAML의 "노르웨이 문제(Norway Problem)" 등 암묵적 형변환:** YAML 1.1 파서에서는 따옴표 없는 `NO`, `yes`, `on`, `off`가 불리언(`false`/`true`)으로, `3.10`이 실수 `3.1`로 해석되는 함정이 있습니다. 버전 번호나 국가 코드 같은 문자열은 반드시 따옴표(`"NO"`, `"3.10"`)로 감싸야 합니다.
* **신뢰할 수 없는 XML/직렬화 입력의 보안 취약점:** XML 파서에서 외부 엔티티 참조가 켜져 있으면 **XXE(XML External Entity)** 공격에 노출될 수 있고, 일부 언어의 네이티브 객체 직렬화(`BinaryFormatter`, `pickle`, Java `ObjectInputStream`)는 **역직렬화 원격 코드 실행(RCE)** 취약점의 원인이 됩니다. 외부 입력에는 순수 데이터 포맷(`Protobuf`, `JSON`)과 스키마 검증을 사용해야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **`Protobuf`**는 필드 번호 기반 바이너리 인코딩으로 크기가 작고 파싱이 빠르며 스키마 진화에 강해 **게임 서버 패킷과 내부 RPC**에 가장 적합합니다.
2. **`JSON`**은 웹·API 표준으로 호환성과 디버깅이 뛰어나고, **`XML`**은 스키마·속성이 엄격한 레거시·문서형 환경에 쓰입니다.
3. **`YAML`**은 계층형 DevOps 설정에, **`TOML`**은 암묵적 형변환 없는 깔끔한 애플리케이션 설정 파일에 강점이 있습니다.

---

## 🔗 참고 자료

- [03. 게임 서버 로드맵 정리](../notes/game-developer-roadmap-notes/03_Server_Roadmap.md)
- [이전 개념: 멀티스레드 & 동기화](./multithreading-and-synchronization.md)
- [Protocol Buffers 공식 문서 (Encoding & Language Guide)](https://protobuf.dev/programming-guides/encoding/)
- [TOML 공식 명세 (v1.0.0)](https://toml.io/en/v1.0.0)
- [YAML 공식 명세](https://yaml.org/spec/)
