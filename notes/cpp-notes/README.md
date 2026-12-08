[← notes 목록](../README.md) | [dev-docs 홈](../../README.md)

---

# ⚡ C++ Notes (C++ 학습 일지)

C++의 기초 문법과 객체지향, 템플릿/STL, RAII·스마트 포인터, 모던 C++(C++11 ~ C++23)까지 단계별로 학습하고 기록하는 저장소입니다.

## 📚 학습 로드맵 및 진행 현황

### 01. C++ 기초 (`01_Basics`)
- [01. C와의 차이, 입출력(iostream), 네임스페이스](./01_Basics/01_Cpp_And_IO.md)
- [02. 참조자(&), 함수 오버로딩, 기본 매개변수, inline](./01_Basics/02_References_And_Functions.md)
- [03. 문자열(std::string / string_view)과 동적 메모리(new / delete)](./01_Basics/03_Strings_And_Memory.md)

### 02. 객체지향 프로그래밍 (`02_OOP`)
- [01. 클래스, 접근 제어자, 생성자 초기화 리스트, 소멸자](./02_OOP/01_Classes_And_Constructors.md)
- [02. 복사·이동 시맨틱과 Rule of 3 / 5 / 0](./02_OOP/02_Copy_Move_RuleOfFive.md)
- [03. 상속과 다형성 (virtual, override, vtable, 순수 가상 함수)](./02_OOP/03_Inheritance_Polymorphism.md)
- [04. 연산자 오버로딩, const 멤버, explicit, friend](./02_OOP/04_Operator_Overloading.md)

### 03. 템플릿과 STL (`03_Templates_STL`)
- [01. 함수/클래스 템플릿 기초와 특수화](./03_Templates_STL/01_Templates_Basics.md)
- [02. STL 컨테이너 (vector, array, map, unordered_map 등)](./03_Templates_STL/02_STL_Containers.md)
- [03. 반복자, STL 알고리즘(<algorithm>), 람다 표현식](./03_Templates_STL/03_Iterators_And_Algorithms.md)

### 04. 메모리 관리(RAII), 예외, 동시성 (`04_Memory_RAII_Concurrency`)
- [01. RAII 원칙과 스마트 포인터 (unique_ptr, shared_ptr, weak_ptr)](./04_Memory_RAII_Concurrency/01_RAII_And_SmartPointers.md)
- [02. 예외 처리와 C++ 4대 캐스트 연산자](./04_Memory_RAII_Concurrency/02_Exception_And_Casting.md)
- [03. 멀티스레딩 기초 (thread, mutex, lock_guard, async)](./04_Memory_RAII_Concurrency/03_Concurrency_Basics.md)

### 05. 모던 C++ 및 버전 역사 (`05_Modern_Cpp`)
- [01. 모던 C++ 핵심 기능 (auto, 구조적 바인딩, optional, span, Concepts)](./05_Modern_Cpp/01_Modern_Features.md)
- [02. C++ 표준 버전 변경 사항 (C++98 ~ C++23)](./05_Modern_Cpp/02_Cpp_Version_History.md)

---

## 📁 디렉터리 구조

```text
cpp-notes/
├── README.md
├── 01_Basics/
├── 02_OOP/
├── 03_Templates_STL/
├── 04_Memory_RAII_Concurrency/
└── 05_Modern_Cpp/
```
