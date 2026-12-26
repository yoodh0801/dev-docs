[← 이전: 04. 자율 수정 · 디버깅 · 실시간 검증 루프](./04_Autonomous_Dev_Debug_And_Verification_Loop.md) | [목록으로](./README.md) | [다음: 06. 프로젝트 메모리 · 핸드오프 문서 →](./06_Project_Memory_And_Session_Handoff_Docs.md)

---

# 05. 데이터 주도 밸런싱 · 정적 감사 · 성능/출시 파이프라인

> **학습 목표:** [03. 데이터 주도·밸런싱 방법론](../game-development-methodology-notes/01_Methodologies/03_Data_Driven_And_Balance_Methodology.md)과 [04. 성능 예산·QA 방법론](../game-development-methodology-notes/01_Methodologies/04_Performance_Budget_And_QA_Verification.md)을 **Antigravity 에이전트 워크플로우**(`EditMode` 검증기, `Project Auditor`, 도메인별 최적화 스킬, `IL2CPP/L10n/TRC` Release Gate)로 구현해 안정적인 상용 출시 파이프라인을 완성한다.

---

## 1. 데이터 주도 설계 & 밸런스 검증 자동화

### 1.1 Master vs Dynamic 경계와 EditMode 스키마 검증기
기획자와 프로그래머가 번번이 충돌하지 않으려면 수치를 코드에서 분리한 뒤 **에디터/CI 테스트가 데이터 오류를 자동으로 잡도록** 만들어야 합니다.
* **Antigravity에게 시킬 검증 파이프라인:**
  1. **구조 분리:** `Master Data`(무기·몬스터·드랍·상점 테이블 SO/JSON, 정수 `ID` + `IsDeprecated` 플래그)와 `Dynamic Data`(인벤토리·재화·진행도 세이브)를 명확히 구분.
  2. **자동 `EditMode` Validator 테스트 작성:** 빌드 전에 다음 4가지를 검사하는 `EditMode` 단위 테스트를 함께 생성시킵니다.
     * 존재하지 않는 `ItemID` / `DropTableID`를 가리키는 외래키(FK) 누락
     * 음수 가격 / 음수 쿨타임 / `0`으로 나누는 수식 파라미터
     * 가중치 확률 테이블 합계가 `0`이거나 `null` 엔트리 포함
     * `Min > Max` 역전 또는 설정된 `Soft Cap` > `Hard Cap` 역전

### 1.2 수치 커브 · 확률 보정 · 몬테카를로 시뮬레이션
* **점근 수확 체감(`DR`) & 상한:** 방어력·치명타 저항·쿨타임 감소 같은 2차 스탯은 `DR = Stat / (Stat + K)` 공식과 `Hard Cap`을 적용합니다.
* **확률 모델과 경제 감시:** 일반 드랍(`Pure RNG`), 연속 불운 완화(`PRD`), 과금/강화 천장(`Pity`), 그리고 유입(`Faucet`)과 영구 소멸(`Sink`, 거래소 Tax 포함) 균형을 맞춥니다.
* **시뮬레이션 선행 접근:** `ScriptableObject` 밸런스 값을 감으로 고치기 전에 Antigravity에게 **10만 회 이상 몬테카를로 시뮬레이션 `EditMode` 테스트(또는 경량 C# 콘솔 시뮬레이터)**를 작성하게 해 평균, 중앙값, 상·하위 1% 편차와 인플레이션 추이를 검증한 뒤 테이블에 반영합니다.

---

## 2. Project Auditor 기반 정적 감사 & 점진적 리팩토링 (`project-auditor-fixes`)

Beta 진입 전후나 성능 경고가 쌓였을 때, 에이전트에게 *"프로젝트 전체 문제 한 번에 다 고쳐 줘"*라고 하면 씬/설정이 망가지기 쉽습니다. `project-auditor-fixes` 방법론은 **안전하고 리뷰 가능한 소규모 배치(Batch)**를 핵심으로 합니다.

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

* **핵심 주의:** `Code Stripping` 설정이나 사용하지 않는 패키지 제거(`ProjectSetting` 영역)는 런타임 리플렉션 크래시를 유발할 수 있으므로, 반드시 별도 배치로 분리하고 수정 후 실제 PlayMode/빌드 테스트를 거칩니다.

---

## 3. 영역별 최적화 체크포인트 & 실측 규율

### 3.1 "에디터 뷰포트 FPS ≠ 타깃 기기 성능"
Unity 에디터는 에디터 UI 오버헤드, `JIT` 실행, 비압축 에셋 때문에 실제 빌드와 프레임 특성이 완전히 다릅니다. 따라서 **성능 합격 판정은 반드시 타깃 플랫폼의 `IL2CPP Development/Release` 실기기 빌드 기준**으로 수행하며, 빈 씬이 아닌 **최악 전투 시나리오(Worst-Case: 보스 + 다수 적 + 다중 VFX + UI 동시 활성화)**를 기준으로 측정합니다.

### 3.2 영역별 최적화 & 전문 스킬 결합

| 최적화 영역 | 핵심 공학 기준 | 연계 Antigravity 스킬 / 검증 포인트 |
| :--- | :--- | :--- |
| **CPU & 메모리(GC)** | 인게임 고빈도 루프 **`GC Alloc: 0 Bytes/Frame`** 목표 (`Object Pooling`, `NonAlloc`, 이벤트 구독 해제) | `unity-pipeline` (`EditMode/PlayMode` 메모리 할당 테스트), `Dirty Flag`, 공간 분할, 물리 레이어 매트릭스 축소 |
| **GPU & URP Render Graph** | 반투명 `Overdraw` / `Fillrate` 절감, `Baked Lightmap`, `ORM` 패킹, `BCn/ASTC` 압축 | `validate-urp-render-graph-renderer-feature` (Unity 6 URP Render Graph 자원 바인딩 점검), `light-scene`, `urp-postprocessing` |
| **오디오(Audio)** | 3D 사운드 **Mono 강제**, `Voice Limit` & `Stealing`, BGM `Streaming` vs 짧은 SFX `Decompress On Load` | `route-audio-to-mixer-groups` → `optimize-audio` (메모리 · Mixer CPU 비용 절감) |
| **UI & 폰트(TMP)** | 동적 SDF 아틀라스 팽창 억제, CJK 문자 폴백 체인 분리, 불필요한 `Raycast Target` 제거 | `optimize-text-mesh-pro` · `create-ui` |
| **웹(WebGL / WebGPU)** | 초기 다운로드 크기(Brotli/Gzip), Wasm 메모리 상한, `Shader Variant Stripping`, 브라우저 배터리/스터터 억제 | `optimize-web` |

---

## 4. QA 피라미드 · 라이브 안전장치 · 출시 게이트 (Release Gate)

### 4.1 단계별 QA 실행 및 결함 트리아지
* **Commit/PR 시:** 자동 `EditMode / PlayMode` 단위·통합 테스트 (`unity command test run`)
* **데일리 / 기능 통합 후:** **Smoke Test** (부팅 → 타이틀 → 핵심 스테이지 → 전투 → 저장/종료 15분 관문) + 수정 직후 **Sanity & Regression**
* **Release Candidate(Beta 후반):** 장시간 반복 씬 전환/전투로 `Memory Leak`, `OOM`, `ANR`을 검출하는 **Soak Test**
* **트리아지 규율:** **심각도(`Severity`)**는 객관 영향도로 **QA가 판정**하고, **수정 우선순위(`Priority`)**는 일정·사업 판단으로 **PM/리드가 결정**합니다. 모든 빌드는 크래시 콜스택 역추적을 위해 심볼 파일(`.pdb` / `dSYM`)을 함께 아카이빙합니다.

### 4.2 출시 게이트 (`Gold Master`) & 라이브 운영(`LiveOps`) 안전장치

1. **IL2CPP (AOT) & Code Stripping 점검:** Mono 에디터에서는 통과하던 JSON 역직렬화/리플렉션 코드가 `IL2CPP` 빌드에서 스트리핑으로 날아가 크래시가 나지 않도록 `[Preserve]`와 `link.xml`을 검증합니다.
2. **현지화(`I18n/L10n`) & 접근성(`A11y`):**
   * `localize-unity-project`로 String/Asset Table을 구축하고, 가장 긴 언어(150% 길이 여유)·CJK 폰트·`Safe Area`(노치/펀치홀) 레이아웃 깨짐이 없는지 확인합니다.
   * 색맹 보정/모양 전조, 자막, 키 리매핑, 화면 흔들림 끄기 옵션을 반영합니다.
3. **플랫폼 인증 규정 (`TRC / XR / Lotcheck / App Review`):** 컨트롤러 분리, 네트워크 단절, 저장 중 종료 금지 안내, 세이브 파일 손상 시 안전 복구 플로우를 빠짐없이 통과시킵니다.
4. **원격 제어 & 킬 스위치 (`LiveOps`):** `instrument-game-telemetry`와 `build-live-game`을 연동해 핵심 경제·밸런스 지표를 계측하고, 라이브 이상 징후 시 클라이언트 재심사 없이 `Remote Config` 조정 및 문제 기능 즉시 차단(`Kill Switch`)이 가능하게 설계합니다.

---

## 💡 핵심 요약

1. 수치 데이터는 `Master/Dynamic` 분리 후 **Antigravity가 작성한 `EditMode` 스키마 검증기와 몬테카를로 시뮬레이션**으로 코드·데이터 단계에서 먼저 검증합니다.
2. **`Project Auditor`**는 한 번에 전부 고치지 말고 **베이스라인 테스트 확보 → 소규모 배치 수정 → 회귀 재확인** 순서로 운용합니다.
3. 최종 출시 전에는 **최악 시나리오 실기기 프로파일링(`IL2CPP`) · `Soak Test` · `L10n/A11y/TRC` 게이트 · `.pdb/dSYM` 아카이빙**까지 통과한 뒤 배포하세요.

---

## 🔗 관련 문서

* [← 04. 자율 수정 · 디버깅 · 실시간 검증 루프](./04_Autonomous_Dev_Debug_And_Verification_Loop.md)
* [06. 프로젝트 메모리와 세션 핸드오프 문서 운용법 →](./06_Project_Memory_And_Session_Handoff_Docs.md)
* [03. 데이터 주도 · 경제 · 라이브옵스 방법론](../game-development-methodology-notes/01_Methodologies/03_Data_Driven_And_Balance_Methodology.md)
* [04. 성능 예산 · 최적화 · QA 검증 방법론](../game-development-methodology-notes/01_Methodologies/04_Performance_Budget_And_QA_Verification.md)
* [QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트](../game-development-methodology-notes/02_Spec_Templates/06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)
