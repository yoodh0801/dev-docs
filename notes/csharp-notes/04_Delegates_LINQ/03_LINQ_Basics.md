# 03. LINQ 기초

> **학습 목표:** C#의 강력한 데이터 질의 기능인 LINQ(Language Integrated Query)의 기본 연산자(`Where`, `Select`, `OrderBy`)를 사용해 데이터를 선언적으로 처리한다.

---

## 1. LINQ란 무엇인가?

**LINQ(Language Integrated Query)** 는 배열, 컬렉션(`List`, `Dictionary`), XML, 데이터베이스 등 다양한 데이터 소스를 **일관된 문법으로 필터링, 변환, 정렬**할 수 있게 해주는 기능이다. (`using System.Linq;` 필요)

### 메서드 구문 (Method Syntax) vs 쿼리 구문 (Query Syntax)
실무에서는 체이닝(Chaining)이 직관적이고 모든 연산자를 지원하는 **메서드 구문**을 압도적으로 많이 사용한다.

```csharp
int[] numbers = { 5, 1, 8, 3, 10, 2 };

// 1. 메서드 구문 (권장)
var result1 = numbers
    .Where(n => n > 3)
    .OrderBy(n => n)
    .Select(n => n * 10);

// 2. 쿼리 구문 (SQL과 유사한 형태)
var result2 = from n in numbers
              where n > 3
              orderby n
              select n * 10;
```

---

## 2. 필수 기본 연산자

| 연산자 | SQL 비유 | 역할 및 설명 |
| :--- | :--- | :--- |
| **`Where`** | `WHERE` | 조건식(`bool`)을 만족하는 요소만 필터링 |
| **`Select`** | `SELECT` | 각 요소를 새로운 형태나 타입으로 변환(투영, Projection) |
| **`OrderBy` / `OrderByDescending`** | `ORDER BY` | 지정된 키를 기준으로 오름차순 / 내림차순 정렬 |
| **`First` / `FirstOrDefault`** | `TOP 1` | 조건에 맞는 첫 번째 요소 반환 (없을 때 `First`는 예외, `FirstOrDefault`는 기본값/`null` 반환) |
| **`Any` / `All`** | `EXISTS` | 조건을 만족하는 요소가 하나라도 있는지(`Any`) / 모두 만족하는지(`All`) 검사 |
| **`Count` / `Sum` / `Average`** | 집계 함수 | 개수, 합계, 평균 계산 |

---

## 3. 실전 체이닝 예제

```csharp
record Student(string Name, string Major, int Score);

var students = new List<Student>
{
    new("김철수", "컴퓨터공학", 88),
    new("이영희", "디자인", 95),
    new("박민수", "컴퓨터공학", 72),
    new("최지우", "컴퓨터공학", 91)
};

// 컴퓨터공학 전공자 중 80점 이상인 학생의 이름을 점수 내림차순으로 추출
var topCsStudents = students
    .Where(s => s.Major == "컴퓨터공학" && s.Score >= 80)
    .OrderByDescending(s => s.Score)
    .Select(s => $"{s.Name} ({s.Score}점)")
    .ToList(); // 리스트로 즉시 변환

// 출력: 최지우 (91점), 김철수 (88점)
```

---

## 💡 핵심 요약 (Key Takeaways)

1. LINQ를 사용하면 "어떻게(How) 반복문을 돌릴지"가 아니라 **"무엇을(What) 원하는지"** 선언적으로 작성할 수 있어 가독성이 크게 향상된다.
2. 데이터가 비어 있을 가능성을 대비해 단일 요소를 꺼낼 때는 `First()`보다 안전한 **`FirstOrDefault()`** 를 사용하는 것이 좋다.