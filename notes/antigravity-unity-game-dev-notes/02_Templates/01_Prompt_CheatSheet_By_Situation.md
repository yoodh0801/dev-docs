[← 목록으로](../README.md) | [02. 착수 · 프롬프트 · 메모리](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md) | [07. 주의점 · 체크리스트](../01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md) | [다음: 02. 기본 슬래시 템플릿 →](./02_Core_Slash_Command_Templates.md)

---

# 01. 상황별 복사용 프롬프트 치트시트

> **사용 목적:** 유니티 개발 단계별로 `<...>` 부분만 채워 바로 복사·실행할 수 있는 실전 프롬프트 모음입니다. 각 프롬프트의 설계 근거는 [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md)을, 작업 전후 안전 체크리스트(Golden Rules)는 [07. 주의점 & 트러블슈팅 총정리](../01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md)를 참고하세요.

---

## 0. 범용 요청 골격 (모든 작업 공통)

```text
[환경] Unity <버전> / <2D|3D> / <URP|BiRP|HDRP> / <Input System|Legacy> / <UI Toolkit|uGUI>
[목표] <구현하거나 고치고 싶은 기능·증상 1~2문장>
[대상/규칙]
- 참고할 기존 파일/패턴: <예: Assets/Scripts/..., EventChannelSO / IStateMachine 패턴 유지>
- 건드리지 말 것: <예: 기존 씬 배치, 패키지 설정, 관련 없는 파일>
[완료 기준]
- <예: 컴파일 성공, EditMode/PlayMode 테스트 통과, 콘솔 에러 0건 확인>
```

---

## 1. 착수 & 설계 단계

### ① 새 프로젝트 빠르게 만들기 (Paved 기본 경로)
```text
Unity로 <2D|3D> <장르/핵심 메커닉> 프로토타입 프로젝트를 새로 만들어 줘.
- 렌더 파이프라인: URP
- 타깃 플랫폼: <Desktop / Android / iOS / WebGL>
- 로컬 Git(.gitignore 포함) 세팅하고, <핵심 조작 1가지 + 목표 + 승패/재시작>이 동작하는 첫 플레이 가능 루프까지 구현해 줘.
```

### ② 설계·아키텍처 인터뷰 후 계획 세우기 (`/grill-me` · `/plan`)
```text
/plan
<기능명(예: 인벤토리 및 아이템 장착 시스템)>을 Unity <버전> 프로젝트에 구현하려고 해.
코드를 작성하기 전에 기존 <Assets/Scripts/...> 폴더의 코드 스타일과 이벤트/상태 패턴을 먼저 읽고,
1) 필요한 클래스·ScriptableObject 구조 2) 수정할 파일 목록 3) 테스트 전략을 제안해 줘.
모호한 기획 결정이 있으면 구현 전에 나한테 먼저 질문해 줘.
```

---

## 2. 구현 & 리팩토링 단계

### ③ 기존 프로젝트 컨벤션을 지켜 기능 추가하기
```text
[환경] Unity <버전> / <2D|3D> / <URP|BiRP> / <Input System|Legacy> / <UI Toolkit|uGUI>
[요청] <기능 설명>을 구현해 줘.
[제약]
- 기존 <참고 파일 경로>의 네이밍과 패턴(예: EventChannelSO, IStateMachine)을 그대로 따라 줘.
- 입력은 반드시 기존 InputActions 에셋의 <ActionMap/Action> 콜백(OnEnable/OnDisable)으로 연결해 줘.
- 요청하지 않은 다른 씬이나 프리팹은 건드리지 마.
[완료 기준] unity-pipeline으로 재컴파일 성공, 콘솔 에러 0건, <테스트명> 통과까지 확인해 줘.
```

### ④ 결합도 낮추는 리팩토링 (`/boost`)
```text
/boost
<대상 파일 또는 시스템>이 MonoBehaviour 하나에 입력·로직·UI·사운드가 다 섞여 있어.
동작을 변경하지 않는 범위에서:
1. 순수 C# 로직과 Unity 생명주기 의존 부분을 분리하고
2. UI/사운드 알림은 EventChannel 또는 C# 이벤트로 디커플링하며
3. 리팩토링 전후 동작을 검증할 EditMode 테스트를 추가한 뒤 전체 테스트 통과를 확인해 줘.
```

---

## 3. 디버깅 & 트러블슈팅 단계

### ⑤ 추측 금지형 버그 원인 추적
```text
<현상(예: 특정 경사로에서 플레이어가 튕기거나 OnCollisionEnter가 안 뜸)> 문제가 발생해.
먼저 코드를 고치지 말고, <관련 스크립트/프리팹/물리 설정>과 콘솔 로그를 확인해서:
1. 가능한 원인 후보 2~3가지와 근거
2. 실제로 확인한 설정값(Collider, Rigidbody, Layer Matrix 등)
3. 가장 안전한 최소 수정안
을 먼저 설명해 줘. 승인하면 수정 후 Play Mode에서 재발 여부를 검증해 줘.
```

### ⑥ 실행 중 에디터/Play Mode 상태 점검 (`unity-pipeline`)
```text
프로젝트 경로는 <C:\Projects\MyGame>이야.
Play Mode에서 <특정 상황>일 때 <예상과 다른 상태>가 나와.
임시 Debug.Log를 스크립트에 남기지 말고, unity command script eval과 콘솔 상태로
현재 활성 오브젝트의 컴포넌트 값(<필드/상태>)을 확인해서 원인을 짚어 줘.
```

---

## 4. 완성도 보강 & 최적화 단계

### ⑦ 현재 게임 완성도 평가만 받기 (수정 없음)
```text
아직 프로젝트 파일은 수정하지 마.
지금 내 유니티 게임의 비주얼(아트 일관성·라이팅·카메라), 코어 루프, 게임 필(타격감·VFX), 사운드, UI 셸을
냉정하게 평가(score it)하고, 지금 당장 체감 효과가 큰 개선 항목 5가지를 우선순위대로 알려 줘.
```

### ⑧ 성능·리소스 감사 및 배치 단위 정리
```text
<오디오 / TextMeshPro 폰트 / SpriteAtlas / WebGL 빌드 / Project Auditor>를 점검해 줘.
한 번에 프로젝트 전체를 뒤엎지 말고,
1. 현재 병목/용량/경고 수치 진단 보고
2. 가장 효과가 큰 상위 5건만 1차 배치로 수정
3. 수정 후 재컴파일·콘솔 에러 0건·개선 수치 보고
순서로 진행해 줘.
```

---

## 🔗 참고 자료

* [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅](../01_Methodologies/02_Project_Kickoff_Prompts_And_Memory.md) (맥락 5요소 · 4계층 메모리)
* [07. 주의점 & 트러블슈팅 총정리](../01_Methodologies/07_Cautions_And_Troubleshooting_Playbook.md) (Golden Rules 체크리스트 · 진단 트리)
* [02. Antigravity 기본 슬래시 명령어 유니티 템플릿 →](./02_Core_Slash_Command_Templates.md)
* [03. Unity 전용 스킬 슬래시 명령어 템플릿](./03_Unity_Skill_Slash_Templates.md)
* [02. AI 토큰 절약 실전 전략](../../AI-notes/02_Token_Optimization_Strategies.md)
