# 03. 스레드와 태스크 (`Thread` & `Task`)

> **학습 목표:** 물리적 스레드(`Thread`)와 논리적 작업 단위인 `Task`의 차이를 이해하고, 작업 취소 토큰(`CancellationToken`)의 사용법을 익힌다.

---

## 1. `Thread` vs `Task`

* **`Thread` (스레드):** OS가 직접 스케줄링하는 무거운 실행 단위다. 생성 및 컨텍스트 스위칭 비용이 크고, 작업 결과를 반환받거나 예외를 처리하기 까다롭다.
* **`Task` (태스크):** .NET의 **스레드 풀(ThreadPool)** 을 재사용하여 작업을 효율적으로 분배하는 추상화된 작업 단위다. 현대 C# 비동기 및 병렬 프로그래밍의 표준이다.

```csharp
// Task 실행 및 결과 반환받기 (Task<TResult>)
Task<int> calcTask = Task.Run(() =>
{
    Thread.Sleep(500); // 무거운 연산 시뮬레이션
    return 100 + 200;
});

Console.WriteLine("다른 작업 수행 중...");
int result = calcTask.Result; // 작업이 끝날 때까지 대기 후 결과 획득 (비동기에서는 await 사용 권장)
Console.WriteLine($"계산 결과: {result}");
```

---

## 2. 여러 태스크 동시 대기 (`Task.WhenAll`, `Task.WhenAny`)

* **`Task.WhenAll`:** 전달된 모든 `Task`가 완료될 때까지 기다린다. (독립적인 API 여러 개를 동시에 호출할 때 유용)
* **`Task.WhenAny`:** 전달된 `Task` 중 가장 먼저 끝나는 작업 하나가 완료되면 즉시 반환한다.

```csharp
Task t1 = Task.Delay(1000);
Task t2 = Task.Delay(1500);

// 총 2.5초가 아니라 가장 긴 1.5초 만에 두 작업 모두 완료됨
await Task.WhenAll(t1, t2);
```

---

## 3. 작업 취소 (`CancellationToken`)

오래 걸리는 비동기 작업을 중간에 안전하게 취소하기 위해 `CancellationTokenSource`와 `CancellationToken`을 사용한다.

```csharp
using var cts = new CancellationTokenSource();

// 2초 후 자동으로 취소 신호를 보내도록 설정
cts.CancelAfter(TimeSpan.FromSeconds(2));

try
{
    await DoWorkAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("작업이 사용자 또는 타임아웃에 의해 취소되었습니다.");
}

async Task DoWorkAsync(CancellationToken token)
{
    for (int i = 1; i <= 5; i++)
    {
        token.ThrowIfCancellationRequested(); // 취소 요청이 들어왔으면 예외를 던져 즉시 중단
        Console.WriteLine($"진행 중... {i}/5");
        await Task.Delay(800, token);
    }
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 직접 `new Thread()`를 생성하는 대신 스레드 풀을 효율적으로 활용하는 **`Task`** 를 사용한다.
2. 외부에서 작업을 중단시킬 수 있도록 비동기 메서드를 설계할 때는 매개변수로 **`CancellationToken`** 을 받는 것이 모범 사례다.