# 01. 예외 처리 (Exception Handling)

> **학습 목표:** 런타임 오류를 안전하게 처리하는 `try-catch-finally` 구조를 익히고, 예외 필터링과 올바른 예외 재발생(`throw`) 방법을 이해한다.

---

## 1. `try - catch - finally` 기본 구조

프로그램 실행 중 발생하는 예기치 않은 오류(예외)로 인해 애플리케이션이 비정상 종료되는 것을 막기 위해 사용한다.

```csharp
try
{
    // 예외가 발생할 가능성이 있는 코드
    int[] arr = { 1, 2, 3 };
    Console.WriteLine(arr[5]); 
}
catch (IndexOutOfRangeException ex)
{
    // 구체적인 예외 타입을 먼저 잡는다
    Console.WriteLine($"인덱스 범위 초과: {ex.Message}");
}
catch (Exception ex)
{
    // 모든 예외의 최상위 클래스 (가장 마지막에 배치)
    Console.WriteLine($"알 수 없는 오류 발생: {ex.Message}");
}
finally
{
    // 예외 발생 여부와 관계없이 '항상' 실행되는 정리 블록 (리소스 해제 등)
    Console.WriteLine("작업 마무리");
}
```

---

## 2. 예외 필터 (`when`)와 예외 재발생 (`throw`)

### 예외 필터 (`when` 키워드)
특정 조건이 참일 때만 `catch` 블록으로 진입하도록 필터링할 수 있다.

```csharp
try
{
    // 네트워크 요청 코드...
}
catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.NotFound)
{
    Console.WriteLine("요청한 페이지를 찾을 수 없습니다 (404).");
}
```

### 올바른 예외 다시 던지기 (`throw;` vs `throw ex;`)
예외를 잡아서 로그만 남기고 상위 호출자로 다시 전달할 때는 반드시 **`throw;`** 를 단독으로 써야 원래 예외가 발생한 위치(Stack Trace)가 보존된다.

```csharp
catch (Exception ex)
{
    LogError(ex);
    throw;    // ✅ 올바름: 원본 스택 트레이스 유지
    // throw ex; // ❌ 나쁨: 스택 트레이스가 현재 줄로 초기화되어 디버깅이 어려워짐
}
```

---

## 3. 사용자 정의 예외 (Custom Exception)

비즈니스 로직상 명확한 의미 전달이 필요할 때 `Exception` 클래스를 상속받아 직접 정의한다.

```csharp
public class InsufficientBalanceException : Exception
{
    public decimal CurrentBalance { get; }

    public InsufficientBalanceException(string message, decimal balance) 
        : base(message)
    {
        CurrentBalance = balance;
    }
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `catch` 블록은 **구체적인 예외 클래스부터 최상위 `Exception` 순서**로 작성해야 한다.
2. 예외 처리 비용은 크므로, `int.TryParse()`나 `null` 체크처럼 일반 로직으로 방어할 수 있는 상황에는 예외 처리를 남용하지 않는다.
3. 예외를 다시 던질 때는 반드시 **`throw;`** 를 사용해 스택 트레이스를 보존한다.