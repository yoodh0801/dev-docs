# 04. LINQ 심화

> **학습 목표:** 데이터 그룹화(`GroupBy`), 결합(`Join`) 연산자를 익히고, LINQ의 핵심 메커니즘인 **지연 실행(Deferred Execution)** 의 원리를 이해한다.

---

## 1. 그룹화 (`GroupBy`)와 결합 (`Join`)

### `GroupBy` (특정 기준별 묶기)
```csharp
var words = new[] { "apple", "banana", "apricot", "blueberry", "cherry" };

// 첫 글자(Key)를 기준으로 그룹화
var grouped = words.GroupBy(w => w[0]);

foreach (var group in grouped)
{
    Console.WriteLine($"[{group.Key}]: {string.Join(", ", group)}");
}
// [a]: apple, apricot
// [b]: banana, blueberry
// [c]: cherry
```

### `SelectMany` (중첩 컬렉션 평탄화)
리스트 안에 리스트가 들어있는 구조를 단일 시퀀스로 펴줄 때 사용한다.

```csharp
var departments = new[]
{
    new { Name = "개발팀", Members = new[] { "김개발", "이코딩" } },
    new { Name = "기획팀", Members = new[] { "박기획" } }
};

// 모든 팀원을 하나의 1차원 목록으로 추출
var allMembers = departments.SelectMany(d => d.Members); // ["김개발", "이코딩", "박기획"]
```

---

## 2. 지연 실행 (Deferred Execution) vs 즉시 실행

LINQ의 가장 중요한 특징은 **`Where`, `Select` 같은 쿼리 연산자를 호출하는 시점에는 실제 연산이 수행되지 않는다**는 점이다.

* **지연 실행 연산자 (`Where`, `Select`, `OrderBy` 등):** 쿼리 정의(설계도)만 저장해 두었다가, 실제 데이터를 소비하는 시점(`foreach` 순회, `.ToList()`, `.Count()`, `.First()` 등)에 실행된다.
* **즉시 실행 연산자 (`ToList()`, `ToArray()`, `ToDictionary()`, `Count()`, `Sum()`):** 호출 즉시 모든 데이터를 순회하여 결과를 메모리에 확정한다.

```csharp
var numbers = new List<int> { 1, 2, 3 };

// 1. 이 시점에는 필터링이 실행되지 않음!
var query = numbers.Where(n => n > 1);

// 2. 원본 리스트에 데이터 추가
numbers.Add(4);

// 3. foreach로 순회하는 '지금' 쿼리가 실행되므로 4도 결과에 포함됨!
foreach (int n in query)
{
    Console.Write($"{n} "); // 출력: 2 3 4
}
```

### ⚠️ 주의사항 (다중 열거 문제)
지연 실행 쿼리(`IEnumerable<T>`)를 `foreach`로 두 번 순회하면 LINQ 연산 전체가 두 번 실행된다. 결과를 재사용해야 한다면 반드시 **`.ToList()`** 로 한 번 물질화(Materialize)해서 저장해 두어야 한다.

---

## 💡 핵심 요약 (Key Takeaways)

1. 계층형 데이터를 묶을 때는 **`GroupBy`**, 중첩된 리스트를 하나로 펼칠 때는 **`SelectMany`** 를 사용한다.
2. LINQ 쿼리는 실제 값을 요구할 때까지 실행을 미루는 **지연 실행** 방식을 따르므로, 반복 참조가 필요할 때는 `.ToList()`로 결과를 캐싱한다.