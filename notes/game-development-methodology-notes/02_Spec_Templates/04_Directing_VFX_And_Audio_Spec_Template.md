[← 이전: 03. 아트·애니메이션 규격서](./03_Art_Asset_And_Animation_Spec_Template.md) | [방법론 & 규격 목록](../README.md) | [다음: 05. 기술 설계·네트워크 규격서 →](./05_Technical_Architecture_And_Network_Spec_Template.md)

---

# 04. 연출 · 라이팅 · VFX · 사운드 규격서 템플릿

> **포함 양식:** ① 씬 라이팅·포스트 프로세싱 룩뎁 규격서 · ② VFX 파티클·Overdraw·Telegraph 규격서 · ③ 카메라·컷신 연출 큐시트 · ④ 사운드·오디오 믹싱/임포트 규격서

---

## 1. 씬 라이팅 & 포스트 프로세싱 룩뎁(Look-dev) 규격서 템플릿

```markdown
# [스테이지/바이옴명] Lighting & Post-Processing 규격서

## 1. 라이팅 파이프라인 & 광원 정책
- **렌더링 모드 / GI:** `<URP Forward+ / Baked Lightmap + Mixed Directional>`
- **주 광원 (Directional Light):** 방향·색온도(`<예: 5500K>`), 강도, `Cascaded Shadow Maps (CSM)` 2~4단계
- **동적 광원 예산:** 화면 내 실시간 `Point/Spot Light` 동시 활성 최대 `<4~8개>` (`Baked Area Light` 우선 활용)
- **Light Probe / Reflection Probe:** 동적 캐릭터가 지나는 모든 이동 경로에 `Light Probe` 격자 배치, 실내/수면 구역별 `Reflection Probe` 박스 경계 정리
- **그림자 아티팩트 기준:** `Shadow Acne`와 `Peter Panning`이 없는 `Bias / Normal Bias` 기준값 고정

## 2. HDR · Tone Mapping · Post-Processing 프로파일
| 효과 | 사용 여부 | 기준 수치 / 목적 |
| :--- | :---: | :--- |
| **Tone Mapping** | O | `ACES Filmic` 고정 (색감 기준 통일) |
| **Bloom** | O | Threshold `1.0 ~ 1.2`, Intensity `0.2 ~ 0.4` (UI 텍스트 번짐 방지) |
| **Color Grading / LUT** | O | 씬별 3D LUT 및 Exposure 고정 |
| **SSAO / GTAO** | `<PC만 O>` | 모바일에서는 베이크 AO만 사용하고 실시간 SSAO OFF |
| **DoF / Vignette / Chromatic Aberration** | 컷신·피격 한정 | 인게임 상시 시야 방해 금지, 피격/보스 연출 등 상태 기반 트리거 |
```

---

## 2. VFX 파티클 & 전투 시인성(`Telegraph`) 규격서 템플릿

```markdown
# [프로젝트명] VFX & Particle 제작 규격서

## 1. VFX 성능 및 Overdraw 예산
- **동시 활성 파티클 수 상한:** 일반 전투 `<300개>` / 보스 광역기 `<600개>`
- **텍스처 해상도 & Flipbook:** 단일 파티클 `256×256` ~ `512×512`, `Flipbook` 시트 최대 `1024×1024`
- **Overdraw 방지 규칙:**
  - `Alpha Blended` 반투명 겹침 최소화, 사각 여백을 잘라낸 **Cutout Particle Mesh** 사용
  - 카메라 바로 앞에 거대한 반투명 연기/먼지 빌보드 스폰 금지 (GPU Fillrate 급락 방지)
- **블렌드 모드 구분:** 스파크·마법 발광 → `Additive` / 연기·먼지·독안개 → `Alpha Blended`

## 2. 전투 시인성 & `Telegraph` 색상 규약
| 유형 | 지정 색상 코드 (가독성 규약) | 필수 연출 요소 |
| :--- | :--- | :--- |
| **아군 스킬 / 안전 회복** | 청록 / 녹색 계열 | 부드러운 가장자리, 배경보다 한 톤 높게 |
| **일반 적 피격 예고 (`Telegraph`)** | 주황 / 적색 계열 | 정확한 공격 범위 장판(`Decal`/Indicator) + 선딜 타이머 채움 |
| **회피 불가 / 즉사기 경고** | 진보라 / 강렬한 흰-적 점멸 | 고대비 `Fresnel` 림 강조 + 전용 경고 사운드 |
```

---

## 3. 카메라 · 시네마틱 · 게임 필(`Juice`) 큐시트 템플릿

```markdown
# [씬/연출명] Camera & Directing 큐시트

## 1. 인게임 카메라 기준값
- **투영 방식 / FoV:** `<Perspective FoV 60° / 질주 시 68° FoV Kick>`
- **추적 감쇠 (Cinemachine):** `Dead Zone (0.1, 0.1)`, `Damping (0.3)`, `Look-Ahead` 진행 방향 `1.5m`
- **Trauma Camera Shake:** 약공격 `0.15` / 강공격 `0.40` / 폭발 `0.75` *(접근성 옵션으로 강도 0% 끄기 지원)*
- **Time Dilation:** 패링 성공 시 `0.15초` 동안 `Time.timeScale = 0.15` (UI·카메라는 `Unscaled Time`)

## 2. 컷신 / 타임라인 시퀀스 테이블 (`Pre-vis` 기준)
| 컷 번호 | 시간(초) | 카메라 무빙 (`Pan/Dolly/Orbit`) | 화면 구도 / `Letterbox` | 캐릭터 모션 · VFX · 오디오 큐 |
| :---: | :---: | :--- | :--- | :--- |
| **Cut #01** | `0.0 ~ 2.5s` | `Dolly-in` + 약한 `Tilt-up` | `Letterbox` ON, `Rule of Thirds` 좌측 보스 | 보스 등장 `Stinger`, 붉은 안개 포그 ON |
| **Cut #02** | `2.5 ~ 4.2s` | `Dutch Angle` 클로즈업 → `Orbit` | 얕은 `DoF`, 보스 눈 `Emissive` 점등 | 포효 `VO` + BGM `Vertical Layer` 전투 전환 |
```

---

## 4. 사운드 · 오디오 믹싱 & 엔진 임포트 규격서 템플릿

```markdown
# [프로젝트명] Audio Design & Mixing 규격서

## 1. 오디오 마스터 포맷 & 라우드니스(LUFS) 기준
- **포맷:** WAV 무압축 원본 납품 (`48kHz / 24-bit` 작업 → 배포 시 `48kHz / 16-bit`)
- **채널 규칙:**
  - **3D 공간 사운드 (`SFX`, `Foley`, 인게임 `VO`):** **반드시 `Mono` 납품** (`Force To Mono` 확인)
  - **2D 사운드 (`BGM`, `UI`, 넓은 `Ambience`):** `Stereo`
- **라우드니스 & 헤드룸:** 마스터 평균 `-18 ~ -14 LUFS` (PC/모바일 기준) 또는 `-24 LUFS` (콘솔 표준), 마스터 버스 Peak `≤ -1.0 dBFS` (`Limiter` 적용으로 `Clipping` 원천 차단)

## 2. Audio Bus 계층 & Ducking · Snapshot 규칙
- **Mixer Bus 구조:** `Master` → `BGM` / `Ambience` / `SFX` / `UI` / `VO`
- **Sidechain Ducking:** `VO`(대사) 또는 `Boss_Warning` 재생 시 `BGM` 버스를 `-4 ~ -6 dB` 감쇠
- **Snapshot 프리셋:** `Default` / `Paused` (`BGM -6dB`, `SFX LPF 1200Hz`) / `Underwater` (`LPF 600Hz` + `Reverb` 증가)

## 3. 엔진 임포트 · 최적화 · Voice Limit 규격
| 카테고리 | `Load Type` | 압축 코덱 | `Variation` 최소 수 | `Voice Limit` & 동시 재생 규칙 |
| :--- | :--- | :--- | :---: | :--- |
| **발소리 / 타격 (`Foley/SFX`)** | `Decompress On Load` | `ADPCM` | **4~6개** (피치 `±5%`) | 동일 사운드 Cooldown `50ms`, 전체 동시 보이스 최대 `32개` (`Stealing` 적용) |
| **중간 길이 대사 (`VO/Bark`)** | `Compressed In Memory` | `Vorbis` (Q 70%) | 상황별 2~3개 | `Virtual Voice` 관리, 대사 겹침 방지 큐잉 |
| **배경 음악 / 환경음 (`BGM/Amb`)** | `Streaming` | `Vorbis / Opus` | Loop / `Stems` 분리 | 동시 스트리밍 최대 `2~3채널` 이내 유지 |

- **3D 공간 감쇠 (`Attenuation`):** `Min Distance 2m ~ Max Distance 25m` (Logarithmic Rolloff), 벽 차폐 시 `Occlusion/Obstruction` LPF 적용
```

---

## 🔗 관련 문서

* [← 03. 아트 바이블 · 3D/2D 에셋 · 애니메이션 규격서 템플릿](./03_Art_Asset_And_Animation_Spec_Template.md)
* [05. 기술 설계(TDD) · 렌더링 예산 · 네트워크 규격서 템플릿 →](./05_Technical_Architecture_And_Network_Spec_Template.md)
* [04. 성능 예산 · 최적화 · QA 검증 방법론](../01_Methodologies/04_Performance_Budget_And_QA_Verification.md)
