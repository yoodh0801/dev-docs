[← 이전: 02. 구축·아키텍처 프롬프트](./02_Project_Setup_And_Architecture_Prompts.md) | [Unity Prompt Notes 목록](../README.md) | [다음: 04. 상황별 치트시트 →](./04_Prompt_CheatSheet_By_Situation.md)

---

# 03. 디버깅 · 게임 완성도 보강 · 최적화 · 확장 프롬프트

> **학습 목표:** 물리/충돌·렌더링·컴파일 오류를 정확히 진단하게 하는 디버깅 프롬프트, 게임의 완성도(룩·게임 필·사운드·UI)를 끌어올리는 폴리싱 프롬프트, 그리고 Project Auditor·빌드 최적화·라이브/멀티플레이어 확장 프롬프트를 익힌다.

---

## 1. 디버깅 & 트러블슈팅 프롬프트

버그 수정 요청에서 가장 흔한 실수는 **"증상만 던지고 우회 해결을 허용하는 것"**입니다. 원인 추적 범위와 금지 사항을 같이 적어 주면 훨씬 정확한 진단을 받습니다.

### 1.1 3D 물리/충돌·트리거·레이캐스트 버그 (`fix-3d-physics-collisions`)

```text
[3D 충돌 미작동 진단 프롬프트]
"Enemy의 OnTriggerEnter가 Player를 감지하지 못해.
추측으로 꼼수(거리 비교 Update 등)를 쓰지 말고 아래 항목을 순서대로 점검해 원인을 찾아줘:
1. 양쪽 Collider / IsTrigger / Rigidbody(Kinematic 포함) 조합
2. Physics Layer Collision Matrix 설정
3. 이동 방식(Transform.position 직접 이동 vs Rigidbody.MovePosition) 및 Collision Detection 모드
원인을 먼저 보고하고, 승인하면 최소 범위로 수정해 줘."
```

### 1.2 2D 픽셀 아트 흐림·지터 현상 (`configure-2d-pixel-perfect`)

```text
[2D Pixel Perfect 진단 프롬프트]
"URP 2D 픽셀 아트 게임인데 카메라가 움직일 때 타일 경계에 실선이 보이고 스프라이트가 흐릿해.
PixelPerfectCamera 설정, PPU(Pixels Per Unit), 텍스처 Filter Mode/Compression,
Cinemachine Pixel Perfect 확장을 점검해서 원인과 수정안을 알려 줘."
```

### 1.3 Safe Mode 및 컴파일 오류 복구

```text
[Safe Mode 탈출 프롬프트]
"방금 수정 후 Unity가 Safe Mode로 들어가서 Pipeline 연결이 안 돼.
unity status로 safeMode.compileErrors를 먼저 확인하고,
내가 작성한 코드 오류인지 네가 방금 수정한 오류인지 구분해서 컴파일 오류부터 복구해 줘."
```

---

## 2. 게임 완성도 보강 · 폴리싱 프롬프트 (`craft-game-floors`)

프로토타입이 기능은 도는데 **"프로그래머 아트처럼 밋밋하고, 타격감/사운드가 없고, 타이틀 화면이나 승패 루프가 빠진 상태"**라면, Antigravity의 게임 완성도 보강 흐름(`craft-game-floors`)을 활용해 **먼저 평가(점수화)를 받고 원하는 영역만 골라 적용**할 수 있습니다.

### Step 1: 수정 없이 현재 상태 진단·점수 요청하기 (`"score it"`)

```text
[평가 전용 프롬프트 — 파일 수정 안 함]
"현재 프로젝트 파일을 수정하지 말고, 내 게임의 완성도를
비주얼(아트 방향·라이팅·카메라), 코어 루프(목표·승패·재시작), 게임 필/VFX, 사운드, UI 셸 기준으로
평가(score it)하고 가장 시급한 개선 우선순위 TOP 5만 정리해 줘."
```

### Step 2: 원하는 폴리싱 영역만 선택해 적용 요청하기

```text
[선택적 폴리싱 프롬프트]
"먼저 git 커밋으로 롤백 지점을 확인한 뒤,
기존 캐릭터 컨트롤러와 팔레트는 유지하면서 다음 3가지만 보강해 줘:
1. URP 씬 라이팅과 볼륨 포스트 프로세싱(과하지 않은 Bloom + Tonemapping)
2. 타격 시 히트스톱, 카메라 셰이크, 피격 플래시·파티클(게임 필/VFX)
3. Audio Mixer에 BGM/SFX 그룹을 분리해 노출 파라미터(MusicVol, SFXVol)와 옵션 슬라이더 연동"
```

### 영역별 세부 비주얼·오디오 프롬프트

| 분야 | 실전 프롬프트 예시 | 활용되는 특화 흐름 |
| :--- | :--- | :--- |
| **씬 라이팅** | `"현재 URP 씬이 너무 평면적으로 보여. 주 광원·환경광·림 라이팅·포그 구성을 조정하고 라이트맵 베이크 여부까지 검토해 줘."` | `light-scene` |
| **URP 포스트 프로세싱** | `"URP Volume의 Bloom과 Depth of Field가 게임 뷰에서 전혀 안 먹혀. Camera의 Post Processing 체크와 URP Asset 설정을 점검해 줘."` | `urp-postprocessing` |
| **BiRP → URP 전환** | `"Built-in 렌더 파이프라인 프로젝트를 URP로 마이그레이션하고, 분홍색으로 깨진 머티리얼과 커스텀 셰이더 변환 목록을 정리해 줘."` | `migrate-birp-to-urp` |
| **오디오 믹서 정리** | `"씬과 프리팹의 모든 AudioSource를 탐색해서 재생하는 사운드 성격(BGM/SFX/UI/Voice)에 맞게 기존 Audio Mixer 그룹으로 라우팅해 줘."` | `route-audio-to-mixer-groups` |

---

## 3. 성능 · 메모리 · 빌드 최적화 & 프로젝트 감사 프롬프트

프로젝트가 커진 뒤 한꺼번에 "최적화해 줘"라고 하면 위험합니다. **측정/감사 → 작은 배치 단위 수정 → 검증**으로 쪼개 요청하세요.

### 3.1 Project Auditor 감사 및 배치 수정 (`project-auditor-fixes`)

```text
[감사 기반 리팩토링 프롬프트]
"Project Auditor 스캔을 실행해서 Code / Assets / Settings 이슈를 심각도 순으로 요약해 줘.
바로 다 고치지 말고, 가장 영향이 큰 상위 5건만 1차 배치로 수정하고
수정 전후 이슈 변화와 테스트 결과를 보고해 줘."
```

### 3.2 리소스 · 웹 · URP Render Graph 특화 최적화 프롬프트

| 대상 | 실전 프롬프트 예시 | 핵심 포인트 |
| :--- | :--- | :--- |
| **오디오 메모리/CPU** | `"Assets/Audio 아래 클립들의 길이를 점검해서 BGM은 Streaming(Vorbis), 짧은 SFX는 DecompressOnLoad/CompressedInMemory로 정리하고 3D 사운드는 Force To Mono로 최적화해 줘."` | `optimize-audio` |
| **TextMeshPro 폰트** | `"한글 포함 CJK 폰트 때문에 빌드 용량과 메모리가 너무 커. TMP 폰트 에셋 아틀라스 크기, Dynamic/Static 설정, Fallback 폰트 구성을 점검·최적화해 줘."` | `optimize-text-mesh-pro` |
| **Sprite Atlas** | `"UI와 인게임 스프라이트 드로우 콜을 줄이기 위해 Master/Variant SpriteAtlas 구성과 프리빌드 패킹 설정을 점검해 줘."` | `manage-sprite-atlas` |
| **WebGL / WebGPU 빌드** | `"WebGL 빌드 용량이 너무 크고 초기 로딩과 브라우저 프레임 드롭이 심해. 압축(Brotli/Gzip), 코드 스트리핑, 텍스처/오디오 임포트, 셰이더 배리언트 기준으로 최적화해 줘."` | `optimize-web` |
| **URP Render Graph 리뷰** | `"Unity 6 URP ScriptableRendererFeature를 Render Graph API로 작성했는데 리소스 연결, 머티리얼 바인딩, 패스 구조에 문제나 비효율이 없는지 리뷰해 줘."` | `validate-urp-render-graph-renderer-feature` |

---

## 4. 멀티플레이어 · 라이브 서비스 · 수익화 · 현지화 확장 프롬프트

| 확장 영역 | 실전 프롬프트 예시 |
| :--- | :--- |
| **온라인 멀티플레이어** (`build-multiplayer-game`) | `"2~4인 협동 게임을 Netcode for GameObjects + Relay/Lobby로 구성하려 해. 호스트/조인 흐름과 플레이어 위치·체력 동기화에서 데싱크가 안 나게 구조를 잡고 구현해 줘."` |
| **라이브 백엔드** (`build-live-game`) | `"Unity Gaming Services로 익명 로그인, Cloud Save(플레이어 진행도), Cloud Code(서버 검증 보상 지급), Remote Config, 리더보드 연동 구조를 잡아 줘."` |
| **음성/텍스트 채팅** (`setup-vivox-voice-chat`) | `"멀티플레이어 로비와 팀 채널, 거리 기반 근접 음성(Positional Voice) 및 음소거 기능을 Unity Vivox로 추가해 줘."` |
| **게임 텔레메트리** (`instrument-game-telemetry`) | `"스테이지 클리어율, 이탈 지점, 재화 수급 밸런스를 파악할 수 있게 Insights Events 텔레메트리 이벤트를 설계하고 게임 핵심 지점에 심어 줘."` |
| **다국어 로컬라이제이션** (`localize-unity-project`) | `"Unity Localization 패키지를 세팅하고 한국어·영어·일본어 Locale, String Table, CJK 폰트 폴백까지 연결해 줘."` |
| **인앱 결제 / 광고** | `"Unity IAP로 소비성 젬 상품과 월정액 구독 + 영수증 검증 구조를 구현해 줘."` / `"LevelPlay 미디에이션으로 보상형 광고(리바이브)와 전면 광고 배치 지점을 설계하고 연동해 줘."` |
| **클라우드 빌드** (`manage-cloud-build`) | `"Unity Build Automation에서 Windows/Android 빌드 타깃을 구성하고 최근 클라우드 빌드 실패 로그 원인을 분석해 줘."` |

---

## 💡 핵심 요약 (Key Takeaways)

1. 디버깅 요청 시 **"꼼수/추측 우회 금지 + 점검할 체크리스트 + 원인 보고 후 승인 시 수정"**을 명시하면 엉뚱한 코드 변경을 막을 수 있다.
2. 게임 완성도 개선은 먼저 **`"수정하지 말고 점수/우선순위만 평가(score it)"`**를 요청하고, 그다음 원하는 항목만 골라 적용하는 2단계가 가장 안전하다.
3. 감사(`Project Auditor`)나 대규모 최적화는 **배치 단위(상위 N건씩)**로 끊어 요청해야 리뷰와 롤백이 쉽다.

---

## 📝 오늘의 메모 / 트러블슈팅

* WebGL 빌드나 모바일(Android/iOS) 대응 시 Input System이 켜져 있지 않거나 `Legacy Input`만 쓰는 프로젝트라면, 먼저 현재 `Packages/manifest.json`과 `ProjectSettings` 상태를 확인한 뒤 작업 범위를 정하도록 요청하세요.

---

## 🔗 참고 자료

- [02. 프로젝트 초기 구축 · 아키텍처 · 에디터 제어 프롬프트](./02_Project_Setup_And_Architecture_Prompts.md)
- [04. 상황별 복사용 프롬프트 치트시트 →](./04_Prompt_CheatSheet_By_Situation.md)
