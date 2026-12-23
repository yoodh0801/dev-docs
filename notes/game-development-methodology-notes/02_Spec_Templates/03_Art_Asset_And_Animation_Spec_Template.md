[← 이전: 02. 시스템·경제·라이브옵스 규격서](./02_System_Data_And_LiveOps_Spec_Template.md) | [방법론 & 규격 목록](../README.md) | [다음: 04. 연출·VFX·사운드 규격서 →](./04_Directing_VFX_And_Audio_Spec_Template.md)

---

# 03. 아트 바이블 · 3D/2D 에셋 · 애니메이션 규격서 템플릿

> **포함 양식:** ① 아트 바이블 요약 템플릿 · ② 3D 모델링/PBR/LOD 규격서 · ③ 2D/픽셀/UI 아틀라스 규격서 · ④ 리깅·애니메이션·`Anim Notify` 동기화 시트

---

## 1. 아트 바이블 (Art Bible / Style Guide) 요약 템플릿

```markdown
# [프로젝트명] Art Bible (시각 기준서)

## 1. 아트 키워드 & 화풍
- **시각 컨셉 키워드 3가지:** `<예: 손그림 수채화 질감 · 높은 명도 대비 · 선명한 실루엣>`
- **비율(Proportion) 규칙:** <예: 4.5등신 스타일라이즈드, 손/무기 실루엣 강조>

## 2. 색상 팔레트 & Value Contrast (명도 대비) 규칙
| 영역 | 명도(Value) 범위 | 채도(Saturation) 범위 | 목적 |
| :--- | :---: | :---: | :--- |
| **배경 (Background)** | `20% ~ 55%` | 낮음~중간 | 캐릭터와 이펙트가 묻히지 않도록 차분하게 억제 |
| **플레이어블 / 적 (`Focal Point`)** | `35% ~ 85%` | 중간~높음 | 배경 대비 즉각적인 실루엣·피아식별 보장 |
| **위험 / `Telegraph` / VFX** | `75% ~ 100%` | 매우 높음 | 공격 판정·위협 요소를 최우선 인지시킴 |

## 3. 금지 사항 (Do's & Don'ts)
- `Albedo`에 순수 검정(`#000000`)·순수 흰색(`#FFFFFF`) 직접 사용 금지 (라이팅 반응 범위 보존)
- 환경 소품에 과도한 고주파 노이즈 텍스처 배치 금지 (가독성 저하 방지)
```

---

## 2. 3D 모델링 · PBR 텍스처 · LOD 규격서 템플릿

```markdown
# [프로젝트명] 3D 에셋 & PBR 제작 규격서

## 1. 씬/단위 · 토폴로지 공통 규격
- **단위 및 축 기준:** `1 unit = 1m` (`Y-up` Unity 기준 / 내보내기 전 `Freeze Transformation` 필수)
- **피벗(`Pivot`) 규칙:** 캐릭터는 양발 중앙 바닥(`0, 0, 0`), 문/뚜껑은 회전 경첩 축, 모듈형 벽면은 그리드 꼭짓점
- **메시 제약:** `N-gon` 금지 (`Quad` 작업 후 엔진 삼각화 검증), `Zero-Area Face`·중복 버텍스 정리

## 2. 폴리곤(`Tris`) & 텍스처(`Texel Density`) 예산표
| 에셋 등급 | `LOD0 Tris` 상한 | `LOD1 / LOD2` 비율 | 최대 텍스처 해상도 | 목표 `Texel Density` |
| :--- | :---: | :---: | :---: | :---: |
| **플레이어 / 보스** | `25,000 ~ 40,000` | `50% / 25%` | `2048×2048` | `1024 px/m` |
| **일반 몬스터** | `8,000 ~ 15,000` | `50% / 25%` | `1024×1024` | `512 px/m` |
| **배경 모듈/프롭** | `500 ~ 5,000` | `50% / Cull` | `1024~2048` (`Trim Sheet` 권장) | `512 px/m` |

## 3. UV · 채널 패킹 · 압축 포맷 규격
- **UV1 (텍스처용):** 이음새(`Seam`) 최소화, `UV Padding` 최소 `8px` (`1024px` 기준) ~ `16px` (`2048px` 기준) 확보
- **UV2 (라이트맵용):** 정적 배경 에셋 필수. `0~1` 공간 내 **절대 겹침 금지(Non-overlapping)** 및 아일랜드 간 충분한 여백
- **Normal Map 방향:** **OpenGL (`Y+`)** 기준 *(DirectX `Y-` 소스 사용 시 G채널 반전 필수)*
- **채널 패킹 (`ORM` / `MaskMap`):**
  - Unity URP 기준: `R = Metallic`, `G = Ambient Occlusion`, `B = Detail Mask`, `A = Smoothness`
  - (또는 팀 표준 `ORM`: `R = AO`, `G = Roughness`, `B = Metallic`)
- **텍스처 압축 & Mipmap:**
  - PC 타깃: `BC7` (Normal/고품질 Albedo), `BC1` (알파 없는 일반 맵)
  - 모바일 타깃: `ASTC 6x6` (또는 고품질 `4x4`)
  - **Mipmap:** 3D 배경·캐릭터 `ON` / UI 텍스처 `OFF`
```

---

## 3. 2D · 픽셀 아트 · UI 아틀라스 규격서 템플릿

```markdown
# [프로젝트명] 2D & UI 에셋 규격서

## 1. 해상도 · PPU · 아틀라스 규칙
- **기준 해상도 / 종횡비:** `1920×1080` (16:9 기준, 초광각/노치 `Safe Area` 대응)
- **PPU (Pixels Per Unit):** `<예: HD 2D 100 PPU | 픽셀 아트 16 or 32 PPU>`
- **Mixels 금지 규칙:** 모든 2D 스프라이트와 타일셋은 동일한 `PPU` 비율 유지 (화면 내 픽셀 크기 혼재 금지)
- **Sprite Atlas:** 씬·UI 화면 단위로 아틀라스 패킹, `Padding` 최소 `4px` (`Extrude Edges` 확인)

## 2. UI 9-Slice · Spine / 타일 규격
- **9-Slice:** 가변 크기 버튼·팝업 패널은 최소 모서리 장식 영역만 남기고 중앙 영역을 늘림 가능하게 Border 지정
- **2D Tilemap / Rule Tile:** 타일 1칸 규격 `128×128px` (또는 `16×16px`), `Filter Mode = Point` (픽셀 아트) / `Bilinear` (HD 2D)
- **Spine / 2D 스켈레탈:** 파츠별 여백 최소화 패킹, 드로우 콜 절감을 위해 단일 아틀라스 내 머티리얼 유지
```

---

## 4. 리깅 · 애니메이션 · `Anim Notify` 규격서 템플릿

```markdown
# [캐릭터명] 리깅 & 애니메이션 동기화 규격서

## 1. 리깅 & 스키닝 기준
- **Bind Pose:** `A-Pose` (어깨 45° 하강 — 어깨 스킨 꼬임 최소화)
- **최대 본(Bone) 개수 / 버텍스당 웨이트:** `<예: 플레이어 75본 이하 / 일반 적 40본 이하, 버텍스당 최대 4본 스키닝>`
- **Root Motion vs In-Place:**
  - 일반 이동(`Idle/Walk/Run`): **`In-Place`** (코드 이동 제어, 네트워크 동기화 유리)
  - 특수 돌진/피니셔: **`Root Motion`** (또는 커브 추출 데이터 사용)
- **FK / IK / Layer 규칙:** 기본 하체 이동 + 상체 `Avatar Mask` 조준/공격 레이어 분리, 경사로 접지용 `Foot IK` 본 마커 포함

## 2. 필수 애니메이션 리스트 & `Anim Notify` 동기화 시트 (`60fps` 기준)
| 클립명 | 루프 | 총 프레임 | `Anim Notify / Event` 마킹 프레임 | 연동 대상 (코드/VFX/사운드) |
| :--- | :---: | :---: | :--- | :--- |
| `A_Hero_Walk` | O | 40F | `8F`, `28F` → `Notify_Footstep` | 발소리 폴리(`Random Container`), 발먼지 VFX |
| `A_Hero_Attack01` | X | 30F | `7F` → `Notify_HitboxOn`<br>`11F` → `Notify_HitboxOff`<br>`14F` → `Notify_CancelOpen` | 검기(`Trail`) 스폰, 타격 사운드, 콤보 선입력 해제 |
| `A_Hero_Hit` | X | 18F | `0F` → `Notify_HitVFX` | 피격 플래시 머티리얼, 신음(`Effort Sound`) |
```

---

## 🔗 관련 문서

* [← 02. 시스템 테이블 · 경제 · 라이브옵스 규격서 템플릿](./02_System_Data_And_LiveOps_Spec_Template.md)
* [04. 연출 · 라이팅 · VFX · 사운드 규격서 템플릿 →](./04_Directing_VFX_And_Audio_Spec_Template.md)
* [02. 다직군 협업 & 핸드오프 파이프라인 방법론](../01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md)
