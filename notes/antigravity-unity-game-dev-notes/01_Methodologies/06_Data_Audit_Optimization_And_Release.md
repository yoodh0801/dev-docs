[← 이전: 05. 구현 · 자율 검증 · 디버깅](./05_Autonomous_Dev_And_Debugging_Loop.md) | [목록으로](../README.md) | [07. 주의점 · 트러블슈팅](./07_Cautions_And_Troubleshooting_Playbook.md) | [다음: 07. 주의점 & 트러블슈팅 총정리 →](./07_Cautions_And_Troubleshooting_Playbook.md)

---

# 06. 데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포

> **목적:** Alpha 후반부터 **Beta(`Feature Lock`) → 정적 감사 → 성능 최적화 → QA 검증 → `Gold Master` 빌드 및 스토어/라이브 배포**까지 상용 출시 파이프라인을 Antigravity와 함께 안정적으로 마무리하는 절차를 정리합니다.

---

## 1. 데이터 주도 설계 & 밸런스 검증 자동화

### 1.1 Master vs Dynamic 경계와 EditMode 스키마 검증기
기획자와 프로그래머가 번번이 충돌하지 않으려면 수치를 코드에서 분리한 뒤 **에디터/CI 테스트가 데이터 오류를 자동으로 잡도록** 만들어야 합니다.
* **구조 분리:** `Master Data`(무기·몬스터·드랍·상점 테이블 SO/JSON, 정수 `ID` + `IsDeprecated` 플래그)와 `Dynamic Data`(인벤토리·재화·진행도 세이브)를 명확히 구분합니다.
* **자동 `EditMode` Validator 테스트:** Antigravity에게 빌드 전 아래 4가지를 검사하는 `EditMode` 단위 테스트를 작성시킵니다.
  * 존재하지 않는 `ItemID` / `DropTableID`를 가리키는 외래키(FK) 누락
  * 음수 가격 / 음수 쿨타임 / `0`으로 나누는 수식 파라미터
  * 가중치 확률 테이블 합계가 `0`이거나 `null` 엔트리 포함
  * `Min > Max` 역전 또는 설정된 `Soft Cap` > `Hard Cap` 역전

### 1.2 수치 커브 · 확률 보정 · 몬테카를로 시뮬레이션
* **점근 수확 체감(`DR`) & 상한:** 방어력·치명타 저항·쿨타임 감소 같은 2차 스탯은 `DR = Stat / (Stat + K)` 공식과 `Hard Cap`을 적용합니다.
* **확률 모델과 경제 감시:** 일반 드랍(`Pure RNG`), 연속 불운 완화(`PRD`), 과금/강화 천장(`Pity`), 유입(`Faucet`)과 영구 소멸(`Sink`, 거래소 Tax 포함) 균형을 맞춥니다.
* **시뮬레이션 선행 접근:** `ScriptableObject` 밸런스 값을 감으로 고치기 전에 Antigravity에게 **10만 회 이상 몬테카를로 시뮬레이션 `EditMode` 테스트(또는 경량 C# 콘솔 시뮬레이터)**를 작성하게 해 평균, 중앙값, 상·하위 1% 편차와 인플레이션 추이를 검증한 뒤 테이블에 반영합니다.

---

## 2. Beta `Feature Lock` & `Project Auditor` 정적 감사 (`project-auditor-fixes`)

Beta 진입 시점에는 **`GEMINI.md` 최상단에 `[FEATURE LOCK] 신규 시스템 추가 금지`**를 명시해 스코프를 잠그고, 대형 기능 개발(`/teamwork`) 대신 버그 트리아지와 정적 감사로 전환합니다.

`project-auditor-fixes` 방법론에서는 전체를 한꺼번에 고치지 않고 **안전하고 리뷰 가능한 소규모 배치(Batch)**를 핵심으로 합니다.

```text
[1. 베이스라인 확인] 깨끗한 Git 커밋 + 기존 테스트/플레이 씬 통과 상태 확보
        ▼
[2. 정적 스캔 실행] unity command diagnostics run_audit → diagnostics audit_status ("completed")
        │              (모듈형 에디터라면 com.unity.project-auditor-rules 패키지 확인)
        ▼
[3. CSV 분류 분석] Category, Severity, Areas, Description, RelativePath, Line, Recommendation 확인
        ▼
[4. 소규모 배치 수정] Code → Asset 설정 → ProjectSetting 순으로 5~10건 단위 배치 수정
        │
        └──▶ 각 배치마다 script recompile + 베이스라인 테스트 재실행 → 회귀 0건 확인 후 커밋
```

**감사 기반 배치 리팩토링 프롬프트 예시:**

```text
"Project Auditor 스캔을 실행해서 Code / Assets / Settings 이슈를 심각도 순으로 요약해 줘.
바로 다 고치지 말고, 가장 영향이 큰 상위 5건만 1차 배치로 수정하고
수정 전후 이슈 변화와 테스트 결과를 보고해 줘."
```

* *(주의: `Code Stripping`이나 미사용 패키지 제거 같은 `ProjectSetting` 영역 수정은 런타임 리플렉션 크래시를 유발할 수 있으므로 반드시 별도 배치로 분리하고 PlayMode/빌드 검증을 거칩니다.)*

---

## 3. 실기기 기준 성능 프로파일링 & 영역별 최적화

### 3.1 "에디터 뷰포트 FPS ≠ 타깃 기기 성능"
Unity 에디터는 에디터 UI 오버헤드, `JIT` 실행, 비압축 에셋 때문에 실제 빌드와 프레임 특성이 완전히 다릅니다. 따라서 **성능 합격 판정은 반드시 타깃 플랫폼의 `IL2CPP Development/Release` 실기기 빌드**에서 수행하며, 빈 씬이 아니라 **최악 전투 시나리오(Worst-Case: 보스 + 다수 적 + 다중 VFX + UI 동시 활성화)**를 기준으로 측정합니다.

> **WebGL / 모바일 대응 선행 체크:** WebGL이나 Android/iOS 최적화·빌드 대응 시 `Input System`이 꺼져 있거나 `Legacy Input`만 쓰는 프로젝트일 수 있으므로, 먼저 `Packages/manifest.json`과 `ProjectSettings` 상태를 확인한 뒤 작업 범위를 정하도록 요청하세요.

### 3.2 영역별 최적화 기준 & 특화 프롬프트 예시

| 최적화 영역 | 핵심 공학 기준 & 연계 스킬 | 복붙해 쓰는 실전 지시문 예시 |
| :--- | :--- | :--- |
| **CPU & 메모리(GC)** | 인게임 고빈도 루프 **`GC Alloc: 0 Bytes/Frame`** 목표 (`Object Pooling`, `NonAlloc`, `Dirty Flag`, 공간 분할, 물리 레이어 매트릭스 축소) · `unity-pipeline` | `"고빈도 전투/스폰 루프에서 GC Alloc 0 Bytes/Frame을 목표로 풀링 및 NonAlloc 전환 대상과 EditMode 메모리 할당 테스트를 추가해 줘."` |
| **URP Render Graph** | Unity 6 URP Render Graph 자원 바인딩 및 패스 수명 점검 · `validate-urp-render-graph-renderer-feature` | `"Unity 6 URP ScriptableRendererFeature를 Render Graph API로 작성했는데 리소스 연결, 머티리얼 바인딩, 패스 구조에 문제나 비효율이 없는지 리뷰해 줘."` |
| **오디오(Audio)** | 3D 사운드 **Mono 강제**, `Voice Limit`, BGM `Streaming` vs 짧은 SFX `Decompress On Load` · `route-audio-to-mixer-groups` · `optimize-audio` | `"Assets/Audio 아래 클립들의 길이를 점검해서 BGM은 Streaming(Vorbis), 짧은 SFX는 DecompressOnLoad/CompressedInMemory로 정리하고 3D 사운드는 Force To Mono로 최적화해 줘."` |
| **UI & 폰트(TMP)** | 동적 SDF 아틀라스 팽창 억제, CJK 문자 폴백 체인 분리, 불필요한 `Raycast Target` 제거 · `optimize-text-mesh-pro` · `create-ui` | `"한글 포함 CJK 폰트 때문에 빌드 용량과 메모리가 너무 커. TMP 폰트 에셋 아틀라스 크기, Dynamic/Static 설정, Fallback 폰트 구성을 점검·최적화해 줘."` |
| **Sprite Atlas** | Master/Variant 아틀라스 분리 및 프리빌드 패킹으로 드로우 콜 절감 · `manage-sprite-atlas` | `"UI와 인게임 스프라이트 드로우 콜을 줄이기 위해 Master/Variant SpriteAtlas 구성과 프리빌드 패킹 설정을 점검해 줘."` |
| **웹(WebGL / WebGPU)** | 초기 다운로드 크기(Brotli/Gzip), Wasm 메모리 상한, `Shader Variant Stripping`, 브라우저 스터터 억제 · `optimize-web` | `"WebGL 빌드 용량이 너무 크고 초기 로딩과 브라우저 프레임 드롭이 심해. 압축(Brotli/Gzip), 코드 스트리핑, 텍스처/오디오 임포트, 셰이더 배리언트 기준으로 최적화해 줘."` |

---

## 4. QA 검증 피라미드 · 빌드 파이프라인 · 배포 게이트 (`Gold Master` & `LiveOps`)

### 4.1 단계별 QA 실행 및 결함 트리아지
* **Commit/PR 시:** 자동 `EditMode / PlayMode` 단위·통합 테스트 (`unity command test run`)
* **데일리 / 기능 통합 후:** **Smoke Test** (부팅 → 타이틀 → 핵심 스테이지 → 전투 → 저장/종료 15분 관문) + 수정 직후 **Sanity & Regression**
* **Release Candidate(Beta 후반):** 장시간 반복 씬 전환/전투로 `Memory Leak`, `OOM`, `ANR`을 검출하는 **Soak Test**
* **트리아지 규율:** **심각도(`Severity`)**는 객관 영향도로 **QA가 판정**하고, **수정 우선순위(`Priority`)**는 일정·사업 판단으로 **PM/리드가 결정**합니다.

### 4.2 빌드 · 인증 · 배포 최종 게이트 (Release Gate)

```text
[1. IL2CPP / Stripping] ─▶ [2. L10n · A11y] ─▶ [3. 플랫폼 TRC/XR] ─▶ [4. 빌드 & 심볼 보관] ─▶ [5. LiveOps 안전망]
```

1. **IL2CPP (AOT) & Code Stripping 검증:** Mono 에디터에서는 통과하던 JSON 역직렬화/리플렉션 코드가 `IL2CPP` 빌드에서 스트리핑으로 누락되어 크래시가 나지 않도록 `[Preserve]`와 `link.xml`을 검증합니다.
2. **현지화(`I18n/L10n`) & 접근성(`A11y`):**
   * `localize-unity-project`로 String/Asset Table을 구축하고, 가장 긴 언어(150% 길이 여유)·CJK 폰트·`Safe Area`(노치/펀치홀) UI 잘림(`Truncation`)이 없는지 확인합니다.
   * 색맹 보정/모양 전조, 자막, 키 리매핑, 화면 흔들림 끄기 옵션을 반영합니다.
3. **플랫폼 인증 규정 (`TRC / XR / Lotcheck / App Review`):** 컨트롤러 분리, 네트워크 단절, 저장 중 종료 금지 안내, 세이브 파일 손상 시 안전 복구 플로우를 빠짐없이 통과시킵니다.
4. **빌드 실행 · 아티팩트 검증 · 심볼 아카이빙:**
   * 로컬 빌드 또는 Unity Build Automation(`/manage-cloud-build`)으로 플랫폼별 타깃(Windows/Android/iOS/WebGL)을 빌드하고, 웹 타깃은 `/browser`로 실행해 콘솔/Wasm 오류와 캔버스 렌더링을 점검합니다.
   * 출시하는 모든 바이너리는 운영 중 크래시 콜스택 역추적을 위해 **디버그 심볼(`.pdb` / `dSYM`)을 반드시 버전 태그와 함께 아카이빙**합니다.
5. **배포 후 라이브 안전장치 (`LiveOps`):** `instrument-game-telemetry`와 `build-live-game`을 연동해 핵심 경제·밸런스 지표를 계측하고, 라이브 이상 징후 시 클라이언트 재심사 없이 `Remote Config` 조정 및 문제 기능 즉시 차단(`Kill Switch`)이 가능하게 배포합니다.

---

## 🔗 다음 단계 & 참고 문서

* [← 05. 구현 · 자율 검증 · 실시간 디버깅 루프](./05_Autonomous_Dev_And_Debugging_Loop.md)
* [07. 주의점 & 트러블슈팅 총정리 →](./07_Cautions_And_Troubleshooting_Playbook.md)
* [03. 데이터 주도 · 경제 · 라이브옵스 방법론](../../game-development-methodology-notes/01_Methodologies/03_Data_Driven_And_Balance_Methodology.md)
* [04. 성능 예산 · 최적화 · QA 검증 방법론](../../game-development-methodology-notes/01_Methodologies/04_Performance_Budget_And_QA_Verification.md)
* [QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트](../../game-development-methodology-notes/02_Spec_Templates/06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)
