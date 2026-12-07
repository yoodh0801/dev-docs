# 04. 애트리뷰트와 리플렉션

> **학습 목표:** 코드에 메타데이터를 부여하는 애트리뷰트(`[Attribute]`)와 런타임에 타입 정보를 동적으로 분석하는 리플렉션(Reflection)의 기초를 이해한다.

---

## 1. 애트리뷰트 (`[Attribute]`)

애트리뷰트는 클래스, 메서드, 프로퍼티 등에 **부가적인 설명(메타데이터)을 부착하는 태그**다. 컴파일러나 런타임 프레임워크(ASP.NET, Unity, JSON 직렬화기 등)가 이 태그를 읽어 특별한 동작을 수행한다.

```csharp
using System.Text.Json.Serialization;

class User
{
    // 더 이상 사용하지 않는 메서드임을 컴파일러에 알림 (호출 시 경고 표시)
    [Obsolete("OldMethod 대신 NewMethod를 사용하세요.")]
    public void OldMethod() { }

    // JSON 직렬화 시 프로퍼티 이름을 다르게 매핑하도록 지시
    [JsonPropertyName("user_id")]
    public int Id { get; set; }

    // JSON 변환 시 보안상 제외하도록 지시
    [JsonIgnore]
    public string Password { get; set; } = "";
}
```

### 사용자 정의 애트리뷰트 만들기
`Attribute` 클래스를 상속받아 직접 정의할 수 있다. 관례적으로 클래스 이름 끝에 `Attribute`를 붙이며, 사용할 때는 생략할 수 있다.

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public class AuthorAttribute : Attribute
{
    public string Name { get; }
    public AuthorAttribute(string name) => Name = name;
}

[Author("홍길동")]
class SampleService { }
```

---

## 2. 리플렉션 (Reflection)

리플렉션은 **런타임(실행 중)에 어셈블리, 클래스, 프로퍼티, 메서드, 애트리뷰트 등의 메타데이터 정보를 동적으로 조회하고 호출**할 수 있게 해주는 기능이다. (`using System.Reflection;`)

```csharp
using System.Reflection;

Type type = typeof(SampleService);
Console.WriteLine($"클래스 이름: {type.Name}");

// 클래스에 부착된 커스텀 애트리뷰트 읽어오기
var authorAttr = type.GetCustomAttribute<AuthorAttribute>();
if (authorAttr != null)
{
    Console.WriteLine($"작성자: {authorAttr.Name}");
}

// 클래스의 모든 public 프로퍼티 목록 조회
foreach (PropertyInfo prop in typeof(User).GetProperties())
{
    Console.WriteLine($"프로퍼티: {prop.Name} ({prop.PropertyType.Name})");
}
```

### ⚠️ 성능 주의사항
리플렉션은 컴파일 타임 최적화를 거치지 않고 동적으로 메타데이터를 탐색하므로 **일반 코드 호출보다 속도가 느리다**. 따라서 게임 루프나 대량 반복문 안에서는 사용을 피하고, 프로그램 초기화 시점에 한 번만 실행해 캐싱해 두는 것이 좋다.

---

## 💡 핵심 요약 (Key Takeaways)

1. **`[Attribute]`** 는 코드 자체의 로직을 바꾸지 않고 외부 프레임워크나 컴파일러에게 힌트를 주는 선언적 메타데이터다.
2. **리플렉션**은 플러그인 시스템, DI(의존성 주입) 컨테이너, ORM 매핑처럼 런타임에 동적으로 객체를 분석해야 할 때 핵심적으로 활용된다.