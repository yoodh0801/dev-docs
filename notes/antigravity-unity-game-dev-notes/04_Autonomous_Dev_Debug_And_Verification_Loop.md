[← 이전: 03. AI 친화적 아키텍처 & 스킬 라우팅](./03_Unity_Architecture_And_Skill_Pipeline.md) | [목록으로](./README.md) | [다음: 05. 데이터 · 감사 · 성능/출시 파이프라인 →](./05_Data_Balance_Audit_And_Release_Workflow.md)

---

# 04. 자율 수정 · 디버깅 · 실시간 검증 루프

> **학습 목표:** Antigravity가 `unity-cli`와 `com.unity.pipeline`을 통해 **코드 수정 → 컴파일 → 테스트 → 런타임 상태 평가(`script eval` / `[MethodReload]`)**를 스스로 완주하도록 만드는 핵심 개발 루프와, Safe Mode · 블로킹 다이얼로그 · 물리 버그를 빠르게 뚫는 트러블슈팅 절차를 정리한다.

---

## 1. 핵심 자율 개발 루프 (Edit → Recompile → Console Check → Test)

사람이 매번 Unity 에디터 창을 클릭해 컴파일이 끝나길 기다리고 테스트 창을 여는 대신, Antigravity는 `com.unity.pipeline`의 Editor 서버(포트 `7800-7849`)를 통해 아래 순서로 자율 루프를 돕습니다.

```text
[1. 연결 & 커서 저장]
  unity status --until-ready --project-path "<proj>"
  unity command console status                     # 작업 전 콘솔 커서(cursor) 기록
  unity command editor set_auto_tick --enabled true # 에디터 비활성 포커스 시 멈춤 방지
          │
          ▼
[2. C# 수정 & 비동기 재컴파일]
  C# 파일 수정 (디스크)
  unity command script recompile
  unity command script recompile_status            # "completed" / "up_to_date"까지 폴링
          │
          ├── failed=true ──▶ errors 배열 확인 (내가 짠 코드만 수정, 기존 에러는 사용자에게 확인)
          │
          ▼ passed
[3. 타깃 테스트 & 콘솔 검증]
  unity command test run --mode editor --filter <TestFixture> [--async-tests true]
  unity command test status --detail failures      # --async-tests 사용 시 실패 결과만 집중 조회
  unity command console get -- --since <cursor> --level error   # 새 에러 0건 확인
```

### 실전 주의사항 4가지
1. **비포커스 정지 방지 (`set_auto_tick`):** Unity 에디터 창이 백그라운드에 있거나 최소화되면 기본적으로 업데이트와 컴파일·테스트가 멈춥니다. 루프 시작 시 `editor set_auto_tick --enabled true`를 켜 두어야 타임아웃을 막습니다.
2. **Domain Reload 중 일시 단절 허용:** `script recompile` 직후 도메인 리로드가 일어나면 일시적으로 연결 오류가 날 수 있으며 이는 정상입니다. 단, 컴파일이 실패(`failed=true`)하면 이전 어셈블리로 테스트가 돌기 때문에 **컴파일 에러를 먼저 0건으로 만든 뒤** 테스트를 실행해야 합니다.
3. **`test run` 필터링과 비동기 옵션:** 전체 프로젝트 테스트를 매번 다 돌리지 말고 `--filter <FixtureName>`으로 수정한 모듈 테스트만 빠르게 확인합니다. 도메인 리로드가 일어나거나 긴 PlayMode 테스트는 `--async-tests true`로 돌리고 `test status`로 확인합니다.
4. **Exit Code 구분 (`2` vs `6` vs `12`):**
   * **`Exit 2`:** 잘못된 플래그/인자 문법 오류(실행 자체가 안 됨) → 명령어를 고쳐서 재실행
   * **`Exit 6`:** 명령어가 실행되었으나 실패하거나 에디터 응답 불가 → `unity status` / Safe Mode / 모달 창 확인 전까지 무작정 재시도 금지
   * **`Exit 12`:** 실행 중인 에디터를 찾지 못함 (`EDITOR_NOT_RUNNING` 또는 Safe Mode로 Pipeline 미로드)

---

## 2. 느린 재컴파일 없이 반복하는 3가지 고속 기법

### 2.1 `[MethodReload]` — Play Mode 유지 상태 실시간 핫패치
전투 타격감, 이동 감속, 데미지 공식처럼 수치·분기 튜닝을 자주 할 때 매번 Play Mode를 끄고 20초씩 도메인 리로드를 기다릴 필요가 없습니다.
* **사전 준비:** Play Mode에 들어가기 **전에** 대상 `public` 메서드(`void` 또는 `IEnumerator`)에 `[MethodReload]`(`using Unity.Pipeline.MethodReload;`) 태그를 붙여 한 번 컴파일해 둡니다. *(실행 도중에 태그를 붙이면 훅이 없어 적용되지 않습니다.)*
* **반복 적용:** 게임을 켠 채로 C# 메서드 본문만 수정한 뒤 아래 명령으로 즉시 교체합니다.
  * 에디터(Mono): `unity command script.methodreload reload --filename Assets/Scripts/Player.cs` *(대상의 public 멤버만 접근 가능)*
  * 에디터/실기기(IL2CPP 포함, C# 서브셋): `reload_editor` 또는 `reload_player Assets/Scripts/Player.cs`
* 종료 후에는 `script.methodreload status`로 활성 오버라이드를 확인·정리합니다.

### 2.2 `script run` — 씬/오브젝트 대량 생성용 Builder 패턴
오브젝트 수십 개 배치, 컴포넌트 연결, 에셋 일괄 세팅처럼 반복 작업을 할 때 `Assets/` 안에 에디터 스크립트를 만들면 수정할 때마다 에셋 임포트와 도메인 리로드가 발생합니다.
* **`Assets/` 외부 경로(`AgentScripts/Build.cs`)**에 정적 진입점(`public static class Build { public static int All() ... }`)을 작성한 뒤 실행합니다.
  * `unity command script run --file AgentScripts/Build.cs --entry Build.All`
* 인메모리 컴파일(약 2초 내외)로 실행되어 Domain Reload가 없으며, `--dry-run`으로 실행 전 컴파일 진단만 미리 확인할 수도 있습니다. *(단, 프로젝트 밖 임시 스크립트는 작업 종료 후 보고·정리)*

### 2.3 `script eval` — `Debug.Log` 도배 없는 런타임 상태 진단
버그를 잡겠다며 코드 여기저기에 임시 `Debug.Log`를 넣고 다시 컴파일한 뒤 지우는 패턴은 코드 오염과 시간 낭비의 주범입니다.
* Play Mode(또는 Runtime 포트가 열린 Dev Player `--runtime MyGame`)에 진입한 뒤, `unity command script eval`로 현재 객체 좌표, 상태 머신 상태, 타이머 값을 직접 읽어 옵니다.
* 한두 줄을 넘기는 C# 스니펫은 이스케이프 문자열 대신 `AgentScripts/Scratch.cs` 파일로 적어 `script eval --file AgentScripts/Scratch.cs`로 실행하는 것이 안전합니다. *(인라인 `--code` 스니펫에는 `using` 지시문을 쓰지 않고 전체 네임스페이스 타입명을 적습니다.)*

---

## 3. Play Mode 검증 루프와 대표 트러블슈팅

### 3.1 "Play Mode 진입 ≠ 실제 실행 증명"
에디터가 포커스를 잃었거나 잠금 화면 상태면 `unity status`는 `playing`이라고 답하면서도 실제로는 **1프레임에서 멈춰 있을 수** 있습니다. 따라서 런타임 동작을 검증할 때는 다음 순서를 따릅니다.
1. `editor set_auto_tick --enabled true` 확인 → `editor.playmode start` 진입
2. 몇 프레임 진행되었는지(`Time.frameCount` / 위치 변화) `script eval`로 확인
3. `capture game_view` 등 스크린샷은 시각 배치 확인이나 사용자가 요청한 증명일 때만 사용(불필요한 스크린샷·로깅 남발 지양)
4. 검증이 끝나면 `editor.playmode stop`으로 Play Mode를 깔끔히 종료

### 3.2 멀티플레이어 Play Mode (`MPPM`) 클론 제어 원칙
Unity 6000.3+의 Multiplayer Play Mode(`com.unity.multiplayer.playmode`)를 쓸 때는 일반 `editor.playmode start`가 아니라 전용 `list_scenarios` / `start_scenario` / `get_scenario_status` 명령을 사용합니다. 각 가상 플레이어는 `<mainProject>/Library/VP/<vpId>` 경로에 독립된 Pipeline 서버로 뜨므로, `reachable: true` 확인 후 반드시 해당 `projectPath`로 핀을 걸어 테스트를 실행해야 합니다.

### 3.3 막혔을 때의 진단 트리

| 증상 | 첫 확인 명령 / 원인 | 올바른 해결 절차 |
| :--- | :--- | :--- |
| **`unity command` / `recompile` Exit `12` & 응답 없음** | C# 컴파일 에러로 에디터가 **Safe Mode** 진입 상태 | `unity status --format json` 실행 → `safeMode.compileErrors` 목록 확인 → 컴파일 에러 먼저 수정해 Safe Mode 탈출 |
| **명령이 오래 멈춰 타임아웃 발생** | 에디터에 확인 **모달 창(`DisplayDialog` 등)**이 떠 메인 스레드 블로킹 | `unity command editor status` 확인(`blocked_by_dialog` 또는 응답 없음) → CLI 클릭 불가 창이면 무작정 재시도하지 말고 사용자에게 창 닫기 요청 |
| **`OnTriggerEnter` / 충돌 / 레이캐스트 누락** | 추측으로 콜라이더 크기만 키우다 시간 낭비 (`fix-3d-physics-collisions`) | ① 양쪽 `Collider`/`IsTrigger`/`Rigidbody(Kinematic 포함)` 조합 → ② `Physics Layer Collision Matrix` → ③ `Transform.position` 직접 대입 vs `Rigidbody.MovePosition`·Collision Detection 모드 순으로 점검 |
| **샌드박스 에이전트가 실행 중 에디터를 못 봄** | 제한된 터미널 샌드박스 환경 때문에 실행 중인 에디터 인스턴스가 가려짐 | 즉시 에디터가 꺼졌다고 단정하지 말고 환경 권한/프로젝트 경로 확인 후 사용자에게 안내 |

---

## 💡 핵심 요약

1. 기본 개발 사이클은 **`set_auto_tick` → C# 수정 → `recompile` 폴링 → 필터 테스트 → 커서 이후 콘솔 에러 0건 확인**으로 표준화합니다.
2. 수치/감각 반복에는 **`[MethodReload]`**, 대량 씬 작업에는 **`script run`(Assets 외부)**, 런타임 확인에는 **`script eval`**을 쓰면 임시 `Debug.Log`와 도메인 리로드 대기를 크게 줄일 수 있습니다.
3. Exit `12`/타임아웃 시에는 **Safe Mode(`compileErrors`)**와 **에디터 모달 다이얼로그**를 가장 먼저 의심하세요.

---

## 🔗 관련 문서

* [← 03. AI 친화적 Unity 아키텍처 & 스킬 라우팅](./03_Unity_Architecture_And_Skill_Pipeline.md)
* [05. 데이터 주도 밸런싱 · 정적 감사 · 성능/출시 파이프라인 →](./05_Data_Balance_Audit_And_Release_Workflow.md)
* [02. Unity 전용 스킬 슬래시 명령어 템플릿](../unity-prompt-notes/01_Templetes/02_Unity_Skill_Slash_Templates.md)
