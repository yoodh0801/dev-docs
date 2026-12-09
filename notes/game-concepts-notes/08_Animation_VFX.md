[← 이전: 07. 물리 & 충돌](./07_Physics_Collision.md) | [라이브러리 홈](./README.md) | [다음: 09. 게임 AI →](./09_Game_AI.md)

---

# 08. 애니메이션 & 이펙트 (`Animation & VFX`) — 6개 개념

> **분야 설명:** 캐릭터와 세계에 생명감을 불어넣는 움직임과 시각 효과

---

## 1. 기초 (`Fundamentals`)

### 스프라이트 애니메이션 (`Sprite Animation`)
- **난이도:** 입문 | **선수 개념:** 스프라이트와 텍스처 아틀라스
- **핵심 원리:** 정지 그림 여러 장을 차례로 바꾸어 보여주는 플립북 방식이다. 애니메이션의 초당 장 수(보통 달리기 8~12장, 손그림의 "on twos" 감각)는 게임 FPS와 별개이며, $\text{프레임 시간} = 1 \div \text{초당 장 수}$다.

#### 1) 시간 누적 · 재생 모드 · 시트 배치 · 상태 연동
- **프레임 횟수가 아니라 `dt` 누적:** "6프레임마다 한 장"은 144Hz에서 2.4배 빨라지고 30fps에서 절반으로 느려진다. 흐른 시간을 쌓아 `FrameTime`만큼 `-=` 하며 `while`로 넘기거나, 누적 시간 `Time`으로 `i = (int)(Time / FrameTime)`를 바로 구한다.
- **재생 모드:**
  - **반복 (Loop):** $k = i \bmod n$ (달리기, 대기).
  - **핑퐁 (Ping-Pong):** $0 \to n-1 \to 0$ 왕복. 양 끝 프레임을 중복하지 않으므로 한 바퀴 주기는 $2n - 2$칸이다(숨쉬기·흔들림).
  - **한 번 (Once):** $k = \min(i, n - 1)$. 마지막 장에 머무르며 `IsDone`으로 끝남을 알려 다음 상태로 전환한다(공격, 죽음).
- **스프라이트 시트 배치:** 같은 크기의 칸에 프레임을 늘어놓으면 칸 번호로 소스 사각형을 바로 계산할 수 있다($\text{열} = \text{cell} \bmod \text{cols}$, $\text{줄} = \text{cell} / \text{cols}$).
- **상태별 애니메이션:** 매 프레임 현재 상태에 맞는 애니메이션을 고르되, **이미 재생 중인 애니메이션과 같으면 무시**하고 바뀔 때만 `Time = 0`으로 초기화한다.

#### 2) 코드 예제 (시트 칸 계산 · `SpriteAnimation` · `Animator`)
```csharp
public static SpriteRegion CellRect(int cell, int cols, int w, int h)
    => new(cell % cols * w, cell / cols * h, w, h);

public enum PlayMode { Loop, PingPong, Once }

public sealed class SpriteAnimation(int[] frames, float frameTime, PlayMode mode)
{
    public int[] Frames { get; } = frames;
    public float FrameTime { get; } = frameTime;
    public PlayMode Mode { get; } = mode;
    public int Steps => Mode == PlayMode.PingPong
        ? Math.Max(1, 2 * Frames.Length - 2) : Frames.Length;
    public float Length => FrameTime * Steps;

    public int FrameAt(float time)
    {
        int i = (int)(time / FrameTime);
        int n = Frames.Length, m = i % Steps;
        int k = Mode switch
        {
            PlayMode.Loop => i % n,
            PlayMode.Once => Math.Min(i, n - 1),
            _ => m < n ? m : Steps - m,            // 핑퐁
        };
        return Frames[k];
    }
}

public sealed class Animator(SpriteAnimation start)
{
    public SpriteAnimation Current { get; private set; } = start;
    public float Time { get; private set; }
    public int Frame => Current.FrameAt(Time);
    public bool IsDone => Current.Mode == PlayMode.Once && Time >= Current.Length;

    public void Play(SpriteAnimation next)
    {
        if (next == Current) return;   // 같은 것이면 이어서 튼다
        Current = next;
        Time = 0f;
    }

    public void Update(float dt)
    {
        Time += dt;
        if (Current.Mode != PlayMode.Once)
            Time %= Current.Length;    // float 정밀도 유지
    }
}
```

#### 3) 흔한 함정 (주의)
- **첫 장에 멈춘 달리기:** 매 프레임 `Play(run)`을 호출할 때 "같으면 무시" 가드가 없으면 매번 0초로 초기화된다.
- **넘친 시간 버리기(`_elapsed = 0`):** 남은 자투리 시간을 버리면 `dt`가 흔들릴 때 60fps 기준 약 9% 느려진다. 반드시 `-= FrameTime`을 쓴다.
- **`if`로 한 장씩만 넘기기:** 긴 프레임 멈춤 뒤에 밀린 장을 몇 프레임에 걸쳐 빨리 감기한다. `while`이나 `(int)(t / FrameTime)`을 쓴다.
- **발 미끄러짐 & 흔들림:** 이동 속도를 바꾸면 애니메이션 속도도 맞춰야 스케이트를 타지 않으며, 프레임마다 피벗과 trim 오프셋을 맞춰야 제자리에서 떨리지 않는다.

#### 4) 정리
- **한 줄 요약:** *"흐른 시간으로 칸을 고르고, 상태가 바뀔 때만 다른 묶음을 튼다."*

---

### 키프레임과 애니메이션 커브 (`Keyframes & Animation Curves`)
- **난이도:** 입문 | **선수 개념:** 선형 보간 (알면 좋은 것: 이징 함수)
- **핵심 원리:** 0.8초 점프의 48프레임 값을 일일이 적으면 수정도 어렵고 120fps에서 사이 값이 비게 된다. 대신 핵심 순간의 `(시간, 값)`인 **키프레임(Keyframe)**만 정하고, 그 사이는 보간 곡선(애니메이션 커브)으로 채운다.

#### 1) 시간 $t$에서 값 구하기 · 보간 모드 · 탄젠트 · 트랙
- **구간 평가 3단계:**
  1. **구간 찾기:** $a.\text{Time} \le t < b.\text{Time}$인 이웃 키 $a, b$를 찾는다.
  2. **비율 $u$ 계산:** $u = (t - a.\text{Time}) \div (b.\text{Time} - a.\text{Time}) \in [0, 1]$.
  3. **보간:** 정한 방식으로 사이 값을 구한다.
- **세 가지 보간 방식:**
  - **계단 (Constant):** 다음 키 전까지 앞 키 값 유지(스프라이트 프레임 번호, 켜기/끄기, 이벤트).
  - **선형 (Linear):** 직선 보간(일정한 속도의 기계, 프로펠러).
  - **곡선 (Smooth):** 키의 들어오고 나가는 기울기 **탄젠트(Tangent)**를 따라 3차 에르미트(Hermite) 보간(생물·카메라·UI).
- **탄젠트 넘침과 반복 이음매:** $0 \to 10 \to 10$에서 자동 탄젠트는 $10.74$까지 넘칠 수 있으므로 평평하게(Flat)나 Clamped Auto를 쓴다. 반복(Loop) 시 끝값과 시작값(및 기울기)이 다르면 이음매에서 툭 튄다.
- **속성별 트랙과 클립:** 위치 $x \cdot y$, 회전, 크기 $x \cdot y$처럼 숫자 하나마다 커브(트랙)를 두고 같은 시간축에 묶은 것이 **애니메이션 클립**이다(Unity Animation 창, Godot `AnimationPlayer`).

#### 2) 코드 예제 (3차 에르미트 기반 `Curve.Evaluate`)
```csharp
readonly record struct Key(float Time, float Value,
                           float InTan = 0f, float OutTan = 0f);

sealed class Curve
{
    readonly Key[] _keys;              // 시간순 정렬된 키
    public Curve(params Key[] keys) => _keys = keys;

    public float Evaluate(float t)
    {
        if (t <= _keys[0].Time) return _keys[0].Value;
        if (t >= _keys[^1].Time) return _keys[^1].Value;
        int i = 0;
        while (t >= _keys[i + 1].Time) i++;       // ① 구간 찾기
        Key a = _keys[i], b = _keys[i + 1];
        float h = b.Time - a.Time;
        float u = (t - a.Time) / h;               // ② 0~1 비율
        float u2 = u * u, u3 = u2 * u;            // ③ 에르미트 보간
        return (2 * u3 - 3 * u2 + 1) * a.Value
             + (u3 - 2 * u2 + u) * h * a.OutTan
             + (-2 * u3 + 3 * u2) * b.Value
             + (u3 - u2) * h * b.InTan;
    }
}
```

#### 3) 흔한 함정 (주의)
- **키가 시간순이 아님:** 구간 탐색은 시간순 정렬을 가정한다.
- **같은 시각에 키 두 개:** $h = 0$이 되어 나누기 시 `NaN`이 발생한다. 순간 변화는 계단 보간을 쓴다.
- **프레임 번호로 키 저장:** 프레임 레이트가 바뀌면 재생 속도가 달라지므로 키 시각은 반드시 **초(시간)** 단위로 저장한다.

#### 4) 정리
- **한 줄 요약:** *"중요한 순간만 정하면, 사이는 곡선이 채운다."*

---

### 트위닝 (`Tweening`)
- **난이도:** 입문 | **선수 개념:** 이징 함수 (알면 좋은 것: 델타 타임)
- **핵심 원리:** 점수판으로 날아가는 코인처럼 출발점을 미리 알 수 없는 경우, 실행 중에 코드로 "현재 값에서 목표 값까지 $D$초 동안 이징으로" 즉석 보간을 주문하는 기법이다(이름은 *in-between*에서 유래).

#### 1) 트윈 구조 · 시퀀스 · 반복 · 중단 · 시간 배율
- **트윈의 5요소:** 시작값(`from`), 끝값(`to`), 지속 시간(`duration`), 이징(`ease`), 대상에 쓰는 함수(`apply`) + 흐른 시간(`_elapsed`).
  $$t = \text{clamp}(\text{elapsed} \div \text{duration}, 0, 1), \quad \text{value} = \text{lerp}(\text{from}, \text{to}, \text{ease}(t))$$
- **시퀀스와 완료 콜백:** `Append`(앞 트윈 종료 후 시작), `Join`(동시에 시작), 대기(`Interval`)로 줄 세우고, `OnComplete` 콜백으로 도착 후 점수 증가·소리 재생·오브젝트 삭제를 처리한다.
- **반복과 요요:** `Restart`는 끝에서 시작값으로 순간 이동해 다시 재생하고, `Yoyo`는 거꾸로 되돌아가 값이 부드럽게 이어진다(둥실거리는 아이템, 깜빡이는 버튼).
- **중단과 덮어쓰기:** 열기 트윈(1.2초) 도중에 닫기 트윈(0.4초)을 그냥 새로 걸면 닫기가 먼저 끝난 뒤 살아 있던 열기가 값을 다시 덮어쓴다. **새 트윈을 걸기 전 기존 트윈을 `Kill()`하고 현재 값에서 시작**한다.
- **일시정지와 `timeScale`:** 일시정지(`timeScale = 0`) 중에 게임 오브젝트는 `dt * timeScale`(게임 시간)으로 멈추고, UI·메뉴 트윈은 **`unscaled` 실제 시간**으로 돌려야 메뉴가 나타난다(Unity `Time.unscaledDeltaTime`, DOTween `SetUpdate(true)`).

#### 2) 코드 예제 (최소 트윈 클래스)
```csharp
sealed class Tween(float from, float to, float duration,
                   Func<float, float> ease, Action<float> apply)
{
    float _elapsed;
    public Action? OnComplete;
    public bool Done { get; private set; }

    public void Update(float dt)
    {
        if (Done) return;
        _elapsed += dt;
        float t = duration > 0
            ? Math.Clamp(_elapsed / duration, 0f, 1f) : 1f;
        apply(float.Lerp(from, to, ease(t)));
        if (t >= 1f) { Done = true; OnComplete?.Invoke(); }
    }

    public void Kill() => Done = true;      // 완료 콜백 없이 중단
}
```

#### 3) 흔한 함정 (주의)
- **대상이 삭제된 뒤에도 트윈 실행:** `MissingReferenceException` 유발. 오브젝트 삭제 시 트윈도 정리한다(DOTween `SetLink(gameObject)`).
- **트윈 시작과 동시에 결과 반영:** 코인이 도착하기도 전에 점수가 올라간다. 결과 반영은 `OnComplete`에 둔다.
- **`Update` 안에서 매 프레임 새 트윈 생성:** 수백 개가 쌓여 서로 싸우므로, 목표가 계속 변하는 추적에는 매 프레임 `lerp`를 쓴다.

#### 4) 정리
- **한 줄 요약:** *"어디서 어디로, 몇 초 동안, 어떤 곡선으로. 나머지는 트윈이 센다."*

---

### 애니메이션의 원칙 (`Principles of Animation`)
- **난이도:** 입문 | **선수 개념:** 없음 (바로 시작 가능)
- **핵심 원리:** 디즈니의 Ollie Johnston과 Frank Thomas가 『The Illusion of Life』(1981)에 정리하고 John Lasseter가 컴퓨터 애니메이션에 적용한 12원칙 중, 게임에서 코드로 자주 구현하는 7대 핵심 법칙과 연출·디자인 중심 5가지 원칙이다.

#### 1) 코드로 자주 구현하는 7가지 원칙
1. **타이밍과 간격 (Timing & Spacing):** **타이밍**은 동작에 쓰는 프레임 수(무게와 성격 표현), **간격**은 이웃한 장 사이의 이동 거리(빠르기)다. 반발 계수 $e$인 공은 바운스마다 시간은 $e$배, 높이는 $e^2$배로 줄어든다.
2. **슬로 인·슬로 아웃 (Slow In & Slow Out):** 키 포즈 근처에 사잇그림을 몰아 두어 가속·감속감을 준다. **주의:** 애니메이터 용어 *슬로 인*(포즈 안으로 천천히 들어감)은 이징 함수의 **`ease-out`**이고, *슬로 아웃*은 **`ease-in`**에 해당해 이름이 반대다.
3. **아크 (Arcs):** 관절은 회전하므로 손발은 호를 그린다. 위치를 직선 보간하면 중간에서 팔 길이가 $L \cdot \cos(\Delta\theta / 2)$로 짧아진다. **각도로 보간**해야 길이가 유지된다.
4. **예비 동작 (Anticipation)과 반응성:** 공격 전 팔을 당기는 예비 동작은 "곧 온다"는 예고이자 입력 지연이다. 사람 반응 시간(>0.2초)을 고려해 **적의 공격 예고는 길게(예: 500ms)** 주어 막게 하고, **플레이어 입력 동작은 몇 프레임으로 짧게** 줄여 조작감을 지킨다.
5. **팔로스루(Follow-through) & 오버래핑(Overlapping Action):** 주 동작이 멈춰도 더듬이·머리카락·망토는 관성으로 지나쳤다 돌아오고(팔로스루), 끝 마디로 갈수록 늦게 출발·정지한다(오버래핑). 끝 마디로 갈수록 강성 `k`를 줄이는 감쇠 스프링 사슬로 구현한다.
6. **과장 (Exaggeration) & 7. 스쿼시 앤 스트레치 (Squash & Stretch):** 현실 그대로는 밋밋하므로 핵심을 과장한다. **늘어남은 속도 방향으로, 찌그러짐은 닿는 순간** 가장 크게 주며 부피(넓이 $s_x \cdot s_y = 1$)를 보존한다.

#### 2) 나머지 5가지 원칙 (연출·디자인)
- **연출 (Staging):** 한 번에 하나를 실루엣·카메라로 분명하게 보여준다.
- **스트레이트 어헤드와 포즈 투 포즈 (Straight Ahead & Pose to Pose):** 시뮬레이션(파티클·래그돌)은 스트레이트 어헤드에, 키프레임은 포즈 투 포즈에 가깝다.
- **부수 동작 (Secondary Action):** 숨쉬기, 눈 깜빡임, 무기 고쳐 잡기처럼 주 동작을 거드는 별도 연기.
- **입체적 드로잉 (Solid Drawing):** 무게·부피·3차원감을 유지하고 좌우 대칭(트위닝)을 피한다.
- **매력 (Appeal):** 보기 좋고 개성이 드러나는 실루엣과 대기·승리 포즈.

#### 3) 코드 예제 (팔로스루 + 오버래핑 스프링 사슬)
```csharp
public sealed class FollowChain
{
    readonly Vector2[] _p, _v;
    public float Length = 18f, Stiffness = 220f, Damping = 12f;
    public float Falloff = 0.12f;              // 끝으로 갈수록 덜 단단하게

    public FollowChain(int joints, Vector2 root)
    {
        _p = new Vector2[joints];
        _v = new Vector2[joints];
        for (int i = 0; i < joints; i++)
            _p[i] = root - Vector2.UnitY * (Length * i);
    }

    public void Update(Vector2 root, float dt)
    {
        _p[0] = root;
        for (int i = 1; i < _p.Length; i++)
        {
            Vector2 up = i == 1 ? -Vector2.UnitY
                : Vector2.Normalize(_p[i - 1] - _p[i - 2]);
            Vector2 target = _p[i - 1] + up * Length;
            float k = Stiffness * (1f - Falloff * i);  // 오버래핑
            Vector2 a = k * (target - _p[i]) - Damping * _v[i];
            _v[i] += a * dt;                           // 팔로스루(스프링)
            _p[i] += _v[i] * dt;
            Vector2 d = Vector2.Normalize(_p[i] - _p[i - 1]);
            _p[i] = _p[i - 1] + d * Length;            // 마디 길이 유지
        }
    }
    public ReadOnlySpan<Vector2> Joints => _p;
}
```
*(주의: `Falloff * (joints - 1) < 1`이어야 강성이 양수로 남으며, `dt` 영향을 줄이려면 고정 타임스텝에서 돌린다.)*

#### 4) 정리
- **한 줄 요약:** *"장수로 무게를, 간격으로 속도를, 호로 관절을, 예고와 여운으로 생명을."*

---

## 2. 캐릭터 애니메이션 (`Character Animation`)

### Bone-Rig 방식의 2D 애니메이션 (`2D Bone-Rig Animation`)
- **난이도:** 중급 | **선수 개념:** 스프라이트 애니메이션

#### 1) 제작량 비교 · 순운동학(FK) · 키프레임 보간
- **제작량의 차이:** 프레임별 작화는 `동작 수 × 외형 수 × 동작당 프레임 수`만큼 새로 그려야 하지만, Bone-Rig는 부품을 한 번 파츠(머리·몸통·팔·다리 등)로 분리해 두면 같은 뼈대와 애니메이션 클립을 공유하면서 외형(의상)만 교체할 수 있다.
- **부모 뼈와 자식 뼈 (순운동학, Forward Kinematics):**
  - 부모의 위치와 회전 각도를 먼저 적용해 자식 뼈의 부착 위치(`pivot`)를 구하고, 거기에 자식의 기본 각도(`RestAngle`)와 로컬 각도(`LocalAngle`)를 더한다.
  - 따라서 위팔을 어깨 기준으로 돌리면 아래팔의 로컬 각도를 건드리지 않아도 팔꿈치와 손의 화면 위치가 함께 이동한다.
- **키프레임과 보간:** 두 포즈 $A, B$ 사이에서 각 뼈의 로컬 각도를 선형 보간($A + (B - A) \times \text{진행률}$)한 뒤 끝점 위치를 다시 계산한다.

#### 2) 방식 선택 기준
| 제작 방식 | 잘 맞는 장면 | 감안할 제작 작업 |
|---|---|---|
| **프레임별 작화** | 픽셀 아트 공격, 크게 찌그러지는 실루엣, 시점이 돌아가는 짧은 연출 | 포즈·의상·방향이 늘수록 수정·작화량이 급증 |
| **Bone-Rig** | 같은 체형의 의상 교체, NPC 공유 기본 모션, 끝점을 계속 맞추는 동작 | 파츠 분리, 피벗 배치, 겹침 순서, 관절 확인과 클립 제작 시간 |
| **혼합** | 걷기는 리그로 재생하고 공격 순간에는 여러 장으로 그린 손·칼 이펙트 추가 | 프레임 교체 시 파츠 위치와 그려지는 순서 맞추기 |

*(부드럽게 휘어지는 옷이나 팔꿈치는 여러 뼈의 가중치를 받는 메시 변형을 사용한다.)*

#### 3) 코드 예제 (부모-자식 뼈 FK 계산)
```csharp
Vector2 pivot = parent.Position + Rotate(bone.Mount, parent.Angle);
float angle = parent.Angle + bone.RestAngle + bone.LocalAngle;
Vector2 tip = pivot + Rotate(new Vector2(bone.Length, 0), angle);
DrawPart(bone.Sprite, pivot, angle);
```

#### 4) 정리
- **핵심 요약:** *"그림은 파츠로, 동작은 뼈의 포즈로 — 부모부터 화면 좌표를 계산해 자식 뼈와 파츠 그림에 적용한다."*

---

## 3. 시각 효과 (`Visual Effects`)

### 파티클 시스템 (`Particle Systems`)
- **난이도:** 중급 | **선수 개념:** 운동학 기초
- **핵심 원리:** 불, 연기, 폭발처럼 정해진 메시가 없는 현상을 수많은 작은 입자(위치, 속도, 나이, 수명 등)로 표현한다. **에미터(Emitter)**가 입자를 생성하고, 매 프레임 `v += g·dt`, `v *= exp(-drag·dt)`, `p += v·dt`, `나이 += dt`를 적용해 수명이 다하면 제거한다.

#### 1) 생성률 누적기 · 수명 곡선 · 블렌딩 · 고정 크기 풀
- **생성률과 누적기(Accumulator):** `Emit((int)MathF.Floor(rate * dt))`로 쓰면 60fps에서 `rate = 30`일 때 $30 \times 0.0167 = 0.5 \to 0$개가 되어 144Hz나 60fps에서 입자가 하나도 안 나온다. 소수점 아래를 `_acc += rate * dt`에 쌓아 정수 부분만 생성하고 빼는 누적기를 써야 프레임레이트와 무관해진다.
- **정상 상태 입자 수:** $\text{예상 개수} \approx \text{생성률} \times \text{수명}$. 풀 크기는 `생성률 × 최대 수명 + 버스트 여유분`으로 정한다.
- **수명 비율 $t = \text{나이} \div \text{수명}$ ($0 \to 1$):** 투명도(빠르게 등장 $\to$ 천천히 소멸), 크기(불은 줄어들고 연기는 커짐), 색(흰 $\to$ 노랑 $\to$ 빨강 $\to$ 검정)을 곡선으로 제어한다(Unity Over Lifetime, Unreal Niagara).
- **가산 vs 알파 블렌딩:**
  - **알파 블렌딩 (`원본·α + 배경·(1−α)`):** 뒤를 가리는 연기·먼지. 그리는 순서에 따라 달라 정렬이 필요할 수 있다.
  - **가산 블렌딩 (`원본·α + 배경`):** 빛·불꽃. 겹칠수록 밝아져 흰색으로 포화되며 순서가 무관하다. 단, 이미 밝은 낮 하늘 배경에서는 더할 여지가 적어 밋밋해진다.
- **고정 크기 풀 + `swap-remove` (SoA):** 시작 시 최대 개수만큼 속성별 배열(`float[]` 6개, Structure of Arrays)을 한 번만 할당해 실행 중 GC 멈춤을 없앤다. 살아 있는 입자는 `[0, Count)`에 모여 있고, $i$번이 죽으면 마지막 입자를 $i$번에 덮어쓰고 `Count--`해 $O(1)$로 삭제한다.

#### 2) 코드 예제 (`ParticlePool` — SoA + `swap-remove` + `exp(-drag*dt)`)
```csharp
public sealed class ParticlePool
{
    public readonly float[] X, Y, Vx, Vy, Age, Life;  // 속성별 배열(SoA)
    public int Count { get; private set; }

    public ParticlePool(int capacity)                 // 한 번만 할당
    {
        float[] F() => new float[capacity];
        X = F(); Y = F(); Vx = F(); Vy = F(); Age = F(); Life = F();
    }

    public void Spawn(Vector2 p, Vector2 v, float life)
    {
        if (Count == X.Length) return;                // 가득 차면 버림
        int i = Count++;
        X[i] = p.X; Y[i] = p.Y; Vx[i] = v.X; Vy[i] = v.Y;
        Age[i] = 0; Life[i] = life;
    }

    void Kill(int i)                                  // O(1) swap-remove
    {
        int j = --Count;
        X[i] = X[j]; Y[i] = Y[j]; Vx[i] = Vx[j]; Vy[i] = Vy[j];
        Age[i] = Age[j]; Life[i] = Life[j];
    }

    public void Update(float dt, float gravity, float drag)
    {
        float k = MathF.Exp(-drag * dt);              // fps와 무관한 감쇠
        for (int i = 0; i < Count; )
        {
            Age[i] += dt;
            if (Age[i] >= Life[i])
            {
                Kill(i);                              // 마지막 입자가 i로 옴
                continue;                             // → i를 증가시키지 않고 재검사
            }
            Vy[i] += gravity * dt;                    // 속도 먼저
            Vx[i] *= k; Vy[i] *= k;
            X[i] += Vx[i] * dt;                       // 위치는 나중
            Y[i] += Vy[i] * dt;
            i++;                                      // 살아남았을 때만 다음으로
        }
    }
}
```

#### 3) 성능과 흔한 함정 (주의)
- **오버드로 (Overdraw):** 화면을 덮는 큰 반투명 연기 몇 개가 작은 불꽃 수천 개보다 GPU 픽셀 채우기 비용이 훨씬 크다.
- **입자마다 `new` 할당:** GC 멈춤의 주원인이므로 고정 크기 풀을 쓴다.
- **`swap-remove` 후 `i++` 실수:** 옮겨 온 마지막 입자가 그 프레임에 업데이트와 수명 검사를 건너뛰게 된다.
- **알파 입자 순서 섞임:** `swap-remove`는 순서를 섞으므로 색이 다른 알파 입자가 겹쳐 깜빡이면 카메라 거리 정렬이 필요하다.
- **화면 밖 업데이트 & 대량 입자:** 화면 밖 에미터는 멈추고 다시 보일 때 `prewarm`을 쓰며, 수십만 개는 GPU 시뮬레이션(Unity VFX Graph, Unreal Niagara GPU)을 사용한다.

#### 4) 정리
- **한 줄 요약:** *"단순한 입자를 많이, 규칙대로 태어나고 사라지게."*
