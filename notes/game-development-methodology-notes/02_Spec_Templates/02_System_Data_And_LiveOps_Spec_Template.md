[← 이전: 01. 기획 & 레벨 규격서](./01_Game_Design_And_Level_Spec_Template.md) | [방법론 & 규격 목록](../README.md) | [다음: 03. 아트·애니메이션 규격서 →](./03_Art_Asset_And_Animation_Spec_Template.md)

---

# 02. 시스템 테이블 · 경제 · 라이브옵스 규격서 템플릿

> **포함 양식:** ① 마스터 데이터 테이블 스키마 명세서 · ② 확률/가챠 및 Faucet & Sink 경제 규격서 · ③ 텔레메트리 & 라이브옵스 운영 명세서

---

## 1. 마스터 데이터 테이블 스키마 명세서 (Data Schema Spec)

```markdown
# [테이블명, 예: ItemMasterTable] 데이터 스키마 규격서

- **저장 형태 / 파일 경로:** `<CSV / JSON / ScriptableObject>` (`Assets/Data/Master/...`)
- **데이터 구분:** `Master Data` (읽기 전용 정적 테이블)
- **연관 테이블 (FK):** `<EffectTable.EffectId>`, `<StringTable.LocalizationKey>`

## 1. 컬럼 정의
| 컬럼명 | 타입 | 필수/키 | 유효 범위 · 제약 조건 | 설명 |
| :--- | :--- | :---: | :--- | :--- |
| `ItemId` | `int` | **PK** | `10000 ~ 99999`, 삭제 금지(`IsDeprecated`) | 전역 고유 아이템 ID |
| `NameKey` | `string` | Not Null | `StringTable`에 반드시 존재할 것 | 다국어 이름 키 (`L10n`) |
| `Grade` | `enum` | Not Null | `Common / Rare / Epic / Legendary` | 아이템 등급 |
| `MaxStack` | `int` | Not Null | `1 ~ 9999` (`Hard Cap`) | 슬롯당 최대 중첩 수 |
| `SellGold` | `int` | Not Null | `>= 0` | NPC 상점 판매 시 획득(`Faucet`) |
| `Flags` | `bitmask` | - | `Tradable(1), Dismantlable(2), QuestOnly(4)` | 속성 조합 플래그 |

## 2. 수식 · 상한(Cap) · 밸런스 검증 규칙
- **적용 공식 / 수확 체감(`DR`):** `<예: 최종 피해감소 = Def / (Def + 500)>`
- **Soft Cap / Hard Cap:** `<예: 치명타 확률 Hard Cap 100%, 이동속도 Soft Cap 150%>`
- **빌드 타임 자동 검증 조건:**
  - [ ] 중복 `ItemId` 0건 / 음수 가격 0건
  - [ ] 모든 `NameKey`가 현지화 스트링 테이블에 매핑됨
```

---

## 2. 확률 · 가챠 · 재화 경제 (`Faucet & Sink`) 규격서 템플릿

```markdown
# [시스템/시즌명] 재화 경제 & 확률 규격서

## 1. 통화 및 재화 정의
| 재화명 | 분류 | 주요 획득처 (`Faucet`) | 주요 소모처 (`Sink`) | 인플레이션 방지 장치 |
| :--- | :--- | :--- | :--- | :--- |
| **골드** | `Soft Currency` | 스테이지 클리어, 일퀘, 분해 | 강화 비용, 수리, 상점 소모품, 거래소 세금(10%) | 강화 실패 소각 + 레벨 비례 `Sink` 상승 |
| **다이아** | `Hard Currency` | 유료 결제, 시즌 업적 소량 | 프리미엄 가챠, 코스메틱, 배틀패스 | 일일 무료 배포 상한선 고정 |

## 2. 일일 기대 유입/소모 균형표 (예상 모델)
- **일일 평균 Faucet (유입):** `<무과금 기준 골드 X / 다이아 Y>`
- **일일 평균 Sink (소모):** `<필수 성장 소비 골드 X' / 권장 소비 비율 85~105%>`
- **순환 경고 기준 (`Economy Audit`):** <서버 전체 보유량 일일 순증가율 `N%` 초과 시 알람>

## 3. 확률 테이블 & 보정 (`PRD` / `Pity System`) 명세
- **적용 확률 모델:** <Pure RNG / Pseudo-Random Distribution(PRD) / 가중치(Weighted)>
- **천장 규칙 (`Pity System`):** `<예: 80회 연속 Legendary 미획득 시 80회차 확정 지급, 획득 시 카운터 초기화>`
- **가중치 테이블 예시 (`DropTable_Boss_01`):**

| 보상 그룹 | 가중치 (Weight) | 실제 확률 (%) | 비고 |
| :--- | :---: | :---: | :--- |
| `Drop_Common` | 7000 | 70.00% | 확률 고지 대상 |
| `Drop_Rare` | 2500 | 25.00% | |
| `Drop_Epic` | 450 | 4.50% | |
| `Drop_Legendary` | 50 | 0.50% | 천장 카운터 연동 |

- **시뮬레이션 검증:** 몬테카를로 100,000회 실행 결과 기대값 오차 `±0.1%` 이내 확인 (`[ ]`)
```

---

## 3. 텔레메트리 & 라이브옵스 (`Remote Config / Kill Switch`) 명세서

```markdown
# [기능/패치명] Telemetry & LiveOps 운영 규격서

## 1. 핵심 추적 KPI & 퍼널 (Funnel / Cohort)
- **타깃 KPI:** <D1/D7 Retention, 스테이지 N 클리어율, 첫 결제 전환율, ARPU/LTV>
- **단계별 퍼널:** `stage_enter` → `boss_spawn` → `stage_clear / stage_fail` → `reward_claim`

## 2. Telemetry 이벤트 스키마
| 이벤트명 | 발생 시점 | 필수 파라미터 | 분석 목적 |
| :--- | :--- | :--- | :--- |
| `economy_faucet` | 재화 획득 시 | `currency_type`, `amount`, `source`, `balance_after` | `Faucet` 이상 급증/어뷰징 탐지 |
| `economy_sink` | 재화 소비 시 | `currency_type`, `amount`, `sink_type`, `item_id` | `Sink` 소모 효율 분석 |
| `combat_end` | 전투 종료 시 | `stage_id`, `result`, `ttk_sec`, `hp_remain_pct` | 난이도 벽·`TTK` 밸런싱 |

## 3. Remote Config & Kill Switch 제어 항목
| 설정 키 (`Key`) | 타입 / 기본값 | 원격 제어 목적 | 장애 시 Kill Switch 동작 |
| :--- | :--- | :--- | :--- |
| `event_double_drop_enabled` | `bool` / `false` | 드롭 2배 이벤트 ON/OFF | 버그 시 즉시 `false` 전환 |
| `trade_market_enabled` | `bool` / `true` | 거래소 활성화 여부 | 복제 어뷰징 감지 시 즉시 거래소 잠금 |
| `ab_test_tutorial_variant` | `string` / `"A"` | `A/B Test` 그룹 분기 | 문제 그룹 발생 시 `"A"`로 고정 롤백 |
```

---

## 🔗 관련 문서

* [← 01. 기획 & 레벨 디자인 규격서 템플릿](./01_Game_Design_And_Level_Spec_Template.md)
* [03. 아트 바이블 · 3D/2D 에셋 · 애니메이션 규격서 템플릿 →](./03_Art_Asset_And_Animation_Spec_Template.md)
* [03. 데이터 주도 설계 · 경제 밸런싱 · 라이브옵스 방법론](../01_Methodologies/03_Data_Driven_And_Balance_Methodology.md)
