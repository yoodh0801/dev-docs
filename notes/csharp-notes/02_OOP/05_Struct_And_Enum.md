# 05. 구조체와 열거형

> **학습 목표:** 값 형식 객체인 구조체(`struct`)의 특징을 클래스와 비교하여 이해하고, 상수 집합을 다루는 열거형(`enum`)을 활용한다.

---

## 1. 구조체 (`struct`)

클래스와 마찬가지로 필드, 프로퍼티, 메서드를 가질 수 있는 사용자 정의 자료형이지만, 가장 큰 차이점은 **값 형식(Value Type)** 이라는 점이다.

```csharp
struct Point
{
    public int X { get; set; }
    public int Y { get; set; }

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    public double DistanceFromOrigin() => Math.Sqrt(X * X + Y * Y);
}

Point p1 = new Point(3, 4);
Point p2 = p1; // 스택에서 값 전체가 복사됨 (독립적)
p2.X = 10;
Console.WriteLine(p1.X); // 출력: 3 (p1은 영향받지 않음)
```

### 클래스(`class`) vs 구조체(`struct`) 선택 기준
* **구조체를 사용하는 경우:** 좌표(`Vector3`), 색상(`Color`), 날짜(`DateTime`)처럼 **데이터 크기가 작고(보통 16바이트 이하), 수명이 짧으며, 복사되어 전달되는 것이 자연스러운 불변 데이터**일 때.
* **클래스를 사용하는 경우:** 데이터가 크거나, 상속이 필요하거나, 여러 곳에서 하나의 객체 상태를 공유해야 할 때.

---

## 2. 열거형 (`enum`)

서로 연관된 정수형 상수들에 의미 있는 이름을 붙여 코드의 가독성과 안전성을 높이는 값 형식이다.

```csharp
enum OrderStatus
{
    Pending,        // 기본값: 0
    Processing,     // 1
    Shipped = 10,   // 특정 값 지정 가능
    Delivered       // 11 (이전 값에서 +1 자동 증가)
}

OrderStatus currentStatus = OrderStatus.Shipped;

// switch 문과 궁합이 매우 좋음
switch (currentStatus)
{
    case OrderStatus.Pending:
        Console.WriteLine("주문 대기 중");
        break;
    case OrderStatus.Shipped:
        Console.WriteLine("배송이 시작되었습니다.");
        break;
}

// 정수 <-> enum 변환
int statusCode = (int)currentStatus; // 10
OrderStatus parsed = (OrderStatus)11; // OrderStatus.Delivered
```

### `[Flags]` 애트리뷰트 (비트 플래그 열거형)
여러 상태를 동시에 조합해야 할 때 2의 거듭제곱 값과 `[Flags]`를 사용한다.

```csharp
[Flags]
enum FileAccess
{
    None = 0,
    Read = 1 << 0,      // 1
    Write = 1 << 1,     // 2
    Execute = 1 << 2    // 4
}

FileAccess myPermission = FileAccess.Read | FileAccess.Write; // 읽기와 쓰기 동시 부여
bool canRead = myPermission.HasFlag(FileAccess.Read);         // true
```

---

## 💡 핵심 요약 (Key Takeaways)

1. **`struct`** 는 값 형식이므로 힙 할당과 가비지 컬렉션(GC) 부담을 줄일 수 있지만, 크기가 큰 구조체를 자주 복사하면 오히려 성능이 저하된다. (불변 `readonly struct` 권장)
2. **`enum`** 을 사용하면 매직 넘버(의미 없는 숫자 `0`, `1`, `2`)를 제거해 코드의 의도를 명확히 드러낼 수 있다.