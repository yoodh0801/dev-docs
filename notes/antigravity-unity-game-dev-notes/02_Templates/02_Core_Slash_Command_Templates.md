[← 이전: 01. 상황별 치트시트](./01_Prompt_CheatSheet_By_Situation.md) | [목록으로](../README.md) | [다음: 03. Unity 스킬 슬래시 템플릿 →](./03_Unity_Skill_Slash_Templates.md)

---

# 02. Antigravity 기본 슬래시 명령어 유니티 템플릿

> **사용 목적:** Antigravity의 내장 슬래시 명령어(`/plan`, `/grill-me`, `/boost`, `/teamwork`, `/swarm`, `/goal`, `/compact`, `/learn`, `/schedule`, `/automation`, `/browser`, `/plugin`)를 유니티 개발 상황에 맞게 바로 복사해 쓸 수 있는 전용 프롬프트 템플릿을 제공한다.

---

## 1. 슬래시 명령어 빠른 선택표

| 분류 | 슬래시 명령어 | 유니티 작업에서 쓰는 상황 | 함께 적으면 좋은 핵심 조건 |
| :--- | :--- | :--- | :--- |
| **설계 · 명세** | `/plan` | 전투·인벤토리·세이브 등 다수 스크립트/씬이 얽힌 기능 착수 전 | 수정할 파일 목록, 아키텍처 패턴, 테스트 전략 먼저 합의 |
| **설계 · 명세** | `/grill-me` | 설계 방향이나 기획 스펙이 모호해 질문으로 좁히고 싶을 때 | 한 번에 하나씩 질문 + 추천안 제시 요청 |
| **설계 · 명세** | `/plan /grill-me` | 요구사항 인터뷰를 거쳐 곧바로 구현 계획서까지 확정하고 싶을 때 | 최종 산출물(클래스 구조·수정 파일·완료 기준) 명시 |
| **심층 · 협업** | `/boost` | 원인 불명의 프레임 드롭, 코루틴/비동기 경합, 대규모 구조 리팩토링 | 동작 불변 조건 + 전후 검증 테스트 필수 |
| **심층 · 협업** | `/teamwork` | 클라이언트 로직·UI·테스트·리소스 정리를 다중 역할로 크게 분담할 때 | 역할 경계 및 씬/프리팹 동시 수정 금지 규칙 |
| **심층 · 협업** | `/swarm` | 독립 모듈/버그 목록을 병렬 워커 + 검증자로 동시에 처리할 때 | 워커별 소유 폴더/파일 분리 + `verifier` 검증 지정 |
| **자율 완주** | `/goal` | 테스트 통과·모듈 정비·오류 해결을 멈추지 않고 끝까지 완주시키고 싶을 때 | 명확한 종료 게이트(컴파일·테스트·에러 0건) |
| **컨텍스트** | `/compact` | 긴 디버깅 대화로 토큰이 무거워졌을 때 핵심만 압축 | 유지할 결정사항 + 이어서 할 다음 작업 명시 |
| **규칙 고정** | `/learn` | 반복 교정한 프로젝트 코딩 규칙/금지사항을 영구화하고 싶을 때 | 적용 범위(프로젝트 Rule 또는 Skill) 명시 |
| **예약 · 도구** | `/schedule` / `/automation` | 일정 시간 후 빌드/테스트 확인 또는 주기적 백그라운드 점검 예약 | 실행 주기, 점검 대상, 보고 조건 명시 |
| **예약 · 도구** | `/browser` / `/plugin` | WebGL 빌드 브라우저 확인, UGS 대시보드 확인, 플러그인 탐색/관리 | 확인할 URL/포트 또는 필요한 연동 기능 |

> **공통 치환 가이드:** 아래 템플릿의 `<...>` 부분은 실제 프로젝트 환경에 맞게 바꿔 붙여넣으세요. 프로젝트 루트에 `GEMINI.md`로 공통 환경(Unity 버전, 2D/3D, RP, Input/UI)을 고정해 두면 매번 반복 작성할 필요가 줄어듭니다.

---

## 2. 설계 · 스펙 확정 템플릿

### 2.1 `/plan` — 기능 구현 계획 합의용

```text
/plan
[환경] Unity <버전(예: 6000.3)> / <2D|3D> / <URP|BiRP|HDRP> / <New Input System|Legacy> / <UI Toolkit|uGUI+TMP>
[목표] <구현할 시스템 또는 기능 설명>
[사전 분석]
- 먼저 <Assets/Scripts/...> 폴더의 기존 네이밍과 패턴(예: EventChannelSO, IStateMachine, ServiceLocator)을 읽어 줘.
- 아직 파일을 수정하거나 새 스크립트를 생성하지 마.
[계획서 포함 항목]
1. 추가/수정할 클래스 및 ScriptableObject 구조
2. 변경 대상 파일 경로와 각 파일의 역할
3. 기존 씬(`.unity`)/프리팹(`.prefab`) 영향 범위 및 수동 연결 필요 여부
4. 구현 후 검증 방법 (EditMode/PlayMode 테스트 또는 `unity-pipeline` 확인 절차)
```

### 2.2 `/grill-me` — 모호한 기획·아키텍처 역인터뷰용

```text
/grill-me
[환경] Unity <버전> / <2D|3D> / <목표 플랫폼(예: PC + 추후 모바일 확장)>
[고민 주제] <예: 인벤토리·장비 시스템을 ScriptableObject 데이터 기반으로 갈지, JSON + DI 컨테이너 기반으로 갈지 정하고 싶어>
[진행 규칙]
- 성급하게 코드를 작성하지 말고, 내가 결정해야 할 기획·기술 트레이드오프를 한 번에 하나씩 질문해 줘.
- 각 질문마다 우리 프로젝트 규모에 맞는 추천 선택지와 장단점을 함께 제시해 줘.
- 모든 핵심 결정이 끝나면 최종 합의 사양만 요약해 줘.
```

### 2.3 `/plan /grill-me` — 인터뷰 후 즉시 구현 계획 확정

```text
/plan /grill-me
[환경] Unity <버전> / <2D|3D> / <URP|BiRP> / <Input/UI 방식>
[목표] <예: 2~4인 협동 로비·매치메이킹과 플레이어 상태 동기화 구조 설계 및 1차 스켈레톤 구현 계획>
[요청]
- 불명확한 권한 모델(Host/Server Authority), 씬 전환 방식, 예외 처리는 먼저 나에게 인터뷰 질문으로 확정해 줘.
- 질문이 모두 마무리되면 바로 실행 가능한 단계별 구현 계획서(수정 파일 목록 + 검증 기준)를 작성해 줘.
```

---

## 3. 심층 디버깅 · 병렬 협업 · 자율 완주 템플릿

### 3.1 `/boost` — 난해한 버그 · 레이스 컨디션 · 구조 리팩토링

```text
/boost
[프로젝트 경로] <C:\Projects\MyUnityGame>
[문제/과제] <예: 씬 전환 직후 Addressables 해제 타이밍과 코루틴 경합으로 간헐적 NullReferenceException 발생 / 또는 Monolith 플레이어 스크립트 분리>
[제약 조건]
- 꼼수 우회(빈 try-catch, Update 폴링 추가 등) 금지.
- 리팩토링 시 기존 게임플레이 동작은 100% 동일하게 유지할 것.
- 관련 없는 씬/프리팹/에셋 수정 금지.
[검증 기준]
1. 근본 원인 및 재현 조건 규명
2. 최소 범위 수정 또는 순수 C# 로직 분리 + 이벤트 디커플링
3. EditMode/PlayMode 테스트 추가 및 `unity-pipeline` 재컴파일·콘솔 에러 0건 확인
```

### 3.2 `/teamwork` — 대규모 멀티모듈 기능 분업

```text
/teamwork
[프로젝트 경로] <C:\Projects\MyUnityGame>
[최종 목표] <예: 던전 클리어 코어 루프(전투·보상 드롭·결과 UI·세이브 연동·자동화 테스트) 완성>
[사전 안전장치]
- 작업 전 `git status` 확인 후 복구 지점(커밋/브랜치) 상태를 점검해 줘.
[역할 분담 요청]
- 로직/아키텍처: <Assets/Scripts/Core/> (IStateMachine, EventChannelSO 패턴 준수)
- UI/피드백: <UI Toolkit 또는 uGUI> 결과 화면 및 옵션/HUD 연동
- 검증/테스트: EditMode/PlayMode 테스트 작성 및 `unity-pipeline` 컴파일·콘솔 오류 0건 검증
[충돌 방지 규칙]
- 동일 `.unity` 씬이나 `.prefab` 파일을 여러 작업자가 동시에 직접 YAML 편집하지 말고, 에디터 API/`unity command`로 안전하게 반영해 줘.
```

### 3.3 `/swarm` — 공유 보드 기반 병렬 작업 + 검증자 배치

```text
/swarm
[프로젝트 경로] <C:\Projects\MyUnityGame>
[목표] <예: 프로젝트 내 3개 독립 시스템(오디오 라우팅, UI 로컬라이제이션 키 정리, 물리 레이어 테스트 보강) 병렬 처리>
[작업 분할(소유권 분리)]
- 워커 1: <Assets/Scripts/Audio/> 및 AudioMixer 라우팅 점검
- 워커 2: <Assets/Scripts/UI/> 및 로컬라이제이션 테이블 키 점검
- 검증자(verifier): 전체 수정 후 `unity-pipeline` 재컴파일, 테스트 실행, 콘솔 에러 0건 및 임시 로그 잔존 여부 검증
[금지 사항]
- 각 워커는 할당된 폴더 외 파일(특히 공용 씬/ProjectSettings) 임의 수정 금지.
```

### 3.4 `/goal` — 명확한 완료 조건 기반 장시간 자율 완주

```text
/goal
[프로젝트 경로] <C:\Projects\MyUnityGame>
[목표] <예: Project Auditor Critical/High 이슈 정리 및 깨진 EditMode/PlayMode 테스트 전부 정상화>
[작업 규칙]
- 변경 전 `git status` 확인 후 진행하고, 임시 `Debug.Log`를 남기지 마.
- `.unity`/`.prefab` 텍스트 직접 편집 대신 코드 수정 또는 `unity command`만 사용할 것.
[최종 완료 조건 (모두 통과할 때까지 중단 없이 진행)]
1. `unity command script recompile_status` 기준 컴파일 에러 0건
2. `unity command test run --mode all` 기준 모든 대상 테스트 통과
3. `unity command console status` 기준 에러 로그 0건
4. 최종 변경 파일 목록과 전후 테스트 결과 요약 보고
```

---

## 4. 컨텍스트 관리 · 규칙 고정 · 예약/도구 템플릿

### 4.1 `/compact` — 긴 디버깅 세션 압축 후 이어가기

```text
/compact [유니티 환경: Unity <버전> <2D|3D> <URP|BiRP>] [프로젝트 경로: <C:\Projects\MyUnityGame>] 현재까지 확정된 원인(<요약 1줄>)과 수정 완료 파일(<파일 경로>)만 남기고 이전 로그·탐색 내역은 압축해 줘. 이어서 <다음 단계 작업(예: PlayMode 테스트 통과 및 콘솔 에러 확인)>만 진행하자.
```

### 4.2 `/learn` — 유니티 프로젝트 규칙 영구화

```text
/learn
방금 작업에서 교정한 아래 규칙들을 이 프로젝트의 영구 규칙(Rule 또는 Skill)으로 정리해 줘.
1. 입력은 항상 New Input System(`InputAction` 콜백)만 사용하고 `UnityEngine.Input` 구형 API는 쓰지 않는다.
2. 매니저 간 통신은 싱글톤 직접 호출 대신 `EventChannelSO` 또는 `ServiceLocator`를 사용한다.
3. `.unity`, `.prefab`, `.asset` 파일은 텍스트로 직접 수정하지 않고, 에디터가 켜져 있으면 `unity-cli` / `unity-pipeline`을 통해 조작한다.
4. 코드 수정 후에는 반드시 재컴파일과 콘솔 에러 0건을 확인하며, 임시 디버그 코드는 제거한다.
```

### 4.3 `/schedule` & `/automation` — 예약 점검 · 정기 자동화

```text
[단발성 타이머 / 상태 모니터링 — /schedule]
/schedule
<10분> 뒤에 `--project-path <C:\Projects\MyUnityGame>` 기준으로 `unity status`와 최근 빌드/테스트 완료 상태를 다시 확인해서 결과를 알려 줘.
```

```text
[주기적 백그라운드 감사 — /automation]
/automation
매주 <월요일 오전 9시>에 `<C:\Projects\MyUnityGame>` 프로젝트의
1) `git status` 및 미커밋 `.meta` 파일 누락 여부
2) `Project Auditor` 또는 EditMode 테스트 실행 결과
를 점검해서 요약 리포트를 남겨 주는 정기 자동화를 설계해 줘.
```

### 4.4 `/browser` & `/plugin` — WebGL 브라우저 검증 · 플러그인 관리

```text
[WebGL 빌드 브라우저 확인 — /browser]
/browser
로컬에서 실행 중인 Unity WebGL 빌드(`<http://localhost:8080>`)에 접속해서:
1. 캔버스가 정상 렌더링되고 초기 로딩 에러(Console error / Wasm 오류)가 없는지 확인
2. 타이틀 화면 → 게임 시작 버튼 클릭 후 프레임이 멈추지 않고 조작이 반응하는지 확인
3. 콘솔 오류나 레이아웃 깨짐이 있으면 캡처와 함께 원인을 보고해 줘.
```

```text
[Unity 개발 보조 플러그인 탐색 — /plugin]
/plugin
현재 프로젝트에서 <예: Figma UI 시안 연동 / Supabase 백엔드 / GitHub PR 자동화> 작업을 같이 진행하려는데, 바로 쓸 수 있는 공식 플러그인이나 스킬이 있는지 찾아서 알려 줘.
```

---

## 💡 핵심 사용 팁

1. **조합 활용이 가장 강력합니다:** 모호할 때는 **`/plan /grill-me`**로 스펙을 먼저 닫고, 구현은 **`/teamwork`**나 **`/goal`**에 넘기며, 대화가 길어지면 **`/compact`**, 반복 피드백은 **`/learn`**으로 저장하세요.
2. **유니티 파일 충돌 방지:** `/teamwork`나 `/swarm`을 쓸 때는 **`.unity` 씬과 `.prefab` 소유권**을 한 에이전트에게만 주거나 `unity command`로 순차 처리하도록 명시하세요.

---

## 🔗 참고 자료

* [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md)
* [04. AI 친화적 Unity 아키텍처 & 스킬 라우팅 (병렬 vs 직렬 경계)](../01_Methodologies/04_AI_Friendly_Architecture_And_Skills.md)
* [07. 주의점 & 트러블슈팅 총정리](../01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md)
* [01. 상황별 복사용 프롬프트 치트시트](./01_Prompt_CheatSheet_By_Situation.md)
* [03. Unity 전용 스킬 슬래시 명령어 템플릿 →](./03_Unity_Skill_Slash_Templates.md)
