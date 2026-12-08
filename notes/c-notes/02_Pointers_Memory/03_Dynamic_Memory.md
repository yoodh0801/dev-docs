# 03. 동적 메모리 할당

> **학습 목표:** 스택(Stack)과 힙(Heap) 메모리의 차이를 이해하고, `malloc`, `calloc`, `realloc`, `free`를 메모리 누수 없이 안전하게 사용한다.

---

## 1. 스택(Stack) vs 힙(Heap)

| 구분 | 스택 (Stack) | 힙 (Heap) |
| :--- | :--- | :--- |
| **관리 방식** | 함수 호출/반환 시 컴파일러가 자동 할당·해제 | 개발자가 `malloc`으로 할당하고 `free`로 직접 해제 |
| **크기/수명** | 크기가 제한적이며 함수 종료 시 사라짐 | 큰 용량 할당 가능, `free` 전까지 계속 유지됨 |
| **용도** | 지역 변수, 매개변수, 복귀 주소 | 런타임에 크기가 결정되는 데이터, 오래 유지할 객체 |

---

## 2. 동적 할당 함수 (`<stdlib.h>`)

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t count = 5;

    // 1. malloc: 초기화되지 않은 count * sizeof(int) 바이트 할당
    int* arr = (int*)malloc(count * sizeof(int));
    if (arr == NULL)
    {
        perror("메모리 할당 실패");
        return 1;
    }

    for (size_t i = 0; i < count; i++) arr[i] = (int)(i * 10);

    // 2. realloc: 크기 확장 시 실패할 수 있으므로 반드시 임시 포인터로 받기
    int* resized = (int*)realloc(arr, 10 * sizeof(int));
    if (resized == NULL)
    {
        free(arr); // 기존 메모리 해제 후 종료
        return 1;
    }
    arr = resized;

    // 3. free: 사용 종료 후 반드시 해제 + NULL 대입(댕글링 포인터 방지)
    free(arr);
    arr = NULL;
    return 0;
}
```

* **`calloc(n, size)`:** `n * size`만큼 할당하고 모든 바이트를 **`0`으로 초기화**해 준다.

---

## 3. 반드시 피해야 할 메모리 버그 3가지

1. **메모리 누수 (Memory Leak):** `malloc` 후 `free`를 호출하지 않아 사용 불가한 메모리가 계속 쌓이는 현상.
2. **댕글링 포인터 (Dangling Pointer):** `free(p)` 한 뒤에도 `p`가 해제된 주소를 계속 가리켜 잘못 역참조하는 문제 → **`free(p); p = NULL;`** 습관화.
3. **이중 해제 (Double Free):** 이미 `free`한 포인터를 다시 `free`하면 힙 손상 및 크래시 발생(`NULL`로 초기화해 두면 `free(NULL)`은 아무 일도 하지 않아 안전함).

---

## 💡 핵심 요약 (Key Takeaways)

1. `malloc`/`calloc`은 메모리 부족 시 **`NULL`을 반환**할 수 있으므로 반드시 `NULL` 검사를 해야 한다.
2. `realloc` 실패 시 기존 포인터를 덮어쓰면 주소를 잃어버리므로 **임시 포인터**로 결과를 받아 검사한다.
3. 모든 동적 할당은 짝이 맞는 **`free`**로 해제하고, 즉시 포인터에 **`NULL`을 대입**해 댕글링 포인터와 이중 해제를 예방한다.
