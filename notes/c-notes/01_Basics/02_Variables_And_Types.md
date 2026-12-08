# 02. 변수, 자료형, 형 변환, 상수

> **학습 목표:** C의 기본 자료형과 크기 표현(`sizeof`, `<stdint.h>`), 암시적·명시적 형 변환, 상수 선언 방식을 이해한다.

---

## 1. 기본 자료형 (Primitive Types)

C의 자료형 크기는 플랫폼(32bit/64bit, Windows/Linux)에 따라 달라질 수 있으므로 고정 크기가 필요하면 `<stdint.h>`를 사용한다.

| 자료형 | 일반적 크기 (64bit) | 서식 지정자 | 특징 |
| :--- | :---: | :---: | :--- |
| `char` | 1 byte | `%c`, `%d` | 문자 또는 1바이트 정수 (`signed`/`unsigned` 구현 의존) |
| `short` | 2 bytes | `%hd` | 작은 정수 |
| `int` | 4 bytes | `%d` | 기본 정수 (`unsigned int`: `%u`) |
| `long long` | 8 bytes | `%lld` | 큰 정수 (`unsigned long long`: `%llu`) |
| `float` | 4 bytes | `%f` | 단정밀도 부동소수점 (리터럴 접미사 `f`) |
| `double` | 8 bytes | `%lf` / `%f` | 배정밀도 부동소수점 (기본 실수형) |

* **고정 너비 정수형 (`<stdint.h>`):** `int8_t`, `uint16_t`, `int32_t`, `uint64_t` 등을 사용하면 OS와 컴파일러가 달라도 비트 크기가 보장된다.
* **불리언 (`<stdbool.h>`):** C99부터 `bool`, `true`, `false` 사용 가능 (C23부터는 키워드로 기본 내장).

---

## 2. `sizeof` 연산자와 형 변환

```c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
    int a = 7, b = 2;

    // 정수 / 정수는 소수점 버림(3), 명시적 캐스팅 시 실수 나눗셈(3.5)
    double result = (double)a / b;

    printf("result = %.1f\n", result);
    printf("size of int32_t = %zu bytes\n", sizeof(int32_t));
    return 0;
}
```

* `sizeof` 결과 타입은 부호 없는 정수 `size_t`이므로 `printf` 출력 시 **`%zu`** 서식 지정자를 사용한다.

---

## 3. 상수 (`const` vs `#define`)

* **`const int MAX_HP = 100;`:** 타입 검사와 스코프(유효 범위)가 적용되는 읽기 전용 변수.
* **`#define MAX_HP 100`:** 전처리 단계에서 단순 문자열 치환. 타입 안전성이 없지만 배열 크기 등 진짜 컴파일 타임 상수 식에 널리 쓰인다.

---

## 💡 핵심 요약 (Key Takeaways)

1. C 자료형 크기는 플랫폼에 따라 다를 수 있으므로 크기 고정이 중요하면 `<stdint.h>`의 `int32_t` 등을 사용한다.
2. `sizeof`의 반환형은 `size_t`이며 출력 시 `%zu`를 사용한다.
3. 정수 나눗셈의 소수점 손실을 막으려면 피연산자 중 하나를 `(double)` 등으로 명시적 형 변환해야 한다.
