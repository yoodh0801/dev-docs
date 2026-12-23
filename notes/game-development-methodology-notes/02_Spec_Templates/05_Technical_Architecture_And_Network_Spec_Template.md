[← 이전: 04. 연출·VFX·사운드 규격서](./04_Directing_VFX_And_Audio_Spec_Template.md) | [방법론 & 규격 목록](../README.md) | [다음: 06. QA·VCS·출시 게이트 →](./06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)

---

# 05. 기술 설계(TDD) · 렌더링 예산 · 네트워크 규격서 템플릿

> **포함 양식:** ① 클라이언트 기술 설계서 (Technical Design Document, TDD) · ② 렌더링·프레임 성능 예산서 · ③ 멀티플레이어 & 넷코드 규격서

---

## 1. 클라이언트 기술 설계 문서 (TDD) 템플릿

```markdown
# [시스템/모듈명] 기술 설계 문서 (TDD)

- **작성자 / 리뷰어 / 상태:** <이름> / <리드·서버·유관자> / <Draft / Approved>
- **연관 기획 Spec:** `<Feature Spec 링크>`

## 1. 목표 및 비목표 (Goals / Non-Goals)
- **Goals:** <예: GC 할당 0바이트로 초당 500개 투사체 충돌 처리 및 Addressables 비동기 로딩>
- **Non-Goals:** <예: 이번 단계에서 멀티플레이어 롤백 예측은 미포함>

## 2. 아키텍처 & 의존 방향 (Module & Pattern)
- **참조 패턴:** `<FSM/HFSM, EventChannelSO, ServiceLocator/DI, Command, Object Pooling>`
- **계층 분리:**
  - 순수 C# 도메인 로직 (Unity 의존 없음 → `EditMode` 단위 테스트 대상)
  - Unity 엔진 어댑터 (`MonoBehaviour`, `FixedUpdate` 물리, `Update` 입력/연출)
- **의존성 다이어그램:**
  `[InputActions] ──▶ [PlayerController] ──▶ [EventChannelSO] ──▶ [HUD / Audio / VFX]`

## 3. 실행 루프 · 메모리 · 스레딩 설계
- **타임스텝 구분:** `Update` (입력·카메라·`dt` 이동) vs `FixedUpdate` (`0.02s` 고정 물리·`CCD`)
- **Zero-Allocation & Pooling 계획:** <`ObjectPool` 초기 선할당 개수, `NonAlloc` 물리 쿼리 사용 여부, `Dispose`/구독 해제(`OnDisable`) 지점>
- **병렬/비동기 처리:** <`Job System / Burst / SIMD` 또는 `Addressables` 참조 카운트 관리>

## 4. 물리 · AI · 데이터 흐름 상세
- **충돌 & 공간 분할:** <사용 레이어 마스크, `Broad/Narrow` 비용 절감용 `Spatial Hash` 또는 `Layer Matrix`>
- **AI 모델:** <`FSM / Behavior Tree / Utility AI / GOAP` 및 `NavMesh / A*` 갱신 주기>

## 5. 테스트 및 검증 계획
- **EditMode 테스트:** <순수 C# 계산, 상태 전이, 풀 반납 경계 테스트>
- **PlayMode 테스트:** <씬 로드, `Tunneling` 방지, 메모리 누수 해제 검증>
```

---

## 2. 렌더링 · 프레임 성능 예산서 (Performance Budget Spec)

```markdown
# [프로젝트명] 클라이언트 성능 예산서

- **기준 최저 사양 (Min Spec):** `<예: PC GTX 1060 / 8GB RAM | 모바일 Snapdragon 778G / 4GB RAM>`
- **목표 프레임 레이트 & 예산:** `<60 FPS = 16.67ms | 30 FPS = 33.33ms>`

| 측정 항목 | 예산 상한 (최악 전투 시나리오 기준) | 주요 최적화 수단 |
| :--- | :---: | :--- |
| **CPU Main Thread** | `≤ 10.0 ms` | `Job System`, `Object Pooling`, `Spatial Partitioning` |
| **GPU Frame Time** | `≤ 12.0 ms` | `Baked GI`, `LOD/HLOD`, 반투명 `Overdraw` 억제 |
| **GC Alloc (인게임 루프)** | **`0 Bytes / Frame`** | `NonAlloc` API, 구조체(`struct`), 문자열 결합 제거 |
| **Draw Call / SetPass Call** | `Draw ≤ 1,500 (PC) / 150 (모바일)` | `SRP Batcher`, `GPU Instancing`, `Static Batching`, `Occlusion Culling` |
| **동시 Tris (화면 내)** | `≤ 1,500,000 (PC) / 250,000 (모바일)` | `LOD0~2`, `Frustum/Backface Culling`, `Impostor` |
| **총 RAM / VRAM 점유** | `RAM ≤ 2.5 GB / VRAM ≤ 1.5 GB` | `Mipmap Streaming`, `ORM Packing`, `BC7/ASTC`, `Addressables` 해제 |
| **Shader Variants** | 빌드 포함 변형 수 상한 설정 | `Shader Variant Stripping` + `Warm-up` (스터터 방지) |

- **주간 프로파일링 절차:** 실기기 릴리즈 빌드에서 `Profiler` + `Frame Debugger` / `RenderDoc`으로 최악 전투 씬(`Boss + 20 Enemies + VFX`) 캡처 후 예산 초과 시 해당 직군과 즉시 트리아지 진행.
```

---

## 3. 멀티플레이어 & 게임 네트워크 규격서 (Netcode Spec)

```markdown
# [프로젝트명] 네트워크 & 동기화 규격서

## 1. 토폴로지 · 프로토콜 · 서버 권한
- **서버 구조:** `<Dedicated Server | Listen Server (Host Migration 여부) | P2P>`
- **전송 프로토콜:**
  - 로그인·결제·채팅·매치메이킹: `TCP / HTTPS / gRPC`
  - 실시간 인게임 동기화: **`UDP / RUDP`** (`QUIC / ENet / KCP`) — `HoL Blocking` 회피
  - 채널 구분: 이동 좌표(`Unreliable Sequenced`) / 스킬·피격 확정(`Reliable Ordered/Unordered`)
- **Tick Rate:** 서버 시뮬레이션 `<20Hz ~ 60Hz>` / 클라이언트 스냅샷 보간 버퍼 `<100ms>`
- **권한 모델:** **`Authoritative Server`** ("클라이언트 입력만 받고 이동 검증·피격·재화는 서버가 최종 결정")

## 2. 패킷 직렬화 · 동기화 · 지연 보상 규칙
- **직렬화 & 프레이밍:** `<Protobuf / FlatBuffers>` + TCP 구간 `Length-Prefixed Framing` (Big-Endian 또는 합의된 규약)
- **실시간 반응성 보완 (선택 항목):**
  - [x] **Client-Side Prediction & Server Reconciliation:** 로컬 플레이어 이동 즉시 반영 및 오차 시 서버 스냅샷 기준 입력 재실행(Replay)
  - [x] **Entity Interpolation:** 타 유저/몬스터는 과거 스냅샷 간 보간 표시
  - [ ] **Lag Compensation (Rewind Hitbox):** 최대 `<150ms>` 한도 내에서 사격 시점 기준 히트박스 되감기 판정
- **대역폭 절감 & 연결 유지:**
  - **AOI (Interest Management):** `<예: 반경 40m 또는 3×3 그리드 셀 내 엔티티만 Delta Compression 전송>`
  - **NAT Traversal:** `<STUN / TURN / Relay Server>` 지원 및 `Heartbeat` 주기 `<5초>` (`30초` 무응답 시 타임아웃)
  - **Desync 방어:** 결정론적 난수 시드 분리 또는 서버 상태 주기적 체크섬 검증
```

---

## 🔗 관련 문서

* [← 04. 연출 · 라이팅 · VFX · 사운드 규격서 템플릿](./04_Directing_VFX_And_Audio_Spec_Template.md)
* [06. QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트 →](./06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)
* [04. 성능 예산 · 최적화 · QA 검증 방법론](../01_Methodologies/04_Performance_Budget_And_QA_Verification.md)
* [개념 정리: TCP](../../../concepts/tcp.md) · [UDP & TCP 비교](../../../concepts/udp-and-tcp-comparison.md) · [직렬화](../../../concepts/serialization.md)
