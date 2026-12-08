# 01. 비트 연산과 미정의 동작 (Undefined Behavior)

> **학습 목표:** 비트 마스크·플래그 연산 패턴을 익히고, C 언어에서 치명적인 버그를 유발하는 미정의 동작(UB) 대표 사례를 피한다.

---

## 1. 비트 연산과 상태 플래그

하드웨어 제어, 네트워크 패킷, 게임 상태 버프/디버프 플래그 관리에 자주 쓰인다.

```c
#include <stdio.h>
#include <stdint.h>

#define FLAG_POISON (1u << 0) // 0001
#define FLAG_STUN   (1u << 1) // 0010
#define FLAG_SHIELD (1u << 2) // 0100

int main(void)
{
    uint32_t state = 0;

    state |= FLAG_POISON | FLAG_SHIELD;    // 플래그 켜기 (OR)
    if (state & FLAG_POISON)               // 플래그 확인 (AND)
        printf("독 상태!\n");

    state &= ~FLAG_POISON;                 // 플래그 끄기 (AND NOT)
    state ^= FLAG_STUN;                    // 플래그 토글 (XOR)
    return 0;
}
```

> **팁:** 비트 시프트(`<<`, `>>`)나 비트 마스크 연산에는 부호 비트 간섭이 없는 **`unsigned` 정수형(`uint32_t`)**을 쓰는 것이 안전하다.

---

## 2. 미정의 동작 (Undefined Behavior, UB) 주의

C 표준에서 결과가 정의되지 않은 동작을 실행하면 컴파일러 최적화에 의해 완전히 예상치 못한 동작이 발생한다.

| 대표 UB 사례 | 설명 및 예방 |
| :--- | :--- |
| **초기화 안 된 지역 변수 읽기** | 선언 시 반드시 초기값 부여 |
| **배열 범위 초과 접근 (Out of Bounds)** | 인덱스 경계(`0 <= i < len`) 항상 검사 |
| **부호 있는 정수 오버플로우 (`signed int`)** | 오버플로우 가능성 시 범위 사전 검사 또는 `unsigned` 사용 |
| **`NULL` / 해제된 포인터 역참조** | `NULL` 검사 및 `free` 후 `NULL` 초기화 |
| **한 식에서 같은 변수를 여러 번 수정** | `a[i] = i++;` 같은 표현 금지 (한 문장에 하나씩 명확히 분리) |

---

## 💡 핵심 요약 (Key Takeaways)

1. 비트 플래그 제어는 **`|=` (켜기)**, **`&= ~` (끄기)**, **`&` (확인)**, **`^=` (토글)** 4가지 패턴과 `unsigned` 타입을 조합한다.
2. **UB(미정의 동작)**는 당장 동작하는 것처럼 보여도 최적화 옵션(`-O2`)이나 다른 OS에서 치명적 버그를 일으킨다.
3. 컴파일 시 **`-Wall -Wextra`** 경고를 켜고 정적 분석/Sanitizer(`-fsanitize=address,undefined`)를 활용하면 UB를 조기에 잡을 수 있다.
