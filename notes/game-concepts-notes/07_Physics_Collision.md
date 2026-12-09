[← 이전: 06. 렌더링](./06_Rendering.md) | [라이브러리 홈](./README.md) | [다음: 08. 애니메이션 & 이펙트 →](./08_Animation_VFX.md)

---

# 07. 물리 & 충돌 (`Physics & Collision`) — 7개 개념

> **분야 설명:** 물체가 움직이고 부딪히고 반응하는 규칙의 시뮬레이션

---

## 1. 운동 (`Motion`)

### 운동학 기초 (`Kinematics Basics`)
- **난이도:** 입문 | **선수 개념:** 벡터
- **핵심 원리:** 힘이 왜 생기는지 묻지 않고, **위치($p$, $\text{px}$) $\to$ 속도($v$, $\text{px/s}$) $\to$ 가속도($a$, $\text{px/s}^2$)** 세 벡터의 관계로 움직임을 기술한다. 가속도가 속도와 같은 방향이면 빨라지고, 반대면 느려지며, 수직($90^\circ$)이면 속력은 유지한 채 반지름 $v^2 \div a$인 원운동을 한다.

#### 1) 등가속도 · 그래프 넓이 · 포물선
- **변위 = 속도-시간 그래프 아래 넓이:** 가속도가 일정할 때 $v = v_0 + a \cdot t$이고, 사다리꼴 넓이로 변위를 구한다.
  $$\Delta x = v_0 \cdot t + \frac{1}{2} a \cdot t^2$$
- **포물선 운동:** 중력 $g$는 아래로만 작용하므로 가로 속도 $v_x$는 등속, 세로 속도 $v_y$만 매초 $g$씩 변한다. 위로 $v_y$로 뛰었을 때 정점 높이와 체공 시간:
  $$h = \frac{v_y^2}{2g}, \quad T = \frac{2 v_y}{g}$$
- **프레임마다 갱신 (오일러 적분):** 게임은 시간을 $\Delta t$ 조각으로 나누어 갱신한다.
  - **반암시적 오일러 (Semi-Implicit Euler):** 속도를 먼저 갱신한 뒤 새 속도로 위치를 옮긴다(`v += a*dt; p += v*dt;`).
  - **오차 특성:** 실제와 오차가 $\Delta t$에 비례해(예: 20fps에서 정점 165px vs 60fps에서 175px vs 정확한 180px) FPS에 따라 점프 높이가 달라질 수 있으므로, **고정 타임스텝(Fixed Timestep)**을 쓰거나 가속도가 일정할 때는 $\frac{1}{2}a \cdot \Delta t^2$ 항을 더한다.

#### 2) 코드 예제 (반암시적 오일러와 등가속도 정확 적분)
```csharp
using System.Numerics;

public struct Body
{
    public Vector2 Position;   // px
    public Vector2 Velocity;   // px/s
}

public static class Motion
{
    public static readonly Vector2 Gravity = new(0, 1000); // 화면 좌표(+y가 아래)

    // 반암시적 오일러: 속도 먼저, 위치 나중
    public static void Step(ref Body body, Vector2 accel, float dt)
    {
        body.Velocity += accel * dt;          // px/s² × s = px/s
        body.Position += body.Velocity * dt;  // px/s × s = px
    }

    // 가속도가 일정할 때만 정확: Δx = v·dt + ½·a·dt²
    public static void StepExact(ref Body body, Vector2 accel, float dt)
    {
        body.Position += body.Velocity * dt + 0.5f * accel * dt * dt;
        body.Velocity += accel * dt;
    }
}
```

#### 3) 흔한 함정 (주의)
- **`px/frame` 단위 사용:** `x += 5`는 144Hz 모니터에서 60Hz보다 2.4배 빨라진다. 속도는 초당(`px/s`) 단위로 적고 `dt`를 곱한다.
- **`dt` 누락 또는 중복 곱셈:** 단위를 주석으로 적어 `px/s² × s = px/s`, `px/s × s = px`가 맞는지 검산한다.
- **$y$축 방향 혼동:** 화면 좌표는 아래가 $+y$, 수학/3D 좌표는 위가 $+y$다. 한 프로젝트 안에서 규칙을 통일한다.
- **거대한 `dt` 스파이크:** 로딩이나 중단점 직후 `dt = 2초`가 들어오면 벽을 건너뛴다. `MaxDeltaTime` 상한을 두거나 고정 간격으로 쪼개 계산한다.

#### 4) 정리
- **한 줄 요약:** *"가속도 × dt로 속도를, 속도 × dt로 위치를 — 단위가 맞으면 식도 맞다."*

---

## 2. 충돌 감지 (`Collision Detection`)

### AABB 충돌 (`AABB Collision`)
- **난이도:** 입문 | **선수 개념:** 없음 (바로 시작 가능)
- **핵심 원리:** **축 정렬 경계 상자(Axis-Aligned Bounding Box)**는 변이 항상 축과 나란하므로, `Min`/`Max` 모서리 두 점 또는 `Center`/`Half`(중심과 반크기) 두 벡터만으로 표현된다. 2D 충돌 판정이 $x$축과 $y$축의 1차원 구간 겹침 두 번(`x겹침 && y겹침`)으로 축소된다.

#### 1) 분리 검사, 민코프스키 합, MTV
- **네 가지 분리 조건 (조기 탈출):** $x$나 $y$ 축에서 하나라도 떨어져 있으면 즉시 `false`를 반환한다. 대부분의 쌍은 멀리 떨어져 있어 첫 비교 한두 번에 끝난다.
- **중심 + 반크기(민코프스키 합):** $B$를 $A$의 반크기 $h_A$만큼 사방으로 부풀린 상자 안에 $A$의 중심이 들어오면 충돌(`|CenterA - CenterB| <= HalfA + HalfB`).
- **침투 깊이(Penetration)와 최소 이동 벡터(MTV):** 두 축의 겹친 양 $p = (h_A + h_B) - |\Delta \text{Center}|$ 중 **더 덜 겹친 축**으로 밀어내는 것이 가장 조금 움직이고도 떨어지는 **MTV**다.

#### 2) 코드 예제 (`Min/Max` · `Box` 겹침 · `MTV`)
```csharp
public readonly record struct Aabb(Vector2 Min, Vector2 Max);

static bool Overlaps(in Aabb a, in Aabb b)
{
    if (a.Max.X < b.Min.X) return false; // ① A가 왼쪽
    if (a.Min.X > b.Max.X) return false; // ② A가 오른쪽
    if (a.Max.Y < b.Min.Y) return false; // ③ A가 위 (y↓)
    if (a.Min.Y > b.Max.Y) return false; // ④ A가 아래
    return true;
}

public readonly record struct Box(Vector2 Center, Vector2 Half);

static bool Overlaps(in Box a, in Box b)
{
    var d = Vector2.Abs(a.Center - b.Center);
    var r = a.Half + b.Half;
    return d.X <= r.X && d.Y <= r.Y;
}

// A를 밀어낼 벡터. 분리되어 있으면 null
static Vector2? Mtv(in Box a, in Box b)
{
    var d = a.Center - b.Center;
    var p = a.Half + b.Half - Vector2.Abs(d);
    if (p.X <= 0 || p.Y <= 0) return null;
    return p.X < p.Y
        ? new Vector2(d.X < 0 ? -p.X : p.X, 0)
        : new Vector2(0, d.Y < 0 ? -p.Y : p.Y);
}
```

#### 3) 흔한 함정과 한계 (주의)
- **회전한 물체:** 회전하면 빈 공간이 커져 거짓 충돌이 늘어난다(OBB + SAT 필요). 다만 정밀 판정 전 **광역 1차 필터(BVH·그리드)**로는 여전히 핵심으로 쓰인다.
- **터널링 (Tunneling):** 한 프레임 이동 거리가 `벽 두께 + 물체 폭`보다 크면 순간 검사에서 한 번도 겹치지 않고 벽을 뚫고 지나간다(연속 충돌 감지/레이캐스트 필요).
- **`<` vs `<=` 경계 맞닿음:** 밀어낸 뒤 정확히 맞닿았을 때 `<=`는 다음 프레임에도 깊이 `0`의 충돌을 내므로 작은 여유(`skin`/`epsilon`)를 둔다.
- **$y$축과 `Top/Bottom` 이름 혼동:** 좌표계마다 위/아래가 반대이므로 `Min`/`Max`로 이름을 붙인다.
- **모든 쌍 전수 검사($O(n^2)$):** 물체 $n$개가 1,000개면 499,500쌍이다. 광역 단계로 후보를 먼저 줄여야 한다.

#### 4) 정리
- **한 줄 요약:** *"축마다 그림자가 겹치는지 보고, 모든 축이 겹치면 덜 겹친 축으로 밀어낸다."*

---

### 원과 구의 충돌 (`Circle & Sphere Collision`)
- **난이도:** 입문 | **선수 개념:** 벡터
- **핵심 원리:** 원은 중심과 반지름만으로 정의되어 회전해도 변하지 않는다. 상자로 범위를 재면 넓이 $4R^2$이 원 넓이 $\pi R^2$보다 약 27% 커서 모서리 적이 억울하게 맞는다. 두 원(또는 구)은 **중심 사이 거리 $\le$ 반지름의 합**일 때 충돌한다.

#### 1) 제곱 거리 비교 · 3D 구 · 상자/캡슐 · 경계 원
- **제곱근(`sqrt`) 생략:** 양변이 $0$ 이상이므로 $\sqrt{dx^2 + dy^2} \le r_A + r_B \iff dx^2 + dy^2 \le (r_A + r_B)^2$. 충돌한 쌍에서 밀어낼 거리가 필요할 때만 제곱근을 계산한다.
- **3D 구 (Sphere):** 2D 식에 $z$ 성분 하나만 추가하면 된다($dx^2 + dy^2 + dz^2 \le (r_A + r_B)^2$).
- **원과 상자 (AABB):** 상자 안에서 원 중심에 가장 가까운 점 $p = \text{Clamp}(c, \text{min}, \text{max})$를 구해 `DistanceSquared(c, p) <= r²`인지 본다(상자를 $r$만큼 부풀린 상자 근사는 둥근 모서리 바깥에서 거짓 충돌이 발생해 틀린다).
- **캡슐 (Capsule):** 선분 $P_0 P_1$에서 반지름 $r$ 이내의 점 집합. 선분 위 가장 가까운 점 $q$를 내적으로 투영·클램핑해 거리를 잰다(Unity `CharacterController`, Unreal `UCapsuleComponent` 등 캐릭터 몸통에 사용).
- **경계 원/구 (Bounding Circle/Sphere):** 복잡한 메시를 감싸는 값싼 1차 필터로, 안 겹치면 정밀 판정을 건너뛴다(Unreal `FBoxSphereBounds`).

#### 2) 코드 예제 (원·구·AABB·캡슐 판정)
```csharp
public readonly record struct Circle(Vector2 Center, float Radius);

static bool Overlaps(in Circle a, in Circle b)
{
    float dx = b.Center.X - a.Center.X;
    float dy = b.Center.Y - a.Center.Y;
    float r = a.Radius + b.Radius;
    return dx * dx + dy * dy <= r * r;
}

public readonly record struct Sphere(Vector3 Center, float Radius);

static bool Overlaps(in Sphere a, in Sphere b)
{
    float r = a.Radius + b.Radius;
    Vector3 d = b.Center - a.Center;
    return d.LengthSquared() <= r * r;
}

static bool Overlaps(in Circle c, in Aabb box)
{
    Vector2 p = Vector2.Clamp(c.Center, box.Min, box.Max);
    return Vector2.DistanceSquared(c.Center, p) <= c.Radius * c.Radius;
}

// 선분 a–b 위에서 점 p에 가장 가까운 점
static Vector2 ClosestOnSegment(Vector2 p, Vector2 a, Vector2 b)
{
    Vector2 ab = b - a;
    float lenSq = ab.LengthSquared();
    if (lenSq == 0) return a;
    float t = Vector2.Dot(p - a, ab) / lenSq;
    return a + ab * Math.Clamp(t, 0f, 1f);
}
```

#### 3) 흔한 함정 (주의)
- **반지름 합 제곱 누락:** `dx*dx + dy*dy <= r`로 쓰면 경계가 $r$이 아니라 $\sqrt{r}$이 되어 $r=1$일 때만 우연히 맞고 단위·크기를 바꾸면 터진다.
- **중심이 정확히 겹침:** `|B - A| = 0`일 때 방향 벡터를 정규화하면 $0$으로 나누어 `NaN`이 퍼지므로 임의 방향을 정해 둔다.
- **비균등 스케일:** $x$만 2배 늘리면 타원이 되므로 구/원 콜라이더는 최대 축 스케일로 반지름을 키우거나(Unity `SphereCollider`), 길쭉한 물체는 캡슐을 쓴다.
- **피벗과 콜라이더 오프셋:** 발밑 피벗에 원 중심을 두면 판정이 아래로 치우치므로 오프셋으로 몸통 가운데에 맞춘다.

#### 4) 정리
- **한 줄 요약:** *"중심 사이 거리의 제곱을 반지름 합의 제곱과 비교한다."*

---

### 분리축 정리 (`Separating Axis Theorem (SAT)`)
- **난이도:** 중급 | **선수 개념:** 내적, AABB 충돌
- **핵심 정리:** 두 **볼록(Convex)** 도형이 겹치지 않으면 두 그림자(투영 구간)가 떨어져 보이는 축(**분리축**)이 반드시 하나 이상 존재한다. 반대로 **모든 후보 축에서 그림자가 겹치면 충돌**이다.

#### 1) 투영 · 검사할 축 · MTV · 원/오목 도형
- **그림자 구간 계산:** 축 벡터 $\mathbf{a}$ 위로 꼭짓점을 내적($v \cdot \mathbf{a}$)해 최솟값과 최댓값 `[Min, Max]`를 구한다.
- **검사할 축 (2D 다각형):** 무한한 각도를 다 볼 필요 없이 **두 도형의 변 법선(Normal) 벡터**만 검사한다(`e = (x, y)` $\to$ 법선 `(-y, x)`).
  - 삼각형 vs 사각형: $3 + 4 = 7$개.
  - 회전 상자(OBB) vs OBB: 평행한 변은 같은 축이므로 $2 + 2 = 4$개.
  - AABB vs AABB: $x, y$ 2개(AABB 판정은 SAT의 특수 사례).
  - 3D에서는 면 법선에 더해 두 도형 모서리의 외적 방향까지 후보 축이 된다(3D 상자끼리 15개).
- **MTV 계산:** 단위 벡터로 정규화된 모든 축에서 겹침을 확인한 뒤, `toPos = maxB - minA`, `toNeg = maxA - minB` 중 작은 값 `depth = min(toPos, toNeg)`가 가장 작은 축이 MTV 방향과 크기가 된다.
- **원 vs 다각형:** 원은 변이 없으므로 다각형 변 법선 외에 **원 중심 $\to$ 가장 가까운 꼭짓점 방향 축 1개**를 추가한다(원의 그림자는 $[c \cdot \hat{\mathbf{a}} - r, c \cdot \hat{\mathbf{a}} + r]$).
- **오목 도형의 한계:** SAT는 오목 도형을 볼록 껍질(Convex Hull)로 보므로 홈 안의 물체에 거짓 충돌을 낸다. 오목 도형은 여러 **볼록 조각으로 분해(Convex Decomposition)**해 검사한다(Unity `MeshCollider`의 `Convex` 옵션).

#### 2) 코드 예제 (투영 및 SAT 겹침 검사)
```csharp
// 그림자 구간 [Min, Max]
static (float Min, float Max) Project(Vector2[] poly, Vector2 axis)
{
    float min = float.MaxValue;
    float max = float.MinValue;
    foreach (var v in poly)
    {
        float s = Vector2.Dot(v, axis);
        min = MathF.Min(min, s);
        max = MathF.Max(max, s);
    }
    return (min, max);
}

static bool Overlaps(Vector2[] a, Vector2[] b)
    => !HasSeparatingAxis(a, b) && !HasSeparatingAxis(b, a);

static bool HasSeparatingAxis(Vector2[] poly, Vector2[] other)
{
    for (int i = 0; i < poly.Length; i++)
    {
        Vector2 e = poly[(i + 1) % poly.Length] - poly[i];
        var axis = new Vector2(-e.Y, e.X);      // 변의 법선
        var (minA, maxA) = Project(poly, axis);
        var (minB, maxB) = Project(other, axis);
        if (maxA < minB || maxB < minA) return true; // 틈 발견 → 분리
    }
    return false;
}
```

#### 3) 흔한 함정 (주의)
- **로컬 좌표 그대로 투영:** 반드시 회전·이동을 적용한 **월드 좌표 꼭짓점**을 투영한다.
- **정규화 안 한 축으로 겹친 양 비교:** 단순 겹침 판정은 정규화가 필요 없지만, MTV를 구할 때는 축 길이를 `1`로 정규화해야 겹친 깊이를 공정하게 비교할 수 있다.
- **MTV 방향을 중심 차이로만 결정:** 얇은 도형이 깊이 박히면 중심 차이 방향이 더 깊은 쪽을 가리킬 수 있으므로 `toPos`와 `toNeg` 중 작은 쪽으로 방향·거리를 함께 정한다.
- **지난 프레임 분리축 캐싱:** 연속 프레임에서 대부분 분리된 쌍은 지난 프레임의 분리축을 먼저 검사해 즉시 조기 탈출한다.

#### 4) 정리
- **한 줄 요약:** *"틈이 보이는 축을 하나라도 찾으면 분리, 끝까지 못 찾으면 충돌."*

---

## 3. 충돌 응답 (`Collision Response`)

### 충돌 응답 (`Collision Response & Restitution`)
- **난이도:** 중급 | **선수 개념:** 원과 구의 충돌, 운동학 기초
- **핵심 원리:** 충돌 감지 후 위치만 보정하면 속도가 여전히 서로를 향하므로 다음 프레임에 또 파고들어 달라붙는다. 물리적 충돌 응답은 **① 위치 보정(겹침 해소)**과 **② 속도 해소(법선 방향 충격량)** 두 단계로 수행한다.

#### 1) 충돌 정보 · 위치 보정 · 충격량 공식 유도
- **충돌 정보 (원 두 개 기준):**
  $$\mathbf{n} = \frac{B - A}{|B - A|}, \quad d = r_A + r_B - |B - A|$$
- **① 위치 보정:** 역질량($1/m$, 고정 물체는 `InvMass = 0`) 비율로 나누어 밀어낸다. 실전에서는 떨림을 막기 위해 허용 겹침(`Slop`)을 빼고 보정 비율(`Percent`, Box2D 계열 약 20%, 예제 60%)만큼만 민다.
  $$\Delta A = -\mathbf{n} \cdot d \cdot \frac{1/m_A}{1/m_A + 1/m_B}, \quad \Delta B = +\mathbf{n} \cdot d \cdot \frac{1/m_B}{1/m_A + 1/m_B}$$
- **② 분리 검사 (상대 속도):** 법선 방향 상대 속도 $v_n = (\mathbf{v}_B - \mathbf{v}_A) \cdot \mathbf{n}$일 때, $v_n > 0$이면 이미 서로 멀어지는 중이므로 **충격량을 주지 않고 건너뛴다**.
- **③ 충격량 $j$ 유도 (뉴턴의 반발 법칙):** 충돌 후 법선 상대 속도가 $v_n' = -e \cdot v_n$ ($e \in [0, 1]$ 반발 계수: `0`은 안 튕김, `1`은 완전 탄성)이 되도록 $\mathbf{v}_A' = \mathbf{v}_A - \frac{j}{m_A}\mathbf{n}$, $\mathbf{v}_B' = \mathbf{v}_B + \frac{j}{m_B}\mathbf{n}$을 대입해 풀면:
  $$j = \frac{-(1 + e) \cdot v_n}{\frac{1}{m_A} + \frac{1}{m_B}}$$
- **보존 법칙:** 반대 방향·같은 크기의 충격량을 주므로 **운동량은 항상 보존**되며, **운동 에너지는 $e = 1$일 때만 보존**된다. 법선 방향만 바꾸므로 접선 속도는 그대로 남는다(접선은 마찰이 담당).

#### 2) 코드 예제 (원 두 개의 충돌 응답 전체)
```csharp
public sealed class Body
{
    public Vector2 Position, Velocity;
    public float Radius;
    public float InvMass;   // 1/질량 (고정 물체: 0)
}

const float Slop = 0.01f, Percent = 0.6f; // 허용 겹침(m), 보정 비율

static void Resolve(Body a, Body b, float e)
{
    // ① 충돌 정보: 법선 n(A→B)과 침투 깊이
    Vector2 delta = b.Position - a.Position;
    float dist = delta.Length();
    float depth = a.Radius + b.Radius - dist;
    if (depth <= 0) return;
    Vector2 n = dist > 0 ? delta / dist : Vector2.UnitX;
    float invSum = a.InvMass + b.InvMass;
    if (invSum == 0) return;                // 둘 다 고정

    // ② 위치 보정: 역질량 비율로 나눠 밀어낸다
    float k = MathF.Max(depth - Slop, 0) * Percent / invSum;
    a.Position -= n * (k * a.InvMass);
    b.Position += n * (k * b.InvMass);

    // ③ 법선 방향 상대 속도: 멀어지는 중이면 끝
    float vn = Vector2.Dot(b.Velocity - a.Velocity, n);
    if (vn > 0) return;

    // ④ 충격량 크기 및 ⑤ 적용
    float j = -(1 + e) * vn / invSum;
    a.Velocity -= n * (j * a.InvMass);
    b.Velocity += n * (j * b.InvMass);
}
```

#### 3) 흔한 함정 (주의)
- **분리 검사 누락:** 이미 멀어지는 쌍에 충격량을 또 주면 반발이 되돌려져 물체가 달라붙는다.
- **위치 보정 100% 적용:** 매 프레임 깊이 전체를 밀어내면 쌓인 물체가 떨린다(`Slop` + `Percent` 사용).
- **무한 질량을 `PositiveInfinity`로 표현:** $0 \times \infty = \text{NaN}$ 버그를 일으키므로 질량 대신 **역질량(`InvMass = 0`)**을 저장한다.
- **법선 방향(`A→B` vs `B→A`) 혼동:** 부호가 뒤집히면 물체가 서로를 빨아들인다.
- **반발 계수 결합 규칙 & 다수 접촉:** 엔진마다 재질 결합 규칙(Box2D는 최댓값, Unity 기본은 평균)이 다르며, 여러 접촉이 얽힐 때는 모든 접촉을 여러 번 반복해 수렴시키는 **순차 충격량(Sequential Impulse) 솔버**를 사용한다.

#### 4) 정리
- **한 줄 요약:** *"겹친 만큼 떼어 놓고, 다가오는 중일 때만 법선 방향으로 충격량을 나눠 준다."*

---

### 마찰 (`Friction`)
- **난이도:** 중급 | **선수 개념:** 충돌 응답
- **핵심 원리:** 충돌 응답은 법선 방향 속도만 바꾸므로 마찰이 없으면 모든 바닥이 얼음판이 된다. 접촉점 상대 속도의 접선 성분 $\mathbf{v}_t = \mathbf{v}_{\text{rel}} - (\mathbf{v}_{\text{rel}} \cdot \mathbf{n})\mathbf{n}$을 줄이는 것이 마찰이다.

#### 1) 쿨롱 마찰 법칙 · 마찰 원뿔 · 접선 충격량
- **쿨롱 마찰 모델:** 수직 항력 $N$에 대해 정지 마찰은 미는 힘 $P$를 버티는 만큼만 작용하며 최대 $\mu_s N$을 넘을 수 없고, 미끄러지기 시작하면 운동 마찰 $f = \mu_k N$으로 줄어든다(보통 $\mu_k < \mu_s$).
- **경사면과 마찰 원뿔:** 경사각 $\theta$에서 미끄러지지 않을 조건은 $mg \sin \theta \le \mu_s mg \cos \theta \iff \tan \theta \le \mu_s$로 질량과 무관하다. 면이 내는 힘은 법선에서 $\arctan \mu_s$ 각도 원뿔 안쪽에만 있을 수 있다.
- **솔버 안의 접선 충격량 $j_t$:** 접선 상대 속도를 $0$으로 만드는 충격량을 구한 뒤, 같은 접촉의 법선 충격량 $j_n$이 정한 쿨롱 한계로 자른다(Clamp).
  $$j_t = \frac{-v_t}{\frac{1}{m_A} + \frac{1}{m_B}}, \quad j_t \leftarrow \text{clamp}(j_t, -\mu j_n, +\mu j_n)$$
  한계 안쪽이면 정지 마찰(붙잡음), 한계에 걸리면 운동 마찰(감속하며 미끄러짐)이 된다.

#### 2) 코드 예제 (단일 접촉 마찰 & 반복 솔버 누적 충격량 클램프)
```csharp
// ① 단일 접촉 마찰 (Resolve 마지막에 ApplyFriction(a, b, n, j); 호출)
static void ApplyFriction(Body a, Body b, Vector2 n, float jn)
{
    float mu = MathF.Sqrt(a.Friction * b.Friction); // Box2D 방식 계수 섞기
    Vector2 vRel = b.Velocity - a.Velocity;
    Vector2 vt = vRel - Vector2.Dot(vRel, n) * n;
    float speed = vt.Length();
    if (speed < 1e-6f) return;

    Vector2 t = vt / speed;                         // 미끄러지는 방향
    float jt = speed / (a.InvMass + b.InvMass);
    jt = MathF.Min(jt, mu * jn);                    // 쿨롱 한계: |jt| ≤ μ·jn
    a.Velocity += t * (jt * a.InvMass);
    b.Velocity -= t * (jt * b.InvMass);
}

// ② 반복 솔버: 누적 충격량 Jt, Jn 클램프
static void SolveVelocities(List<Contact> contacts, int iterations)
{
    foreach (var c in contacts) c.Jn = c.Jt = 0;
    for (int i = 0; i < iterations; i++)
        foreach (var c in contacts)
        {
            Vector2 n = c.Normal, t = new(-n.Y, n.X);
            float invSum = c.A.InvMass + c.B.InvMass;
            // 마찰 먼저: 누적 Jt를 [-μ·Jn, +μ·Jn]으로 자름
            float vt = Vector2.Dot(c.B.Velocity - c.A.Velocity, t);
            float oldT = c.Jt, max = c.Mu * c.Jn;
            c.Jt = Math.Clamp(oldT - vt / invSum, -max, max);
            Apply(c, t, c.Jt - oldT);
            // 법선 나중에: 누적 Jn ≥ 0 (밀기만 함)
            float vn = Vector2.Dot(c.B.Velocity - c.A.Velocity, n);
            float oldN = c.Jn;
            c.Jn = MathF.Max(oldN - vn / invSum, 0);
            Apply(c, n, c.Jn - oldN);
        }
}
```

#### 3) 흔한 함정과 엔진 설정 (주의)
- **반복 솔버에서 증분(Delta)만 자르기:** 반복마다 증분을 $\pm \mu J_n$으로 자르면 총합이 반복 횟수만큼 세져 경사면에서 미끄러지지 않는다. 반드시 **누적 충격량 `c.Jt`를 클램핑**한 뒤 변화량(`c.Jt - oldT`)만 속도에 반영한다.
- **벽에 달라붙는 캐릭터:** 점프 중 벽 쪽 입력을 계속 주면 법선 충격량이 생겨 벽 마찰이 낙하를 붙잡는다. 캐릭터 콜라이더는 마찰 `0` 재질이나 전용 컨트롤러를 쓴다.
- **한계에 $m \cdot g$ 고정 사용:** 경사면($\cos \theta$)이나 위에 쌓인 무게를 반영하려면 실제 법선 충격량 $j_n$을 써야 한다.
- **감쇠(Damping)로 마찰 대신하기:** `Velocity *= 0.98f`는 공중에서도 감속되며 프레임레이트에 종속된다.
- **3D 마찰 피라미드 & 계수 결합:** 3D에서 두 접선 축을 따로 자르면 대각선 최대 마찰이 $\sqrt{2}$배 커진다. 또한 두 재질 결합 규칙(Box2D $\sqrt{\mu_1 \mu_2}$, Unity 기본 평균 등)을 확인한다.

#### 4) 정리
- **한 줄 요약:** *"법선 충격량이 정해 준 한계 μ·jn 안에서 접선 속도를 지운다."*

---

### 제약과 조인트 (`Constraints & Joints`)
- **난이도:** 심화 | **선수 개념:** 충돌 응답
- **핵심 원리:** 래그돌의 뼈나 사슬을 스프링으로 이으면 약할 땐 고무처럼 늘어나고, 세게 하면 고정 타임스텝($1/60$초)에서 폭발한다($\sqrt{k/m} \cdot \Delta t < 2$ 조건). 대신 **제약(Constraint)**은 "두 점 사이 거리는 항상 $L$" 같은 조건을 충격량으로 직접 만족시킨다.

#### 1) 제약 함수 $C$, 속도 조건 $\dot{C}$, 충격량 $\lambda$, 바움가르테 안정화
- **제약 함수와 속도 조건:** 거리 제약은 $C = |p_B - p_A| - L = 0$이며, 변화율은 $\dot{C} = \mathbf{n} \cdot (\mathbf{v}_B - \mathbf{v}_A) = 0$($\mathbf{n}$은 $A \to B$ 단위 벡터).
- **충격량 $\lambda$:** 충돌 응답의 $j$와 완전히 같은 형태로 푼다(유효 질량 $= 1/(1/m_A + 1/m_B)$).
  $$\lambda = \frac{-\dot{C}}{\frac{1}{m_A} + \frac{1}{m_B}}$$
  - **접촉($|d| - (r_A+r_B) \ge 0$):** $\lambda \ge 0$ (밀기만).
  - **막대($|d| - L = 0$):** 제한 없음 (밀고 당김).
  - **로프($|d| - L \le 0$):** $\lambda \le 0$ (당기기만, 느슨하면 건너뜀).
- **드리프트와 바움가르테 안정화 (Baumgarte Stabilization):** $\dot{C} = 0$만 지키면 접선 방향 이동으로 반지름이 매 스텝 약 $(v\Delta t)^2 / 2L$씩 새는 **드리프트(Drift)**가 생긴다. 위치 오차 $C$의 일부 $\beta$(보통 `0.1 ~ 0.3`, Box2D 기본 `0.2`)를 되돌리는 목표 속도를 더한다.
  $$\lambda = \frac{-(\dot{C} + \beta \cdot C / \Delta t)}{\frac{1}{m_A} + \frac{1}{m_B}}$$
- **조인트 종류:** 막대(거리), 로프, 슬라이더($d \cdot \perp = 0$), 핀($p_B - p_A = 0$), 그리고 강체 역학 기반의 힌지·바퀴·모터 등.
- **반복 솔버(가우스-자이델):** 사슬처럼 여러 제약이 연결되면 모든 제약을 여러 번(예: 10회) 반복해 수렴시킨다.
- **위치 기반 대안 (PBD / XPBD):** 속도 대신 위치를 직접 옮겨 $C = 0$을 맞춘 뒤 속도를 유도하는 방식(Jakobsen 2001). 폭발하지 않고 드리프트가 없으나, 반복 횟수·$\Delta t$에 강성이 의존하는 문제를 **XPBD(2016)**가 해결했다.

#### 2) 코드 예제 (거리 조인트 · 월드 스텝 · 위치 기반 투영)
```csharp
public sealed class Particle
{
    public Vector2 Position, Velocity;
    public float InvMass = 1;   // 고정점: 0
}

public sealed class DistanceJoint
{
    public Particle A = null!, B = null!;
    public float Length;

    public void Solve(float dt, float beta)
    {
        Vector2 d = B.Position - A.Position;
        float len = d.Length();
        if (len < 1e-6f) return;            // NaN 방지
        Vector2 n = d / len;
        float c = len - Length;
        float cDot = Vector2.Dot(B.Velocity - A.Velocity, n);
        float bias = beta / dt * c;         // 바움가르테 안정화
        float invSum = A.InvMass + B.InvMass;
        if (invSum == 0) return;

        float lambda = -(cDot + bias) / invSum;
        A.Velocity -= n * (lambda * A.InvMass);
        B.Velocity += n * (lambda * B.InvMass);
    }
}

public sealed class World
{
    public List<Particle> Particles = new();
    public List<DistanceJoint> Joints = new();
    public Vector2 Gravity = new(0, -9.8f);
    public int Iterations = 10;
    public float Beta = 0.2f;

    public void Step(float dt)
    {
        foreach (var p in Particles)
            if (p.InvMass > 0) p.Velocity += Gravity * dt;
        for (int i = 0; i < Iterations; i++)
            foreach (var j in Joints) j.Solve(dt, Beta);
        foreach (var p in Particles)
            p.Position += p.Velocity * dt;
    }
}

// 위치 기반 대안(PBD)
static void Project(DistanceJoint j)
{
    Vector2 d = j.B.Position - j.A.Position;
    float len = d.Length();
    float invSum = j.A.InvMass + j.B.InvMass;
    if (len < 1e-6f || invSum == 0) return;
    float k = (len - j.Length) / (len * invSum);
    j.A.Position += d * (k * j.A.InvMass);
    j.B.Position -= d * (k * j.B.InvMass);
}
```

#### 3) 흔한 함정 (주의)
- **큰 질량비:** 1kg 고리 10개 끝에 20kg 추를 달면 반복 8회로 사슬이 약 14% 늘어난다. 질량비를 `10:1` 안쪽으로 두거나 반복 횟수/서브스텝을 늘린다.
- **과도한 $\beta$ 값:** $\beta$를 1 가까이 올리면 `bias`가 에너지를 더해 제약이 떨린다(`0.1 ~ 0.3` 권장).
- **`NaN`의 두 입구:** 두 점이 겹쳐 길이 `0`일 때와 두 점이 모두 고정(`invSum == 0`)일 때를 반드시 건너뛴다.
- **래그돌 관절 역꺾임:** 뼈 길이 제약만으로는 무릎이 뒤로 접히므로 최소 거리 부등식 제약이나 각도 제한(Unity `CharacterJoint`의 twist·swing 한계)을 둔다.

#### 4) 정리
- **한 줄 요약:** *"지켜야 할 조건을 C = 0으로 쓰고, 충돌 응답과 같은 모양의 충격량으로 Ċ를 0에 맞추기를 반복한다."*
