# 04. 연산자 오버로딩, `const` 멤버, `explicit`, `friend`

> **학습 목표:** 벡터·수학 타입 등에서 유용한 연산자 오버로딩과 `const` 멤버 함수, 의도치 않은 암시적 변환을 막는 `explicit` 키워드를 익힌다.

---

## 1. 연산자 오버로딩 & `const` 멤버 함수

```cpp
struct Vec2
{
    float x = 0.0f;
    float y = 0.0f;

    // const 멤버 함수: 내부 멤버 변수를 수정하지 않음을 보장 (const 객체에서도 호출 가능)
    Vec2 operator+(const Vec2& rhs) const
    {
        return { x + rhs.x, y + rhs.y };
    }

    bool operator==(const Vec2& rhs) const = default; // C++20 기본 비교 연산자 자동 생성
};
```

---

## 2. `explicit`과 `friend`

* **`explicit` 생성자:** 인자가 1개인 생성자는 컴파일러가 암시적 형 변환에 자동 사용할 수 있다. 의도치 않은 변환 버그를 막으려면 단일 인자 생성자에 **`explicit`**을 붙이는 것이 원칙이다.
  ```cpp
  class Array {
  public:
      explicit Array(int size); // Array a = 10; (암시적 변환 차단) / Array a(10); (허용)
  };
  ```
* **`friend`:** 특정 외부 함수나 클래스(예: `operator<<` 출력 연산자)에 `private` 멤버 접근을 예외적으로 허용할 때 사용한다.

---

## 💡 핵심 요약 (Key Takeaways)

1. 멤버 값을 바꾸지 않는 조회 메서드와 연산자에는 반드시 **`const`**를 붙여 `const T&` 인자로도 호출할 수 있게 한다.
2. 단일 인자 생성자에는 **`explicit`**을 붙여 암시적 형 변환 버그를 차단한다.
3. 연산자 오버로딩은 `Vec2`의 `+`, `==`처럼 직관적인 수학·값 타입에만 제한적으로 사용하는 것이 좋다.
