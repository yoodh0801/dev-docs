# 02. 람다식과 클로저

> **학습 목표:** 이름 없는 익명 함수를 간결하게 표현하는 람다식(`=>`) 문법을 익히고, 외부 변수를 캡처하는 클로저(Closure)의 동작 원리와 주의점을 이해한다.

---

## 1. 람다식 (Lambda Expressions)

람다식은 메서드를 별도로 정의하지 않고 **식(Expression) 형태로 즉석에서 만드는 익명 함수**다. `=>` (람다 연산자)를 기준으로 왼쪽에는 입력 매개변수, 오른쪽에는 실행할 식이나 문장 블록이 온다.

```csharp
// 1. 식 람다 (Expression Lambda): 단일 식일 때 중괄호와 return 생략 가능
Func<int, int> square = x => x * x;

// 2. 문 람다 (Statement Lambda): 여러 줄의 로직이 필요할 때 중괄호 사용
Func<int, int, int> max = (a, b) =>
{
    if (a > b) return a;
    return b;
};

// 3. 매개변수가 없는 경우 빈 괄호 () 사용
Action sayHello = () => Console.WriteLine("Hello!");
```

### 컬렉션 메서드와의 조합
람다식은 `List<T>`의 탐색/정렬 메서드나 LINQ에서 핵심적으로 쓰인다.

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };

// 짝수만 필터링
List<int> evens = numbers.FindAll(n => n % 2 == 0);
```

---

## 2. 클로저 (Closure)와 변수 캡처

람다식이 선언된 **외부 범위(Scope)의 지역 변수를 내부에서 참조하여 사용하는 현상**을 클로저라고 한다. 컴파일러는 해당 지역 변수가 스택에서 사라지지 않도록 숨겨진 클래스(힙 메모리)로 끌어올려 수명을 연장시킨다.

```csharp
Func<int> CreateCounter()
{
    int count = 0; // 원래라면 CreateCounter 종료 시 사라져야 할 지역 변수

    // 람다식이 count 변수를 '캡처'함
    return () =>
    {
        count++;
        return count;
    };
}

var counter = CreateCounter();
Console.WriteLine(counter()); // 출력: 1
Console.WriteLine(counter()); // 출력: 2 (상태가 유지됨)
```

### ⚠️ 클로저 주의사항 (반복문 변수 캡처)
반복문 안에서 람다식을 생성할 때, 변수의 **값**이 아닌 **변수 자체(참조)** 가 캡처되므로 의도치 않은 결과가 나올 수 있다.

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
{
    // 해결책: 루프 내부에 로컬 복사본을 만들어 캡처해야 함
    int copy = i; 
    actions.Add(() => Console.WriteLine(copy)); 
    // 만약 i를 직접 넣으면 모두 최종값인 3만 출력됨!
}

foreach (var act in actions) act(); // 출력: 0, 1, 2
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 람다식(`=>`)은 `Action`이나 `Func` 대리자에 즉석에서 로직을 주입할 때 코드를 극적으로 간결하게 만들어 준다.
2. 클로저는 외부 변수의 참조를 캡처해 상태를 유지할 수 있게 해주지만, `for` 루프 내부에서는 반드시 **지역 복사본 변수**를 캡처해야 버그를 피할 수 있다.