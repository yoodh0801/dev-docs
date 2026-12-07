# 02. 파일 입출력과 JSON 직렬화

> **학습 목표:** C#에서 파일과 디렉터리를 다루는 기본 클래스(`File`, `StreamReader/Writer`)와 객체를 JSON으로 변환하는 `System.Text.Json`을 익힌다.

---

## 1. 간단한 파일 읽기/쓰기 (`System.IO.File`)

크기가 작은 텍스트 파일은 `File` 정적 클래스의 메서드로 한 줄 만에 읽고 쓸 수 있다.

```csharp
string path = "notes.txt";

// 파일 쓰기 (기존 파일이 있으면 덮어씀)
File.WriteAllText(path, "C# 파일 입출력 학습 중입니다.");

// 내용 추가하기
File.AppendAllText(path, "\n새로운 줄 추가!");

// 파일 존재 여부 확인 후 읽기
if (File.Exists(path))
{
    string content = File.ReadAllText(path);
    Console.WriteLine(content);
}
```

---

## 2. 스트림 기반 입출력과 `using` 문

대용량 파일을 한 줄씩 처리하거나 네트워크 스트림을 다룰 때는 `StreamReader`와 `StreamWriter`를 사용한다. 스트림은 운영체제의 파일 핸들을 점유하므로 사용 후 반드시 해제해야 하며, **`using` 선언**을 사용하면 블록 종료 시 자동으로 `Dispose()`가 호출된다.

```csharp
// using 선언 (C# 8.0+): 현재 스코프가 끝날 때 자동으로 리소스 해제
using var writer = new StreamWriter("log.txt", append: true);
writer.WriteLine($"[{DateTime.Now}] 로그 기록 완료");

using var reader = new StreamReader("log.txt");
string? line;
while ((line = reader.ReadLine()) != null)
{
    Console.WriteLine(line);
}
```

---

## 3. JSON 직렬화와 역직렬화 (`System.Text.Json`)

객체 데이터를 파일로 저장하거나 네트워크로 전송하기 위해 문자열(JSON)로 변환하는 과정을 **직렬화(Serialization)**, 반대를 **역직렬화(Deserialization)** 라고 한다.

```csharp
using System.Text.Json;

public class UserProfile
{
    public string Username { get; set; } = "";
    public int Level { get; set; }
}

var user = new UserProfile { Username = "Gamer01", Level = 42 };

// 1. 객체 -> JSON 문자열 (직렬화)
var options = new JsonSerializerOptions { WriteIndented = true }; // 보기 좋게 들여쓰기 적용
string jsonString = JsonSerializer.Serialize(user, options);
File.WriteAllText("user.json", jsonString);

// 2. JSON 문자열 -> 객체 (역직렬화)
string loadedJson = File.ReadAllText("user.json");
UserProfile? loadedUser = JsonSerializer.Deserialize<UserProfile>(loadedJson);
Console.WriteLine($"불러온 유저: {loadedUser?.Username}, Lv.{loadedUser?.Level}");
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 스트림이나 데이터베이스 연결처럼 `IDisposable`을 구현한 객체는 반드시 **`using`** 키워드로 감싸 리소스 누수를 방지한다.
2. 현대 C#에서는 외부 라이브러리(Newtonsoft.Json) 없이도 내장 **`System.Text.Json`** 만으로 빠르고 안전한 JSON 직렬화를 구현할 수 있다. (단, 직렬화 대상은 `public` 프로퍼티여야 함)