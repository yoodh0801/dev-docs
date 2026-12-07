# 02. 패턴 매칭 (Pattern Matching)

> **학습 목표:** 객체의 타입, 속성, 상태, 구조를 간결하게 검사하고 분해하는 모던 C#의 패턴 매칭 문법을 익힌다.

---

## 1. 선언 및 형식 패턴 (`is`)

객체가 특정 타입인지 검사함과 동시에 해당 타입의 변수로 즉시 추출한다.

```csharp
object data = "Hello C#";

if (data is string text && text.Length > 5)
{
    Console.WriteLine($"긴 문자열: {text.ToUpper()}");
}
```

---

## 2. 관계 및 논리 패턴 (`>`, `<`, `and`, `or`, `not`)

수치 범위나 논리 조건을 `switch` 식 내부에서 직관적으로 표현할 때 매우 강력하다.

```csharp
string GetGrade(int score) => score switch
{
    >= 90 and <= 100 => "A",
    >= 80 and < 90   => "B",
    >= 70 and < 80   => "C",
    >= 0 and < 70    => "F",
    _                => throw new ArgumentOutOfRangeException(nameof(score))
};
```

---

## 3. 속성 패턴 (Property Pattern)

객체의 특정 프로퍼티 값들을 직접 매칭하여 분기한다. 중첩된 객체 속성도 간결하게 검사할 수 있다.

```csharp
record User(string Role, int LoginCount, bool IsVerified);

string GetAccessLevel(User user) => user switch
{
    { Role: "Admin" } => "전체 관리자 권한",
    { Role: "Member", IsVerified: true, LoginCount: >= 10 } => "우수 회원 권한",
    { Role: "Member", IsVerified: false } => "이메일 인증이 필요합니다",
    _ => "일반 게스트 권한"
};
```

---

## 4. 목록 패턴 (List Pattern, C# 11+)

배열이나 리스트의 요소 구조, 길이, 특정 위치의 값을 패턴으로 매칭한다.

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

string DescribeArray(int[] arr) => arr switch
{
    [] => "빈 배열",
    [var single] => $"요소 1개: {single}",
    [1, 2, .. var rest] => $"1, 2로 시작하며 뒤에 {rest.Length}개 요소가 더 있음",
    [.., 5] => "5로 끝나는 배열",
    _ => "기타 배열"
};

Console.WriteLine(DescribeArray(numbers)); // 출력: 1, 2로 시작하며 뒤에 3개 요소가 더 있음
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 복잡한 `if - else if` 조건문은 **`switch` 식 + 속성/관계 패턴**으로 리팩토링하면 버그가 줄어들고 의도가 한눈에 들어온다.
2. 컴파일러가 `switch` 식에서 누락된 케이스가 있는지 검사해 주므로 예외 상황을 놓치지 않게 도와준다.