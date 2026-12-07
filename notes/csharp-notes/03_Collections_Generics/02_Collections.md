# 02. 컬렉션 (Collections)

> **학습 목표:** `System.Collections.Generic` 네임스페이스의 핵심 자료구조(`List`, `Dictionary`, `Queue`, `Stack`, `HashSet`)의 특성과 시간 복잡도를 이해하고 적재적소에 선택한다.

---

## 1. 주요 제네릭 컬렉션 비교

과거 `ArrayList`나 `Hashtable` 같은 비제네릭 컬렉션은 모든 요소를 `object`로 저장해 박싱/언박싱 부하가 있었으나, 현대 C#에서는 반드시 **`System.Collections.Generic`** 의 컬렉션을 사용한다.

| 컬렉션 | 내부 구조 | 주요 특징 및 용도 | 조회 속도 |
| :--- | :--- | :--- | :--- |
| **`List<T>`** | 동적 배열 | 크기가 자동 조절되는 배열. 인덱스 접근이 빠름 | 인덱스 $O(1)$ / 검색 $O(n)$ |
| **`Dictionary<TKey, TValue>`** | 해시 테이블 | `Key`-`Value` 쌍 저장. Key는 중복 불가 | Key 검색 $O(1)$ |
| **`HashSet<T>`** | 해시 집합 | **중복을 허용하지 않는** 고유 요소 집합 | 검색/삽입 $O(1)$ |
| **`Queue<T>`** | 원형 배열 | **FIFO** (선입선출) 대기열 처리 | 삽입/삭제 $O(1)$ |
| **`Stack<T>`** | 동적 배열 | **LIFO** (후입선출) 되돌리기(Undo), 재귀 추적 | 삽입/삭제 $O(1)$ |

---

## 2. 컬렉션별 핵심 사용법

### `List<T>` (동적 리스트)
```csharp
var names = new List<string> { "Alice", "Bob" };
names.Add("Charlie");
names.Remove("Bob");
bool exists = names.Contains("Alice"); // true
```

### `Dictionary<TKey, TValue>` (키-값 사전)
존재하지 않는 키에 인덱서(`dict["key"]`)로 접근하면 `KeyNotFoundException`이 발생하므로 **`TryGetValue`** 를 사용하는 것이 안전하다.

```csharp
var scores = new Dictionary<string, int>
{
    ["Kim"] = 95,
    ["Lee"] = 88
};

// 안전한 조회 패턴
if (scores.TryGetValue("Kim", out int kimScore))
{
    Console.WriteLine($"점수: {kimScore}");
}
```

### `HashSet<T>` (중복 제거 및 집합 연산)
```csharp
var setA = new HashSet<int> { 1, 2, 3, 3 }; // 중복된 3은 자동 무시됨 -> { 1, 2, 3 }
var setB = new HashSet<int> { 3, 4, 5 };

setA.IntersectWith(setB); // 교집합: { 3 }
```

### `Queue<T>` & `Stack<T>`
```csharp
// Queue (선입선출)
var queue = new Queue<string>();
queue.Enqueue("작업1");
queue.Enqueue("작업2");
string first = queue.Dequeue(); // "작업1" 꺼냄

// Stack (후입선출)
var stack = new Stack<string>();
stack.Push("페이지1");
stack.Push("페이지2");
string top = stack.Pop(); // "페이지2" 꺼냄
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 순서가 중요하고 인덱스로 순회할 때는 **`List<T>`**, 고유한 ID로 데이터를 빠르게 찾아야 할 때는 **`Dictionary<TKey, TValue>`** 를 선택한다.
2. 데이터 중복을 제거하거나 존재 여부(`Contains`)만 빠르게 확인하고 싶다면 `List<T>` 대신 **`HashSet<T>`** 를 쓰는 것이 훨씬 빠르다. 