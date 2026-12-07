# 04. 메서드와 매개변수

> **학습 목표:** 메서드의 정의와 오버로딩을 이해하고, C#의 특수 매개변수 한정자(`ref`, `out`, `in`, `params`)의 차이를 구분한다.

---

## 1. 메서드 정의와 오버로딩 (Overloading)

메서드는 특정 작업을 수행하는 코드 블록이다. **메서드 오버로딩**은 같은 이름의 메서드를 매개변수의 **개수**나 **타입**만 다르게 하여 여러 개 정의하는 기법이다. (반환형만 다른 것은 오버로딩 불가)

```csharp
class Calculator
{
    public int Add(int a, int b) => a + b;
    public double Add(double a, double b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
```

---

## 2. 참조 전달 매개변수 (`ref`, `out`, `in`)

기본적으로 C#은 인수를 **값에 의한 전달**(**Call by Value**)로 복사해서 넘긴다. 원본 변수를 직접 제어하거나 성능을 최적화하려면 아래 키워드를 사용한다.

| 키워드 | 목적 및 방향 | 호출 전 초기화 | 메서드 내부 동작 |
| :--- | :--- | :--- | :--- |
| **`ref`** | 원본 값을 읽고 **수정**하기 위함 (양방향) | **필수** | 값을 읽거나 수정할 수 있음 |
| **`out`** | 여러 개의 **결과값을 반환**받기 위함 (출력 전용) | 불필요 | 메서드 종료 전 **반드시 값을 할당**해야 함 |
| **`in`** | 큰 구조체를 복사 없이 **읽기 전용**으로 전달 (성능 최적화) | **필수** | 값을 읽을 수만 있고 **수정 불가** |

```csharp
// 1. ref 예시: 두 변수의 값을 교환
void Swap(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

// 2. out 예시: 몫과 나머지를 동시에 반환
void Divide(int dividend, int divisor, out int quotient, out int remainder)
{
    quotient = dividend / divisor;
    remainder = dividend % divisor;
}

// 호출부
int x = 10, y = 20;
Swap(ref x, ref y); // x: 20, y: 10

Divide(10, 3, out int q, out int r); // 호출과 동시에 변수 선언 가능 (C# 7.0+)
```

---

## 3. 가변 길이 매개변수 (`params`)

메서드에 전달할 인수의 개수가 유동적일 때 배열 형태로 묶어서 받을 수 있게 해주는 키워드다. 매개변수 목록의 **가장 마지막**에 한 번만 사용할 수 있다.

```csharp
int SumAll(params int[] numbers)
{
    int total = 0;
    foreach (int n in numbers)
        total += n;
    return total;
}

// 호출 시 배열을 직접 만들지 않고 나열 가능
Console.WriteLine(SumAll(1, 2, 3));          // 출력: 6
Console.WriteLine(SumAll(10, 20, 30, 40));   // 출력: 100
```

---

## 4. 선택적 매개변수와 명명된 인수

* **선택적 매개변수 (Optional Parameters):** 매개변수에 기본값을 지정해 호출 시 생략할 수 있게 한다.
* **명명된 인수 (Named Arguments):** 호출 시 `매개변수명: 값` 형태로 지정하여 순서와 무관하게 가독성을 높인다.

```csharp
void CreateUser(string name, int age = 20, string role = "User")
{
    Console.WriteLine($"{name} ({age}) - {role}");
}

CreateUser("김철수");                         // 김철수 (20) - User
CreateUser("이영희", role: "Admin");          // age는 기본값 사용, role만 지정
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `ref`는 이미 초기화된 변수의 값을 메서드 내부에서 변경할 때, `out`은 메서드로부터 다중 반환값을 받아올 때 사용한다.
2. `params`를 사용하면 개수 제한 없이 인수를 나열해 전달할 수 있다.
3. 기본값 매개변수와 명명된 인수를 조합하면 불필요한 메서드 오버로딩을 줄일 수 있다.