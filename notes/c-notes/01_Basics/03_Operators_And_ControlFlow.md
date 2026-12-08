# 03. 연산자 및 흐름 제어

> **학습 목표:** C의 연산자 우선순위, 단락 평가(Short-circuit Evaluation), 조건문과 반복문(`if`, `switch`, `for`, `while`, `do-while`)을 정확히 사용한다.

---

## 1. 주요 연산자와 주의할 점

* **전위/후위 증감 (`++i` vs `i++`):** `++i`는 값을 먼저 증가시킨 뒤 평가하고, `i++`는 현재 값을 먼저 사용한 뒤 증가시킨다.
* **단락 평가 (`&&`, `||`):**
  * `A && B`: `A`가 거짓(`0`)이면 `B`를 아예 실행하지 않는다.
  * `A || B`: `A`가 참(`0`이 아님)이면 `B`를 실행하지 않는다.
  * 포인터 유효성 검사에 매우 유용하다: `if (ptr != NULL && *ptr > 0)`

---

## 2. 조건문 (`if` / `switch`)

```c
#include <stdio.h>

int main(void)
{
    int choice = 2;

    switch (choice)
    {
        case 1:
            printf("새 게임\n");
            break; // break를 빼먹으면 아래 case로 이어지는 Fall-through 발생
        case 2:
            printf("불러오기\n");
            break;
        default:
            printf("잘못된 입력\n");
            break;
    }
    return 0;
}
```

* C에서 참/거짓 판정은 **`0`이면 거짓, `0`이 아닌 모든 값은 참**으로 평가된다.

---

## 3. 반복문 (`for`, `while`, `do-while`)

```c
// 1. 횟수가 정해진 반복: for
for (int i = 0; i < 5; i++)
{
    if (i == 2) continue; // 2만 건너뛰고 다음 반복으로
    printf("%d ", i);
}

// 2. 최소 1번 실행 보장: do-while (입력 검증 등에 유용)
int input;
do
{
    input = 1; // 예시 입력
} while (input <= 0);
```

---

## 💡 핵심 요약 (Key Takeaways)

1. C에서는 `0`만 거짓이고 `0`이 아닌 모든 정수는 참으로 취급된다.
2. `&&`와 `||`의 **단락 평가**를 활용하면 `NULL` 포인터 역참조를 안전하게 막을 수 있다.
3. `switch` 문에서 의도하지 않은 Fall-through를 막기 위해 각 `case` 끝에 `break`를 확인한다.
