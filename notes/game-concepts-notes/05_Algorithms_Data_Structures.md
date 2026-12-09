[← 이전: 04. 게임 수학](./04_Game_Math.md) | [라이브러리 홈](./README.md) | [다음: 06. 렌더링 →](./06_Rendering.md)

---

# 05. 게임 알고리즘 & 자료구조 (`Game Algorithms & Data Structures`) — 21개 개념

> **분야 설명:** 게임 데이터를 담는 구조와, 더 빠르게·더 좋은 답을 찾는 알고리즘

---

## 1. 자료구조 기초 (`Data Structure Basics`)

### 1.1 빅오 표기법 (`Big-O Notation`)
- **난이도:** 입문 | **선수 개념:** 없음 — 바로 시작할 수 있음
- **핵심 주제:** 연산 횟수 세기, 증가 모양(5가지), 상수·작은 항 버리기, 최선·평균·최악, 분할 상환, 공간 복잡도, 작은 $n$에서의 교차점

#### 핵심 원리 및 공식
- **“몇 ms예요?” 대신 “$n$이 두 배면 일은 몇 배?”:** 실행 시간(ms)은 CPU, 빌드, 입력 크기에 따라 바뀐다. 대신 기본 연산 하나(비교, 대입, 적 하나 처리 등)를 정하고 $n$에 대한 연산 횟수 식 $T(n)$을 세어 증가 추세를 본다.
  - 반복문이 겹치면 곱하고, 이어지면 더한다.
  - 서로 다른 쌍 $(i, j)$ 검사: $\frac{n(n-1)}{2}$회.
  - 매 단계 범위를 반으로 줄이기: $\lfloor\log_2 n\rfloor + 1$회 ($n \ge 1$).
- **상수와 작은 항 버리기:**
  - $T(n) = 2n^2 + 100n + 1000$에서 $n$이 작을 땐 뒤의 항이 크지만, $n$이 커지면 가장 빨리 자라는 $n^2$ 항이 지배한다.
  - 계수 `2`는 기기·컴파일러가 정하는 상수이므로 떼고 $O(n^2)$로 적는다. (예: $3n+5 \to O(n)$, $n^2/2 - n/2 \to O(n^2)$, $5 \to O(1)$, $2\log_2 n + 7 \to O(\log n)$)
  - 엄밀히 $O$는 상한, $\Theta$(세타)가 딱 맞는 증가율이지만 실무에서는 흔히 $O$를 딱 맞는 증가율 의미로 쓴다.
- **자주 만나는 다섯 가지 증가 모양:**
  - $O(1)$: 배열 $i$번째 칸, `Dictionary` 찾기(평균)
  - $O(\log n)$: 정렬된 점수표에서 이진 탐색 (100만 개도 약 20번)
  - $O(n)$: 모든 적 위치 갱신
  - $O(n \log n)$: 그리는 순서대로 정렬(평균)
  - $O(n^2)$: 모든 적 쌍 충돌 검사
- **최선·평균·최악:** 순차 탐색(`IndexOf`)에서 최선은 맨 앞 $O(1)$, 최악은 맨 끝/없음 $O(n)$, 균등 확률 가정 평균은 $(n+1)/2 \to O(n)$. 보통 빅오는 최악을 기준으로 말한다.
- **분할 상환(`Amortized`)과 공간 복잡도:**
  - `List<int>`는 용량이 0 → 4 → 8 → 16 → 32 → 64 → 128처럼 두 배씩 커지며 꽉 찬 순간 전체를 복사($O(n)$)한다(.NET 10 기준). $n$번 `Add`하는 동안 복사한 원소 합이 $2n$ 미만이므로 총비용 $< 3n$, 1회 평균은 **분할 상환 $O(1)$**이다.
  - 공간 복잡도도 $n$의 함수로 본다. `List`는 $O(n)$이지만, 적끼리의 거리 표 `float[n, n]`은 $O(n^2)$이다(적 1,000마리 $\to$ 약 4MB, 10,000마리 $\to$ $10^8$칸 $\times$ 4바이트 $\approx 400\text{MB}$).
- **작은 $n$에서는 상수가 이긴다 (교차점):** 빅오는 $n$이 충분히 클 때의 이야기다. 준비 비용(해시 계산, 재귀, 할당)이 큰 $O(n \log n)$보다 계수가 작은 $O(n^2)$가 작은 $n$에선 더 빠를 수 있다. 실제로 .NET의 `Array.Sort`(인트로소트)는 구간이 16개 이하이면 $O(n^2)$인 삽입 정렬로 전환한다. 교차점은 측정으로 찾는다.

#### 코드 예제
```csharp
// O(n): 한 번씩
for (int i = 0; i < n; i++) count++;

// O(n²): 서로 다른 (i, j) 쌍을 한 번씩 → n * (n - 1) / 2
for (int i = 0; i < n; i++)
    for (int j = i + 1; j < n; j++)
        count++;

// O(log n): 남은 범위를 반으로 → ⌊log₂ n⌋ + 1 (n ≥ 1)
for (int k = n; k > 0; k /= 2) count++;

// 이진 탐색: 정렬된 n개에서 찾기 O(log n)
static int Find(int[] scores, int target)
{
    int lo = 0, hi = scores.Length - 1;
    while (lo <= hi)
    {
        int mid = lo + (hi - lo) / 2;
        if (scores[mid] == target) return mid;
        if (scores[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

#### 흔한 함정 (`주의`)
- **빅오가 같으면 속도도 같다?:** 둘 다 $O(n)$이라도 메모리 배치(캐시)와 계수에 따라 몇 배씩 차이 난다.
- **숨은 반복문:** `List.Contains`·`IndexOf`·`Remove(item)`·`Insert(0, x)`는 내부적으로 $O(n)$ 순회/이동이 일어난다. 루프 안에서 `s += ...`로 문자열을 이어 붙이는 것도 매번 새 문자열을 복사해 $O(n^2)$가 된다(`StringBuilder` 사용).
- **입력이 둘인데 $n$ 하나로 적기:** 적 $n$마리 $\times$ 총알 $m$개는 $O(n \cdot m)$이다. $O(n)$으로 적으면 총알만 늘 때 느려지는 이유를 설명할 수 없다.
- **평균만 보고 최악 잊기:** `List.Add`의 재할당 스파이크나 `Dictionary`의 최악 해시 충돌($O(n)$)처럼 게임에서는 평균보다 **한 프레임의 튐**이 문제일 때가 많다.
- **작은 $n$에 거창한 구조 / $\log$의 밑 따지기:** 원소 10개에는 단순한 구조가 낫다. $\log_2 n$과 $\log_{10} n$은 약 3.32배(상수배) 차이일 뿐이라 빅오에선 똑같이 $O(\log n)$이다.

#### 정리 및 한 줄 요약
- **정리:** 기본 연산으로 $T(n)$을 세어 최고차항만 남기고 계수를 뗀다. $O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2)$. 작은 $n$에선 계수가 이기며, 실제 시간은 측정으로 확인한다.
- **한 줄 요약:** “빅오는 모양, 시간은 측정.”

---

### 1.2 성능을 숫자로 말하기: 측정·문서화·테스트 (`Measuring Performance: Benchmarks, Docs & Tests`)
- **난이도:** 입문 | **선수 개념:** 빅오 표기법
- **핵심 주제:** 성능 보고 여섯 칸, 측정 함정, `BenchmarkDotNet` (`Release` 실행), XML 문서 주석 & 성능 기록, 연산 횟수 기반 MSTest 회귀 테스트

#### 핵심 원리 및 실측 결과
- **구체적인 성능 보고의 여섯 칸:** **무엇을 · 입력 크기 $n$ · 환경 · 지표 · 기준 대비 · 예산 대비**. 한 칸이라도 비면 듣는 사람이 되묻게 된다.
- **$n$을 바꿔 재야 모양이 보인다:** 한 가지 $n$은 점 하나일 뿐이다. $n$을 2~3가지로 바꿔 재야 빅오 모양과 두 방법의 순위 역전 지점이 보인다.
- **측정 함정 5가지:**
  1. `Debug` 빌드 측정 (최적화가 꺼짐 — `BenchmarkDotNet`은 Debug 실행 시 측정을 거부하고 멈춤)
  2. 워밍업 누락 (첫 실행에 JIT 컴파일 비용 포함)
  3. 1회 측정 (OS/백그라운드 부하 잡음)
  4. 반환값 미사용 (컴파일러 최적화가 계산 자체를 지울 수 있음)
  5. 호출마다 메모리 할당 (GC 개입으로 튐 발생 → `[MemoryDiagnoser]` 필수)
- **실측 벤치마크 결과 (12th Gen Intel Core i5-12400F, Windows 11, .NET 10.0.6, `BenchmarkDotNet` 0.15.8, Release, 1000×1000 맵, 시드 42, 반지름 8):**

| $N$ | `BruteForce` | `Grid` | `Ratio` | `Allocated` (`Grid`) |
| --- | --- | --- | --- | --- |
| 100 | 7.37 μs | 6.10 μs | 0.83 | 16.8 KB |
| 1,000 | 723.13 μs | 210.84 μs | 0.29 | 109.1 KB |
| 4,000 | 12.27 ms | 1.51 ms | 0.12 | 388.0 KB |

  - **결론:** 적 4,000마리에서 `BruteForce`는 60fps 프레임 예산(`16.67 ms`)의 73.6%를 쓰므로 격자로 교체한다. 단, `Grid`는 `N=4000`에서 호출당 `388.0 KB`를 할당(Gen2 GC 발생)하므로 매 프레임 호출 시 필드를 재사용해 할당을 없애야 한다.
- **문서화:**
  - **코드 옆(XML 주석):** 잘 바뀌지 않는 사실(복잡도, 최악 조건, 할당 여부)만 적는다. ms 숫자는 기기마다 낡으므로 주석에 쓰지 않는다.
  - **저장소(`docs/performance.md`):** 날짜, 커밋 해시, CPU/OS/.NET/도구 버전, 실행 방법, 데이터 조건, 표(`Mean`, `StdDev`, `Ratio`, `Allocated`), 결론을 남긴다.
- **회귀 테스트는 시간 대신 연산 횟수로:** `Assert`로 “1ms 이하”를 검사하면 빌드 서버 부하에 따라 깨진다. `Checks`(거리 검사 횟수)는 어느 PC에서나 동일하므로, `N=2000`과 `N=4000`의 `Checks` 배율(`ratio < 3.0`)을 MSTest로 검증해 $O(n^2)$ 회귀를 막는다.
- **도구 선택 흐름:** **VS 성능 프로파일러**(어디가 느린지 찾기) → **BenchmarkDotNet**(대안 비교) → **MSTest 단위 테스트**(복잡도·정확성 지키기) → **게임 내 `Stopwatch` / 엔진 프로파일러**(프레임별 1% low 확인).

#### 코드 예제 (`BenchmarkDotNet` & `MSTest`)
```csharp
// GameCore/Collision.cs
/// <summary>겹친 쌍의 수와, 거리 검사를 몇 번 했는지.</summary>
public readonly record struct CollisionResult(int Overlaps, long Checks);

// GameCore.Benchmarks/Program.cs
[MemoryDiagnoser]
public class CollisionBenchmarks
{
    [Params(100, 1000, 4000)]
    public int N;
    Vector2[] _pos = [];

    [GlobalSetup]
    public void Setup()
    {
        var rng = new Random(42);
        _pos = new Vector2[N];
        for (int i = 0; i < N; i++)
            _pos[i] = new Vector2(rng.NextSingle() * 1000, rng.NextSingle() * 1000);
    }

    [Benchmark(Baseline = true)]
    public int BruteForce() => Collision.BruteForce(_pos, 8f).Overlaps;

    [Benchmark]
    public int Grid() => Collision.Grid(_pos, 8f).Overlaps;
}

// GameCore.Tests/CollisionTests.cs
[TestMethod]
public void Grid_DoublingEnemies_RoughlyDoublesChecks()
{
    long small = Collision.Grid(Enemies(2000), 8f).Checks;
    long large = Collision.Grid(Enemies(4000), 8f).Checks;
    double ratio = (double)large / small;   // O(n)≈2, O(n²)≈4
    Assert.IsLessThan(3.0, ratio, $"검사 횟수가 {ratio:F2}배로 늘었다");
}
```

#### 흔한 함정 (`주의`)
- **평균만 본다:** 대부분 5ms여도 가끔 40ms가 튀면 끊긴다. 중앙값·최댓값·상위 1%(1% low)·`StdDev`를 함께 본다.
- **첫 호출 `Stopwatch` 한 번:** JIT 컴파일과 잡음이 섞이고, 반환값을 버리면 최적화가 호출을 지울 수 있다.
- **할당 무시 / 다른 PC 숫자 직접 비교:** 기기가 다르면 ms 직접 비교는 무의미하므로 같은 기기 내 `Baseline` 대비 `Ratio`로 본다.
- **조각 10배 개선 = 게임 전체 10배?:** 그 조각이 프레임의 2%였다면 전체는 최대 2%만 개선된다.

#### 정리 및 한 줄 요약
- **정리:** 여섯 칸 보고, 여러 $n$과 Release로 측정(`BenchmarkDotNet`), XML 주석엔 불변 사실·문서엔 환경과 숫자, 회귀 테스트는 연산 횟수 배율로 지킨다.
- **한 줄 요약:** “빅오로 짐작하고, 재서 숫자로 말하고, 조건을 적어 두고, 횟수로 지킨다.”

---

### 1.3 자료구조 한눈에 보기 (`Data Structures at a Glance`)
- **난이도:** 입문 | **선수 개념:** 빅오 표기법
- **핵심 주제:** 자주 하는 연산 기준 선택, 두 번째 축(메모리 지역성·캐시 라인), `.NET` 컬렉션 지도, 숨은 $O(n^2)$ 탐지

#### 핵심 원리 및 비교
- **구조마다 잘하는 연산이 다르다:** 모든 연산이 빠른 구조는 없다. **“무엇을 자주 하는가”** 를 먼저 정한다.
  - 키로 찾기 → `Dictionary<K, V>`, 중복 확인 → `HashSet<T>`
  - 순서대로 전부 훑기 / 기본 목록 → `T[]`, `List<T>`
  - 나중 것 먼저 → `Stack<T>`, 먼저 것 먼저 → `Queue<T>`
  - 가장 급한 것 하나 → `PriorityQueue<E, P>` (.NET 6+)
  - 정렬 유지·범위 조회 → `SortedSet<T>`, `SortedDictionary<K, V>` (레드-블랙 트리), 드물게 바뀌는 정렬 데이터 → `SortedList<K, V>`
  - 노드를 쥔 채 중간 삽입·삭제가 잦을 때(드묾) → `LinkedList<T>`
- **두 번째 축: 메모리 지역성 (`Cache Locality`):**
  - CPU는 메모리를 **캐시 라인(보통 64바이트)** 단위로 가져온다. `List<struct>`·배열처럼 데이터가 나란히 있으면 한 라인으로 여러 원소를 읽고 하드웨어 프리페처(prefetcher)의 도움도 받는다.
  - `LinkedList<T>`처럼 노드가 힙에 흩어져 있으면 원소마다 캐시 미스가 발생한다. 둘 다 $O(n)$ 순회라도 실제 속도는 몇 배씩 차이 난다.

#### 코드 예제 (숨은 $O(n^2)$ 제거)
```csharp
// 나쁜 예: 반복문 안 List.Contains → O(n²)
var damaged = new List<int>();
foreach (var hit in hits)                  // hits가 n개
{
    if (damaged.Contains(hit.EnemyId))     // 처음부터 훑기: O(n)
        continue;
    damaged.Add(hit.EnemyId);
    ApplyDamage(hit);
}

// 좋은 예: HashSet<T>.Add → 평균 O(1), 전체 O(n)
var damagedSet = new HashSet<int>();
foreach (var hit in hits)
{
    if (!damagedSet.Add(hit.EnemyId))      // 이미 있으면 false
        continue;
    ApplyDamage(hit);
}
```

#### 흔한 함정 (`주의`)
- **빅오만 믿기:** 원소 수십 개는 해시 계산·간접 참조 비용 때문에 `List` 순회가 `Dictionary`보다 빠를 수 있다.
- **가끔 큰 재할당:** `List`·`Dictionary`는 꽉 차면 내부 배열을 약 2배로 늘려 복사한다. 크기를 알면 `new List<Enemy>(1024)`처럼 용량을 미리 잡는다.
- **`Dictionary`·`HashSet` 순서 믿기 / 넣은 뒤 키 바꾸기:** 순회 순서는 보장되지 않는다. 키의 해시에 쓰이는 필드를 넣은 뒤 수정하면 다시 찾을 수 없으므로 키는 `int` ID처럼 불변 값으로 둔다.
- **매 프레임 전체 정렬:** 바뀔 때만 정렬하거나 상위 $k$개만 힙으로 유지한다. (순회용 `List`와 조회용 `Dictionary`를 함께 두는 혼합 전략도 가능)

#### 정리 및 한 줄 요약
- **정리:** 자주 하는 연산 기준으로 구조를 고르되, 같은 빅오라면 연속 메모리(`T[]`, `List<T>`)가 캐시 덕분에 압도적으로 빠르다.
- **한 줄 요약:** “무엇을 자주 하는지 묻고, 그 연산이 싼 모양에 담는다.”

---

### 1.4 배열과 리스트 (`Arrays & Lists`)
- **난이도:** 입문 | **선수 개념:** 자료구조 한눈에 보기
- **핵심 주제:** 인덱스 주소 계산, 중간 삽입·삭제 밀어내기, 용량 2배 동적 배열(상환 $O(1)$), 연결 리스트, `Swap-and-Pop`, 순회 중 삭제 버그

#### 핵심 원리 및 연산 비용
- **배열 (`T[]`):** 원소가 메모리에 빈틈없이 나란히 놓여 인덱스 $i$ 접근이 계산 한 번이다($O(1)$ 임의 접근, 0-based 이유):
  $$\text{주소}(i) = \text{시작 주소} + i \times \text{원소 크기}$$
- **중간 삽입·삭제 (밀어내기) vs `Swap-Back` 제거:**
  - 연속 메모리에서 $k$번에 넣거나 빼려면 뒤의 원소를 모두 한 칸씩 옮겨야 해 $O(n)$이다.
  - 총알·파티클·적 목록처럼 **순서가 상관없다면** 지울 칸에 맨 끝 원소를 덮어쓰고 끝을 줄인다(`RemoveAtSwapBack`) → 이동 1번, **$O(1)$**.
- **동적 배열 (`List<T>`):** 내부에 배열을 두고 꽉 차면 2배 크기 새 배열로 복사한다(.NET은 첫 `Add` 시 4칸, 이후 $\times 2$). 100개 `Add` 시 재할당 복사는 $4+8+16+32+64=124$회(평균 1.24회)로 **상환 $O(1)$**을 유지한다. (`+4칸씩` 고정 증가는 평균 비용이 계속 커짐)
- **연결 리스트 (`LinkedList<T>`):** 노드 객체가 다음/이전 참조를 가리킨다. **노드를 이미 알고 있을 때** 앞뒤 삽입·삭제만 $O(1)$이고, $i$번째 찾아가기는 $O(n)$이며 노드마다 힙 할당과 GC 부담이 크다.

| 연산 | 배열 `T[]` | 동적 배열 `List<T>` | 연결 리스트 `LinkedList<T>` |
| --- | --- | --- | --- |
| $i$번째 읽기 | $O(1)$ | $O(1)$ | $O(n)$ |
| 맨 끝에 추가 | 불가 (고정 크기) | 상환 $O(1)$ | $O(1)$ |
| 맨 앞에 추가 | 불가 | $O(n)$ | $O(1)$ |
| 중간 삽입·삭제 | $O(n)$ 이동 | $O(n)$ 이동 | 찾기 $O(n)$ + 연결 $O(1)$ |
| 순서 무관 삭제 | $O(1)$ 스왑 | $O(1)$ 스왑 | $O(1)$ (노드 알 때) |
| 값으로 찾기 | $O(n)$ | $O(n)$ | $O(n)$ |
| 추가 메모리 | 없음 | 남는 용량 | 노드 객체 + 참조 2~3개 |

#### 코드 예제 (`GrowableArray<T>`)
```csharp
public sealed class GrowableArray<T>
{
    private T[] _items = new T[4];
    public int Count { get; private set; }
    public T this[int i] => _items[i];      // 주소 계산 한 번

    public void Add(T item)
    {
        if (Count == _items.Length)         // 꽉 찼으면 두 배로 이사
            Array.Resize(ref _items, _items.Length * 2);
        _items[Count++] = item;
    }

    public void RemoveAt(int i)             // 순서 유지: O(n)
    {
        Array.Copy(_items, i + 1, _items, i, Count - i - 1);
        _items[--Count] = default!;
    }

    public void RemoveAtSwapBack(int i)     // 순서 무시: O(1)
    {
        _items[i] = _items[Count - 1];
        _items[--Count] = default!;
    }
}
```

#### 흔한 함정 (`주의`)
- **순회하며 앞에서 지우기:** `for (int i = 0; i < list.Count; i++)` 중 `RemoveAt(i)`를 하면 뒤 원소가 당겨져 들어오는데 `i++`로 넘어가 연속으로 죽은 적을 놓친다. **뒤에서부터 도는 `for`** 나 `list.RemoveAll(...)`($O(n)$ 한 번에 압축)을 쓴다. (`foreach` 안 수정은 `InvalidOperationException` 발생)
- **`List<struct>` 인덱서 수정:** `enemies[i].Hp -= 1;`은 인덱서가 구조체 복사본을 반환해 컴파일 오류(`CS1612`)가 난다. 꺼내서 고친 뒤 다시 대입하거나 `T[]` 배열을 쓴다.
- **스왑 후 제거와 인덱스 불일치:** `Swap-Back`은 맨 끝 원소의 인덱스를 바꾼다. 다른 곳에 인덱스를 저장해 두었다면 함께 갱신해야 한다.

#### 정리 및 한 줄 요약
- **정리:** 배열은 연속 메모리라 $O(1)$ 접근, 순서 무관 삭제는 끝과 바꿔 $O(1)$, `List<T>`는 2배 확장(상환 $O(1)$, 용량 미리 잡기 권장), 순회 중 삭제는 뒤에서부터 또는 `RemoveAll`.
- **한 줄 요약:** “나란히 두면 찾기가 빠르고, 이어 두면 끼우기가 빠르다 — 그리고 게임에선 대개 나란히 두는 쪽이 이긴다.”

---

### 1.5 스택과 큐 (`Stacks, Queues & Ring Buffers`)
- **난이도:** 입문 | **선수 개념:** 배열과 리스트
- **핵심 주제:** LIFO(스택), FIFO(큐), Undo/Redo, 배열 기반 고정 크기 링 버퍼(Ring Buffer), 최근 $N$프레임 통계, 호출 스택

#### 핵심 원리
- **꺼내는 순서의 차이:** 둘 다 넣고 꺼내기가 $O(1)$이다.
  - **스택 (`Stack<T>`, LIFO):** 마지막에 넣은 것이 먼저 나온다. Undo/Redo(되돌린 후 새로 작업하면 Redo 스택 비움), UI 화면 스택, DFS, 함수 호출 스택에 쓴다.
  - **큐 (`Queue<T>`, FIFO):** 먼저 넣은 것이 먼저 나온다. 이벤트·메시지 대기열, 스폰 대기열, BFS에 쓴다.
- **링 버퍼 (`Ring Buffer`, 원형 배열):**
  - `List.RemoveAt(0)`로 큐를 구현하면 매번 $O(n)$ 당기기가 일어난다. 링 버퍼는 원소를 옮기지 않고 `head` 인덱스와 `% 용량` 연산으로 배열 끝을 `0`번에 이어 붙인다:
    $$\text{tail} = (\text{head} + \text{Count}) \bmod \text{용량}$$
  - **덮어쓰기 모드:** 꽉 차면 `head`를 한 칸 밀고 가장 오래된 칸을 덮어쓴다. 최근 $N$프레임 FPS 평균(들어온 값 더하고 밀려난 값 빼서 $O(1)$ 갱신), 입력 버퍼, 되감기, 네트워크 스냅숏 기록을 **게임 내내 GC 없이** 유지할 수 있다. (.NET의 `Queue<T>`도 내부는 원형 배열이지만 꽉 차면 덮어쓰지 않고 용량을 늘린다.)

#### 코드 예제 (덮어쓰는 링 버퍼)
```csharp
public sealed class RingBuffer<T>
{
    private readonly T[] _items;
    private int _head;                      // 다음에 꺼낼 칸
    public int Count { get; private set; }

    public RingBuffer(int capacity) => _items = new T[capacity];

    public void Push(T item)                // 꽉 차면 가장 오래된 것을 덮어씀
    {
        int tail = (_head + Count) % _items.Length;
        _items[tail] = item;
        if (Count == _items.Length) _head = (_head + 1) % _items.Length;
        else Count++;
    }

    public T Pop()                          // 가장 오래된 것부터 (FIFO)
    {
        if (Count == 0) throw new InvalidOperationException("비어 있음");
        T item = _items[_head];
        _items[_head] = default!;
        _head = (_head + 1) % _items.Length;
        Count--;
        return item;
    }
}
```

#### 흔한 함정 (`주의`)
- **빈 구조에서 꺼내기:** `Pop`·`Dequeue`·`Peek`은 비어 있으면 `InvalidOperationException`이 난다. 매 프레임 도는 코드는 `TryPop`·`TryDequeue`를 쓴다.
- **끝없이 자라는 큐:** 넣는 속도가 꺼내는 속도보다 빠르면 큐가 계속 커진다. 프레임당 처리 상한을 두거나 큐 최대 길이를 제한한다.
- **재귀와 호출 스택 오버플로:** 재귀 깊이가 너무 깊으면 기본 ~1MB 호출 스택이 넘쳐 `StackOverflowException`(catch 불가)으로 프로세스가 죽는다. 깊은 탐색은 힙의 `Stack<T>`로 반복문을 짠다.

#### 정리 및 한 줄 요약
- **정리:** 스택은 LIFO(Undo·화면 스택·DFS), 큐는 FIFO(이벤트·스폰·BFS), 링 버퍼는 `head`와 `%`로 원소 이동 없이 $O(1)$ 동작하며 덮어쓰기 시 할당 없이 최근 $N$개를 유지한다.
- **한 줄 요약:** “최근 것부터 필요하면 스택, 오래된 것부터 필요하면 큐 — 크기가 정해져 있으면 링 버퍼.”

---

### 1.6 해시 테이블 (`Hash Tables`)
- **난이도:** 중급 | **선수 개념:** 배열과 리스트
- **핵심 주제:** 해시 함수, 버킷(Bucket), 충돌과 체이닝(Chaining), 부하율(Load Factor), `GetHashCode`·`Equals`

#### 핵심 원리
- **아이디어:** 문자열이나 키를 정수로 바꾸는 해시 함수를 통해 배열 칸 번호로 바로 간다:
  $$\text{칸 번호} = \text{해시}(\text{키}) \bmod \text{버킷 수}$$
- **충돌과 체이닝:** 서로 다른 키가 같은 칸 번호로 가면 그 칸에 줄줄이 잇고(체이닝), 찾을 때는 그 칸의 줄만 `Equals`로 비교한다.
- **성능을 결정하는 두 요소:**
  1. **부하율 (`Load Factor = 원소 수 ÷ 버킷 수`):** `1` 근처를 넘으면 버킷 수를 약 2배로 늘리고 모든 항목을 새 칸에 **재해시(Rehash)** 한다. 재해시 순간만 $O(n)$, 평균은 상환 $O(1)$이다.
  2. **좋은 해시 함수:** 키를 전체 버킷에 고르게 흩뿌려야 한다(예: `h = h * 31 + 글자`). 첫 글자만 보거나 길이만 보면 특정 칸에 몰려 최악 $O(n)$으로 퇴화한다.
- **.NET `Dictionary` 내부:** 체이닝 방식이지만 노드 객체 대신 하나의 `entries` 배열에 “다음 항목 인덱스”를 저장해 캐시 친화적으로 만들고, 버킷 수는 소수(prime)를 사용한다.

#### 코드 예제 (체이닝 해시 테이블 핵심)
```csharp
public sealed class ChainedMap<TKey, TValue> where TKey : notnull
{
    private List<(TKey Key, TValue Value)>[] _buckets = NewBuckets(8);
    private int _count;

    private int IndexOf(TKey key) =>
        (key.GetHashCode() & 0x7FFFFFFF) % _buckets.Length;

    public bool TryGetValue(TKey key, out TValue value)
    {
        foreach (var (k, v) in _buckets[IndexOf(key)])  // 이 칸만 본다
            if (k.Equals(key)) { value = v; return true; }
        value = default!;
        return false;
    }

    public void Add(TKey key, TValue value)
    {
        if (++_count > _buckets.Length) Grow();   // 부하율 1 초과 시 버킷 2배 + 재해시
        _buckets[IndexOf(key)].Add((key, value));
    }
}
```

#### 흔한 함정 (`주의`)
- **키를 넣은 뒤 변경:** 키 객체의 해시에 쓰이는 필드를 수정하면 엉뚱한 칸을 찾아가 “있는데 못 찾는” 버그가 난다. 키는 불변(immutable)으로 둔다.
- **`Equals`만 재정의:** 커스텀 키 타입은 `Equals`와 `GetHashCode`를 반드시 함께 재정의해야 한다(`record struct`나 `HashCode.Combine` 권장). 같다고 판정되는 두 값은 해시도 같아야 한다.
- **문자열 해시 저장:** 최신 .NET은 해시 플러딩 공격 방지를 위해 프로세스 실행마다 `string.GetHashCode()` 값이 달라진다. 세이브 파일이나 네트워크 패킷 ID로 저장하면 안 된다.
- **`ContainsKey` 후 인덱서 두 번 찾기 / 순서 믿기:** `TryGetValue`로 해시 계산을 한 번만 한다. 순회 순서는 보장되지 않는다.

#### 정리 및 한 줄 요약
- **정리:** `해시(키) % 버킷 수`로 평균 $O(1)$ 조회, 충돌은 체이닝+`Equals`, 부하율 초과 시 2배 확장·재해시(상환 $O(1)$), 나쁜 해시는 $O(n)$ 퇴화.
- **한 줄 요약:** “키를 칸 번호로 바꿔 배열처럼 바로 간다 — 고르게 흩어질 때만.”

---

### 1.7 트리와 힙 (`Trees & Heaps`)
- **난이도:** 중급 | **선수 개념:** 배열과 리스트
- **핵심 주제:** 계층 트리(루트·부모·자식·잎·깊이), 이진 탐색 트리(BST)와 균형, 최소 힙(Min-Heap), `PriorityQueue<TElement, TPriority>`

#### 핵심 원리
- **트리 (`Tree`):** 루트(Root)에서 시작해 부모는 하나, 자식은 여럿인 계층 구조. 자식 없는 노드는 잎(Leaf), 루트로부터 내려온 단계가 깊이(Depth). 게임의 씬 그래프(오브젝트 계층), 스킬 트리, UI 위젯, 행동 트리가 모두 트리다.
- **이진 탐색 트리 (`BST`):** 모든 노드에서 `왼쪽 자손 < 자신 < 오른쪽 자손` 규칙을 만족한다. 탐색 비용은 트리 높이지만, 정렬된 순서로 삽입하면 한쪽으로 길어져 연결 리스트(높이 $n$)가 된다. 실무에서는 자동 균형 트리(레드-블랙 트리: `.NET SortedDictionary`, `SortedSet`)를 써서 높이를 $O(\log n)$으로 유지한다.
- **힙 (`Heap`) / 우선순위 큐 (`PriorityQueue`):**
  - **최소 힙:** 모든 부모가 자식보다 작거나 같다(형제끼리는 순서 없음). 따라서 **루트가 항상 최솟값**이다($O(1)$ 조회).
  - 왼쪽부터 빈칸 없이 채우는 완전 이진 트리이므로 **배열 하나**에 포인터 없이 담는다:
    - 부모: $(i - 1) / 2$, 왼쪽 자식: $2i + 1$, 오른쪽 자식: $2i + 2$
  - `Push`는 맨 끝에 넣고 위로 올리고(`sift up`), `Pop`은 루트를 꺼낸 뒤 마지막 원소를 루트에 올려 아래로 내린다(`sift down`) → 둘 다 **$O(\log n)$**.
  - .NET 6+의 `PriorityQueue<TElement, TPriority>`는 내부적으로 배열 기반 4진 최소 힙이다.

#### 코드 예제 (배열 위의 최소 힙)
```csharp
public sealed class MinHeap
{
    private readonly List<float> _a = new();

    public void Push(float v)
    {
        _a.Add(v);                                   // 맨 끝에 넣고
        for (int i = _a.Count - 1; i > 0 && _a[P(i)] > _a[i]; i = P(i))
            (_a[i], _a[P(i)]) = (_a[P(i)], _a[i]);  // 부모보다 작으면 위로
    }

    private static int P(int i) => (i - 1) / 2;

    public float Pop()
    {
        float min = _a[0];
        _a[0] = _a[^1];                              // 마지막 원소를 루트로
        _a.RemoveAt(_a.Count - 1);
        for (int i = 0; ; )
        {
            int l = 2 * i + 1, r = l + 1, m = i;
            if (l < _a.Count && _a[l] < _a[m]) m = l;
            if (r < _a.Count && _a[r] < _a[m]) m = r;
            if (m == i) return min;                  // 두 자식보다 작으면 끝
            (_a[i], _a[m]) = (_a[m], _a[i]); i = m;  // 더 작은 자식과 교환
        }
    }
}
```

#### 흔한 함정 (`주의`)
- **힙은 전체 정렬이 아니다:** `PriorityQueue`를 그냥 순회하면 순서가 뒤죽박죽이다. 순서대로 필요하면 하나씩 꺼내야 한다(`TryDequeue` 권장).
- **우선순위 수정(`Decrease-Key`) 불가:** `PriorityQueue`는 이미 넣은 원소의 우선순위를 바꿀 수 없다. A* 등에서는 새 값으로 한 번 더 넣고 꺼낼 때 낡은 항목을 건너뛴다.
- **재귀로 깊은 트리 순회:** 편향 트리를 재귀로 돌면 호출 스택이 넘칠 수 있으므로 깊이를 모를 땐 명시적 `Stack<T>`로 반복 순회한다.

#### 정리 및 한 줄 요약
- **정리:** 일반 트리는 계층, 균형 BST(`SortedDictionary`)는 정렬 유지+범위 조회 $O(\log n)$, 힙(`PriorityQueue`)은 배열 하나로 “맨 앞 최솟값”만 $O(\log n)$에 꺼낸다.
- **한 줄 요약:** “계층은 트리로, 정렬 유지는 균형 트리로, 맨 앞 하나는 힙으로.”

---

### 1.8 그래프 표현 (`Graph Representations`)
- **난이도:** 입문 | **선수 개념:** 배열과 리스트
- **핵심 주제:** 노드와 간선(무방향·방향·가중치), 인접 행렬 vs 인접 리스트, 희소 그래프, 암시적 격자 그래프, BFS 거리 맛보기

#### 핵심 원리
- **그래프:** 위치나 모양을 버리고 “무엇이 무엇과 이어져 있나”만 남긴 모델(방=노드, 통로=간선).
  - **무방향:** 양방향 통로 / **방향:** 낭떠러지·일방 문 / **가중치:** 거리·시간·위험도 비용.
- **저장 방식 비교:**
  - **인접 행렬 (`N × N` 표):** `m[a, b]`로 연결 여부를 $O(1)$에 묻지만, 간선이 적어도 항상 $N^2$ 메모리를 쓴다(10,000노드면 1억 칸). 노드가 수십 개이고 거의 모두 연결된 **조밀한 그래프**에 적합.
  - **인접 리스트 (`List<int>[]`):** 노드마다 이웃 목록만 저장해 메모리 $O(N + E)$, 이웃 순회는 차수(이웃 수)만큼만 든다. `100×100` 타일맵(노드 1만, 이웃 4~8개)처럼 대부분의 게임 그래프는 **희소 그래프(Sparse Graph)** 이므로 인접 리스트가 유리하다.
- **격자(Grid) 그래프:** 타일맵은 $(x, y)$의 이웃이 $(x\pm 1, y)$, $(x, y\pm 1)$로 즉시 계산되므로 간선을 따로 저장하지 않고 벽 여부 배열만으로 암시적 그래프를 이룬다.

#### 코드 예제 (인접 리스트 그래프 + BFS 거리)
```csharp
public sealed class Graph
{
    private readonly List<int>[] _adj;               // 노드마다 이웃 목록
    public Graph(int n) => _adj = Array.ConvertAll(new int[n], _ => new List<int>());

    public void AddEdge(int a, int b, bool directed = false)
    {
        _adj[a].Add(b);
        if (!directed) _adj[b].Add(a);               // 무방향이면 양쪽에
    }

    public IReadOnlyList<int> Neighbors(int node) => _adj[node];

    // start에서 각 노드까지의 간선 수 (갈 수 없으면 -1), 전체 O(N + E)
    public int[] Distances(int start)
    {
        var dist = Enumerable.Repeat(-1, _adj.Length).ToArray();
        var queue = new Queue<int>();
        dist[start] = 0; queue.Enqueue(start);
        while (queue.Count > 0)
        {
            int n = queue.Dequeue();
            foreach (int m in _adj[n])
                if (dist[m] < 0) { dist[m] = dist[n] + 1; queue.Enqueue(m); }
        }
        return dist;
    }
}
```

#### 흔한 함정 (`주의`)
- **한쪽 간선만 추가:** 무방향 통로를 `A → B`만 넣으면 `B`에서 `A`로 돌아오는 길을 찾지 못한다.
- **벽 모서리 끼기:** 8방향 격자 이동에서 대각선 양옆 칸이 벽인데 통과를 허용하면 벽 모서리를 뚫고 지나간다. 양옆이 비었을 때만 대각선 이동을 허용한다.
- **방문 표시 없는 탐색 / 퀘스트 순환:** 그래프에는 사이클이 있으므로 방문 표시가 없으면 무한 루프에 빠진다. 방향 그래프의 퀘스트 의존성 사이클은 위상 정렬로 검증한다.

#### 정리 및 한 줄 요약
- **정리:** 그래프 = 노드+간선. 조밀하면 인접 행렬($N^2$), 희소한 게임 그래프는 인접 리스트($N+E$), 타일맵은 좌표 계산으로 간선 생략.
- **한 줄 요약:** “연결 관계만 남기고, 조밀하면 표로, 성기면 이웃 목록으로.”

---

## 2. 공간 자료구조 (`Spatial Data Structures`)

### 2.1 공간 해시와 균일 그리드 (`Spatial Hashing & Uniform Grids`)
- **난이도:** 중급 | **선수 개념:** 해시 테이블, AABB 충돌
- **핵심 주제:** $O(n^2)$ 쌍 비교 회피, 균일 그리드와 셀 크기 튜닝, 무한 월드용 공간 해시(`Dictionary<(int, int), List<int>>`)

#### 핵심 원리
- **이웃 $3 \times 3$칸만 보기:** 모든 쌍 검사는 $n(n-1)/2$번($O(n^2)$)이지만, 공간을 같은 크기의 정사각형 칸으로 나누고 칸 크기를 **물체 최대 지름 이상**으로 잡으면 충돌 가능한 상대는 자기 칸과 주변 8칸에만 존재한다.
- **칸 크기 튜닝:**
  - 너무 작은 칸 → 볼 칸이 많아져 빈 칸 방문 비용 증가.
  - 너무 큰 칸 → 한 칸에 물체가 많이 모여 후보 검사 증가.
  - 출발점: `칸 크기 ≈ 물체 크기` 또는 자주 쓰는 `검색 반경`.
- **균일 그리드 vs 공간 해시:**
  - **균일 그리드:** 월드 크기만큼 2D 배열(고정 크기 월드에 빠름).
  - **공간 해시:** 물체가 있는 칸 좌표 `(cx, cy)`만 사전에 저장하거나 버킷 수로 해시해 저장 → 끝없는 월드나 대부분 빈 월드에 적합.

#### 코드 예제 (사전 기반 공간 해시)
```csharp
public sealed class SpatialHash
{
    private readonly float _cellSize;
    private readonly Dictionary<(int X, int Y), List<int>> _cells = new();

    public SpatialHash(float cellSize) => _cellSize = cellSize;

    private (int X, int Y) CellOf(Vector2 p) =>
        ((int)MathF.Floor(p.X / _cellSize), (int)MathF.Floor(p.Y / _cellSize));

    public void Insert(int id, Vector2 pos)
    {
        var key = CellOf(pos);
        if (!_cells.TryGetValue(key, out var list)) _cells[key] = list = new();
        list.Add(id);
    }

    // pos 주변 3×3 칸의 후보 (칸 크기 ≥ 검색 반경일 때)
    public IEnumerable<int> Nearby(Vector2 pos)
    {
        var (cx, cy) = CellOf(pos);
        for (int y = cy - 1; y <= cy + 1; y++)
            for (int x = cx - 1; x <= cx + 1; x++)
                if (_cells.TryGetValue((x, y), out var list))
                    foreach (int id in list) yield return id;
    }

    public void Clear() => _cells.Clear();   // 매 프레임 다시 채울 때
}
```
*(실전에서는 매 프레임 `List` 새로 생성으로 인한 GC를 피하기 위해 리스트 풀링이나 정렬된 평탄 배열을 사용한다.)*

#### 흔한 함정 (`주의`)
- **음수 좌표를 `(int)`로 자르기:** C#의 `(int)(-0.5f)`는 `0`으로 절사되어 `-0.5`와 `0.5`가 같은 0번 칸에 들어간다(원점 칸만 폭 2배). 반드시 `MathF.Floor`를 사용한다.
- **여러 칸에 걸친 물체 / 중복 쌍 처리:** 큰 물체는 걸친 칸에 모두 넣거나 검색 범위를 넓히고, 같은 쌍이 두 번 처리되지 않도록 `a < b`인 쌍만 검사한다.
- **크기가 제각각인 물체:** 모래알과 거대 보스가 섞이면 한 칸 크기로 둘 다 만족할 수 없으므로 크기별 그리드나 쿼드트리를 고려한다.

#### 정리 및 한 줄 요약
- **정리:** 균일 그리드/공간 해시로 이웃 칸만 조회해 $O(n^2)$을 피하고, 후보는 실제 거리·AABB로 걸러낸다. `MathF.Floor`와 쌍 중복 방지(`a < b`) 필수.
- **한 줄 요약:** “가까운 것끼리만 비교하도록, 공간에 주소를 붙인다.”

---

### 2.2 쿼드트리와 옥트리 (`Quadtrees & Octrees`)
- **난이도:** 중급 | **선수 개념:** 트리와 힙, AABB 충돌
- **핵심 주제:** 적응형 4분할(2D)·8분할(3D), 노드 용량(`Capacity`)과 `MaxDepth`, 범위 질의와 가지치기(Pruning), 그리드와의 비교

#### 핵심 원리
- **적응형 공간 분할:** 처음엔 월드 전체가 루트 노드 하나다. 한 노드의 점 개수가 용량(`Capacity`, 보통 `4~16`)을 넘으면 4등분(3D **옥트리**는 정육면체 8등분)해 자식에게 점을 나눠 준다. 결과적으로 **물체가 몰린 곳만 잘게 쪼개지고 빈 곳은 큰 칸 그대로** 남는다.
- **범위 질의와 가지치기 (`Pruning`):** 질의 사각형과 겹치지 않는 노드는 그 아래 점이 몇 개든 사각형 비교 한 번으로 통째로 건너뛴다. 점이 고르게 퍼져 있을 때 작은 영역 질의는 평균 $O(\log n + \text{결과 수})$에 가깝다.
- **그리드 vs 쿼드트리/옥트리:**

| 기준 | 균일 그리드 / 공간 해시 | 쿼드트리 (2D) · 옥트리 (3D) |
| --- | --- | --- |
| 칸 크기 | 고정 — 미리 정함 | 밀도에 맞춰 자동 |
| 몰린 분포 | 한 칸에 몰려 느려짐 | 몰린 곳만 깊어져 강함 |
| 넣기·빼기 | $O(1)$, 매우 단순 | $O(\text{깊이})$, 분할·병합 필요 |
| 움직이는 물체 | 매 프레임 재구축도 싸다 | 재구축 비용이 더 큼 |
| 잘 맞는 곳 | 크기 비슷·고른 분포(총알·파티클) | 지형·정적 오브젝트·불균등 분포·컬링 |

- **크기가 있는 물체:** 경계에 걸친 물체는 완전히 담는 가장 작은 노드에 보관하거나, 칸을 넉넉히 겹치게 만든 **느슨한 쿼드트리(Loose Quadtree)** 를 쓴다.

#### 코드 예제 (점 쿼드트리)
```csharp
public sealed class QuadTree
{
    private const int Capacity = 4, MaxDepth = 8;
    private readonly RectangleF _bounds;
    private readonly int _depth;
    private readonly List<Vector2> _points = new();
    private QuadTree[]? _children;

    public QuadTree(RectangleF b, int depth = 0) { _bounds = b; _depth = depth; }

    public void Insert(Vector2 p)
    {
        if (!_bounds.Contains(p.X, p.Y)) return;
        if (_children != null) { foreach (var c in _children) c.Insert(p); return; }
        _points.Add(p);
        if (_points.Count <= Capacity || _depth == MaxDepth) return;
        Split();                                   // 넘치면 4등분하고
        foreach (var q in _points) Insert(q);      // 가진 점을 자식에게 넘김
        _points.Clear();
    }

    public void Query(RectangleF area, List<Vector2> result)
    {
        if (!_bounds.IntersectsWith(area)) return; // 안 겹치면 통째로 건너뜀
        foreach (var p in _points) if (area.Contains(p.X, p.Y)) result.Add(p);
        if (_children != null) foreach (var c in _children) c.Query(area, result);
    }
}
```

#### 흔한 함정 (`주의`)
- **최대 깊이(`MaxDepth`) 없음:** 같은 좌표에 점이 용량보다 많이 쌓이면 무한 분할로 `StackOverflowException`이 발생한다.
- **경계에 걸친 물체 / 매 프레임 재구축:** 크기 있는 물체를 중심점 칸에만 넣으면 옆 칸 질의에서 놓친다. 움직이는 수백 개 물체로 매 프레임 트리를 새로 만들면 재구축·GC 비용이 질의보다 커질 수 있다.
- **용량 `1` 설정:** 노드가 폭증해 메모리와 포인터 추적 비용이 커진다. 보통 `4~16` 사이에서 측정해 고른다.

#### 정리 및 한 줄 요약
- **정리:** 밀도에 따라 4분할(2D)/8분할(3D)하고, 질의 시 겹치지 않는 노드는 가지치기한다. `MaxDepth` 필수. 정적·불균등 분포에 강하고, 균일·동적 다수 물체엔 그리드가 단순하고 빠르다.
- **한 줄 요약:** “붐비는 곳만 잘게 나누고, 상관없는 곳은 통째로 무시한다.”

---

## 3. 성능을 위한 알고리즘 (`Algorithms for Performance`)

### 3.1 정렬과 이진 탐색 (`Sorting & Binary Search`)
- **난이도:** 중급 | **선수 개념:** 배열과 리스트
- **핵심 주제:** $O(n^2)$ vs $O(n \log n)$, 입력 성질(거의 정렬·역순)에 따른 성능, 안정 정렬(Stable Sort), $O(\log n)$ 이진 탐색(키프레임 구간 찾기)

#### 핵심 원리
- **“가장 빠른 정렬”은 입력에 달렸다:**
  - 일반적인 무작위 입력 1,000개에서 $O(n^2)$은 약 100만 번, $O(n \log n)$(병합·퀵·인트로)은 약 1만 번 비교한다.
  - 그러나 반투명 스프라이트를 깊이순으로 매 프레임 다시 정렬하는 것처럼 **지난 프레임과 거의 같은 순서(거의 정렬됨)** 에서는 단순한 **삽입 정렬**이 $O(n)$에 가깝게 끝난다. 반면 끝 피벗 퀵 정렬은 이미 정렬되거나 역순인 입력에서 $O(n^2)$으로 나빠진다(실무 라이브러리는 피벗 선택과 인트로소트로 방어).
- **안정 정렬 (`Stable Sort`):**
  - 기준 값이 같은 원소들의 **기존 상대 순서**를 유지하는 정렬(예: 점수순 리더보드를 팀별로 재정렬할 때 팀 내 점수순 유지).
  - `.NET`의 `List.Sort`·`Array.Sort`는 **불안정(인트로 정렬)** 이고, LINQ의 `OrderBy`·`ThenBy`는 **안정 정렬**이다. 불안정 정렬에서 순서를 지키려면 비교자에 2차 기준을 넣는다.
- **이진 탐색 (`Binary Search`):**
  - 정렬된 배열에서 가운데 값과 비교해 매 단계 절반을 버린다 → **$O(\log n)$**(100만 개도 최대 약 20번). 애니메이션 커브에서 현재 시간 $t$가 어느 두 키프레임 사이인지 찾는 데 널리 쓴다. (.NET `Array.BinarySearch`·`List.BinarySearch`는 못 찾으면 들어갈 자리의 비트 반전 `~index`를 반환한다.)

#### 코드 예제 (키프레임 구간 찾기 & 깊이 정렬)
```csharp
// t가 들어 있는 키프레임 구간의 시작 인덱스 (times는 오름차순)
static int FindSegment(float[] times, float t)
{
    int lo = 0, hi = times.Length - 1;
    if (t <= times[lo]) return 0;
    if (t >= times[hi]) return hi - 1;
    while (hi - lo > 1)                // 불변식: times[lo] <= t < times[hi]
    {
        int mid = lo + (hi - lo) / 2;  // (lo + hi) / 2는 int 범위를 넘칠 수 있다
        if (times[mid] <= t) lo = mid;
        else hi = mid;
    }
    return lo;
}

static void SortBackToFront(List<Renderable> items) =>
    items.Sort((a, b) => b.Depth.CompareTo(a.Depth));  // 먼 것부터
```

#### 흔한 함정 (`주의`)
- **정렬 안 된 데이터에 이진 탐색:** 예외 없이 조용히 틀린 답을 낸다.
- **일관성 없는 비교자:** 무작위 값, 변하는 값, 또는 `float.NaN`이 비교에 섞이면 정렬 결과가 깨지거나 예외가 난다.
- **매 프레임 전체 정렬 / 동률 스프라이트 깜빡임:** 상위 몇 개만 필요하면 힙이 낫고, 깊이가 같은 스프라이트가 프레임마다 순서가 뒤집혀 깜빡이면 2차 기준(ID 등)이나 안정 정렬을 쓴다.

#### 정리 및 한 줄 요약
- **정리:** 일반 정렬은 $O(n \log n)$, 거의 정렬된 입력엔 삽입 정렬, `List.Sort`는 불안정/`OrderBy`는 안정, 이진 탐색은 정렬된 데이터에서 $O(\log n)$(`mid = lo + (hi - lo) / 2`).
- **한 줄 요약:** “정렬은 입력을 보고 고르고, 정렬해 두었다면 반씩 잘라 찾는다.”

---

### 3.2 캐싱과 메모이제이션 (`Caching & Memoization`)
- **난이도:** 중급 | **선수 개념:** 해시 테이블
- **핵심 주제:** 메모이제이션(지수 → 선형), 동적 계획법(DP 표 채우기), 더티 플래그(Dirty Flag)와 캐시 무효화, 크기 제한 LRU 캐시

#### 핵심 원리
- **메모이제이션 (`Memoization`):** `fib(5)`를 단순 재귀로 돌리면 `fib(3)` 2번, `fib(2)` 3번 등 같은 하위 문제를 지수적으로 다시 푼다. 입력 → 답을 사전에 저장해 두면 이미 푼 문제는 계산 없이 바로 반환한다.
- **동적 계획법 (`Dynamic Programming`):** 메모이제이션을 반복문으로 바꿔 작은 답부터 표를 채운다. 예: 8×5 격자(`40칸`)에서 오른쪽·아래로만 가는 최소 비용 경로는 가능한 경로가 330가지지만, $\text{best}(x,y) = \text{비용}(x,y) + \min(\text{위}, \text{왼쪽})$ 점화식으로 표를 한 번씩만 채워 **40번 계산**으로 끝내고 화살표를 역추적해 최적 경로를 얻는다.
- **캐시 무효화와 더티 플래그 (`Dirty Flag`):**
  - 캐시는 “입력이 같으면 답도 같다”는 전제 위에 있다. 장비·버프 변경 시 캐시를 지우지 않으면 낡은 값(`stale cache`) 버그가 발생한다.
  - **더티 플래그:** 입력이 바뀔 때마다 “다시 계산 필요(`_dirty = true`)” 표시만 해 두고, 실제로 값이 읽힐 때(`get`) 한 번만 다시 계산한다.
- **크기 제한 캐시 (`LRU`, Least Recently Used):** 텍스처·사운드·경로처럼 무거운 캐시는 무한정 키울 수 없으므로 가장 오래 안 쓴 항목부터 버린다.

#### 코드 예제 (메모이제이션 + 무효화 + 더티 플래그)
```csharp
// 1) 메모이제이션: 같은 입력이면 저장된 답
private readonly Dictionary<(int From, int To), float> _pathCost = new();
public float PathCost(int from, int to)
{
    if (_pathCost.TryGetValue((from, to), out float cost)) return cost;
    cost = ComputePathCost(from, to);              // 비싼 계산 (A* 등)
    _pathCost[(from, to)] = cost;
    return cost;
}

public void OnMapChanged() => _pathCost.Clear();   // 2) 입력이 바뀌면 무효화

// 3) 더티 플래그: 값이 필요할 때, 바뀌었을 때만 다시 계산
private bool _statsDirty = true;
private float _damage;
public float Damage
{
    get
    {
        if (_statsDirty) { _damage = ComputeDamage(); _statsDirty = false; }
        return _damage;
    }
}
public void Equip(Item weapon) { _weapon = weapon; _statsDirty = true; }
```

#### 흔한 함정 (`주의`)
- **무효화 누락 / 불완전한 키:** 입력 변경 경로를 한 곳으로 모으지 않으면 낡은 값이 남는다. 결과를 결정하는 모든 입력(예: 유닛 크기, 숨은 상태)을 키에 포함해야 한다.
- **끝없이 자라는 캐시 / 측정 없는 캐시:** LRU 제한이나 씬 전환 시 비우기가 없으면 메모리 누수가 되며, 계산이 해시 조회보다 싸면 캐시가 오히려 느리다.
- **`float` 키:** `0.1 + 0.2`와 `0.3`은 다른 키가 되므로 좌표는 정수 칸 좌표로 변환해 키로 쓴다.

#### 정리 및 한 줄 요약
- **정리:** 메모이제이션/DP로 중복 계산을 없애고, 키에는 모든 결정을 담고, 입력 변경 시 무효화(또는 더티 플래그로 지연 계산)하며, 크기는 LRU로 제한한다.
- **한 줄 요약:** “한 번 구한 답은 기억하되, 질문이 바뀌면 잊어라.”


---

## 4. 최적화 알고리즘 (`Optimization Algorithms`)

### 4.1 언덕 오르기와 담금질 기법 (`Hill Climbing & Simulated Annealing`)
- **난이도:** 중급 | **선수 개념:** 난수와 확률 분포
- **핵심 주제:** 평가 함수, 이웃(Neighbor), 지역 최적해(Local Optimum), 무작위 재시작, 담금질 기법(온도와 냉각), 순찰 경로 2-opt 최적화

#### 핵심 원리 및 공식
- **언덕 오르기 (`Hill Climbing`):**
  1. 임의의 답에서 출발해 **평가 함수**로 점수를 매긴다.
  2. 조금만 바꾼 **이웃 답**들을 살펴 더 좋은 쪽으로 옮긴다.
  3. 더 좋은 이웃이 없으면 멈춘다 — 이곳은 **지역 최적해(Local Optimum)** 일 뿐 전체에서 가장 높은 전역 최적해가 아닐 수 있다.
  - 보완책 1: **무작위 재시작** (여러 출발점에서 시작해 최고 결과 선택).
- **담금질 기법 (`Simulated Annealing`):**
  - 금속을 뜨겁게 달궜다 천천히 식히는 과정처럼, 더 나쁜 이웃도 확률적으로 받아들여 골짜기를 넘어 지역 최적해에서 탈출한다:
    $$P(\text{받아들임}) = e^{\Delta / T}$$
    ($\Delta = \text{새 점수} - \text{현재 점수} < 0$, $T$ = 온도)
  - 온도 $T$가 높을 때는 나쁜 이동도 자주 받아들이고, 냉각률(예: 매 단계 $\times 0.995$)로 $T$를 서서히 낮추면 결국 언덕 오르기처럼 수렴한다.
  - 나쁜 쪽으로도 이동하므로 마지막 상태가 아니라 **지나온 것 중 최선(`best`)** 을 반환한다.
- **게임 예 — 순찰 경로 다듬기:** 지점 16개 순회 순서는 $15!/2 \approx 6500\text{억}$ 가지다. 경로의 한 구간을 뒤집는 **2-opt** 를 이웃으로 정의하면 엇갈린 선이 거의 항상 풀어진다. (스폰 배치, 절차적 레벨 다듬기, 밸런스 수치 조정, 텍스처 아틀라스 패킹에도 활용)

#### 코드 예제
```csharp
// 더 나쁜 이웃도 가끔 받아들여 지역 최적해를 빠져나온다
static T Anneal<T>(T start, Func<T, float> score, Func<T, Random, T> neighbor,
                   float t0, float cooling, int steps, Random rng)
{
    T current = start, best = start;
    float cur = score(current), bestScore = cur, t = t0;
    for (int i = 0; i < steps; i++)
    {
        T next = neighbor(current, rng);            // 조금만 바꾼 후보
        float delta = score(next) - cur;            // +면 더 좋음
        if (delta >= 0 || rng.NextDouble() < MathF.Exp(delta / t))
        {
            current = next; cur += delta;
            if (cur > bestScore) { best = current; bestScore = cur; }
        }
        t *= cooling;                               // 서서히 식힌다 (예: 0.995)
    }
    return best;                                    // 지나온 것 중 최선
}
```
*(고정 시드의 `Random`을 넘기면 결과를 재현해 디버깅할 수 있다.)*

#### 흔한 함정 (`주의`)
- **온도와 점수의 단위 불일치:** 점수 변화가 보통 1000 단위인데 온도 $T_0 = 1$이면 $e^{-1000} \approx 0$이 되어 그냥 언덕 오르기가 된다. 시작 온도는 “흔한 나쁜 이동의 크기” 수준으로 잡는다.
- **이웃이 너무 큼 / 너무 빠른 냉각:** 한 번에 너무 많이 바꾸면 무작위 탐색이 되고, 냉각률이 너무 작으면(예: `0.95`) 골짜기를 넘기 전에 식어 버린다.
- **평가 함수 설계 실패:** “짧은 경로”만 재면 위험 지역을 가로지르는 경로가 나온다. 원하는 모든 조건을 점수에 반영해야 한다.

#### 정리 및 한 줄 요약
- **정리:** 언덕 오르기는 빠르지만 지역 최적해에 갇힌다. 담금질은 나쁜 이동을 $e^{\Delta/T}$ 확률로 허용하며 온도를 천천히 식히고, 지나온 최선(`best`)을 반환한다.
- **한 줄 요약:** “조금씩 고쳐 오르되, 가끔은 내려가야 더 높은 산을 만난다.”

---

### 4.2 유전 알고리즘 (`Genetic Algorithms`)
- **난이도:** 심화 *(원문: 고급)* | **선수 개념:** 언덕 오르기와 담금질 기법
- **핵심 주제:** 유전자 표현과 적합도(Fitness), 토너먼트 선택, 교차(Crossover), 돌연변이율 균형, 엘리트 보존(Elitism)

#### 핵심 원리
- **집단의 진화:** 64칸 이진 그림처럼 가능한 해가 $2^{64} \approx 1.8 \times 10^{19}$개일 때, 답 하나를 고치는 대신 **해의 집단(Population)** 을 키운다.
- **한 세대에 일어나는 세 가지 연산 + 엘리트 보존:**
  1. **엘리트 보존 (`Elitism`):** 최고 적합도 개체를 그대로 다음 세대로 넘겨 최고 점수가 후퇴하지 않게 한다.
  2. **선택 (`Selection`):** 무작위로 둘(또는 몇)을 뽑아 더 나은 쪽을 부모로 고르는 **토너먼트 선택**. 좋은 개체가 자주 뽑히되 약한 개체에도 기회가 남는다(토너먼트 크기가 커지면 선택압 증가 → 빠른 수렴·다양성 감소).
  3. **교차 (`Crossover`):** 자를 지점을 정해 앞부분은 부모 A, 뒷부분은 부모 B에게서 받아 좋은 부분을 조합한다.
  4. **돌연변이 (`Mutation`):** 유전자 일부를 무작위로 뒤집는다. 집단에 없던 새 재료를 만드는 유일한 수단이다.
- **돌연변이율의 균형:**
  - `0%`면 초기 집단에 없던 유전자가 생기지 않아 **조기 수렴**에 빠진다.
  - 너무 높으면(`8%`, `25%`) 좋은 개체도 매 세대 파괴되어 무작위 탐색이 된다.
  - 흔한 출발점: **유전자 길이의 역수($1/\text{길이}$)** 정도(예: 64칸이면 $1/64 \approx 1.6\%$).
- **게임 활용:** 평가는 가능하지만 정답 공식이 없는 AI 매개변수 튜닝, 레이싱 라인·차량 세팅, 절차적 레벨·무기 생성, 밸런스 탐색. (담금질과 달리 여러 영역을 동시 탐색하며 교차가 유효한 표현에 강하다.)

#### 코드 예제 (한 세대 생성)
```csharp
// 한 세대: 엘리트 보존 + 토너먼트 선택 + 한 점 교차 + 돌연변이
static bool[][] NextGeneration(bool[][] pop, Func<bool[], float> fitness,
                               float mutationRate, Random rng)
{
    var scores = pop.Select(fitness).ToArray();
    var next = new bool[pop.Length][];
    next[0] = pop[Array.IndexOf(scores, scores.Max())];   // 최고는 그대로
    for (int k = 1; k < pop.Length; k++)
    {
        bool[] a = Pick(), b = Pick();
        int cut = rng.Next(1, a.Length);                  // 교차 지점
        var child = a[..cut].Concat(b[cut..]).ToArray();
        for (int i = 0; i < child.Length; i++)
            if (rng.NextDouble() < mutationRate) child[i] = !child[i];
        next[k] = child;
    }
    return next;

    bool[] Pick()                                        // 토너먼트: 둘 중 나은 쪽
    {
        int i = rng.Next(pop.Length), j = rng.Next(pop.Length);
        return scores[i] >= scores[j] ? pop[i] : pop[j];
    }
}
```
*(실전에서는 매 세대 배열을 새로 만들지 않고 재사용해 GC를 줄인다.)*

#### 흔한 함정 (`주의`)
- **적합도의 허점을 판다:** “오래 살아남기”만 재면 구석에 숨는 AI가, “이동 거리”만 재면 맵 버그로 날아가는 차가 나온다. 결과는 반드시 눈으로 검증해야 한다.
- **조기 수렴 / 평가 비용:** 집단 100 × 세대 200 = 시뮬레이션 2만 판. 빠른 헤드리스 시뮬레이션과 병렬화가 사실상 필수다.
- **잘못된 유전자 표현:** 순서가 중요한 경로 문제에 단순 한 점 교차를 쓰면 같은 지점이 중복된 불량 자식이 생긴다.

#### 정리 및 한 줄 요약
- **정리:** 유전자 표현 + 적합도 평가, 세대마다 엘리트 보존 + 선택(방향) → 교차(조합) → 돌연변이(새 재료, 약 $1/\text{길이}$). 적합도 허점과 평가 비용에 주의한다.
- **한 줄 요약:** “잘하는 것들이 섞이고 가끔 실수하며, 세대마다 조금씩 나아진다 — 점수가 정확할 때만.”

---

## 5. 알고리즘 실습: 미로 던전 (`Algorithm Lab: Maze Dungeon`)

### 5.1 미로 던전 실습 개요: 게임을 알고리즘으로 나누기 (`Maze Dungeon Lab: Breaking a Game into Algorithms`)
- **난이도:** 중급 *(원문: 중급, 전체 로드맵 입문→중급)* | **선수 개념:** 자료구조 한눈에 보기, 일반화 컬렉션
- **핵심 주제:** 미니 게임의 3개 시스템 분리(입출력·호출 빈도), 6개 실습 자료구조 지도, `Cell`(`readonly record struct`)과 `Grid`(`[Y, X]` 인덱서·`Parse`·`Print`) 구현

#### 핵심 원리 및 시스템 설계
- **세 시스템으로 나누기:**

| 시스템 | 입력 | 출력 | 호출 빈도 | 고칠 증상 & 핵심 자료구조 |
| --- | --- | --- | --- | --- |
| **맵 생성** | 방 수, 시드 | `Grid` (벽·바닥 타일) | 층 입장 시 1회 (로딩) | 미로 질감(`Stack`/`Queue`/`Random`), 묶음(`Relabel` vs `UnionFind`) |
| **길찾기** | `Grid`, 출발, 도착 | `List<Cell>` 경로 | 클릭 시·AI 추적 시 가끔 | 방문(`bool[,]`/`HashSet`/탐색 번호), 열린 목록(`List` vs `PriorityQueue`) |
| **충돌 검사** | 위치, 반지름 배열 | 겹친 쌍 | **매 프레임** (60fps=초당 60회, 예산 `16.67 ms`) | 그릇(`Dictionary`/`List[]`/`FlatGrid`), 공간 분할(그리드/쿼드트리/스윕) |

- **비교 기준:** **연산 횟수**로 증가 모양(PC 독립)을 보고, **Release 실행 시간(평균·최대)** 과 할당/GC로 상수를 본다.
- **격자 표현 규칙:**
  - 방 `cols × rows`개짜리 미로는 타일 `(2 * cols + 1) × (2 * rows + 1)`칸이다.
  - 방은 항상 `X`, `Y`가 모두 **홀수**인 칸이고, 방 사이의 칸이 벽이다.
  - `Cell(X, Y)`: `X`가 열(가로), `Y`가 행(세로). 방향 `0~3`은 위(`Dy = -1`), 오른쪽(`Dx = 1`), 아래(`Dy = 1`), 왼쪽(`Dx = -1`).
  - 2차원 배열 `_tiles`는 `[행, 열] = [Y, X]` 순서를 **인덱서 `this[Cell c]` 한 곳에만** 숨긴다.

#### 코드 예제 (`Cell.cs` & `Grid.cs`)
```csharp
// Cell.cs (최상위 문 프로젝트 호환을 위해 namespace 없이 작성)
public readonly record struct Cell(int X, int Y)
{
    // 방향 번호 0~3: 위, 오른쪽, 아래, 왼쪽
    static readonly int[] Dx = { 0, 1, 0, -1 };
    static readonly int[] Dy = { -1, 0, 1, 0 };

    // dir 방향으로 distance칸 떨어진 칸
    public Cell Neighbor(int dir, int distance = 1)
    {
        return new Cell(X + Dx[dir] * distance, Y + Dy[dir] * distance);
    }
}

// Grid.cs
public enum Tile { Wall, Floor, Swamp }   // Wall이 0이라 새 격자는 모두 벽

public class Grid
{
    readonly Tile[,] _tiles;   // [행, 열] = [Y, X]

    public int Width { get; }
    public int Height { get; }

    public Grid(int width, int height)
    {
        Width = width;
        Height = height;
        _tiles = new Tile[height, width];
    }

    public Tile this[Cell c]
    {
        get { return _tiles[c.Y, c.X]; }
        set { _tiles[c.Y, c.X] = value; }
    }

    public bool InBounds(Cell c)
    {
        return c.X >= 0 && c.X < Width && c.Y >= 0 && c.Y < Height;
    }

    public bool IsWalkable(Cell c)
    {
        return InBounds(c) && this[c] != Tile.Wall;
    }

    // '#' 벽, '~' 늪, 나머지 바닥
    public static Grid Parse(string[] lines)
    {
        var grid = new Grid(lines[0].Length, lines.Length);
        for (int y = 0; y < grid.Height; y++)
            for (int x = 0; x < grid.Width; x++)
                grid[new Cell(x, y)] = lines[y][x] switch
                {
                    '#' => Tile.Wall,
                    '~' => Tile.Swamp,
                    _ => Tile.Floor,
                };
        return grid;
    }

    // 한 칸을 두 글자로 찍는다: 벽 ##, 늪 ~~, 바닥 빈칸
    public void Print(Cell? hero = null, Cell? goal = null,
                      List<Cell>? path = null)
    {
        var onPath = new bool[Height, Width];
        if (path != null)
            foreach (Cell c in path) onPath[c.Y, c.X] = true;

        for (int y = 0; y < Height; y++)
        {
            for (int x = 0; x < Width; x++)
            {
                var c = new Cell(x, y);
                if (c == hero) Console.Write("@@");
                else if (c == goal) Console.Write("$$");
                else if (onPath[y, x]) Console.Write("::");
                else Console.Write(this[c] switch
                {
                    Tile.Wall => "##",
                    Tile.Swamp => "~~",
                    _ => "  ",
                });
            }
            Console.WriteLine();
        }
    }
}
```
*(예제 실행 출력: `13×9` 손그림 맵에서 바닥 `43칸`, 늪 `6칸`)*

#### 흔한 함정 (`주의`)
- **`namespace` 남김 (`CS0246`):** 최상위 문 `Program.cs` 프로젝트에서 새 클래스에 `namespace MazeDungeon;`을 남기면 다른 파일에서 `Cell`을 찾지 못한다.
- **`readonly record struct` 필드 수정 (`CS8852`):** `hero.X = 2;`는 컴파일 오류. `hero.Neighbor(1)`이나 `hero with { X = 2 }`로 새 값을 만든다(불변이라 `HashSet`/`Dictionary` 키로 안전).
- **`[X, Y]` 뒤바뀜 / 줄 길이 불일치 (`IndexOutOfRangeException`):** 배열 인덱싱은 `Grid` 인덱서 한 곳에서만 `[c.Y, c.X]`로 변환하고, 손그림 맵 문자열은 모든 줄 길이를 맞춘다.

#### 정리 및 한 줄 요약
- **정리:** 게임을 맵 생성·길찾기·충돌 검사로 나누어 빈도와 예산에 따라 자료구조를 고르고, 공통 기반인 불변 `Cell`과 `[Y, X]` 캡슐화 `Grid`를 만든다.
- **한 줄 요약:** “게임을 시스템으로 나누고, 시스템이 하는 일로 자료구조를 고르고, 횟수와 시간으로 확인한다.”

---

### 5.2 미로 만들기 ①: 성장 트리와 그릇 바꾸기 (`Maze ①: Growing Tree & Swapping Containers`)
- **난이도:** 중급 | **선수 개념:** 미로 던전 실습 개요, 스택과 큐
- **핵심 주제:** 완전 미로(신장 트리: 통로 수 = 방 수 − 1), 성장 트리(`Growing Tree`), `IFrontier`(`Stack`·`Queue`·`Random`), 재귀 vs 명시적 스택, `Swap-Back` 삭제 $O(1)$

#### 핵심 원리 및 실측 결과
- **미로 = 신장 트리 (`Spanning Tree`):** 벽을 반반 무작위로 세우면 갈 수 없는 방과 순환이 동시에 생긴다. **완전 미로(perfect maze)** 는 모든 방이 순환 없이 이어진 신장 트리이며, 방이 $n$개면 통로는 정확히 **$n - 1$개**다.
- **성장 트리 알고리즘:**
  1. 시작 방 `(1, 1)`을 바닥으로 파고 그릇(`frontier`)에 넣는다.
  2. 그릇이 빌 때까지 반복: `cell = frontier.Pick()` → 두 칸 옆에 아직 벽인 방이 있으면 사이 벽과 옆 방을 파고 `frontier.Add(next)` → 사방이 막혔으면 `frontier.RemovePicked()`.
- **그릇만 바꾸면 미로 질감이 바뀐다 (`60×60` 방 = 3,600개, 시드 7 실측):**

| 그릇 (`IFrontier`) | 선택 규칙 | 미로 모양 | 막다른 길 | 갈림길 | 그릇 최대 크기 |
| --- | --- | --- | --- | --- | --- |
| `StackFrontier` | 가장 최근 칸 | 막힐 때까지 깊이 파는 길고 구불구불한 통로 | 384 | 379 | 1,665 |
| `QueueFrontier` | 가장 오래된 칸 | 시작점 쪽에서 빗살처럼 곧게 뻗는 쉬운 미로 | 114 | 112 | 62 |
| `RandomFrontier` | 무작위 칸 | 짧은 가지와 막다른 길이 많은 프림(Prim) 유사 미로 | 1,002 | 908 | 252 |

  *(12×6 방, 시드 7, `StackFrontier` 출력: 막다른 길 9개, 갈림길 7개, 그릇 최대 46칸)*
- **재귀 vs 명시적 스택:** 재귀 호출은 약 1MB의 스레드 호출 스택을 그릇으로 쓰는 것과 같다. 실습 PC(Release)에서 재귀 깊이는 `9,869`까지 버티다 `11,061`에서 `Stack overflow.`(catch 불가)로 프로세스가 종료됐다. 힙의 `StackFrontier`는 `1000×1000` 방(깊이 `238,186`)도 약 `50 ms`에 완료한다.
- **`RandomFrontier`의 $O(1)$ 바꿔 지우기 (`Swap-Back`):** 순서가 의미 없는 목록에서는 `List.RemoveAt(i)`($O(n)$) 대신 맨 뒤 원소를 빈자리에 덮어쓰고 끝을 지운다($O(1)$).

| 방 크기 (`RandomFrontier`, Release) | 바꿔 지우기 (`O(1)`) | `RemoveAt(i)` (`O(n)`) |
| --- | --- | --- |
| `300×300` | `6 ms` | `18 ms` |
| `1000×1000` (그릇 최대 약 4,000칸) | `71 ms` | `3,100 ms` (약 44배 느림) |
| `2000×2000` | `279 ms` | `26.7 s` |

#### 코드 예제 (`Frontier.cs` & `MazeGenerator.cs`)
```csharp
// Frontier.cs
public interface IFrontier
{
    int Count { get; }
    void Add(Cell cell);
    Cell Pick();          // 이번에 넓힐 칸을 고른다 (빼지는 않는다)
    void RemovePicked();  // 고른 칸을 그릇에서 뺀다
}

public class StackFrontier : IFrontier
{
    readonly Stack<Cell> _stack = new();
    public int Count => _stack.Count;
    public void Add(Cell cell) => _stack.Push(cell);
    public Cell Pick() => _stack.Peek();
    public void RemovePicked() => _stack.Pop();
}

public class QueueFrontier : IFrontier
{
    readonly Queue<Cell> _queue = new();
    public int Count => _queue.Count;
    public void Add(Cell cell) => _queue.Enqueue(cell);
    public Cell Pick() => _queue.Peek();
    public void RemovePicked() => _queue.Dequeue();
}

public class RandomFrontier : IFrontier
{
    readonly List<Cell> _list = new();
    readonly Random _rng;
    int _picked;

    public RandomFrontier(Random rng) { _rng = rng; }
    public int Count => _list.Count;
    public void Add(Cell cell) => _list.Add(cell);
    public Cell Pick() { _picked = _rng.Next(_list.Count); return _list[_picked]; }

    public void RemovePicked()
    {
        int last = _list.Count - 1;
        _list[_picked] = _list[last];   // 맨 뒤 칸을 빈자리로 옮기고
        _list.RemoveAt(last);           // 맨 뒤를 지운다: O(1)
    }
}

// MazeGenerator.cs
public static class MazeGenerator
{
    public static Grid GrowingTree(int cols, int rows,
        IFrontier frontier, Random rng, out int peak)
    {
        var grid = new Grid(cols * 2 + 1, rows * 2 + 1);
        var start = new Cell(1, 1);
        grid[start] = Tile.Floor;
        frontier.Add(start);
        peak = 1;

        while (frontier.Count > 0)
        {
            Cell cell = frontier.Pick();
            if (TryPickDirection(grid, cell, rng, out int dir))
            {
                grid[cell.Neighbor(dir)] = Tile.Floor;   // 사이 벽
                Cell next = cell.Neighbor(dir, 2);
                grid[next] = Tile.Floor;                 // 옆 방
                frontier.Add(next);
                peak = Math.Max(peak, frontier.Count);
            }
            else
            {
                frontier.RemovePicked();                 // 사방이 막힘
            }
        }
        return grid;
    }

    static readonly int[] Candidates = new int[4];

    static bool TryPickDirection(Grid grid, Cell cell, Random rng, out int dir)
    {
        int count = 0;
        for (int d = 0; d < 4; d++)
        {
            Cell room = cell.Neighbor(d, 2);
            if (grid.InBounds(room) && grid[room] == Tile.Wall)
                Candidates[count++] = d;
        }
        dir = count > 0 ? Candidates[rng.Next(count)] : -1;
        return count > 0;
    }
}
```

#### 흔한 함정 (`주의`)
- **재귀로 큰 미로 생성:** `100×100`에선 되다가 `200×200`(깊이 `16,369`)에서 프로세스가 종료된다. 힙의 `Stack<Cell>`을 쓴다.
- **시드 없는 `new Random()`:** 재현이 불가능해 버그 제보를 받아도 같은 미로를 다시 만들 수 없다.
- **`cols * 2 + 1`에서 `+ 1` 누락:** 오른쪽·아래쪽 외곽 벽이 사라진다.
- **`RandomFrontier`에서 `RemoveAt(_picked)` 사용 / 반대로 `Stack`·`Queue` 흉내에 바꿔 지우기 오용:** 순서가 무의미한 곳만 바꿔 지우기를 쓴다.

#### 정리 및 한 줄 요약
- **정리:** 성장 트리는 `Pick`→파기·`Add`→막히면 `RemovePicked`를 반복하며, 그릇(`Stack`/`Queue`/`Random`)에 따라 미로 질감이 결정된다. 큰 맵은 명시적 `Stack`, 무작위 목록은 `Swap-Back` 삭제, 시드 고정 필수.
- **한 줄 요약:** “알고리즘은 그대로, 그릇만 바꾸면 미로가 바뀐다.”

---

### 5.3 미로 만들기 ②: 크루스칼과 유니온 파인드 (`Maze ②: Kruskal & Union-Find`)
- **난이도:** 중급 | **선수 개념:** 미로 만들기 ①: 성장 트리와 그릇 바꾸기
- **핵심 주제:** 크루스칼 미로, 피셔–예이츠(Fisher–Yates) 셔플, 번호 다시 붙이기($O(n^2)$) vs 유니온 파인드(경로 압축 + 크기 기준 합치기), 순환 길(`AddLoops`)

#### 핵심 원리 및 실측 비교
- **크루스칼(`Kruskal`) 미로:** 각 방의 오른쪽·아래쪽 벽 목록을 모은 뒤 무작위로 섞고, 벽을 하나씩 보며 양쪽 방이 **아직 다른 묶음**일 때만 벽을 허물고 두 묶음을 합친다. 끝날 때 허문 벽은 정확히 $\text{방 수} - 1$개다.
- **피셔–예이츠(`Fisher–Yates`) 섞기:** 뒤에서부터 `i`번 칸을 `0..i` 범위(`rng.Next(i + 1)`)와 바꾼다. 경우의 수가 $n!$이라 모든 순열이 같은 확률(`1/6 ≈ 16.7%`)로 나온다.
- **서로소 집합(`Disjoint Set`) 구현 비교 — 16억 번 vs 16만 번:**
  - **① `RelabelSets` (번호 다시 붙이기):** 합칠 때마다 전체 배열을 훑어 `old` 번호를 `keep`으로 바꾼다. 정확히 $(n - 1) \cdot n$회 비교($O(n^2)$).
  - **② `UnionFind` (유니온 파인드):** 각 원소가 부모 인덱스만 가리키며, 뿌리(root)가 묶음 이름이다.
    - **경로 압축 (`Path Compression`):** `Find` 시 지나온 노드를 뿌리에 직접 연결.
    - **크기 기준 합치기 (`Union by Size`):** 작은 나무를 큰 나무 밑에 붙여 트리 높이를 억제(연산당 사실상 상수 시간 $\alpha(n) \le 4$).

| 방 수 ($n$, 시드 7, Release) | `RelabelSets` (`Steps` / 시간) | `UnionFind` (둘 다 적용, `Steps` / 시간) | 비고 (`200×200` 변형) |
| --- | --- | --- | --- |
| 2,500개 (`50×50`) | `6,247,500`회 / `18.3 ms` | `9,350`회 / `2.9 ms` *(JIT 포함)* | — |
| 10,000개 (`100×100`) | `99,990,000`회 / `91.1 ms` | `38,671`회 / `0.8 ms` | — |
| 40,000개 (`200×200`) | `1,599,960,000`회 / `773.4 ms` | `156,912`회 / `2.8 ms` *(높이 6)* | 둘 다 끄면 `84,873,508`회·높이 `1,718` / 크기만 `302,088`회·높이 `8` / 압축만 `302,538`회·높이 `11` |

- **순환 길 추가 (`AddLoops`):** 크루스칼 미로(60×60 시드 7: 막다른 길 1,101 / 갈림길 963)는 짧은 가지가 많다. `(x + y) % 2 == 1`인 남은 벽을 `chance = 0.15` 확률로 더 허물면 막다른 길 703·갈림길 1,463(시드 3 기준 528칸 추가 개방)의 **순환 길이 있는 던전**이 되어 길찾기 실습에 적합해진다.

#### 코드 예제 (`RoomSets.cs` & `Kruskal.cs`)
```csharp
// RoomSets.cs — UnionFind
public class UnionFind : IRoomSets
{
    readonly int[] _parent;
    readonly int[] _size;
    public long Steps { get; private set; }

    public UnionFind(int count)
    {
        _parent = new int[count];
        _size = new int[count];
        for (int i = 0; i < count; i++) { _parent[i] = i; _size[i] = 1; }
    }

    public int Find(int x)
    {
        int root = x;
        while (_parent[root] != root) { root = _parent[root]; Steps++; }
        while (_parent[x] != root)                 // 경로 압축
        {
            int next = _parent[x];
            _parent[x] = root;
            x = next;
        }
        return root;
    }

    public bool Union(int a, int b)
    {
        int ra = Find(a), rb = Find(b);
        if (ra == rb) return false;                // 이미 이어져 있다
        if (_size[ra] < _size[rb]) (ra, rb) = (rb, ra);
        _parent[rb] = ra;                          // 작은 나무를 큰 나무 밑에
        _size[ra] += _size[rb];
        return true;
    }
}

// Kruskal.cs
public static class Kruskal
{
    public static Grid Generate(int cols, int rows, IRoomSets sets, Random rng)
    {
        var grid = new Grid(cols * 2 + 1, rows * 2 + 1);
        var walls = new List<(Cell Room, int Dir)>();
        for (int ry = 0; ry < rows; ry++)
            for (int rx = 0; rx < cols; rx++)
            {
                var room = new Cell(rx * 2 + 1, ry * 2 + 1);
                grid[room] = Tile.Floor;
                if (rx < cols - 1) walls.Add((room, 1));   // 오른쪽
                if (ry < rows - 1) walls.Add((room, 2));   // 아래쪽
            }

        Shuffle(walls, rng);
        foreach (var (room, dir) in walls)
        {
            Cell other = room.Neighbor(dir, 2);
            if (sets.Union(Index(room, cols), Index(other, cols)))
                grid[room.Neighbor(dir)] = Tile.Floor;   // 허문다
        }
        return grid;
    }

    static int Index(Cell room, int cols) => room.Y / 2 * cols + room.X / 2;

    static void Shuffle<T>(List<T> list, Random rng)
    {
        for (int i = list.Count - 1; i > 0; i--)
        {
            int j = rng.Next(i + 1);
            (list[i], list[j]) = (list[j], list[i]);
        }
    }

    public static int AddLoops(Grid grid, double chance, Random rng)
    {
        int removed = 0;
        for (int y = 1; y < grid.Height - 1; y++)
            for (int x = 1; x < grid.Width - 1; x++)
            {
                if ((x + y) % 2 == 0) continue;   // 방·기둥은 건너뜀
                var wall = new Cell(x, y);
                if (grid[wall] != Tile.Wall || rng.NextDouble() >= chance) continue;
                grid[wall] = Tile.Floor;
                removed++;
            }
        return removed;
    }
}
```

#### 흔한 함정 (`주의`)
- **확인만 하고 합치지 않음:** `return ra != rb;`만 하고 `_parent[rb] = ra;`를 빠뜨리면 모든 벽이 허물어져 기둥만 남는다. 테스트에서 `허문 벽 수 = 방 수 - 1`을 검증한다.
- **경로 압축·크기 기준 합치기 누락:** 4만 개 방에서 15만 번이 `8,487만 번`으로 폭증한다.
- **피셔–예이츠 범위 오류 (`rng.Next(list.Count)`):** 카드 3장 60만 번 실험에서 `ABC/ACB/CAB`는 `22.2%`, `BAC/BCA/CBA`는 `11.1%`로 치우친다. 반드시 `rng.Next(i + 1)`을 쓴다(.NET 8+에서는 `rng.Shuffle(array)` 사용 가능).

#### 정리 및 한 줄 요약
- **정리:** 크루스칼은 피셔–예이츠로 섞은 벽을 순회하며 다른 묶음일 때만 허문다. 경로 압축+크기 합치기를 갖춘 유니온 파인드는 $O(n^2)$ 대비 연산을 수만 배 줄인다. `AddLoops`로 순환 길을 만든다.
- **한 줄 요약:** “이미 이어져 있나?”를 묻는 비용이 알고리즘 전체의 비용을 정한다.

---

### 5.4 길찾기 ①: BFS와 방문 기록 (`Pathfinding ①: BFS & Visited Sets`)
- **난이도:** 중급 | **선수 개념:** 미로 만들기 ②: 크루스칼과 유니온 파인드, 그래프 표현
- **핵심 주제:** 너비 우선 탐색(`Queue`), `cameFrom` 부모 역추적, `Queue`(BFS) ↔ `Stack`(DFS), 방문 기록 3종 비교(`bool[,]` vs `HashSet` vs 탐색 ID 재사용)

#### 핵심 원리 및 실측 비교
- **BFS(너비 우선 탐색)가 최단인 이유:** `Queue<Cell>`은 먼저 넣은 칸부터 꺼내므로 출발점에서 걸음 수 `0, 1, 2…` 순으로 물결처럼 퍼진다. 따라서 모든 걸음의 비용이 같을 때 보물을 처음 꺼낸 순간이 반드시 최단 경로다. (`Stack`으로 바꾸면 DFS가 되어 칸을 덜 꺼낼 순 있어도 최단을 보장 못함: `12×6` 던전에서 Queue는 **32걸음 / 138칸**, Stack은 **48걸음 / 107칸**)
- **경로 되짚기 (`cameFrom`):** 이웃을 큐에 **넣을 때** `cameFrom[next] = cell`로 부모 하나만 기록한다. 보물에 닿으면 `goal → start`로 거꾸로 따라간 뒤 `Reverse()`로 뒤집는다.
- **방문 기록 자료구조 3종 (500×500 방 = `1001×1001` 타일 순환 던전, Release 10회 평균):**
  1. **`bool[,] + Cell[,]`:** 인덱스 접근 $O(1)$으로 전체 탐색에 빠르지만, 매 탐색마다 `bool` 약 1MB + `Cell` 약 8MB를 할당한다.
  2. **`HashSet<Cell> + Dictionary<Cell, Cell>`:** 방문한 칸만 쓰지만 해시 계산과 리사이즈 비용이 든다.
  3. **재사용 배열 + 탐색 번호 (`_searchId`):** `_stamp`와 `_cameFrom` 배열을 한 번만 할당해 두고 탐색마다 `_searchId++`만 증가시킨다(`_stamp[y, x] == _searchId`로 판별). 배열을 비울(`Array.Clear`) 필요조차 없다.
     - 실측(`BfsSearcher`): 먼 보물 `(999,999)` **22.87 ms · 64 KB**(경로 목록), 가까운 보물 `(11,11)` **0.02 ms · 0 KB**. *(한 지도 전용이며, 서버가 오래 돌면 `int` 오버플로 전에 1회 초기화한다.)*

#### 코드 예제 (`PathFinder.Bfs` & `BfsSearcher`)
```csharp
// PathFinder.cs
public static class PathFinder
{
    public static List<Cell> Bfs(Grid grid, Cell start, Cell goal, out int expanded)
    {
        var frontier = new Queue<Cell>();
        var visited = new bool[grid.Height, grid.Width];
        var cameFrom = new Cell[grid.Height, grid.Width];

        frontier.Enqueue(start);
        visited[start.Y, start.X] = true;
        expanded = 0;

        while (frontier.Count > 0)
        {
            Cell cell = frontier.Dequeue();
            expanded++;
            if (cell == goal)
                return BuildPath(cameFrom, start, goal);

            for (int dir = 0; dir < 4; dir++)
            {
                Cell next = cell.Neighbor(dir);
                if (!grid.IsWalkable(next)) continue;
                if (visited[next.Y, next.X]) continue;
                visited[next.Y, next.X] = true;   // 넣을 때 표시!
                cameFrom[next.Y, next.X] = cell;  // 어디서 왔나
                frontier.Enqueue(next);
            }
        }
        return new List<Cell>();                  // 길이 없다
    }

    public static List<Cell> BuildPath(Cell[,] cameFrom, Cell start, Cell goal)
    {
        var path = new List<Cell>();
        for (Cell c = goal; c != start; c = cameFrom[c.Y, c.X])
            path.Add(c);
        path.Add(start);
        path.Reverse();
        return path;
    }
}

// 실전: 탐색 번호 재사용
public class BfsSearcher
{
    readonly Grid _grid;
    readonly int[,] _stamp;
    readonly Cell[,] _cameFrom;
    readonly Queue<Cell> _frontier = new();
    int _searchId;

    public BfsSearcher(Grid grid)
    {
        _grid = grid;
        _stamp = new int[grid.Height, grid.Width];
        _cameFrom = new Cell[grid.Height, grid.Width];
    }
    // Find 시작 시 _searchId++; _frontier.Clear(); 로 초기화 없이 재사용
}
```

#### 흔한 함정 (`주의`)
- **꺼낼 때 방문 표시:** 아직 큐에 있는 칸을 이웃 여러 곳이 중복 삽입한다. `39×39` 빈 방에서 넣은 수가 `1,521 → 2,965`로 두 배 늘고, 아예 표시를 안 하면 `7×7` 방에서 `577,172`번 꺼내며 큐에 `1,537,778`칸이 쌓인다. **반드시 넣을 때 표시**해 $O(V+E)$를 지킨다.
- **`path.Reverse()` 누락:** `path[0]`이 보물이 되어 용사가 보물 옆으로 순간 이동한다.
- **`[X, Y]` 뒤바뀜 (`IndexOutOfRangeException`) / 길 없음 처리 누락:** 길이 없으면 `path`가 빈 리스트가 되므로 `path.Count == 0`을 먼저 검사한다(길이 없을 때가 모든 칸을 훑어 가장 비싼 탐색).

#### 정리 및 한 줄 요약
- **정리:** BFS는 `Queue`로 걸음 수 순 탐색(비용 균일 시 최단 보장), 넣을 때 방문 표시로 $O(V+E)$, `cameFrom` 역추적 후 `Reverse`, 반복 탐색엔 탐색 ID 재사용 기법이 가장 빠르고 할당이 적다.
- **한 줄 요약:** “Queue로 가까운 칸부터, 넣을 때 표시하고, 부모를 적어 두었다가 거꾸로 따라간다.”

---

### 5.5 길찾기 ②: A*와 우선순위 큐 (`Pathfinding ②: A* & Priority Queues`)
- **난이도:** 중급 | **선수 개념:** 길찾기 ①: BFS와 방문 기록, A* 알고리즘
- **핵심 주제:** `Grid.Cost` 지형 비용(바닥 1, 늪 5), 다익스트라(Dijkstra), 휴리스틱 $h$와 A*($f = g + w \cdot h$), `PriorityQueue<Cell, int>` vs `List`, 낡은 항목(Stale Entry) 건너뛰기

#### 핵심 원리 및 실측 결과
- **왜 BFS가 실패하는가:** 바닥 비용 `1`, 늪 비용 `5`일 때, 손그림 늪 맵에서 BFS는 **18걸음 · 비용 30**을 고르지만, 다익스트라와 A*는 **24걸음 · 비용 24**의 우회로를 찾는다.
- **다익스트라 & A*:**
  $$f = g + w \times h$$
  - $g$: 출발부터 이 칸까지 실제로 든 가장 싼 누적 비용 (`best[cell] + grid.Cost(next)`).
  - $h$: 이 칸에서 보물까지의 **맨해튼 거리** $|a_x - b_x| + |a_y - b_y|$. 모든 칸 비용이 1 이상이므로 실제 남은 비용을 넘지 않는 **허용 휴리스틱(Admissible Heuristic)** 이다.
  - $w = 0$이면 다익스트라, $w = 1$이면 최적 A*, $w = 2$처럼 과대평가하면 덜 헤매지만 비싼 길(예: 비용 30)을 고를 수 있다.
- **낡은 항목(`Stale Entry`) 처리:** `.NET` `PriorityQueue`는 `decrease-key`가 없으므로 더 싼 `g`를 찾으면 새 우선순위로 한 번 더 `Enqueue`하고, `Dequeue` 시 `if (closed[cell.Y, cell.X]) continue;`로 옛 항목을 버린다. (`201×201` 동굴에서 이 줄을 빼면 꺼낸 칸이 `21,518 → 24,590`으로 3,072칸 중복 처리 발생)
- **실측 비교 — 넓은 동굴 `501×501` (바위 20% + 늪 300곳, Release 10회 평균, i5-12400F):**

| 알고리즘 + 열린 목록 구조 | 평균 시간 | 경로 비용 | 꺼낸 칸 (`expanded`) | `f` 비교 횟수 |
| --- | --- | --- | --- | --- |
| 다익스트라 + `PriorityQueue` | `30.22 ms` | 998 | 198,791 | — |
| **A* + `PriorityQueue`** | **`4.71 ms`** | 998 | 54,933 | — |
| 다익스트라 + `List` | `126.53 ms` | 998 | 198,791 | `100,677,546`회 |
| A* + `List` | `92.56 ms` | 998 | 24,090 | `88,195,597`회 |

- **미로 던전(방 `250²` + 늪) 실측:** 벽이 길을 비트는 미로에선 직선 거리 $h$가 덜 맞아 A*가 칸을 26%만 줄인다(동굴은 72%).
  - BFS(비용 1624): `4.22 ms` (134,219칸) / 다익스트라+PQ: `14.13 ms` (134,163칸) / **A*+PQ: `8.55 ms` (99,783칸, 비용 1240)** / 다익스트라+List: `55.98 ms` / A*+List: `99.37 ms`.

#### 코드 예제 (`Grid.Cost` & `AStar.Find`)
```csharp
// Grid.cs 추가
public int Cost(Cell c) => this[c] == Tile.Swamp ? 5 : 1;

// AStar.cs
public static class AStar
{
    // weight 0이면 다익스트라, 1이면 A*
    public static List<Cell> Find(Grid grid, Cell start, Cell goal,
                                  int weight, out int expanded)
    {
        var open = new PriorityQueue<Cell, int>();   // 우선순위 g + weight * h
        var best = new int[grid.Height, grid.Width]; // 가장 싼 g
        var cameFrom = new Cell[grid.Height, grid.Width];
        var closed = new bool[grid.Height, grid.Width];
        for (int y = 0; y < grid.Height; y++)
            for (int x = 0; x < grid.Width; x++)
                best[y, x] = int.MaxValue;

        best[start.Y, start.X] = 0;
        open.Enqueue(start, 0);
        expanded = 0;

        while (open.Count > 0)
        {
            Cell cell = open.Dequeue();
            if (closed[cell.Y, cell.X]) continue;    // 낡은 항목 건너뛰기
            closed[cell.Y, cell.X] = true;
            expanded++;
            if (cell == goal)
                return PathFinder.BuildPath(cameFrom, start, goal);

            for (int dir = 0; dir < 4; dir++)
            {
                Cell next = cell.Neighbor(dir);
                if (!grid.IsWalkable(next) || closed[next.Y, next.X]) continue;
                int g = best[cell.Y, cell.X] + grid.Cost(next);
                if (g >= best[next.Y, next.X]) continue; // 안 싸다
                best[next.Y, next.X] = g;
                cameFrom[next.Y, next.X] = cell;
                int h = Heuristic(next, goal);
                open.Enqueue(next, g + weight * h);
            }
        }
        return new List<Cell>();
    }

    static int Heuristic(Cell a, Cell b) => Math.Abs(a.X - b.X) + Math.Abs(a.Y - b.Y);
}
```

#### 흔한 함정 (`주의`)
- **`best` 무한대(`int.MaxValue`) 초기화 누락:** 배열 기본값 `0` 때문에 출발 칸 하나만 꺼내고 `찾음 False`로 끝난다.
- **낡은 항목 `closed` 건너뛰기 누락:** 답은 같아도 이미 닫은 칸을 중복 처리한다(다익스트라만 테스트하면 드러나지 않아 놓치기 쉬움).
- **`h` 과대평가 / 8방향에 맨해튼 사용:** `w = 2`거나 대각 이동에 맨해튼 거리를 쓰면 최적이 깨진다.
- **같은 `f`의 동점 순서:** 우선순위를 `(long)(g + h) * 100000 + h`처럼 `h`가 작은 쪽 우선으로 통일해야 구현 간 공정한 비교가 된다(동굴 A*에서 동점 규칙 적용 시 `54,933 → 24,066`칸으로 감소, 비용은 `998` 동일).

#### 정리 및 한 줄 요약
- **정리:** 가중치 지형엔 `PriorityQueue` 기반 다익스트라($w=0$)·A*($w=1$, $f = g + w \cdot h$). `best = int.MaxValue` 초기화와 `closed`로 낡은 항목 건너뛰기가 핵심이다.
- **한 줄 요약:** “가장 싼 칸부터 꺼내되($g$), 목표까지 남은 거리($h$)를 더해 덜 헤매고, 힙에 넣고 낡은 항목은 버린다.”

---

### 5.6 대규모 충돌 ①: 전수 검사와 균일 그리드 (`Mass Collision ①: Brute Force & Uniform Grid`)
- **난이도:** 중급 | **선수 개념:** 길찾기 ②: A*와 우선순위 큐, 공간 해시와 균일 그리드
- **핵심 주제:** 넓은 단계(Broad Phase)와 좁은 단계(Narrow Phase), 칸 크기 = 최대 지름(`MaxRadius * 2`), `Dictionary` 그리드 vs `List` 배열 그리드 vs 평탄 배열(계수 정렬), 평균·최대·할당·GC 측정

#### 핵심 원리 및 실측 결과
- **넓은 단계 + 좁은 단계:** 4,000마리 전수 검사는 $n(n-1)/2 = 7,998,000$번 검사해 평균 **17.533 ms**로 60fps 예산(16.67 ms)을 초과한다. 칸 크기를 **가장 큰 지름(`MaxRadius * 2 = 12`)** 이상으로 나누면 자기 칸과 이웃 8칸(`3×3`)만 봐도 겹침을 하나도 놓치지 않는다. 쌍 중복은 `j <= i` 건너뛰기로 막는다.
- **같은 칸, 세 가지 그릇 비교 (`4,000마리`, `2000×2000`, 반지름 `6`, 300프레임 Release, 워밍업 30, i5-12400F):**

| 방식 (`IBroadPhase`) | 평균 시간 | 최대 시간 | 프레임당 검사 | 할당 / 프레임 | Gen0 GC | 겹침 쌍 |
| --- | --- | --- | --- | --- | --- | --- |
| `BruteForce` (전수 검사) | `17.533 ms` | `26.866 ms` | `7,998,000`회 | `0.0 KB` | 0번 | 910쌍 |
| `DictionaryGrid` | `1.483 ms` | **`8.887 ms`** | `2,625`회 | **`472.3 KB`** | **18번** | 910쌍 |
| `ListGrid` (`List<int>[]`) | `0.244 ms` | `0.427 ms` | `2,625`회 | `3.0 KB` | 0번 | 910쌍 |
| **`FlatGrid` (평탄 배열·계수 정렬)** | `0.245 ms` | **`0.406 ms`** | `2,625`회 | **`0.0 KB`** | **0번** | 910쌍 |

- **마리 수($n$)에 따른 순위 역전:**
  - **1,000마리:** `ListGrid`(`0.066 ms`)가 `FlatGrid`(`0.090 ms`)보다 빠르다(`FlatGrid`는 마리 수와 무관하게 `27,889`칸짜리 `_start`를 매 프레임 `Array.Clear`·`Array.Copy`하기 때문).
  - **10,000마리:** `FlatGrid`(`0.861 ms`)가 `ListGrid`(`1.019 ms`)를 앞선다.

#### 코드 예제 (`ListGrid` & `FlatGrid` 핵심)
```csharp
// ListGrid: 배열과 List는 한 번만 만들고 매 프레임 Clear()만
public class ListGrid : IBroadPhase
{
    List<int>[] _cells = Array.Empty<List<int>>();
    int _cols;
    float _cellSize;
    public string Name => "List 배열 그리드";
    public long Checks { get; private set; }

    public int CountOverlaps(Arena arena)
    {
        Prepare(arena);
        foreach (List<int> list in _cells) list.Clear();
        for (int i = 0; i < arena.Count; i++)
        {
            var (cx, cy) = CellOf(arena.Positions[i]);
            _cells[cy * _cols + cx].Add(i);
        }
        Checks = 0;
        int pairs = 0;
        for (int i = 0; i < arena.Count; i++)
        {
            var (cx, cy) = CellOf(arena.Positions[i]);
            int x0 = Math.Max(cx - 1, 0), x1 = Math.Min(cx + 1, _cols - 1);
            int y0 = Math.Max(cy - 1, 0), y1 = Math.Min(cy + 1, _cols - 1);
            for (int y = y0; y <= y1; y++)
                for (int x = x0; x <= x1; x++)
                    foreach (int j in _cells[y * _cols + x])
                    {
                        if (j <= i) continue;
                        Checks++;
                        if (arena.Overlaps(i, j)) pairs++;
                    }
        }
        return pairs;
    }
    // CellOf, Prepare 생략
}

// FlatGrid: 계수 정렬(Counting Sort)로 칸 순서대로 한 줄에 배치 (할당 0)
public class FlatGrid : IBroadPhase
{
    int[] _cellOf = Array.Empty<int>(), _start = Array.Empty<int>(),
          _next = Array.Empty<int>(), _sorted = Array.Empty<int>();
    int _cols;
    float _cellSize;
    public string Name => "평탄 배열 그리드";
    public long Checks { get; private set; }

    public int CountOverlaps(Arena arena)
    {
        Prepare(arena);
        int n = arena.Count;
        Array.Clear(_start);
        for (int i = 0; i < n; i++)              // 1) 칸마다 센다
        {
            var (cx, cy) = CellOf(arena.Positions[i]);
            _cellOf[i] = cy * _cols + cx;
            _start[_cellOf[i] + 1]++;
        }
        for (int k = 1; k < _start.Length; k++)  // 2) 누적 합
            _start[k] += _start[k - 1];
        Array.Copy(_start, _next, _start.Length);
        for (int i = 0; i < n; i++)              // 3) 제자리에
            _sorted[_next[_cellOf[i]]++] = i;

        Checks = 0;
        int pairs = 0;
        for (int i = 0; i < n; i++)
        {
            int cx = _cellOf[i] % _cols, cy = _cellOf[i] / _cols;
            int x0 = Math.Max(cx - 1, 0), x1 = Math.Min(cx + 1, _cols - 1);
            int y0 = Math.Max(cy - 1, 0), y1 = Math.Min(cy + 1, _cols - 1);
            for (int y = y0; y <= y1; y++)
                for (int x = x0; x <= x1; x++)
                {
                    int k = y * _cols + x;
                    for (int s = _start[k]; s < _start[k + 1]; s++)
                    {
                        int j = _sorted[s];
                        if (j <= i) continue;
                        Checks++;
                        if (arena.Overlaps(i, j)) pairs++;
                    }
                }
        }
        return pairs;
    }
}
```

#### 흔한 함정 (`주의`)
- **칸 = 반지름으로 설정:** 4,000마리 첫 장면에서 947쌍 중 307쌍을 놓쳐 640쌍만 찾는다. 반드시 `MaxRadius * 2` 이상으로 잡는다.
- **`j == i`만 건너뜀:** `(a, b)`와 `(b, a)`를 두 번 검사해 `947쌍 → 1894쌍`이 된다. `if (j <= i) continue;` 필수.
- **Debug 빌드로 측정 / 평균만 보기:** Debug에서는 최적화가 꺼져 순위 자체가 뒤집힌다(`ListGrid` 0.944 ms vs `FlatGrid` 0.427 ms, Release에선 둘 다 ~0.24 ms). `DictionaryGrid`는 평균 1.483 ms여도 GC 18회로 최대 8.887 ms까지 튄다.

#### 정리 및 한 줄 요약
- **정리:** 칸 크기 ≥ 최대 지름 + `3×3` 이웃 + `j > i` 쌍 중복 제거. 매 프레임 도는 그릇은 필드로 재사용해야 GC 스파이크를 막는다.
- **한 줄 요약:** “칸은 가장 큰 지름으로 나누고, 이웃 3×3칸만 보고, 그릇은 매 프레임 새로 만들지 않는다.”

---

### 5.7 대규모 충돌 ②: 쿼드트리·스윕 앤 프루닝 비교 (`Mass Collision ②: Quadtree vs Sweep and Prune`)
- **난이도:** 중급 | **선수 개념:** 대규모 충돌 ①: 전수 검사와 균일 그리드, 쿼드트리와 옥트리
- **핵심 주제:** 보스 혼재 시 그리드 붕괴, 점 쿼드트리 + 넓힌 질의 범위(`Radii[i] + MaxRadius`), 정렬 스윕(Sweep and Prune)과 시간적 일관성(삽입 정렬), 3가지 장면 실측 비교

#### 핵심 원리 및 실측 비교
- **균일 그리드의 약점:** 반지름 3인 박쥐 99%에 반지름 60 보스 1%만 섞여도 칸 크기가 `120`(면적 400배)으로 커져, 평탄 배열 그리드 검사가 `4,099회(0.315 ms)`에서 **`371,799회(2.053 ms)`** 로 폭증한다.
- **쿼드트리 (`QuadNode`):** `Capacity = 8, MaxDepth = 8`로 몰린 곳만 4등분한다. 중심점만 담았으므로 질의 반경은 **`arena.Radii[i] + arena.MaxRadius`** 로 넓혀야 보스를 놓치지 않는다.
- **정렬 스윕 (`SweepAndPrune`):** 각 몬스터의 $x$ 구간 `[x - r, x + r]`을 왼쪽 끝(`_minX`) 기준 정렬한 뒤, `_minX[b] <= maxX`인 동안만 검사하고 넘어서면 즉시 중단(`prune`)한다. 크기가 구간 길이일 뿐이라 보스가 섞여도 강하다.
  - **시간적 일관성(Temporal Coherence) + 삽입 정렬:** 지난 프레임 순서를 유지한 채 삽입 정렬을 돌리면 5,000마리 고른 분포에서 원소 이동이 프레임당 평균 `3,409`회(`Array.Sort` $n\log_2 n \approx 61,439$회)에 그쳐 시간이 `0.901 ms → 0.452 ms`로 절반이 된다.
- **3가지 장면 실측 비교 (`5,000마리`, `2000×2000`, 300프레임 Release, i5-12400F):**

| 장면 (겹침 쌍) | 방식 | 평균 시간 | 최대 시간 | 검사 횟수 | 할당 / GC |
| --- | --- | --- | --- | --- | --- |
| **고른 분포** (1,423쌍) | **평탄 배열 그리드** | **`0.315 ms`** | `0.524 ms` | `4,099`회 | `0 KB` / 0 |
| | 쿼드트리 | `1.692 ms` | `4.162 ms` | `20,746`회 | `296.2 KB` / 9 |
| | 스윕(`Array.Sort`) | `0.901 ms` | `2.680 ms` | `150,473`회 | `0 KB` / 0 |
| | 스윕(삽입 정렬) | `0.452 ms` | `0.904 ms` | `150,473`회 | `0 KB` / 0 |
| **몰림** (80% 반지름 150, 37,837쌍) | **평탄 배열 그리드** | **`1.664 ms`** | `3.993 ms` | `124,675`회 | `0 KB` / 0 |
| | 쿼드트리 | `3.920 ms` | `6.263 ms` | `106,371`회 | `331.4 KB` / 11 |
| | 스윕(`Array.Sort`) | `2.462 ms` | `3.953 ms` | `711,324`회 | `0 KB` / 0 |
| | 스윕(삽입 정렬) | `2.258 ms` | `3.742 ms` | `711,324`회 | `0 KB` / 0 |
| **크기 섞임** (보스 1%, 1,092쌍) | 평탄 배열 그리드 | `2.053 ms` | `5.131 ms` | `371,799`회 | `0 KB` / 0 |
| | 쿼드트리 | `2.942 ms` | `5.299 ms` | `104,937`회 | `295.9 KB` / 10 |
| | 스윕(`Array.Sort`) | `0.493 ms` | `0.924 ms` | `89,467`회 | `0 KB` / 0 |
| | **스윕(삽입 정렬)** | **`0.302 ms`** | `0.628 ms` | `89,467`회 | `0 KB` / 0 |

  - **관찰:** 매 프레임 새로 짓는 쿼드트리는 크기 섞임에서 검사 횟수(`104,937`회)가 그리드(`371,799`회)보다 훨씬 적은데도 `new QuadNode`·`List` 할당(`~300 KB`, GC `9~11회`)과 트리 순회 비용 때문에 1등이 없었다.

#### 코드 예제 (`QuadNode` & `SweepAndPrune`)
```csharp
// QuadTree.cs
public class QuadNode
{
    const int Capacity = 8, MaxDepth = 8;
    readonly float _x, _y, _size;
    readonly int _depth;
    readonly List<int> _items = new();
    QuadNode[]? _children;

    public QuadNode(float x, float y, float size, int depth)
    { _x = x; _y = y; _size = size; _depth = depth; }

    public void Insert(int id, Vector2[] pos)
    {
        if (_children != null) { _children[ChildIndex(pos[id])].Insert(id, pos); return; }
        _items.Add(id);
        if (_items.Count <= Capacity || _depth == MaxDepth) return;

        float h = _size / 2; int d = _depth + 1;
        _children = new QuadNode[]
        {
            new(_x, _y, h, d),     new(_x + h, _y, h, d),
            new(_x, _y + h, h, d), new(_x + h, _y + h, h, d),
        };
        foreach (int item in _items) _children[ChildIndex(pos[item])].Insert(item, pos);
        _items.Clear();
    }

    int ChildIndex(Vector2 p)
    {
        float h = _size / 2;
        return (p.Y < _y + h ? 0 : 2) + (p.X < _x + h ? 0 : 1);
    }

    public void Query(float minX, float minY, float maxX, float maxY, List<int> result)
    {
        if (maxX < _x || minX > _x + _size || maxY < _y || minY > _y + _size) return;
        result.AddRange(_items);
        if (_children != null)
            foreach (QuadNode child in _children) child.Query(minX, minY, maxX, maxY, result);
    }
}

// SweepAndPrune.cs
public class SweepAndPrune : IBroadPhase
{
    readonly bool _keepOrder;
    int[] _order = Array.Empty<int>();
    float[] _minX = Array.Empty<float>();

    public SweepAndPrune(bool keepOrder) { _keepOrder = keepOrder; }
    public string Name => _keepOrder ? "스윕(삽입 정렬)" : "스윕(Array.Sort)";
    public long Checks { get; private set; }

    public int CountOverlaps(Arena arena)
    {
        int n = arena.Count;
        if (_order.Length != n)
        {
            _order = new int[n]; _minX = new float[n];
            for (int i = 0; i < n; i++) _order[i] = i;
        }
        for (int a = 0; a < n; a++)
        {
            if (!_keepOrder) _order[a] = a;
            int i = _order[a];
            _minX[a] = arena.Positions[i].X - arena.Radii[i];
        }
        if (_keepOrder) InsertionSort();
        else Array.Sort(_minX, _order);

        Checks = 0;
        int pairs = 0;
        for (int a = 0; a < n; a++)
        {
            int i = _order[a];
            float maxX = arena.Positions[i].X + arena.Radii[i];
            for (int b = a + 1; b < n && _minX[b] <= maxX; b++)
            {
                Checks++;
                if (arena.Overlaps(i, _order[b])) pairs++;
            }
        }
        return pairs;
    }

    void InsertionSort()
    {
        for (int a = 1; a < _minX.Length; a++)
        {
            float key = _minX[a]; int id = _order[a]; int b = a - 1;
            while (b >= 0 && _minX[b] > key)
            {
                _minX[b + 1] = _minX[b]; _order[b + 1] = _order[b]; b--;
            }
            _minX[b + 1] = key; _order[b + 1] = id;
        }
    }
}
```

#### 흔한 함정 (`주의`)
- **`MaxDepth` 없음:** 같은 좌표에 9마리가 겹치면 무한 분할로 `Stack overflow.`가 난다.
- **스윕에서 키(`_minX`)만 정렬:** `_order`를 함께 옮기지 않으면 `947쌍 → 341쌍`만 찾는 조용한 오답이 난다.
- **쿼드트리 범위에서 상대 최대 반지름 누락:** `Radii[i] * 2`만 쓰면 크기 섞임 첫 프레임에서 `1145쌍 중 254쌍`을 놓친다. `arena.Radii[i] + arena.MaxRadius` 필수.
- **매 프레임 `new QuadNode`:** 약 300 KB 할당·GC 9회로 최대 시간이 평균의 2.5배까지 튄다(노드 풀링 또는 정적 데이터에만 사용 권장).

#### 정리 및 한 줄 요약
- **정리:** 고른 분포·몰림엔 할당 없는 평탄 배열 그리드, 크기가 섞인 동적 환경엔 삽입 정렬 기반 스윕 앤 프루닝이 가장 빨랐다. 새 방법은 먼저 전수 검사와 겹침 쌍 수가 같은지 검증한 뒤 시간·할당·GC를 잰다.
- **한 줄 요약:** “모든 장면에서 이기는 공간 분할은 없다. 내 장면의 크기·분포·움직임을 보고 고른 뒤, 같은 답인지 확인하고 잰다.”
