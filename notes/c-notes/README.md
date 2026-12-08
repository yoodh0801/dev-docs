[← notes 목록](../README.md) | [dev-docs 홈](../../README.md)

---

# ⚙️ C Notes (C 언어 학습 일지)

C 언어의 컴파일 구조와 기본 문법부터 포인터, 동적 메모리 관리, 구조체, 표준 버전 변화까지 단계별로 학습하고 기록하는 저장소입니다.

## 📚 학습 로드맵 및 진행 현황

### 01. C 언어 기초 (`01_Basics`)
- [01. 컴파일 과정과 프로그램의 기본 구조](./01_Basics/01_Compile_And_Structure.md)
- [02. 변수, 자료형, 형 변환, 상수](./01_Basics/02_Variables_And_Types.md)
- [03. 연산자 및 흐름 제어 (if, switch, for, while)](./01_Basics/03_Operators_And_ControlFlow.md)
- [04. 함수와 변수의 유효 범위 (지역, 전역, static)](./01_Basics/04_Functions_And_Scope.md)

### 02. 포인터와 메모리 (`02_Pointers_Memory`)
- [01. 포인터의 기초 (주소, 역참조, NULL, void*)](./02_Pointers_Memory/01_Pointers_Basics.md)
- [02. 배열과 문자열 (포인터 연산, 널 종료 문자)](./02_Pointers_Memory/02_Arrays_And_Strings.md)
- [03. 동적 메모리 할당 (malloc, calloc, realloc, free)](./02_Pointers_Memory/03_Dynamic_Memory.md)
- [04. 함수 포인터와 콜백 (typedef, qsort)](./02_Pointers_Memory/04_Function_Pointers.md)

### 03. 구조체, 전처리기, 파일 입출력 (`03_Structs_Preprocessor`)
- [01. 구조체, 공용체, 열거형 (struct, union, enum)](./03_Structs_Preprocessor/01_Struct_Union_Enum.md)
- [02. 전처리기와 헤더 파일 분리 (매크로, 인클루드 가드)](./03_Structs_Preprocessor/02_Preprocessor_And_Headers.md)
- [03. 파일 입출력 (FILE*, 텍스트/바이너리 모드)](./03_Structs_Preprocessor/03_File_IO.md)

### 04. 비트 연산, 안전성, 표준 역사 (`04_Standards_And_Safety`)
- [01. 비트 연산과 미정의 동작 (Undefined Behavior)](./04_Standards_And_Safety/01_Bitwise_And_UB.md)
- [02. C 표준 버전 변경 사항 (C89 ~ C23)](./04_Standards_And_Safety/02_C_Standard_History.md)

---

## 📁 디렉터리 구조

```text
c-notes/
├── README.md
├── 01_Basics/
├── 02_Pointers_Memory/
├── 03_Structs_Preprocessor/
└── 04_Standards_And_Safety/
```
