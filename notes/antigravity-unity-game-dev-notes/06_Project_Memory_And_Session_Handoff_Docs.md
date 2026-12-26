[← 이전: 05. 데이터 · 감사 · 성능/출시 파이프라인](./05_Data_Balance_Audit_And_Release_Workflow.md) | [목록으로](./README.md) | [03. GEMINI.md 템플릿](../unity-prompt-notes/01_Templetes/03_Custom_Slash_Skill_Authoring_Templates.md) | [04. 마일스톤 · 핸드오프 템플릿](../unity-prompt-notes/01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md)

---

# 06. 프로젝트 메모리와 세션 핸드오프 문서 운용법 (`GEMINI.md` · `ROADMAP` · `ARCHITECTURE` · `HANDOFF`)

> **학습 목표:** Antigravity와 장기 Unity 프로젝트를 진행할 때, **매 턴 자동 로드되는 불변 규칙(`GEMINI.md`)**과 **필요할 때만 `@` 멘션으로 읽히는 설계·진행·인계 문서(`ROADMAP.md`, `ARCHITECTURE.md`, `HANDOFF.md`)**를 분리해 토큰 낭비를 막고 여러 세션에 걸쳐 맥락을 일관되게 유지하는 방법을 익힌다.

---

## 1. 왜 문서를 4개로 나누어 관리해야 하는가?

### 1.1 `GEMINI.md`의 동작 원리와 규칙 예산 한계
Antigravity의 규칙 시스템은 현재 작업 디렉터리부터 저장소 루트(`.git` 기준)까지 상위 경로를 탐색하며 `GEMINI.md`(또는 `AGENTS.md`)를 찾아 **매 대화 턴마다 자동으로 컨텍스트에 주입(`always_on`)**합니다. *(동일 경로 규칙은 중복 제거되어 턴당 한 번만 로드)*

이 편리한 자동 로드 메커니즘에는 명확한 용량 한계가 있습니다.
* **단일 규칙 파일 상한:** 파일당 **`24,000 bytes` (`24 KB`)** (`@[label](path)` 포함 확장 후 기준) 초과 시 줄 단위로 잘림
* **전체 상시 규칙 예산:** Always-on 및 전역 규칙 합산 **`20,000 tokens`** 상한 — 예산을 넘기면 전체 본문 인라인 대신 파일 경로 포인터로 강등되어 에이전트가 필요 시 따로 읽어야 함

### 1.2 역할 분리의 핵심 이점
따라서 모든 스펙·할 일·과거 대화 기록을 `GEMINI.md` 하나에 몰아넣으면 **① 매 턴 불필요한 토큰이 누적되고 ② 규칙 예산 한도를 잠식하며 ③ 수시로 바뀌는 일정과 불변 규칙이 뒤섞이는 문제**가 생깁니다. 이를 막기 위해 아래처럼 **항상 읽히는 규칙**과 **`@멘션` 온디맨드 문서**를 분리합니다.

```text
<UnityProjectRoot>/
├── GEMINI.md                 ← [매 턴 자동 로드] Unity 환경·코딩 규율·안전 수칙만 슬림 유지
└── docs/
    ├── ROADMAP.md            ← [작업 착수 시 @멘션] 마일스톤 · In/Out Scope · Done Gate
    ├── ARCHITECTURE.md       ← [기능 설계 시 @멘션] 패키지 · 폴더/의존 구조 · 시스템 구현 현황
    ├── HANDOFF.md            ← [새 대화 시 @멘션] 직전 세션 결론 · 수정 파일 · 실패 시도 · 다음 작업
    ├── DECISIONS.md          ← [(선택) 리팩토링 시 @] 핵심 설계 결정 이유(ADR — 임의 변경 방지)
    └── PROGRESS_LOG.md       ← [(선택) 이력 보관용] 완료된 세션 요약 날짜별 누적 아카이브
```

---

## 2. 각 문서의 역할과 작성 원칙

| 파일명 | 로드 방식 | 담아야 할 핵심 내용 | 넣지 말아야 할 것 (분리 기준) |
| :--- | :---: | :--- | :--- |
| **`GEMINI.md`** | **자동 로드** (`always_on`) | • Unity 버전, 2D/3D, 렌더 파이프라인(`URP`/`BiRP`/`HDRP`)<br>• 입력(`Input System`), UI(`UI Toolkit`/`uGUI`) 기준<br>• 패턴 제약(`EventChannelSO`, 싱글톤 남용 금지 등)<br>• 안전 수칙(`.unity`/`.meta` 수동 편집 금지, 임시 `Debug.Log` 제거) | 현재 진행 중인 스프린트 체크리스트, 버그 수정 로그, 긴 기획서 |
| **`ROADMAP.md`** | `@docs/ROADMAP.md` | • 전체 마일스톤(`M1`, `M2`, `M3`) 개요와 완료 기준(`Done Gate`)<br>• 현재 마일스톤 **포함 범위(`In Scope`)** 체크리스트<br>• **제외 범위(`Out of Scope`)** 및 의존성 주의사항 | 세부 C# 클래스 구조, 직전 세션 에러 디버깅 기록 |
| **`ARCHITECTURE.md`** | `@docs/ARCHITECTURE.md` | • 설치된 UPM 패키지 현황(`inputsystem`, `pipeline` 등)<br>• `Assets/` 폴더 구조와 계층 간 의존 방향(`UI → Events ← Gameplay`)<br>• 시스템별 구현 상태(`완료` / `진행 중` / `미착수`)<br>• 씬 수동 바인딩이나 임시 에셋 같은 알려진 제약 | 매 세션 바뀌는 단기 To-Do 목록 |
| **`HANDOFF.md`** | `@docs/HANDOFF.md` | • 직전 대화 갱신 시각, 기준 브랜치/커밋 상태<br>• **확정된 사실(Verified Facts)** · 원인 · 수정 파일 · 테스트 상태<br>• **시도했으나 폐기한 접근(Do Not Repeat)**<br>• 미완료 작업 및 다음 대화 시작용 1줄 프롬프트 | 전체 마일스톤 로드맵이나 프로젝트 불변 규칙 |

> **팁:** 복사용 원본 양식은 [03. GEMINI.md 템플릿](../unity-prompt-notes/01_Templetes/03_Custom_Slash_Skill_Authoring_Templates.md#L183-L214) 및 [04. 마일스톤 · 아키텍처 · 핸드오프 템플릿](../unity-prompt-notes/01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md)에서 바로 복사할 수 있습니다.

---

## 3. 실전 사용 워크플로우 (프로젝트 전체 흐름)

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

### 단계 ① 초기 1회 세팅
1. Unity 프로젝트 루트(`<UnityProjectRoot>/GEMINI.md`)에 환경과 안전 규칙만 담은 규칙 파일을 둡니다. *(한 파일당 `24 KB` 이내로 간결하게 작성)*
2. `docs/` 폴더 아래에 `ROADMAP.md`와 `ARCHITECTURE.md`를 만들어 현재 마일스톤 범위와 폴더/의존 구조를 적어 둡니다.

### 단계 ② 기능 개발 및 아키텍처 설계 착수
`GEMINI.md`는 자동으로 읽히므로 매번 언급하지 않고, 작업 목표와 구조가 필요할 때만 `@` 멘션을 붙입니다.

```text
/plan
@docs/ROADMAP.md @docs/ARCHITECTURE.md 를 읽고
현재 활성 마일스톤(M1)의 미완료 항목 중 다음 작업 1개의 구현 계획을 세워 줘.
Out of Scope 항목은 건드리지 말고 Done Gate 기준으로 검증 계획까지 포함해 줘.
```

### 단계 ③ 대화가 길어졌을 때 & 세션 마무리
한 대화 안에서 파일 읽기와 에러 로그가 20~30턴 이상 누적되면 응답 속도와 토큰 효율이 떨어집니다.
* **같은 대화를 계속 이어갈 때:** 중간 결론을 파일로 정리한 뒤 **`/compact`**로 이전 탐색·에러 로그만 압축합니다.
* **주제가 바뀌거나 대화를 끝낼 때:** 세션을 닫기 전 에이전트에게 `HANDOFF.md`를 최신 상태로 덮어쓰게 지시한 뒤 **새 대화를 여는 것**이 가장 깔끔합니다.

```text
지금까지 대화에서 확정된 원인, 수정한 파일, 테스트 검증 결과, 실패해서 버린 접근, 남은 작업을 정리해서
`docs/HANDOFF.md`를 최신 상태로 덮어써 줘.
완료된 항목이 있다면 `docs/ROADMAP.md`의 체크박스(`- [x]`)도 반영하고,
마지막으로 `git status`에 누락된 `.meta`나 임시 `Debug.Log`가 없는지 확인해 줘.
```

*(매번 길게 적기 번거롭다면 `.agents/skills/unity-handoff/SKILL.md`로 등록해 `/unity-handoff` 한 줄로 자동화할 수 있습니다.)*

### 단계 ④ 완전히 새 대화 창에서 이어받기
새로운 대화에서는 거대한 프로젝트 탐색 없이 직전 인계 문서와 현재 구조 문서 2개만 넘깁니다.

```text
@docs/HANDOFF.md @docs/ARCHITECTURE.md
위 두 문서를 먼저 읽고 직전 작업 맥락을 파악해 줘.
아직 코드를 바로 고치지 말고 1) 이어받을 핵심 요약 2) 바로 실행할 첫 작업 계획을 5줄 이내로 먼저 확인받은 뒤 진행하자.
```

---

## 4. 자주 겪는 실수와 예방 수칙

| 흔한 실수 | 발생하는 문제 | 올바른 해결 방법 |
| :--- | :--- | :--- |
| **`GEMINI.md`에 마일스톤·작업 로그까지 모두 작성** | 매 턴 불필요한 토큰이 재전송되고 `24 KB` / `20,000 tokens` 예산 초과 위험 증가 | 불변 환경·금지 수칙만 `GEMINI.md`에 남기고 할 일/현황은 `ROADMAP`/`ARCHITECTURE`로 분리 |
| **"실패했던 시도" 없이 완료 내용만 요약** | 새 대화의 에이전트가 직전에 버린 잘못된 우회법(예: `Update` 거리 폴링)을 다시 시도 | `HANDOFF.md`의 **`Do Not Repeat` 항목**에 폐기한 접근과 이유를 1줄씩 명시 |
| **수십 턴 된 대화 창에서 계속 다른 기능 착수** | 앞선 기능의 탐색 파일·에러 로그가 매 턴 재전송되어 한도 소모 가속 | 기능 단위 완료 시 `HANDOFF.md` 갱신 후 **새 대화 창**으로 전환 ([AI 토큰 절약 전략](../AI-notes/02_Token_Optimization_Strategies.md)) |
| **구조 변경 후 `ARCHITECTURE.md` 미갱신** | 다음 세션이 옛날 폴더 경로/패턴으로 잘못된 코드를 작성 | 마일스톤 또는 주요 모듈 추가·변경 직후 `ARCHITECTURE.md` 구현 현황 표 함께 업데이트 |

---

## 💡 핵심 요약

1. **`GEMINI.md`**에는 *"절대 바꾸지 않을 환경·아키텍처·안전 규칙"*만 짧게 고정해 매 턴 자동 적용되게 합니다.
2. **지금 할 일(`@ROADMAP.md`)**, **코드 구조(`@ARCHITECTURE.md`)**, **어제 작업한 맥락(`@HANDOFF.md`)**은 필요할 때만 `@` 멘션으로 호출해 컨텍스트를 가볍게 유지합니다.
3. 작업이 길어지면 **`HANDOFF.md` 갱신 → 새 대화 전환(또는 `/compact`)** 루틴을 밟아야 장기 프로젝트에서도 일관성과 토큰 효율을 동시에 지킬 수 있습니다.

---

## 🔗 관련 문서

* [← 05. 데이터 주도 밸런싱 · 정적 감사 · 성능/출시 파이프라인](./05_Data_Balance_Audit_And_Release_Workflow.md)
* [01. Antigravity × Unity 협업 모델과 안전 원칙](./01_Antigravity_Unity_Collaboration_Model.md)
* [03. 커스텀 슬래시 & `GEMINI.md` 템플릿](../unity-prompt-notes/01_Templetes/03_Custom_Slash_Skill_Authoring_Templates.md)
* [04. 마일스톤 · 아키텍처 현황 · 핸드오프 복사용 템플릿](../unity-prompt-notes/01_Templetes/04_Project_Context_Milestone_Handoff_Templates.md)
* [02. AI 토큰 절약 실전 전략](../AI-notes/02_Token_Optimization_Strategies.md)
