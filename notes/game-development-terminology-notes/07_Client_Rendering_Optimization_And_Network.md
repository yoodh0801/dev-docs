[← 이전: 06. 프로그래밍·엔진·수학·AI](./06_Game_Programming_Engine_And_Architecture.md) | [용어 백과사전 목록](./README.md) | [다음: 08. 프로덕션·QA·플랫폼·출시 →](./08_Production_QA_Platform_And_Release.md)

---

# 07. 클라이언트 최적화 · 그래픽스 · 게임 네트워크 용어

> **수록 범위:** GPU 렌더링 파이프라인과 프레임/드로우콜 최적화 기법, 프로파일링 도구, 실시간 멀티플레이어 동기화·지연 보상·네트워크 프로토콜 및 게임 서버 실무 용어를 정리합니다.

---

## 1. 렌더링 파이프라인 · 프로파일링 기초

* **렌더링 파이프라인 (Rendering Pipeline):** 3D 모델 데이터가 화면의 최종 픽셀이 되기까지의 단계 (`Input Assembler → Vertex Shader → Rasterizer → Fragment/Pixel Shader → Output Merger`).
* **포워드 렌더링 (Forward) vs 디퍼드 렌더링 (Deferred) vs 포워드+ (Forward+):**

| 구분 | Forward Rendering | Deferred Rendering | Forward+ (Clustered) |
| :--- | :--- | :--- | :--- |
| **동작 방식** | 오브젝트를 그리면서 영향받는 광원을 바로 계산 | 1차로 색상·노멀·깊이 등을 **G-Buffer**에 저장 후, 2차로 화면 픽셀에 조명 일괄 계산 | 화면을 타일/클러스터로 쪼개 광원을 컬링한 뒤 Forward 방식으로 셰이딩 |
| **장점** | 반투명 처리·MSAA·모바일 대역폭에 유리 | 수많은 동적 광원을 매우 효율적으로 처리 | 다수 광원 처리와 MSAA/반투명/커스텀 셰이더 유연성 양립 |
| **단점** | 한 오브젝트를 비추는 광원이 많아지면 비용 급증 | **G-Buffer** 대량 VRAM/대역폭 소비, 반투명·MSAA 제약 | 타일 광원 컬링 Compute/사전 패스 구성 필요 |

* **Z-버퍼 (Depth Buffer) & Z-파이팅 (Z-Fighting):** 각 픽셀의 카메라로부터 깊이 거리를 저장해 앞/뒤 가려짐을 판별하는 버퍼가 `Z-Buffer`다. 두 폴리곤 면이 거의 같은 좌표에 겹쳐 깊이 정밀도 오차로 화면이 번쩍이며 깜빡이는 현상이 **`Z-Fighting`**이다.
* **드로우 콜 (Draw Call) & 셋패스 콜 (SetPass Call):** CPU가 GPU에게 "이 메시를 이 설정으로 그려라"고 내리는 렌더링 명령(`Draw Call`)과, 셰이더/머티리얼/렌더 상태를 새로 바꾸는 무거운 전환 비용(`SetPass Call`). 드로우 콜이 과다하면 GPU가 놀아도 **CPU Bound** 병목이 발생한다.
* **CPU 바운드 (CPU Bound) vs GPU 바운드 (GPU Bound):** 한 프레임 예산(`16.67ms`)을 넘긴 원인이 CPU(스크립트, 물리, 드로우 콜 제출, GC)에 있는지, GPU(고해상도, 과도한 셰이더, 알파 **Overdraw**, 포스트 프로세싱)에 있는지 가르는 1차 병목 진단 기준.
* **프레임 디버거 (Frame Debugger) & RenderDoc:** 한 프레임 안에서 GPU에 제출된 모든 드로우 콜·렌더 타깃·셰이더 입력/출력을 한 단계씩 끊어 보며 렌더링 버그나 배칭 깨짐 원인을 추적하는 그래픽스 디버깅 툴.

---

## 2. 클라이언트 렌더링 · 메모리 최적화 기법

* **배칭 (Static / Dynamic Batching & SRP Batcher):** 같은 머티리얼을 쓰는 여러 오브젝트의 메시를 하나로 합쳐 드로우 콜을 줄이거나(`Static/Dynamic Batching`), 머티리얼 속성이 달라도 같은 셰이더 변형을 공유하면 GPU 상수 버퍼 전환을 건너뛰어 CPU 비용을 대폭 줄이는 기법(`SRP Batcher`).
* **GPU 인스턴싱 (GPU Instancing):** 동일한 메시와 머티리얼(나무 1,000그루, 풀, 총탄)을 **단 한 번의 Draw Call**로 위치·색상 행렬 배열만 넘겨 대량 렌더링하는 기법.
* **컬링 (Culling 3대장):** 화면에 보이지 않는 물체를 그리기 전에 미리 걸러 내는 기법.
  * **백페이스 컬링 (Backface Culling):** 카메라 반대쪽을 향한 뒷면 폴리곤 제외.
  * **프러스텀 컬링 (Frustum Culling):** 카메라 시야 절두체(화면 범위) 바깥의 오브젝트 제외.
  * **오클루전 컬링 (Occlusion Culling):** 시야 안에 있더라도 앞쪽 큰 건물/벽 뒤에 완전히 가려진 오브젝트까지 제외.
* **LOD (Level of Detail) & HLOD / 임포스터 (Impostor):**
  * **LOD:** 카메라에서 멀어질수록 폴리곤 수가 적은 단순 메시(`LOD0 → LOD1 → LOD2`)로 자동 교체.
  * **HLOD (Hierarchical LOD):** 멀리 있는 도시 블록·숲을 통째로 하나의 합쳐진 단순 메시/머티리얼로 치환.
  * **Impostor (Billboard LOD):** 아주 먼 3D 나무·건물을 미리 찍어 둔 2D 카드 이미지(사각형 1장)로 대체.
* **텍스처 / 밉맵 스트리밍 (Mipmap Streaming):** 카메라에 가까이 있는 물체만 고해상도 밉맵을 VRAM에 올리고, 먼 물체는 저해상도 밉맵만 유지해 비디오 메모리 초과를 막는 기법.
* **셰이더 배리언트 스트리핑 (Shader Variant Stripping):** 키워드 조합(`#pragma multi_compile`)으로 수만 개까지 폭증하는 셰이더 변형 중 실제 빌드에서 절대 안 쓰는 조합을 제거해 **빌드 시간·용량·런타임 셰이더 스터터(Shader Compilation Stutter)**를 줄이는 필수 작업.
* **필레이트 병목 (Fillrate Bottleneck) & 오버드로우 (Overdraw):** 저사양/모바일에서 화면 해상도가 높고 반투명 UI·파티클·풀잎이 여러 겹 겹쳐 GPU가 한 픽셀을 여러 번 칠하느라 프레임이 떨어지는 현상.

---

## 3. 게임 네트워크 · 멀티플레이어 동기화 용어

* **틱 레이트 (Tick Rate / Hz):** 서버(또는 물리/시뮬레이션 루프)가 1초에 몇 번 게임 월드 상태를 계산하고 패킷을 송신하는지 나타내는 빈도(예: MMORPG 10~20Hz, 경쟁 FPS 60~128Hz).
* **RTT (Round-Trip Time) / 핑 (Ping) & 지터 (Jitter):**
  * **RTT / Ping:** 클라이언트에서 보낸 패킷이 서버를 거쳐 응답이 돌아오는 왕복 지연 시간(`ms`).
  * **Jitter:** 핑 값이 일정하지 않고 `30ms → 140ms → 45ms`처럼 들쭉날쭉 흔들리는 지연 편차. (평균 핑보다 **Jitter와 Packet Loss**가 체감 렉을 더 크게 망가뜨린다).
* **HoL Blocking (Head-of-Line Blocking):** TCP처럼 순서 보장이 강제되는 프로토콜에서 앞선 패킷 1개가 유실되면, 이미 도착한 뒤쪽 최신 패킷들까지 대기해야 하는 지연 현상. 실시간 액션·FPS 게임에서 TCP 대신 **UDP / RUDP**(`ENet`, `KCP`, `QUIC`)를 쓰는 결정적 이유다.
* **데디케이티드 서버 (Dedicated) vs 리슨 서버 (Listen) vs P2P:**

| 토폴로지 | 구조 | 장단점 및 주 사용처 |
| :--- | :--- | :--- |
| **Dedicated Server** | 별도 데이터센터에 독립 서버 프로세스 가동 | 공정성·치트 방어·대규모 안정성 최상, 서버 유지비 발생 (경쟁 FPS, MMO) |
| **Listen Server** | 플레이어 중 1명(Host)의 PC가 클라+서버 겸임 | 서버 유지비 절감, Host 유리(Host Advantage) 및 방장 이탈 시 **Host Migration** 필요 (코옵 인디) |
| **P2P (Peer-to-Peer)** | 서버 없이 유저끼리 직접 통신 | 극소 지연 가능, **NAT 홀펀칭** 문제와 치트 취약성 높음 (1:1 격투 게임 롤백 넷코드 등) |

* **서버 권한 모델 (Authoritative Server):** 이동 검증, 피격 판정, 재화 계산의 최종 결정권을 클라이언트가 아닌 **서버가 보유**해 메모리 해킹/스피드핵을 원천 차단하는 보안 원칙("Never trust the client").
* **실시간 동기화 핵심 3대 기법 (FPS/액션 넷코드):**
  1. **클라이언트 측 예측 (Client-Side Prediction):** 내 입력을 서버 응답(`100ms` 뒤)까지 기다리지 않고 로컬에서 먼저 즉시 이동·발사시켜 즉각적인 조작감을 유지.
  2. **서버 재조정 (Server Reconciliation):** 뒤늦게 도착한 서버의 확정 좌표와 내 과거 예측 좌표가 다르면, 서버 시점으로 되감은 뒤 그 이후 입력을 다시 재실행(Replay)해 오차를 매끄럽게 보정.
  3. **엔티티 보간 (Entity Interpolation):** 다른 플레이어/적의 움직임은 과거 두 서버 스냅샷 사이(`약 100ms` 전)를 부드럽게 보간해 뚝뚝 끊김을 제거.
* **지연 보상 (Lag Compensation — Rewind Hitbox):** 핑이 100ms인 유저가 적을 조준해 쐈을 때, 서버는 총알이 서버에 도착한 현재 시점이 아니라 **해당 유저의 화면에 적이 보였던 100ms 전 과거 시점으로 히트박스를 되감아(`Rewind`)** 명중 여부를 공정하게 판정하는 기법. *(단, 고핑 유저에게 맞고 벽 뒤로 숨었는데 죽는 "피격 후 사망" 체감이 트레이드오프).*
* **롤백 넷코드 (Rollback Netcode):** 1:1 격투 게임 등에서 입력 지연을 넣지 않고 상대 입력을 직전 입력으로 예측해 즉시 진행하다가, 실제 입력 패킷이 도착해 예측이 틀렸을 때만 해당 프레임으로 상태를 되감아(`Rollback`) 1프레임 안에 재시뮬레이션하는 결정론적 동기화 기법.
* **관심 영역 필터링 (AOI, Area of Interest / Interest Management):** 오픈월드·MMO에서 전 세계 모든 유저 패킷을 모두에게 보내지 않고, 내 시야 반경이나 같은 존(Zone)·그리드 셀 안의 엔티티 정보만 선별 전송해 대역폭을 절감하는 기법.
* **스냅샷 & 델타 압축 (Snapshot & Delta Compression):** 전체 게임 상태(`Snapshot`)에서 직전 클라이언트가 수신 확인한 상태 대비 **변경된 값만 전송(`Delta`)**해 패킷 크기를 줄이는 기법.
* **NAT 통과 (NAT Traversal — STUN / TURN / UDP Hole Punching):** 가정용 공유기(NAT) 뒤에 숨은 유저들끼리 P2P/세션을 직접 연결하기 위해 외부 공인 IP/포트를 찾고(`STUN`) 방화벽 구멍을 뚫거나(`Hole Punching`), 실패 시 중계 서버(`TURN / Relay`)를 거치는 기술.
* **디싱크 (Desync):** 클라이언트와 서버, 또는 P2P 참여자 간 난수·부동소수점 오차·실행 순서 차이로 서로 다른 게임 상태가 되어버리는 치명적 동기화 오류.

---

## 4. 게임 서버 아키텍처 기초 용어

* **IOCP / epoll / io_uring:** 수만 명의 동시 접속 소켓 I/O를 소수의 스레드로 처리하는 OS 고성능 비동기 I/O 모델(Windows `IOCP`, Linux `epoll` / `io_uring`).
* **샤딩 (Sharding):** 단일 락이나 단일 DB에 부하가 몰리지 않도록 유저 ID나 맵/존 단위로 메모리·락·DB를 여러 조각으로 나누어 병렬 처리하는 분할 기법.
* **라이트백 캐싱 (Write-Back / Write-Behind):** 인게임 골드·경험치 변화를 매번 DB에 쓰지 않고 서버 메모리/`Redis`에 먼저 즉시 반영해 두었다가, 일정 주기나 로그아웃 시점에 RDBMS로 모아서 일괄 반영(`Flush`)하는 기법.
* **직렬화 포맷 & 패킷 프레이밍 (Protobuf / FlatBuffers & Framing):** 게임 패킷 크기와 파싱 속도를 줄이는 바이너리 직렬화(`Protobuf`, `FlatBuffers`)와, TCP 바이트 스트림에서 패킷 경계를 구분하기 위해 패킷 앞부분에 길이를 붙이는 규칙(**Length-Prefixed Framing**).

---

## 💡 직군 간 협업 핵심 포인트

1. 최적화 회의에서는 "느려요/끊겨요" 대신 **Profiler로 찍은 Frame Time(`ms`), `CPU Bound vs GPU Bound`, `Draw Call`, `GC Alloc`, `Overdraw` 수치**를 공유해야 아트(폴리곤/LOD/텍스처)와 프로그래밍(배칭/풀링/로직) 중 어디를 손댈지 정확히 가릴 수 있다.
2. 멀티플레이어 기획 시 **"누가 판정 권한을 가지는가(`Authoritative Server`)"**와 **"핑 차이가 날 때 누구 화면 기준인가(`Lag Compensation`)"**를 처음부터 정하지 않으면 출시 직전 치트 취약점이나 판정 불만 이슈로 구조를 뜯어고치게 된다.

---

## 🔗 관련 문서

* [← 06. 게임 프로그래밍 · 엔진 구조 · 수학/물리/AI 용어](./06_Game_Programming_Engine_And_Architecture.md)
* [08. 프로덕션 · 형상관리 · QA · 플랫폼 · 출시 용어 →](./08_Production_QA_Platform_And_Release.md)
* [개념 정리: TCP](../../concepts/tcp.md) · [UDP & TCP 비교](../../concepts/udp-and-tcp-comparison.md) · [비동기 I/O & 동시성](../../concepts/async-io-and-concurrency-models.md) · [직렬화](../../concepts/serialization.md)
