[← 이전: 01. Unity · VS Code · Antigravity 연동](./01_Unity_VSCode_Antigravity_Setup.md) | [목록으로](../README.md) | [상황별 치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) | [다음: 03. 마일스톤 & Game Craft →](./03_Milestone_Flow_And_Game_Craft.md)

---

# 02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅

> **목적:** 개발 환경 연동이 끝난 직후, 사람과 Antigravity의 역할 경계를 정하고, 새 프로젝트를 목적에 맞는 전략으로 착수하며, 첫 코드 작성 전에 **프롬프트 규칙과 장기 메모리 문서(`GEMINI.md` · `ROADMAP` · `ARCHITECTURE` · `HANDOFF`)**를 세팅하는 흐름을 정리합니다.

---

## 1. 협업 역할 분담: Human Director vs AI Engineer

Antigravity에게 모든 결정을 백지 위임하기보다, **가치 판단과 최종 게이트는 사람이, 구조화·반복 구현·정량 검증은 에이전트가 담당**해야 시행착오가 급감합니다.

| 영역 | 사람 (Game Director) 담당 | Antigravity (AI Implementer & Verifier) 담당 |
| :--- | :--- | :--- |
| **기획 · 재미 판단** | • `Core Pillars` 3~4개 확정 및 피벗/폐기 결정<br>• 실제 Playtest에서 조작감("손맛"), 템포, 시각 매력 최종 평가 | • `/grill-me`로 모호한 예외 조건(Soft Lock 등) 역인터뷰<br>• `Core Loop` 최소 동작 프로토타입 빠르게 생성 |
| **환경 · 라이선스 게이트** | • Unity 계정 로그인·라이선스·에디터 약관(`Terms`) 동의<br>• 최종 스토어 퍼블리싱 승인 및 에디터 모달 다이얼로그 해제 | • 사전 `unity auth/license status` 확인 후 1회 질문으로 정리<br>• `Packages/manifest.json` 수동 편집 대신 `package` 명령 사용 |
| **코드 · 에셋 구현** | • 핵심 아키텍처 방향 및 커스텀 셰이더/아트 스타일 톤 승인<br>• 기존 씬 레이아웃과 외부 아트 리소스 조율 | • 디커플링된 C# 스크립트, `ScriptableObject`, UI, 테스트 작성<br>• `craft-game-floors` 기준 기본 조명/카메라/주스/오디오/HUD 구축 |
| **검증 · 유지보수** | • 실기기 체감 및 리스크(`Priority`) 트리아지 결정 | • 컴파일/콘솔 에러 0건 확인, 단위·PlayMode 테스트, `Project Auditor` 배치 수정 |

---

## 2. 신규 프로젝트 착수 3가지 전략 (`new-unity-project`)

새 유니티 프로젝트를 시작할 때는 목적에 따라 아래 3가지 착수 방식 중 하나를 선택합니다.

| 전략 | 언제 선택하나? | 동작 방식과 착수 프롬프트 예시 |
| :--- | :--- | :--- |
| **1. Paved Path (기본 권장)** | 아이디어를 빠르게 **"실제로 돌아가고 보기 좋은 게임"**으로 만들고 싶을 때 | 검증된 기본값(URP, 2D/3D, Git + `.gitignore`, `craft-game-floors`, Telemetry/최소 루프, Done Gate)을 요약한 뒤 백그라운드 에디터 생성과 병렬 구축<br>*(예: `"URP 3D 탑다운 액션 프로토타입 프로젝트 새로 만들어 줘. 데스크톱 타깃, 로컬 Git 포함, 기본 플레이어블 루프까지 구성해 줘."`)* |
| **2. Guided Mode (단계별 합의)** | 플랫폼, 수익화(IAP/광고), 멀티/라이브 구성을 **하나씩 질문받으며 결정**하고 싶을 때 | 에디터 버전·플랫폼·수익화·패키지마다 현재 결정할 질문만 던지고 답변을 받은 뒤 다음 단계로 진행<br>*(예: `"새 Unity 2D 프로젝트 만들 건데, 설정이나 패키지 선택할 때마다 나한테 질문하면서 단계별로 진행해 줘."`)* |
| **3. Bare / Minimal (`--bare`)** | 직접 만든 프레임워크([src/Unity/Framework](../../../src/Unity/Framework) 등)를 얹기 위해 **깨끗한 빈 뼈대만 필요**할 때 | 최소 패키지 + Git `.gitignore`만 세팅하고 플레이 루프·품질 층(floors)·서비스 연동을 생략 *(비용: 세이브·플레이어 ID·플레이 루프 비어 있음)*<br>*(예: `"다른 샘플 코드나 루프 없이 최소한의 빈 URP 3D 프로젝트와 .gitignore만 만들어 줘."`)* |

> **착수 시 실무 팁 2가지**
> * **병렬 대기 활용:** `projects create --install-editor`로 에디터 설치와 프로젝트 생성이 도는 몇 분 동안, 사람은 `Core Pillars` 3~4개와 아트 톤(3줄 아트 바이블)을 정리하면 대기 시간을 아낄 수 있습니다.
> * **모바일/PC 입력 사전 분기:** PC 프로토타입으로 시작하더라도 추후 iOS/Android 출시 가능성이 있다면 `"Input System의 Actions 기반으로 입력을 분리하고 직접 Keyboard.current 폴링은 쓰지 마"`라고 명시하고, 반대로 PC 전용 전략 게임이라면 `"PC 키보드/마우스 전용이라 터치 대응은 제외해"`라고 알려 주세요.

---

## 3. 프롬프트 설계 원칙: 맥락 5요소 & 기본 슬래시 선택

### 3.1 유니티 프롬프트 "맥락 5요소"

유니티는 **에디터 버전**, **렌더 파이프라인**, **입력 시스템**, **UI 프레임워크**, **기존 구조**에 따라 정답 코드가 달라집니다. 프롬프트에 아래 5요소가 빠지면 에이전트가 기본값을 추측해 기존 프로젝트와 충돌하는 코드를 만들 수 있습니다.

| 필수 맥락 요소 | 프롬프트에 적을 내용 예시 | 생략 시 생기는 흔한 문제 |
| :--- | :--- | :--- |
| **1. Unity 버전 & 차원** | `Unity 6 (6000.x)`, `2D 탑다운` 또는 `3D 3인칭` | 구버전/신버전 API 혼용, 2D에 `Rigidbody`(3D) 사용 |
| **2. 렌더 파이프라인** | `URP`, `Built-in(BiRP)`, `HDRP` | 셰이더/포스트 프로세싱/라이팅 설정 불일치 |
| **3. 입력 · UI 방식** | `New Input System (Actions 기반)`, `UI Toolkit` 또는 `uGUI + TMP` | 프로젝트 설정과 다른 입력/UI 코드 생성 |
| **4. 대상 경로 · 구조** | `Assets/Scripts/Player/` 아래, `StateMachine` / `EventChannelSO` | 엉뚱한 폴더에 파일 생성 또는 기존 프레임워크 무시 |
| **5. 작업 범위 · 완료 조건** | `"평가만 해줘"` vs `"수정 후 컴파일·콘솔 에러 0건 확인까지"` | 원치 않는 씬/에셋 수정 또는 검증 없이 종료 |

```text
[나쁜 예]
"플레이어 점프랑 대시 구현하고 UI도 좀 예쁘게 만들어줘."
→ 2D/3D, Input 방식, URP/UI 프레임워크, 기존 컨트롤러 유무를 알 수 없어
  전체 프로젝트 탐색 + 추측 구현 + 재수정 왕복이 발생함.

[좋은 예]
"Unity 6 URP 2D 플랫포머 프로젝트야.
입력은 기존 InputActions 에셋(Player 맵)의 Jump/Dash 액션을 사용하고,
Assets/Scripts/Player/PlayerMovement.cs만 수정해서 코요테 타임(0.12s)과 대시 쿨타임을 추가해 줘.
관련 없는 씬이나 에셋은 건드리지 말고, 수정 후 컴파일과 콘솔 에러 여부까지 확인해 줘."
```

### 3.2 작업 성격별 기본 슬래시 명령어 선택

| 슬래시 명령어 | 유니티 개발에서 쓰기 좋은 상황 | 함께 적을 핵심 조건 |
| :--- | :--- | :--- |
| **`/plan`** | 전투·인벤토리·세이브 등 여러 스크립트/씬이 얽힌 큰 기능 착수 전 | 수정할 파일 목록, 아키텍처 패턴, 테스트 전략 먼저 합의 |
| **`/grill-me`** | "멀티플레이 권한 구조를 어떻게 잡을까?", "SO vs DI" 등 설계 결정 전 | 한 번에 하나씩 질문 + 추천안·트레이드오프 제시 요청 |
| **`/boost`** | 원인 불명 프레임 드롭, 비동기 경합, 대규모 구조 리팩토링 | 동작 불변 조건 + 전후 검증 테스트 필수 |
| **`/teamwork` · `/swarm`** | 로직·UI·테스트·리소스 정리를 다중 역할로 병렬 분할할 때 | 워커별 소유 폴더 분리 + `.unity`/`.prefab` 동시 수정 금지 |
| **`/goal`** | 테스트 통과·모듈 정비를 끝까지 자율 완주시키고 싶을 때 | 명확한 종료 조건(컴파일·테스트·콘솔 에러 0건) |
| **`/compact`** | 한 기능 디버깅으로 대화가 길어져 컨텍스트가 무거워졌을 때 | 유지할 확정 사실·수정 파일 + 이어서 할 다음 작업 명시 |
| **`/learn`** | "싱글톤 대신 ServiceLocator만 써" 같은 팀 규칙을 영구 고정할 때 | 프로젝트 Rule 또는 Skill 적용 범위 명시 |

> 상황별 복사용 프롬프트와 12종 전체 슬래시 템플릿은 [01. 상황별 치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md) 및 [02. 기본 슬래시 명령어 템플릿](../02_Templates/02_Core_Slash_Command_Templates.md)을 참고하세요.

---

## 4. 프로젝트 메모리 4계층 세팅 (`GEMINI.md` · `ROADMAP` · `ARCHITECTURE` · `HANDOFF`)

매 대화마다 프로젝트 전체를 다시 읽게 만들면 토큰과 정확도가 무너집니다. 이를 막기 위해 **항상 자동 로드되는 규칙**과 **필요할 때 `@` 멘션으로 읽히는 문서**를 4계층으로 분리합니다.

### 4.1 `GEMINI.md` 규칙 예산과 4계층 구조
Antigravity는 현재 작업 디렉터리부터 `.git` 루트까지 상위 경로를 탐색해 `GEMINI.md`(또는 `AGENTS.md`)를 매 턴 자동 로드(`always_on`)합니다. 단, **단일 파일 상한 `24,000 bytes` (`24 KB`)**, **전체 상시 규칙 합산 `20,000 tokens`** 예산이 있으므로 모든 일정·로그를 `GEMINI.md`에 넣지 말고 아래처럼 분리해야 합니다.

```text
<UnityProjectRoot>/
├── GEMINI.md                 ← [매 턴 자동 로드] Unity 버전·RP·입력/UI·금지 수칙만 슬림 유지
└── docs/
    ├── ROADMAP.md            ← [작업 착수 시 @멘션] 마일스톤 · In/Out Scope · Done Gate
    ├── ARCHITECTURE.md       ← [기능 설계 시 @멘션] UPM 패키지 · 폴더/의존 구조 · 구현 현황
    ├── HANDOFF.md            ← [새 대화 시 @멘션] 직전 세션 결론 · 수정 파일 · 실패 시도 · 다음 작업
    ├── DECISIONS.md          ← [(선택) 리팩토링 시 @] 확정된 설계 결정 이유(ADR)
    └── PROGRESS_LOG.md       ← [(선택) 이력 보관용] 완료된 세션 요약 날짜별 아카이브
```

| 파일명 | 로드 방식 | 담아야 할 핵심 내용 | 넣지 말아야 할 것 |
| :--- | :---: | :--- | :--- |
| **`GEMINI.md`** | 자동 로드 | Unity 버전, 2D/3D, RP, Input/UI 기준, 패턴 제약, 안전 수칙 | 진행 중 스프린트 체크리스트, 버그 수정 로그, 긴 기획서 |
| **`ROADMAP.md`** | `@docs/ROADMAP.md` | 마일스톤 개요·`Done Gate`, 현재 `In/Out Scope`, 의존 주의사항 | 세부 C# 클래스 구조, 디버깅 로그 |
| **`ARCHITECTURE.md`** | `@docs/ARCHITECTURE.md` | UPM 패키지, 폴더·의존 방향(`UI → Events ← Gameplay`), 구현 현황, 제약 | 매 세션 바뀌는 단기 To-Do |
| **`HANDOFF.md`** | `@docs/HANDOFF.md` | 갱신 시각, **확정 사실**, 수정 파일, **폐기 접근(`Do Not Repeat`)**, 다음 첫 작업 | 전체 로드맵, 불변 규칙 |

### 4.2 세션 운영 기본 흐름 4단계

```text
[1. 초기 1회 세팅] GEMINI.md + docs/ROADMAP.md + docs/ARCHITECTURE.md 작성
        │
        ▼
[2. 기능 착수]    /plan @docs/ROADMAP.md @docs/ARCHITECTURE.md 로 계획 합의 후 구현
        │
        ▼
[3. 중간/종료]    대화 길어지면 /compact 또는 종료 전 HANDOFF.md(+ROADMAP 체크) 갱신
        │
        ▼
[4. 새 대화 재개] 새 창에서 @docs/HANDOFF.md @docs/ARCHITECTURE.md 로 즉시 이어받기
```

* 기능 단위(예: 전투 완료 → UI/오디오 착수)가 바뀔 때는 같은 대화를 끌기보다 `HANDOFF.md`를 갱신하고 **새 대화 창을 여는 편**이 토큰 절약과 추론 정확도 양쪽에서 유리합니다.
* 각 문서의 복사용 양식과 `/unity-handoff` 커스텀 슬래시 템플릿은 [04. 커스텀 슬래시 & `GEMINI.md` 템플릿](../02_Templates/04_Custom_Slash_Skill_Authoring_Templates.md)과 [05. 마일스톤 · 핸드오프 템플릿](../02_Templates/05_Project_Context_Milestone_Handoff_Templates.md)에서 바로 복사할 수 있습니다.
* 메모리 관리에서 흔히 겪는 실수 예방 수칙은 [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)에 정리되어 있습니다.

---

## 🔗 다음 단계

* [← 01. Unity · VS Code · Antigravity 연동 가이드](./01_Unity_VSCode_Antigravity_Setup.md)
* [03. 마일스톤별 개발 흐름 & 게임 완성도(Craft Floors) →](./03_Milestone_Flow_And_Game_Craft.md)
* [02. AI 토큰 절약 실전 전략](../../AI-notes/02_Token_Optimization_Strategies.md)
