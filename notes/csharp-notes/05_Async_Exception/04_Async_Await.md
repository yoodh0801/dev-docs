# 04. 비동기 프로그래밍 (`async` / `await`)

> **학습 목표:** 스레드를 차단하지 않는 논블로킹(Non-blocking) 비동기 코드의 동작 원리를 이해하고, `async`와 `await`를 올바르게 작성한다.

---

## 1. 비동기 프로그래밍이 필요한 이유

파일 읽기, DB 쿼리, HTTP API 호출 같은 **I/O 바운드(I/O-bound)** 작업은 CPU 연산이 아니라 외부 응답을 기다리는 시간이 대부분이다. 
* **동기(Synchronous):** 응답이 올 때까지 현재 스레드가 아무것도 못 하고 멈춰 대기한다(Blocking). UI가 멈추거나 웹 서버가 다른 요청을 처리하지 못하게 된다.
* **비동기(Asynchronous):** I/O 작업을 요청한 뒤 `await`를 만나면 **현재 스레드를 반납하여 다른 일을 처리**하게 하고, 작업이 완료되면 이어서 나머지 코드를 실행한다.

---

## 2. `async`와 `await` 작성 규칙

```csharp
public class WeatherService
{
    private readonly HttpClient _httpClient = new();

    // 1. 비동기 메서드 이름은 관례적으로 'Async' 접미사를 붙인다.
    // 2. 반환형은 Task (반환값 없음) 또는 Task<T> (T 반환)를 사용한다.
    public async Task<string> GetWeatherDataAsync(string url)
    {
        Console.WriteLine("1. 데이터 요청 시작");

        // 3. await: 작업이 완료될 때까지 제어권을 호출자에게 양보 (스레드 차단 안 함)
        string html = await _httpClient.GetStringAsync(url);

        Console.WriteLine("2. 데이터 수신 완료");
        return html.Substring(0, 50);
    }
}
```

---

## 3. 반드시 지켜야 할 비동기 베스트 프랙티스

### ① `async void`는 절대 피한다 (이벤트 핸들러 제외)
`async void` 메서드는 호출자가 완료 시점을 알 수 없으며, 내부에서 발생한 예외를 `try-catch`로 잡을 수 없어 프로세스가 강제 종료된다. 반환값이 없더라도 반드시 **`async Task`** 를 사용한다.

### ② `.Result`나 `.Wait()`로 동기 대기하지 않는다 (데드락 위험)
비동기 코드를 동기 방식으로 강제 차단(`.Result`)하면 UI 스레드나 특정 동기화 컨텍스트 환경에서 **교착 상태(Deadlock)** 에 빠질 수 있다. 비동기는 끝까지 `await`로 전파(Async all the way)해야 한다.

```csharp
// ❌ 나쁜 예 (데드락 유발 가능)
var data = GetWeatherDataAsync(url).Result;

// ✅ 좋은 예
var data = await GetWeatherDataAsync(url);
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `async`는 메서드 내부에서 `await`를 쓸 수 있게 해주는 키워드이며, 실제 비동기 대기와 스레드 양보는 **`await`** 지점에서 일어난다.
2. 비동기 메서드의 반환형은 항상 **`Task`** 또는 **`Task<T>`** 로 작성하고, `.Result` 대신 **`await`** 를 사용한다.