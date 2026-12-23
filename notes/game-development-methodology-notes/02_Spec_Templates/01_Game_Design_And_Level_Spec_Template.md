[← 방법론 & 규격 목록](../README.md) | [01. 기획 & 메커니즘 용어](../../game-development-terminology-notes/01_Game_Design_And_Mechanics.md) | [다음: 02. 시스템·경제·라이브옵스 규격서 →](./02_System_Data_And_LiveOps_Spec_Template.md)

---

# 01. 기획 & 레벨 디자인 규격서 템플릿

> **포함 양식:** ① One-Pager (High Concept & Core Pillars) · ② 기능 상세 기획서 (Feature Spec) · ③ 전투 프레임·판정 규격서 · ④ 레벨 & Character Metrics 규격서

---

## 1. One-Pager (프로젝트 콘셉트 & Core Pillars) 템플릿

```markdown
# [프로젝트명] One-Pager

- **작성자 / 최종 수정일:** <이름> / YYYY-MM-DD
- **타깃 플랫폼 / 장르 / 시점:** <예: PC(Steam) · 2D 액션 로그라이트 · 탑다운>
- **목표 마일스톤:** <Prototype / Vertical Slice / Alpha>

## 1. High Concept (한 줄 엘리베이터 피치)
- <누구에게 어떤 독특한 경험과 재미를 주는지 1~2문장으로 작성>

## 2. Core Pillars (핵심 설계 원칙 3~4개)
1. **[원칙 1]:** <예: 묵직한 근접 공방과 리스크-리워드 패링>
2. **[원칙 2]:** <예: 환경 요소를 조합해 스스로 해법을 찾는 Emergent 전투>
3. **[원칙 3]:** <예: 튜토리얼 팝업 없이 레벨 구조로 배우는 자연스러운 온보딩>

## 3. Core Loop & Meta Loop
- **Core Loop (초~분):** `<탐험/접근> → <교전/해결> → <전리품 획득> → <즉시 선택/강화>`
- **Meta Loop (시간~일):** `<스테이지 클리어> → <영구 해금/빌드 연구> → <상위 난이도 도전>`

## 4. 타깃 유저 & 레퍼런스
- **핵심 타깃:** <예: 하데스·데드셀류의 손맛과 빌드 다양성을 즐기는 유저>
- **레퍼런스 차별점:** <기존 레퍼런스 대비 우리가 집중할 1가지 차이점>

## 5. Out of Scope (이번 마일스톤에서 하지 않을 것)
- <예: 온라인 멀티플레이어, 커스텀 스킨 상점, 풀 보이스 컷신>
```

---

## 2. 기능 상세 기획서 (Feature Spec) 템플릿

```markdown
# [기능명] 상세 기획서 (Feature Spec)

- **담당 기획자 / 상태:** <이름> / <Draft / In Review / Approved>
- **연관 마일스톤 / Core Pillar:** <M1> / <Core Pillar #1>
- **대상 직군:** <클라이언트 / 서버 / UI / 아트 / VFX / 사운드 / QA>

## 1. 목적 및 플레이어 경험 (Why)
- 이 기능이 `Core Loop` / `Agency` / `Pacing`에 어떤 역할을 하는가?

## 2. 진입 조건 · 흐름 · 종료 조건 (Flow)
1. **진입 조건 (Unlock / Gate):** <Hard Gate / Soft Gate 조건>
2. **정상 흐름:** <상태 전이 및 플레이어 조작 순서>
3. **종료 · 보상 · 실패 처리:** <성공 시 보상, 실패/취소 시 상태 복구>

## 3. UI / UX & 피드백 명세
- **UI 유형:** <Diegetic / Non-Diegetic / Spatial / Meta UI>
- **Affordance / Signposting:** <플레이어가 설명 없이도 인지할 시각·청각 단서>
- **연출 연계:** <필요 VFX / 사운드(SFX·Ducking) / Camera Shake / 진동 목록>

## 4. 예외 상황 및 Soft Lock 방지 (Edge Cases)
| 예외 상황 | 기대 동작 |
| :--- | :--- |
| 기능 도중 피격/사망/씬 전환 발생 | <진행 취소, 쿨타임/재화 롤백 규칙> |
| 인벤토리 가득 참 / 재화 부족 | <우편함 지급 또는 진입 전 버튼 비활성화> |
| 네트워크 단절 또는 재접속 시 | <서버 검증 기준 동기화 또는 안전 재시작> |

## 5. 데이터 & Telemetry 연동 요구사항
- **참조 마스터 테이블:** `<Table_ID>`
- **수집할 Telemetry 이벤트:** `<event_name(params)>`

## 6. QA 검증 체크리스트 (Definition of Done)
- [ ] 정상/예외 플로우 모두 `Soft Lock` 없이 완주 가능
- [ ] 패드/키보드/터치(해당 시) 입력 전환 및 `Input Buffering` 정상 동작
```

---

## 3. 전투 메커니즘 · Frame Data 규격서 템플릿

```markdown
# [캐릭터/무기/보스명] 전투 프레임 & 판정 규격서

- **기준 프레임 레이트:** `60 FPS` (1 Frame = `16.67ms`)

## 1. 액션 Frame Data 테이블
| 액션/스킬명 | 선딜 (`Startup`) | 판정 (`Active`) | 후딜 (`Recovery`) | 캔슬 가능 시점 | 소모 자원 / 쿨타임 |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **약공격 1타** | 6F (0.10s) | 4F (0.07s) | 10F (0.17s) | Active 종료 후 회피/2타 캔슬 | - |
| **강공격** | 18F (0.30s) | 6F (0.10s) | 22F (0.37s) | Recovery 14F 이후 회피 캔슬 | 스태미나 25 |
| **대시 / 회피** | 0F (즉발) | `I-Frame` 10F | 6F (0.10s) | 종료 후 즉시 공격 가능 | 스태미나 20 / 0.4s |

## 2. Hitbox / Hurtbox · 경직 · 보정 규칙
- **Hitbox vs Hurtbox 비율:** <예: 플레이어 Hurtbox는 외형 대비 85%, 공격 Hitbox는 110%>
- **Hitstop (역경직):** 약공격 `2F` / 강공격 `5F` / 치명타·패링 `8F` *(카메라 셰이크와 동시 적용)*
- **Hitstun / Knockback / Poise:** <대미지별 경직 시간, 슈퍼아머 발동 구간 명시>
- **Input Buffering / Coyote Time:** 선입력 허용 `0.12s (7F)` / 코요테 타임 `0.10s (6F)`
- **Telegraph (적/보스 공격 예고):** 선딜 최소 `<0.45s>` 확보 + 전조 사운드 + 바닥 장판 색상 규칙
```

---

## 4. 레벨 디자인 & Character Metrics 규격서 템플릿

```markdown
# [스테이지/월드명] 레벨 & Character Metrics 규격서

## 1. Character Metrics (아트 · 레벨 · 클라 공동 표준 치수)
| 항목 | 표준 수치 (Unity `1 unit = 1m`) | 비고 |
| :--- | :---: | :--- |
| **플레이어 키 / 반지름** | 높이 `1.8m` / 반지름 `0.4m` | 캡슐 콜라이더 기준 |
| **기본 이동 / 질주 속도** | `5.0 m/s` / `8.0 m/s` | |
| **최대 점프 높이 / 수평 거리** | 높이 `2.2m` / 거리 `4.5m` | `Coyote Time` 미포함 순수 한계 |
| **문 / 복도 최소 폭 & 높이** | 문 폭 `2.0m`×높이 `2.6m`, 복도 폭 `3.5m` | 카메라 충돌 여유 포함 |
| **엄폐물(반엄폐/완전엄폐) 높이** | 반엄폐 `1.1m` / 완전엄폐 `2.2m` | 사격 시선(`LoS`) 기준 |
| **계단 / 경사로 최대 각도** | 계단 높이 `0.25m`, 경사 `40°` 이하 | `NavMeshAgent` Step/Slope 일치 |

## 2. 레벨 레이아웃 & 페이싱 설계
- **테마 & Sightline / Landmark:** <시작 지점에서 보이는 주요 랜드마크와 시선 유도 동선>
- **Golden Path vs Side Path:** <필수 진행 구간과 탐험 보상/Shortcut 루프백 위치>
- **Encounter / Pacing Beat:** <전투(긴장) ↔ 탐색/안전구역(이완) 배치 순서>
- **Breadcrumbing & Affordance:** <등불, 페인트, 수집물 등 비언어적 길잡이 배치 기준>

## 3. Greyboxing → Art Pass 체크리스트
- [ ] `Greybox` 상태에서 모든 점프·엄폐·카메라 시야·AI `NavMesh` 이동 검증 완료
- [ ] `Choke Point`에서 다수 적·플레이어가 끼이지 않는지 폭 확인 완료
- [ ] `Soft Lock` (낙하 후 귀환 불가, 문 잠금 순서 꼬임) 점검 완료
```

---

## 🔗 관련 문서

* [← 01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](../01_Methodologies/01_Production_Lifecycle_And_Milestones.md)
* [02. 시스템 테이블 · 경제 · 라이브옵스 규격서 템플릿 →](./02_System_Data_And_LiveOps_Spec_Template.md)
