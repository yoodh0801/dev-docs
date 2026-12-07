# 01. 배열과 문자열

> **학습 목표:** 다차원 및 가변 배열의 차이를 이해하고, `string`의 불변성(Immutability) 원리와 `StringBuilder`의 필요성을 파악한다.

---

## 1. 배열 (Arrays)

배열은 **고정된 크기**를 가지며, 동일한 타입의 데이터를 연속된 메모리에 저장하는 참조 형식이다.

```csharp
// 1차원 배열
int[] scores = { 90, 85, 100 };

// 2차원 배열 (직사각형 배열, Rectangular Array): 모든 행의 길이가 같음
int[,] matrix = new int[2, 3]
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};
Console.WriteLine(matrix[1, 2]); // 출력: 6

// 가변 배열 (Jagged Array): 배열의 배열, 각 행마다 길이가 다를 수 있음
int[][] jagged = new int[2][];
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 3, 4, 5, 6 };
```

---

## 2. 문자열(`string`)의 불변성 (Immutability)

C#의 `string`은 참조 형식이지만 한 번 생성되면 **내부 값을 절대 수정할 수 없는 불변(Immutable) 객체**다.

```csharp
string text = "Hello";
text += " World"; // 기존 "Hello"가 수정되는 것이 아니라, 힙 메모리에 "Hello World"가 새로 생성됨!
```

* **장점:** 스레드에 안전(Thread-safe)하고, 문자열 인터닝(Interning)을 통해 메모리를 절약할 수 있다.
* **단점:** 반복문 안에서 `+` 연산자로 문자열을 수천 번 이어 붙이면 매번 새로운 문자열 객체가 힙에 생성되어 심각한 메모리 낭비와 GC 부하를 일으킨다.

---

## 3. `StringBuilder`

문자열을 빈번하게 수정하거나 조립해야 할 때는 가변 버퍼를 사용하는 `System.Text.StringBuilder`를 사용해야 한다.

```csharp
using System.Text;

var sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    sb.Append(i).Append(", "); // 기존 버퍼 공간을 재사용하므로 새 객체 생성 없음
}

string finalResult = sb.ToString(); // 마지막에 한 번만 string으로 변환
```

### 주요 문자열 유틸리티 메서드
* `string.IsNullOrWhiteSpace(str)`: `null`, 빈 문자열(`""`), 공백(`"   "`) 여부를 한 번에 검사.
* `str.Split(',')`: 구분자를 기준으로 문자열 배열로 분할.
* `string.Join("-", array)`: 배열 요소들을 구분자로 연결해 하나의 문자열로 결합.

---

## 💡 핵심 요약 (Key Takeaways)

1. 크기가 고정된 데이터는 배열을 쓰되, 행마다 길이가 다를 때는 **가변 배열(`[][]`)** 이 2차원 배열(`[,]`)보다 메모리 효율과 접근 속도가 좋다.
2. 문자열 결합이 3~4회 이하라면 `+`나 문자열 보간(`$"{a}{b}"`)을 쓰고, **반복문 내에서 문자열을 누적할 때는 반드시 `StringBuilder`** 를 사용한다.