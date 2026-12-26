[← 목록으로](./README.md) | [프롬프트 원칙 참고](../unity-prompt-notes/00_Guides/01_Prompt_Principles_And_Antigravity_Workflow.md) | [다음: 02. 마일스톤별 개발 접근법 →](./02_Milestone_Workflow_With_Antigravity.md)

---

# 01. Antigravity × Unity 협업 모델과 안전 원칙

> **학습 목표:** 일반 코드 저장소와 다른 Unity 프로젝트 특유의 위험 요소를 이해하고, 사람(디렉터)과 Antigravity(구현·검증 에이전트)의 역할 경계, 프로젝트 착수 모드, 안전 제어 수칙 및 세션 간 컨텍스트 유지 체계를 설계한다.

---

## 1. 왜 Unity는 일반 앱과 다른 AI 협업 접근이 필요한가?

일반 백엔드/웹 프로젝트는 소스 코드 텍스트만으로 대부분이 결정되지만, Unity 프로젝트는 **텍스트 코드(`*.cs`)와 바이너리/YAML 에셋(`.unity`, `.prefab`, `.asset`, `.meta`)이 강하게 결합**되어 있습니다. 일반 코딩 습관 그대로 AI에게 맡기면 다음과 같은 사고가 반복됩니다.

| Unity 특유 위험 요소 | 무작정 요청했을 때 발생하는 문제 | 방법론적 해결 접근 |
| :--- | :--- | :--- |
| **GUID / YAML 직렬화 구조** | 에이전트가 `.unity` 씬이나 `.prefab` YAML을 텍스트로 직접 고치다 참조(`m_Script`, `guid`)가 끊어짐 (`Missing Script`) | 실행 중인 에디터가 있으면 **반드시 `unity command`(CLI) / Editor API로 수정**하고 YAML 수동 편집 금지 |
| **`.meta` 파일 정합성** | 파일만 생성/삭제/이동해 고아 `.meta`가 생기거나 인스펙터 연결이 증발 | 파일 구조 변경 시 Unity 에디터/AssetDatabase 갱신 또는 `.meta` 동반 처리 원칙 고정 |
| **Safe Mode 진입** | C# 컴파일 에러가 난 상태에서 에디터가 `Safe Mode`에 빠지면 `com.unity.pipeline` 패키지가 로드되지 않아 CLI 제어가 끊김 | `unity status`로 `Safe Mode` 여부를 먼저 확인해 **컴파일 오류부터 복구**한 뒤 파이프라인 작업 재개 |
| **Domain Reload / Play Mode 지연** | 사소한 수치 수정마다 전체 재컴파일(15~20초)과 수동 Play Mode 테스트를 반복해 개발 리듬과 토큰이 소모 | `script run`(Assets 외부), `[MethodReload]`, `script eval`, 필터링된 `EditMode/PlayMode` 테스트로 루프 단축 |
| **컨텍스트 누적 비용** | 에디터 버전, URP 설정, 폴더 구조, 이전 대화 로그를 매번 탐색하느라 입력 토큰과 시간이 폭증 | `GEMINI.md` + `ROADMAP.md` + `ARCHITECTURE.md` + `HANDOFF.md` 계층 분리 및 `/compact` |

---

## 2. 역할 분담 모델: Human Director vs AI Engineer

Antigravity에게 모든 결정을 백지 위임하기보다, **가치 판단과 최종 게이트는 사람이, 구조화·반복 구현·정량 검증은 에이전트가 담당**하도록 경계를 긋는 것이 가장 높은 완성도를 만듭니다.

| 영역 | 사람 (Game Director) 담당 | Antigravity (AI Implementer & Verifier) 담당 |
| :--- | :--- | :--- |
| **기획 · 재미 판단** | • `Core Pillars` 3~4개 확정 및 피벗/폐기 결정<br>• 실제 Playtest에서 조작감("손맛"), 템포, 시각 매력 최종 평가 | • `/grill-me`로 모호한 예외 조건(Soft Lock 등) 역인터뷰<br>• `Core Loop` 최소 동작 프로토타입 빠르게 생성 |
| **환경 · 라이선스 게이트** | • Unity 계정 로그인·라이선스(Personal/Pro)·에디터 약관(`Terms`) 동의<br>• 최종 스토어 퍼블리싱 승인 및 에디터 모달 다이얼로그 해제 | • 사전 `unity auth/license status` 확인 후 1회 질문으로 정리<br>• 패키지 선택(`Packages/manifest.json` 수동 편집 대신 `package` 명령 사용) |
| **코드 · 에셋 구현** | • 핵심 아키텍처 방향 및 커스텀 셰이더/아트 스타일 톤 승인<br>• 기존 씬 레이아웃과 외부 아트 리소스 조율 | • 디커플링된 C# 스크립트, `ScriptableObject`, UI, 테스트 작성<br>• `craft-game-floors` 기준 기본 조명/카메라/주스/오디오/HUD 구축 |
| **검증 · 유지보수** | • 실기기 체감 및 리스크(`Priority`) 트리아지 결정 | • 컴파일/콘솔 에러 0건 확인, 단위·PlayMode 테스트, `Project Auditor` 배치 수정 |

---

## 3. 신규 프로젝트 착수 3가지 전략 (`new-unity-project` 연동)

새 유니티 프로젝트를 시작할 때는 목적에 따라 아래 3가지 접근 방식 중 하나를 명확히 선택하고 시작합니다.

| 전략 | 언제 선택하나? | 동작 방식과 장단점 |
| :--- | :--- | :--- |
| **1. Paved Path (기본 권장)** | 아이디어를 빠르게 **"실제로 돌아가고 보기 좋은 게임"**으로 만들고 싶을 때 | 미리 검증된 기본값(URP, 2D/3D 템플릿, 로컬 Git + Unity `.gitignore`, `craft-game-floors`, Telemetry/최소 플레이 루프, Done Gate)을 선언(`Paved assumptions`)한 뒤 백그라운드 에디터 생성과 병렬로 진행. 사람은 동의/수정만 지시하면 됨. |
| **2. Guided Mode (단계별 합의)** | 플랫폼, 수익화(IAP/광고), 멀티/라이브 서비스 구성을 **하나씩 질문받으며 결정**하고 싶을 때 | 각 단계마다 현재 결정할 질문만 던지고 사용자 답변을 기다린 뒤 다음 단계로 진행. 팀 프로젝트 초기 스펙을 맞춰 나갈 때 적합. |
| **3. Bare / Minimal (`--bare`)** | 기존에 직접 짠 프레임워크(`src/Unity/Framework` 등)를 얹기 위해 **깨끗한 빈 뼈대만 필요**할 때 | 지정한 최소 패키지 + Git `.gitignore`만 세팅하고 플레이 루프·품질 층(floors)·서비스 연동을 생략. *(비용: 세이브·플레이어 ID·플레이 루프가 비어 있음)* |

> **실무 팁:** `projects create --install-editor`로 누락된 에디터 설치와 프로젝트 생성은 몇 분씩 걸릴 수 있습니다. 에이전트가 생성 작업을 백그라운드로 띄운 동안 사람은 `Core Pillars`나 아트 톤(3줄 아트 바이블)을 정리하며 병렬로 준비하면 대기 시간을 없앨 수 있습니다.

---

## 4. 에이전트 & 에디터 안전 제어 6대 원칙

`unity-cli`와 `com.unity.pipeline`으로 살아 있는 에디터를 직접 다룰 때는 아래 6가지 안전 수칙을 방법론 차원에서 강제합니다.

1. **작업 전 복구 지점(Restore Point) 확보:** 규모 있는 코드 수정, `Project Auditor` 패치, 품질 폴리싱(`craft-game-floors`) 전에는 반드시 **`git status` Clean 상태 또는 커밋/체크인**을 확보해 언제든 롤백할 수 있게 둡니다.
2. **평가(Assessment)와 수정(Mutation)의 엄격한 분리:**
   * 진단만 원할 때는 *"파일을 고치지 말고 원인과 점수표(`visual-scorecard`), 수정 계획만 보고하라"*고 요청하고, 합의된 뒤에 구현을 지시합니다.
3. **`--project-path` 핀 고정과 워크트리 격리:**
   * 여러 프로젝트나 Git Worktree를 띄워 두고 작업할 때, 에이전트 명령이 다른 창 에디터를 건드리지 않도록 항상 프로젝트 루트(`--project-path <full-path>`)를 명시합니다. *(Unity 6에서는 경로 핀 없이 `--port`/`--pid`만 쓰면 프로세스 전체 스캔 지연이 발생함)*
4. **콘솔 커서(`console status`) 보존 원칙:**
   * 에이전트는 작업 시작 전에 `unity command console status`의 커서를 저장해 두고, 완료 후 `--since <saved cursor> --level error`로 **자신이 유발한 새 에러만 확인**합니다. 사용자의 기존 로그까지 지우는 `console clear`는 금지합니다.
5. **추측성 우회 금지 (Silent Workaround 금지):**
   * 명령 타임아웃, 에디터 연결 끊김, 모달 다이얼로그(`blocked_by_dialog`)가 발생하면 몰래 다른 에디터로 갈아타거나 `.unity` 파일을 손으로 편집하지 않고, 상태를 보고한 뒤 사람의 조치를 받습니다.
6. **검증 코드·임시 로그 잔존 금지:**
   * 테스트 목적으로 코드에 임시 `Debug.Log`나 강제 치트 분기를 끼워 넣는 대신, 런타임 상태 조회는 Play Mode 중 `unity command script eval`을 사용해 코드 오염을 원천 차단합니다.

---

## 5. 장기 프로젝트를 위한 컨텍스트 · 메모리 관리 체계

Unity 게임 개발은 수 주~수 개월에 걸쳐 세션이 바뀝니다. 매 대화마다 프로젝트를 처음부터 다시 읽게 만들면 토큰과 정확도가 모두 무너집니다. 이를 막기 위해 문서를 **4계층으로 분리**해 운영합니다.

```text
[상시 자동 로드]  GEMINI.md          ← Unity 버전, URP/BiRP, Input/UI, 절대 금지 규칙만 슬림하게 고정
[방향/목표 참조]  ROADMAP.md         ← 마일스톤(M1/M2/M3)별 In/Out Scope, Done Gate (작업 시 @멘션)
[구조/결정 보존]  ARCHITECTURE.md    ← 폴더·의존 방향·패키지·진행 현황 (기능 추가 시 @멘션)
                 DECISIONS.md       ← 확정된 기술 결정(ADR) — 새 세션이 구조를 임의로 뒤집지 못하게 방어
[세션 인수인계]  HANDOFF.md         ← 직전 대화 결론, 수정 파일, 미해결 이슈, 다음 첫 작업 (@멘션)
```

* 상세 복사용 양식은 [04. 마일스톤·아키텍처 현황·핸드오프 문서 템플릿](../unity-prompt-notes/01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md)을 그대로 가져다 쓸 수 있습니다.
* 하나의 기능이 끝나고 다른 시스템(예: 전투 완료 → UI/오디오)으로 넘어갈 때는 대화를 억지로 이어가기보다 `HANDOFF.md`를 갱신한 뒤 **새 대화를 여는 것**이 토큰 절약과 추론 정확도 양쪽에서 훨씬 유리합니다. *(길어진 동일 작업 내에서는 `/compact` 활용)*

---

## 💡 핵심 요약

1. Unity 에이전트 협업의 제1원칙은 **복구 지점(Git) 확보 + CLI/Pipeline 통한 안전한 에디터 조작 + `.unity`/`.prefab`/`.meta` 손상 방지**입니다.
2. **사람(재미·아트·게이트 승인)**과 **Antigravity(구조 설계·반복 구현·테스트·정적 감사)**의 책임을 분리하면 시행착오가 급감합니다.
3. 프로젝트 정보는 `GEMINI.md`(불변)와 `ROADMAP/ARCHITECTURE/HANDOFF.md`(필요 시 `@` 멘션)로 분리해 장기 개발에서도 일관성을 유지합니다.

---

## 🔗 관련 문서

* [02. 마일스톤 단계별 Antigravity 개발 접근법 →](./02_Milestone_Workflow_With_Antigravity.md)
* [02. AI 토큰 절약 실전 전략](../AI-notes/02_Token_Optimization_Strategies.md)
* [01. 게임 개발 수명주기 & 마일스톤 게이트 방법론](../game-development-methodology-notes/01_Methodologies/01_Production_Lifecycle_And_Milestones.md)
