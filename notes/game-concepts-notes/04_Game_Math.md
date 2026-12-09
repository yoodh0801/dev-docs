[← 이전: 03. 게임 루프 & 아키텍처](./03_Game_Loop_Architecture.md) | [라이브러리 홈](./README.md) | [다음: 05. 게임 알고리즘 & 자료구조 →](./05_Algorithms_Data_Structures.md)

---

# 04. 게임 수학 (`Game Math`) — 4개 개념

> **분야 설명:** 위치, 방향, 회전, 움직임을 표현하는 게임 개발의 언어

---

## 1. 벡터와 삼각함수 (`Vectors & Trigonometry`)

### 1.1 벡터 (`Vectors`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있음
- **핵심 주제:** 덧셈·뺄셈, 스칼라 곱, 크기(길이), 정규화(Normalization), 대각선 이동 버그

#### 핵심 원리 및 공식
- **벡터의 정의:** 크기(magnitude)와 방향(direction)을 동시에 가진 양. 2D에서는 두 성분 $(x, y)$로 표현하며, 화살표를 어디에 그리든 방향과 길이가 같으면 동일한 벡터다. 위치(점)는 원점에서 그 점까지의 위치 벡터로 나타낸다. *(참고: 수학 좌표는 $y$가 위로 증가하지만, 화면 좌표는 보통 $y$가 아래로 증가하므로 주의한다.)*
- **덧셈 (이어 붙이기):** $\mathbf{a} + \mathbf{b} = (a_x + b_x,\; a_y + b_y)$
  - 머리에 꼬리를 이어 붙이는 연산. 합의 길이는 두 길이의 합보다 클 수 없으며, 같은 방향일 때만 같아진다.
  - 게임 활용: 걷는 속도 + 바람 = 실제 이동, `위치 + 속도 × dt = 다음 위치`.
- **뺄셈 (A에서 B로 가는 화살표):** $\text{도착} - \text{출발} = \mathbf{B} - \mathbf{A}$
  - $A$에서 출발해 $B$에 닿는 방향 벡터를 구하며, 그 길이가 두 점 사이의 거리다.
  - 예: 적이 플레이어를 바라보거나 추적하려면 `player - enemy`.
- **스칼라 곱과 크기:**
  - 숫자 하나(스칼라 $k$)를 곱하면 방향은 그대로 두고 길이만 $k$배가 된다($k < 0$이면 방향이 반전된다).
  - 벡터의 크기(길이)는 피타고라스 정리로 구한다:
    $$|\mathbf{v}| = \sqrt{x^2 + y^2}$$
- **정규화 (`Normalization`):**
  - 벡터를 자기 길이로 나누어 길이가 `1`인 **단위 벡터(unit vector)** $\hat{\mathbf{v}}$를 만든다:
    $$\hat{\mathbf{v}} = \frac{\mathbf{v}}{|\mathbf{v}|}$$
  - “어느 쪽으로”($\hat{\mathbf{v}}$)와 “얼마나 빠르게”(속력 $s$)를 분리해 두면, 속도는 항상 $\hat{\mathbf{v}} \times s$로 구성할 수 있다.
- **게임 적용 — 목표 추적 & 대각선 이동 버그:**
  - 추적·투사체·이동 명령의 기본 공식:
    ```text
    dir = normalize(target - pos)
    pos += dir * speed * dt
    ```
    정규화를 빼먹으면 `target - pos`의 거리 값이 속력에 그대로 섞여 멀수록 순간이동처럼 빠르고 가까울수록 기어가게 된다.
  - **대각선 이동이 41% 더 빠른 버그:** `→`와 `↑`를 동시에 누르면 입력 벡터가 $(1, 1)$이 되고 길이가 $\sqrt{2} \approx 1.41$이 되어 대각선으로만 약 41% 더 빨리 달린다. 입력 벡터를 정규화하면 해결된다. *(단, 아날로그 스틱은 살짝 기울인 느린 이동을 살려야 하므로 무조건 정규화하지 않고 길이가 `1`을 넘을 때만 `1`로 잘라 낸다.)*

#### 코드 예제 (`System.Numerics.Vector2`)
```csharp
// 기본 연산은 성분끼리 계산한다
Vector2 aToB = b - a;          // a에서 b로 가는 화살표
Vector2 twice = v * 2f;        // 방향 그대로, 길이만 2배
float length = v.Length();     // √(x² + y²)

static Vector2 SafeNormalize(Vector2 v)
{
    float len = v.Length();
    return len > 1e-6f ? v / len : Vector2.Zero; // 0으로 나누기 방지
}

// 목표를 향해 일정한 속력으로 (지나치지 않게)
static Vector2 MoveTowards(Vector2 pos, Vector2 target, float maxStep)
{
    Vector2 toTarget = target - pos;
    float dist = toTarget.Length();
    if (dist <= maxStep) return target;
    return pos + toTarget * (maxStep / dist);  // = 방향 × 한 걸음
}

// 키 입력 → 속도 (화면 좌표: y는 아래로 +, 키 상태는 0 또는 1)
var input = new Vector2(right - left, down - up);
Vector2 velocity = SafeNormalize(input) * speed;  // 대각선도 같은 속력
position += velocity * dt;
```
- **참고:** 기본 `Vector2.Normalize`는 영벡터에서 `NaN`을 반환해 위치에 퍼질 수 있으므로 `SafeNormalize`처럼 길이를 먼저 확인해야 한다. (Unity의 `.normalized`는 영벡터에 영벡터를 돌려주며, `Vector2.MoveTowards` / Godot의 `MoveToward()`·`Normalized()`가 같은 역할을 한다.)

#### 흔한 함정 (`주의`)
- **영벡터 정규화:** 목표 위에 정확히 서 있으면 `target - pos = (0, 0)`. 0으로 나누면 `NaN`이 발생해 물체가 화면에서 사라진다. 길이가 `1e-6f` 이하인지 먼저 확인한다.
- **뺄셈 순서 뒤집기:** `enemy - player`로 추적하면 적이 반대로 도망친다. 항상 **도착 - 출발**.
- **거리 비교에 제곱근($\sqrt{\;\;}$) 사용:** “반지름 $r$ 안인가?”를 판정할 때는 $x^2 + y^2 < r^2$ (`LengthSquared()`, Unity `sqrMagnitude`)으로 충분하다. 수천 번 반복할 때 제곱근 연산을 아낄 수 있다.
- **점 + 점:** `점 - 점 = 벡터`, `점 + 벡터 = 점`이다. 두 위치 좌표를 단순히 더한 값은 원점 위치에 따라 달라지는 무의미한 값이다(가중치 합이 1인 평균은 예외).

#### 정리 및 한 줄 요약
- **정리:** 벡터는 방향+크기(2D `(x, y)`), 덧셈은 이어 붙이기, `B - A`는 A→B 벡터, 스칼라 곱은 크기 배율(음수면 반전), 크기 비교만 할 땐 제곱 길이, 정규화로 단위 벡터를 만든 뒤 `방향 × 속력 × dt`로 이동한다.
- **한 줄 요약:** “방향은 정규화로, 거리는 뺄셈으로, 속력은 따로 곱한다.”

---

### 1.2 내적 (`Dot Product`)
- **난이도:** 입문 | **선수 개념:** 벡터
- **핵심 주제:** 성분 공식, $|a||b|\cos\theta$, 투영(Projection)과 벽 미끄러짐, 앞/뒤·시야각(FOV) 판정, $N \cdot L$ 램버트 조명

#### 핵심 원리 및 공식
- **왜 내적을 쓰는가:** 시야(적이 나를 보나?), 백스탭(앞/뒤), 조명, 벽 미끄러짐 같은 “방향이 얼마나 같은가” 질문을 `atan2` 각도 뺄셈으로 풀면 $\pm 180^\circ$ 경계에서 쉽게 틀린다. 내적은 숫자 하나(스칼라)로 훨씬 싸고 안전하게 답한다.
- **성분 공식:** 같은 성분끼리 곱해 모두 더한다(2D는 곱셈 2번, 덧셈 1번; 3D는 $+ a_z b_z$):
  $$\mathbf{a} \cdot \mathbf{b} = a_x b_x + a_y b_y$$
- **기하학적 의미:**
  $$\mathbf{a} \cdot \mathbf{b} = |\mathbf{a}| |\mathbf{b}| \cos\theta$$
  - **부호 판정 (각도 $\theta$):**
    - **양수:** $\theta < 90^\circ$ (대체로 같은 쪽 / 전방)
    - **`0`:** $\theta = 90^\circ$ (정확히 직각)
    - **음수:** $\theta > 90^\circ$ (대체로 반대쪽 / 후방)
  - 두 벡터가 모두 **단위 벡터**라면 길이 곱이 1이므로 $\mathbf{a} \cdot \mathbf{b} = \cos\theta$ 그 자체가 된다.
- **투영(Projection)과 벽 미끄러짐:**
  - $\mathbf{b}$를 단위 벡터 $\hat{\mathbf{b}}$로 만들면 $\mathbf{a} \cdot \hat{\mathbf{b}}$는 $\mathbf{a}$를 $\mathbf{b}$ 방향 직선에 수직으로 떨어뜨린 그림자의 길이다:
    $$\text{투영} = (\mathbf{a} \cdot \hat{\mathbf{b}}) \hat{\mathbf{b}}$$
  - 벽의 법선 $\hat{\mathbf{n}}$과 이동 속도 $\mathbf{v}$가 있을 때, 벽으로 파고드는 성분을 제거한 벽 미끄러짐 속도는 $\mathbf{v} - (\mathbf{v} \cdot \hat{\mathbf{n}})\hat{\mathbf{n}}$이다.
- **게임 활용 3가지:**
  1. **앞/뒤 판정 (백스탭):** 경비병 정면 $\mathbf{f}$와 $\mathbf{d} = \mathbf{P} - \mathbf{G}$의 내적 부호만 보면 된다. 길이는 양수라 부호를 바꾸지 않으므로 **정규화가 불필요**하다.
  2. **시야각(FOV) 판정:** 사거리 검사 후 $\mathbf{d}$를 정규화한 $\hat{\mathbf{d}}$와 정면 단위 벡터 $\mathbf{f}$의 내적을 미리 계산해 둔 임계값과 비교한다:
     $$\mathbf{f} \cdot \hat{\mathbf{d}} \ge \cos\left(\frac{\text{FOV}}{2}\right)$$
     `acos` 호출 없이 각도 안에 있는지 판정할 수 있다.
  3. **조명 (`N · L`, 램버트 확산 조명):** 표면 법선 $\mathbf{N}$과 표면→빛 방향 $\mathbf{L}$이 단위 벡터일 때 빛을 정면으로 받을수록 밝아진다:
     $$\text{밝기} = \max(0,\; \mathbf{N} \cdot \mathbf{L})$$

#### 코드 예제
```csharp
static float Dot(Vector2 a, Vector2 b) => a.X * b.X + a.Y * b.Y;

// 1) 앞/뒤: 부호만 보면 되므로 정규화 불필요
static bool IsInFront(Guard g, Vector2 target) =>
    Dot(g.Facing, target - g.Position) > 0;

// 2) 시야각 90°: 단위 벡터의 내적을 cos(45°)와 비교
const float CosHalfFov = 0.70710677f;
static bool CanSee(Guard g, Vector2 target, float range)
{
    Vector2 d = target - g.Position;
    float dist = d.Length();
    if (dist > range) return false;
    if (dist < 1e-6f) return true;               // 같은 자리
    return Dot(g.Facing, d / dist) >= CosHalfFov;
}

// 3) 램버트 조명: n, l 모두 단위 벡터
static float Lambert(Vector3 n, Vector3 l) =>
    MathF.Max(0, Vector3.Dot(n, l));

// 4) 각도가 꼭 필요하면: clamp 후 acos
static float AngleBetween(Vector2 a, Vector2 b) => MathF.Acos(
    Math.Clamp(Dot(a, b) / (a.Length() * b.Length()), -1f, 1f));
```

#### 흔한 함정 (`주의`)
- **정규화를 잊음:** 길이가 섞이면 내적은 $\cos\theta$가 아니다. 시야 판정이 거리에 따라 달라지고, 조명 밝기가 `1`을 초과한다. 비교 전 단위 벡터 여부를 확인한다.
- **`acos` 전에 `clamp` 안 함:** 정규화한 두 벡터의 내적이 부동소수점 반올림 오차로 `1.0000001`이 되면 `MathF.Acos`가 `NaN`을 반환한다. 항상 `[-1, 1]`로 자른다.
- **좌우는 모른다:** 내적은 $0^\circ \sim 180^\circ$ 사잇각의 크기만 알려 준다. 목표가 왼쪽인지 오른쪽인지는 2D 외적($a_x b_y - a_y b_x$)의 부호로 판별한다.
- **뒷면의 음수 빛:** $\mathbf{N} \cdot \mathbf{L} < 0$을 그대로 더하면 다른 광원이나 주변광을 깎아 먹어 뒷면이 비정상적으로 어두워진다. 반드시 `max(0, ·)` (셰이더에서는 `saturate(dot(N, L))`)로 자른다.

#### 정리 및 한 줄 요약
- **정리:** $\mathbf{a} \cdot \mathbf{b} = a_x b_x + a_y b_y = |\mathbf{a}||\mathbf{b}|\cos\theta$. 앞/뒤는 부호만 보고, 시야각은 $\mathbf{f} \cdot \hat{\mathbf{d}} \ge \cos(\text{fov}/2)$, 투영은 $(\mathbf{a} \cdot \hat{\mathbf{b}})\hat{\mathbf{b}}$, 조명은 $\max(0, \mathbf{N} \cdot \mathbf{L})$를 사용한다.
- **한 줄 요약:** “곱해서 더한 숫자 하나가 두 방향이 얼마나 닮았는지 알려 준다.”

---

## 2. 보간과 곡선 (`Interpolation & Curves`)

### 2.1 선형 보간 (`Linear Interpolation (Lerp)`)
- **난이도:** 입문 | **선수 개념:** 없음 (알면 좋은 것: 벡터)
- **핵심 주제:** `lerp(a, b, t)`, 외삽(Extrapolation)과 Clamp, 역보간·리맵, 벡터·색 보간, 프레임 레이트에 독립적인 감쇠 추적

#### 핵심 원리 및 공식
- **핵심 공식:** 시작값 $a$와 끝값 $b$ 사이를 진행 비율 $t \in [0, 1]$로 섞는다($b < a$여도 성립):
  $$\text{lerp}(a, b, t) = a + (b - a) \cdot t = (1 - t) \cdot a + t \cdot b$$
  - $t = 0 \implies a$, $t = 1 \implies b$, $t = 0.5 \implies$ 정중앙.
  - $t$가 $[0, 1]$ 밖이면 **외삽(extrapolation)** 이 되어 구간 밖의 점이 나온다. 넘치면 안 될 때만 `t`를 $[0, 1]$로 자른다(`Clamp`).
- **역보간 (`InverseLerp`)과 리맵 (`Remap`):**
  - 값 $v$가 구간 $[a, b]$의 몇 % 지점인지 비율 $t$를 되찾는 공식:
    $$t = \frac{v - a}{b - a}$$
  - 그 $t$로 다른 범위 $[c, d]$에 다시 `lerp`하면 **리맵(Remap)** 이 된다(예: 거리 $2 \sim 10\,\text{m}$를 음량 $1 \to 0$으로 매핑):
    $$\text{remap}(v) = \text{lerp}(c, d, \text{invLerp}(a, b, v))$$
- **벡터와 색 보간:** 벡터는 $x, y$ 성분을, 색은 $R, G, B$ 성분을 각각 `lerp`한다. *(참고: 단위 방향 벡터를 성분별로 섞으면 중간에서 길이가 줄어들고, RGB 직선 보간은 중간색이 칙칙해질 수 있다.)*
- **매 프레임 추적과 프레임 레이트 독립성:**
  - `x = lerp(x, target, f)`를 매 프레임 호출하면 남은 거리가 매 프레임 $(1 - f)$배로 줄며 부드럽게 감속한다. 이론상 `0`이 되지 않으므로 “충분히 가까우면 목표에 딱 맞추기”가 필요하다.
  - **프레임 레이트에 묶이는 문제 해결:** 60fps에서 매 프레임 $f$만큼 따라가는 느낌은 “1초 뒤 $(1 - f)^{60}$배 남음”이다. 따라서 경과 시간 `dt`초에 맞춘 프레임 독립적 비율 $t$는 다음과 같다:
    $$t = 1 - (1 - f)^{60 \cdot dt} = 1 - e^{-k \cdot dt} \quad (k = -60 \ln(1 - f))$$
- **콘솔 엔진 연결 (`Camera.Follow`):**
  - 실습 콘솔 엔진의 `Camera.Follow`는 보간(`lerp`) 대신 대상이 데드존(8칸) 밖으로 나간 만큼 바로 옮기고, 출력 시 `ToScreenX`에서 $\lfloor\text{월드}\rfloor - \lfloor\text{카메라}\rfloor$로 칸에 맞춘다. 파티클의 경우 `t = p.Age / p.Life`로 역보간을 구해 문자 램프를 선택한다.

#### 코드 예제
```csharp
public static class Interp
{
    public static float Lerp(float a, float b, float t)
    {
        return a + (b - a) * t;        // t = 0 → a, t = 1 → b
    }
    public static float InverseLerp(float a, float b, float value)
    {
        if (a == b) return 0f;         // 구간 길이 0: 나누지 않는다
        return (value - a) / (b - a);
    }
    public static float Remap(float v, float inMin, float inMax,
                              float outMin, float outMax)
    {
        float t = Math.Clamp(InverseLerp(inMin, inMax, v), 0f, 1f);
        return Lerp(outMin, outMax, t);
    }
    public static float Damp(float current, float target, float f, float dt)
    {
        float t = 1f - MathF.Pow(1f - f, dt * 60f); // 60fps 기준 f
        return Lerp(current, target, t);
    }
}
```
- **엔진별 차이:** .NET의 `float.Lerp`·`Vector2.Lerp`와 Godot의 `Mathf.Lerp`는 `t`를 자르지 않는다(Unclamped). 반면 Unity의 `Mathf.Lerp`는 `t`를 `0 ~ 1`로 자르고 `Mathf.LerpUnclamped`가 자르지 않는다.

#### 흔한 함정 (`주의`)
- **매 프레임 `Lerp(x, 목표, 0.1f)` 고정 상수 사용:** 프레임이 높은 기기일수록 훨씬 빨리 따라붙는다(1초 뒤 남는 거리: 20fps에서 12%, 60fps에서 0.18%). 반드시 `dt`가 반영된 `Damp`를 쓴다.
- **두 패턴을 섞어 쓰기:** `lerp(시작, 끝, 경과/길이)`는 끝점이 고정되어 일정 속도로 정확히 끝나고, `lerp(현재, 목표, f)`는 매번 시작점이 바뀌어 감속하며 끝나지 않는다. 의도에 맞게 구분해 쓴다.
- **`InverseLerp(a, a, v)`:** 최소·최대가 같으면 0으로 나누어 `NaN` 또는 `Infinity`가 퍼진다.
- **`t = 1`인데 `b`와 1비트 차이:** 부동소수점 연산에서 `a + (b - a) * 1`은 `b`와 1비트 다를 수 있다(예: `0.3f → 0.1f`는 `0.099999994`). 끝값이 정확해야 하면 `(1 - t) * a + t * b` 꼴을 쓰거나 끝에서 `b`를 직접 대입한다. (`float.Lerp(0.3f, 0.1f, 1f)`는 `0.1` 보장)

#### 정리 및 한 줄 요약
- **정리:** `lerp(a, b, t) = a + (b - a) * t`, 역보간 `(v - a)/(b - a)` + 리맵, 매 프레임 추적은 $t = 1 - (1 - f)^{60 \cdot dt}$로 프레임 레이트 독립화.
- **한 줄 요약:** “출발점에서 거리의 $t$만큼 — 고정된 두 끝이면 일정한 속도, 매번 현재에서 출발하면 부드러운 감속.”

---

### 2.2 이징 함수 (`Easing Functions`)
- **난이도:** 입문 | **선수 개념:** 선형 보간
- **핵심 주제:** `lerp(a, b, ease(t))`, `ease-in`·`out`·`in-out`, 기울기=속도, 거듭제곱 계열, `back`·`elastic`·`bounce`

#### 핵심 원리 및 공식
- **시간을 휘게 하기:** 일정한 속도의 `lerp(a, b, t)`는 출발과 정지가 기계처럼 툭 끊긴다. 시간 진행률 $t = \text{경과} \div \text{지속 시간} \in [0, 1]$를 곡선 `ease(t)`에 한 번 통과시킨다:
  $$x = \text{lerp}(a, b, \text{ease}(t))$$
  이때 `ease(0) = 0`, `ease(1) = 1`로 출발점과 도착점은 유지하고 그 사이를 채우는 빠르기만 바꾼다.
- **곡선의 기울기 = 순간 속도:**
  - **`ease-in`:** 기울기 `0`에서 출발해 끝에서 가장 빠름 → 멈추는 순간이 “쾅” 부딪히는 느낌(화면에서 나가는 UI 등).
  - **`ease-out`:** 가장 빠르게 출발해 기울기 `0`으로 멈춤 → 반응이 즉각적(화면으로 들어오는 메뉴 패널, 카메라 이동 등).
  - **`ease-in-out`:** 양 끝이 느리고 가운데가 가장 빠름(화면 안에서 옮겨 가는 요소 등).
- **거듭제곱 계열과 대칭:**
  - **차수별 강도:** `Sine` < `Quad`($t^2$) < `Cubic`($t^3$) < `Quart`($t^4$) < `Quint`($t^5$). 차수가 높을수록 출발·정지가 급격하다. 메뉴·카메라에는 `OutCubic`이 가장 무난하다.
  - **대칭 변환 공식:** `In` 하나만 정의하면 `Out`은 뒤집어 만들고, `InOut`은 앞 절반 `In`과 뒤 절반 `Out`을 반으로 줄여 잇는다:
    $$\text{Out}(t) = 1 - \text{In}(1 - t)$$
- **특수 이징 (`0 ~ 1` 밖으로 나가는 곡선):**
  - **`Back`:** 목표를 살짝(약 10%, `1.1`) 지나쳤다가 돌아온다. 버튼·보상 팝업이 “톡” 튀어나올 때 유용하다. (`Back In`은 출발 전 반대로 `-0.1`까지 물러남)
  - **`Elastic`:** 용수철처럼 여러 번 진동하다 멈춘다. 장난스럽고 길이가 길다.
  - **`Bounce`:** 바닥에 튕기듯 포물선 네 조각이 이어지며 꺾이는 점에서 되튄다(1을 넘지는 않음). 상자 낙하 등에 어울린다.

#### 코드 예제
```csharp
static class Ease
{
    public static float InQuad(float t) => t * t;
    public static float OutQuad(float t) => 1 - (1 - t) * (1 - t);
    public static float InOutQuad(float t) =>
        t < 0.5f ? 2 * t * t : 1 - 2 * (1 - t) * (1 - t);
    public static float OutPow(float t, int n) => 1 - MathF.Pow(1 - t, n);

    // 10% 넘쳤다가 돌아온다 (1.70158은 넘침을 10%로 맞춘 값)
    public static float OutBack(float t)
    {
        const float C1 = 1.70158f, C3 = C1 + 1f;
        float u = t - 1f;
        return 1f + C3 * u * u * u + C1 * u * u;
    }

    public static float OutBounce(float t)
    {
        const float N = 7.5625f, D = 2.75f;
        if (t < 1 / D) return N * t * t;
        if (t < 2 / D) { t -= 1.5f / D; return N * t * t + 0.75f; }
        if (t < 2.5f / D) { t -= 2.25f / D; return N * t * t + 0.9375f; }
        t -= 2.625f / D; return N * t * t + 0.984375f;
    }
}

// 사용 패턴
float t = Math.Clamp(elapsed / duration, 0f, 1f);
float x = float.Lerp(start, end, Ease.OutPow(t, 3));
```
*(이름 규칙 `In/Out/InOut + Quad/Cubic…`은 Unity DOTween, Godot Tween 등 대부분의 트윈 라이브러리에서 공통으로 사용된다.)*

#### 흔한 함정 (`주의`)
- **시작값을 매 프레임 바꾸기:** `pos = Lerp(pos, end, Ease.OutQuad(t))`처럼 현재 위치를 시작값으로 넣으면 매 프레임 남은 거리를 또 곱해 거의 시작 직후에 도착해 버린다(예: 1초 `OutQuad`에서 0.25초 시점에 정상은 43.8% 이동이지만, 60fps 매 프레임 `pos`를 넣으면 98.8% 도달). 또한 프레임 레이트에 따라 결과가 달라진다. **시작값은 반드시 따로 저장**해 `Lerp(start, end, ease(t))`로 쓴다.
- **`t`를 자르지 않음:** $t = 1.2$가 되면 `InQuad`는 `1.44`로 목표를 지나치고 `OutQuad`는 `0.96`으로 역행한다. `Math.Clamp(t, 0f, 1f)` 필수.
- **넘치는 값을 그대로 대입:** `Back`·`Elastic`은 `0 ~ 1` 범위를 벗어난다. 스케일이 음수가 되거나 알파·색상이 허용 범위를 넘지 않는지 확인한다.
- **지속 시간 `0`:** `elapsed / 0`은 `NaN`이나 무한대를 만든다. `duration <= 0`이면 바로 끝값을 대입한다.

#### 정리 및 한 줄 요약
- **정리:** `x = lerp(a, b, ease(t))`, 곡선의 기울기=속도, `Out(t) = 1 - In(1 - t)`, `Sine < Quad < Cubic < Quart < Quint`, `Back`/`Elastic`은 `0~1` 초과, 시작값은 반드시 고정 저장.
- **한 줄 요약:** “시간은 고르게 흐르게 두고, 곡선 하나로 빠르기를 디자인한다.”
