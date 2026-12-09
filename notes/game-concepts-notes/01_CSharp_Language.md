[← 라이브러리 홈](./README.md) | [다음: 02. 엔진 만들기 →](./02_Building_Engines.md)

---

# 01. C# 언어 (`C# Language`) — 45개 개념

> **분야 설명:** 게임 코드를 쓰는 언어 — 문법, 함수, 메모리 모델, 객체지향 설계

---

## 1. C# 문법 (`C# Syntax`)

### 1.1 데이터 형식 (`Data Types`)

#### 1. 변수와 데이터 형식 (`Variables & Data Types`) · *입문*
- **문제 / 동기:** 캐릭터 하나에도 정수(`HP`), 소수점이 있는 수(`이동 속도`), 글자(`이름`), 참·거짓(`생존 여부`)이 섞여 있다. 컴퓨터 메모리는 0과 1을 담는 바이트(1바이트 = 8비트, 256가지 값) 칸의 줄이므로, 값을 담으려면 **몇 칸(바이트)을 쓸지**와 **그 비트를 무엇으로 읽을지** 약속해야 한다. 이 약속이 **데이터 형식(data type)**이고, 형식이 정해진 칸에 이름을 붙인 것이 **변수(variable)**다.
- **핵심 원리 및 규칙:**
  - **선언·초기화·대입:** `형식 이름 = 값;`으로 선언과 초기화를 한 번에 하고, `이름 = 새값;`으로 값을 덮어쓴다. `=`는 "같다"가 아니라 오른쪽 값을 왼쪽 상자에 넣으라는 대입 연산자다. 같은 형식이면 `int x = 0, y = 0;`처럼 한 줄에 여러 개를 선언한다.
  - **식별자 규칙 & 관례:** 문자나 밑줄(`_`)로 시작하고 뒤에는 문자·숫자·밑줄만 사용한다. `int`, `class` 등 키워드는 이름으로 쓸 수 없고 대소문자를 구분한다(`hp` ≠ `Hp`). 변수는 `camelCase`(`maxHp`, `moveSpeed`)를 따른다.
  - **정수 형식과 오버플로:** 큰 숫자는 `1_000_000`처럼 밑줄로 끊어 쓸 수 있다.

    | 크기 | 부호 있음 | 범위 | 부호 없음 | 범위 |
    |---|---|---|---|---|
    | 1바이트 | `sbyte` | −128 ~ 127 | `byte` | 0 ~ 255 |
    | 2바이트 | `short` | 약 ±3만 | `ushort` | 0 ~ 65,535 |
    | 4바이트 | `int` | 약 ±21억 (`−2,147,483,648 ~ 2,147,483,647`) | `uint` | 0 ~ 약 42억 |
    | 8바이트 | `long` | 약 ±922경 | `ulong` | 0 ~ 약 1,845경 |

    정수의 기본은 `int`이며, 21억을 넘을 수 있는 값(누적 골드, 밀리초 시간)만 `long`을 쓴다. 최댓값을 넘으면 C#은 기본적으로 오류 없이 반대쪽 끝으로 돌아가는 **오버플로(overflow)**가 일어난다.
  - **부동 소수점과 `decimal`:**

    | 형식 | 크기 | 유효 숫자 | 리터럴 | 용도 |
    |---|---|---|---|---|
    | `float` | 4바이트 | 약 7자리 | `5.5f` | 게임 좌표·속도 (`Vector3` 등) |
    | `double` | 8바이트 | 약 15–17자리 | `5.5` | 소수점 리터럴의 기본 형식 |
    | `decimal` | 16바이트 | 28–29자리 | `5.5m` | 10진 소수를 정확히 담음(현금 결제 등 돈 계산) |

    유효 숫자는 "믿을 수 있는 자릿수"이므로 값이 커질수록 소수점 아래에 남는 자리가 줄어든다.
  - **글자와 참·거짓:**
    - `char`: 작은따옴표(`'S'`, `'가'`) 안에 글자 딱 하나(2바이트, 유니코드 번호 저장).
    - `string`: 큰따옴표(`"용사"`, `""`). 길이가 정해져 있지 않다.
    - `bool`: `true`, `false` 둘뿐이다(출력 시 `True`, `False`). C/C++과 달리 `1`이나 `0`을 넣을 수 없다(`CS0029`).
  - **`var`와 리터럴:** 코드에 직접 쓴 값(`100`, `5.5f`, `"용사"`)을 리터럴(literal)이라 하며, `var`는 오른쪽 값의 리터럴 형식을 보고 컴파일할 때 변수의 형식을 정한다. "아무 형식"이 아니므로 이후 다른 형식을 넣을 수 없고(`CS0029`), 반드시 초기값이 있어야 한다(`CS0818`).
- **대표 코드:**
```csharp
string name = "용사";
char grade = 'S';
int level = 12;
float speed = 5.5f;         // f 필수
double critRate = 0.125;    // 접미사 없으면 double
decimal price = 4.99m;      // 돈 계산: m
bool isAlive = true;

var stamina = 80;           // int로 정해진다
var dashSpeed = 12.5f;      // float로 정해진다

int gold = int.MaxValue;    // 2147483647
gold = gold + 1;            // 오버플로: -2147483648
long bigGold = 5_000_000_000;
```
- **흔한 함정:**
  - **값 없이 읽기 (`CS0165`):** 초기화하지 않은 지역 변수를 읽으면 오류가 난다 → `int score = 0;`처럼 선언 시 초기화.
  - **`f` 빠뜨림 (`CS0664`):** `float speed = 5.5;`는 `double` 리터럴을 `float`에 넣으려 해서 오류 → `5.5f`.
  - **범위 밖 상수 (`CS0031`):** `byte level = 300;`은 컴파일 오류.
  - **조용한 오버플로:** `int gold = 2_000_000_000; gold = gold + 500_000_000;`는 오류도 경고도 없이 `-1794967296`이 된다 → 큰 값은 처음부터 `long`.
  - **따옴표 혼동 (`CS0029` / `CS1012`):** `'S'`는 `char`, `"S"`는 `string`이다. 작은따옴표에 여러 글자를 넣으면 `CS1012` 오류.
  - **초기값 없는 `var` (`CS0818`):** `var hp; hp = 100;`는 오류 → `var hp = 100;`.
- **정리:** 데이터 형식은 바이트 크기와 비트 해석의 약속이고 변수는 이름이 붙은 상자다. 정수는 기본 `int`(넘치면 `long`, 넘침은 조용히 순환), 실수는 기본 `double`·게임 좌표 `float`·돈 `decimal`, 글자는 `'S'`(`char`)와 `"S"`(`string`), 참·거짓은 `bool`, `var`는 초기값으로 컴파일 타임에 형식을 고정한다.

---

#### 2. 형식 변환 (`Type Conversion`) · *입문*
- **문제 / 동기:** 치명타 피해(`float`)를 화면에 띄울 정수(`int`)로 바꾸거나, 세이브 파일의 문자열(`"1500"`)을 숫자로 읽어야 할 때가 있다. 값의 일부가 사라질 수 있는 대입은 컴파일러가 `CS0266` 오류로 막고 직접 허락을 요구한다.
- **핵심 원리 및 규칙:**
  - **암시적 변환 (Implicit Conversion):** 더 넓은 범위를 담는 형식으로 옮길 때는 값이 사라질 걱정이 없어 그냥 대입된다. 계단 순서는 바이트 수가 아니라 **담을 수 있는 범위**(`byte` → `short` → `int` → `long` → `float` → `double`)다. `float`(4바이트)는 `long`(8바이트)보다 큰 수를 담지만 유효 자릿수가 약 7자리라 정밀도가 줄어들 수 있다.
  - **명시적 변환 (Explicit Conversion, 캐스트):** `(작은형식)큰형식값` 형태로 직접 허락한다. 캐스트는 오류를 없애 줄 뿐 값을 지켜 주지는 않는다.
    1. **버림:** 실수 → 정수 캐스트는 반올림이 아니라 소수점 아래를 0 쪽으로 버린다(`(int)3.9` → `3`, `(int)-3.7` → `-3`).
    2. **넘침 (Overflow):** 큰 정수 → 작은 정수는 상위 비트가 잘려 나간다(`int 300`을 `(byte)`로 캐스트하면 256 자리가 잘려 `44`, `-1`을 `(uint)`로 바꾸면 `4294967295`). 상수 `(byte)300`은 컴파일러가 `CS0221`로 막는다. 기본은 `unchecked`이며 `checked((byte)stage)`를 쓰면 넘칠 때 `OverflowException`을 던진다.
    3. **자릿수 줄어듦:** `double` → `float`는 유효 자릿수가 15–17자리에서 7자리로 줄어든다.
  - **반올림:** `Math.Round(x)`의 기본값은 `.5`일 때 짝수 쪽으로 가는 **은행원 반올림(banker's rounding)**(`2.5` → `2`, `3.5` → `4`)이다. 일반 반올림은 `MidpointRounding.AwayFromZero`를 넘긴다. `Math.Floor`는 내림, `Math.Ceiling`은 올림이며 반환값이 `double`이므로 `(int)` 캐스트가 한 번 더 필요하다.
  - **암시적 변환인데도 값이 바뀌는 정밀도 손실:**

    | 형식 | 유효 자릿수 | 빠짐없이 담는 정수의 한계 | `int`에서 암시적 변환 |
    |---|---|---|---|
    | `float` | 약 7자리 | $2^{24} = 16,777,216$ | 되지만 값이 바뀔 수 있음 (`16_777_217` → `16777216`) |
    | `double` | 약 15–16자리 | $2^{53} = 9,007,199,254,740,992$ | 언제나 정확 |

    `0.1f`를 `double`로 옮기면 `0.10000000149011612`가 보이는데, 이는 변환이 망친 게 아니라 2진 부동 소수점에 원래 있던 오차가 드러난 것이다.
  - **문자열 ↔ 숫자:** 문자열은 숫자 형식이 아니므로 캐스트가 불가능하다(`(int)"1500"`은 `CS0030`). 대신 `int.Parse(문자열)`, `float.Parse(문자열)`과 `값.ToString()`을 사용한다.
- **대표 코드:**
```csharp
float damage = 36.5f;
int cut = (int)damage;                                                    // 36 (버림)
int round = (int)Math.Round(damage);                                      // 36 (짝수 쪽 반올림)
int roundUp = (int)Math.Round(damage, MidpointRounding.AwayFromZero);     // 37

int hp = 120;
long saveHp = hp;              // 암시적 변환

int stage = 300;
byte small = (byte)stage;      // 44 (조용한 넘침)

string savedGold = "1500";
int gold = int.Parse(savedGold);
string goldText = gold.ToString();
```
- **흔한 함정:**
  - **캐스트 빠짐 (`CS0266`):** `long` → `int` 등 좁은 형식으로 대입할 때 캐스트 누락.
  - **상수 넘침 (`CS0221`):** `(byte)300`처럼 컴파일 타임 상수 넘침 → `short`나 `int` 사용.
  - **문자열 캐스트 (`CS0030` / `CS0029`):** `(int)saved` 불가 → `int.Parse(saved)`.
  - **`Parse` 실패 (`FormatException`):** `int.Parse("12.5")`나 `"abc"`, `"1,000"` 등은 컴파일되지만 실행 중 예외로 멈춘다 → 형식에 맞춰 `float.Parse` 등을 쓰거나 `TryParse` 패턴 사용.
- **정리:** 넓은 형식으로는 암시적 변환, 좁은 형식으로는 `(형식)` 캐스트가 필요하며 캐스트는 버림·넘침·정밀도 축소를 감수하겠다는 허락이다. `int` → `float`도 16,777,216을 넘으면 손실이 나며, 문자열과 숫자는 `Parse`와 `ToString()`으로 오간다.

---

#### 3. 상수와 열거 형식 (`Constants & Enums`) · *입문*
- **문제 / 동기:** 코드에 `99`나 `3` 같은 숫자를 그대로 적으면(매직 넘버, magic number) 뜻을 알기 어렵고, 팀원 간 약속이 어긋나도(`3`을 공격 vs 점프로 해석) 둘 다 `int`라 컴파일러가 막지 못한다. 바뀌지 않는 값은 **상수(`const`)**, 정해진 몇 가지 중 하나는 **열거 형식(`enum`)**으로 이름을 붙인다.
- **핵심 원리 및 규칙:**
  - **`const` 상수:** `const 형식 이름 = 값;` 형태이며 이름은 `PascalCase`(`MaxHp`)로 쓴다. 숫자 형식, `char`, `bool`, `string`, `enum`을 상수로 만들 수 있다. 컴파일할 때 값이 정해져야 하므로 변수나 실행 중 계산으로 초기화할 수 없으며, 선언 후 값을 바꿀 수 없다(`CS0131`).
  - **`enum` 선언과 정수 기반:**
    - `enum 형식이름 { 멤버1, 멤버2, ... }`로 새 형식을 선언한다. 최상위 문을 쓰는 파일에서는 실행할 문장이 위, 형식 선언(`enum`, `class`)이 아래에 와야 한다(`CS8803`).
    - 값을 주지 않으면 첫 멤버는 `0`, 이후 앞 멤버 `+ 1`이 자동 부여된다. `Jump = 10`처럼 중간에 번호를 지정하면 다음 멤버는 `11`이 된다.
    - 내부 저장 형식(속 형식)은 기본 `int`이며 `enum ItemGrade : byte`처럼 바꿀 수 있다.
  - **`enum` ↔ `int` 변환과 0번 멤버:**
    - `enum` ↔ `int` 변환은 명시적 캐스트(`(int)state`, `(PlayerState)1`)가 필요하다(`CS0266`).
    - 정의되지 않은 번호 `(PlayerState)99`도 오류 없이 들어가고 출력 시 숫자 `99`가 그대로 찍히므로, 불러오기 경계에서 범위 확인이 필요하다.
    - **리터럴 `0`**만 예외적으로 캐스트 없이 어떤 `enum` 변수에도 대입된다(`PlayerState zero = 0;`). 필드 등에서 초기화되지 않은 `enum` 기본값도 `0`이므로, `0`번 멤버에 `None`이나 기본 상태를 두는 것이 관례다.
- **대표 코드:**
```csharp
const string GameTitle = "슬라임 사냥";
const int MaxHp = 100;

PlayerState state = PlayerState.Attack;
int code = (int)state;                    // 3
PlayerState loaded = (PlayerState)1;      // Run
PlayerState zero = 0;                     // Idle (리터럴 0은 캐스트 불필요)

ItemGrade grade = ItemGrade.Legendary;    // 11
byte gradeCode = (byte)grade;

enum PlayerState { Idle, Run, Jump, Attack, Dead }

enum ItemGrade : byte
{
    Common = 1,
    Rare,          // 2
    Epic = 10,
    Legendary      // 11
}
```
- **흔한 함정:**
  - **최상위 문 순서 (`CS8803`):** `enum`을 최상위 실행 문장보다 위에 두면 컴파일 오류.
  - **형식 이름 생략 (`CS0103`):** `state = Jump;` 대신 `PlayerState.Jump`처럼 형식 이름을 함께 써야 한다.
  - **캐스트 없는 `enum` → `int` 대입 (`CS0266`):** `int code = state;` 불가 → `(int)state`.
  - **정의 안 된 번호의 조용한 통과:** `(PlayerState)7`이 컴파일·실행 모두 통과해 버그로 퍼진다 → 입력/불러오기 지점에서 범위 검증 필요.
- **정리:** 매직 넘버 대신 컴파일 타임 불변 값에는 `const`, 정해진 선택지에는 `enum`을 쓴다. `enum`의 내부는 정수(기본 `int`)이며 `0`만 캐스트 없이 대입되므로 0번에 기본/없음 멤버를 둔다.

---

#### 4. 문자열 다루기 (`Working with Strings`) · *입문*
- **문제 / 동기:** 닉네임의 앞뒤 공백, 채팅 금칙어 치환, 천 단위 쉼표나 `03:05` 같은 시간 표시처럼 게임 HUD의 글자는 모두 `string`을 다듬고 서식을 맞춰야 한다.
- **핵심 원리 및 규칙:**
  - **문자열은 `char`의 나열:** `문자열.Length`는 글자 수(`int`), `문자열[인덱스]`는 해당 위치의 `char`(인덱스 범위 `0 ~ Length - 1`)다. 읽기 전용이므로 `name[0] = 's';`는 `CS0200` 오류, 범위 밖 접근은 실행 중 `IndexOutOfRangeException`이 발생한다.
  - **불변성(Immutability):** C#의 `string`은 한 번 만들면 글자를 바꿀 수 없다. 따라서 찾기·변형 메서드는 원본을 수정하지 않고 새 문자열이나 결과를 반환하므로 **반환값을 변수에 다시 담아야** 한다.
  - **찾기 메서드 (대소문자 구분):**

    | 메서드 | 반환값 |
    |---|---|
    | `IndexOf(x)` | 처음 나오는 위치 `int` (없으면 `-1`) |
    | `LastIndexOf(x)` | 마지막 위치 `int` (없으면 `-1`) |
    | `Contains(x)` | 포함 여부 `bool` |
    | `StartsWith(x)` / `EndsWith(x)` | 시작 / 끝 일치 여부 `bool` |

    대소문자를 무시하려면 `ToLower()`로 맞추거나 `StringComparison.OrdinalIgnoreCase`를 넘긴다.
  - **변형 메서드:** `Trim()`(앞뒤 공백 제거, `TrimStart`·`TrimEnd`), `ToUpper()`/`ToLower()`, `Replace(a, b)`, `Insert(i, s)`, `Remove(i, n)`, `Substring(i, n)`(`n` 생략 시 끝까지). `i + n > Length`이면 `ArgumentOutOfRangeException`.
  - **서식과 문자열 보간:**
    - `string.Format("{0,맞춤:서식}", 값)`과 보간 `$"…{변수,맞춤:서식}…"`.
    - **맞춤:** 양수는 오른쪽 맞춤, 음수는 왼쪽 맞춤.
    - **서식:** `N0`(천 단위 쉼표, 소수 0자리), `F1`(소수 1자리), `D2`(정수 두 자리 `03`, **정수 전용**).
    - **특수 문자:** 보간 안에서 중괄호 자체는 `{{ }}`. 이스케이프 시퀀스 `\n`(줄 바꿈), `\t`(탭), `\"`, `\\`. 축자 문자열 `@"C:\Saves\slot1.sav"`는 역슬래시를 그대로 둔다.
- **대표 코드:**
```csharp
string input = "  Dragon Slayer  ";
string nickname = input.Trim();                  // "Dragon Slayer"
Console.WriteLine(nickname.Substring(7));        // "Slayer"

string chat = "넌 진짜 바보야";
string clean = chat.Replace("바보", "**");       // chat 원본은 그대로

int gold = 1234567;
int min = 3, sec = 5;
Console.WriteLine($"{"Aria",-8}|{gold,12:N0}");  // "Aria    |   1,234,567"
Console.WriteLine($"남은 시간 {min:D2}:{sec:D2}"); // "남은 시간 03:05"
Console.WriteLine($"{{보스}} \"x2\"\n다음 줄");
```
- **흔한 함정:**
  - **불변 메서드 결과를 안 담음:** `name.Trim();`만 호출하면 새 문자열이 버려지고 `name`은 변하지 않는다 → `name = name.Trim();`.
  - **`$` 빠뜨림:** `"골드: {gold}"`는 오류가 없이 `{gold}`가 글자 그대로 출력된다.
  - **범위 밖 인덱스/길이 (`ArgumentOutOfRangeException` / `IndexOutOfRangeException`):** `Substring(3, 5)`에서 시작 + 길이 > `Length`이면 실행 중 예외.
  - **실수에 `D` 서식 (`FormatException`):** `$"{3.5:D2}"`는 실행 중 예외 → 실수는 `F`나 `N`.
  - **대소문자 불일치:** `"Iron Sword".Contains("sword")`는 `False`.
- **정리:** `string`은 불변인 `char`의 나열이므로 변형 메서드 결과를 반드시 다시 담아야 한다. 찾기 메서드는 대소문자를 구분하며, 서식은 `$"{값,맞춤:서식}"` 보간 문자열로 깔끔하게 맞춘다.

---

### 1.2 연산자 (`Operators`)

#### 5. 연산자 (`Operators`) · *입문*
- **문제 / 동기:** `int hp = 75; int maxHp = 100; float ratio = hp / maxHp;`를 계산하면 체력 바 비율이 늘 `0`이 나온다. `정수 / 정수`는 소수 부분을 버려 정수 `0`이 된 뒤 `float`에 담기기 때문이다.
- **핵심 원리 및 규칙:**
  - **산술 연산자 (`+`, `-`, `*`, `/`, `%`):**
    - `정수 / 정수 → 정수`(소수 부분 버림). 한쪽이라도 실수여야 실수 나눗셈이 된다(`(float)hp / maxHp`).
    - `%`(나머지): 왼쪽 피연산자의 부호를 따른다(`-7 % 3 → -1`).
    - 문자열 결합: 한쪽이 `string`이면 `+`는 이어 붙이기다(`"Lv." + 5` → `"Lv.5"`).
  - **증감(`++`, `--`)과 복합 할당(`+=`, `-=`, `*=`, `/=`, `%=`):**
    - 후위 `x++`의 식 값은 올리기 전 값, 전위 `++x`의 식 값은 올린 뒤 값이다.
  - **관계 연산자 (`==`, `!=`, `<`, `>`, `<=`, `>=`):** 결과는 항상 `bool`이다. `0 < hp < 100`처럼 연달아 쓰면 `(0 < hp) < 100` 즉 `bool < int`가 되어 `CS0019` 오류가 나므로 `0 < hp && hp < 100`으로 쓴다.
  - **논리 연산자 (`&&`, `||`, `!`)와 단락 평가(Short-Circuit):**
    - `&&`는 왼쪽이 `false`면 오른쪽을 계산하지 않고 `false`, `||`는 왼쪽이 `true`면 오른쪽을 계산하지 않고 `true`로 끝낸다. 이를 이용해 `hp > 0 && 100 / hp > 1`처럼 0 나눗셈을 막는다.
  - **조건 연산자 (`?:`):** `조건 ? 참일 때 값 : 거짓일 때 값` — 선택되지 않은 쪽은 계산하지 않으며 양쪽 값의 형식이 호환되어야 한다. 보간 문자열 `$"{...}"` 안에서 쓸 때는 `:`가 서식 기호로 해석되지 않게 괄호로 감싼다(`$"{(hp > 0 ? hp : 0)}"`, 미준수 시 `CS8361`).
  - **연산자 우선순위:** `( ) x++ x--` → `! ++x --x -x (int)x` → `* / %` → `+ -` → `< > <= >=` → `== !=` → `&&` → `||` → `?:` → `= += -= *= /= %=`. 대입과 `?:`만 오른쪽부터 결합하고 나머지는 왼쪽부터 묶는다.
- **대표 코드:**
```csharp
const int ExpPerLevel = 250;
int exp = 420;
int level = exp / ExpPerLevel + 1;                        // 2
int toNext = ExpPerLevel - exp % ExpPerLevel;             // 80
float progress = (float)(exp % ExpPerLevel) / ExpPerLevel;// 0.68

int hp = 80, mp = 12;
bool hasPotion = true;
bool canAct = hp > 0 && (mp >= 15 || hasPotion);          // 단락 평가
string label = hp > 0 ? "생존" : "사망";
Console.WriteLine($"상태 {(hp > 0 ? "생존" : "사망")}");  // 보간 안에서는 괄호 필수
```
- **흔한 함정:**
  - **정수 나눗셈:** `(float)(hp / maxHp)`는 이미 `0`이 된 뒤 캐스트하므로 여전히 `0` → `(float)hp / maxHp`.
  - **`=`와 `==` 혼동 / `=+` 오타 (`CS0029`):** `if (hp = 0)`은 대입이라 오류. `x =+ 5`는 `x = +5`로 해석되어 오류 없이 `x`가 `5`가 된다.
  - **실수를 `==`로 비교:** `0.1 + 0.2 == 0.3`은 이진 부동 소수점 오차(`0.30000000000000004`) 때문에 `False` → `Math.Abs(a + b - 0.3) < 0.0001`.
  - **`+` 결합 순서:** `"Lv." + lv + 1`은 왼쪽부터 묶여 `"Lv.51"` → `"Lv." + (lv + 1)` 또는 `$"Lv.{lv + 1}"`.
  - **0으로 나누기 (`CS0020` / `DivideByZeroException`):** 상수 `10 / 0`은 컴파일 오류, 변수 `0`은 실행 중 예외, 실수 `10.0 / 0.0`은 예외 없이 `∞` 또는 `NaN`.
  - **`^`는 거듭제곱이 아니다:** C#에서 `^`는 비트 XOR이므로 `2 ^ 3 == 1`이다. 거듭제곱은 `Math.Pow(2, 3)`.
- **정리:** 정수 나눗셈 버림, `+`의 문자열 결합 순서, `=`와 `==`, 단락 평가(`&&`/`||`), 보간 속 `?:` 괄호, 실수 비교 오차에 유의하며 우선순위가 헷갈릴 때는 괄호로 명확히 묶는다.

---

#### 6. null 다루기 (`Handling null`) · *입문*
- **문제 / 동기:** 아직 클리어하지 않은 스테이지의 최고 기록이나 입력하지 않은 이름을 `0`이나 `-1`로 적으면 진짜 기록 `0`과 구분되지 않거나 합계 계산에 섞인다. C#은 "값이 없음"을 `null`로 따로 나타낸다.
- **핵심 원리 및 규칙:**
  - **Nullable 값 형식 (`int?`, `float?`, `bool?`):** 보통 `int`에는 `null`을 넣을 수 없다(`CS0037`). `?`를 붙이면 `null`도 담을 수 있다.
    - `이름.HasValue`: 값이 있으면 `True`.
    - `이름.Value`: 값 꺼내기(`null`이면 `InvalidOperationException`).
    - `이름.GetValueOrDefault()` / `GetValueOrDefault(기본값)`: `null`일 때 `0` 또는 지정한 기본값을 안전하게 반환.
  - **참조 형식과 Nullable 경고 (`<Nullable>enable</Nullable>`):** `string`은 원래 `null`을 담을 수 있지만 요즘 C# 프로젝트는 `string`(null 아님 약속)과 `string?`(null 가능)을 구분한다. 약속을 어기면 `CS8600`, `null` 가능 변수에 `.`을 찍으면 `CS8602` 경고가 뜬다. `Console.ReadLine()`은 입력 종료 시 `null`을 반환하므로 형식이 `string?`이다(Enter만 누르면 `""`).
  - **널 조건부 연산자 (`?.`, `?[]`):** 왼쪽이 `null`이면 멤버를 부르지 않고 식 전체를 `null`로 돌려준다. 결과 형식에는 `?`가 붙는다(`name?.Length`는 `int?`). `name?.Trim().Length`처럼 이어 써도 `name`이 `null`이면 뒤쪽을 모두 건너뛴다. 단 `""`은 `null`이 아니므로 `""?[0]`은 예외가 난다.
  - **널 병합 연산자 (`??`, `??=`):**
    - `왼쪽 ?? 오른쪽`: 왼쪽이 `null`이 아니면 왼쪽, `null`이면 오른쪽. 오른쪽이 non-null이면 결과에서도 `?`가 벗겨진다(`name?.Length ?? 0`은 `int`).
    - `a ??= b`: `a = a ?? b`의 축약형으로 `null`일 때만 대입한다.
- **대표 코드:**
```csharp
int? bestTime = null;
string text = bestTime.HasValue ? $"{bestTime.Value}초" : "기록 없음";
int best = bestTime.GetValueOrDefault(999);

Console.Write("이름을 입력하세요: ");
string? input = Console.ReadLine();
string name = input?.Trim() ?? "손님";
int len = input?.Length ?? 0;

string? title = null;
title ??= "초보 모험가";    // null이므로 대입
title ??= "전설의 용사";    // 이미 값이 있으므로 유지
```
- **흔한 함정:**
  - **빈 값에 `.Value` (`CS8629` 경고 → `InvalidOperationException`):** 확인 없이 `best.Value`를 꺼내다 프로그램이 멈춘다 → `best ?? 0` 또는 `HasValue` 확인.
  - **`string`에 `null` / 경고 무시 (`CS8600`, `CS8602` → `NullReferenceException`):** `name!.Length`는 경고만 끌 뿐 `null`이면 똑같이 예외가 난다 → `string?`과 `?.`·`??` 사용.
  - **`?.` 결과를 `int`에 대입 (`CS0266`):** `int len = name?.Length;`는 `int?`를 `int`에 넣으려 해서 오류 → `?? 0`으로 기본값 지정.
  - **`??`의 낮은 우선순위:** `bonus ?? 0 + 1`은 `bonus ?? (0 + 1)`로 묶여 `bonus`가 `5`일 때 `6`이 아니라 `5`가 출력된다 → `(bonus ?? 0) + 1`.
  - **빈 문자열은 `null`이 아니다:** Enter만 누르면 `ReadLine()`은 `""`을 돌려주므로 `input ?? "손님"`은 `""`을 그대로 통과시킨다 → `string.IsNullOrWhiteSpace(input) ? "손님" : input.Trim()`.
- **정리:** 값 형식의 없음은 `T?`(`HasValue`, `GetValueOrDefault`), 참조 형식의 null 가능 표시는 `string?`으로 드러내고, `?.`로 안전하게 접근한 뒤 `??`·`??=`로 기본값을 채운다.

---

### 1.3 흐름 제어 (`Control Flow`)

#### 7. 조건문: if와 switch (`Conditionals: if & switch`) · *입문*
- **문제 / 동기:** 위에서 아래로 모든 줄을 실행하면 HP가 0 이하인데도 "게임 오버"와 "계속 싸운다"가 함께 찍힌다. 조건 연산자 `?:`는 값 하나만 고를 수 있으므로, 상황에 따라 여러 문장 블록을 분기하려면 조건문(`if`, `switch`)이 필요하다.
- **핵심 원리 및 규칙:**
  - **`if` / `else if` / `else`와 스코프:** 괄호 안 조건은 반드시 `bool` 식이어야 한다. `{ }` 블록 안에서 선언한 변수는 그 블록이 끝나면 사라진다(스코프).
  - **`else if` 사슬 순서:** 위에서부터 검사해 **첫 `true`에서 멈춘다**. 따라서 점수 등급(`>= 90`, `>= 70`, `>= 50`)처럼 범위를 나눌 때는 좁은 쪽(큰 기준)부터 적어야 한다.
  - **중첩 `if` vs `&&`로 펴기:** 단계마다 다른 `else` 처리가 필요할 때만 중첩 `if`를 쓰고, 두 조건을 모두 만족하는 경우만 다룰 때는 `if (isAlive && mp >= 10)`처럼 `&&`로 펴서 들여쓰기를 줄인다.
  - **`switch` 문:**
    - 하나의 값을 상수(`리터럴`, `const`, `enum`)와 비교할 때 쓴다. 중복 `case` 값은 `CS0152` 오류.
    - **떨어지기(fall-through) 금지:** 문장이 있는 `case`는 반드시 `break;`로 끝내야 한다(`CS0163`). 단, 비어 있는 `case`를 연달아 쓰면 여러 레이블이 아래 문장을 공유한다(`case Run: case Jump:`).
    - 문자열 `switch`는 대소문자를 구분하므로 `command.ToLower()` 등으로 맞춘다.
  - **`switch` 식 (C# 8+):**
    - `값 switch { 패턴1 => 결과1, ... _ => 나머지 }` 형태로 값을 돌려준다.
    - `>= 90` 같은 **관계 패턴**을 쓸 수 있고, 순서를 잘못 적으면 컴파일러가 `CS8510` 오류로 잡아 준다. `_`는 나머지 전부(discard)다.
- **대표 코드:**
```csharp
if (hp <= 0 && hasPotion)
{
    hp = MaxHp / 2;
    hasPotion = false;
}
else if (hp <= 0)
{
    Console.WriteLine("게임 오버");
}
else
{
    Console.WriteLine("계속 싸운다");
}

switch (state)
{
    case PlayerState.Idle:
        Console.WriteLine("숨 고르기");
        break;
    case PlayerState.Run:
    case PlayerState.Jump:
        Console.WriteLine("움직이는 중");
        break;
    default:
        Console.WriteLine("행동 불가");
        break;
}

string rank = score switch
{
    >= 90 => "S",
    >= 70 => "A",
    >= 50 => "B",
    _ => "C"
};
```
- **흔한 함정:**
  - **`=`와 `==` 혼동 (`CS0029`):** `if (hp = 0)`은 대입이라 오류.
  - **`if (...)` 뒤 세미콜론 (`CS0642` 경고):** `if (hp <= 0); { ... }`는 빈 문장만 조건에 걸리고 아래 `{ ... }`는 항상 실행된다.
  - **중괄호 생략 실수:** 중괄호 없이 두 줄을 쓰면 첫 한 줄만 `if`에 속하고 둘째 줄은 항상 실행된다.
  - **`break` 누락 (`CS0163`):** 문장이 있는 `case`에서 다음 `case`로 떨어질 수 없다.
  - **블록 밖 변수 접근 (`CS0103`):** `if` 블록 안에 선언한 변수를 밖에서 쓰면 오류 → `if` 위에 선언.
  - **`switch` 식 `_` 누락 (`CS8509` 경고 → `SwitchExpressionException`):** 모든 가능한 값을 처리하지 않으면 실행 중 예외로 멈춘다.
- **정리:** `if`/`else if`는 첫 `true`에서 멈추므로 좁은 조건부터 쓰고, `switch` 문은 `break`로 떨어지기를 막는다. 값을 만들어 내는 다중 분기에는 관계 패턴과 `_` 갈래를 갖춘 `switch` 식이 간결하다.

---

#### 8. 반복문과 점프문 (`Loops & Jump Statements`) · *입문*
- **문제 / 동기:** 슬라임 100마리 스폰, 카운트다운, 타일맵 격자 출력처럼 같은 일을 여러 번 할 때 코드를 복사하면 줄 수와 수정할 곳이 기하급수적으로 늘어난다. 반복문으로 한 벌의 코드를 조건에 따라 반복 실행한다.
- **핵심 원리 및 규칙:**
  - **`while`:** 조건을 먼저 검사하고 `true`인 동안 본문을 실행한다. 처음부터 `false`면 0번 실행된다. 본문 안에서 조건이 `false`가 되게 바꿔야 무한 반복을 피한다.
  - **`do while`:** 본문을 무조건 1번 먼저 실행한 뒤 끝의 `while (조건);`을 검사한다(세미콜론 필수 `CS1002`). 조건에 쓸 변수는 `do` 블록 밖에서 선언해야 `while`에서 보인다(`CS0103`).
  - **`for (초기화; 조건; 반복식)`:** 정해진 횟수 반복에 쓴다. ① 초기화(1회) → ② 조건 검사 → ③ 본문 → ④ 반복식 → ② 순서로 돈다. 초기화에서 선언한 변수(`i`)는 `for` 밖에서는 사라진다.
  - **중첩 반복:** 바깥 반복(`y`)이 1회 돌 때마다 안쪽 반복(`x`)이 처음부터 끝까지 한 바퀴 돈다. 총 실행 횟수는 `줄 수 × 칸 수`이며 타일맵·인벤토리 격자에 쓰인다.
  - **`foreach (형식 변수 in 모음)`:** 인덱스나 조건 없이 모음의 항목을 처음부터 끝까지 하나씩 꺼낸다. 단, 반복 변수는 **읽기 전용**(`CS1656`)이므로 항목을 바꾸거나 인덱스가 필요할 때는 `for`를 쓴다.
  - **점프문 (`break`, `continue`):**
    - `break;`: 가장 가까운 반복문(또는 `switch`) 하나를 즉시 종료한다. 게임 루프(`while (true)`)를 끝낼 때 쓴다.
    - `continue;`: 이번 회차의 남은 본문을 건너뛰고 다음 회차(`for`면 반복식)로 간다.
    - `goto`는 흐름을 해쳐 거의 쓰지 않으며, 중첩 반복 탈출에는 `bool` 플래그나 메서드 `return`을 쓴다.
- **대표 코드:**
```csharp
// 타일맵 중첩 반복
for (int y = 0; y < Height; y++)
{
    for (int x = 0; x < Width; x++)
    {
        bool wall = y == 0 || y == Height - 1 || x == 0 || x == Width - 1;
        Console.Write(wall ? "#" : (x == playerX && y == playerY ? "@" : "."));
    }
    Console.WriteLine();
}

// 게임 루프와 break / continue
int turn = 0;
while (true)
{
    Console.Write("명령 (a: 공격, q: 종료) > ");
    string cmd = Console.ReadLine() ?? "";
    if (cmd == "q") break;
    if (cmd != "a") continue;
    turn++;
    Console.WriteLine($"{turn}번째 공격!");
}
```
- **흔한 함정:**
  - **무한 반복:** `while` 본문에서 루프 변수를 증감하지 않으면 영원히 돈다.
  - **하나 차이 (Off-by-one, `IndexOutOfRangeException`):** `i <= word.Length`로 쓰면 마지막 인덱스에서 범위 초과 예외 → 0부터 시작 시 `i < Length`.
  - **`for`/`while` 뒤 세미콜론 (`CS0642`):** `for (int i = 0; i < 3; i++);`는 빈 문장만 3번 돌고 아래 `{ }` 블록은 1번만 실행된다.
  - **반복 변수 범위 (`CS0103`):** `for` 안에서 선언한 `i`를 루프 밖에서 읽을 수 없다.
  - **`foreach` 변수 수정 (`CS1656`):** `foreach (char c in word) c = 'X';` 불가.
- **정리:** 횟수가 정해지면 `for`, 조건이 먼저면 `while`, 최소 1회는 `do while`, 모음 전체 순회는 `foreach`, 즉시 탈출은 `break`, 이번 회차 건너뛰기는 `continue`다.

---

### 1.4 메서드 (`Methods`)

#### 9. 메서드 선언과 반환 (`Method Declaration & Return`) · *입문*
- **문제 / 동기:** 피해 계산 규칙(`공격력 - 방어력, 최소 1`)을 여러 곳에 복사해 두면 규칙이 바뀔 때마다 모든 곳을 찾아 고쳐야 한다. 코드 묶음에 이름을 붙여 한 곳에 모으는 것이 **메서드(method)**다.
- **핵심 원리 및 규칙:**
  - **메서드 해부:** `반환형식 메서드이름(매개변수 목록) { 본문 }` — 이름은 `PascalCase` 동사로 짓는다(`CalcDamage`, `PrintStatus`).
  - **인수(Argument)와 매개변수(Parameter):** 호출 시 넘기는 값이 **인수**, 메서드가 받는 변수가 **매개변수**다. 이름이 달라도 순서대로 짝지어지며 개수·형식이 일치해야 한다.
  - **`return`과 `void`:**
    - `return 값;`은 값을 돌려주며 **그 자리에서 메서드를 즉시 끝낸다**(조기 반환). 반환 형식이 `void`가 아니면 **모든 실행 경로가 `return 값;`으로 끝나야** 한다(`CS0161`).
    - 돌려줄 값이 없으면 반환 형식을 `void`로 쓰고, 중간에 끝낼 때는 `return;`만 쓴다.
  - **콜 스택(Call Stack):** 메서드를 호출할 때마다 스택에 프레임(칸)이 위로 쌓이고, `return`하면 맨 위 칸을 치우며 호출한 곳으로 돌아간다.
  - **값 전달(Pass by Value):** 기본 매개변수는 인수의 **복사본**이다. 메서드 안에서 매개변수를 고쳐도 호출한 쪽 변수는 바뀌지 않는다.
- **대표 코드:**
```csharp
int playerHp = 30;
playerHp = Heal(playerHp);    // 반환값을 다시 대입해야 반영됨
PrintStatus("용사", playerHp);

int Heal(int hp)
{
    hp += 50;
    if (hp > 100) return 100; // 조기 반환
    return hp;
}

void PrintStatus(string name, int hp)
{
    if (hp <= 0)
    {
        Console.WriteLine($"{name}: 쓰러짐");
        return;               // void에서 조기 종료
    }
    Console.WriteLine($"{name}: HP {hp}");
}
```
- **흔한 함정:**
  - **일부 경로 `return` 빠짐 (`CS0161`):** `if`가 거짓일 때 반환할 값이 없으면 컴파일 오류.
  - **`void` 반환값을 변수에 받기 (`CS0029`):** `int result = PrintStatus(...);` 불가.
  - **반환값 버리기:** `Heal(playerHp);`만 부르고 대입하지 않으면 오류 없이 `playerHp`가 그대로 남는다.
  - **인수 개수 불일치 (`CS7036`):** 필수 매개변수에 대응하는 인수를 빠뜨리면 오류.
- **정리:** 메서드는 `반환형식 이름(매개변수) { ... }`로 선언하고 호출 시 콜 스택에 쌓인다. 기본은 값 전달(복사)이므로 호출자 값을 바꾸려면 반환값을 다시 대입하거나 참조 매개변수를 써야 한다.

---

#### 10. 참조 매개변수 (`Reference Parameters (ref & out)`) · *입문*
- **문제 / 동기:** 값 전달에서는 두 변수를 맞바꾸는 `Swap(a, b)`가 호출자 변수를 바꾸지 못하고, `return`만으로는 분과 초처럼 **결과를 두 개 이상** 돌려줄 수 없다. 복사본 대신 **원래 변수 자체(별명)**를 넘기는 `ref`와 `out`이 해결책이다.
- **핵심 원리 및 규칙:**
  - **`ref` 매개변수:** 선언과 호출 양쪽에 모두 `ref`를 적는다(`void Swap(ref int x, ref int y)`, `Swap(ref a, ref b)` — 호출 측 누락 시 `CS1620`). 넘기기 전에 반드시 값이 할당되어 있어야 하고(`CS0165`), `ref 100`처럼 리터럴이나 식은 넘길 수 없다(`CS1510`).
  - **`out` 매개변수:** 메서드가 값을 채워 돌려주는 출력 칸이다.
    - 넘기기 전에 변수가 초기화되어 있지 않아도 되며, 호출 자리에서 `out int min` 또는 `out var min`으로 즉석 선언할 수 있다.
    - 메서드 내부에서는 모든 경로가 끝나기 전에 반드시 `out` 매개변수에 값을 대입해야 하며(`CS0177`), 대입 전에 읽을 수 없다(`CS0269`).

    | 구분 | `ref` | `out` |
    |---|---|---|
    | 넘기기 전 | 값이 들어 있어야 함 | 값이 없어도 됨 |
    | 메서드 안 | 읽어도, 안 바꿔도 됨 | 대입 전엔 못 읽고, 반드시 대입 |
    | 쓰임새 | 호출한 쪽 값을 고침 | 결과를 추가로 돌려줌 |

  - **`TryParse` 패턴:** 성공 여부는 `bool`로 `return`하고, 변환 결과는 `out`으로 돌려준다(`int.TryParse(text, out int value)`). 실패해도 예외를 던지지 않고 `false`와 `0`을 돌려준다.
  - **참조 반환값 (`ref return`)과 `ref` 지역 변수:** `ref int Slot(int[] arr, int index) { return ref arr[index]; }`처럼 값 대신 칸(저장 위치) 자체를 돌려준다. 받을 때도 `ref int target = ref Slot(hp, 2);`처럼 양쪽에 `ref`를 붙여야 하며, 메서드가 끝나면 사라지는 지역 변수는 `ref return`할 수 없다(`CS8168`).
- **대표 코드:**
```csharp
int a = 3, b = 7;
Swap(ref a, ref b);

SplitTime(135, out int min, out int sec);

if (int.TryParse("42", out int power))
    Console.WriteLine($"공격력 {power}");

int[] hp = { 100, 80, 60 };
ref int target = ref Slot(hp, 2);
target -= 25;                             // hp[2]가 35로 변경됨

void Swap(ref int x, ref int y) { int t = x; x = y; y = t; }

void SplitTime(int total, out int minutes, out int seconds)
{
    minutes = total / 60;
    seconds = total % 60;
}

ref int Slot(int[] arr, int index) => ref arr[index];
```
- **흔한 함정:**
  - **호출에 `ref` 빠짐 (`CS1620`):** 선언에 `ref`가 있으면 호출에도 반드시 `ref`.
  - **초기화 안 된 변수를 `ref`로 전달 (`CS0165`):** `ref`는 읽을 수 있으므로 초기값이 필수.
  - **`out` 매개변수 미대입 (`CS0177`):** 실패 경로(`return false;`)에서도 반드시 `out` 변수에 기본값(예: `0`)을 대입해야 한다.
  - **`ref return` 받을 때 왼쪽 `ref` 빠짐:** `int target = Slot(hp, 2);`는 오류 없이 값만 복사되므로 `target`을 바꿔도 배열은 변하지 않는다. 오른쪽만 빼면 `CS8172`.
- **정리:** `ref`는 기존 변수를 수정할 때, `out`은 여러 결과나 `TryParse` 패턴처럼 출력을 돌려줄 때 쓴다. 둘 다 선언과 호출 양쪽에 키워드를 쓰며, `ref return` 역시 받을 때 양쪽에 `ref`를 붙여야 원본 칸을 참조한다.

---

### 1.5 클래스 (`Classes`)

#### 11. 클래스와 객체 (`Classes & Objects`) · *입문*
- **문제 / 동기:** 캐릭터마다 `Name`, `Hp` 변수를 따로 만들면 캐릭터 수 × 정보 수만큼 변수가 늘어나고, `slimeName`과 `heroHp`를 잘못 짝지어 넘겨도 컴파일러가 잡아 주지 못한다. 관련된 데이터(필드)와 동작(메서드)을 하나의 형식으로 묶는 설계도가 **클래스(class)**다.
- **핵심 원리 및 규칙:**
  - **클래스 선언과 멤버:** `class Player { ... }` 안에 **필드(field)**와 **메서드(method)**를 선언한다. 같은 객체 안의 필드는 이름만으로 접근한다. 밖에서 쓰려면 `public`을 붙여야 한다(생략 시 기본값 `private`). 최상위 문 파일에서는 실행 코드가 위, 클래스 선언이 아래에 온다(`CS8803`).
  - **`new`와 인스턴스:** 클래스는 설계도일 뿐이고, `Player hero = new Player();`를 실행할 때마다 필드 한 벌을 가진 **객체(인스턴스)**가 힙에 새로 만들어진다. 점(`.`)으로 객체의 멤버를 부른다.
  - **생성자(Constructor):** `new` 할 때 자동 실행되어 필드를 초기화하는 메서드다. 이름은 클래스와 같고 **반환 형식이 없다**(쓰면 `CS0542`). 생성자를 하나도 쓰지 않으면 컴파일러가 기본 생성자 `Player() { }`를 만들어 주지만, 하나라도 선언하면 기본 생성자는 사라진다.
  - **`this`와 `: this(...)`:** `this`는 지금 메서드를 실행 중인 객체 자신이다. 매개변수 이름과 필드 이름이 같을 때(`this.hp = hp;`)나 자기 자신을 넘길 때 쓴다. 생성자 뒤에 `: this(name, 100)`을 붙이면 같은 클래스의 다른 생성자에게 먼저 초기화를 맡기고 자기 본문을 실행한다.
  - **종료자(Finalizer):** `~Player() { ... }` 형태다. 매개변수·접근 한정자를 쓸 수 없고 직접 호출 불가하며, GC가 회수할 때 실행된다. 실행 시점이 불확실하고(.NET Core 이후 프로그램 종료 시 실행 보장 안 됨) GC 부담을 늘리므로 거의 쓰지 않는다.
- **대표 코드:**
```csharp
Player hero = new Player("용사", 120);
Player archer = new Player("궁수");
hero.TakeDamage(25);
hero.PrintStatus();
archer.PrintStatus();

class Player
{
    public string Name;
    public int Hp;

    public Player(string name, int hp)
    {
        Name = name;
        this.Hp = hp;
    }

    public Player(string name) : this(name, 100) { }

    public void TakeDamage(int amount) { Hp -= amount; }
    public void PrintStatus() { Console.WriteLine($"{Name}: HP {Hp}"); }
}
```
- **흔한 함정:**
  - **선언 순서 오류 (`CS8803`):** 최상위 문보다 클래스 선언을 위에 두면 오류.
  - **`public` 빠짐 (`CS0122`):** 멤버 기본 접근 수준은 `private`이라 클래스 밖에서 접근 불가.
  - **생성자에 반환 형식 붙임 (`CS0542`):** `public void Player(...)`는 생성자가 아니라 일반 메서드로 취급되어 오류.
  - **자기 자신에게 대입 (`CS1717` 경고):** 생성자 안에서 `hp = hp;`라고 쓰면 둘 다 매개변수를 가리켜 필드가 0으로 남는다 → `this.hp = hp;`.
- **정리:** 클래스는 필드와 메서드를 묶는 설계도이며 `new`로 객체를 찍어 낸다. 생성자는 반환 형식이 없고 `: this(...)`로 체이닝할 수 있으며, 하나라도 직접 정의하면 기본 생성자는 사라진다.

---

#### 12. 정적 멤버와 객체 복사 (`Static Members & Object Copying`) · *입문*
- **문제 / 동기:** ① "지금까지 만든 적의 수"처럼 객체 하나가 아니라 클래스 전체가 공유해야 할 값과 ② `Enemy boss2 = boss;`처럼 대입할 때 원본까지 함께 바뀌는 참조 복사 문제를 해결해야 한다.
- **핵심 원리 및 규칙:**
  - **`static` 필드 & 메서드:** `static`을 붙인 멤버는 객체마다 생기지 않고 **클래스에 딱 하나** 존재한다. 객체를 하나도 만들지 않아도 존재하며 밖에서는 `Enemy.Count`, `Enemy.PrintCount()`처럼 **클래스 이름으로** 접근한다(`goblin.Count`는 `CS0176`). `static` 메서드 안에는 `this`가 없으므로 인스턴스 멤버를 이름만으로 쓸 수 없다(`CS0120`).
  - **정적 클래스 (`static class`):** 객체를 만들 수 없고(`CS0712`) 모든 멤버가 `static`이어야 한다(`CS0708`). `Console`, `Math`, `GameMath`처럼 상태 없는 도구 상자에 쓴다.
  - **객체 복사의 3단계:**
    1. **참조 복사 (`b = a`):** 객체는 하나이고 가리키는 화살표만 복사된다. `b`를 수정하면 `a`도 바뀐다.
    2. **얕은 복사 (`MemberwiseClone()`):** 새 객체를 만들고 필드를 그대로 옮긴다. 값 필드(`Hp`)는 분리되지만 내부의 참조 형식 필드(`List<string> Loot`)는 여전히 원본과 공유한다. 생성자를 거치지 않으므로 생성자의 `Count++`도 실행되지 않는다.
    3. **깊은 복사:** 내부에 연결된 참조 객체(`new List<string>(Loot)`)까지 새로 만들어 원본과 아무것도 공유하지 않는다.
- **대표 코드:**
```csharp
Enemy boss = new Enemy("보스", 300);
boss.Loot.Add("왕관");
Enemy shallow = boss.ShallowCopy();
Enemy deep = boss.DeepCopy();
shallow.Loot.Add("열쇠"); // boss.Loot에도 추가됨!
deep.Loot.Add("물약");    // boss.Loot에는 안 들어감
Enemy.PrintCount();       // 2 (ShallowCopy는 생성자 미경유)

class Enemy
{
    public static int Count = 0;
    public string Name;
    public int Hp;
    public List<string> Loot = new List<string>();

    public Enemy(string name, int hp) { Name = name; Hp = hp; Count++; }
    public static void PrintCount() { Console.WriteLine($"적: {Count}마리"); }

    public Enemy ShallowCopy() => (Enemy)MemberwiseClone();

    public Enemy DeepCopy()
    {
        Enemy copy = new Enemy(Name, Hp);
        copy.Loot = new List<string>(Loot);
        return copy;
    }
}
```
- **흔한 함정:**
  - **`static` 안에서 인스턴스 멤버 접근 (`CS0120`):** `this`가 없으므로 매개변수로 객체를 받아 접근해야 한다.
  - **객체로 `static` 멤버 접근 (`CS0176`):** `goblin.Count` 불가 → `Enemy.Count`.
  - **인스턴스 값을 `static`으로 선언:** `static int Hp = 100;`으로 두면 오류 없이 모든 적이 같은 HP를 공유하는 버그가 발생한다.
  - **얕은 복사의 참조 공유:** `ShallowCopy().Loot.Clear()`를 호출하면 원본 `boss.Loot`까지 비워진다.
- **정리:** 클래스 전체 공유는 `static`(클래스 이름으로 접근, 인스턴스 생성 불가 도구 상자는 `static class`), 객체 복제는 대입(참조 공유) · `MemberwiseClone`(얕은 복사) · 내부 참조 객체까지 새로 만드는 깊은 복사로 구분한다.

---

#### 13. 오버로딩과 인수 문법 (`Overloading & Argument Syntax`) · *입문*
- **문제 / 동기:** 같은 동작인데 형식마다 `ClampInt`, `ClampFloat`처럼 이름을 늘리거나 `Spawn("고블린", 1, 0f, false, true)`처럼 뜻이 안 보이는 인수를 나열하면 코드가 읽기 어려워진다.
- **핵심 원리 및 규칙:**
  - **오버로딩(Overloading)과 시그니처:** 같은 이름의 메서드를 시그니처가 다르게 여러 개 선언한다.
    - **시그니처에 포함:** 메서드 이름, 매개변수 개수, 매개변수 형식과 순서, `ref`/`out`/`in`.
    - **시그니처에 미포함:** **반환 형식**, 매개변수 이름, `public`/`static` 한정자.
    - 컴파일러는 인수를 변환 없이 맞추거나 가장 덜 변환하는 후보를 고르며, 동점이면 모호함 오류(`CS0121`)가 난다.
  - **`params` 가변 인수:** `params int[] values`처럼 매개변수 목록의 **맨 끝에 딱 하나**만 둔다(`CS0231`). 쉼표로 나열한 값이 배열로 모이며, 0개를 넘기면 `null`이 아니라 길이 0인 빈 배열이 전달된다.
  - **선택적 인수(Optional Arguments):** `int count = 1`처럼 기본값을 준다. 기본값은 **필수 매개변수 뒤**에만 올 수 있고(`CS1737`), 컴파일 타임 상수여야 한다(`CS1736`, `DateTime.Now` 불가).
  - **명명된 인수(Named Arguments):** `Spawn("보스", elite: true)`처럼 매개변수 이름을 붙여 순서를 바꾸거나 가운데 선택적 인수를 건너뛴다. 제자리가 아닌 명명된 인수 뒤에는 이름 없는 위치 인수를 둘 수 없다.
  - **로컬 함수(Local Function):** 메서드 안에 선언하는 도우미 함수로 선언보다 앞에서 호출할 수 있고 바깥 변수를 캡처한다(`static` 로컬 함수는 바깥 변수 접근 차단). 최상위 문의 `Program.cs`에 쓴 메서드는 사실 컴파일러가 만든 `Main` 안의 로컬 함수이므로 **같은 이름 오버로딩이 불가능(`CS0128`)**하며, 오버로딩 연습은 클래스/정적 클래스 안에서 해야 한다.
- **대표 코드:**
```csharp
Console.WriteLine(GameMath.Clamp(150, 0, 100));
Console.WriteLine(GameMath.Clamp(1.5f, 0f, 1f));
Spawn("보스", elite: true);
Log("피해량", 12, 7, 30);

void Spawn(string name, int count = 1, bool elite = false)
{
    Console.WriteLine($"{(elite ? "★" : "")}{name} x{count}");
}

void Log(string title, params int[] values)
{
    int sum = 0;
    foreach (int v in values) sum += v;
    Console.WriteLine($"{title}: {values.Length}개, 합 {sum}");
}

static class GameMath
{
    public static int Clamp(int v, int min, int max) => Math.Clamp(v, min, max);
    public static float Clamp(float v, float min, float max) => Math.Clamp(v, min, max);
}
```
- **흔한 함정:**
  - **반환 형식만 다른 오버로딩 (`CS0111`):** 반환 형식은 시그니처가 아니다.
  - **모호한 호출 (`CS0121`):** `Mix(int, float)`와 `Mix(float, int)`에 `Mix(1, 1)`을 부르면 둘 다 한 번씩 변환해야 해서 오류.
  - **`params`가 맨 끝이 아님 (`CS0231`):** 고정 매개변수 뒤에 와야 한다.
  - **`bool`/숫자 리터럴 나열:** `Attack(goblin, 30, true, false)`는 뜻을 알 수 없으므로 `critical: true, pierce: false`처럼 이름을 붙인다.
- **정리:** 시그니처(이름·매개변수 개수/형식/순서/`ref`·`out`)가 다르면 오버로딩이 되고, 개수가 가변이면 맨 끝에 `params`, 생략 가능하면 선택적 인수, 가독성과 순서 생략에는 명명된 인수를 쓴다. 최상위 문 메서드는 로컬 함수라 오버로딩할 수 없다.

---

#### 14. 접근 한정자와 캡슐화 (`Access Modifiers & Encapsulation`) · *입문*
- **문제 / 동기:** `Hp`를 `public` 필드로 열어 두면 어디서든 `hero.Hp = -50`이나 `+= 9999`를 써도 막을 방법이 없다. 필드는 감추고 값을 바꾸는 경로를 검사하는 메서드로 통일하는 **캡슐화(encapsulation)**가 필요하다.
- **핵심 원리 및 규칙:**
  - **기본 접근 수준:** 클래스의 멤버(필드·메서드·생성자·중첩 클래스)는 생략 시 **`private`**, 최상위 형식(`class Player`)은 생략 시 **`internal`**이다. 최상위 문 파일의 실행 코드도 컴파일러가 만든 `Program.Main` 안이라 `Player`의 "밖"이다.
  - **접근 한정자 6종:**

    | 한정자 | 쓸 수 있는 곳 |
    |---|---|
    | `public` | 어디서나 |
    | `private` | 선언한 클래스 안 |
    | `protected` | 클래스 안 + 상속한 자식 클래스 |
    | `internal` | 같은 프로젝트(어셈블리) 안 |
    | `protected internal` | 같은 프로젝트 **또는** 상속한 클래스 |
    | `private protected` | 같은 프로젝트 **이면서** 상속한 클래스 |

  - **캡슐화 관례:** `private` 필드는 `_camelCase`(`_hp`, `_maxHp`)로 짓고, 변경은 `Math.Clamp`나 `Math.Max`로 검증하는 `public` 메서드로만 허용한다. (Unity에서는 `[SerializeField] private`로 인스펙터 노출과 캡슐화를 함께 챙긴다.)
  - **`readonly` 필드:** 선언 시 또는 생성자 안에서만 대입할 수 있다(`CS0191`). 단, 참조 형식 필드에 `readonly`를 붙이면 다른 객체로 바꿔 끼우는 것만 막힐 뿐 그 객체 내부(예: `List`의 요소 추가/삭제)는 여전히 바뀐다.
- **대표 코드:**
```csharp
public class Player
{
    private readonly string _name;
    private readonly int _maxHp;
    private int _hp;

    public Player(string name, int maxHp)
    {
        _name = name;     // 생성자에서 readonly 대입 가능
        _maxHp = maxHp;
        _hp = maxHp;
    }

    public void TakeDamage(int amount) { _hp = Math.Max(0, _hp - amount); }
    public void Heal(int amount) { _hp = Math.Min(_maxHp, _hp + amount); }
    public void PrintHp() { Console.WriteLine($"{_name}: HP {_hp}/{_maxHp}"); }
}
```
- **흔한 함정:**
  - **`private` 읽기/쓰기 시도 (`CS0122`):** 밖에서 `_hp`를 읽는 것도 막힌다.
  - **`readonly` 필드 외부 대입 (`CS0191`):** 생성자 밖 메서드에서 대입 불가.
  - **같은 클래스 다른 객체의 `private` 접근:** `private`은 객체 단위가 아니라 **클래스 단위**라서 `StealHp(Player other)` 안에서 `other._hp`가 컴파일된다. 하지만 캡슐화 규칙을 우회하므로 `other.TakeDamage(...)`를 호출하는 것이 바람직하다.
  - **접근 수준 불일치 (`CS0050` / `CS0051`):** `public` 메서드가 `internal` 형식을 반환하거나(`CS0050`) 매개변수로 받으면(`CS0051`) 오류.
- **정리:** 필요한 최소한만 `public`으로 열고 데이터는 `private`과 `readonly`로 감춰, 모든 상태 변경이 검증 로직이 있는 메서드를 거치게 만든다.

---

#### 15. 상속과 형식 변환 (`Inheritance & Type Conversion`) · *입문*
- **문제 / 동기:** 슬라임·고블린·드래곤이 모두 `Name`, `Hp`, `TakeDamage`를 공유한다면 몬스터마다 코드를 복사하는 대신 공통 부모 클래스 `Monster`에 모으고 자식 클래스에 차이점만 적어야 한다.
- **핵심 원리 및 규칙:**
  - **상속 문법:** `class 자식 : 부모` ("자식은 부모다 / is-a"). C# 클래스는 **단일 상속**만 가능하다(부모 하나만 지정, 둘 이상은 `CS1721`). 단, `Monster → Slime → KingSlime`처럼 여러 대로 이어질 수 있다.
  - **`protected`와 상속:** `private` 멤버도 자식 객체 안에 존재하지만 자식 코드가 이름으로 직접 만질 수 없다. 자식까지 열어 주려면 `protected`를 쓴다.
  - **생성자 호출 순서와 `: base(...)`:** 자식 생성자 호출 시 `: base(...)`로 부모 생성자에 인수를 넘긴다. 생략하면 컴파일러가 `: base()`를 자동으로 넣는데 부모에 기본 생성자가 없으면 `CS7036` 오류가 난다. 호출은 **자식 → 부모**로 올라가지만 본문 실행은 **부모 → 자식** 순서다(종료자는 반대).
  - **업캐스팅(자식 → 부모):** `Monster m = new Slime(...);`는 항상 성공하므로 캐스트 없이 대입된다. 단, 점(`.`)으로 부를 수 있는 멤버는 객체의 실물이 아니라 **변수의 형식(리모컨)**이 결정한다(`m.Split()` 불가, `CS1501`/`CS1061`).
  - **다운캐스팅 (`is`, `as`, 캐스트):**
    - `if (m is Slime s) s.Split();`: 형식 검사 + 안전하게 꺼내기.
    - `Slime? a = m as Slime; a?.Split();`: 실패 시 예외 대신 `null` 반환(참조 형식/Nullable에만 사용).
    - `(Slime)m`: 실패 시 `InvalidCastException`으로 프로그램 중단.
  - **`sealed` 클래스:** `sealed class Dragon : Monster`처럼 붙이면 더 이상 자식을 둘 수 없다(`string`도 `sealed`).
- **대표 코드:**
```csharp
Monster first = new Slime("슬라임", 30);
Monster second = new Goblin("고블린", 50);

if (first is Slime s) s.Split();
Goblin? g = first as Goblin;
Console.WriteLine(g?.Name ?? "first는 고블린이 아니다");

class Monster
{
    public string Name;
    protected int Hp;
    public Monster(string name, int hp) { Name = name; Hp = hp; }
    public void TakeDamage(int amount) { Hp = Math.Max(0, Hp - amount); }
}

sealed class Slime : Monster
{
    public Slime(string name, int hp) : base(name, hp) { }
    public void Split() { Hp /= 2; }
}
```
- **흔한 함정:**
  - **`: base(...)` 누락 (`CS7036`):** 부모에 매개변수 있는 생성자만 있을 때 자식에서 `: base(...)`를 안 쓰면 오류.
  - **부모 변수로 자식 전용 멤버 호출 (`CS1061` / `CS1501`):** `m.Steal()`이나 `m.Split()` 불가 → `is`로 꺼내 호출.
  - **캐스트 없는 다운캐스팅 (`CS0266`):** `Slime s = m;` 불가.
  - **잘못된 강제 캐스트 (`InvalidCastException`):** `Goblin`을 `(Slime)m`으로 바꾸면 실행 중 예외.
- **정리:** 공통 속성과 동작은 부모 클래스(`protected`·`: base(...)`)로 모으고, 부모 형식 변수로 통합해 다룬 뒤 자식 고유 기능이 필요할 때만 `is`나 `as`로 꺼내 쓴다.

---

#### 16. 오버라이딩과 다형성 (`Overriding & Polymorphism`) · *입문*
- **문제 / 동기:** `Turn(Monster m)` 안에서 `m.Attack()`을 호출했을 때, 슬라임이나 고블린이 자기만의 `Attack()`을 그냥 만들어 두면 `m`의 형식(`Monster`)을 따라 모두 "몸통 박치기!"만 나간다(`CS0108`).
- **핵심 원리 및 규칙:**
  - **`virtual`과 `override`:** 부모 메서드에 `virtual`을 붙여 재정의를 허락하고, 자식에서 `override`로 교체한다(이름·매개변수·반환 형식·접근 한정자가 모두 일치해야 함). `override`된 메서드는 변수 형식이 아니라 **실행 중 실제 객체**를 보고 호출된다.
  - **다형성(Polymorphism):** `AttackAll(params Monster[] monsters)`처럼 부모 형식 하나로 받아 `m.Attack()`을 호출하면 객체마다 다른 공격이 실행된다. 새 몬스터 `Bat`을 추가해도 `AttackAll`은 한 글자도 고칠 필요가 없다.
  - **`base.Method()`:** `override` 안에서 `base.Attack()`을 호출하면 부모의 공통 동작을 유지하면서 앞이나 뒤에 자식 동작을 덧붙일 수 있다.
  - **메서드 숨기기 (`new`) vs `override`:**

    | 구분 | `override` | `new` (숨기기) |
    |---|---|---|
    | 하는 일 | 부모 메서드를 교체 | 같은 이름의 메서드를 하나 더 둠 |
    | 고르는 기준 | 실제 객체 (실행 중) | **변수 형식** (컴파일할 때) |
    | `Monster` 변수로 부르면 | 자식 메서드 | 부모 메서드 |

    키워드를 생략하면 `CS0114`(또는 부모가 `virtual`이 아닐 때 `CS0108`) 경고와 함께 `new`처럼 동작한다.
  - **`sealed override`:** `public sealed override void Attack()`은 이 메서드를 더 아래 자손 클래스가 다시 `override`하지 못하게 막는다(`CS0239`). `override` 없이 `sealed`만 붙이면 `CS0238` 오류.
  - **`object`와 `ToString()`:** 모든 클래스는 암시적으로 `object`를 상속하며 `ToString()`은 처음부터 `virtual`이다. `override string ToString()`을 구현하면 `Console.WriteLine(m)`과 문자열 보간 `$"{m}"`의 출력 모양을 바꿀 수 있다.
- **대표 코드:**
```csharp
AttackAll(new Slime("슬라임", 30), new Goblin("고블린", 50));

void AttackAll(params Monster[] monsters)
{
    foreach (Monster m in monsters)
        m.Attack(); // 실제 객체의 Attack 실행
}

class Monster
{
    public string Name;
    protected int Hp;
    public Monster(string name, int hp) { Name = name; Hp = hp; }

    public virtual void Attack() => Console.WriteLine($"{Name}: 몸통 박치기!");
    public override string ToString() => $"{Name} (HP {Hp})";
}

class Goblin : Monster
{
    public Goblin(string name, int hp) : base(name, hp) { }
    public override void Attack()
    {
        base.Attack();
        Console.WriteLine($"{Name}: 금화를 훔쳤다!");
    }
}
```
- **흔한 함정:**
  - **`virtual` 빠짐 (`CS0506`):** `virtual`, `abstract`, `override`가 아닌 부모 메서드는 재정의 불가.
  - **`override` 키워드 빠짐 (`CS0114` / `CS0108` 경고):** 의도치 않게 숨기기(`new`)로 동작해 `Monster` 변수로 부르면 부모 메서드가 호출된다.
  - **매개변수·반환 형식 불일치 (`CS0115` / `CS0508`) & 한정자 변경 (`CS0507`):** 부모 선언과 완전히 일치해야 한다(`virtual` 메서드는 `private` 불가 `CS0621`).
  - **봉인된 메서드 재정의 (`CS0239`):** `sealed override`된 메서드는 손자가 바꿀 수 없다.
- **정리:** 부모가 `virtual`로 열고 자식이 `override`로 바꾸면 호출 코드는 부모 형식만 알고도 다형성을 얻는다. `new`는 변수 형식을 따르는 숨기기이며, `sealed override`는 손자 클래스의 재정의를 봉인한다.

---

#### 17. 중첩·분할 클래스와 확장 메서드 (`Nested & Partial Classes, Extension Methods`) · *입문*
- **문제 / 동기:** ① 특정 클래스 안에서만 쓰며 바깥 클래스의 `private`에 접근해야 하는 도우미(`Inventory.Slot`), ② 한 클래스 코드를 자동 생성 코드와 내 코드로 여러 파일에 나눌 때(`partial`), ③ `int`·`string`처럼 수정할 수 없는 기존 형식에 `hp.ClampTo(0, 100)`처럼 메서드를 붙이고 싶을 때(확장 메서드) 사용한다.
- **핵심 원리 및 규칙:**
  - **중첩 클래스 (Nested Class):** 클래스 본문 안에 선언한 클래스. 접근 한정자 생략 시 **`private`**이다. 안쪽 클래스는 바깥 클래스의 `private` 멤버까지 접근할 수 있지만(바깥 객체 참조를 통해), 바깥 클래스는 안쪽 클래스의 `private`을 볼 수 없다. 외부에서는 `Inventory.Slot`처럼 바깥 이름을 붙여 쓴다(`Slot`만 쓰면 `CS0246`).
  - **분할 클래스 (`partial class`):** 여러 조각(파일)에 나누어 선언하고 컴파일러가 하나로 합친다.
    - 모든 조각에 `partial`을 붙여야 하며(`CS0260`), 같은 프로젝트·같은 `namespace`여야 한다(템플릿의 `namespace`를 한쪽에만 남기면 서로 다른 클래스가 됨).
    - 멤버는 통틀어 한 번만 선언해야 하고(`CS0102`), 접근 한정자도 일치해야 한다(`CS0262`).
  - **확장 메서드 (Extension Method):**
    - **최상위 `static class`**(`CS1106`, 중첩 `static class` 불가 `CS1109`) 안의 **`public static` 메서드**(`CS1105`)에서 **첫 번째 매개변수 앞에 `this`**를 붙인다.
    - `hp.ClampTo(0, 100)`은 컴파일러가 `GameExtensions.ClampTo(hp, 0, 100)`으로 변환한다. 바깥 정적 메서드이므로 대상 형식의 `private` 멤버는 쓸 수 없다(`CS0122`).
    - 같은 이름의 **인스턴스 메서드가 있으면 인스턴스 메서드가 항상 우선**한다.
- **대표 코드:**
```csharp
Inventory bag = new Inventory();
Inventory.Slot potion = new Inventory.Slot();
potion.Sell(bag, 250.ClampTo(0, 100));

partial class Inventory
{
    public class Slot
    {
        public void Sell(Inventory inv, int gold) { inv._gold += gold; }
    }
}

partial class Inventory
{
    private int _gold;
    public void PrintGold() { Console.WriteLine($"골드: {_gold}"); }
}

static class GameExtensions
{
    public static int ClampTo(this int value, int min, int max)
    {
        if (value < min) return min;
        if (value > max) return max;
        return value;
    }
}
```
- **흔한 함정:**
  - **음수 리터럴 확장 메서드 호출:** `-20.ClampTo(0, 100)`은 `.`이 단항 `-`보다 먼저 묶여 `-(20.ClampTo(0, 100))` 즉 `-20`이 된다 → `(-20).ClampTo(0, 100)`.
  - **조각 간 `namespace` 불일치 (`CS0103` / `CS1061`):** 새 파일 템플릿에 `namespace ConsoleApp1;`가 남아 있으면 최상위 문 파일의 `partial`과 합쳐지지 않는다.
  - **`partial` 누락 (`CS0260`) / 멤버 중복 (`CS0102`) / 중첩 클래스로 확장 (`CS1109`) / non-static 클래스에 확장 (`CS1106`).**
- **정리:** 중첩 클래스는 소속을 명확히 하며 바깥의 `private`에 닿고, `partial`은 한 클래스를 여러 파일로 쪼개 합치며, 확장 메서드는 최상위 `static class` + 첫 매개변수 `this`로 기존 형식에 메서드를 덧붙인다.

---

#### 18. 구조체와 튜플 (`Structs & Tuples`) · *입문*
- **문제 / 동기:** 좌표(`Point`)를 `class`로 만들면 `slime.Position = hero.Position; slime.Position.X += 1;`을 했을 때 참조가 복사되어 용사의 위치까지 함께 바뀐다. 작은 값 묶음은 대입 시 값 전체가 복사되는 `struct`로, 일회성 묶음·다중 반환은 튜플(`tuple`)로 만든다.
- **핵심 원리 및 규칙:**
  - **`struct` (값 형식):**
    - `class` 대신 `struct`로 선언하며, 대입이나 메서드 인수로 넘길 때 필드 값 전체가 복사된다(`int`, `double`, `bool`, `char`, `Vector2`/`Vector3`도 `struct`). 단, `struct` 안에 `class` 필드가 있으면 그 필드는 참조만 복사된다.
    - 생성자를 직접 선언해도 `new Point()`(모든 필드 기본값)를 언제나 쓸 수 있고, `Point origin;`처럼 `new` 없이 선언한 뒤 모든 필드를 채워 쓸 수도 있다.
    - `null`을 담을 수 없고(필요 시 `Point?`), **상속할 수도 부모가 될 수도 없다**(자동 `sealed`). `object.ToString()` 오버라이드는 가능하다.
  - **`readonly struct`와 선택 기준:** 모든 필드가 `readonly`인 구조체(하나라도 빠지면 `CS8340`). 수정 대신 새 값을 만들어 돌려준다. .NET 설계 지침상 크기가 작고(대략 16바이트 미만) 값 하나처럼 쓰이며 불변인 데이터에 `struct`를 쓴다.
  - **튜플 (`(int Gold, int Exp)`):**
    - 별도 형식 선언 없이 값 몇 개를 묶고 메서드에서 여러 값을 대등하게 반환한다(`System.ValueTuple` 구조체).
    - 이름 없는 튜플은 `Item1`, `Item2`로 꺼내고, 이름 붙인 튜플도 `Item1`이 동작한다.
    - **분해(Deconstruction) & 교환:** `var (gold, exp) = GetReward(3);`, 버리기는 `_`, 값 교환은 `(a, b) = (b, a);`.
    - **튜플 패턴:** `(dx, dy) switch { (0, 0) => "멈춤", (> 0, 0) => "오른쪽으로", _ => "대각선으로" }`처럼 각 자리별 상수·관계 패턴을 적용한다.
- **대표 코드:**
```csharp
Point start = new Point(2, 3);
Point next = start;                // 값 전체 복사
next.X = 10;                       // start.X는 그대로 2

var (gold, exp) = GetReward(3);
(gold, exp) = (exp, gold);         // 임시 변수 없이 교환

(int Gold, int Exp) GetReward(int level) => (level * 10, level * 3);

string Describe(int dx, int dy) => (dx, dy) switch
{
    (0, 0) => "멈춤",
    (0, > 0) => "위로",
    (> 0, 0) => "오른쪽으로",
    _ => "대각선으로"
};

readonly struct Point
{
    public readonly int X, Y;
    public Point(int x, int y) { X = x; Y = y; }
    public override string ToString() => $"({X}, {Y})";
}
```
- **흔한 함정:**
  - **메서드에 넘긴 `struct` 수정:** 복사본만 바뀌므로 반환해 다시 대입하거나 `ref`로 넘겨야 한다.
  - **`readonly struct`에 비-readonly 필드 (`CS8340`) / 필드 기본값과 생성자 누락 (`CS8983`):** `struct`에서 `public int Count = 1;`처럼 필드 초기화를 하려면 명시적 생성자를 포함해야 한다.
  - **튜플 이름과 순서 혼동 (`CS8123` 경고):** `(int Gold, int Exp) r = (Exp: 5, Gold: 10);`은 이름이 아니라 **위치**대로 들어가서 `r.Gold`가 `5`가 된다.
- **정리:** 작고 복사되어야 하는 값 묶음은 `struct`(`readonly struct`), 형식 선언 없이 여러 값을 묶어 반환·분해·패턴 매칭할 때는 튜플을 쓴다.

---

### 1.6 인터페이스와 추상 클래스 (`Interfaces & Abstract Classes`)

#### 19. 인터페이스 (`Interfaces`) · *입문*
- **문제 / 동기:** 슬라임(`Monster` 자식), 나무통(`Barrel`), 문(`Door`)은 부모 클래스가 다르지만 모두 "피해를 입을 수 있다"는 공통 행동이 있다. 단일 상속 제약(`CS1721`) 때문에 상속으로는 묶을 수 없으므로, 메서드 모양만 적은 약속서 **`interface`**로 묶는다.
- **핵심 원리 및 규칙:**
  - **선언과 구현:** 관례상 이름은 `I`로 시작하고 `-able`을 붙인다(`IDamageable`). 멤버는 시그니처만 적고 `;`로 끝내며 기본이 `public`이다. **인스턴스 필드를 가질 수 없고(`CS0525`)**, `new IDamageable()`로 객체를 만들 수도 없다(`CS0144`).
  - 구현하는 클래스는 약속한 모든 멤버를 반드시 **`public`**으로 구현해야 한다(누락 시 `CS0535`, `public` 누락 시 `CS0737`).
  - **인터페이스 형식과 `is`:** `IDamageable` 변수/매개변수에는 구현 객체라면 무엇이든 담기며, 약속한 멤버만 보인다. `if (o is IDamageable d)`로 능력 보유 여부를 실행 중 검사한다.
  - **부모 클래스 + 다중 구현 + 인터페이스 상속:** 클래스는 부모를 하나만 두지만 인터페이스는 여러 개 구현할 수 있다. 부모 클래스를 반드시 **맨 앞**에 쓴다(`class Slime : Monster, IHealable` — 순서 위반 시 `CS1722`). 인터페이스끼리 상속(`interface IHealable : IDamageable`)하면 구현 클래스가 두 약속을 모두 구현해야 한다.
  - **기본 구현 메서드 (C# 8+):** 인터페이스 멤버에 몸통(`void Kill() { TakeDamage(9999); }`)을 줄 수 있다. 기존 구현 클래스를 깨뜨리지 않고 멤버를 추가할 때 쓰며, 클래스에 상속되는 것이 아니므로 **인터페이스 변수로만 호출할 수 있다**(`door.Kill()`은 `CS1061`, `((IDamageable)door).Kill()`은 가능).
- **대표 코드:**
```csharp
HitAll(10, new Slime(), new Barrel());

IDamageable target = new Door();
target.Kill(); // 기본 구현 메서드 호출 (Door 변수로는 호출 불가)

void HitAll(int damage, params IDamageable[] targets)
{
    foreach (IDamageable t in targets) t.TakeDamage(damage);
}

interface IDamageable
{
    void TakeDamage(int amount);
    void Kill() { TakeDamage(9999); } // 기본 구현 메서드
}

interface IInteractable { void Interact(); }

class Door : IDamageable, IInteractable
{
    public void TakeDamage(int amount) => Console.WriteLine($"문: {amount} 피해");
    public void Interact() => Console.WriteLine("문: 열렸다");
}
```
- **흔한 함정:**
  - **구현 빠뜨림 (`CS0535`) / `public` 빠짐 (`CS0737`).**
  - **인스턴스 필드 선언 (`CS0525`) / `new`로 생성 (`CS0144`).**
  - **부모 클래스보다 인터페이스 먼저 작성 (`CS1722`).**
  - **클래스 변수로 기본 구현 메서드 호출 (`CS1061`):** 기본 구현 및 명시적 구현 멤버는 인터페이스 형식 변수로만 보인다.
- **정리:** 인터페이스는 상속 계층을 가로지르는 "할 수 있다(can-do)" 약속서다. 다중 구현이 가능하며 모든 구현 멤버는 `public`이어야 하고, C# 8 기본 구현 메서드는 인터페이스 변수로만 호출한다.

---

#### 20. 추상 클래스 (`Abstract Classes`) · *입문*
- **문제 / 동기:** `Monster`처럼 분류일 뿐 실물이 없는 클래스가 `new Monster(...)`로 만들어지는 것을 막고, 자식 클래스(`Bat`)가 `Attack()` 오버라이딩을 깜빡했을 때 컴파일 단계에서 잡아내야 한다.
- **핵심 원리 및 규칙:**
  - **`abstract class`:** `new Monster(...)`를 막는다(`CS0144`). 대신 필드·`protected` 생성자(자식의 `: base(...)`만 호출)·일반 메서드·`virtual` 메서드를 가질 수 있는 "반쯤 지은 설계도"다. 변수/매개변수 형식(`params Monster[]`)으로는 그대로 쓴다.
  - **`abstract` 메서드:** 몸통 없이 `;`로 끝낸다(몸통을 두면 `CS0500`, 비추상 클래스에 두면 `CS0513`). 자동으로 `virtual`이며 모든 비추상 자식 클래스가 반드시 `override`해야 한다(누락 시 `CS0534`). 몸통이 없으므로 자식에서 `base.Attack()`으로 부를 수 없다(`CS0205`).
  - **템플릿 메서드 패턴:** 부모가 `public void TakeTurn()`에서 실행 순서를 고정하고 세부 단계(`protected abstract void Move();`)를 자식에게 위임하는 구조다(게임 루프 엔진의 `Run()` → `Input`/`Update`/`Render`).
  - **추상 클래스 vs 인터페이스 선택 기준:**

    | 비교 | 추상 클래스 | 인터페이스 |
    |---|---|---|
    | `new` 생성 | 불가 (`CS0144`) | 불가 (`CS0144`) |
    | 필드 / 생성자 | 가질 수 있음 (`protected` 생성자 등) | 인스턴스 필드(`CS0525`)·생성자(`CS0526`) 불가 |
    | 구현 코드 | 일반·`virtual` 메서드로 자유롭게 | 기본 구현 메서드(C# 8)로 일부 |
    | 다중 적용 | 부모는 하나만 | 여러 개 구현 가능 |
    | 의미 | "~이다" (`is-a`) + 공통 데이터/코드 | "~할 수 있다" (`can-do`) |

    둘은 `abstract class Monster : IDamageable`처럼 함께 쓸 수 있다.
- **대표 코드:**
```csharp
Monster slime = new Slime("슬라임");
slime.TakeTurn();

abstract class Monster : IDamageable
{
    public string Name;
    protected Monster(string name) { Name = name; }

    public void TakeTurn() // 템플릿 메서드: 부모가 순서를 정함
    {
        Move();
        Attack();
    }

    public void TakeDamage(int amount) { Console.WriteLine($"{Name}: -{amount}"); }
    protected abstract void Move();
    public abstract void Attack();
}

class Slime : Monster
{
    public Slime(string name) : base(name) { }
    protected override void Move() => Console.WriteLine("통통 튀어 온다");
    public override void Attack() => Console.WriteLine("점액 뿌리기!");
}
```
- **흔한 함정:**
  - **`new`로 추상 클래스 생성 (`CS0144`) / `abstract` 메서드 미구현 (`CS0534`).**
  - **`abstract` 메서드에 몸통 작성 (`CS0500`) / 일반 클래스에 `abstract` 선언 (`CS0513`).**
  - **`base.AbstractMethod()` 호출 (`CS0205`):** 몸통이 없으므로 호출 불가.
  - **재정의 시 접근 한정자 변경 (`CS0507`):** `protected abstract void Move()`를 `public override`로 바꿀 수 없다.
- **정리:** 추상 클래스는 같은 종류끼리 데이터와 공통 코드(템플릿 메서드 포함)를 물려주면서 미완성 메서드를 자식에게 강제(`CS0534`)할 때 쓰고, 서로 다른 종류에 같은 능력을 부여할 때는 인터페이스를 쓴다.

---

### 1.7 프로퍼티 (`Properties`)

#### 21. 프로퍼티 (`Properties`) · *입문*
- **문제 / 동기:** `public` 필드는 값 검증을 못 하고, `GetHp()`·`SetHp()` 메서드는 `hero.SetHp(hero.GetHp() - 30)`처럼 번거롭다. **프로퍼티(property)**는 밖에서는 `hero.Hp -= 30`처럼 필드처럼 읽고 쓰되, 안에서는 `get`/`set` 메서드로 값을 검증한다.
- **핵심 원리 및 규칙:**
  - **`get`·`set`과 `value`:** `get`은 읽을 때, `set`은 대입할 때 실행되며 `value`는 대입된 값을 가리킨다. `hero.Hp -= 30`은 `get`으로 읽은 뒤 계산한 값으로 `set`을 실행한다.
  - **자동 구현 프로퍼티:** 검사 로직이 없으면 `public string Name { get; set; } = "";`처럼 한 줄로 쓰면 컴파일러가 숨은 백킹 필드를 만든다. (C# 14/.NET 10부터는 `field` 키워드로 별도 필드 선언 없이 `set { field = Math.Clamp(value, 0, 999); }` 가능)
  - **접근자 조합:**
    - `public int Gold { get; set; }`: 누구나 읽기·쓰기.
    - `public int Level { get; private set; }`: 밖에서는 읽기만, 쓰기는 클래스 안에서만(`CS0272`).
    - `public string Name { get; }`: 생성자(또는 초기값)에서만 정하고 이후 읽기 전용.
  - **계산 프로퍼티:** `IsDead`나 `HpPercent`처럼 다른 값에서 도출되는 값은 필드로 따로 저장하지 않고 `get { return Hp <= 0; }`으로 매번 계산해 상태 불일치를 원천 차단한다.
  - **인터페이스와 추상 클래스의 프로퍼티:** 인터페이스에 `int Hp { get; }`을 적으면 숨은 필드가 없는 "읽을 수 있는 Hp" 약속이 되며, 구현 클래스는 `public` `get`(필요 시 `private set` 추가)을 제공한다. 추상 클래스의 `public abstract int Speed { get; }`은 자식이 `override`로 채운다.
- **대표 코드:**
```csharp
interface IDamageable
{
    int Hp { get; }
    bool IsDead { get; }
    void TakeDamage(int amount);
}

abstract class Monster : IDamageable
{
    public int Hp { get; private set; } = 30;
    public bool IsDead { get { return Hp <= 0; } }  // 계산 프로퍼티
    public abstract int Speed { get; }             // 추상 프로퍼티
    public void TakeDamage(int amount) => Hp = Math.Clamp(Hp - amount, 0, 30);
}

class Slime : Monster
{
    public override int Speed { get { return 2; } }
}
```
- **흔한 함정:**
  - **프로퍼티 안에서 자기 자신 참조 (무한 재귀 → `Stack overflow`):** `get { return Hp; }` 또는 `set { Hp = value; }`는 자기 자신을 무한 호출해 강제 종료된다 → 백킹 필드 `_hp`에 저장.
  - **클래스 내부에서 소문자 필드 직접 수정:** `_hp -= amount;`처럼 필드를 직접 건드리면 `set` 검증을 우회한다 → 내부에서도 `Hp -= amount;`.
  - **`out`/`ref`에 프로퍼티 전달 (`CS0206`):** 프로퍼티는 메서드로 동작하므로 변수처럼 주소를 넘길 수 없다 → 지역 변수로 받아 대입.
  - **`struct` 프로퍼티의 멤버 직접 수정 (`CS1612`):** `hero.Position.X = 5;`는 `get`이 돌려준 복사본의 X를 바꾸는 무의미한 코드라 컴파일러가 막는다 → 꺼내서 고친 뒤 다시 대입(`Point p = hero.Position; p.X = 5; hero.Position = p;`).
- **정리:** 프로퍼티는 필드 문법과 메서드 캡슐화를 결합한다. `private set`, 읽기 전용 `{ get; }`, 계산 프로퍼티를 적재적소에 쓰고, 내부 무한 재귀·`out` 전달 불가(`CS0206`)·`struct` 프로퍼티 수정 불가(`CS1612`)에 주의한다.

---

#### 22. 객체 초기자와 레코드 (`Object Initializers & Records`) · *입문*
- **문제 / 동기:** 생성자 인수가 많으면 순서 실수가 나도(둘 다 `int`인 가격과 재고) 컴파일러가 모르고, 선택 조합마다 생성자를 늘리기도 어렵다. 또한 상점 아이템 정의·보상처럼 "한 번 만들면 바뀌지 않고 내용으로 비교하는" 불변 데이터를 `class`로 짜면 수십 줄의 보일러플레이트가 필요하다.
- **핵심 원리 및 규칙:**
  - **객체 초기자 (`new 형식 { 프로퍼티 = 값 }`):** 생성자 실행 직후 중괄호 안의 프로퍼티를 이름 붙여 채운다(`set` 또는 `init` 접근자 필요).
  - **`init`과 `required`:**
    - `init`: 객체 초기자(와 생성자)에서만 값을 넣을 수 있고 이후에는 수정 불가(`CS8852`).
    - `required` (C# 11+): 객체 초기자에서 반드시 설정해야 하며 누락 시 `CS9035` 오류(생성자에서 값을 채워도 초기자에 빠지면 오류).
  - **`record` (`record ItemData(string Name, int Price);`):**
    - 참조 형식(`class`)이며 위치 매개변수를 보고 **생성자 · `init` 프로퍼티 · 값 기반 비교(`==`, `!=`, `Equals`, `GetHashCode`) · 읽기 좋은 `ToString()`**을 컴파일러가 자동 생성한다.
    - `class`의 `==`는 "같은 객체(참조)인가"를 비교하지만 `record`의 `==`는 **"내용(프로퍼티 값)이 같은가"**를 비교한다.
  - **`with` 식 (비파괴적 변이) & 얕은 복사 주의:** `var sale = potion with { Price = 40 };`처럼 일부만 바꾼 새 레코드 복사본을 만든다. 단 `with`는 **얕은 복사**이므로 내부에 가변 `class` 객체(`Inventory Bag`)가 있으면 참조가 공유된다.
  - **`record struct` & 무명 형식:**
    - `record struct Pos(int X, int Y);`: 값 복사 + 값 기반 비교 + `ToString()`을 갖는 값 형식 레코드. 기본 프로퍼티는 `set`이라 수정 가능하며, `readonly record struct`로 선언하면 `init`으로 고정된다.
    - **무명 형식 (`new { Name = "철검", Sold = 7 }`):** 이름 없는 임시 묶음으로 `var`로만 받는다. 프로퍼티는 읽기 전용(`CS0200`), `Equals`는 내용 비교지만 `==`는 참조 비교이며 메서드 시그니처로 쓸 수 없다.
- **대표 코드:**
```csharp
Item sword = new Item { Name = "철검", Price = 300, Weight = 5 };

ItemData potion = new ItemData("포션", 50);
ItemData same = new ItemData("포션", 50);
ItemData sale = potion with { Price = 40 };
Console.WriteLine(potion == same);          // True (내용 비교)

Pos a = new Pos(1, 2);
Pos b = a;
b.X = 5;                                    // a.X는 그대로 1

var best = new { Name = "철검", Sold = 7 };  // 무명 형식

class Item
{
    public required string Name { get; init; }
    public int Price { get; init; }
    public int Weight { get; init; } = 1;
}

record ItemData(string Name, int Price);
record struct Pos(int X, int Y);
```
- **흔한 함정:**
  - **`init` 프로퍼티를 나중에 변경 (`CS8852`):** 변경이 필요하면 `with`나 새 객체 생성, 자주 바뀐다면 `set` 사용.
  - **`required` 멤버 누락 (`CS9035`):** 생성자로 채우는 값이라면 `required`를 빼는 편이 낫다.
  - **레코드 안의 가변 `class` 공유:** `with`가 얕은 복사라 내부 객체까지 수정될 수 있다 → 내부도 `record`/불변으로 만들거나 `with` 안에서 새 객체 생성.
  - **무명 형식의 `==` 비교와 수정 시도 (`CS0200`):** 읽기 전용이며 내용 비교는 `Equals` 사용.
  - **일반 `class`에 `with` 사용 (`CS8858`):** `with`는 `record`, `struct`, 무명 형식에만 쓸 수 있다.
- **정리:** 객체 초기자와 `init`/`required`는 안전한 생성 시점 초기화를 보장하고, `record`는 값 기반 동등성과 `with` 복사본을 한 줄로 제공한다.

---

### 1.8 배열과 인덱서 (`Arrays & Indexers`)

#### 23. 배열 (`Arrays`) · *입문*
- **문제 / 동기:** 슬라임 10마리의 HP를 변수 10개로 두면 코드가 늘어나고 `for`로 돌 수 없다. 같은 형식의 값을 정해진 개수만큼 연속으로 담고 0부터 시작하는 인덱스로 다루는 **배열(Array)**을 쓴다.
- **핵심 원리 및 규칙:**
  - **선언과 초기화:** `int[] hp = new int[5];`는 기본값(0, `false`, `null`)으로 채운다. 초기화 문법은 `new int[3] { 30, 50, 80 }`, `new int[] { ... }`, `{ ... }`(`var`와 함께 불가), 그리고 C# 12 컬렉션 식 `[30, 50, 80]`이 있다. 배열은 `System.Array`에서 파생된 **참조 형식**이다.
  - **문자열 ↔ 배열 & `System.Array` 메서드:**
    - `"슬라임,고블린".Split(',')` → `string[]`, `string.Join(", ", arr)` → `string`.
    - `Array.Sort(arr)`, `Array.Reverse(arr)`, `Array.IndexOf(arr, val)`(없으면 `-1`), `Array.Resize(ref arr, newSize)`(새 배열 생성 후 복사), `Array.Clear(arr)`, `Array.Copy(src, dst, len)`.
  - **인덱스와 범위 (C# 8+):**
    - `^1`: 끝에서 첫 번째 요소(`Length - 1`). `^0`은 끝 바로 뒤이므로 읽으면 예외.
    - `시작..끝`: 시작 칸 포함, **끝 칸 제외**(`..3`은 0,1,2 / `1..^1`은 양 끝 제외). 배열에 범위를 적용하면 **복사된 새 배열**이 만들어진다.
  - **2차원 배열 (`int[,]`) vs 가변 배열 (`int[][]`):**
    - `int[,] map = new int[3, 5];`: 행×열 직사각형 격자. `map[r, c]`, 행 수는 `GetLength(0)`, 열 수는 `GetLength(1)`, `Length`는 전체 칸 수.
    - `string[][] waves = new string[3][];`: 배열의 배열. 줄마다 길이가 다를 때 쓰며 바깥 칸의 초기값은 `null`이다(`new string[3][2]`처럼 안쪽 크기 동시 지정 불가 `CS0178`).
- **대표 코드:**
```csharp
int[] scores = { 1200, 860, 2400, 450, 1500 };
Array.Sort(scores);
Array.Reverse(scores);
int[] top3 = scores[..3];               // 새 배열 복사본
int last = scores[^1];                  // 마지막 요소

int[,] map =
{
    { 1, 1, 1 },
    { 1, 0, 2 },
};
for (int r = 0; r < map.GetLength(0); r++)
    for (int c = 0; c < map.GetLength(1); c++)
        Console.Write(map[r, c]);

string[][] waves = new string[2][];
waves[0] = new string[] { "슬라임", "슬라임" };
waves[1] = new string[] { "고블린" };
```
- **흔한 함정:**
  - **범위 밖 인덱스 (`IndexOutOfRangeException`):** `i <= hp.Length`나 `hp[^0]` 접근 시 실행 중 예외.
  - **`b = a`를 복사로 착각:** 배열은 참조 형식이므로 `int[] backup = scores;` 후 `Array.Sort(backup)`하면 `scores`도 정렬된다 → `scores[..]` 또는 `(int[])scores.Clone()`.
  - **초기화 개수 불일치 (`CS0847`):** `new int[3] { 30, 50 }`은 0으로 채워 주지 않고 오류.
  - **2차원에 `[r][c]` 사용 (`CS0022`):** `[,]`는 `map[1, 2]`, `[][]`는 `waves[1][2]`.
  - **배열 그대로 `Console.WriteLine(scores)`:** 내용 대신 `System.Int32[]` 형식 이름이 출력됨 → `string.Join(", ", scores)`.
- **정리:** 배열은 고정 길이의 참조 형식으로 0부터 `Length - 1`까지 접근하며, `^`와 `..`로 끝 인덱스와 부분 복사 배열을 만든다. 균일한 격자는 `[,]`, 행마다 길이가 다르면 `[][]`를 쓴다.

#### 24. 인덱서와 foreach (`Indexers & Iterators`) · *입문*
- **문제 / 동기:** 인벤토리 내부 배열을 `private`으로 감추면 외부에서 `inv[1]` 문법과 `foreach` 순회를 쓸 수 없다. **인덱서(`this[]`)**로 배열처럼 읽고 쓰며 범위를 검증하고, **`IEnumerable`/`IEnumerator`** 또는 `yield return`으로 `foreach` 순회를 지원한다.
- **핵심 원리 및 규칙:**
  - **인덱서 (`this[]`):** 이름이 `this`이고 매개변수를 `[ ]` 안에 적는 특별한 프로퍼티다(`public string this[int index] { get { ... } set { ... } }`). 대입된 값은 `value`로 들어오며, `get` 안에서 `Count` 기준으로 범위를 검사해 아직 비어 있는 배열 칸의 `null`이 새어 나가지 않게 막는다.
  - **인덱서 변형:** 매개변수 형식이 다르면 오버로딩할 수 있고(`this[string name]`), `set`을 빼면 읽기 전용이 된다. `Count`(또는 `Length`) 프로퍼티와 `int` 인덱서가 있으면 C# 8의 `inv[^1]`을 `inv[Count - 1]`로 자동 변환해 준다.
  - **`foreach`의 원리 (`IEnumerable` & `IEnumerator`):**
    - `foreach`는 `GetEnumerator()`로 얻은 `IEnumerator`("손가락")에 `MoveNext()`를 먼저 호출해 다음 칸으로 옮긴 뒤 `Current`(`object`)를 읽는다. 따라서 직접 구현 시 초기 `_position`은 첫 칸 앞인 `-1`이어야 한다(`0`이면 첫 항목이 빠짐).
    - `GetEnumerator()` 호출마다 새 `Enumerator` 객체를 반환해야 중첩 `foreach`에서 위치가 섞이지 않는다. 비일반화 인터페이스는 맨 위에 `using System.Collections;`가 필요하다.
  - **반복기 (`yield return` / `yield break`):** 반환 형식이 `IEnumerable` 또는 `IEnumerator`(또는 일반화 버전)인 메서드에서 `yield return 값;`을 쓰면 컴파일러가 상태 기억 클래스를 자동 생성한다. 처음 `MoveNext()`가 불릴 때 비로소 실행되며 값을 하나 내주고 멈췄다가 다음 `MoveNext()`에서 이어서 실행된다. `yield break;`는 반복을 즉시 끝낸다.
- **대표 코드:**
```csharp
using System.Collections;

Inventory inv = new Inventory();
inv.Add("포션");
inv.Add("철검");
inv[1] = "강철검";
Console.WriteLine(inv[^1]);      // "강철검"
Console.WriteLine(inv[7]);       // "(빈 칸)"

foreach (string item in inv)
    Console.WriteLine($"- {item}");

class Inventory : IEnumerable
{
    private string[] _items = new string[8];
    public int Count { get; private set; }
    public void Add(string item) { _items[Count] = item; Count++; }

    public string this[int index]
    {
        get => InRange(index) ? _items[index] : "(빈 칸)";
        set { if (InRange(index)) _items[index] = value; }
    }

    private bool InRange(int i) => i >= 0 && i < Count;

    public IEnumerator GetEnumerator()
    {
        for (int i = 0; i < Count; i++)
            yield return _items[i];
    }
}
```
- **흔한 함정:**
  - **`GetEnumerator` 없음 (`CS1579`):** `foreach` 대상 클래스에 `public GetEnumerator()`가 없으면 오류.
  - **`using System.Collections;` 누락 (`CS0305`):** 암시적 using에는 `System.Collections.Generic`만 있어 컴파일러가 `IEnumerable<T>`를 찾고 형식 인수 1개가 필요하다는 오류를 낸다. `using`을 최상위 문보다 아래에 두면 `CS1529`.
  - **`yield` 메서드 반환 형식이 배열 (`CS1624`):** `string[] Names() { yield return ...; }` 불가 → `IEnumerable`.
  - **읽기 전용 인덱서에 대입 (`CS0200`):** `set` 없으면 대입 불가.
  - **배열 길이만 믿고 `Count` 검사 누락 (`NullReferenceException`):** 빈 슬롯 `inv[5]`에서 `null`이 나와 `.Length` 접근 시 예외.
- **정리:** `public 형식 this[int index]`로 캡슐화와 배열 문법을 함께 얻고, `IEnumerable`과 `yield return`으로 `foreach` 순회를 간결하게 구현한다.

---

### 1.9 일반화 프로그래밍 (`Generic Programming`)

#### 25. 일반화 메서드와 클래스 (`Generic Methods & Classes`) · *중급*
- **문제 / 동기:** `ArrayList` 등 비일반화 컬렉션은 모든 칸이 `object`라 아무 형식이나 들어가고 꺼낼 때 캐스팅해야 하며(`InvalidCastException` 위험, `CS8605` 경고), 값 형식을 넣을 때마다 힙에 상자를 할당하는 **박싱(boxing)**이 발생한다. 형식마다 클래스를 복사하는 대신 형식을 매개변수(`<T>`)로 받아 코드 한 벌로 컴파일 타임 형식 안전과 무박싱 성능을 모두 얻는다.
- **핵심 원리 및 규칙:**
  - **`object`와 박싱·언박싱:** 값 형식을 `object` 변수에 담으면 힙에 새 상자를 만들어 값을 복사(**박싱**)하고, 꺼낼 때는 정확히 원래 형식으로 캐스팅(**언박싱**)해야 한다(`object o = 30; long wide = (long)o;`는 실행 중 `InvalidCastException`). 비일반화 짝과 일반화 짝: `ArrayList` ↔ `List<T>`, `Queue` ↔ `Queue<T>`, `Stack` ↔ `Stack<T>`, `Hashtable` ↔ `Dictionary<K, V>`.
  - **일반화 메서드 (`Swap<T>`):** 메서드 이름 뒤에 `<T>`를 붙이고 본문에서 `T`를 형식처럼 쓴다. 호출 시 인수로 `T`가 추론되면 `<형식>` 생략 가능하며, 두 인수의 형식이 다르면 추론 실패(`CS0411`)가 난다.
  - **일반화 클래스 (`Bag<T>`):** `class Bag<T>`로 선언하면 `Bag<int>`와 `Bag<string>`은 서로 다른 형식이 되며, 잘못된 형식을 넣으면 컴파일 오류(`CS1503`)로 막힌다. 내부 배열은 진짜 `int[]`이므로 박싱이 없다.
  - **`where` 형식 제약:** 제약 없는 `T`는 `object` 멤버만 쓸 수 있다(`CS1061`).
    - 순서 규칙: `class`·`struct` 제약은 맨 앞(`CS0449`), 부모 클래스·인터페이스, `new()` 제약은 반드시 **맨 뒤**(`CS0401`).
    - 주요 제약: `struct`(값 형식), `class`(참조 형식), `new()`(public 기본 생성자 있음 → `new T()`, 없으면 `CS0304`), 특정 클래스(`Monster`), 인터페이스(`IDamageable`), 다른 형식 매개변수(`U`).
- **대표 코드:**
```csharp
int x = 1, y = 2;
Swap(ref x, ref y);                         // T = int 추론

Bag<string> loot = new Bag<string>();
loot.Add("포션");
Slime[] slimes = { Spawn<Slime>() };

void Swap<T>(ref T left, ref T right) { T temp = left; left = right; right = temp; }

T Spawn<T>() where T : Monster, new()
{
    T m = new T();                          // new() 제약 덕분
    return m;
}

class Bag<T>
{
    private T[] _items = new T[4];
    public int Count { get; private set; }
    public void Add(T item)
    {
        if (Count == _items.Length) Array.Resize(ref _items, Count * 2);
        _items[Count++] = item;
    }
    public T this[int index] => _items[index];
}
```
- **흔한 함정:**
  - **제약 없이 `T` 멤버 호출 (`CS1061`) / `new()` 없이 `new T()` 호출 (`CS0304`).**
  - **형식 추론 실패 (`CS0411`):** `Swap(ref intVar, ref strVar)`처럼 한 `T`에 서로 다른 형식을 넘기면 오류.
  - **제약 순서 위반 (`CS0401`, `CS0449`):** `where T : new(), Monster` 불가 → `where T : Monster, new()`.
  - **형식 인수 빠뜨림 (`CS0305`):** `Bag loot = new Bag();` 불가 → `Bag<string>`.
- **정리:** 제네릭 `<T>`는 박싱과 캐스팅 예외 없이 코드 한 벌을 재사용하고, `where` 제약(`class`/`struct` → 기반/인터페이스 → `new()`)으로 `T`가 보장해야 할 능력을 컴파일러에게 알린다.

---

#### 26. 일반화 컬렉션 (`Generic Collections`) · *중급*
- **문제 / 동기:** 배열은 크기가 고정되어 적의 등장·퇴장, 턴 순서, 되돌리기 스택, ID 기반 조회처럼 크기가 변하거나 특수한 꺼내기 순서·검색이 필요한 게임 데이터에 맞지 않는다. `System.Collections.Generic`의 표준 컬렉션과 `IEnumerable<T>` 구현을 사용한다.
- **핵심 원리 및 규칙:**
  - **`List<T>` (`Count` vs `Capacity`):** 동적 배열. `Add`, `Insert`, `Remove`, `RemoveAt`, `Contains`, `IndexOf`, 인덱서(`list[i]`)를 제공한다. 내부 배열이 꽉 차면 용량(`Capacity`)을 2배로 늘린 새 배열로 복사한다(0 → 4 → 8 → 16 → 32). 개수를 미리 알면 `new List<int>(20)`으로 초기 용량을 잡아 복사를 피한다. 인덱스는 `Capacity`가 아니라 **`Count` 미만**까지만 유효하다.
  - **`Queue<T>` (선입선출, FIFO):** `Enqueue`, `Dequeue`, `Peek`, 안전한 `TryDequeue(out ...)`. 턴 순서·이벤트 대기열에 적합하다.
  - **`Stack<T>` (후입선출, LIFO):** `Push`, `Pop`, `Peek`, 안전한 `TryPop(out ...)`. 되돌리기(Undo)·UI 창 닫기에 적합하다.
  - **`Dictionary<TKey, TValue>` (해시 기반 키 조회):**
    - `dict[key] = value`: 없으면 추가, 있으면 덮어쓰기.
    - `dict.Add(key, value)`: 이미 키가 있으면 `ArgumentException`(`TryAdd`는 안전).
    - `dict[없는키]`: `KeyNotFoundException` → 조회에는 **`TryGetValue(key, out value)`** 사용.
    - `foreach (var (name, price) in prices)`로 `KeyValuePair` 분해 순회(순서는 보장되지 않음).
  - **`IEnumerable<T>` 구현:** `IEnumerable<T>`는 비일반화 `IEnumerable`을 상속하므로 `public IEnumerator<T> GetEnumerator()`와 명시적 구현 `IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();` 둘을 모두 구현해야 한다(누락 시 `CS0738`, `using System.Collections;` 필요).
- **대표 코드:**
```csharp
List<string> enemies = new List<string> { "슬라임", "고블린" };
enemies.Add("오크");
enemies.Insert(0, "박쥐");
enemies.Remove("고블린");

Queue<string> turns = new Queue<string>();
turns.Enqueue("용사");
if (turns.TryDequeue(out string? actor)) Console.WriteLine(actor);

Stack<string> windows = new Stack<string>();
windows.Push("인벤토리");
if (windows.TryPop(out string? closed)) Console.WriteLine(closed);

Dictionary<string, int> exp = new Dictionary<string, int> { ["슬라임"] = 5, ["오크"] = 20 };
exp["박쥐"] = 3;
if (exp.TryGetValue("오크", out int point)) Console.WriteLine(point);
```
- **흔한 함정:**
  - **`foreach` 도중 `Remove`/`Add` (`InvalidOperationException`):** 순회 중 개수를 바꾸면 다음 `MoveNext`에서 멈춘다 → 뒤에서부터 역순 `for`로 `RemoveAt(i)` 하거나 `RemoveAll` 사용.
  - **없는 키 인덱서 읽기 (`KeyNotFoundException`):** `TryGetValue`로 한 번에 확인 및 꺼내기.
  - **중복 키 `Add` (`ArgumentException`):** 덮어쓰기는 `[키] = 값`, 첫 삽입만 원하면 `TryAdd`.
  - **빈 `Queue`/`Stack`에서 `Dequeue`/`Pop` (`InvalidOperationException`):** `Count > 0` 확인 또는 `TryDequeue`/`TryPop`.
  - **`Capacity`를 `Count`로 착각 (`ArgumentOutOfRangeException`):** `new List<int>(10)` 직후 `hp[3] = 50;` 불가.
- **정리:** 가변 목록은 `List<T>`, 순서 대기열은 `Queue<T>`, 되돌리기/창 관리는 `Stack<T>`, 키 검색은 `Dictionary<TKey, TValue>`(`TryGetValue`)를 고르고, 내 컬렉션에는 `IEnumerable<T>`를 구현해 표준 도구와 연결한다.

---

### 1.10 예외 처리 (`Exception Handling`)

#### 27. 예외와 try·catch (`Exceptions & try-catch`) · *중급*
- **문제 / 동기:** 손상된 세이브 슬롯 하나 때문에 `int.Parse`가 실패하여 게임 전체가 종료되면 안 된다. 실패할 수 있는 작업을 감싸 복구하고, 불가능한 요청은 직접 예외를 던지며, 무슨 일이 있어도 정리 작업이 실행되게 만든다.
- **핵심 원리 및 규칙:**
  - **`try` · `catch`와 콜 스택 되감기 (Stack Unwinding):** `try` 블록 안에서 예외가 발생하면 남은 줄을 건너뛰고 호출 스택을 거슬러 올라가며(지나간 메서드의 나머지 줄도 건너뜀) 형식이 일치하는 첫 `catch` 블록으로 이동한다. `catch`가 끝나면 `try·catch` 다음 줄부터 정상 진행되어 프로그램이 종료되지 않는다.
  - **다중 `catch`와 `Exception` 계층:** 모든 예외는 `System.Exception`을 상속한다. `catch`는 위에서부터 검사해 처음 맞는 하나만 실행하므로 **구체적인 예외(`FormatException`, `OverflowException`)를 위에, 넓은 `Exception`을 아래에** 두어야 한다(반대면 `CS0160`).
  - **`Exception` 객체 정보:** `GetType().Name`(형식 이름), `Message`(설명), `StackTrace`(발생 지점부터 잡힌 곳까지 호출 경로), `ToString()`(전체 요약).
  - **`throw` 문과 `throw` 식:**
    - 문: `throw new InvalidOperationException("가방이 가득 찼다");` (`nameof(index)`로 매개변수 오타 방지).
    - 식: `값 ?? throw new ...`, `조건 ? 값 : throw new ...`, `switch` 식 `_ => throw new ...`처럼 값이 들어갈 자리에 쓴다(`var x = throw ...;`처럼 홀로 쓰면 `CS8115`).
  - **`finally`:** 정상 종료, 조기 `return`, 예외 전파(바깥 `catch`로 갈 때 포함) 어느 경로로 `try`를 떠나든 실행된다(로딩 화면 끄기, 닫기 등). `finally` 안에서 `return`은 불가(`CS0157`). 단, 아무도 잡지 않아 프로세스가 비정상 종료될 때는 실행이 보장되지 않는다.
- **대표 코드:**
```csharp
try
{
    int level = Save.ParseLevel("12a");
}
catch (FormatException e)
{
    Console.WriteLine($"숫자가 아님: {e.Message}");
}
catch (Exception)
{
    Console.WriteLine("기타 오류");
}
finally
{
    Console.WriteLine("로딩 화면 끄기");
}

static class Save
{
    public static int ParseLevel(string text)
    {
        int level = int.Parse(text ?? throw new ArgumentNullException(nameof(text)));
        if (level < 1) throw new ArgumentOutOfRangeException(nameof(text), "레벨은 1 이상");
        return level;
    }
}
```
- **흔한 함정:**
  - **`catch (Exception)`을 위에 배치 (`CS0160`):** 아래 `catch`가 도달 불가.
  - **`try` 블록 안 변수 외부 접근 (`CS0103` / `CS0165`):** `try` 앞에서 기본값으로 초기화해야 한다.
  - **빈 `catch { }`로 예외 삼키기:** 오류를 숨겨 나중에 원인 불명 버그가 된다 → 대처 가능한 형식만 잡고 최소한 로그를 남긴다.
  - **`throw` 문법 오류 (`CS0029` / `CS1955`):** `throw "문자열";`이나 `new` 빠진 `throw InvalidOperationException(...);` 불가.
- **정리:** `try·catch`는 콜 스택을 타고 올라온 `Exception`을 구체적 → 일반적 순서로 잡아 복구하고, `throw`로 불가능한 계약을 알리며, `finally`로 이탈 경로와 무관한 정리를 보장한다.

---

#### 28. 사용자 정의 예외와 예외 필터 (`Custom Exceptions & Exception Filters`) · *중급*
- **문제 / 동기:** `FormatException`만 받아서는 몇 번 세이브 슬롯이 손상됐는지 알 수 없다. 게임 정보를 담은 전용 예외 클래스를 만들고, `when`으로 조건부 포착하며, 재전파 시 스택 추적을 지우지 않는 법과 예외 vs `Try` 패턴 선택 기준을 익힌다.
- **핵심 원리 및 규칙:**
  - **사용자 정의 예외:** `Exception` 또는 가장 가까운 내장 예외(`InvalidOperationException` 등)를 상속하며 이름은 `...Exception`으로 끝낸다. `.NET` 생성자 관례 3종: 기본 생성자, `(string message) : base(message)`, `(string message, Exception inner) : base(message, inner)`. 게임 고유 정보(`public int Slot { get; }`)는 읽기 전용 프로퍼티로 싣는다.
  - **예외 필터 (`when`):** `catch (SaveSlotException e) when (e.Slot == 0)` — 형식과 조건이 모두 맞을 때만 잡는다. 조건이 거짓이면 콜 스택을 풀지 않은 채 다음 `catch`나 상위 호출자로 통과한다.
  - **다시 던지기 (`throw;` vs `throw e;` vs 감싸기):**
    - `throw;`: 받은 예외와 원래 `StackTrace`(예: `int.Parse`)를 그대로 유지한 채 다시 던진다.
    - `throw e;` (`CA2200` 경고): `StackTrace`가 현재 줄부터 새로 시작되어 원래 발생 위치 정보가 지워진다!
    - `throw new SaveSlotException(slot, "숫자가 아님", e);`: 문맥 정보를 새 예외로 감싸면서 원래 예외를 `e.InnerException`에 보존한다.
  - **예외 vs `Try` 패턴:** 예외 던지기·잡기는 `TryParse` 실패보다 수백 배(예: ~2µs vs ~5ns) 비싸다.
    - **자주 실패하는 정상 흐름** (사용자 입력 파싱, 딕셔너리 조회, 매 프레임 `Update`): `TryParse`, `TryGetValue` 등 `Try` 패턴.
    - **드문 사고·복구 불가·계약 위반** (세이브 손상, 잘못된 인덱스, `null` 인수): 예외 사용.
- **대표 코드:**
```csharp
try
{
    int level = SaveLoader.Load(0, "abc");
}
catch (SaveSlotException e) when (e.Slot == 0)
{
    Console.WriteLine($"자동 저장 손상(원인 {e.InnerException?.GetType().Name}) → 새로 만듦");
}

static class SaveLoader
{
    public static int Load(int slot, string text)
    {
        try { return int.Parse(text); }
        catch (FormatException e)
        {
            throw new SaveSlotException(slot, "숫자가 아님", e);
        }
        catch (OverflowException)
        {
            Console.WriteLine($"[로그] 슬롯 {slot} 범위 초과");
            throw; // 원래 StackTrace 보존
        }
    }
}

class SaveSlotException : Exception
{
    public int Slot { get; }
    public SaveSlotException(int slot, string message, Exception inner)
        : base(message, inner) => Slot = slot;
}
```
- **흔한 함정:**
  - **`throw e;` 사용 (`CA2200`):** 스택 추적 출처가 덮어씌워진다 → `throw;`.
  - **`: base(message)` 누락:** `e.Message`가 기본 문구로 대체된다.
  - **`: Exception` 상속 누락 (`CS0029` / `CS0155`):** 던지거나 잡는 대상은 반드시 `Exception` 파생 형식이어야 한다.
  - **빈번한 입력 실패를 `try·catch`로 흐름 제어:** 성능 저하와 디버거 예외 폭주 → `Try` 패턴으로 전환.
- **정리:** 게임 맥락을 실은 `Exception` 파생 클래스와 `when` 필터, 스택을 지키는 `throw;`·`InnerException`을 활용하되, 흔한 실패와 매 프레임 경로에서는 `Try` 패턴을 쓴다.

---

### 1.11 대리자와 이벤트 (`Delegates & Events`)

#### 29. 대리자 (`Delegates`) · *중급*
- **문제 / 동기:** 치명타/방어 피해 계산이나 점수순/이름순 정렬처럼 전체 골격은 같은데 **바뀌는 한 조각(메서드)**만 갈아 끼우고 싶을 때, 메서드를 값처럼 변수에 담고 인수로 넘길 수 있는 **대리자(delegate)**를 사용한다.
- **핵심 원리 및 규칙:**
  - **선언과 호출:** `delegate int DamageRule(int atk);`처럼 시그니처를 정의한다(형식 선언이므로 최상위 문 아래에 배치). 반환 형식과 매개변수 형식·순서가 같다면 어떤 이름의 메서드든 괄호 없이 담아(`DamageRule rule = Critical;`) `rule(10)` 또는 `rule.Invoke(10)`로 호출한다.
  - **콜백(Callback)과 일반화 대리자:** `BubbleSort<T>(T[] items, Compare<T> compare)`처럼 동작을 넘겨받아 필요할 때 다시 호출한다. `.NET`에는 `Comparison<T>`, `Func`, `Action` 등이 미리 정의되어 있다.
  - **대리자 체인 (`+=`, `-=`):** 여러 메서드를 이어 붙여 호출 시 등록 순서대로 모두 실행한다. 모두 `-=`로 빼면 대리자는 `null`이 되므로 `onHit?.Invoke("고블린")`처럼 호출한다. 반환값이 있는 체인은 앞 반환값은 버려지고 **마지막 메서드의 반환값만** 돌아온다.
  - **익명 메서드:** `delegate (string target) { ... };` 형태로 이름 없이 즉석 생성한다. 단, `-=`로 나중에 떼어 내야 한다면 변수에 담아 두어야 한다.
- **대표 코드:**
```csharp
HitEffect? onHit = Flash;
onHit += Shake;
HitEffect log = delegate (string t) { Console.WriteLine($"[로그] {t}"); };
onHit += log;
onHit -= Shake;
onHit?.Invoke("슬라임");   // Flash → log 순서로 실행

void Flash(string t) => Console.WriteLine($"{t}: 번쩍");
void Shake(string t) => Console.WriteLine($"{t}: 흔들림");

delegate void HitEffect(string target);
delegate int Compare<T>(T a, T b);
```
- **흔한 함정:**
  - **매개변수 불일치 (`CS0123`) / 반환 형식 불일치 (`CS0407`).**
  - **메서드 담을 때 괄호 붙임 (`CS0029`):** `DamageRule rule = Critical(10);`은 호출 결과를 대입하려는 오류 → `Critical`.
  - **빈 대리자(`null`) 직접 호출 (`CS8602` → `NullReferenceException`):** `onHit?.Invoke(...)` 사용.
  - **`+=` 대신 `=` 덮어쓰기:** 기존 체인이 통째로 지워지고 마지막 것만 남는다.
- **정리:** `delegate`는 메서드의 시그니처를 형식으로 만든 것으로, 콜백 전달과 `+=`/`-=` 멀티캐스트 체인을 가능하게 한다.

---

#### 30. 이벤트 (`Events`) · *중급*
- **문제 / 동기:** `Player`가 쓰러질 때 HUD·사운드·업적을 직접 호출하면 시스템이 늘 때마다 `Player`를 고쳐야 한다. `public` 대리자 필드로 열면 외부에서 `=`로 남의 구독을 지우거나 가짜 알림을 임의로 호출할 수 있다. `event` 키워드로 외부에는 **구독(`+=`)과 해제(`-=`)만** 허용한다.
- **핵심 원리 및 규칙:**
  - **`event` vs 대리자 필드:** 클래스 바깥에서 `hero.Died = ...` 대입이나 `hero.Died(...)` 직접 호출을 하면 **`CS0070`** 컴파일 오류가 난다. 발행(`Died?.Invoke(...)`)은 오직 선언한 클래스 내부에서만 할 수 있다.
  - **.NET 표준 관례:**
    - 대리자를 따로 선언하지 않고 `EventHandler` 또는 `EventHandler<TEventArgs>` 사용.
    - 이벤트 정보 클래스는 `EventArgs`를 상속(`class DamagedEventArgs : EventArgs`, `record`는 클래스 `EventArgs` 상속 불가 `CS8864`), 프로퍼티는 `init`.
    - 구독 메서드 모양은 `(object? sender, TEventArgs e)` (`sender`는 `is Player p`로 확인).
    - 발행용 `protected virtual void OnDamaged(DamagedEventArgs e) => Damaged?.Invoke(this, e);`를 두어 자식이 확장할 수 있게 한다.
  - **구독 해제 누락과 메모리 누수:** 발행자가 살아 있는 동안 구독 목록이 구독자 객체 참조를 붙잡는다. 목록에서 적을 지워도 `-=`로 구독을 해제하지 않으면 계속 호출되고 GC에 회수되지 않는다(생성/활성화 시 `+=`, 처치/비활성화 시 `-=` 짝 맞추기).
- **대표 코드:**
```csharp
Player hero = new Player("용사", 50);
Hud hud = new Hud();
hero.Damaged += hud.ShowDamage;
hero.TakeDamage(20);
hero.Damaged -= hud.ShowDamage;

class DamagedEventArgs : EventArgs
{
    public int Amount { get; init; }
    public int HpLeft { get; init; }
}

class Player
{
    public string Name { get; }
    public int Hp { get; private set; }
    public event EventHandler<DamagedEventArgs>? Damaged;
    public Player(string name, int hp) { Name = name; Hp = hp; }

    public void TakeDamage(int amount)
    {
        Hp = Math.Max(Hp - amount, 0);
        OnDamaged(new DamagedEventArgs { Amount = amount, HpLeft = Hp });
    }
    protected virtual void OnDamaged(DamagedEventArgs e) => Damaged?.Invoke(this, e);
}

class Hud
{
    public void ShowDamage(object? sender, DamagedEventArgs e)
    {
        if (sender is Player p) Console.WriteLine($"[HUD] {p.Name} -{e.Amount} → {e.HpLeft}");
    }
}
```
- **흔한 함정:**
  - **외부에서 이벤트 직접 발행/대입 (`CS0070`):** 발행은 내부 메서드에서만.
  - **`?` 누락 (`CS8618` 경고):** 구독자 없을 때 `null`이므로 `event EventHandler?`로 선언.
  - **`?.` 없이 직접 호출 (`CS8602` → `NullReferenceException`):** 반드시 `?.Invoke(...)`.
  - **구독 시그니처 불일치 (`CS0123`) / 괄호 붙여 구독 (`CS7036`, `CS0029`):** `hero.Died += hud.Show;`처럼 메서드 이름만 전달.
- **정리:** `event`는 외부 직접 호출과 덮어쓰기를 막는(`CS0070`) 발행-구독 장치이며, `EventHandler<T>` 관례와 생성·소멸 시 `+=`/`-=` 짝 맞추기가 필수다.

---

### 1.12 람다식 & LINQ

#### 31. 람다식 (`Lambda Expressions`) · *중급*
- **문제 / 동기:** `atk * 2` 한 줄짜리 규칙을 위해 매번 명명된 메서드를 만들거나 긴 `delegate (int atk) { return atk * 2; }` 익명 메서드를 쓰는 대신, 컴파일러의 형식 추론을 활용해 `atk => atk * 2`로 간결하게 작성한다.
- **핵심 원리 및 규칙:**
  - **식 형식 vs 문 형식 람다:**
    - 식 람다: `atk => atk * 2`, `(a, b) => b.CompareTo(a)`(매개변수 2개 이상이면 괄호 필수, 0개면 `()`).
    - 문 람다: `atk => { int d = atk + 3; return d; }` (여러 문장일 때 중괄호와 `return` 필요).
  - **`Func`와 `Action`:** 대리자를 직접 선언하지 않고 쓰는 .NET 기본 일반화 대리자(매개변수 16개까지).
    - `Func<T1, ..., TResult>`: 마지막 형식 인수가 반환 형식(`Func<int, int>`).
    - `Action<T1, ...>`: 반환값 없음(`void`).
    - C# 10부터는 매개변수 형식을 적으면 `var twice = (int x) => x * 2;`처럼 `var`에 담을 수 있다(알맞은 `Func`/`Action` 추론).
  - **변수 캡처 (클로저, Closure):** 람다 본문이 바깥 지역 변수를 참조하면 **값이 아니라 변수 자체**를 붙잡는다. 따라서 람다 생성 이후 바깥에서 변수를 바꿔도 호출 시 바뀐 값을 읽으며, 람다가 살아 있는 동안 그 변수의 수명도 연장된다.
  - **캡처 함정 (`for` 루프 & 람다 구독 해제):**
    - `for (int i = 0; i < 3; i++) spawns.Add(() => Console.Write(i));`는 루프 전체에 `i`가 하나뿐이라 모두 `#3 #3 #3`을 출력한다 → 루프 안에서 `int copy = i;`로 지역 복사본을 만들어 캡처(`foreach`는 C# 5부터 반복마다 새 변수).
    - `hero.Died += (s, e) => ...; hero.Died -= (s, e) => ...;`는 서로 다른 대리자 인스턴스라 해제되지 않는다 → 변수에 담아 `+=`와 `-=`에 같은 참조를 넘겨야 한다.
  - **식 본문 멤버 (`=>`):** 본문이 식 하나인 메서드·읽기 전용 프로퍼티(C# 6+), 생성자·`get`/`set` 접근자(C# 7+)를 `=> 식;`으로 줄여 쓴다(람다를 만드는 게 아니라 본문 축약 문법).
- **대표 코드:**
```csharp
Func<int, int> critical = atk => atk * 2;
Func<int, int, int> add = (a, b) => a + b;
Action<string> flash = t => Console.WriteLine($"{t}: 번쩍");

// List 메서드와 람다
board.Sort((a, b) => b.Points.CompareTo(a.Points));
var veterans = board.FindAll(e => e.Level >= 5);

// for 루프 캡처 안전 패턴
List<Action> spawns = new List<Action>();
for (int i = 0; i < 3; i++)
{
    int copy = i;
    spawns.Add(() => Console.Write($"#{copy} "));
}

class Player
{
    private int _hp = 100;
    public string Name { get; }
    public Player(string name) => Name = name;              // 식 본문 생성자
    public bool IsDead => _hp <= 0;                        // 식 본문 읽기 전용 프로퍼티
    public void Heal(int amount) => _hp += amount;         // 식 본문 메서드
}
```
- **흔한 함정:**
  - **형식 단서 없이 `var`에 담기 (`CS8917`):** `var twice = x => x * 2;` 불가.
  - **`Func` 형식 인수 개수 착각 (`CS1593`):** 매개변수 수 + 1(반환 형식)개여야 한다.
  - **문 람다 `return` 누락 (`CS1643`) / `Action`에 값 식 작성 (`CS0201`):** `Action<int> h = hp => hp + 10;` 불가.
  - **서명이 같아도 이름이 다른 대리자 대입 (`CS0029`):** `Func<int, int>`를 `DamageRule`에 넣을 수 없다.
- **정리:** 람다는 `(매개변수) => 식/문`으로 즉석 함수를 만들고, `Func`/`Action`과 결합해 간결한 콜백을 쓰며, 클로저의 변수 캡처(`for` 내 복사본)와 구독 해제용 변수 보관에 주의한다.

---

#### 32. LINQ 기본 질의 (`LINQ Query Basics`) · *중급*
- **문제 / 동기:** "HP 40 이상인 몬스터의 이름을 HP 높은 순으로" 뽑으려면 임시 리스트·`foreach`·`if`·`Sort`가 줄줄이 필요하다. **LINQ(Language-Integrated Query)**는 `IEnumerable<T>` 컬렉션에 대해 "무엇을 찾을지"를 선언적으로 질의한다.
- **핵심 원리 및 규칙:**
  - **쿼리 구문 (`from ... where ... orderby ... select`):**
    - 반드시 `from 범위변수 in 데이터원본`으로 시작해 **`select` 또는 `group`으로 끝나야** 한다(`select` 누락 시 `CS0742`).
    - `where`: `bool` 조건 필터링(`&&`, `||`).
    - `orderby`: 기본 오름차순, 내림차순은 `descending`, 다중 키는 쉼표(`,`)로 구분(안정 정렬).
    - `select` (투영, Projection): 결과 모양 결정. `new { m.Name, Grade = ... }`처럼 무명 형식을 만들면 `var`로 받는다.
  - **메서드 구문 (`Where`, `OrderBy`, `ThenBy`, `Select`):**
    - 컴파일러는 쿼리 구문을 `System.Linq.Enumerable`의 확장 메서드 호출로 변환하므로 결과와 성능이 같다.
    - 다중 정렬은 `.OrderBy(m => m.Kind).ThenBy(m => m.Level)` (`OrderBy`를 두 번 쓰면 앞 정렬이 덮어씌워짐).
  - **지연 실행 (Deferred Execution):** `var q = from ... select ...;`는 결과 리스트를 계산하는 게 아니라 **질의 계획만 생성**한다. 실제로 `foreach`, `.Count()`, `.ToList()`, `.ToArray()`로 소비할 때 원본을 처음부터 돈다. 따라서 원본이 중간에 바뀌면 `q`를 다시 돌 때 바뀐 원본이 반영된다. 시점 스냅샷을 고정하거나 여러 번 순회하려면 `.ToList()`로 즉시 실체화한다.
- **대표 코드:**
```csharp
var strong = from m in monsters
             where m.Level >= 3
             orderby m.Hp descending, m.Name
             select new { m.Name, Grade = m.Level >= 4 ? "강적" : "보통" };

// 동일한 메서드 구문 + 즉시 실체화
List<string> saved = monsters
    .Where(m => m.Hp >= 50)
    .OrderByDescending(m => m.Hp)
    .ThenBy(m => m.Name)
    .Select(m => m.Name)
    .ToList();
```
- **흔한 함정:**
  - **`select` 누락 (`CS0742`) / `IEnumerable<T>`를 `List<T>` 변수에 바로 대입 (`CS0266`):** `.ToList()` 필요.
  - **쿼리 자체를 `Console.WriteLine(names)`로 출력:** 원소 대신 이터레이터 형식 이름이 찍힘 → `string.Join(", ", names)` 또는 `foreach`.
  - **`orderby` 두 번 작성:** 두 번째 `orderby`가 주 정렬 기준이 된다 → `orderby a, b` 또는 `.OrderBy(...).ThenBy(...)`.
  - **지연 쿼리 `foreach` 도중 원본 수정 (`InvalidOperationException`):** `strong.ToList()`를 순회해야 안전하다.
- **정리:** LINQ는 `from·where·orderby·select`와 확장 메서드 체인으로 컬렉션을 질의하며, 지연 실행 특성 때문에 스냅샷이나 다회 사용에는 `.ToList()`가 필요하다.

---

#### 33. LINQ 그룹과 조인 (`LINQ Grouping & Joins`) · *중급*
- **문제 / 동기:** 여러 목록(몬스터 표, 드롭 표, 지역 표)이 나뉘어 있을 때 "종류별로 묶기(`group by`)", "중첩 목록 펼치기(`from` 두 번)", "두 표를 키로 잇기(`join`)", 그리고 매 프레임 LINQ 호출 시 발생하는 힙 할당(GC) 비용을 다룬다.
- **핵심 원리 및 규칙:**
  - **다중 `from` (`SelectMany`):** `from z in zones from kind in z.Kinds`처럼 첫 범위 변수를 이용해 안쪽 컬렉션까지 평탄화해 순회한다.
  - **`group ... by ... [into g]`:** 같은 키끼리 묶어 `IGrouping<TKey, TElement>` 시퀀스를 만든다. 그룹은 `g.Key`를 가진 `IEnumerable<T>`다. 이어서 필터링·투영하려면 `into g`로 연결하며, `into` 이후에는 기존 범위 변수(`m`)가 사라지고 `g`만 남는다(`CS0103`).
  - **내부 조인 (`join ... on a의키 equals b의키`):** 키가 같은 짝마다 한 줄을 만든다(짝이 없으면 제외). `==`가 아니라 반드시 **`equals`**를 써야 하며(`CS0744`), 왼쪽은 바깥 범위 변수(`m`), 오른쪽은 안쪽 범위 변수(`d`) 순서가 고정이다(반대면 `CS1937`·`CS1938`).
  - **외부 조인 (`join ... into g` + `from d in g.DefaultIfEmpty()`):** 짝이 없는 바깥 원소도 `d = null`로 남긴다. 따라서 `d?.Item ?? "(없음)"` 같은 null 처리가 반드시 따라와야 한다. (.NET 10부터는 메서드 구문 `LeftJoin` 지원)
  - **표준 연산자 (즉시 vs 지연):**
    - 즉시 실행(값 하나): `Count`, `Sum`, `Average`, `Max`, `Min`, `First`(없으면 `InvalidOperationException` → `FirstOrDefault` 권장), `Any`, `All`.
    - 지연 실행(시퀀스): `Distinct`, `Take`, `Skip`.
  - **매 프레임 LINQ의 할당 비용 (Hot Path 주의):** `.Where(...).OrderBy(...).ToList()`는 호출마다 반복기·클로저·대리자·새 리스트를 힙에 할당한다(.NET 10 실측 예: 8마리 592 B, 100마리 1,776 B, `Count` 람다 클로저 88 B). 로딩·UI 코드에서는 가독성 좋은 LINQ를 쓰되, 매 프레임 도는 `Update()` 같은 핫 패스에서는 `for` + 미리 할당한 재사용 리스트(`_targets.Clear()`)로 GC Alloc을 0으로 만든다.
- **대표 코드:**
```csharp
var byKind = from m in monsters
             group m by m.Kind into g
             where g.Count() >= 2
             select new { g.Key, Count = g.Count() };

// 외부 조인 (짝이 없는 몬스터도 유지)
var loot = from m in monsters
           join d in drops on m.Kind equals d.Kind into g
           from d in g.DefaultIfEmpty()
           select new { m.Name, Item = d?.Item ?? "(없음)" };

int totalHp = monsters.Sum(m => m.Hp);
Monster? boss = monsters.FirstOrDefault(m => m.Hp >= 100);
```
- **흔한 함정:**
  - **`equals` 양쪽 순서 바꿈 (`CS1937` / `CS1938`) / `==` 사용 (`CS0744`).**
  - **외부 조인 결과 `d`의 `NullReferenceException`:** 이 쿼리에서는 컴파일러가 `CS8602` 경고를 안 띄우기도 하므로 반드시 `d?.Item ?? ...` 처리.
  - **`into g` 뒤에서 이전 범위 변수 `m` 사용 (`CS0103`):** `g.Select(...)`로 꺼내야 한다.
  - **빈 시퀀스에 `First()` 호출 (`InvalidOperationException`):** `FirstOrDefault()` 후 `null` 체크.
- **정리:** `group by`로 묶고 `join ... equals`·`DefaultIfEmpty()`로 표를 결합하며, 즉시/지연 연산자 구분과 핫 패스(매 프레임)에서의 GC 할당 비용을 의식해 사용한다.

---

### 1.13 리플렉션과 애트리뷰트 (`Reflection & Attributes`)

#### 34. 리플렉션 (`Reflection`) · *심화*
- **문제 / 동기:** 세이브/레벨 파일의 문자열 `"Slime"`으로 해당 객체를 생성하거나, 디버그 인스펙터 창이 처음 보는 객체의 모든 프로퍼티를 읽어 표시하려면 컴파일 타임이 아니라 **실행 중**에 어셈블리의 형식 메타데이터를 조회·조작하는 **리플렉션(`System.Reflection`)**이 필요하다.
- **핵심 원리 및 규칙:**
  - **`Type` 객체 얻기:** `obj.GetType()`(실행 중 실제 객체의 형식), `typeof(Monster)`(코드에 적은 형식), `Type.GetType("네임스페이스.형식")` (없으면 `null`, 대소문자 구분). `BaseType`으로 부모 사슬(`Slime → Monster → Object → null`)을 따라갈 수 있다.
  - **멤버 조회와 `BindingFlags`:** `GetProperties()`, `GetFields()`, `GetMethods()`, `GetProperty(...)` 등. `BindingFlags`를 직접 넘기면 기본값(`Public | Instance | Static`)이 사라지므로 반드시 **공개 범위(`Public`/`NonPublic`)와 인스턴스 여부(`Instance`/`Static`)를 조합**해야 한다(누락 시 빈 배열). `DeclaredOnly`는 상속 멤버를 제외한다.
  - **값 읽고 쓰기:** `p.GetValue(target)`(값 형식은 박싱되어 `object?` 반환), `p.SetValue(target, Convert.ChangeType(str, p.PropertyType))`. `NonPublic | Instance`로 `private` 필드도 변경 가능하다.
  - **동적 생성과 메서드 호출:**
    - `Activator.CreateInstance(t)`: 기본 생성자로 객체 생성(없으면 `MissingMethodException`, 인수 전달 오버로드 가능).
    - `MethodInfo.Invoke(target, new object[] { arg })`: `void` 메서드는 `null` 반환. 내부 예외 발생 시 `TargetInvocationException`으로 감싸져 나온다.
  - **비용·안전성·제약:**
    - 문자열 오타가 컴파일 시 잡히지 않고 런타임 예외(`NullReferenceException`, `ArgumentException`, `TargetParameterCountException`)로 터진다. 이름 참조에는 `nameof(...)` 활용.
    - `Type.GetType`/`GetMethod` 찾기는 매우 비싸므로(매번 찾고 생성 시 수백 배 느림) 시작 시 한 번 찾아 `Dictionary<string, Type>` 등에 캐시한다.
    - `NonPublic` 접근은 캡슐화를 깨므로 에디터·디버그 도구 외 게임플레이 코드에서는 피한다. IL2CPP/AOT 트리밍 시 동적 참조 형식이 제거될 수 있다(`IL2057` 경고).
- **대표 코드:**
```csharp
using System.Reflection;

Type? t = Type.GetType("Slime");
if (t != null && Activator.CreateInstance(t) is Monster m)
    Console.WriteLine(m.Name);

Player hero = new Player();
PropertyInfo? hp = typeof(Player).GetProperty(nameof(Player.Hp));
hp?.SetValue(hero, Convert.ChangeType("777", hp.PropertyType));

FieldInfo? gold = typeof(Player).GetField("_gold", BindingFlags.NonPublic | BindingFlags.Instance);
gold?.SetValue(hero, 999);

MethodInfo? heal = typeof(Player).GetMethod(nameof(Player.Heal));
heal?.Invoke(hero, new object[] { 30 });
```
- **흔한 함정:**
  - **`using System.Reflection;` 누락 (`CS0246` / `CS0103`).**
  - **`BindingFlags.NonPublic`만 단독 지정:** `Instance` 또는 `Static`을 빼먹어 빈 배열 반환.
  - **이름 오타 (`NullReferenceException`) / 기본 생성자 부재 (`MissingMethodException`) / 인수 타입 불일치 (`ArgumentException`).**
- **정리:** 리플렉션은 `Type` 메타데이터로 동적 조회·생성(`Activator`)·수정(`SetValue`)·호출(`Invoke`)을 수행하며, 높은 비용과 런타임 오류 위험 때문에 시작 시 캐시하고 도구나 직렬화 경계에만 사용한다.

---

#### 35. 애트리뷰트 (`Attributes`) · *심화*
- **문제 / 동기:** 주석은 컴파일 시 사라져 프로그램이 읽을 수 없다. 선언(클래스·메서드·프로퍼티·매개변수) 위에 컴파일러·에디터·리플렉션 코드가 읽을 수 있는 메타데이터 메모를 붙이는 문법이 **애트리뷰트(Attribute)**다.
- **핵심 원리 및 규칙:**
  - **문법:** `[이름(위치인수, 속성이름 = 값)]` 형태로 선언 바로 위에 붙인다(`Attribute` 접미사는 생략 가능). 위치 인수는 생성자 매개변수, 이름 인수는 `public` 속성에 대입된다. 인수는 **컴파일 타임 상수**(`const`, 리터럴, `typeof`, 그 1차원 배열)만 허용된다(`CS0182`).
  - **컴파일러가 읽는 내장 애트리뷰트:**
    - `[Obsolete]` (`CS0612` 경고) / `[Obsolete("Heal을 쓰세요")]` (`CS0618` 경고) / `[Obsolete("...", true)]` (`CS0619` 컴파일 오류).
    - `[Conditional("DEBUG")]` (`using System.Diagnostics;`): `void` 메서드에만 붙일 수 있으며(`CS0578`), 기호가 정의되지 않은 구성(Release)에서는 **호출 줄과 인수 계산식까지 통째로 제거**된다(메서드 선언 자체는 남음).
    - **호출자 정보 (`System.Runtime.CompilerServices`):** `[CallerMemberName]`, `[CallerFilePath]`, `[CallerLineNumber]`. 반드시 기본값이 있는 선택적 매개변수에만 붙이며(`CS4020`~`CS4022`), 컴파일 타임에 호출 지점 정보를 상수로 박아 넣어 스택 추적 비용이 없다.
  - **사용자 정의 애트리뷰트 & 리플렉션 조회:** `Attribute`를 상속한 `XxxAttribute` 클래스를 만들고 `[AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = true)]`로 적용 대상·중복·상속 여부를 지정한다. 실행 중에는 `MemberInfo.GetCustomAttribute<T>()`(`System.Reflection` 필요, 없으면 `null`)나 `IsDefined`로 읽어 동작을 분기한다.
- **대표 코드:**
```csharp
using System.Diagnostics;
using System.Reflection;
using System.Runtime.CompilerServices;

MethodInfo m = typeof(Player).GetMethod(nameof(Player.Heal))!;
CheatAttribute? cheat = m.GetCustomAttribute<CheatAttribute>();
Dev.Log($"명령: {cheat?.Command}");

class Player
{
    [Cheat("heal", Help = "HP 회복")]
    public void Heal(int amount) { }

    [Obsolete("Heal을 쓰세요")]
    public void Cure(int amount) => Heal(amount);
}

[AttributeUsage(AttributeTargets.Method)]
class CheatAttribute : Attribute
{
    public string Command { get; }
    public string Help { get; set; } = "";
    public CheatAttribute(string command) => Command = command;
}

static class Dev
{
    [Conditional("DEBUG")]
    public static void Log(string msg, [CallerMemberName] string member = "", [CallerLineNumber] int line = 0)
        => Console.WriteLine($"[{member}:{line}] {msg}");
}
```
- **흔한 함정:**
  - **읽는 코드 없는 애트리뷰트:** `[Range(0, 100)]`만 붙여 놓고 리플렉션으로 읽는 검사기가 없으면 아무것도 막지 않는다.
  - **비상수(static 필드 등)를 애트리뷰트 인수로 전달 (`CS0182`).**
  - **반환값 있는 메서드에 `[Conditional]` (`CS0578`).**
  - **적용 대상 위반 (`CS0592`) / 중복 부착 (`CS0579`) / 호출자 정보 매개변수 기본값 누락 (`CS4022`).**
  - **접미사 없는 이름 충돌 (`CS0616`):** `RangeAttribute` 정의 없이 `[Range(...)]`를 쓰면 `System.Range` 구조체와 충돌해 특성 클래스가 아니라는 오류가 난다.
- **정리:** 애트리뷰트는 코드에 붙이는 컴파일 타임 메타데이터로, `[Obsolete]`·`[Conditional]`·호출자 정보처럼 컴파일러가 직접 처리하거나 사용자 정의 `Attribute`를 리플렉션(`GetCustomAttribute<T>`)으로 읽어 활용한다.

---

## 2. 언어 기초 (`Language Basics`)

#### 36. C# 문법 기초 (`C# Syntax Basics`) · *입문*
- **문제 / 동기:** `int hp = 75, maxHp = 120; int percent = hp / maxHp * 100;`에서 수학으로는 `62`여야 할 HP 바가 `0`으로 떨어진다. 컴퓨터는 눈치가 없고 코드를 글자 그대로 실행하므로, 게임 코드를 읽고 쓰기 위한 최소 문법 체계를 한눈에 정리한다.
- **핵심 원리 및 규칙:**
  - **프로그램 구조:** `using System;`, `;`로 끝나는 문(statement), 스코프를 가르는 `{ }` 블록, `//`·`/* */` 주석. 최상위 문은 컴파일러가 `Program.Main()`을 대신 생성해 주는 C# 9+ 문법이다.
  - **타입과 리터럴:** `int`(4B), `long`(8B, `L`), `float`(4B, `f` 필수 — 없으면 `double`이라 `CS0664`), `double`(8B), `bool`(1B), `char`(2B UTF-16), `string`(가변). `var`는 컴파일 타임 타입 추론, `const`는 불변 상수.
  - **정수 나눗셈 & 형변환:** `int / int`는 소수부를 0 쪽으로 버린다(`(int)-2.7f == -2`, `MathF.Floor(-2.7f) == -3`). 실수 나눗셈은 `(float)hp / maxHp` 또는 `hp * 100 / maxHp` 순서를 바꾼다. `checked`로 오버플로(wraparound)를 검사할 수 있다.
  - **분기 & 반복 & 컬렉션 & null:**
    - `if`/`else if` 순서(좁은 조건 먼저), `switch` 문(`break` 필수 `CS0163`) 및 `switch` 식(`<= 0 => "사망", _ => "건강"`), 단락 평가(`i < a.Length && a[i] > 0`).
    - `for`, `while`, `do-while`(최소 1회), `foreach`, `continue`/`break`.
    - 고정 길이 `int[]`(0 ~ `Length - 1`), 가변 `List<T>`(`Count`), `string?`·`int?`(`HasValue`, `?.`, `??`).
- **대표 코드:**
```csharp
int hp = 75, maxHp = 120;
float ratio = (float)hp / maxHp;

string state = hp switch
{
    <= 0 => "사망",
    < 30 => "위험",
    < 70 => "부상",
    _ => "건강"
};

var inventory = new List<string> { "Potion", "Sword" };
string? target = null;
Console.WriteLine(target?.Length ?? 0);
```
- **흔한 함정:** `if (hp = 0)`(`CS0029`), `i <= arr.Length`(`IndexOutOfRangeException`), 실수 `==` 비교 오차(`MathF.Abs(a - b) < 0.0001f`), `Math.Round(2.5) == 2`(은행가 반올림), `case` 뒤 `break` 누락(`CS0163`), `byte b = b + 1`(`CS0266`, `byte + int` 결과는 `int`).
- **정리:** 컴퓨터는 쓴 대로만 실행하므로 타입 크기·정수 나눗셈·조건 순서·인덱스 경계·`null` 처리를 정확히 지켜 작성한다.

---

#### 37. 함수와 메서드 (`Functions & Methods`) · *입문*
- **문제 / 동기:** 검·화살·화염구·함정·독 등 5곳에 같은 피해 공식을 복사해 두면 기획 변경 시 하나라도 놓치기 쉽다. 반복되는 규칙을 이름 붙인 함수로 모아 **DRY(Don't Repeat Yourself)** 원칙을 지킨다.
- **핵심 원리 및 규칙:**
  - **메서드 선언과 시그니처:** `접근제한자 static 반환형 이름(매개변수) { 본문 }`. 반환형은 시그니처에 포함되지 않으므로 반환형만 다른 오버로드는 불가(`CS0111`). 본문이 식 하나면 `=>`로 줄인다(식 본문 멤버).
  - **오버로드 해석:** 컴파일러는 인자 개수와 암시적 변환 적합성(예: `Hit(10L)`은 `Hit(int)`로 못 가고 `Hit(float)`로 감)을 따져 가장 잘 맞는 하나를 고른다.
  - **가드 절(Guard Clause) & 스코프 & 지역 함수:** 예외 조건(`if (invincible) return hp;`)을 위에서 먼저 `return`으로 걸러내 핵심 계산의 중첩 `if`를 평평하게 만든다. 지역 변수는 `{ }` 스코프가 끝나면 수명이 다하며, 지역 함수는 메서드 내부 전용 도우미다(오버로드 불가).
  - **콜 스택과 재귀:** 함수 호출마다 스택 프레임이 쌓이고 `return` 시 사라진다. 재귀 함수(`Factorial`)는 반드시 멈추는 **바닥 조건**이 있어야 한다.
  - **델리게이트·람다 (`Func`, `Action`) & 순수 함수:**
    - `Move(a, b, 0.5f, easeOut)`처럼 `Func<float, float>`로 이징·콜백 함수를 값처럼 넘긴다.
    - **순수 함수:** 같은 입력 → 항상 같은 출력, 외부 상태 변경 없음(테스트 1줄로 검증 가능). **부수 효과(Side Effect):** 외부 필드·파일·화면을 변경해 재현과 테스트가 어렵다.
- **대표 코드:**
```csharp
static int ApplyDamage(int hp, int damage, bool invincible)
{
    if (invincible) return hp;          // 가드 절
    if (hp <= 0) return 0;
    if (damage <= 0) return hp;
    return Math.Max(hp - damage, 0);
}

static Vector2 Move(Vector2 from, Vector2 to, float t, Func<float, float> ease)
    => Vector2.Lerp(from, to, ease(t));

Func<float, float> easeOut = t => 1f - (1f - t) * (1f - t);
Vector2 p = Move(Vector2.Zero, new(10f, 0f), 0.5f, easeOut);
```
- **흔한 함정:** 바닥 조건 없는 재귀(`StackOverflowException`, `try/catch` 불가하고 프로세스 종료), 너무 깊은 재귀(큰 맵 flood fill → `Stack<T>`/`Queue<T>` 반복문으로 대체), `Math.Clamp(hp, 0, 100);`처럼 반환값 버리기, `return` 빠진 경로(`CS0161`), `bool` 인자 줄줄이 나열.
- **정리:** 규칙에 이름을 붙여 한 곳에 두고, 가드 절로 흐름을 평평하게 만들며, `Func`/`Action`과 순수 함수를 활용해 재사용성과 테스트 용이성을 높인다.

---

## 3. 메모리 모델 (`Memory Model`)

#### 38. 메모리와 주소: 포인터란 무엇인가 (`Memory, Addresses & Pointers`) · *입문*
- **문제 / 동기:** `int hp = 100;`이 메모리 어디에 놓이는지, 왜 형식마다 크기가 다른지, 배열이 왜 `0`번부터 시작하는지, `NullReferenceException`이 무슨 뜻인지 이해하려면 메모리와 주소 모델을 알아야 한다.
- **핵심 원리 및 규칙:**
  - **메모리와 주소:** 메모리는 1바이트(8비트 = 0~255, 256가지) 칸이 한 줄로 이어진 공간이며, 칸마다 0부터 붙은 번호가 **주소(address)**다.
  - **변수는 칸 묶음:** 형식이 차지할 바이트 수를 정하며 변수의 주소는 첫 칸 번호다(`sizeof`: `byte`/`bool` 1, `char` 2 UTF-16, `int`/`float` 4, `long`/`double` 8).
  - **포인터 (Pointer):** 주소를 값으로 담는 변수(64비트 환경에서 무엇을 가리키든 8바이트). 포인터에 적힌 번호의 칸으로 가 읽고 쓰는 것이 **역참조(dereference)**다. 큰 데이터를 통째로 복사하는 대신 주소만 건네면 8바이트면 되지만, 한쪽 수정이 모두에게 보인다.
  - **생 포인터의 위험 vs C# 참조의 안전:** C/C++의 생 포인터는 주소 숫자를 더하고 빼거나 두 변수 중간 번지(예: `1002`)를 써도 막지 않아 조용히 메모리를 망가뜨린다. C#의 **참조(reference)**는 속은 주소지만 ① 숫자로 보거나 산술 연산을 할 수 없고(GC 압축 시 주소를 옮기고 고쳐 주기 때문), ② 살아 있는 객체 아니면 `null`만 가리키며, ③ `null`을 따라가면 즉시 `NullReferenceException`으로 멈춘다. (`unsafe` 블록 외 일반 코드는 참조만 사용)
- **대표 코드:**
```csharp
string a = "슬라임";
string b = a;                                      // 참조(8B)만 복사
Console.WriteLine(object.ReferenceEquals(a, b));   // True (같은 객체)

b = "골렘";                                        // b 칸의 참조만 변경
Console.WriteLine(a);                              // "슬라임" (유지)
Console.WriteLine(object.ReferenceEquals(a, b));   // False

string? title = null;
Console.WriteLine(title?.Length ?? 0);             // null이면 따라가지 않음
```
- **흔한 함정(오해):**
  - "포인터는 화살표다" → 실체는 주소를 담은 8바이트 칸이다.
  - "`string b = a;`는 글자를 복사한다" → 글자 수가 100만 개여도 8바이트 참조만 복사된다.
  - "참조는 주소 숫자와 똑같다" → 런타임(GC)이 객체를 옮길 수 있어 숫자를 노출하지 않는다.
  - "`int` 변수도 어딘가를 가리킨다" → 값 형식 칸에는 값 자체가 들어 있어 `null`이 될 수 없다.
- **정리:** 메모리는 번호 붙은 바이트의 줄이고 포인터는 그 번호를 담는 칸이며, C#의 참조는 임의 주소 연산을 막고 `null`을 검사해 주는 안전한 포인터다.

---

#### 39. 배열은 메모리에서 어떻게 생겼나 (`How Arrays Live in Memory`) · *입문*
- **문제 / 동기:** 왜 배열의 인덱스는 `0`부터 시작하는지, 왜 배열 크기를 중간에 바꿀 수 없는지, 왜 `b = a`를 하면 원본이 같이 바뀌는지 메모리 배치 그림으로 이해한다.
- **핵심 원리 및 규칙:**
  - **연속 메모리와 주소 계산 (임의 접근, Random Access):** 배열은 같은 크기의 칸을 빈틈없이 이어 붙인 메모리 한 덩어리다. $\text{arr}[i]\text{의 주소} = \text{시작 주소} + i \times \text{칸 크기}$. 원소가 5개든 100만 개든 곱셈 1번·덧셈 1번으로 바로 접근한다.
  - **`0`부터 세는 이유 (오프셋):** 인덱스는 "몇 번째"가 아니라 시작 주소에서 **몇 칸 떨어졌는가(offset)**다. 첫 칸은 떨어진 거리가 `0`이므로 `[0]`이고 마지막 칸은 `Length - 1`이다.
  - **참조 변수 & 고정 크기:** 배열 본체는 힙에 있고(원소 앞에 형식 정보·길이를 담은 약 20바이트 헤더 포함), 배열 변수는 힙 배열을 가리키는 참조다(`b = a`는 같은 배열 공유). 배열 바로 뒤 칸은 다른 데이터가 쓰고 있으므로 크기를 늘리려면 새 배열을 할당해 통째로 복사하고 참조를 갈아 끼워야 한다(`Array.Resize`의 원리).
  - **범위 검사:** C는 범위 검사 없이 이웃 메모리를 덮어쓰지만, C#은 접근마다 `0 <= i < Length`를 검사해 벗어나면 `IndexOutOfRangeException`을 던진다.
  - **값 배열 vs 참조 배열:** `int[]`는 칸마다 값(4B)이 직접 들었지만, `string[]`이나 `Monster[]`는 칸마다 참조(8B)가 들어 있고 실제 객체는 힙에 흩어져 있다. 새 참조 배열의 초기값은 `null`이다.
- **대표 코드:**
```csharp
int[] hp = { 30, 45, 20 };
int[] bigger = new int[hp.Length + 1];
for (int i = 0; i < hp.Length; i++)
    bigger[i] = hp[i];                    // 새 배열에 통째로 복사
bigger[3] = 60;
hp = bigger;                              // 옛 배열은 버려짐
```
- **흔한 함정:**
  - **오프바이원 (`i <= hp.Length`):** 마지막 회차에서 `IndexOutOfRangeException`.
  - **`backup = hp` 착각:** 참조만 복사되어 원본과 백업이 같은 배열을 가리킨다.
  - **참조 배열의 빈 칸 접근:** `new string[3]`의 채우지 않은 `names[1].Length` 접근 시 `NullReferenceException`.
- **정리:** 배열은 연속된 동일 크기 칸의 덩어리이고 인덱스는 시작 주소로부터의 오프셋(`0`~`Length - 1`)이며, C#은 길이 헤더로 범위 검사를 수행하고 참조 배열의 칸에는 8바이트 참조를 저장한다.

---

#### 40. 관리 언어와 가비지 컬렉터 (`Managed Languages & the Garbage Collector`) · *입문*
- **문제 / 동기:** 배열 크기를 키우며 버려진 옛 배열은 힙에 남아 메모리를 차지한다. 수동 해제 언어의 치명적 사고를 막기 위해 C# 런타임(CLR)의 **가비지 컬렉터(GC)**가 어떻게 동작하고 게임에서 무엇을 주의해야 하는지 살펴본다.
- **핵심 원리 및 규칙:**
  - **수동 관리(C/C++)의 3대 사고:** ① **메모리 누수**(포인터 덮어쓰기 등으로 반납 불가), ② **해제 후 사용(use-after-free / 댕글링 포인터)**(반납 후 다른 데이터가 들어온 칸을 덮어씀), ③ **이중 해제(double free)**.
  - **관리 언어(Managed Language)와 CLR:** C# 소스는 IL → 실행 중 JIT(또는 AOT)로 기계어가 되며, CLR 런타임이 할당·해제·배열 범위 검사·형식 검사를 맡아 해제 후 사용/이중 해제를 원천 차단한다.
  - **도달 가능성(Reachability) 기준:** GC는 참조 카운팅이 아니라 **루트(root: 지역 변수·정적 변수 등)**에서 참조 화살표를 따라가며 닿는 객체만 살린다. 서로를 가리키는 순환 참조(`boss` ↔ 부하)라도 루트에서 닿지 않으면 함께 회수된다.
  - **표시(Mark) → 정리(Sweep) → 압축(Compact):** `new`는 관리 힙의 다음 빈자리 포인터에 놓기만 해 빠르며, GC가 돌면 살아남은 객체를 한쪽으로 모아(압축) 흩어진 빈 공간을 합치고 **참조 변수의 내부 주소도 모두 자동으로 고쳐 준다**.
  - **세대별 수집 (Generational GC):** "대부분의 객체는 금방 죽는다"는 경험 법칙에 따라 0세대(갓 생성, 자주·싸게 수집) → 1세대(1회 생존 완충) → 2세대(장수 객체, 비쌈; 85,000바이트 이상 큰 객체 LOH 포함)로 나눈다. `GC.Collect()` 호출은 비싼 전체 수집을 강제하고 단명 객체를 승격시켜 오히려 해롭다.
- **대표 코드:**
```csharp
int gen0 = GC.CollectionCount(0);
int gen2 = GC.CollectionCount(2);

for (int frame = 0; frame < 100000; frame++)
{
    int[] temp = new int[1000];  // 약 4KB, 다음 바퀴에 버려짐
    temp[0] = frame;
}

Console.WriteLine($"0세대 수집: {GC.CollectionCount(0) - gen0}번");
Console.WriteLine($"2세대 수집: {GC.CollectionCount(2) - gen2}번");
```
- **흔한 함정(오해):**
  - **참조를 안 끊으면 누수:** 끝난 웨이브 몬스터 참조가 배열 칸에 남아 있으면 GC가 치우지 못한다 → 다 쓴 칸은 `null`로 비운다.
  - **`wave = null` 즉시 반환이 아님:** 다음 GC 실행 시점까지 남아 있으며, GC 멈춤(STW)이 60fps 한 프레임 예산(16.67ms)을 넘기면 화면이 끊긴다 → 매 프레임 쓰레기를 만들지 않는 게 핵심(오브젝트 풀링).
  - **GC는 메모리만 관리:** 열린 파일·네트워크 연결 등은 코드로 직접 닫아야 한다.
- **정리:** C# CLR의 GC는 루트에서 도달 가능한 객체만 표시·정리·압축하며 0·1·2세대로 나눠 수집하므로, 개발자는 해제 대신 불필요한 참조를 끊고 핫 패스 할당을 줄이는 데 집중한다.

---

#### 41. 복사와 참조: 스택과 힙 (`Value vs Reference Types (Stack & Heap)`) · *입문*
- **문제 / 동기:** 템플릿 하나로 적 3마리를 만들고 1번만 이동시킬 때, `Enemy`가 `class`면 3마리가 다 움직이고 `struct`면 아무도 안 움직인다. 대입·메서드 전달·메모리 위치·같음 비교·박싱의 정확한 규칙을 정리한다.
- **핵심 원리 및 규칙:**
  - **대입 = "칸에 든 것" 복사:** 값 형식(`int`, `float`, `bool`, `enum`, `struct`)은 칸에 데이터 자체가 있고, 참조 형식(`class`, `string`, 배열, `delegate`, `object`, 인터페이스)은 힙 객체 참조가 있다.
  - **스택과 힙의 정확한 배치 규칙:** "값 형식 = 스택"은 절반만 맞다. **값은 그 변수가 선언된 곳에 놓인다.** 지역 `struct`는 스택 프레임에, `class`의 필드나 `struct[]` 원소는 그것을 담은 **힙 객체 안**에 놓인다(람다 캡처된 지역 변수도 힙 클로저로 이동). 참조 형식의 객체 본체는 늘 힙에 놓인다.
  - **인수 전달과 `ref`/`out`/`in`:** 인수는 기본 값 전달(매개변수 칸에 복사). `class`를 넘기면 객체 필드 수정은 보이지만 매개변수 재대입(`e = null;`)은 호출자에게 안 보인다. `ref`는 읽고 쓰는 별명, `out`은 반환 전 대입 필수, `in`은 큰 `struct`(`Matrix4x4` 64B 등)를 복사 없이 읽기 전용으로 넘길 때 쓴다(`readonly struct`면 방어적 복사본도 안 만듦).
  - **`==` 비교:** `class`는 참조 비교(같은 객체인가), `record`·`string`(불변 참조 형식)·`Vector3`는 값/내용 비교, 직접 만든 `struct`는 `==` 정의 전엔 `CS0019`.
  - **박싱(Boxing) 비용:** `int`를 `object`나 `IComparable<int>` 인터페이스 변수에 넣으면 힙에 24바이트(64비트 .NET 기준: 헤더 16 + `int` 4, 8B 정렬) 상자가 새로 할당된다. 제네릭 `List<int>`는 박싱이 없다.
  - **`struct` vs `class` 선택 기준:** 작고(대략 16바이트 안팎) 값 하나처럼 쓰이며 불변인 데이터(좌표·색·데미지)는 `struct`, 정체성이 있고 여러 곳에서 공유되거나 상속이 필요하면 `class`.
- **대표 코드:**
```csharp
var points = new List<Vector3> { Vector3.Zero };
// points[0].X = 1f;   // 오류 CS1612: List 인덱서가 돌려준 복사본은 수정 불가
var p = points[0];     // 1) 꺼내서
p.X = 1f;              // 2) 고치고
points[0] = p;         // 3) 다시 넣는다

var arr = new Vector3[1];
arr[0].X = 1f;         // 배열 원소는 변수이므로 직접 수정 가능

static float Dist(in Vector3 a, in Vector3 b) => Vector3.Distance(a, b);
```
- **흔한 함정:**
  - **`List<struct>[i].X = 1f;` (`CS1612`):** `List` 인덱서나 프로퍼티(`transform.position`)는 `struct` 복사본을 반환하므로 꺼내서 고치고 다시 대입해야 한다.
  - **프로퍼티로 나온 `struct`의 변경 메서드 호출:** `enemy.Cooldown.Tick(0.5f);`는 컴파일은 되지만 임시 복사본만 수정되고 원본은 그대로 남는다!
- **정리:** 대입은 값 형식이면 값 자체를, 참조 형식이면 참조를 복사하며, 값은 선언된 곳(스택 프레임 또는 부모 힙 객체 내부)에 놓인다.

---

## 4. 객체지향 (`Object-Oriented Programming`)

#### 42. 객체지향 프로그래밍 (`Object-Oriented Programming`) · *입문*
- **문제 / 동기:** 적의 이름·HP·X좌표를 별도의 `List` 3개로 관리하면 하나를 지울 때 한 줄만 빠져도 보스가 다른 위치에 그려지거나 `enemyHp[0] = -50` 같은 무결성 파괴가 일어난다. 데이터와 그 데이터를 지키는 규칙을 한 상자(객체)에 묶는 **OOP 4기둥**을 정리한다.
- **핵심 원리 및 규칙:**
  - **클래스(설계도)와 객체(실물):** 필드·속성(`private set`, `init`, 계산 `=>`)·생성자(`: this(...)`)·메서드·`static`으로 구성된다.
  - **기둥 1 · 캡슐화:** 필드는 `private`으로 숨기고 상태 변경 경로를 검증 로직(클램프, 사망 이벤트 `Died?.Invoke()`)이 있는 속성/메서드 하나로 통일한다(외부 대입 시 `CS0272`).
  - **기둥 2 · 상속 (`class Enemy : Character`):** 공통 부분은 부모에(`protected`와 `: base(...)`), 차이점만 자식에 둔다(단일 상속).
  - **기둥 3 · 다형성 (`virtual`/`override` vs `new`):** `virtual`/`override`는 실행 시점의 실제 객체 메서드를 호출하고, `new`는 컴파일 시점 변수 형식을 따라가 별개 메서드를 숨긴다(누락 시 `CS0114` 경고).
  - **기둥 4 · 추상화 (`abstract class` vs `interface`):**
    - `abstract class`: "~이다(`is-a`)", 하나만 상속, 필드·생성자 보유 가능, `new` 불가(`CS0144`).
    - `interface`: "~할 수 있다(`can-do`)", 여러 개 구현 가능, 능력 약속.
  - **`object`와 형식 검사:** 모든 클래스의 루트는 `object`(`ToString()` 재정의 권장). `is` 패턴(`if (o is Boss boss)`)이 `as` 후 null 검사 누락보다 안전하다.
- **대표 코드:**
```csharp
public interface IDamageable { void TakeDamage(int dmg); }

public abstract class Enemy : IDamageable
{
    public int Hp { get; protected set; } = 100;
    public abstract void Attack();
    public void TakeDamage(int dmg) => Hp = Math.Max(0, Hp - dmg);
}

public sealed class Slime : Enemy
{
    public override void Attack() => Console.WriteLine("몸통 박치기");
}
```
- **흔한 함정:** `override` 대신 `new` 사용(`CS0114`), `as` 결과 null 미검사, **생성자에서 `virtual` 호출**(부모 생성자가 부른 `override`가 자식 생성자 본문보다 먼저 실행되어 자식 필드가 아직 0/`null` 상태), 끝없이 깊어지는 상속 트리(상속보다 조합으로 해결).
- **정리:** 데이터를 지키는 규칙을 객체 안에 캡슐화하고, 상속·다형성·추상화(`abstract`/`interface`)를 통해 변경에 유연한 구조를 만든다.

---

#### 43. 스타크래프트 유닛으로 클래스 설계하기 (`Class Design with StarCraft Units`) · *입문*
- **문제 / 동기:** 문법은 알아도 실전 게임의 24종 유닛을 어떻게 클래스로 나눌지 막막할 때, 여섯 단계 설계 절차(① 모으기 → ② 묶기 → ③ 공통점 부모 → ④ 갈래별 행동 `override` → ⑤ 횡단 능력 `interface` → ⑥ 값 차이는 필드)를 적용해 본다.
- **핵심 원리 및 규칙:**
  - **상속 축 고르기:** 모든 카드가 정확히 한 상자에 들어가고 행동 규칙이 다른 기준 하나만 상속 축으로 삼는다 → **종족(`TerranUnit`, `ProtossUnit`, `ZergUnit`)**. 지상·공중이나 생체·기계(SCV는 둘 다 해당)를 상속 축으로 겹치면 트리가 곱으로 자라고 자리가 어긋난다.
  - **③ 모두에게 공통 → `abstract class Unit`:** 24종 모두가 가진 것은 `Name`, `Hp`/`MaxHp`, `IsFlying`, `IsBiological`, `IsMechanical`과 `TakeDamage`, `Update`뿐이다(공격·실드·은신·에너지는 일부만 가짐).
  - **④ 종족별 행동 → `override`:** `ProtossUnit`은 실드가 먼저 깎이고 회복(`TakeDamage`, `Update`), `ZergUnit`은 체력 재생(`Update`), `TerranUnit`은 기본 동작 유지.
  - **⑤ 종족을 가로지르는 능력(can-do) → 인터페이스:** `ICloakable`(고스트·레이스·다크 템플러·옵저버), `IDetector`, `ITransport`, `IWorker`, `IBurrowable`. 연구/업그레이드가 필요한 능력도 할 수 있는 종류이므로 인터페이스를 구현하고 내부에서 활성 여부를 검사한다.
  - **⑥ 값만 다름 → 필드 데이터:** 마린과 파이어뱃은 행동 메서드가 같고 숫자(체력·사거리·공격력)만 다르므로 클래스를 쪼개지 않고 `TerranUnit` 인스턴스 데이터로 둔다.
- **대표 코드:**
```csharp
foreach (Unit u in enemies)
{
    bool hidden = (u is ICloakable c && c.IsCloaked)
               || (u is IBurrowable b && b.IsBurrowed);
    bool seen = !hidden || vessel.Detects(u);
    Console.WriteLine($"{u.Name}: {(seen ? "보임" : "안 보임")}");
}

class Observer : ProtossUnit, ICloakable, IDetector
{
    public bool IsCloaked => true;
    public bool Detects(Unit target) => /* 범위 검사 */ true;
}
```
- **흔한 함정:**
  - **값만 다른데 클래스 생성:** 생성자 숫자만 다른 클래스 24개 양산 → 데이터 테이블화.
  - **깊은 상속 트리:** 기준을 겹쳐 상속하면 중간 수정 파급이 크고 SCV 같은 예외를 못 담는다 → 트리는 얕게.
  - **부모에 능력 몰아넣기:** `Unit`에 `virtual void Gather() => throw NotSupportedException();`를 두면 21종에 잘못된 약속이 붙는다 → `IWorker`로 분리.
  - **공통점을 인터페이스로 쪼개기:** 24종이 모두 같은 `Name`/`Hp` 코드를 중복 구현하게 된다 → 부모 `Unit`에 한 번만 구현.
- **정리:** 모두의 공통 데이터·코드는 얕은 부모 클래스로, 종족별 규칙은 `override`로, 횡단 능력은 인터페이스로, 수치 차이는 필드 데이터로 둔다.

---

#### 44. 다른 게임에 적용하기: 클래스 설계 연습 (`Class Design Practice: Applying It to Other Games`) · *입문*
- **문제 / 동기:** 스타크래프트에서 익힌 6단계 설계 절차가 판타지 RPG, 타워 디펜스, 플랫포머 등 처음 보는 장르에도 일관되게 적용되는지 확인한다.
- **핵심 원리 및 규칙:**
  - **차이 하나에 질문 세 개 (순서 중요):**
    1. 모두가 갖는가? → 부모 클래스.
    2. 숫자·플래그 값만으로 충분한가? (먼저 물어 불필요한 클래스 방지) → 필드/데이터.
    3. 행동 코드가 다른가? 한 계층이면 상속+`override`(`is-a`), 트리를 가로지르면 인터페이스(`can-do`).
  - **장르별 적용 결과:**
    - **판타지 RPG:** `Character`(→ `Hero` → `Mage` 등 직업별 `Attack()` `override`, `Enemy`는 스켈레톤·고블린처럼 값만 다르면 같은 클래스), `Prop`(→ `Barrel`). 피해(`IDamageable`)와 조사(`IInteractable`)는 갈래를 가로지르는 인터페이스.
    - **타워 디펜스:** `Tower`(공격 행동이 다른 화살·대포·얼음 타워는 상속+`override`)와 `Enemy`(대부분 숫자·플래그 `IsFlying`·`SlowImmune` 값, 분열 `Splitter`처럼 죽을 때 행동이 다르면 `OnDeath()` `override`). 선택 창(`ISelectable`)은 양쪽 트리에 걸친 인터페이스.
    - **플랫포머:** `Entity` 아래 얕은 트리 + 충돌 코드는 `if (fromAbove && e is IStompable s) ... else if (e is IHarmful h) ...`처럼 클래스 이름 대신 능력 인터페이스만 검사.
- **대표 코드:**
```csharp
void OnTouch(Player p, Entity e, bool fromAbove)
{
    if (fromAbove && e is IStompable s) s.Stomped();
    else if (e is IHarmful h) h.Hurt(p);
    if (e is ICollectible c) c.Collect(p);
}

abstract class Enemy : Entity, IHarmful, IDamageable { /* ... */ }
class Walker : Enemy, IStompable { public void Stomped() => Hp = 0; }
class SpikyFlyer : Enemy { } // IStompable 없음 → 위에서 밟으면 Hurt 적용
```
- **흔한 함정(설계를 다시 볼 3가지 신호):**
  - 부모의 메서드를 자식이 **빈 몸통으로 `override`** 하거나 예외를 던질 때.
  - **값(숫자/플래그)만 다른** 자식 클래스를 계속 늘릴 때.
  - 모든 자식 클래스가 **똑같이 특정 인터페이스를 중복 구현**하고 있을 때(부모로 올려야 함).
- **정리:** 트리는 "무엇인가"로 얕게 유지하고, 횡단 능력은 인터페이스로, 수치 차이는 값으로 두며 기획이 바뀌면 기준에 따라 유연하게 재배치한다.

---

#### 45. 객체지향 설계 원칙 (`OOP Design Principles (SOLID)`) · *중급*
- **문제 / 동기:** 이동·체력·인벤토리·입력·저장을 모두 2,000줄짜리 `Player` 신 클래스(God Class)에 넣으면 게임패드 데드존 필드 한 줄을 추가하다가 세이브 바이트 순서가 밀려 체력이 깨지는 사고가 난다. 변경 파급을 줄이는(낮은 결합도, 높은 응집도) **SOLID 5원칙과 조합**을 배운다.
- **핵심 원리 및 규칙:**
  - **S · 단일 책임 원칙 (SRP):** 클래스가 바뀌는 이유(변경을 요구하는 액터/집단)는 하나뿐이어야 한다(`PlayerMovement` ← 조작감, `Health` ← 밸런스, `PlayerSaveWriter` ← 저장 형식). 메서드 하나당 클래스 하나가 아니라 "함께 바뀌는 책임"을 모은다.
  - **O · 개방-폐쇄 원칙 (OCP):** 확장에는 열려 있고 기존 코드 수정에는 닫혀 있어야 한다. 새 무기가 추가될 때마다 여러 파일의 `switch`를 고치는 대신 `IWeapon` 인터페이스를 구현한 새 클래스를 추가한다.
  - **L · 리스코프 치환 원칙 (LSP):** 자식 클래스는 부모가 약속한 행동 계약을 지켜야 한다. `StaticTurret : Enemy`가 `Move()`에서 `NotSupportedException`을 던지거나 빈 메서드로 거짓 구현을 하면 추격 AI가 망가진다 → `Enemy`에는 공통 `Tick()`만 두고 움직임은 `IMovable`로 분리한다.
  - **I · 인터페이스 분리 원칙 (ISP):** 거대한 `IEntity` 대신 쓰는 쪽에 필요한 작은 인터페이스(`IDamageable`, `IInteractable`, Unity의 `IPointerClickHandler`)로 쪼개 술통이 `Fly()`·`Trade()`를 억지 구현하지 않게 한다.
  - **D · 의존성 역전 원칙 (DIP):** 상위 정책(`PlayerController`)이 하위 구체(`KeyboardInput`)가 아니라 스스로 정한 추상(`IInputSource`)에 의존하고, 구체 구현(`GamepadInput`, `ScriptedInput` 테스트 대역)은 생성자 주입으로 받는다(DI 컨테이너 없이도 가능).
  - **상속보다 조합 (Composition over Inheritance):** 비행·사격·폭발 등 $N$개 능력의 조합을 상속 트리로 만들면 최대 $2^N - 1$개 클래스가 필요하지만, `Enemy(params IAbility[] abilities)`처럼 능력 부품을 끼우는 조합은 $N$개 부품으로 끝난다.
- **대표 코드:**
```csharp
public interface IInputSource { Vector2 ReadMove(); }

public sealed class PlayerController
{
    readonly IInputSource _input;
    readonly PlayerMovement _movement;

    public PlayerController(IInputSource input, PlayerMovement movement)
    {
        _input = input;
        _movement = movement;
    }

    public void Update(float dt) => _movement.Move(_input.ReadMove(), dt);
}

// 상속보다 조합
public sealed class Enemy(params IAbility[] abilities)
{
    public void Tick(float dt) { foreach (var a in abilities) a.Tick(this, dt); }
}
```
- **흔한 함정 (원칙의 과용):**
  - 구현이 하나뿐인 인터페이스 남발(YAGNI), 과도한 클래스 쪼개기로 응집도 파괴.
  - 종류가 고정되고 연산이 늘 때는 `switch` 패턴 매칭이 더 낫다.
  - 수만 개 객체의 핫 패스에서 인터페이스 가상 호출·힙 추적이 성능 병목이 되면 데이터 지향 설계(DOD)/ECS가 맞다. 입력·저장·네트워크·플랫폼 경계에만 적용하는 것이 균형점이다.
- **정리:** 함께 바뀌는 것은 모으고 따로 바뀌는 경계에는 작은 인터페이스(약속)를 두며, 다중 조합이 필요한 기능은 상속 대신 조합으로 끼운다.

---

## 💡 참고 연결
- 기존 저장소 상세 노트: [C# Notes](../csharp-notes/README.md)
