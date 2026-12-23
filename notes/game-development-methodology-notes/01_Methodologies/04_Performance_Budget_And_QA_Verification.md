[← 이전: 03. 데이터 주도 & 밸런싱](./03_Data_Driven_And_Balance_Methodology.md) | [방법론 & 규격 목록](../README.md) | [2부: 규격 템플릿 목록 →](../02_Spec_Templates/01_Game_Design_And_Level_Spec_Template.md)

---

# 04. 성능 예산 · 최적화 · QA 검증 방법론

> **목적:** "나중에 최적화하자"는 함정을 피하기 위해 개발 초기부터 플랫폼별 **성능 예산(Performance Budget)**을 수립·감시하고, **체계적 QA 테스트 피라미드와 출시 게이트**로 안정적인 빌드를 완성하는 방법론을 정리합니다.

---

## 1. 성능 예산 (Performance Budget) 수립 방법론

최적화는 출시 직전에 몰아서 하는 작업이 아니라, **기획·아트·사운드·프로그래밍에 할당된 예산을 초과하지 않게 관리하는 예산 관리 공정**입니다.

### 1.1 예산 책정의 4단계
1. **최저 사양(Min Spec) & 목표 FPS 확정:** 타깃 기기(예: 중급 스마트폰 / Steam 저사양 / 콘솔 60fps)에서 목표 `Frame Time`(`60fps = 16.67ms`, `30fps = 33.33ms`)과 최대 RAM/VRAM 상한을 정합니다.
2. **직군별 예산 배분:**
   * **프로그래밍:** 프레임당 `GC Alloc` 상한(실전에서는 인게임 루프 **0 Bytes** 목표), `Physics FixedUpdate` 예산, 최대 동시 AI 수.
   * **아트/VFX:** 화면 내 동시 `Tris` 상한, `Draw Call / SetPass Call` 상한, `Texel Density`, `Overdraw` 겹침 한도, `LOD` 전환 거리.
   * **사운드:** 최대 동시 실제 보이스 수(`Voice Limit`, 예: 32~48), `Audio` 메모리 상한, `Streaming` 동시 스트림 개수.
3. **최악 시나리오(Worst-Case) 기준 측정:** 빈 텅 빈 씬이 아니라 **"보스 1 + 잡몹 20 + 스킬 VFX 5개 동시 폭발 + 데미지 UI 다수"** 상태에서 예산을 넘지 않는지 확인합니다.
4. **자동 경고 가드레일:** 에셋 임포트 시 텍스처가 최대 해상도를 넘거나 `Mipmap`/`Compress`/`Mono(3D)` 설정이 어긋나면 에디터 임포트 검사가 경고를 띄우도록 자동화합니다.

---

## 2. 병목 진단 및 프로파일링 루틴

```text
[1. 목표 Frame Time 초과 감지]
        │
        ├──▶ [CPU Bound] : Main Thread / Render Thread 시간 초과
        │      • 스크립트 Update 연산 과다 → Job System/SIMD, Dirty Flag, 공간 분할
        │      • GC Spike (Stop-the-World) → Zero-Allocation, Object Pooling
        │      • 과도한 Draw Call/SetPass → SRP Batcher, GPU Instancing, Static Batching, Culling
        │      • 물리 연산 과다 → Broad/Narrow 레이어 매트릭스 축소, Sleep Threshold, Fixed Timestep 조정
        │
        └──▶ [GPU Bound] : GPU 프레임 시간 초과 (Frame Debugger / RenderDoc 확인)
               • Fillrate / Overdraw 병목 → 반투명 VFX Cutout, UI 겹침 제거, 해상도 스케일링
               • 셰이더/라이팅 과다 → Baked Lightmap/Probes 전환, Shadow Cascade/해상도 축소, Forward+ 검토
               • VRAM 부족 / 스터터 → Mipmap Streaming, ORM 채널 패킹, BCn/ASTC 압축, Shader Variant Stripping
```

* **측정은 반드시 실기기 릴리즈(또는 IL2CPP Development) 빌드로:** Unity 에디터 뷰포트는 에디터 오버헤드와 JIT 특성 때문에 실제 프레임과 전혀 다릅니다. 프로파일링과 `Frame Pacing(Hitch/Stutter)` 평가는 타깃 기기 빌드에서 수행해야 정확합니다.

---

## 3. QA 테스트 피라미드 & 결함 트리아지 (Triage)

### 3.1 계층별 테스트 전략

| 계층 | 실행 주기 | 목적 및 검증 내용 |
| :--- | :--- | :--- |
| **자동 단위/통합 테스트** (`EditMode / PlayMode`) | 커밋/PR 시마다 (CI) | 전투 공식, 인벤토리 트랜잭션, 상태 머신, 스키마 무결성 등 회귀 버그(`Regression`) 조기 차단 |
| **스모크 테스트 (`Smoke Test`)** | 매일 데일리 빌드 생성 시 | 부팅 → 로그인 → 핵심 스테이지 진입 → 전투/저장 등 치명적 차단(`Blocker`) 유무 15분 컷 점검 |
| **새니티 테스트 (`Sanity Test`)** | 버그 수정 / Hotfix 직후 | 수정된 버그가 실제로 고쳐졌고 바로 인접한 기능이 깨지지 않았는지 집중 확인 |
| **기능 / 회귀 QA** | 스프린트·마일스톤 종료 전 | 기획 Spec 기반 정상·예외 경로, `Soft Lock`, `Edge Case`, 네트워크 끊김/재접속 검증 |
| **소크 / 스트레스 테스트 (`Soak Test`)** | 베타·릴리즈 후보(RC) 단계 | 자동 플레이/반복 씬 전환을 **수 시간~24시간** 구동해 `Memory Leak`, `OOM`, `ANR`, 핸들 고갈 검출 |

### 3.2 버그 분류와 트리아지 회의
* **심각도(`Severity`)는 QA가, 우선순위(`Priority`)는 PM/리드가 결정**해 혼선을 없앱니다.
* 재현 빈도가 낮은 간헐적 버그(`Intermittent`)일수록 QA는 **기기 사양, OS 버전, 로그, 크래시 덤프, 영상**을 함께 첨부하고, 개발팀은 배포 바이너리와 정확히 매칭되는 심볼(`.pdb`/`dSYM`)로 콜스택을 복원해 추적합니다.

---

## 4. 출시 게이트 (Release Gate) & 글로벌 대응 체크리스트

1. **빌드 백엔드 & 보안 검증:** `IL2CPP (AOT)` 빌드로 전환한 뒤 **Managed Code Stripping** 때문에 리플렉션·직렬화 클래스가 날아가 발생한 런타임 크래시가 없는지 전수 확인합니다.
2. **현지화(`I18n/L10n`) 레이아웃 검증:** 가장 긴 언어(독일어/러시아어/포르투갈어)와 **CJK**(한국어·중국어·일본어) 폰트, 필요 시 **RTL** 환경에서 `Text Truncation`이나 줄바꿈 깨짐이 없는지 점검합니다.
3. **플랫폼 인증 규정 (`TRC / XR / Lotcheck / App Review`):**
   * 컨트롤러 분리·네트워크 단절 시 멈추지 않고 안내 팝업 표시
   * 저장 아이콘 표시 중 종료 금지 안내 및 세이브 파일 손상 시 안전 복구
   * 모바일 계정 삭제·개인정보 동의·권한 요청 및 `Safe Area`(노치/펀치홀) UI 회피
4. **접근성(`A11y`) & 등급 심의:** 색맹 보정·자막·키 리매핑·화면 흔들림 끄기 옵션과 연령 등급(`GRAC`, `ESRB`, `PEGI`, `CERO`) 요구사항 준수 여부를 최종 확인합니다.

---

## 🔗 관련 문서

* [← 03. 데이터 주도 설계 · 경제 밸런싱 · 라이브옵스 방법론](./03_Data_Driven_And_Balance_Methodology.md)
* [기술 설계(TDD) · 렌더링 예산 · 네트워크 규격서 템플릿](../02_Spec_Templates/05_Technical_Architecture_And_Network_Spec_Template.md)
* [QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트](../02_Spec_Templates/06_QA_TestPlan_VCS_And_Release_Checklist_Template.md)
* [용어 백과: 07. 최적화·네트워크](../../game-development-terminology-notes/07_Client_Rendering_Optimization_And_Network.md) · [08. 프로덕션·QA·출시](../../game-development-terminology-notes/08_Production_QA_Platform_And_Release.md)
