[← 이전: 12. 게임 분석 실습](./12_Game_Analysis_Labs.md) | [라이브러리 홈](./README.md) | [다음: 14. 개발 파이프라인 & 도구 →](./14_Production_Tools.md)

---

# 13. 성능 & 최적화 (`Performance & Optimization`) — 1개 개념

> **분야 설명:** 정해진 프레임 시간 안에 모든 일을 끝내기 위한 기술

---

## 1. 측정 (`Measurement`)

### 1.1 프레임 예산 (`Frame Budget`)
- **난이도:** 입문 | **선수 개념:** 게임 루프
- **핵심 질문:** 왜 `fps`가 아니라 `ms`로 예산을 세워야 하며, 평균이 숨기는 끊김과 CPU/GPU 병목, V-Sync 계단 현상을 어떻게 읽고 측정하는가?

#### `fps`가 아니라 `ms`로 생각하기
- 프레임 시간은 `1000 ÷ fps`로 반비례한다. 따라서 “10fps 올리기”의 실제 비용은 출발점에 따라 완전히 달라지며, 높은 fps일수록 `1ms`의 가치가 급격히 커진다.

| 목표 fps | 프레임 예산 (`1000 ÷ fps`) | 흔히 쓰이는 곳 |
| :--- | :--- | :--- |
| **30 fps** | `33.33 ms` | 연출 중심 게임, 저전력 모드 |
| **60 fps** | `16.67 ms` | 액션 게임의 일반적 목표 |
| **90 fps** | `11.11 ms` | 일부 VR 헤드셋 |
| **120 fps** | `8.33 ms` | 고주사율 모니터, VR |
| **144 fps** | `6.94 ms` | 경쟁 게임용 모니터 |

#### 시스템별 예산 배분과 스파이크 여유분
- 입력, 게임 로직, 물리, AI, 애니메이션, 렌더링 제출, 오디오 등 모든 시스템의 작업 시간이 합쳐져 한 프레임 예산 안에 들어와야 한다.
- 변동을 흡수할 **여유분(예: 예산의 10%)** 을 남기지 않고 예산을 100% 꽉 채워 쓰면 작은 스파이크나 모바일 발열 스로틀링에도 즉시 프레임을 놓친다.

#### 평균의 함정: 1% low와 P99
- 대부분 프레임이 12ms로 빨라도 3초마다 가비지 컬렉션(+28ms)이나 9초마다 동기 에셋 로딩(+85ms), 셰이더 컴파일 스파이크가 터지면 플레이어는 심각한 히치(hitch, 33.3ms 초과)를 체감한다.
- **꼬리 지표 측정 필수:**
  - **1% low:** 가장 느린 1% 프레임의 평균 시간을 fps로 환산한 값.
  - **P99:** 99번째 백분위 프레임 시간(ms).
  - **Max ms & 히치 횟수:** 최악 프레임 시간 추적.

#### CPU vs GPU 병목과 V-Sync 계단식 프레임 시간
- **CPU와 GPU 파이프라인:** CPU가 프레임 $N+1$을 준비하는 동안 GPU가 프레임 $N$을 겹쳐 그리므로 프레임 시간 $\approx \max(\text{CPU}, \text{GPU})$가 된다(차례로 실행하면 $\text{CPU} + \text{GPU}$, 입력→화면 지연은 두 단계를 모두 거침). 병목이 아닌 쪽을 아무리 줄여도 전체 프레임 시간은 줄지 않으므로 먼저 병목을 확인해야 한다.
- **V-Sync와 계단식 하락:** V-Sync + 더블 버퍼링에서 60Hz 화면의 VBlank(16.67ms)을 단 `1ms`만 넘겨 `17ms`가 되어도 다음 VBlank까지 대기하느라 표시 간격이 **`33.3ms`(30fps)** 로 계단처럼 뚝 떨어진다. 트리플 버퍼링이나 가변 주사율(VRR)로 계단을 완화할 수 있다.

#### 코드로 보기: 구간별 CPU 측정과 1% low 기록

```csharp
const double TargetFps = 60;
const double BudgetMs = 1000 / TargetFps;  // 16.67ms
readonly Queue<double> _history = new();   // 최근 프레임 CPU 시간(ms)
readonly double[] _lap = new double[4];    // 구간이 끝난 누적 시각(ms)

void Frame(float dt)
{
    long t0 = Stopwatch.GetTimestamp();    // 고해상도 타이머 값
    double Ms() => Stopwatch.GetElapsedTime(t0).TotalMilliseconds;
    _input.Poll();       _lap[0] = Ms();   // 입력
    _world.Update(dt);   _lap[1] = Ms();   // 로직
    _physics.Step(dt);   _lap[2] = Ms();   // 물리
    _renderer.Submit();  _lap[3] = Ms();   // 렌더 제출
    double cpuMs = _lap[3];                // CPU 시간만 잰다
    _history.Enqueue(cpuMs);
    if (_history.Count > 600) _history.Dequeue();
    if (cpuMs > BudgetMs)   // 어느 구간이 길었는지 함께 남긴다
        Trace.TraceWarning("예산 초과: " + string.Join('/', _lap));
}

static double OnePercentLowFps(IReadOnlyCollection<double> frameMs)
{
    var slowest = frameMs.OrderByDescending(ms => ms); // 느린 것부터
    int n = Math.Max(1, frameMs.Count / 100);
    return 1000 / slowest.Take(n).Average();
}
```

#### 흔한 함정
- **평균 fps만 확인:** 스파이크로 인한 끊김을 놓친다.
- **에디터·디버그 빌드에서 측정:** 디버그 검사와 에디터 오버헤드가 수치를 왜곡하므로 출시 설정 빌드로 목표 기기에서 측정한다.
- **V-Sync를 켠 채로 여유 측정:** VBlank 대기 시간이 프레임 시간에 섞여 늘 16.67ms로 보인다. CPU/GPU 실제 바쁜 시간(GPU는 타임스탬프 쿼리 등 GPU 타이머)을 따로 재야 한다.
- **CPU 타이머로 GPU 측정:** 드로우 콜 제출 시간 $\neq$ GPU 실행 시간.
- **예산 100% 사용 & 큰 `dt`로 물리 폭주:** 100ms 스파이크의 `dt`가 시뮬레이션을 폭주시키지 않도록 고정 타임스텝과 `dt` 상한을 둔다.

#### 정리
> **한 줄 요약:** “한 프레임은 고정된 지갑이다. 가장 느린 경로와 가장 느린 프레임이 경험을 정한다.”

---

[← 이전: 12. 게임 분석 실습](./12_Game_Analysis_Labs.md) | [라이브러리 홈](./README.md) | [다음: 14. 개발 파이프라인 & 도구 →](./14_Production_Tools.md)
