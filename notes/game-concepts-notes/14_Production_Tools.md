[← 이전: 13. 성능 & 최적화](./13_Performance_Optimization.md) | [라이브러리 홈](./README.md)

---

# 14. 개발 파이프라인 & 도구 (`Production & Tools`) — 17개 개념

> **분야 설명:** 아이디어를 출시 가능한 게임으로 만드는 개발 과정과 도구

---

## 1. 엔진과 도구 (`Engines & Tools`)

### 1.1 게임 엔진의 구조 (`Anatomy of a Game Engine`)
- **난이도:** 입문 | **선수 개념:** 게임 루프
- **핵심 질문:** 렌더러·물리·오디오·입력·스크립팅은 어떤 계층으로 쌓여 있고, 한 프레임 동안 누가 어떤 순서로 일하며, 자체 엔진과 상용 엔진은 무엇을 보고 고를까?

#### 엔진의 계층 구조 (의존은 위에서 아래로만)
- 모든 게임이 공통으로 필요로 하는 창·OS·타이머, 메모리·수학, 에셋 로딩, 입력·오디오·렌더링·물리·UI·스크립팅을 재사용 가능하게 묶은 것이 게임 엔진이다(Jason Gregory, 『Game Engine Architecture』 계층도 단순화).
- **계층 순서(아래 → 위):** `하드웨어 · OS → 플랫폼 추상화 → 코어 시스템 → 리소스 관리 → 서브시스템(렌더링·물리·오디오·애니메이션·입력·UI·네트워킹) → 게임 코드 → 도구`.
- 위층은 아래층을 쓰지만 아래층은 위층을 모른다. 새 플랫폼으로 이식할 때 바뀌는 부분을 **플랫폼 추상화 계층**에 가두면 위층이 영향을 받지 않는다.
- **초기화는 아래층부터, 종료는 역순(위층부터):** 리소스 관리자보다 렌더러가 먼저 꺼져야 이미 해제된 메모리에 접근하지 않는다.

#### 한 프레임 안의 실행 순서
1. **플랫폼·시간:** OS 메시지 처리 및 지난 프레임 시간(`dt`) 측정.
2. **입력:** 장치 상태를 읽어 `Jump` 같은 액션으로 변환.
3. **게임플레이·스크립트:** 액션에 반응해 속도 변경, AI 의사결정.
4. **물리:** 위치 적분, 충돌·트리거 판정 및 콜백 통지(예: Unity는 `FixedUpdate`를 `Update` 전에 0~N회, Unreal은 틱 그룹 분리).
5. **애니메이션:** 상태에 맞는 포즈 계산.
6. **오디오:** 요청된 사운드를 믹서에 전달.
7. **UI:** HUD 텍스트와 레이아웃 갱신.
8. **렌더링·표시:** 보이는 대상을 골라 드로우 콜 제출 후 화면 교체(따라서 화면은 프레임 마지막에 바뀜).

```csharp
// 1) 아래층부터 초기화
Platform.Init(); Memory.Init(); Log.Init();
Resources.Init();
Renderer.Init(); Physics.Init(); Audio.Init(); Input.Init();
var game = new Game("level01");

// 2) 게임 루프 — 8단계
while (!Platform.QuitRequested)
{
    float dt = Time.Tick(); Platform.PumpEvents();
    Input.Poll();
    game.Update(dt);           // 스크립트 · AI
    Physics.Step(dt);          // 고정 스텝 0~N회
    Animation.Update(dt); Audio.Update(); UI.Update();
    Renderer.Render(game.Scene); Platform.Present();
}

// 3) 종료는 거꾸로 — 위층부터
game.Shutdown();
Input.Shutdown(); Audio.Shutdown(); Physics.Shutdown();
Renderer.Shutdown(); Resources.Shutdown();
Log.Shutdown(); Memory.Shutdown(); Platform.Shutdown();
```

#### 런타임 vs 에디터 · 라이브러리/프레임워크/엔진 · 대표 엔진 비교
- **에디터 = 런타임 + 편집 도구:** 출시 빌드에는 도구가 빠지고 런타임과 플랫폼별로 쿠킹(cooking)된 에셋만 들어간다.
- **직접 작성 ↔ 라이브러리 조합 ↔ 프레임워크 ↔ 범용 엔진:** 어느 층까지 직접 만들 것인가의 스펙트럼이며, 게임플레이 코드는 언제나 개발자 몫이다.

| 구분 | Unity | Unreal Engine | Godot |
| :--- | :--- | :--- | :--- |
| **주 스크립팅** | C# | C++, 블루프린트 | GDScript, C#, C++(GDExtension) |
| **오브젝트 모델** | `GameObject` + `Component` | `Actor` + `Component` | `Node` 트리 (씬) |
| **소스 코드** | 코어 비공개 (일부 C# 공개) | 라이선스 동의 후 열람 가능 | 오픈 소스 (MIT) |
| **에디터** | Unity Editor | Unreal Editor | Godot 에디터 (Godot으로 제작) |

- **자체 엔진 vs 기존 엔진 판단:** 자체 엔진에서 가장 과소평가되는 비용은 렌더러가 아니라 **에디터·도구, 에셋 파이프라인, 플랫폼 대응, 문서·교육**이다. 출시 기간이 빠듯하거나 소규모/멀티플랫폼이면 기존 엔진을, 핵심 기술 자체가 차별점이거나 수년간 다작에 재사용할 전문 엔진·도구 팀이 있으면 자체 엔진을 고려한다.

#### 흔한 함정
- “엔진 = 렌더러”라고 착각 / 에디터 전용 기능·원본 에셋 경로에 의존해 출시 빌드에서 깨짐 / 엔진 워크플로와 싸우며 구조 역행 / 스크립트 실행 순서에 기대는 버그 / 아래층(물리)이 위층(특정 게임 클래스)을 직접 참조 / 자체 엔진에서 도구 제작을 나중으로 미룸.

#### 정리
> **한 줄 요약:** “엔진은 아래층 위에 위층을 쌓은 서브시스템의 탑이고, 게임 루프가 매 프레임 그 탑을 한 바퀴 돈다.”

---

### 1.2 게임 개발과 버전 관리 (`Version Control for Games`)
- **난이도:** 입문 | **선수 개념:** 없음
- **핵심 질문:** 수 GB짜리 바이너리 에셋이 섞인 게임 프로젝트에서 코드와 아트를 어떻게 충돌 없이 협업·관리할까?

#### 커밋 · 브랜치 · 3-way 병합
- **커밋(Commit):** 프로젝트 전체의 그 순간 스냅샷 + 작성자·메시지·부모 커밋을 붙인 기록(SHA-1/SHA-256 해시 ID). 되돌리기는 과거를 지우지 않고 옛 내용으로 새 커밋을 만든다.
- **3-way 병합:** 두 브랜치 끝과 공통 조상(merge base)을 줄 단위로 비교해 한쪽만 고친 줄은 자동 채택하고, 양쪽이 같은(또는 맞닿은) 줄을 다르게 고치면 충돌로 표시해 사람이 고른다.

#### 바이너리 충돌 · 잠금(Lock) · Git LFS · Perforce
- `.psd`, `.fbx`, `.uasset` 같은 **바이너리**는 줄 단위 비교가 불가능해 병합할 수 없다. 먼저 고친 사람의 작업이 덮어써져 사라지지 않으려면 편집 전 **잠금(Lock)** 이 필요하다.
- **Git LFS (Large File Storage):** 대용량 파일 원본은 별도 저장소에 두고 Git 히스토리에는 몇 줄짜리 포인터 파일만 커밋한다. 클론 시 모든 과거 버전(예: 200MB × 20버전 = 4GB) 대신 현재 버전(200MB + 포인터)만 받는다.

```text
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a214614ab2935…a5e2ca24d17e2393
size 209715200
```

```gitattributes
# .gitattributes
*.psd filter=lfs diff=lfs merge=lfs -text lockable
*.fbx filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
```

| 비교 항목 | Git (+ LFS) — 분산형 | Perforce (Helix Core) — 중앙집중형 |
| :--- | :--- | :--- |
| **히스토리** | 각자 PC에 전체 복사 (LFS는 받은 버전만) | 서버에만 보관. PC에는 받은 파일만 |
| **잠금** | `git lfs lock` — 서버 지원 필요 | 배타적 체크아웃(`+l`)을 서버가 강제 |
| **일부만 받기** | `sparse-checkout` 등 추가 설정 | 워크스페이스 매핑 기본 지원 |
| **오프라인** | 커밋·로그 확인 가능 | 대부분 서버 연결 필요 |
| **흔한 선택** | 인디·코드 중심 팀, GitHub 호스팅 | 대형 스튜디오, 수 TB 에셋 팀 |

#### `.gitignore` 원칙과 커밋 전 검사 (`pre-commit` hook)
- **무시 목록 원칙:** 사람이 만든 원본과 설정(코드, 씬, `.meta`, `.import`)은 커밋하고, 도구가 다시 만들 수 있는 생성물(`Library/`, `Intermediate/`, `.godot/`, `bin/`, `obj/`, `.vs/`)은 `.gitignore`에 넣어 무시한다.

```csharp
public sealed record StagedFile(string Path, long Size, string Head);

public static class PreCommitCheck
{
    const string LfsHeader = "version https://git-lfs.github.com/spec/v1";
    static readonly string[] LfsTypes = { ".psd", ".fbx", ".wav" };
    public static IEnumerable<string> Run(IEnumerable<StagedFile> files,
        ISet<string> indexPaths, long maxBytes)
    {
        foreach (var f in files)
        {
            string ext = Path.GetExtension(f.Path).ToLowerInvariant();
            // 1) LFS 대상 형식인데 원본이 그대로 들어왔다
            if (LfsTypes.Contains(ext) && f.Head != LfsHeader)
                yield return $"{f.Path}: LFS 포인터가 아닙니다";
            // 2) 그 밖의 파일도 너무 크면 거부
            else if (f.Size > maxBytes)
                yield return $"{f.Path}: {f.Size >> 20} MiB — 너무 큽니다";
            // 3) Unity: Assets/ 아래 파일은 .meta와 짝지어 커밋
            if (f.Path.StartsWith("Assets/") && ext != ".meta"
                && !indexPaths.Contains(f.Path + ".meta"))
                yield return $"{f.Path}: 짝이 되는 .meta가 없습니다";
        }
    }
}
```

#### 팀 워크플로 & 흔한 함정
- **하루 흐름:** 받기(`git pull` / `p4 sync`) → 바이너리 잠그기(`git lfs lock` / `p4 edit`) → 작게 자주 커밋 → 올리고 잠금 풀기(`git push` → `git lfs unlock`) → CI 자동 빌드 확인.
- **함정:** Unity `.meta` 누락(GUID 재생성으로 참조 “Missing”) / `Library/`·`Intermediate/`·`.godot/` 커밋 / LFS를 나중에 켜서 이미 커밋된 큰 파일이 히스토리에 남음(`git lfs migrate import` 필요) / 잠근 채 퇴근 / 씬·프리팹 동시 편집 / 오래 사는 브랜치.

#### 정리
> **한 줄 요약:** “코드는 합치고, 바이너리는 잠그고, 다시 만들 수 있는 것은 넣지 않는다.”

---

### 1.3 브랜치와 셀프 Pull Request (`Branches & Self Pull Requests`)
- **난이도:** 입문 | **선수 개념:** 게임 개발과 버전 관리
- **핵심 질문:** 혼자 개발할 때도 왜 `main`을 보호하고 브랜치 → Pull Request → 셀프 리뷰 → 병합 순서를 밟아야 할까?

#### 목표와 한 바퀴 워크플로
- **목표:** `main = 언제든 빌드·출시할 수 있는 상태`. 미완성 기능을 `main`에 직접 커밋하면 급한 버그 패치만 따로 내보낼 수 없게 된다.
- **한 바퀴 순서:**
  1. `main` 최신화(`Fetch origin → Pull origin`) 후 새 브랜치 생성(`feature/jump-tuning`, `fix/…`).
  2. 브랜치에서 커밋 및 `Publish branch` / `Push origin`.
  3. PR 열기 (`Create Pull Request`, 미완성이면 `Draft`). PR 설명에는 무엇을/왜/확인 체크리스트를 작성한다.
  4. **셀프 리뷰:** `Files changed`에서 리뷰어 눈으로 줄 단위 확인(범위 밖 변경, 디버그 코드, 경계 조건, 불필요한 파일 점검). 작성자는 자기 PR을 `Approve`할 수 없으므로 `Comment`로 리뷰 후 수정 커밋·`Resolve conversation`.
  5. **병합 및 정리:** `Squash and merge` 등 팀 규칙으로 병합 → GitHub 브랜치 삭제 → PC에서 `main`으로 전환해 `Pull origin` → 로컬 작업 브랜치 삭제.

```csharp
// 플레이어 조작 수치 — 실습 내내 이 파일을 고친다
public static class PlayerConfig
{
    public const float MoveSpeed = 6.0f;   // m/s
    public const float JumpHeight = 3.0f;  // m
    public const int MaxHp = 100;
}
```

```markdown
## 무엇을
점프 높이를 2.5 m에서 3.0 m로 올림

## 왜
1-2 스테이지 발판(높이 2.8 m)에 올라갈 수 없었음

## 확인한 것
- [x] 1-2 스테이지 발판에 올라감
- [ ] 천장이 낮은 방에서 머리가 끼지 않는지
```

#### `main` 브랜치 보호 규칙 (혼자일 때)
- GitHub Free에서는 공개 저장소에만 보호 규칙이 적용된다.
- 권장 설정: `Require a pull request before merging` 켜기, **`Require approvals`는 혼자라면 끄기**(작성자가 자기 PR을 승인할 수 없어 영영 병합이 막힘), `Require conversation resolution before merging` 켜기, `Do not allow bypassing the above settings` 켜기.

#### 병합 방식과 충돌 해결
- **병합 방식 3종:** `Create a merge commit`(히스토리 그래프 보존) / `Squash and merge`(혼자일 때 추천: `main` 한 줄 = PR 하나 = 기능 하나로 읽기 쉽고 `Revert` 용이) / `Rebase and merge`.
- **충돌 해결:** 두 PR이 같은 줄을 고쳐 충돌이 나면 `Resolve conflicts`(또는 Desktop에서 `Branch › Update from main`) 후 `<<<<<<<`, `=======`, `>>>>>>>` 표시줄 세 개를 모두 지우고 올바른 코드 한 벌만 남긴 뒤 **반드시 로컬 빌드**로 확인한다.

#### 흔한 함정
- `main`에서 실수로 작업 시작 / 혼자이면서 `Require approvals` 활성화 / 병합 후 `PC main`을 `Pull`하지 않고 옛 `main`에서 새 브랜치 생성 / 스쿼시 병합된 옛 브랜치에 계속 커밋 / PR 하나에 여러 기능 묶기.

#### 정리
> **한 줄 요약:** “main에는 직접 쓰지 않는다. 브랜치에서 만들고, PR에서 다시 읽고, 합친 뒤에는 받아 온다.”

---

### 1.4 브랜치로 2인 이상 협업하기 (`Team Branching & Code Review`)
- **난이도:** 입문 | **선수 개념:** 브랜치와 셀프 Pull Request
- **핵심 질문:** 2인 이상이 하나의 저장소를 나눠 쓸 때, 서로의 PR을 어떻게 리뷰·승인하고, 의미 충돌과 바이너리 충돌을 어떻게 막을까?

#### 팀 보호 규칙과 협업 한 바퀴
- 저장소 주인이 `Settings › Collaborators`로 동료를 초대하고(초대 수락 후 `Clone`), `main` 보호 규칙에 **`Require approvals (1명)`** 과 **`Dismiss stale pull request approvals when new commits are pushed`** 를 켠다(승인 뒤 몰래 바뀐 코드가 들어가는 것을 방지).
- 각자 최신 `main`에서 브랜치(`feature/12-double-jump` 등)를 파고 PR을 연 뒤 상대를 `Reviewers`로 지정한다.

#### 리뷰 유형과 좋은 리뷰 코멘트
- `Comment`(의견만, 병합 열지 못함) / `Approve`(승인) / `Request changes`(다시 승인받을 때까지 병합 차단).
- 수정 커밋을 올리면 리뷰어 옆 `↻ Re-request review`를 눌러 다시 요청한다.
- 좋은 코멘트는 무엇이·왜 문제인지 구체적으로 쓰고, 취향 지적은 `nit:`을 붙이며, 작은 수정은 `Add a suggestion`을 활용한다.

#### 의미 충돌(Semantic Conflict)과 `Update from main`
- **의미 충돌:** A가 `JumpHeight`를 `JumpHeightMeters`로 바꾸어 PR #1을 병합했고, B가 새 파일에서 옛 이름 `JumpHeight`를 써서 PR #2를 열면 **서로 다른 줄·다른 파일이라 Git은 충돌을 못 잡지만 합치면 빌드가 깨진다**.
- **예방:** `main`이 앞서 나갔으면 병합 전에 내 브랜치에서 `Update from main` → PC에서 빌드·실행 확인 → `Push origin` → 승인/병합한다.

#### 같은 줄 충돌 해결과 게임 에셋 보호
- 같은 줄을 두 PR이 고쳤을 때는 **나중 PR의 작성자**가 `Update from main` 후 대화로 최종 값을 합의해(또는 `BossRushMaxHp`처럼 제3의 해법으로) 해결하고, `Dismiss stale`로 풀린 승인을 `Re-request review`로 다시 받는다.

```text
public static class PlayerConfig
{
    public const float JumpHeight = 2.5f;  // m
<<<<<<< HEAD
    public const int MaxHp = 150;   // B: 보스 러시용
=======
    public const int MaxHp = 120;   // A: 1스테이지가 너무 어려움
>>>>>>> main
}
```

- **씬·프리팹·바이너리 충돌 방지:** `.unity` 씬이나 `.prefab`은 담당자를 나누고, `.psd`·`.fbx` 등 바이너리는 Git LFS 잠금을 사용한다.

```bash
git lfs track "*.psd" --lockable   # 처음 한 번: 잠글 수 있게 표시
git lfs lock Art/Hero.psd          # 내가 고치는 중
git lfs locks                      # 누가 무엇을 잠갔나
git lfs unlock Art/Hero.psd        # push한 뒤 풀기
```

#### 흔한 함정
- 오래 사는 브랜치(충돌/의미 충돌 눈덩이) / `Dismiss stale` 끄기 / 말없이 남의 브랜치에 커밋 / 리뷰 미루기 / diff를 읽지 않고 `Approve` 도장 찍기 / 작업 시작 전 `Fetch & Pull` 누락.

#### 정리
> **한 줄 요약:** “각자 브랜치에서 만들고, 서로 읽고 승인하고, 최신 main과 합쳐 본 뒤에 넣는다.”

---

## 2. 3인 협동 실습: C# 콘솔 게임 (`3-Person Co-op Lab: C# Console Game` — 6단계)

### 2.1 3인 협동 실습 개요와 저장소 준비 (`Co-op Lab: Overview & Repository Setup`)
- **난이도:** 입문 | **선수 개념:** 브랜치로 2인 이상 협업하기
- **핵심 질문:** 기획·엔진·시스템 세 역할이 하나의 GitHub 저장소에서 리뷰 순환과 보호 규칙을 세팅해 충돌 없이 협동하려면 어떻게 준비해야 할까?

#### 콘솔 엔진 구조와 3인 역할 · 리뷰 순환
- **콘솔 엔진:** `while (true)` 안에서 `입력 → 갱신(Update) → 렌더링(Render) → 대기`를 돌며, 빈칸(`abstract` 메서드)은 시스템 담당이, 채울 규칙은 기획 담당이 정한다.
- **리뷰 순환 (삼각형 — `CODEOWNERS`로 강제):**
  - **기획 담당 (`planner`):** 토론 진행·기록, `design/README.md`(기본 규칙·최종 목표) + SVG 2장 → **엔진 담당이 리뷰**(콘솔 엔진으로 구현 가능한가).
  - **엔진 담당 (`engine-dev`):** `ConsoleEngine`(`GameBase`, `Screen`), `README` 5분 가이드, XML 주석, `docs/engine-guide.md`, `CHANGELOG.md`, 저장소 주인 → **시스템 담당이 리뷰**(API와 문서가 쓰기 편한가).
  - **시스템 담당 (`system-dev`):** `docs/system-plan.md`, `DodgeGame`, 이슈 템플릿/라벨/마일스톤/보드 → **기획 담당이 리뷰**(기획서 규칙·목표대로인가).
  - **공통 문서(`docs/devlog/`, `decisions/`, `retro/`, `report.md`, `.github/`):** 셋 중 누구든 1명 리뷰.

#### 솔루션 구성 및 저장소 규칙 파일 세팅
- **솔루션 구조 (`ConsoleEngineCoop`):** `ConsoleEngine`(클래스 라이브러리) + `DodgeGame`(콘솔 앱, 시작 프로젝트, `ConsoleEngine` **프로젝트 참조** — DLL 복사 금지). `VisualStudio` `.gitignore`로 `.vs/`, `bin/`, `obj/` 제외, 무료 계정 보호 규칙을 위해 공개 저장소로 게시 후 두 동료 초대(쓰기 권한 부여).

```text
솔루션 'ConsoleEngineCoop' (2개 프로젝트)
├─ ConsoleEngine        ← 클래스 라이브러리 (엔진)
│   └─ 종속성
│
└─ DodgeGame            ← 콘솔 앱 (게임, 시작 프로젝트)
    ├─ 종속성
    │   └─ 프로젝트
    │       └─ ConsoleEngine
    └─ Program.cs
```

- **`.github/CODEOWNERS`:** 마지막으로 일치하는 줄이 이기므로 넓은 규칙(`*`)을 맨 위에, 구체 경로를 아래에 적고 **모든 줄에 2명 이상**(작성자 외 리뷰어)을 적는다.

```text
# 경로                  주 담당     리뷰 담당
*                       @planner @engine-dev @system-dev
/design/                @planner @engine-dev
/ConsoleEngine/         @engine-dev @system-dev
/DodgeGame/             @system-dev @planner
/docs/                  @planner @engine-dev @system-dev
/docs/engine-guide.md   @engine-dev @system-dev
/docs/system-plan.md    @system-dev @planner
/README.md              @engine-dev @system-dev
/CHANGELOG.md           @engine-dev @system-dev
```

- **이슈·PR 템플릿 (`.github/ISSUE_TEMPLATE/bug_report.md`, `feature_request.md`, `.github/pull_request_template.md`):**

```yaml
---
name: 버그 리포트
about: 엔진이나 게임이 기대와 다르게 동작할 때
title: "[버그] "
labels: bug
---

## 재현 단계
1.
2.

## 기대 결과

## 실제 결과

## 환경
- 엔진 버전:
- 터미널: Windows Terminal / 콘솔 호스트
```

```markdown
## 무엇을

## 왜 (기획서 규칙 번호)

## 확인한 것
- [ ] Ctrl+F5로 실행해 봤다
- [ ] 관련 문서(기획서·계획문서·README·CHANGELOG)를 함께 고쳤다

## 관련 이슈
Closes #
```

#### `main` 보호 규칙 6가지 & 라벨·마일스톤
- **보호 규칙 6가지:** ① `Require a pull request before merging`, ② `Require approvals (1)`, ③ `Dismiss stale pull request approvals...`, ④ `Require review from Code Owners`, ⑤ `Require conversation resolution before merging`, ⑥ `Do not allow bypassing the above settings`.
- **라벨(무엇) & 마일스톤(언제):** 기본(`bug`, `enhancement`, `question`) + 추가(`design`, `engine`, `game`, `docs`), 마일스톤 5개(`기획 v1.0`, `엔진 v0.1`, `게임 v0.1 움직이기`, `게임 v0.2 장애물·충돌`, `게임 v1.0 완성`).

#### 흔한 함정
- `CODEOWNERS` 오너가 1명뿐이라 병합 불가 / `*` 줄을 맨 아래에 두어 리뷰 순환 무력화 / 초대 수락 전이라 `CODEOWNERS` 오류 / 비공개 무료 저장소 / `.gitignore` 누락 / DLL 복사 참조 / `.github` 폴더명 오타.

#### 정리
> **한 줄 요약:** “한 주소에서 각자 브랜치로 만들고, 정해진 사람의 리뷰를 통과한 것만 main에 합친다.”

---

### 2.2 기획 담당: 주제 토론과 기획설계문서 (`Design Role: Topic Discussion & Game Design Document`)
- **난이도:** 입문 | **선수 개념:** 3인 협동 실습 개요와 저장소 준비
- **핵심 질문:** 세 사람의 머릿속에서 각기 다른 게임을 어떻게 한 장의 검증 가능한 기획설계문서(Markdown + SVG)로 고정할까?

#### 자유 토론과 점 투표 (1회차, 약 40분)
- **고정 조건:** Windows · C# 콘솔 앱 · 키보드 / 입력·갱신·렌더링만(사운드·네트워크·마우스·색 없음) / 2주 7번 모임.
- **절차:** ① 조용히 쓰기(5분, 1인 3개) → ② 돌아가며 발표(15분, 비판 금지·덧붙이기) → ③ 고정 조건으로 거르기(취향이 아닌 조건으로 탈락) → ④ 점 투표(1인 3표, 기획 담당도 동일하게 3표) → ⑤ 한 문장 소개 + 최종 목표 한 줄 합의 후 이슈 #1 오픈.

#### 기획설계문서 (`design/README.md`) + SVG 직접 작성
- **Docs as Code (Markdown + SVG):** `.docx`와 달리 텍스트라 GitHub PR `Files changed`에서 줄 단위 리뷰가 가능하다.
- **필수 항목:** **최종 목표**(언제 이기는지 숫자로 명확히, 예: 60초 버티면 `CLEAR`)와 **번호 붙은 기본 규칙**(숫자—칸·초·개수—와 실제 화면 글자/키 `@`, `*`, `←/→`, `R`, `Esc` 명시). 동료가 플레이해서 “지켜졌다 / 아니다”를 판정할 수 있어야 한다.

```markdown
# 피하기 게임 — 기획설계문서 (v1.0)

> 플랫폼: Windows · C# 콘솔 앱 · 키보드 (이 실습에서 고정)

## 1. 한 줄 소개
위에서 떨어지는 돌을 좌우로 피하며 60초를 버티는 게임.

## 2. 최종 목표
돌에 한 번도 맞지 않고 **60초**를 버티면 승리(CLEAR).

## 3. 기본 규칙
1. 화면은 가로 30칸 × 세로 20칸. 플레이어 `@`는 맨 아래 줄 가운데에서 시작한다.
2. ←/→ 키를 누를 때마다 한 칸 움직인다. 누르고 있으면 키 반복으로 계속 움직인다. 화면 밖으로는 나갈 수 없다.
3. 돌 `*`은 0.3초마다 맨 윗줄의 무작위 칸에 하나 생겨 초당 10칸 떨어진다.
4. 돌이 `@`와 같은 칸에 닿으면 패배(GAME OVER).
5. 버틴 시간을 맨 윗줄에 `시간 12 / 60초`처럼 표시하고, 60초를 채우면 승리(CLEAR).
6. 끝난 화면(GAME OVER·CLEAR)에서 R은 처음부터 다시. Esc는 언제든 게임을 끈다.
```

- **SVG 직접 쓰기 (`screen-layout.svg`, `game-flow.svg`):** `xmlns` 필수, 다크 모드 가독성을 위해 맨 앞에 흰 배경(`<rect width="100%" height="100%" fill="#ffffff"/>`) 배치, 일반 글꼴(`monospace`, `sans-serif`) 사용. 직접 쓰면 PR diff에서 바뀐 한 단어(“60초”)만 깔끔하게 보인다.

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     width="640" height="368" viewBox="0 0 640 368">
  <rect width="100%" height="100%" fill="#ffffff"/>
  <!-- 게임 화면: 30×20칸, 한 칸 16px -->
  <rect x="16" y="16" width="480" height="320" fill="none" stroke="#333333"/>
  <line x1="16" y1="32" x2="496" y2="32" stroke="#999999"/>
  <g font-family="monospace" font-size="14">
    <text x="20" y="29">시간 12 / 60초</text>
    <text x="256" y="173" text-anchor="middle">게임 오버 — R: 다시</text>
  </g>
  <g font-family="monospace" font-size="16" text-anchor="middle">
    <text x="88" y="78">*</text>
    <text x="264" y="332">@</text>
  </g>
</svg>
```

#### PR #3 리뷰 반영과 이후 역할
- PR #3 → 엔진 담당의 기술 검토(변경 요청 2건: 최종 목표 숫자화, “누르고 있는 동안” → “키 반복으로 계속”) 반영 → `Re-request review` → 승인·병합(v1.0 확정). 이후 기획 문서는 시스템 PR(#5, #7, #12, #13) 리뷰 및 12-15 인수 확인의 기준이 되며, 한글 폭 밀림 이슈(#9) 때는 PR #11(`v1.1`, ASCII 문구)로 변경 이력을 남긴다.

#### 흔한 함정
- 투명 배경 SVG / `xmlns` 누락 / 웹 글꼴·`<script>` 사용 / 경로 대소문자 오타 / 숫자 없는 모호한 규칙·목표 / 합의 없이 규칙 추가 / 승인 뒤 수정 커밋.

#### 정리
> **한 줄 요약:** 셋이 토론으로 주제를 정하고, 기획 담당이 숫자·화면 글자·SVG로 검증 가능한 기획설계문서를 써서 엔진 담당 리뷰로 확정한다.

---

### 2.3 엔진 담당: 게임 루프 엔진과 사용 문서 (`Engine Role: Game Loop Engine & Docs`)
- **난이도:** 입문 | **선수 개념:** ① 기획 담당: 주제 토론과 기획설계문서, 추상 클래스
- **핵심 질문:** 입력 대기 없이 도는 콘솔 게임 루프와 깜빡임 없는 버퍼 렌더링을 추상 클래스로 설계하고, 코드보다 먼저 계약 문서로 협업하는 법은?

#### 핵심 메커니즘: 비차단 입력 · 게임 루프 · 버퍼 렌더링
- **기다리지 않는 입력:** `Console.ReadKey()`는 키 입력까지 멈추지만, `while (Console.KeyAvailable) Input(Console.ReadKey(true).Key);`는 쌓인 키를 즉시 모두 꺼낸다.
- **버퍼 렌더링 (더블 버퍼링 발상, ADR 0001):** 매 프레임 `Console.Clear()` 후 줄마다 `Write`하면 빈 화면이 보여 깜빡인다. `char[,]` 버퍼에 먼저 그린 뒤 `Console.SetCursorPosition(0, 0)`으로 커서를 옮기고 `StringBuilder`로 한 번에 `Console.Write`한다.
- **할리우드 원칙 (`abstract class GameBase`):** 엔진이 루프를 돌리고 `protected abstract` 메서드(`Input`, `Update`, `Render`)를 호출하며, 상속받는 게임이 빈칸을 채운다.

#### 작업 순서: README 계약(Draft PR #4) → 구현 → 문서 → 태그
1. **README 계약부터 (Draft PR #4):** 엔진 코드보다 먼저 `README.md`에 5분 시작 가이드(최소 실행 예제)를 작성해 Draft PR을 열어 시스템 담당이 엔진을 기다리지 않고 설계를 시작하게 한다. (예제는 반드시 실제 실행 확인!)
2. **`GameBase.cs` & `Screen.cs` 구현:**

```csharp
using System.Diagnostics;

namespace ConsoleEngine;

/// <summary>콘솔 게임의 뼈대. 상속해서 Input·Update·Render를 채운다.</summary>
public abstract class GameBase
{
    private readonly Screen _screen;
    private readonly int _frameMs;
    private bool _quitRequested;

    protected GameBase(int width, int height, int framesPerSecond = 20)
    {
        _screen = new Screen(width, height);
        _frameMs = 1000 / framesPerSecond;
    }

    public void Run()
    {
        Console.CursorVisible = false;
        Console.Clear();
        var watch = new Stopwatch();
        float deltaTime = _frameMs / 1000f;      // 고정 프레임 시간(초)
        while (true)
        {
            watch.Restart();
            while (Console.KeyAvailable)           // ① 입력: 쌓인 키를 모두
                Input(Console.ReadKey(true).Key);
            if (_quitRequested) break;
            Update(deltaTime);                     // ② 갱신
            _screen.Clear();                       // ③ 렌더링
            Render(_screen);
            _screen.Present();
            int wait = _frameMs - (int)watch.ElapsedMilliseconds;
            if (wait > 0) Thread.Sleep(wait);      // 프레임 속도 맞추기
        }
        Console.CursorVisible = true;
    }

    protected void Quit() { _quitRequested = true; }

    /// <summary>키가 눌릴 때마다 엔진이 부른다. 한 프레임에 여러 번 올 수 있다.</summary>
    /// <param name="key">눌린 키. 예: ConsoleKey.LeftArrow</param>
    protected abstract void Input(ConsoleKey key);

    /// <summary>매 프레임 한 번. 게임 상태(위치·점수·충돌)를 바꾼다.</summary>
    /// <param name="deltaTime">한 프레임의 시간(초). 기본 0.05</param>
    protected abstract void Update(float deltaTime);

    /// <summary>매 프레임 한 번. 지금 상태를 screen에 그린다.</summary>
    /// <param name="screen">이번 프레임의 화면 버퍼</param>
    protected abstract void Render(Screen screen);
}
```

```csharp
using System.Text;

namespace ConsoleEngine;

/// <summary>한 프레임을 그려 두는 문자 버퍼. Present 때 한 번에 출력한다.</summary>
public class Screen
{
    public readonly int Width;
    public readonly int Height;
    private readonly char[,] _cells;
    private readonly StringBuilder _frame = new StringBuilder();

    public Screen(int width, int height)
    {
        Width = width;
        Height = height;
        _cells = new char[height, width];
    }

    public void Clear()
    {
        for (int y = 0; y < Height; y++)
            for (int x = 0; x < Width; x++)
                _cells[y, x] = ' ';
    }

    public void Draw(int x, int y, char c)
    {
        if (x < 0 || x >= Width || y < 0 || y >= Height) return;  // 화면 밖은 무시
        _cells[y, x] = c;
    }

    internal void Present()
    {
        _frame.Clear();
        for (int y = 0; y < Height; y++)
        {
            for (int x = 0; x < Width; x++) _frame.Append(_cells[y, x]);
            _frame.Append('\n');
        }
        Console.SetCursorPosition(0, 0);   // 지우지 않고 덮어써서 깜빡임 방지
        Console.Write(_frame.ToString());
    }
}
```

3. **XML 주석(`///`) + `docs/engine-guide.md` + `CHANGELOG.md` (SemVer `v0.1.0` → `v0.2.0`):** XML 주석은 IntelliSense에 호출 시점과 인자 의미를 보여 주며, `engine-guide.md`는 루프 순서·좌표계`(0,0)`·프레임 속도·입력 규칙·제약(ASCII만 지원 등)을 담는다. 이후 기능 요청 `#6`(`DrawText`)을 PR `#8`로 추가해 `v0.2.0`, 버그 `#9`(한글 폭)를 문서 PR `#10` + ADR 0002로 정리한다.

#### 흔한 함정 (C# 상속 오류)
- `CS0534`: 추상 멤버(`Render` 등) 하나 빠뜨림 / `CS0144`: `abstract class GameBase`를 직접 `new` / `CS0507`: `protected` 메서드를 `public override`로 변경 시도 / `CS1503`: 문서 예제를 실행 안 해 `Draw(..., "@")`처럼 `char` 대신 `string` 작성.

#### 정리
> **한 줄 요약:** “엔진은 고리를 돌리고 빈칸을 비워 둔다. 쓰는 법은 코드보다 먼저, 코드와 함께 문서로 넘긴다.”

---

### 2.4 시스템 담당: 시스템 계획문서와 게임 구현 (`System Role: System Plan & Game Implementation`)
- **난이도:** 입문 | **선수 개념:** ② 엔진 담당: 게임 루프 엔진과 사용 문서
- **핵심 질문:** 기획설계문서를 어떻게 시스템 계획문서(규칙 ↔ 구현 대응표)로 옮기고, 엔진의 빈칸을 채우며, 이슈 트래킹으로 엔진 담당과 소통할까?

#### 시스템 계획문서 (`docs/system-plan.md`)와 규칙 ↔ 구현 대응표
- 기획서와 코드 사이를 머릿속에만 두면 숫자(`30`, `0.3`, `60`)가 흩어지고 리뷰어가 규칙을 찾기 어렵다.
- **계획문서 7절:** ① 클래스 목록(`DodgeGame`, `Rock`, `GameState` enum) → ② 상수(기획서 숫자는 여기 한 곳에만) → ③ 상태와 데이터 → ④ 한 프레임에 하는 일(`Input`, `Update`, `Render`) → **⑤ 규칙 ↔ 구현 대응표**(기획 규칙 | 구현 위치 | 확인 방법) → ⑥ 엔진에 필요한 것(이슈 `#6` 연결) → ⑦ 작업 순서(마일스톤).
- 코딩 전 `README`, IntelliSense XML 주석, `docs/engine-guide.md`를 확인한다.

#### 이슈 트래킹과 엔진 업데이트 반영
- **문제 4갈래:** 내 게임 코드 문제 → 내 브랜치에서 수정 / 엔진에 없는 기능 → 기능 요청 이슈(`#6 DrawText`, `engine`, `enhancement`) / 엔진 버그 → 재현 단계·기대·실제·환경(엔진 버전)을 적은 버그 리포트(`#9`, `engine`, `bug`) / 애매한 기획 → 질문 후 계획문서/기획서 반영.
- 엔진 PR(`#8`)이 병합되어도 내 브랜치에는 없으므로 `main`에서 `Pull origin` → `CHANGELOG.md` 확인 → `Update from main` 후 사용한다.
- **Projects 보드 & `Closes #N`:** 보드(`Todo → In Progress → Done`)로 상태를 공유하고, PR 본문에 `Closes #N`을 쓰면 `main` 병합 시 자동 종료된다(`Refs #9`는 연결만 함).

#### `GameState` enum과 `DodgeGame` v1.0 구현
- `GameOver`와 `Clear`를 `bool` 두 개로 두면 모순 상태가 생기므로 `enum GameState { Playing, GameOver, Clear }`로 배타적 상태를 표현한다.
- 목록에서 원소를 제거할 때는 인덱스 당겨짐을 피하기 위해 뒤에서부터 순회한다(`for (int i = _rocks.Count - 1; i >= 0; i--)`).

```csharp
enum GameState { Playing, GameOver, Clear }

class Rock
{
    public int X;
    public float Y;   // 칸 사이도 움직이게

    public Rock(int x) { X = x; }
}
```

```csharp
private const float SpawnInterval = 0.3f;   // 규칙 3
private const float RockSpeed = 10f;
private const float GoalSeconds = 60f;      // 최종 목표

private readonly List<Rock> _rocks = new List<Rock>();
private int _playerX = Width / 2;
private float _spawnTimer;
private float _time;
private GameState _state = GameState.Playing;

protected override void Update(float deltaTime)
{
    if (_state != GameState.Playing) return;
    _time += deltaTime;
    if (_time >= GoalSeconds)
    {
        _state = GameState.Clear;
        return;
    }
    _spawnTimer -= deltaTime;
    if (_spawnTimer <= 0f)
    {
        _rocks.Add(new Rock(Random.Shared.Next(Width)));
        _spawnTimer = SpawnInterval;
    }
    for (int i = _rocks.Count - 1; i >= 0; i--)
    {
        Rock rock = _rocks[i];
        rock.Y += RockSpeed * deltaTime;             // 초당 10칸
        if ((int)rock.Y == Height - 1 && rock.X == _playerX)
            _state = GameState.GameOver;              // 규칙 4
        if (rock.Y >= Height) _rocks.RemoveAt(i);
    }
}

protected override void Input(ConsoleKey key)
{
    if (key == ConsoleKey.Escape) Quit();
    if (_state != GameState.Playing)
    {
        if (key == ConsoleKey.R) Restart();
        return;
    }
    if (key == ConsoleKey.LeftArrow && _playerX > 0) _playerX--;
    if (key == ConsoleKey.RightArrow && _playerX < Width - 1)
        _playerX++;
}

private void Restart()
{
    _rocks.Clear();
    _playerX = Width / 2;
    _spawnTimer = 0f;
    _time = 0f;
    _state = GameState.Playing;
}
```

#### 흔한 함정
- 게임 코드에서 `Console.ReadKey()` 호출(루프 전체 정지) / `ConsoleEngine/` 직접 수정 / 기획서 숫자 하드코딩 분산 / 기획서와 다르게 임의로 문구 수정 / 엔진 업데이트 안 받고 새 API 사용(`CS1061`) / 재현 불가 버그 리포트.

#### 정리
> **한 줄 요약:** 기획설계문서를 규칙 ↔ 구현 대응표로 옮겨 검증 가능하게 만들고, `GameBase`의 빈칸을 채우며, 엔진 변경은 이슈와 `Closes #N`으로 주고받는다.

---

### 2.5 통합: 리뷰를 통과해야 main에 들어간다 (`Integration: Review Before Merge`)
- **난이도:** 입문 | **선수 개념:** ③ 시스템 담당, 브랜치로 2인 이상 협업하기
- **핵심 질문:** 세 사람이 만든 PR을 어떤 순서와 절차로 리뷰·충돌 해결·병합해 항상 빌드되고 기획서와 일치하는 `main`을 유지할까?

#### `CODEOWNERS` 승인과 변경 요청 처리 한 바퀴
- **엉뚱한 승인은 세지 않음:** `DodgeGame/`만 고친 PR `#13`을 엔진 담당이 승인해도 `CODEOWNERS`상 오너(`@system-dev`, `@planner`) 중 작성자 외 `@planner`의 승인이 없으면 병합이 막힌다.
- **리뷰 → 반영 → 다시 요청 흐름 (PR #13 사례):**
  1. 기획 담당이 대응표 6번으로 실행 확인 중 `CLEAR` 화면에서 `R`이 안 먹는 버그 발견 → 줄 코멘트 + `Request changes`.
  2. 시스템 담당이 `if (_state == GameState.GameOver && key == ConsoleKey.R)`을 `if (_state != GameState.Playing)`으로 고쳐 같은 브랜치에 커밋·push.
  3. 코멘트에 답글(수정한 커밋 언급) 후 **`↻ Re-request review`** 클릭(push만으로는 변경 요청 상태가 풀리지 않음).
  4. 기획 담당 `Approve` → `Resolve conversation` → `Merge` → `Delete branch` → 셋 다 `main` `Pull origin`.

#### 병합 순서와 의존 · `main` 따라잡기 · 충돌 해결
- **병합 순서 (기대는 쪽이 나중):** `#4(GameBase) → #7(이동)`, `#4 → #8(DrawText) → #13(v1.0)`, `#11(기획서 v1.1 ASCII) → #13`. 의존이 남아 있으면 Draft로 두고 PR 설명에 `먼저 병합: #8, #11`을 명시한다.
- **`main` 따라잡기는 리뷰 요청 전에:** 승인 뒤 `Update from main`을 하면 `Dismiss stale` 규칙 때문에 승인이 풀려 두 번 리뷰받아야 한다. 리뷰 요청 전에 `Pull origin → Update from main → 로컬 빌드 확인 → Push`를 끝낸다.
- **README.md 충돌 해결 (`#3` vs `#4`):** Desktop의 “Use the modified file from …”을 누르면 한쪽 절이 통째로 날아간다. 에디터에서 표시줄 세 개(`<<<<<<<`, `=======`, `>>>>>>>`)를 지우고 **두 사람의 절을 모두 살린 뒤** `Continue merge` → `Push` → `Re-request review`.

#### 병합 방식 통일과 최종 인수 확인 (`game-v1.0.0`)
- 팀에서 하나로 통일(이 실습은 `Create a merge commit`으로 브랜치→병합 그래프 보존, 주인이 설정에서 다른 방식 비활성화 가능).
- **최종 통합 확인 (7회차):** 셋 다 `main` 최신 Pull → 경고 0·오류 0 빌드 → 기획 담당이 기획서 v1.1 규칙 1–6과 최종 목표를 대응표 확인 방법대로 하나씩 검증 → 통과 시 `game-v1.0.0` 태그 생성(엔진 태그 `v0.1.0`/`v0.2.0`과 구분).

#### 흔한 함정
- 급하다고 `Do not allow bypassing` 우회 끄기 / 충돌을 한쪽 파일 통째로 선택해 해결 / 엉뚱한 리뷰어에게 승인 요청 / 고치고 말없이 `Re-request review` 생략 / 의존 PR보다 먼저 병합 / 확인용 임시 코드(`GoalSeconds = 5f`)를 함께 커밋.

#### 정리
> **한 줄 요약:** “각자 브랜치에서 만들고, 정해진 사람이 읽고 승인한 것만 main에 — 마지막엔 기획서로 확인한다.”

---

### 2.6 과정 기록과 회고 (`Devlog, Decisions & Retrospective`)
- **난이도:** 입문 | **선수 개념:** ④ 통합: 리뷰를 통과해야 main에 들어간다
- **핵심 질문:** 코드가 말해 주지 않는 “왜 그 결정을 했고, 그날 무엇에 막혔으며, 다음엔 어떻게 일할지”를 어떻게 저장소 안에 남길까?

#### 질문마다 답이 사는 곳
- 커밋(“무엇을 바꿨나”) · PR(“왜·어떻게 확인했고 리뷰에서 무엇이 바뀌었나”) · 이슈(“무슨 문제였고 어떻게 결론 났나”) · **일지**(“그날의 흐름”) · **ADR**(“돌이키기 어려운 결정의 이유”) · **회고**(“다음엔 어떻게 일할까”).

#### ① 3줄 개발 일지 (`docs/devlog/YYYY-MM-DD-{role}.md`)
- 작업 끝내기 전 5분, **한 일 · 막힌 것 · 다음 할 일** 3줄을 이슈·PR 번호와 함께 적는다.
- 파일 이름에 역할(`-plan`, `-engine`, `-system`)을 붙여 세 브랜치가 같은 날 써도 충돌하지 않게 하고, 리뷰 요청 전에 그날의 브랜치에 별도 커밋으로 올린다(승인 뒤에 올리면 `Dismiss stale`로 승인이 풀림).

```markdown
# 2026-12-09 엔진
- 한 일: #9 재현(1분). 원인은 한글이 콘솔에서 2칸을
  차지하는 것 → PR #10(제약 절 + ADR 0002), #11 리뷰
- 막힌 것: 엔진이 글자 폭을 계산할지, ASCII만 지원할지
  → ADR 0002로 정리하기로
- 다음 할 일: CHANGELOG 정리
```

#### ② 결정 기록 (ADR, `docs/decisions/0001-*.md`)
- **맥락 → 결정 → 결과** 구조로 작성하며, 나중에 결정이 바뀌어도 지우지 않고 새 ADR로 옛것을 “대체됨” 처리한다(PR `#10`에서 `#9`의 결론을 ADR 0002로 남김).

```markdown
# 0001. 화면은 버퍼에 그린 뒤 한 번에 출력한다
- 상태: 채택 (2026-12-02, PR #4)

## 맥락
매 프레임 Console.Clear() 후 한 글자씩 찍으면 깜빡인다.

## 결정
Screen이 char[,] 버퍼에 그리고, Present()에서 커서를
(0, 0)으로 옮겨 한 프레임을 문자열 하나로 출력한다.

## 결과
깜빡임이 눈에 띄게 줄었다. 화면 밖 좌표 무시와 버퍼
크기 관리는 엔진이 맡고, 게임은 Draw만 부르면 된다.
```

#### ③ KPT 회고 (`docs/retro/*.md`) & 결과 보고서 (`docs/report.md`)
- **KPT 회고 (마일스톤마다 15분):** 5분 조용히 쓰기 → 5분 읽고 묶기(사람이 아닌 **과정** 논의) → 5분 **Try** 1~2개 선정(담당자와 완료 조건 명시). 마지막 회고의 Try는 다음 프로젝트를 위해 이슈 `#14`로 남긴다.
- **GitHub 검색 필터로 숫자 모으기:** `is:issue is:closed`(4개), `is:pr is:merged`(9개, `is:closed`에는 병합된 PR도 포함되므로 구분), `label:`, `milestone:`, `author:`, `reviewed-by:`.
- **포트폴리오 정리:** 저장소 공개 전 동료 동의 확인, 공동 작업임을 밝히고 내 역할과 근거 번호(PR/이슈/ADR 링크)를 함께 제시한다.

#### 흔한 함정
- 금요일에 일주일치 일지 몰아 쓰기 / 세 사람이 하나의 일지 파일에 쓰기 / 몇 주 뒤에 ADR 쓰기 / 사람을 탓하는 회고 / 담당자·완료 기준 없는 Try / 메신저·개인 메모장에 기록 흩어 두기.

#### 정리
> **한 줄 요약:** “코드는 무엇을 했는지 남기고, 문서는 왜 그랬는지와 다음엔 어떻게 할지를 남긴다.”

---

## 3. 기획을 코드로 (`From Design Doc to Code`)

### 3.1 기획서에서 요구사항 뽑기 (`From Design Doc to Requirements`)
- **난이도:** 입문 | **선수 개념:** 다른 게임에 적용하기: 클래스 설계 연습
- **핵심 질문:** 시스템 기획서를 프로그래머의 눈으로 읽어 데이터·기능·규칙과 숨은 빈틈을 찾아내고, 검사 가능한 요구사항 정의서로 어떻게 바꾸는가?

#### 기획서 분석의 3가지 축과 4칸 분류
- 턴제 RPG 「등불 던전」 기획서 v0.3을 예시로, 문장에서 세 가지를 추출한다:
  - **명사 → 데이터 후보:** 무엇을 기억해야 하나 (`HP`, 몬스터 표, 가방 칸)
  - **동사 → 기능 후보:** 프로그램이 무엇을 해야 하나 (공격, 도망, 레벨업)
  - **숫자·조건 → 규칙:** 어떤 조건으로 값이 바뀌나 (`최소 1`, `30% 확률`, `절반 이하`)
- 뽑은 항목을 **`기능(F-01…) / 데이터(D-01…) / 품질·변경 요구(비기능: “엑셀에서 자주 고친다” 등) / 이번 버전 밖(메모 보존: “다음 버전에 동료 2명 합류”)`** 네 칸으로 분류한다.

#### 숨은 빈틈 찾기와 좋은 질문법
- 기획서의 숫자·조건이 있는 문장에 경계값이나 겹침에 대한 답이 없으면 두 프로그래머가 서로 다른 게임을 만들게 된다(예: 불꽃 `공격력 × 1.5`의 소수점 버림/반올림 순서, 속도 동률 시 행동 순서, 독 중첩, 가방 가득 참, 도망 실패 시 턴 소비 여부 등).
- **질문 공식 (위치 · 상황 구체값 · 선택지 · 제안과 이유):**
  - ✕ *“독은 어떻게 처리해요?”*
  - ✓ *“3-5 독: 독에 걸린 용사가 박쥐에게 다시 독을 맞으면 ⓐ 남은 턴을 3으로 되돌림 ⓑ 무시 ⓒ 중첩 피해 2배 중 무엇인가요? 제안은 ⓐ입니다(폭발 방지).”*
- 받은 답(`A1~A10`)은 메신저에 두지 않고 기획서 버전(`v0.4`)에 반영한다.

#### 요구사항 한 줄 (6칸)과 확인 코드 · 타당성 검토
- **요구사항 6칸:** `ID·기능 | 입력 | 처리 규칙 | 예외·경계 | 확인 방법(수용 기준) | 기획서 위치`
- **경계 3값 테스트:** 직전·도달·넘음 값을 반드시 확인 방법에 넣는다(예: `12 vs 2 → 10`, `9 vs 9 → 1`, `8 vs 9 → 1`).
- **타당성 검토:** 일정(예: 10일)보다 전체 기능(12일)이 넘치면 “안 됩니다”가 아니라 핵심 반복(5일)과 우선순위 대안을 제시해 기획자와 합의한다.

```csharp
// 요구사항의 ‘확인 방법’ 칸이 그대로 검사가 된다
Check(Rules.AttackDamage(12, 2) == 10);   // 보통
Check(Rules.AttackDamage(9, 9) == 1);     // 경계: 0 → 1
Check(Rules.AttackDamage(8, 9) == 1);     // 경계 넘음: −1 → 1
Check(Rules.FireDamage(15, 3) == 19);     // 22.5 → 22, 22 − 3
Check(Rules.PoisonDamage(115) == 11);     // 11.5 → 11

void Check(bool ok) { if (!ok) throw new Exception("요구사항과 다르다"); }

static class Rules
{
    // F-03 공격 (기획서 3-3)
    public static int AttackDamage(int attack, int defense) =>
        Math.Max(1, attack - defense);

    // F-04 불꽃 (3-4, 답변 A2): ×1.5를 먼저 하고 소수점 버림
    public static int FireDamage(int attack, int defense) =>
        Math.Max(1, attack * 3 / 2 - defense);

    // F-07 독 (3-5, 답변 A3): 최대 HP의 10%, 버림, 최소 1
    public static int PoisonDamage(int maxHp) =>
        Math.Max(1, maxHp / 10);
}
```

#### 흔한 함정
- 빈틈을 프로그래머가 혼자 임의로 결정 / “적당히 어렵게”처럼 확인 불가능한 요구사항 / “엑셀에서 자주 고친다” 같은 품질·변경 요구 무시 / “이번 버전 밖(동료 2명)”을 완전히 잊고 용사 1명 고정 구조 작성.

#### 정리
> **한 줄 요약:** “기획서는 의도를 말하고, 요구사항은 그 의도가 이루어졌는지 숫자로 확인하는 방법까지 말한다.”

---

### 3.2 요구사항을 데이터 클래스로 (`Turning Requirements into Data Classes`)
- **난이도:** 입문 | **선수 개념:** 기획서에서 요구사항 뽑기
- **핵심 질문:** 기획서의 명사와 표를 어떻게 클래스·정의 데이터·실행 중 상태·관계·JSON 형식으로 옮기고, 규칙을 한 곳에서 지키게 할까?

#### 5단계 설계 절차
1. **명사를 4가지로 분류:** `클래스`(값 여럿 + 지킬 규칙: `Hero`, `Inventory`) / `필드`(속성 하나: `Hp`) / `데이터 행 · enum 값`(같은 클래스에 숫자만 다른 종류: 슬라임, 박쥐, 포션) / `만들지 않음`(묘사·장면·범위 밖).
2. **정의 데이터 vs 실행 중 상태 분리:** “이 값이 싸우는 동안 바뀌나?”로 가른다.
   - **정의 데이터 (`MonsterData`, `ItemData`):** 기획자가 엑셀/JSON에서 고치는 읽기 전용(`init`, `required`). 슬라임 3마리가 나와도 `MonsterData`는 1개만 존재한다.
   - **실행 중 상태 (`Monster`, `Hero` : `Combatant`):** 전투 중 마리마다 바뀌는 값(`Hp`, `PoisonTurns`). `Data` 참조로 정의를 가리킨다.
3. **타입 고르기:** 세는 양(`Hp`, 골드, 개수)은 `int`, 확률/비율은 `double`, 정해진 몇 가지는 `enum`, 없을 수도 있는 값(`DropItemId`)은 `string?`. 표 사이는 **파일에서 `id` 문자열, 메모리에서 객체 참조**로 잇는다.
4. **관계와 개수 파악:** `Monster → MonsterData`, `Hero → Inventory → ItemStack → ItemData`, `Hero/Monster → Combatant`.
5. **지킬 규칙을 데이터 가진 클래스 한 곳에 배치:** `Hp`는 `private set` + `TakeDamage`/`Heal` 메서드로, 가방 10칸·99개 규칙은 `Inventory.Add` 한 곳에 둔다.

```csharp
public sealed class MonsterData       // 몬스터 시트의 한 행
{
    public required string Id { get; init; }
    public required string Name { get; init; }
    public int MaxHp { get; init; }
    public int Attack { get; init; }
    public int Defense { get; init; }
    public int Speed { get; init; }
    public int Exp { get; init; }
    public int Gold { get; init; }
    public string? DropItemId { get; init; }   // 없으면 null
    public double DropChance { get; init; }
}

public enum ItemKind { Heal, CurePoison }

public sealed class ItemData          // 아이템 표의 한 행
{
    public required string Id { get; init; }
    public required string Name { get; init; }
    public ItemKind Kind { get; init; }
    public int Amount { get; init; }
}
```

```json
{
  "id": "slime", "name": "슬라임",
  "maxHp": 30, "attack": 8,
  "defense": 2, "speed": 3,
  "exp": 5, "gold": 4,
  "dropItemId": "potion",
  "dropChance": 0.2
}
```

```csharp
public abstract class Combatant           // 용사·몬스터 공통 상태
{
    protected Combatant(string name, int maxHp, int attack,
                        int defense, int speed)
    {
        Name = name; MaxHp = maxHp; Hp = maxHp;
        Attack = attack; Defense = defense; Speed = speed;
    }

    public string Name { get; }
    public int MaxHp { get; protected set; }
    public int Hp { get; private set; }            // 바깥에서 대입 금지
    public int Attack { get; protected set; }
    public int Defense { get; protected set; }
    public int Speed { get; }
    public int PoisonTurns { get; private set; }   // 0이면 독 아님
    public bool IsDown => Hp == 0;

    public void TakeDamage(int amount) => Hp = Math.Max(0, Hp - amount);
    public void Heal(int amount) => Hp = Math.Min(MaxHp, Hp + amount);
    public void Poison() => PoisonTurns = 3;       // 다시 걸려도 3 (A3)
}

public sealed class Inventory
{
    public const int SlotCount = 10, MaxStack = 99;
    private readonly List<ItemStack> _slots = new();
    public IReadOnlyList<ItemStack> Slots => _slots;

    // 넣지 못한 개수를 돌려준다 (0이면 전부 들어감)
    public int Add(ItemData item, int count)
    {
        foreach (ItemStack s in _slots)              // ① 같은 아이템 칸부터
        {
            if (s.Item != item || s.Count == MaxStack) continue;
            int put = Math.Min(count, MaxStack - s.Count);
            s.Count += put; count -= put;
            if (count == 0) return 0;
        }
        while (count > 0 && _slots.Count < SlotCount) // ② 빈 칸에
        {
            int put = Math.Min(count, MaxStack);
            _slots.Add(new ItemStack(item, put)); count -= put;
        }
        return count;                         // ③ 남은 것은 버린다 (A6)
    }
}
```

#### 흔한 함정
- 정의와 상태를 한 클래스에 섞음(슬라임 1마리 때렸는데 셋 다 HP 감소) / 숫자만 다른데 `class Slime`, `class Bat` 생성 / `public int Hp;`로 열어 규칙(0~MaxHp) 흩어짐 / `id` 대신 표시 이름(`"포션"`)으로 표 연결 / 명사마다 불필요한 클래스 생성 / 가방 꽉 참 검사를 호출하는 쪽에 중복 작성.

#### 정리
> **한 줄 요약:** “숫자만 다르면 행, 바뀌면 상태, 규칙은 데이터를 가진 클래스가 지킨다.”

---

### 3.3 아키텍처 고르기: 상속·조합·데이터 주도 (`Choosing an Architecture`)
- **난이도:** 중급 | **선수 개념:** 요구사항을 데이터 클래스로
- **핵심 질문:** 같은 동작을 하는 세 가지 아키텍처를 변경 시나리오별 작업량(`횟수 × 고칠 파일`)으로 비교해, 기획에 맞는 구조를 어떻게 고르고 ADR로 남길까?

#### 세 가지 후보 구조 비교 (같은 시드에서 출력 100% 동일 — 비용만 다름)
1. **후보 A: 상속 중심 (`Slime : Monster`, `Bat : Monster`):**
   - 처음 만들 때 가장 짧고(6파일·48줄), 한 번뿐인 보스 전용 행동에 강하다.
   - 하지만 수치 하나 바꾸려 해도 코드 수정·빌드가 필요하고, 두 능력을 섞으면 단일 상속 한계 때문에 코드를 복사하게 된다.
2. **후보 B: 컴포넌트 조합 (`Monster` + `Trait` 부품 + `MonsterFactory`):**
   - 독(`PoisonOnHit`), 분노(`EnrageBelowHalf`) 등이 독립된 `Trait` 부품이라 섞기가 쉽다.
   - 하지만 수치와 조합이 여전히 코드(`MonsterFactory`)에 있어 기획자가 직접 수정할 수 없다(6파일·79줄).
3. **후보 C: 데이터 주도 (`monsters.json` + `floors.json` + `TraitFactory` + `GameData`):**
   - 수치와 특성 조합까지 JSON으로 뺐다. 새 몬스터 추가(S1)와 수치 조정(S2) 시 **코드 수정 0, 빌드 없이** 기획자가 고친다.
   - 대신 초기 코드량이 크고(10파일·135줄), 다른 몬스터를 가리키는 보스 소환(S4) 같은 특수 행동은 고칠 곳이 많으며, 데이터 오타를 컴파일러가 못 잡아 시작 시 `GameData.Load`에서 일괄 검증해야 한다.

```json
[
  { "id": "slime", "name": "슬라임", "maxHp": 30, "attack": 8, "defense": 2,
    "speed": 3, "exp": 5, "gold": 4 },
  { "id": "bat", "name": "박쥐", "maxHp": 22, "attack": 9, "defense": 1,
    "speed": 9, "exp": 7, "gold": 5,
    "traits": [ { "type": "poisonOnHit", "chance": 0.3 } ] },
  { "id": "shadow_knight", "name": "그림자 기사", "maxHp": 120, "attack": 18,
    "defense": 8, "speed": 6, "exp": 100, "gold": 200, "isBoss": true,
    "traits": [ { "type": "enrageBelowHalf", "multiplier": 1.5 } ] }
]
```

```csharp
// 후보 B·C 공통: 특수 능력 부품
public abstract class Trait
{
    public virtual int ModifyAttack(Monster self, int attack) => attack;
    public virtual void OnHit(Monster self, Combatant target, Random rng) { }
}

public sealed class PoisonOnHit : Trait
{
    private readonly double _chance;
    public PoisonOnHit(double chance) { _chance = chance; }
    public override void OnHit(Monster self, Combatant target, Random rng)
    {
        if (rng.NextDouble() < _chance) target.Poison();
    }
}

public sealed class EnrageBelowHalf : Trait
{
    private readonly double _multiplier;
    public EnrageBelowHalf(double multiplier) { _multiplier = multiplier; }
    public override int ModifyAttack(Monster self, int attack) =>
        self.Hp * 2 <= self.MaxHp ? (int)(attack * _multiplier) : attack;
}
```

#### 변경 시나리오별 비용 셈법과 ADR 결정
- **작업량 공식:** $\text{작업량} = \sum (\text{연간 예상 횟수} \times \text{손대는 코드 파일 수})$
  - 시나리오별 손대는 파일 수(S1 새 몬스터, S2 수치, S3 새 규칙 기절, S4 보스 소환): A(2·2·3·3), B(2·1·4·5), C(0·0·4·8).
  - 등불 던전(S1=8, S2=20, S3=2, S4=1) 기준 예상 작업량: **C 16** vs B 49 vs A 65 → **C 채택** (단, 보스 연출은 보스 전용 특성으로 혼합).
  - 반면 몬스터 4종 고정 + 보스 연출 4회/년이라면 A(19)가 B(26)·C(36)보다 싸다. 따라서 맥락·결정·포기한 것·다시 볼 신호를 **ADR**로 남긴다.
- **의존 방향:** `BattleScreen → BattleSystem → Combatant/Monster/Trait → MonsterData ← GameData ← JSON`. 한쪽 방향으로만 의존하면 변경이 해당 층 안에서 끝난다.

#### 흔한 함정
- 1주 프로토타입에 과설계 / 한 후보만 고집(실전은 혼합) / “요즘 다 이렇게 해서”처럼 근거 없이 선택 / JSON 오타 무시(읽을 때 `UnmappedMemberHandling = Disallow` 등으로 검출).

#### 정리
> **한 줄 요약:** “자주 바뀌는 것을 싸게 바꿀 수 있는 구조를 고르고, 포기한 것을 적어 둔다.”

---

## 4. 데이터와 인터페이스 (`Data & Interfaces`)

### 4.1 앱 인터페이스의 필요성 (`Why Apps Need Interfaces`)
- **난이도:** 입문 | **선수 개념:** 클래스와 객체
- **핵심 질문:** 서로의 메모리를 볼 수 없는 게임·저장 파일·편집기·서버가 어떻게 데이터를 오차 없이 주고받을까?

#### 메모리 객체를 그대로 보낼 수 없는 이유
- 메모리 속 `Player` 객체의 `Name`, `Bag`에는 문자열이나 목록 자체가 아니라 **메모리 주소(참조)** 가 들어 있다. 이 주소는 그 실행 안에서만 유효하므로 다른 프로그램이나 다음 실행으로 복사해도 뜻을 잃는다.
- 또한 “값의 순서”만 약속하면 필드가 하나 추가되었을 때 뒤쪽 값이 모두 한 칸씩 밀린다.

#### 인터페이스(약속) 5가지와 직렬화 · 역직렬화
- 경계에서 미리 맞춰 두는 바이트의 모양이 **인터페이스**(파일이면 형식, 서버면 API, 명세서는 **스키마(Schema)**)다:
  1. **① 구조:** 계층과 목록 형태.
  2. **② 이름:** 대소문자까지 일치(`"Hp"` vs `"hp"`).
  3. **③ 자료형과 단위:** 정수/실수, 초 vs 밀리초(단위 미기재 시 1000배 오차).
  4. **④ 글자 인코딩:** 보통 UTF-8.
  5. **⑤ 버전:** 약속 변경 시 구버전/신버전 구분.
- **직렬화(Serialization):** 참조로 얽힌 객체를 일렬의 바이트/글자로 풀어 쓰는 일. **역직렬화(Deserialization):** 그 바이트를 읽어 새 메모리에 객체를 복원하는 일.

#### 텍스트 vs 바이너리 · 표준 형식 · DTO 경계
| 비교 | 텍스트 (예: JSON) | 바이너리 (예: `BinaryWriter`) |
| :--- | :--- | :--- |
| **사람이 읽기** | 그대로 읽고 수정 가능 | 전용 도구가 필요 |
| **크기** | 크다 (이름·따옴표 포함) | 작다 (int는 값과 무관하게 4바이트) |
| **받는 쪽 지식** | 이름과 문법 | 바이트 배치 순서 전부 |

- **표준 형식의 경제성:** $n$개 프로그램이 각자 형식을 쓰면 $\frac{n(n-1)}{2}$개의 번역기가 필요하지만, JSON/XML/CSV 같은 **표준 형식** 하나를 쓰면 $n$개만으로 충분하다.
- **경계에 DTO 두기:** 파일/통신 모양을 전담하는 **DTO (`SaveData`)** 를 경계에 두면, 게임 내부 `Player` 클래스의 필드 이름이나 구조를 바꿔도 저장 형식이 유지된다.

```csharp
// 게임 안쪽: 언제든 고쳐도 되는 클래스
public sealed class Player
{
    private int _health = 150;            // 안쪽 이름은 자유
    public Vector2 Position { get; set; } // System.Numerics
    public List<Item> Bag { get; } = [];  // 그림·효과를 가진 객체

    // 경계: 약속한 모양(SaveData)으로만 내보낸다
    public void WriteTo(SaveData save)
    {
        save.Player.Hp = _health;
        save.Player.X = (int)Position.X;
        save.Player.Y = (int)Position.Y;
        save.Inventory = Bag.Select(item => item.Id).ToList();
    }

    // 경계: 약속한 모양에서만 읽어 들인다
    public void ReadFrom(SaveData save)
    {
        _health = save.Player.Hp;
        Position = new Vector2(save.Player.X, save.Player.Y);
        Bag.Clear();
        Bag.AddRange(save.Inventory.Select(Item.FromId));
    }
}
```

#### 정리
> **한 줄 요약:** “서로의 메모리를 볼 수 없는 프로그램들이 믿을 수 있는 것은 미리 약속한 바이트의 모양뿐이다.”

---

### 4.2 JSON과 XML (`JSON & XML`)
- **난이도:** 입문 | **선수 개념:** 앱 인터페이스의 필요성
- **핵심 질문:** 가장 널리 쓰이는 두 표준 형식인 JSON과 XML의 문법, 자료형, 크기, C# 직렬화 방법과 선택 기준은 무엇인가?

#### JSON vs XML 문법과 자료형 · 크기 비교
- **JSON (6종 값 조합):** 객체(`{ "key": value }`), 배열(`[ ]`), 문자열(`"..."`), 숫자, 불리언(`true`/`false`), `null`. 이름은 반드시 큰따옴표이며 **표준 JSON에는 끝 쉼표와 주석이 없다**.
- **XML (요소와 속성):** 선언(`<?xml ... ?>`), **단일 루트 요소**, 대소문자 구분 및 안쪽부터 짝 맞춰 닫는 태그(`<Hp>120</Hp>`, 빈 요소 `<Pet />`), 속성 값은 따옴표, `<`·`&`·`"`는 `&lt;`·`&amp;`·`&quot;` 이스케이프.
- **자료형 차이:** JSON은 글 안에서 숫자(`7`)와 문자열(`"7"`)을 구분하지만, **XML은 모든 내용이 글자**다(숫자 여부는 C# 클래스나 XSD 스키마가 결정; `XDocument`로 직접 읽을 땐 `int.Parse` 등 변환 필요).
- **크기 차이:** XML은 끝 태그에 이름을 한 번 더 쓰고 목록 항목마다 태그를 붙이므로 같은 데이터에서 JSON보다 크다(단, 반복 태그가 압축에는 잘 줄어듦).

#### C# 직렬화 / 역직렬화 코드

```csharp
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Unicode;
using System.Xml.Serialization;

// ── JSON: System.Text.Json ──
var options = new JsonSerializerOptions
{
    WriteIndented = true,                                  // 줄바꿈·들여쓰기
    Encoder = JavaScriptEncoder.Create(UnicodeRanges.All), // 한글 그대로
};
string json = JsonSerializer.Serialize(save, options);     // 객체 → 글
SaveData? a = JsonSerializer.Deserialize<SaveData>(json);  // 글 → 객체

// ── XML: System.Xml.Serialization ──
var xml = new XmlSerializer(typeof(SaveData));
var writer = new StringWriter();
xml.Serialize(writer, save);                               // 객체 → 글
string text = writer.ToString();
var b = (SaveData?)xml.Deserialize(new StringReader(text)); // 글 → 객체
```

#### 게임 개발에서의 쓰임새와 선택 기준
- **JSON:** 웹 API 응답, 설정, 세이브, Unity `JsonUtility`(단, `Dictionary` 미지원), `glTF` 3D 모델 구조, Minecraft 데이터 팩.
- **XML:** *RimWorld* 모드 Def, `.csproj`(MSBuild), Unity UI Toolkit `UXML`. (Tiled 맵 편집기는 `.tmx`/`.tmj` 둘 다 지원; 네트워크 패킷이나 대용량 세이브는 바이너리 사용.)
- **선택:** 웹·작은 크기·자료형 구분이 중요하면 **JSON**, 주석·문서/꾸밈 혼합·도구 지정 형식이면 **XML**.

#### 정리
> **한 줄 요약:** “JSON은 값을 짧게, XML은 이름표로 감싸서 — 둘 다 ‘어떻게 쓸지’를 약속해 둔 글이다.”

---

### 4.3 게임 데이터 JSON 저장·불러오기 실습 (`Lab: Saving & Loading Game Data as JSON`)
- **난이도:** 입문 | **선수 개념:** JSON과 XML, 일반화 컬렉션, 예외와 try·catch
- **핵심 질문:** 안전하고 망가지지 않는 실전 JSON 세이브/로드 코드는 어떻게 구성해야 하는가?

#### 세이브 흐름: Capture → Serialize → 임시 파일 → 원자적 교체
1. **저장할 상태 고르기:** 다시 만들 수 없는 상태(위치·HP·골드·가방·열린 상자·난이도)만 `SaveData` DTO에 옮겨 담는다(`Capture`). 걷기 프레임·화면 흔들림 등은 제외한다.
2. **원자적 저장 (임시 파일 쓰기):** `File.WriteAllText(path, json)`으로 바로 덮어쓰면 쓰는 도중 전원이 꺼졌을 때 옛 저장도 새 저장도 모두 날아간다. **`path + ".tmp"`에 다 쓴 뒤 `File.Move(tmp, path, overwrite: true)`로 이름만 교체**한다(필요 시 `File.Replace`로 백업 보관).
3. **저장 경로:** 게임 실행 폴더 옆이 아니라 `Environment.SpecialFolder.ApplicationData` 등 사용자 데이터 폴더를 쓰고 `Directory.CreateDirectory`로 먼저 생성한다.

#### 불러오기 방어: 없는 파일 · 깨진 파일 · 값 검증 · 버전 마이그레이션
- **없는 파일:** 첫 실행이므로 오류가 아니라 `null` 반환 → 새 게임 시작.
- **깨진 파일 / `"null"`:** `try-catch (Exception ex) when (ex is JsonException or InvalidOperationException)`로 잡아 `.broken` 백업을 남기고 `null` 반환.
- **값 검증 (`Math.Clamp`):** JSON은 메모장으로 고칠 수 있으므로 `Apply` 시 `Hp`, `Gold`, `Cell` 좌표를 유효 범위로 클램프한다(단, 정상 범위 안의 치트는 막지 못함).
- **구버전 마이그레이션 (`SaveMigrator`):** `JsonNode.Parse`로 원본 JSON의 `Version`을 읽어(없으면 1), 구버전 필드(`Coins` → `Gold`, `MaxHp = 100`)를 변환한 뒤 `Deserialize<SaveData>()`한다.

```csharp
public static class SaveMigrator
{
    public static SaveData? Parse(string json)
    {
        JsonNode? root = JsonNode.Parse(json);        // 글 → 나무 구조
        if (root is null) return null;                // 파일 내용이 null
        int version = (int?)root["Version"] ?? 1;     // 없으면 가장 옛 버전
        if (version == 1)
        {
            JsonObject player = root["Player"]!.AsObject();
            player["Gold"] = (int?)player["Coins"] ?? 0;  // 이름이 바뀜
            player.Remove("Coins");
            player["MaxHp"] = 100;                        // v1은 100 고정
            root["Version"] = 2;
        }
        return root.Deserialize<SaveData>();       // 고친 나무 → DTO
    }
}

public sealed class SaveSystem(string path)
{
    static readonly JsonSerializerOptions Options = new()
    {
        WriteIndented = true,
        Encoder = JavaScriptEncoder.Create(UnicodeRanges.All),
    };

    public void Save(SaveData data)
    {
        string json = JsonSerializer.Serialize(data, Options);
        string tmp = path + ".tmp";
        File.WriteAllText(tmp, json);            // 1) 임시 파일에 다 쓰고
        File.Move(tmp, path, overwrite: true);   // 2) 이름을 바꿔 덮는다
    }

    public SaveData? Load()                      // null → 새 게임
    {
        if (!File.Exists(path)) return null;     // 첫 실행
        try
        {
            string json = File.ReadAllText(path);
            return SaveMigrator.Parse(json);     // 옛 버전이면 바꿔서
        }
        catch (Exception ex)
            when (ex is JsonException or InvalidOperationException)
        {
            File.Copy(path, path + ".broken", overwrite: true);
            return null;                         // 깨진 파일
        }
    }
}
```

#### 흔한 함정 (오류 없이 조용히 틀리는 4가지)
- **대소문자 불일치:** 기본 옵션은 `hp`와 `Hp`를 매칭하지 않고 오류 없이 건너뛴다(`PropertyNameCaseInsensitive = true` 또는 규칙 통일).
- **공개 필드:** `System.Text.Json`은 `{ get; set; }` **속성**만 직렬화하고 필드는 조용히 무시한다.
- **설치 폴더 저장 실패** / **순환 참조**(`Member ↔ Party` 직접 직렬화 시 `JsonException` → DTO에는 `PartyId` 저장).

#### 정리
> **한 줄 요약:** “저장은 다시 만들 수 없는 것만 글로 남기는 일, 불러오기는 그 글을 의심하며 읽는 일.”

---

### 4.4 데이터와 기능 분리 설계 (`Separating Data from Code`)
- **난이도:** 중급 | **선수 개념:** 앱 인터페이스의 필요성, 파티클(콘솔 엔진 v1.0.0)
- **핵심 질문:** 코드에 하드코딩된 숫자를 어떤 기준으로 데이터로 빼내고, 어떤 계층 구조와 참조 규칙으로 관리해야 할까?

#### 무엇을 데이터로 뺄까: 4가지 결정 기준
- **나누는 질문:** “이 값이 바뀌면 *하는 일(동사)*이 바뀌나, *하는 정도(얼마나·어떤)*가 바뀌나?”
- **결정 카드 순서:**
  - **④ 바뀌면 코드 구조가 따라 바뀌어야 한다** → 예면 **코드**에 남김.
  - 아니면 **① 개발 중 자주 바뀜 / ② 기획자가 직접 만짐 / ③ 종류·스테이지마다 늘어남** 중 하나라도 예면 **데이터**로 뺌.
  - 모두 아니면 이름 붙인 상수 하나로 둔다.

#### 정의 데이터(`RockDef`) vs 실행 중 상태 · 계층 분리
- **정의와 상태 분리:** `RockDef`(글자·너비·색·속도)는 종류당 1개이며 읽기 전용. 돌 오브젝트(`GameObject` 위치·속도·애니메이션 시간)는 매 프레임 바뀌는 상태. `CreateRock(RockDef def, ...)`은 정의만 받아 조립하므로 `rocks.json`에 종류가 늘어도 코드 수정이 없다.
- **없는 행동 추가하기:** 지그재그 이동처럼 새 행동이 필요하면 `Zigzag` 컴포넌트를 **코드에 한 번** 만들고, `RockDef`에 `Drift` 칸 하나를 열어 두면 이후 어느 돌이든 데이터만으로 흔들리게 할 수 있다.

```csharp
// 정의(RockDef) 하나로 돌 오브젝트를 조립한다 — 종류가 늘어도 이 코드는 그대로
private GameObject CreateRock(RockDef def, Pool<GameObject> pool)
{
    _created++;
    var spin = new SpriteAnimation(SpriteSheet.Cut(def.Width, def.Frames), def.FrameTime);
    var rock = new GameObject("rock");
    rock.AddComponent(new Animator(spin, def.Color, 1));
    rock.AddComponent(new Mover(0f, def.Speed));
    rock.AddComponent(new DestroyBelow(Arena.Height));
    rock.AddComponent(new BoxCollider(def.Width, 1));
    rock.AddComponent(new RockHit(World));
    rock.AddComponent(new ReturnToPool(pool));
    return rock;
}
```

#### 프로젝트 4층 구조 & 경계 검증 & ID 참조
- **의존 구조:** `데이터(Data/*.json) → 읽기 층(DataLoader, GameData) → 게임 규칙(PlayScene 등) → 엔진(ConsoleEngine)`.
  - 엔진은 데이터를 모르고, 게임 규칙은 JSON 형식을 모르며, 데이터는 C# 클래스를 모른다.
- **경계에서 빨리 실패하기 (Fail Fast):** 시작 시 읽기 층 한 곳에서 키 오타, 없는 돌 `id`, 범위 밖 `startStage`를 모두 검증한다. 통과한 뒤 게임 규칙 코드는 데이터를 신뢰하고 간결하게 작성한다.
- **테이블 간 연결은 불변 `id`로:** 줄 번호(맨 앞에 새 줄 삽입 시 깨짐)나 보이는 이름(번역/수정 시 깨짐) 대신 바뀌지 않는 `id`(`"stone"`)로 가리킨다.

#### 흔한 함정
- 같은 값이 JSON과 코드 상수 두 곳에 중복 존재 / 공유 정의(`def.Speed`)를 게임 중에 수정 / 데이터에 코드 내부 사정(`"component": "RockHit"`) 기록 / 기본값이 오타(`"speeed": 9` → 속도 0)를 숨김 / 돌을 스폰할 때마다 파일 열기 / `"if": "time > 30"`처럼 데이터를 프로그래밍 언어로 만듦.

#### 정리
> **한 줄 요약:** “기능은 한 번 만들고, 콘텐츠는 데이터로 늘린다.”

---

## 💡 참고 연결
- 기존 Git/GitHub 가이드: [Git 개념](../../concepts/git.md) · [GitHub 협업 가이드](../../guides/github-collaboration.md) · [Git LFS 가이드](../../guides/git-lfs.md)

---

[← 이전: 13. 성능 & 최적화](./13_Performance_Optimization.md) | [라이브러리 홈](./README.md)
