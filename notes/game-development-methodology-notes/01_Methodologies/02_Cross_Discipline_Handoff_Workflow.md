[← 이전: 01. 수명주기 & 마일스톤](./01_Production_Lifecycle_And_Milestones.md) | [방법론 & 규격 목록](../README.md) | [다음: 03. 데이터 주도 & 밸런싱 →](./03_Data_Driven_And_Balance_Methodology.md)

---

# 02. 다직군 협업 & 핸드오프(Hand-off) 파이프라인 방법론

> **목적:** 기획·아트·연출/VFX·사운드·프로그래밍·QA가 서로 다른 전문 용어와 작업 파일 때문에 엇갈리지 않도록, **직군 간 인계 기준(Definition of Done)**과 **형상관리·에셋 파이프라인 규칙**을 표준화합니다.

---

## 1. 직군 간 재작업이 발생하는 대표 원인 5가지

게임 개발에서 일정 지연의 상당수는 코딩 실력이 아니라 **직군 간 전제 조건 불일치**에서 발생합니다.

1. **치수 불일치:** 기획자의 `Greybox` 문 너비·점프 높이와 아티스트가 만든 3D 모델의 스케일(`1 unit = 1m`)·`Pivot`이 어긋남.
2. **텍스처/머티리얼 규칙 불일치:** 아트가 DirectX 노멀(`Y-`)이나 비패킹 텍스처를 넘겨 엔진(OpenGL `Y+` / `ORM MaskMap`)에서 음영이 뒤집히거나 VRAM이 3배 낭비됨.
3. **판정과 연출의 분리:** 기획의 `Frame Data`(선딜/판정/후딜)와 애니메이터의 클립, VFX/사운드의 `Anim Notify` 타이밍이 따로 놀아 타격감이 죽거나 억울한 피격 판정 발생.
4. **오디오 포맷/믹싱 누락:** 3D 사운드를 `Stereo`로 넘기거나 `Voice Limit` 없이 폭발음을 중첩해 `Clipping` 및 프레임 드롭 유발.
5. **씬/에셋 충돌과 `.meta` 유실:** 한 `.unity` 씬이나 `.prefab`을 두 명이 동시에 수정하거나 `.meta` 파일을 빠뜨려 `Missing Script`·참조 끊김 발생.

---

## 2. 표준 기능 개발 파이프라인 & 핸드오프 게이트 (DoD)

하나의 플레이어블 기능(예: 신규 몬스터·보스·무기·UI 화면)을 만들 때는 아래 순서를 따라 **직군별 완료 기준(Definition of Done)**을 충족한 뒤 다음 단계로 넘깁니다.

```text
[Step 1. 기획 Spec & Metrics]
   │  DoD: 코어 루프 목적, 수치 테이블, Frame Data/Telegraph, 예외 케이스(Soft Lock 방지) 확정
   ▼
[Step 2. Greybox / 기술 프로토타입 (클라 + 기획)]
   │  DoD: Placeholder 도형으로 이동/히트박스/AI/UI 흐름 동작 확인, Playtest 통과
   ▼
[Step 3. 에셋 제작 & 규격 검증 (아트 + VFX + 사운드)]
   │  DoD: Tris/Texel Density/ORM/LOD/Mono48kHz/Voice Limit 등 규격 시트 준수, Anim Notify 마킹
   ▼
[Step 4. 엔진 통합 & 룩뎁/폴리싱 (연출 + 클라)]
   │  DoD: EventChannel/Addressables 연결, 라이팅·Post-Processing·Ducking 믹싱 적용
   ▼
[Step 5. 프로파일링 & QA 검증 (클라 + QA)]
      DoD: Frame Budget·GC Alloc·Overdraw 목표 통과, Smoke/Regression/L10n 테스트 완료
```

### 직군별 인계(Hand-off) 필수 확인 체크리스트

| 인계 구간 | 넘기는 쪽이 반드시 확정·제공할 항목 | 받는 쪽이 검증할 항목 |
| :--- | :--- | :--- |
| **기획 → 전체** | `Core Pillars`, `Character Metrics`, 상태 전이도, 예외 조건, `Out of Scope` | 수치 모순 여부, 구현/제작 공수 및 네트워크 권한 영향 |
| **기획/레벨 → 아트** | `Greybox` 씬(실측 크기), `Sightline/Landmark` 배치, `Art Pass` 우선순위 | `Texel Density` 환산 가능 여부, `Modular Kit` 재사용 비율 |
| **아트 → 클라이언트** | `1 unit = 1m` 스케일, `Pivot` 정렬, `Freeze Transform`, `ORM/MRAO` 채널, `LOD0~2`, `Animation Event` 슬롯 | 임포트 경고 0건, 노멀 Y 방향 일치, 리깅 본/메모리 예산 준수 |
| **사운드 → 클라이언트** | 3D용 `Mono`/2D용 `Stereo`, `48kHz`, `LUFS` 노멀라이즈, `Variation` 샘플, `Bus` 분류 | `Load Type`(Decompress/Streaming), `Voice Limit`, `Ducking` 파라미터 연결 |
| **클라이언트 → QA** | 릴리즈 노트(변경 범위), 테스트 치트/디버그 커맨드, 예상 `Regression` 영향 범위 | `Smoke Test` 통과, `Repro Steps` 확인 가능 상태, 심볼(`.pdb`) 보관 |

---

## 3. 에셋 명명 규칙 & 형상관리(VCS) 운영 원칙

### 3.1 표준 접두사(Prefix) · 폴더 구조 예시
* 에셋 유형을 파일명만 보고도 식별할 수 있도록 팀 표준 접두사 규칙을 통일합니다.
  * 예: `SM_`(Static Mesh), `SK_`(Skeletal Mesh), `M_`(Material), `MI_`(Material Instance), `T_`(Texture, 접미사 `_BC`/`_N`/`_ORM`), `A_`(Animation), `VFX_`(Particle/VFX), `SFX_`/`BGM_`/`AMB_`(Audio), `UI_`(UI Sprite/Layout), `SO_`(ScriptableObject), `P_`(Prefab)
* 임시 리소스는 반드시 `Temp_` 접두사 또는 `_Placeholder/` 폴더에 격리하여 Beta 진입 전 전수 검색·교체할 수 있게 합니다.

### 3.2 VCS 선택 및 동시 수정 충돌 방지 규칙

| 항목 | Git + Git LFS (인디/중소규모) | Perforce P4V (중대형/AAA) |
| :--- | :--- | :--- |
| **코드 협업** | 브랜치 전략(`GitHub Flow` 등) + PR 코드 리뷰 | `Changelist` + `Shelve` 기반 리뷰 |
| **바이너리/씬 충돌 방지** | `.gitattributes` + **`git lfs lock` (File Locking)** 필수 | **`Exclusive Checkout` (단독 잠금)** 기본 활용 |
| **필수 공통 수칙** | • Unity `.meta` 파일 누락/고아 `.meta` 커밋 금지<br>• **한 `.unity` 씬을 2명 이상 동시 편집 금지** (Additive Sub-scene 또는 Prefab 분리로 작업 영역 격리) | • 작업 전 최신 리비전 동기화 후 잠금 획득<br>• 잠금 점유 후 장기 방치 금지 |

---

## 4. 플레이테스트 (`Playtest` / `FGT`) 및 피드백 수렴 루프

1. **가설 기반 테스트:** 단순히 "해보고 소감 말해 주세요"가 아니라 *"튜토리얼 없이 첫 3분 안에 대시 회피를 스스로 깨닫는가?"*처럼 검증할 질문을 정해 관찰합니다.
2. **관찰 우선, 변명 금지:** 테스터가 길을 잃거나 UI를 못 찾으면 개발자가 옆에서 설명해 주지 말고, **그 막힌 지점을 `Affordance` / `Signposting` 개선 목록으로 기록**합니다.
3. **행동 데이터 + 주관 피드백 교차 검증:** 테스터의 말("보스가 너무 어려워요")과 `Telemetry` 데이터(보스전 2페이즈 특정 패턴 피격률 85%, 회피 스태미나 고갈)를 합쳐 정확한 수치 조정을 도출합니다.

---

## 🔗 관련 문서

* [← 01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](./01_Production_Lifecycle_And_Milestones.md)
* [03. 데이터 주도 설계 · 경제 밸런싱 · 라이브옵스 방법론 →](./03_Data_Driven_And_Balance_Methodology.md)
* [아트 바이블 · 3D/2D 에셋 · 애니메이션 규격서 템플릿](../02_Spec_Templates/03_Art_Asset_And_Animation_Spec_Template.md)
* [QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트](../02_Spec_Templates/06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)
