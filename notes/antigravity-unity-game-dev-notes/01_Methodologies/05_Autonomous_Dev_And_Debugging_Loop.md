[← 이전: 04. AI 친화적 아키텍처 & 스킬](./04_AI_Friendly_Architecture_And_Skills.md) | [목록으로](../README.md) | [07. 주의점 · 트러블슈팅](./07_Cautions_And_Troubleshooting_Playbook.md) | [다음: 06. 데이터 · 감사 · 최적화 · 빌드 & 배포 →](./06_Data_Audit_Optimization_And_Release.md)

---

# 05. 구현 · 자율 검증 · 실시간 디버깅 루프

> **목적:** 코드 구현 단계에서 Antigravity가 `unity-cli`와 `com.unity.pipeline`을 통해 **수정 → 재컴파일 → 필터 테스트 → 런타임 상태 확인(`script eval` / `[MethodReload]`)**을 스스로 완주하도록 만드는 표준 개발 루프와, 추측 없는 디버깅 프롬프트 절차를 정리합니다.

---

## 1. 핵심 자율 개발 루프 (Edit → Recompile → Test → Console Check)

사람이 매번 Unity 에디터 창을 클릭해 컴파일을 기다리고 Test Runner를 여는 대신, Antigravity는 `com.unity.pipeline`의 Editor 서버(포트 `7800-7849`)를 통해 아래 루프를 자동으로 수행합니다.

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
          ├── failed=true ──▶ errors 배열 확인 (내가 짠 코드만 수정, 기존 에러는 사용자 확인)
          │
          ▼ passed
[3. 타깃 테스트 & 콘솔 검증]
  unity command test run --mode editor --filter <TestFixture> [--async-tests true]
  unity command test status --detail failures      # --async-tests 사용 시 실패 결과만 집중 조회
  unity command console get -- --since <cursor> --level error   # 새 에러 0건 확인
```

**표준 에디터 연동 수정 + 검증 프롬프트 예시:**

```text
"프로젝트 경로는 C:\Projects\MyGame 이야.
PlayerHealth.cs의 무적 시간 버그를 수정한 뒤:
1. unity-pipeline으로 스크립트를 재컴파일하고 컴파일 오류가 0건인지 확인해 줘.
2. EditMode 테스트 중 PlayerHealthTests만 필터링해 실행해 줘.
3. 테스트가 통과하면 Play Mode에 진입해 콘솔 에러가 없는지 확인한 뒤 Play Mode를 종료해 줘.
(임시 디버그 로그 코드는 남기지 말고 정리해 줘.)"
```

### 루프 운용 시 핵심 포인트 3가지
1. **비포커스 정지 방지 (`set_auto_tick`):** Unity 창이 백그라운드에 있으면 업데이트와 테스트가 멈추므로 루프 시작 시 `editor set_auto_tick --enabled true`를 켜 두어야 타임아웃을 막습니다.
2. **컴파일 실패 시 테스트 금지:** `script recompile` 직후 Domain Reload 중 일시 연결 끊김은 정상이나, 컴파일이 `failed=true`로 끝나면 이전 어셈블리로 테스트가 돌기 때문에 **컴파일 에러를 먼저 0건으로 만든 뒤** 테스트해야 합니다.
3. **타깃 필터링 & 비동기 테스트:** 매번 전체 테스트를 돌리지 말고 `--filter <FixtureName>`으로 수정한 모듈만 빠르게 검증하고, 긴 PlayMode 테스트는 `--async-tests true` + `test status --detail failures`로 조회합니다. *(Exit Code `2`/`6`/`12` 의미와 Safe Mode 복구는 [07권](./07_Cautions_And_Troubleshooting_Playbook.md) 참고)*

---

## 2. 느린 재컴파일 없이 반복하는 3가지 고속 기법

### 2.1 `[MethodReload]` — Play Mode 유지 상태 실시간 핫패치
전투 타격감, 이동 감속, 데미지 공식처럼 수치·분기 튜닝을 자주 할 때 매번 Play Mode를 끄고 20초씩 도메인 리로드를 기다릴 필요가 없습니다.
* **사전 준비:** Play Mode에 들어가기 **전에** 대상 `public` 메서드(`void` 또는 `IEnumerator`)에 `[MethodReload]`(`using Unity.Pipeline.MethodReload;`) 태그를 붙여 한 번 컴파일해 둡니다. *(실행 도중에 태그를 붙이면 훅이 없어 적용되지 않습니다.)*
* **반복 적용:** 게임을 켠 채로 C# 메서드 본문만 수정한 뒤 즉시 교체합니다.
  * 에디터(Mono): `unity command script.methodreload reload --filename Assets/Scripts/Player.cs` *(대상의 public 멤버만 접근 가능)*
  * 에디터/실기기(IL2CPP 포함, C# 서브셋): `reload_editor` 또는 `reload_player Assets/Scripts/Player.cs`
* 종료 후에는 `script.methodreload status`로 활성 오버라이드를 확인·정리합니다.
* **활용 프롬프트:** `"Play Mode를 끄지 않고 빠르게 수치/로직을 시험할 수 있게 CombatCalculator.CalculateDamage 메서드에 [MethodReload]를 적용해 두고, 내가 OK할 때까지 수정 후 methodreload로 바로 반영해서 동작을 확인해 줘."`

### 2.2 `script run` & `generate-editor-search-query` — 대량 배치 · 에셋 검색 가속
* **`script run` (`Assets/` 외부 Builder 패턴):** 오브젝트 수십 개 배치, 컴포넌트 연결, 에셋 일괄 세팅을 할 때 `Assets/` 안에 에디터 스크립트를 만들면 매번 임포트와 도메인 리로드가 발생합니다.
  * **`Assets/` 외부 경로(`AgentScripts/Build.cs`)**에 정적 진입점(`public static class Build { public static int All() ... }`)을 두고 `unity command script run --file AgentScripts/Build.cs --entry Build.All`로 실행합니다.
  * 인메모리 컴파일(약 2초 내외)로 Domain Reload가 없으며 `--dry-run`으로 사전 컴파일 진단도 가능합니다. *(작업 완료 후 임시 스크립트 정리·보고)*
* **`generate-editor-search-query` (Unity Search 쿼리):** 씬·프리팹을 일일이 열어보지 않고 Search 창 쿼리로 결함 오브젝트를 즉시 검색합니다.
  * **활용 프롬프트:** `"Unity Search 창에서 'MeshCollider를 쓰면서 Convex가 꺼져 있는 프리팹'이나 'Missing Script가 있는 씬 오브젝트'를 찾는 검색 쿼리를 만들고 Search 창을 열어 줘."`

### 2.3 `script eval` — `Debug.Log` 도배 없는 런타임 상태 진단
버그를 잡겠다며 코드 여기저기에 임시 `Debug.Log`를 넣고 재컴파일한 뒤 지우는 패턴은 코드 오염과 시간 낭비의 주범입니다.
* Play Mode(또는 Runtime 포트가 열린 Dev Player `--runtime MyGame`) 중 `unity command script eval`로 객체 좌표, 상태 머신 상태, 타이머 값을 직접 읽어 옵니다.
* 한두 줄을 넘기는 C# 스니펫은 이스케이프 문자열 대신 `AgentScripts/Scratch.cs` 파일로 적어 `script eval --file AgentScripts/Scratch.cs`로 실행합니다. *(인라인 `--code` 스니펫에는 `using` 지시문을 쓰지 않고 전체 네임스페이스 타입명을 적습니다.)*
* **활용 프롬프트:** `"Play Mode 실행 중에 새 테스트 스크립트를 만들지 말고, unity command script eval로 현재 씬의 EnemySpawner 활성 개체 수와 풀 상태를 확인해 줘."`

---

## 3. Play Mode 검증 루프 & 멀티플레이어(`MPPM`) 제어 원칙

### 3.1 "Play Mode 진입 ≠ 실제 실행 증명"
에디터가 포커스를 잃었거나 잠금 상태면 `unity status`는 `playing`이라고 답하면서도 실제로는 **1프레임에서 멈춰 있을 수** 있습니다. 따라서 다음 순서로 검증합니다.
1. `editor set_auto_tick --enabled true` 확인 → `editor.playmode start` 진입
2. 몇 프레임 진행되었는지(`Time.frameCount` / 위치 변화) `script eval`로 확인
3. `capture game_view` 스크린샷은 시각 배치 확인이나 사용자가 요청한 증명일 때만 사용(불필요한 캡처 남발 지양)
4. 검증이 끝나면 `editor.playmode stop`으로 종료

### 3.2 멀티플레이어 Play Mode (`MPPM`) 클론 제어
Unity 6000.3+의 Multiplayer Play Mode(`com.unity.multiplayer.playmode`) 사용 시에는 일반 `editor.playmode start`가 아니라 전용 `list_scenarios` / `start_scenario` / `get_scenario_status` 명령을 사용합니다. 각 가상 플레이어는 `<mainProject>/Library/VP/<vpId>` 경로에 독립된 Pipeline 서버로 뜨므로, `reachable: true` 확인 후 반드시 해당 `projectPath`로 핀을 걸어 테스트를 실행해야 합니다.

---

## 4. 추측 금지형 디버깅 절차 & 복사용 진단 프롬프트

버그 수정 요청 시 **"증상만 던지고 우회 꼼수(`Update` 거리 폴링, 빈 `try-catch`)를 허용하는 것"**을 피하고, 점검 순서와 보고 후 수정 원칙을 프롬프트에 명시하세요.

```text
[1. 3D 충돌 미작동 진단 (`fix-3d-physics-collisions`)]
"Enemy의 OnTriggerEnter가 Player를 감지하지 못해.
추측으로 꼼수(거리 비교 Update 등)를 쓰지 말고 아래 항목을 순서대로 점검해 원인을 찾아줘:
1. 양쪽 Collider / IsTrigger / Rigidbody(Kinematic 포함) 조합
2. Physics Layer Collision Matrix 설정
3. 이동 방식(Transform.position 직접 이동 vs Rigidbody.MovePosition) 및 Collision Detection 모드
원인을 먼저 보고하고, 승인하면 최소 범위로 수정해 줘."

[2. 2D Pixel Perfect 진단 (`configure-2d-pixel-perfect`)]
"URP 2D 픽셀 아트 게임인데 카메라가 움직일 때 타일 경계에 실선이 보이고 스프라이트가 흐릿해.
PixelPerfectCamera 설정, PPU(Pixels Per Unit), 텍스처 Filter Mode/Compression,
Cinemachine Pixel Perfect 확장을 점검해서 원인과 수정안을 알려 줘."

[3. Safe Mode 탈출 프롬프트]
"방금 수정 후 Unity가 Safe Mode로 들어가서 Pipeline 연결이 안 돼.
unity status로 safeMode.compileErrors를 먼저 확인하고,
내가 작성한 코드 오류인지 네가 방금 수정한 오류인지 구분해서 컴파일 오류부터 복구해 줘."
```

*(그 외 에디터 모달 창 블로킹, 샌드박스 미탐지, MCP 스트림 오류 등 상세 진단 트리는 [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)에 모여 있습니다.)*

---

## 🔗 다음 단계

* [← 04. AI 친화적 Unity 아키텍처 & 스킬 라우팅](./04_AI_Friendly_Architecture_And_Skills.md)
* [06. 데이터 밸런싱 · 정적 감사 · 최적화 · 빌드 & 배포 →](./06_Data_Audit_Optimization_And_Release.md)
* [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)
