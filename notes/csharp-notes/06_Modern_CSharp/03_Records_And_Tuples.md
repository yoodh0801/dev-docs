# 03. 레코드와 튜플 (`record` & `Tuple`)

> **학습 목표:** 불변 데이터 모델을 손쉽게 정의하는 `record`의 특성과, 가볍게 다중 값을 묶어 전달하는 값 튜플(ValueTuple) 및 분해(Deconstruction)를 익힌다.

---

## 1. 레코드 (`record`, C# 9.0+)

`record`는 **데이터를 담는 불변(Immutable) 객체**를 만들기 위해 설계된 참조 형식(또는 `record struct` 값 형식)이다. DTO(Data Transfer Object)나 API 응답 모델에 최적화되어 있다.

### 일반 `class`와 `record`의 핵심 차이
1. **값 기반 동등성 (Value-based Equality):** 일반 클래스는 메모리 주소가 같아야 `true`이지만, `record`는 **내부의 모든 프로퍼티 값이 같으면 같은 객체(`==`가 `true`)** 로 취급한다.
2. **비파괴적 변경 (`with` 식):** 기존 객체는 그대로 두고, 일부 속성만 바꾼 **새로운 복사본**을 한 줄로 생성할 수 있다.
3. **자동 `ToString()`:** 객체의 모든 프로퍼티 이름과 값을 보기 좋게 출력해 준다.

```csharp
// 위치 레코드(Positional Record) 선언: 한 줄로 생성자, init 프로퍼티, Deconstruct 자동 생성!
public record Product(string Name, int Price);

var p1 = new Product("키보드", 120000);
var p2 = new Product("키보드", 120000);

Console.WriteLine(p1 == p2); // true (값이 같으므로 동일 취급)
Console.WriteLine(p1);       // Product { Name = 키보드, Price = 120000 }

// with 식을 사용한 불변 객체 복사 및 일부 수정
var discounted = p1 with { Price = 99000 };
```

---

## 2. 값 튜플 (ValueTuple)과 분해 (Deconstruction)

별도의 클래스나 구조체를 정의하기 애매할 때, **여러 개의 값을 임시로 묶어서 반환하거나 전달**할 때 사용하는 값 형식이다.

```csharp
// 메서드에서 두 개의 값을 이름 붙여 튜플로 반환
(int Min, int Max) GetMinMax(int[] numbers)
{
    return (numbers.Min(), numbers.Max());
}

var result = GetMinMax(new[] { 10, 4, 25, 8 });
Console.WriteLine($"최소: {result.Min}, 최대: {result.Max}");

// 튜플 분해 (Deconstruction): 반환값을 개별 변수로 즉시 풀어서 받기
var (minVal, maxVal) = GetMinMax(new[] { 10, 4, 25, 8 });

// 두 변수의 값을 임시 변수 없이 한 줄로 교환 (Tuple Swap)
(minVal, maxVal) = (maxVal, minVal);
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 상태가 변하지 않아야 하는 데이터 전송 객체(DTO)나 설정 모델은 일반 `class` 대신 **`record`** 와 **`with` 식**을 사용해 불변성을 유지한다.
2. 메서드 내부에서만 잠깐 쓰이는 다중 반환값은 `out` 매개변수보다 가독성이 좋은 **값 튜플(`(T1, T2)`)** 을 사용한다.