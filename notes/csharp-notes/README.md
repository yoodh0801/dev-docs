# 🚀 C# Notes (C# 학습 일지)

C# 언어의 기초 문법부터 객체지향, 비동기 프로그래밍, 모던 C# 문법까지 단계별로 학습하고 기록하는 저장소입니다.

## 📚 학습 로드맵 및 진행 현황

### 01. C# 기초 문법 (`01_Basics`)
- [01. .NET 구조, Main 메서드, 네임스페이스](./01_Basics/01_DotNet_And_Structure.md)
- [02. 변수, 상수, 값 형식 vs 참조 형식, 박싱/언박싱](./01_Basics/02_Variables_And_Types.md)
- [03. 연산자 및 흐름 제어 (if, switch, for, foreach, while)](./01_Basics/03_Operators_And_ControlFlow.md)
- [04. 메서드와 매개변수 (오버로딩, ref, out, in, params)](./01_Basics/04_Methods_And_Parameters.md)

### 02. 객체지향 프로그래밍 (`02_OOP`)
- [01. 클래스와 객체 (필드, 생성자/소멸자, this)](./02_OOP/01_Classes_And_Objects.md)
- [02. 접근 제한자와 프로퍼티 (get, set, init)](./02_OOP/02_AccessModifiers_Properties.md)
- [03. 상속과 다형성 (virtual, override, base, sealed)](./02_OOP/03_Inheritance_Polymorphism.md)
- [04. 추상 클래스와 인터페이스 (abstract vs interface)](./02_OOP/04_Abstract_And_Interface.md)
- [05. 구조체와 열거형 (struct vs class, enum)](./02_OOP/05_Struct_And_Enum.md)

### 03. 컬렉션과 제네릭 (`03_Collections_Generics`)
- [01. 배열과 문자열 (다차원 배열, StringBuilder)](./03_Collections_Generics/01_Arrays_And_Strings.md)
- [02. 컬렉션 (List, Dictionary, Queue, Stack, HashSet)](./03_Collections_Generics/02_Collections.md)
- [03. 제네릭 (일반화 클래스/메서드, where 제약 조건)](./03_Collections_Generics/03_Generics.md)

### 04. 델리게이트, 람다, LINQ (`04_Delegates_LINQ`)
- [01. 대리자와 이벤트 (delegate, event, Action, Func)](./04_Delegates_LINQ/01_Delegates_And_Events.md)
- [02. 람다식과 클로저 (=>, Closure)](./04_Delegates_LINQ/02_Lambda_Expressions.md)
- [03. LINQ 기초 (Where, Select, OrderBy)](./04_Delegates_LINQ/03_LINQ_Basics.md)
- [04. LINQ 심화 (GroupBy, Join, 지연 실행)](./04_Delegates_LINQ/04_LINQ_Advanced.md)

### 05. 예외 처리, 파일 입출력, 비동기 (`05_Async_Exception`)
- [01. 예외 처리 (try-catch-finally, 사용자 정의 예외)](./05_Async_Exception/01_Exception_Handling.md)
- [02. 파일 입출력과 직렬화 (File, Stream, System.Text.Json)](./05_Async_Exception/02_File_IO_And_Serialization.md)
- [03. 스레드와 태스크 (Thread, Task, CancellationToken)](./05_Async_Exception/03_Threads_And_Tasks.md)
- [04. 비동기 프로그래밍 (async / await 패턴)](./05_Async_Exception/04_Async_Await.md)

### 06. 모던 C# 및 심화 (`06_Modern_CSharp`)
- [01. Null 안전성 (Nullable, ?., ??)](./06_Modern_CSharp/01_Null_Safety.md)
- [02. 패턴 매칭 (is, switch 식, 속성/목록 패턴)](./06_Modern_CSharp/02_Pattern_Matching.md)
- [03. 레코드와 튜플 (record, Tuple 분해)](./06_Modern_CSharp/03_Records_And_Tuples.md)
- [04. 애트리뷰트와 리플렉션 (Attribute, Reflection)](./06_Modern_CSharp/04_Attributes_Reflection.md)
- [05. C# 버전 변경 사항 기록(CSharp Version History)](./06_Modern_CSharp/05_CSharp_Version_History.md)

### 99. 미니 프로젝트 (`99_MiniProjects`)
- [01. 콘솔 텍스트 RPG](./99_MiniProjects/01_Console_TextRPG) (객체지향 복습)
- [02. CLI 주소록 관리 프로그램](./99_MiniProjects/02_AddressBook_CLI) (컬렉션 + 파일 입출력)
- [03. 비동기 웹 데이터 수집기](./99_MiniProjects/03_Async_WebCrawler) (LINQ + 비동기)

---

## 📁 디렉터리 구조

```text
csharp-notes/
├── README.md
├── .gitignore
├── 01_Basics/
├── 02_OOP/
├── 03_Collections_Generics/
├── 04_Delegates_LINQ/
├── 05_Async_Exception/
├── 06_Modern_CSharp/
└── 99_MiniProjects/
```
