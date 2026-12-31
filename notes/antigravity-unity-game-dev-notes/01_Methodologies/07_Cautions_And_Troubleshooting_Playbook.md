[← 이전: 06. 데이터 · 감사 · 최적화 · 빌드 & 배포](./06_Data_Audit_Optimization_And_Release.md) | [목록으로](../README.md) | [00. 전체 흐름 요약](./00_Overview_End_To_End_Workflow.md) | [상황별 치트시트](../02_Templates/01_Prompt_CheatSheet_By_Situation.md)

---

# 07. 주의점 & 트러블슈팅 총정리

> **목적:** Unity와 Antigravity를 함께 쓸 때 발생하기 쉬운 **에셋 손상, 우회 꼼수, 에디터 충돌, 토큰 낭비, 빌드/연동 사고**를 한곳에 모아 두고, 작업 전 예방 체크리스트 및 문제 발생 시 즉시 꺼내 보는 긴급 복구 가이드로 활용합니다.

---

## 1. Unity 파일 · 에디터 구조 특유의 5대 함정

일반 웹/백엔드 저장소는 소스 텍스트만으로 동작하지만, Unity는 **`*.cs` 코드와 YAML/바이너리 에셋(`.unity`, `.prefab`, `.asset`, `.meta`)이 GUID로 강하게 결합**되어 있어 일반 코딩 습관 그대로 맡기면 사고가 발생합니다.

| 함정 요소 | 무작정 진행했을 때 생기는 사고 | 반드시 지켜야 할 예방 수칙 |
| :--- | :--- | :--- |
| **1. GUID / YAML 직렬화** | 에이전트가 `.unity` 씬이나 `.prefab` YAML을 텍스트로 직접 편집하다 참조(`m_Script`, `guid`)가 끊어짐 (`Missing Script`) | 실행 중인 에디터가 있으면 **반드시 `unity command`(CLI) / Editor API로 수정**하고 YAML 수동 편집 절대 금지 |
| **2. `.meta` 파일 정합성** | 파일/폴더만 생성·삭제·이동해 `.meta`가 빠지거나 고아 `.meta`가 남아 인스펙터 연결이 증발 | 파일 구조 변경 시 Unity 에디터/AssetDatabase 갱신 또는 `.meta` 동반 처리, 커밋 전 `git status`로 누락 점검 |
| **3. Safe Mode 진입** | C# 컴파일 에러 상태에서 에디터가 `Safe Mode`에 빠지면 `com.unity.pipeline` 패키지가 로드되지 않아 CLI 제어가 끊김 | `unity status`로 `safeMode.compileErrors`를 먼저 확인해 **컴파일 오류부터 복구**한 뒤 작업 재개 |
| **4. Domain Reload 지연** | 사소한 수치 수정마다 전체 재컴파일(15~20초)과 수동 Play Mode 테스트를 반복해 시간과 토큰이 폭증 | `script run`(Assets 외부), `[MethodReload]`, `script eval`, `--filter` 테스트로 루프 단축 |
| **5. 비포커스 에디터 정지** | 에디터 창이 백그라운드에 있거나 최소화되면 업데이트·테스트·Play Mode가 1프레임에서 멈춰 타임아웃 발생 | 루프 시작 전 `unity command editor set_auto_tick --enabled true` 활성화 + `Time.frameCount` 확인 |

---

## 2. 에이전트 안전 제어 6대 원칙 & Golden Rules 체크리스트

### 2.1 절대 어기지 말아야 할 6대 원칙
1. **작업 전 복구 지점(Restore Point) 확보:** 대규모 리팩토링, `Project Auditor` 배치 패치, `craft-game-floors` 적용 전에는 반드시 **`git status` Clean 상태 또는 커밋/스태시 안전 지점**을 확보합니다.
2. **평가(Assessment)와 수정(Mutation)의 엄격한 분리:** 진단·점수화만 원할 때는 *"파일을 고치지 말고 원인과 점수표(`score it`), 수정 계획만 보고해 줘"*라고 지시해 의도치 않은 수정을 차단합니다.
3. **`--project-path` 핀 고정과 워크트리 격리:** 여러 프로젝트나 Git Worktree가 열려 있을 때 엉뚱한 에디터 창을 건드리지 않도록 항상 `--project-path <full-path>`를 명시합니다. *(Unity 6에서 경로 핀 없이 `--port`/`--pid`만 쓰면 프로세스 전체 스캔 지연 발생)*
4. **콘솔 커서(`console status`) 보존:** 에이전트는 작업 전 커서를 저장했다가 완료 후 `--since <cursor> --level error`로 **자신이 만든 새 에러만 확인**해야 합니다. 사용자의 기존 로그까지 지우는 `console clear`는 금지합니다.
5. **추측성 우회 금지 (Silent Workaround 금지):** 물리 충돌이 안 된다고 `Update()` 거리 폴링으로 때우거나, 빈 `try-catch`로 예외를 삼키거나, 모달 창 타임아웃 시 몰래 다른 에디터·수동 YAML 편집으로 우회하지 않습니다.
6. **검증용 임시 코드·로그 잔존 금지:** 코드에 임시 `Debug.Log`나 강제 치트 분기를 끼워 넣고 잊어버리는 일을 막기 위해, 런타임 상태 조회는 Play Mode 중 `unity command script eval`을 우선 사용하고 커밋 전 임시 코드를 검색·제거합니다.

### 2.2 작업 전후 Golden Rules 체크리스트

| 체크 | 원칙 | 이유 |
| :---: | :--- | :--- |
| `[ ]` | **작업 전 Git 커밋/스태시 상태 확인 요청** | 에디터 제어·리팩토링 중 씬/에셋이 꼬였을 때 즉시 되돌릴 안전망 확보 |
| `[ ]` | **"분석/평가만" vs "수정/검증까지" 구분** | 의도치 않은 씬·프리팹·설정 변경 방지 |
| `[ ]` | **버전 · 파이프라인 · 입력 · UI 방식 4종 고정** | 프로젝트와 안 맞는 구형 API나 다른 UI/렌더 코드 생성 차단 |
| `[ ]` | **대상 프로젝트 경로(`--project-path`) 명시** | 여러 에디터를 열어 둔 상태에서도 엉뚱한 프로젝트 수정 방지 |
| `[ ]` | **임시 디버그 코드/로그 제거 및 `.meta` 확인** | 검증용 `Debug.Log`나 누락·고아 `.meta`가 커밋에 섞이는 것 방지 |
| `[ ]` | **작업 전환 시 새 대화 / 긴 작업은 `/compact`** | 이전 턴의 대량 코드·콘솔 로그 누적으로 인한 토큰 낭비 방지 |

---

## 3. 단계별 흔한 안티패턴 모음

| 단계 | 피해야 할 안티패턴 | 올바른 대안 |
| :--- | :--- | :--- |
| **연동 (Setup)** | • deprecated된 구형 `Visual Studio Code Editor` 패키지 설치<br>• **Antigravity IDE**에 Microsoft `C# Dev Kit` 또는 Workspace/기업 계정 로그인 시도<br>• 에디터 재시작을 일으키는 `activeInputHandler` 설정 임의 변경 | • **`Visual Studio Editor` (`com.unity.ide.visualstudio` 2.0.20+)** 사용<br>• Antigravity IDE는 **개인 Google 계정 + 오픈소스 C# 확장(Open VSX)** 사용 (기업/공식 `C# Dev Kit` 필요 시 VS Code 확장 또는 App 사용)<br>• 먼저 `manifest.json` / `ProjectSettings` 확인 후 기존 입력 백엔드 존중 |
| **프로토타입** | • 재미 검증 전부터 완벽한 세이브·상점·업적·라이트맵 베이킹·과잉 추상화 요구 | • Greybox/Primitive로 코어 루프 재미부터 48시간 내 검증 후 확장 |
| **아키텍처 · 입력** | • 게임플레이 코드에서 `Keyboard.current`, `Input.GetKey` 직접 폴링<br>• `UI`와 `Gameplay`가 서로 싱글톤으로 직접 참조 | • 공용 `InputActions` 콜백(`OnEnable`/`OnDisable`) 구독<br>• `EventChannelSO` / `IStateMachine` / `ServiceLocator`로 디커플링 |
| **병렬 협업 (`/teamwork`·`/swarm`)** | • 여러 워커가 **동일 `.unity` 씬 / `.prefab` / `manifest.json` 동시 수정**<br>• 한 에디터에 여러 에이전트가 동시에 `recompile`/`scene` 명령 전송 | • 읽기 조사·독립 순수 C# 모듈/테스트만 병렬 분업<br>• 씬 수정과 실행 중 에디터 제어는 **단일 창구 직렬화** (또는 Worktree + `--project-path` 격리) |
| **감사 · 최적화 · 빌드** | • `Project Auditor` 이슈 수십 건을 한 번에 수정 요청<br>• `Code Stripping`/패키지 제거를 코드 수정과 같은 배치에 섞음<br>• 에디터 뷰포트 FPS만으로 성능 합격 판정 | • `Code → Asset → ProjectSetting` 순 **5~10건 소규모 배치** + 배치별 테스트<br>• `ProjectSetting`·Stripping은 별도 배치로 PlayMode/빌드 검증<br>• **타깃 기기 `IL2CPP` 빌드 + Worst-Case 전투 씬** 기준 실측 |

---

## 4. 컨텍스트 · 프로젝트 메모리 관리 주의점

| 흔한 실수 | 발생하는 문제 | 올바른 해결 방법 |
| :--- | :--- | :--- |
| **`GEMINI.md`에 마일스톤·작업 로그까지 모두 작성** | 매 턴 불필요한 토큰이 재전송되고 단일 파일 `24 KB` / 전체 `20,000 tokens` 예산 초과 시 잘림·포인터 강등 발생 | 불변 환경·금지 수칙만 `GEMINI.md`에 남기고 할 일/현황은 `@ROADMAP`/`@ARCHITECTURE`로 분리 |
| **"실패했던 시도" 없이 완료 내용만 요약** | 새 대화의 에이전트가 직전에 버린 잘못된 우회법(예: `Update` 거리 폴링)을 다시 시도 | `HANDOFF.md`의 **`Do Not Repeat` 항목**에 폐기한 접근과 이유를 1줄씩 명시 |
| **수십 턴 된 대화 창에서 계속 다른 기능 착수** | 앞선 기능의 탐색 파일·에러 로그가 매 턴 재전송되어 한도 소모 및 정확도 저하 가속 | 기능 단위 완료 시 `HANDOFF.md` 갱신 후 **새 대화 창**으로 전환 (동일 작업 내에서는 `/compact`) |
| **구조 변경 후 `ARCHITECTURE.md` 미갱신** | 다음 세션이 옛날 폴더 경로/패턴으로 잘못된 코드를 작성 | 마일스톤 또는 주요 모듈 추가·변경 직후 `ARCHITECTURE.md` 구현 현황 표 함께 업데이트 |

---

## 5. 증상별 긴급 진단 & 복구 치트표

### 5.1 `unity-cli` Exit Code 빠른 해석
* **`Exit 2`:** 잘못된 플래그/인자 문법 오류(실행 자체가 안 됨) → 명령어 인자 문법을 고쳐서 재실행
* **`Exit 6`:** 명령은 실행되었으나 실패하거나 에디터 응답 불가 → `unity status` / Safe Mode / 모달 창 확인 전까지 무작정 재시도 금지
* **`Exit 12`:** 실행 중인 에디터를 찾지 못함(`EDITOR_NOT_RUNNING`) 또는 **Safe Mode**로 `com.unity.pipeline`이 미로드 상태

### 5.2 대표 오류 진단 · 복구 표

| 증상 | 가장 먼저 확인할 원인 | 올바른 복구 절차 |
| :--- | :--- | :--- |
| **VS Code에서 `MonoBehaviour` 빨간 줄 / `.csproj Unsupported format`** | 구형 `Visual Studio Code Editor` 패키지 사용 또는 `.csproj`·`.NET SDK` 미연결 | `com.unity.ide.visualstudio` 2.0.20+ 업데이트 → `External Tools > Regenerate project files` → VS Code Microsoft `Unity` 확장·.NET SDK 확인 |
| **MCP 연결 시 `invalid trailing data at the end of stream`** | `stdio` 파이프의 `stdout`에 JSON-RPC 외 일반 로그가 섞여 출력됨 | MCP 래퍼/Node·Python 실행 스크립트가 일반 로그를 `stderr`로만 출력하도록 수정 |
| **`unity command` / `recompile` Exit `12` & 응답 없음** | C# 컴파일 에러로 에디터가 **Safe Mode**에 진입함 | `unity status --format json` → `safeMode.compileErrors` 확인 → 컴파일 에러부터 수정해 Safe Mode 탈출 |
| **명령이 오래 멈춘 뒤 타임아웃** | 에디터에 확인 **모달 창(`DisplayDialog` 등)**이 떠 메인 스레드 블로킹 | `unity command editor status` 확인(`blocked_by_dialog` 또는 응답 없음) → CLI로 클릭 불가 창이므로 사용자에게 닫기 요청 |
| **Play Mode 진입(`playing`)인데 동작이 안 바뀜** | 에디터 비포커스 상태로 **1프레임에서 정지**해 있음 | `editor set_auto_tick --enabled true` 확인 후 `script eval`로 `Time.frameCount`/좌표 변화 검증 |
| **`OnTriggerEnter` / 충돌 / 레이캐스트 누락** | `Collider`/`Rigidbody` 조합, 레이어 매트릭스, 이동 API 불일치 | ① 양쪽 `Collider`/`IsTrigger`/`Rigidbody(Kinematic 포함)` → ② `Physics Layer Collision Matrix` → ③ `Transform.position` 대입 vs `Rigidbody.MovePosition`·Collision Detection 모드 순 점검 |
| **2D 픽셀 아트 흐림 · 타일 틈새 실선 지터** | `PPU`, 텍스처 필터, 카메라 스냅 불일치 | `PixelPerfectCamera`, `PPU`, 텍스처 Filter Mode/Compression, `Cinemachine Pixel Perfect` 순서로 점검 |
| **샌드박스 에이전트가 실행 중 에디터를 못 봄** | 제한된 터미널 샌드박스 환경 때문에 실행 중인 에디터 인스턴스가 가려짐 | 즉시 에디터가 꺼졌다고 단정하지 말고 환경 권한·프로젝트 경로 확인 후 사용자에게 안내 |

---

## 🔗 관련 문서

* [00. Antigravity × Unity 개발 전체 흐름 한눈에 보기](./00_Overview_End_To_End_Workflow.md)
* [01. Unity · VS Code · Antigravity 연동 가이드](./01_Unity_VSCode_Antigravity_Setup.md)
* [05. 구현 · 자율 검증 · 실시간 디버깅 루프](./05_Autonomous_Dev_And_Debugging_Loop.md)
* [04. 커스텀 슬래시(`/unity-pr-prep`, `/unity-verify`, `/unity-scene-safe`) 템플릿](../02_Templates/04_Custom_Slash_Skill_Authoring_Templates.md)
