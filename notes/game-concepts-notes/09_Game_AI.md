[← 이전: 08. 애니메이션 & 이펙트](./08_Animation_VFX.md) | [라이브러리 홈](./README.md) | [다음: 10. 입력 & 조작감 →](./10_Input_Game_Feel.md)

---

# 09. 게임 AI (`Game AI`) — 2개 개념

> **분야 설명:** 적과 NPC가 판단하고, 길을 찾고, 움직이게 만드는 기법

---

## 1. 의사결정 (`Decision Making`)

### 유한 상태 기계 (`Finite State Machine (FSM)`)
- **난이도:** 입문 | **선수 개념:** 없음 (바로 시작 가능)
- **핵심 문제:** `IsPatrolling`, `IsChasing`, `IsAttacking`, `IsReturning`처럼 불리언 플래그 4개를 두면 $2^4 = 16$가지 조합 중 말이 되는 상태는 4가지뿐이고, 나머지 12가지는 플래그 끄기 누락으로 동시 실행되는 버그가 된다. FSM은 **현재 상태를 언제나 단 하나로 제한**해 불가능한 조합 자체를 표현할 수 없게 만든다.

#### 1) 상태·전이 표·생명 주기 (`Enter` · `Update` · `Exit`)
- **구성 요소:** **상태(State)**(지금 하는 일 1개), **전이(Transition)**(다른 상태로 가는 화살표), **조건/사건(Condition/Event)**, **초기 상태**.
- **전이 표 (Transition Table):** 다이어그램을 `(현재 상태 × 사건) → 다음 상태` 표로 펼치면 빠진 예외 케이스(예: 순찰 중 뒤에서 바로 공격 범위로 들어온 경우, 공격 중 플레이어 순간이동 등)가 한눈에 보인다. 표를 데이터로 두면 도달 불가능한 상태나 나갈 수 없는 상태도 자동 검사할 수 있다.
- **생명 주기 3메서드:**
  - `Enter()`: 상태에 들어올 때 **한 번** 실행(애니메이션 재생, 경고음/`"!"` 말풍선, 타이머 초기화).
  - `Update(dt)`: 머무는 동안 **매 프레임** 행동하고 나갈 조건을 검사. 다른 상태의 조건은 검사조차 하지 않는다.
  - `Exit()`: 상태를 떠날 때 **한 번** 실행(소리 끄기, 무기 집어넣기 등 뒷정리).
  - 전이 순서: `옛 상태 Exit()` $\to$ `상태 교체` $\to$ `새 상태 Enter()`.

#### 2) 코드 예제 (상태 객체 기반 FSM)
```csharp
abstract class GuardState
{
    public virtual void Enter(Guard g) { }
    public abstract GuardState? Update(Guard g, float dt);
    public virtual void Exit(Guard g) { }
}

sealed class ChaseState : GuardState
{
    public override void Enter(Guard g) => g.Shout("!");

    public override GuardState? Update(Guard g, float dt)
    {
        float d = g.DistanceToPlayer();
        if (d < Guard.AttackRange) return new AttackState();
        if (d > g.Sight * 1.5f) return new ReturnState();
        g.MoveTowardPlayer(dt);
        return null;             // null = 그대로 머문다
    }
}

sealed class Guard
{
    public const float AttackRange = 46f;
    public float Sight { get; set; } = 140f;
    GuardState _state = new PatrolState();

    public Guard() => _state.Enter(this);

    public void Tick(float dt)
    {
        GuardState? next = _state.Update(this, dt);
        if (next is null) return;
        _state.Exit(this);          // 1) 옛 상태 정리
        _state = next;              // 2) 현재 상태 교체
        _state.Enter(this);         // 3) 새 상태 준비
    }
}
```

#### 3) 흔한 함정과 확장 (계층형 FSM · 행동 트리 · 유틸리티 AI)
- **경계에서 떨리는 상태 (깜빡임):** `d < 60` 단일 임계값은 거리 흔들림 때문에 추격 $\leftrightarrow$ 공격이 매 프레임 뒤집힌다.
  - 해결: **히스테리시스(Hysteresis)**로 진입 기준($d < 60 - \text{간격}/2$)과 이탈 기준($d > 60 + \text{간격}/2$)을 분리하고, **최소 유지 시간**(예: 0.3초)을 함께 둔다.
- **상태 폭발 (전이 스파게티):** 피격·사망처럼 *어느 상태에서든* 갈 수 있는 상태가 늘면 전이 화살표가 상태 수만큼 폭증한다.
  - 해결: **계층형 FSM (HFSM)**으로 일반 상태들을 상위 상태(예: `살아 있음`)로 묶어 공통 전이를 상위 상태에 한 번만 건다(히스토리 `H`로 마지막 하위 상태 복귀). 상태가 10개를 넘고 공통 전이가 많다면 HFSM이나 행동 트리 전환을 고려한다.

| 구조 | 핵심 | 강점 | 약점 |
|---|---|---|---|
| **FSM** | 상태 + 전이 | 단순·빠름·디버깅 쉬움 | 상태가 늘면 전이가 폭발 |
| **계층형 FSM (HFSM)** | 상태 안에 상태 | 공통 전이를 한 번만 정의 | 계층 설계가 어렵다 |
| **행동 트리 (Behavior Tree)** | 셀렉터·시퀀스 노드 트리 | 행동 모듈 재사용, 우선순위가 트리 순서로 드러남 | "지금 어떤 상태인가"가 덜 명시적 |
| **유틸리티 AI** | 행동마다 점수 계산 | 상황에 따라 부드럽게 선택 | 점수 곡선 튜닝이 어렵다 |

*(엔진 예: Unity Animator Controller, Godot AnimationTree StateMachine, Unreal Engine 5 StateTree 및 Behavior Tree. 게임 화면 흐름·플레이어 조작에도 널리 쓰인다.)*

#### 4) 정리
- **한 줄 요약:** *"지금 하는 일은 하나, 바뀌는 조건은 화살표로."*

---

## 2. 길찾기 (`Pathfinding`)

### A* 알고리즘 (`A* Pathfinding`)
- **난이도:** 중급 | **선수 개념:** 그래프 탐색 기초
- **핵심 원리:** 다익스트라(Dijkstra)는 최단 경로를 보장하지만 목표 방향을 몰라 사방으로 퍼진다. A*는 목표까지의 추정 비용(**휴리스틱 $h$**)을 더해 최단 경로를 보장하면서도 목표 쪽 칸을 우선 탐색한다.

#### 1) 비용 함수 $f = g + h$ · 알고리즘 · 휴리스틱
- **비용 함수:**
  $$f(n) = g(n) + h(n)$$
  - $g(n)$: 출발점 $\to n$까지의 **실제 누적 비용**(지금까지 확인한 최단).
  - $h(n)$: $n \to$ 목표까지의 **추정 비용**(휴리스틱).
  - $f(n)$: $n$을 거쳐 가는 경로의 **예상 총비용**($h = 0$이면 다익스트라, $h$만 보면 탐욕 탐색).
- **알고리즘 흐름:**
  1. **열린 목록(Open List)**에서 $f$가 가장 작은 칸을 꺼낸다(우선순위 큐/이진 힙 사용).
  2. 꺼낸 칸이 목표면 `parent`를 거슬러 올라가 경로를 복원하고 끝낸다(**넣을 때가 아니라 꺼낼 때 목표 검사**).
  3. 아니면 **닫힌 목록(Closed List)**에 넣어 $g$를 확정한다.
  4. 이웃마다 `ng = g[node] + cost`를 계산해 기존보다 더 짧을 때만 `g`·`parent`를 갱신하고 열린 목록에 넣는다.
- **휴리스틱 선택:**
  - **맨해튼 거리 (`|dx| + |dy|`):** 장애물 없는 4방향 격자의 정확한 거리(8방향 대각선 비용 $\sqrt{2}$에서는 과대평가).
  - **옥타일 거리 (`max + (√2 - 1)·min`):** 장애물 없는 8방향 격자의 정확한 거리.
  - **유클리드 거리 (`√(dx² + dy²)`):** 직선 거리. 과대평가는 없으나 격자에서는 덜 정확.
- **최단 경로 보장 조건:**
  - **허용적 (Admissible):** $h(n) \le h^*(n)$ (실제 최단 비용을 절대 과대평가하지 않음 $\to$ 최단 경로 보장).
  - **일관적 (Consistent):** $h(n) \le c(n, n') + h(n')$ (목표에서 $h = 0$. 일관적이면 닫힌 칸을 다시 열 필요가 없음. 일관적이면 허용적이지만 역은 항상 성립하지 않음).
  - **가중 A\* ($f = g + w \cdot h$, $w \ge 1$):** 최적 비용의 $w$배 이하를 보장하며 탐색량을 크게 줄여 실전 게임($w = 1.2 \sim 2$)에서 자주 쓰인다.

#### 2) 코드 예제 (A* 탐색 + 우선순위 큐 동점 처리 + 이진 힙 원리)
```csharp
static List<int>? FindPath(int start, int goal, Func<int, float> h,
    Func<int, IEnumerable<(int Next, float Cost)>> neighbors)
{
    // 우선순위 (f, h): f가 같을 때 h가 작은(목표에 가까운) 칸을 먼저 꺼냄
    var open = new PriorityQueue<int, (float F, float H)>();
    var g = new Dictionary<int, float> { [start] = 0f };
    var parent = new Dictionary<int, int>();
    var closed = new HashSet<int>();
    open.Enqueue(start, (h(start), h(start)));

    while (open.TryDequeue(out int node, out _))
    {
        if (!closed.Add(node)) continue;         // 지연 삭제: 낡은 중복 항목 건너뜀
        if (node == goal) return Rebuild(parent, goal);

        foreach (var (next, cost) in neighbors(node))
        {
            if (closed.Contains(next)) continue;
            float ng = g[node] + cost;
            if (ng >= g.GetValueOrDefault(next, float.MaxValue))
                continue;
            g[next] = ng;
            parent[next] = node;
            open.Enqueue(next, (ng + h(next), h(next)));
        }
    }
    return null;                                 // 경로 없음
}

sealed class MinHeap               // f 값만 담는 배열 기반 최소 힙 ($O(\log n)$)
{
    readonly List<float> _a = new();

    public void Push(float f)
    {
        _a.Add(f);
        for (int i = _a.Count - 1, p; i > 0; i = p)
        {
            p = (i - 1) / 2;
            if (_a[p] <= _a[i]) break;
            (_a[i], _a[p]) = (_a[p], _a[i]);
        }
    }

    public float Pop()
    {
        float top = _a[0];
        _a[0] = _a[^1];
        _a.RemoveAt(_a.Count - 1);
        for (int i = 0, m = 0; ; i = m)
        {
            int l = 2 * i + 1, r = l + 1;
            if (l < _a.Count && _a[l] < _a[m]) m = l;
            if (r < _a.Count && _a[r] < _a[m]) m = r;
            if (m == i) return top;
            (_a[i], _a[m]) = (_a[m], _a[i]);
        }
    }
}
```

#### 3) 흔한 함정과 실전 기법 (주의)
- **단위가 다른 휴리스틱:** 이동 비용은 `10/14` 정수로 두고 `h`를 칸 수로 계산하면 `h`가 10배 작아져 다익스트라처럼 느려지고, 반대로 크면 최적성이 깨진다. `g`와 `h`의 단위를 반드시 맞춘다.
- **모서리 자르기 (Corner Cutting):** 대각선 이동 시 양옆 두 직교 칸이 모두 비었을 때만 허용해야 벽 모서리에 끼이지 않는다.
- **갈 수 없는 목표:** 목표가 막혀 있으면 닿을 수 있는 모든 칸을 확장한 뒤에야 실패한다. 확장 수 상한을 두거나 연결 영역 번호(Connected Component ID)로 즉시 거절한다.
- **실전 확장:** 다각형 위에서 돌리는 **내비게이션 메시(NavMesh)**(Unity NavMesh, Unreal Recast/Detour), 계층적 탐색 **HPA\***, 균일 격자 가속 **JPS(Jump Point Search)**, 수백 유닛이 한 목적지로 갈 때 공유하는 **플로우 필드(Flow Field)**를 활용한다.

#### 4) 정리
- **한 줄 요약:** *"지금까지 온 길 + 남은 길의 정직한 추정이 가장 작은 칸부터."*
