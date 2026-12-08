# 04. 함수 포인터와 콜백

> **학습 목표:** 함수의 주소를 저장하는 함수 포인터 문법을 익히고, `typedef` 및 표준 라이브러리 `qsort`를 통해 콜백(Callback) 패턴을 구현한다.

---

## 1. 함수 포인터 (Function Pointer)

함수도 메모리의 코드 영역에 위치하므로 시작 주소를 가지며, 이를 포인터 변수에 담아 동적으로 호출할 함수를 바꿀 수 있다.

```c
#include <stdio.h>

int Add(int a, int b) { return a + b; }
int Sub(int a, int b) { return a - b; }

// typedef로 복잡한 함수 포인터 타입에 별칭 부여
typedef int (*MathOp)(int, int);

int Execute(int x, int y, MathOp op)
{
    return op(x, y); // 전달받은 함수를 콜백으로 호출
}

int main(void)
{
    MathOp operation = Add;
    printf("Add: %d\n", Execute(10, 3, operation));

    operation = Sub;
    printf("Sub: %d\n", Execute(10, 3, operation));
    return 0;
}
```

---

## 2. 실전 예시: `qsort`에 비교 함수 전달하기

C 표준 라이브러리 `<stdlib.h>`의 `qsort`는 어떤 자료형이든 정렬할 수 있도록 비교 로직을 함수 포인터(콜백)로 전달받는다.

```c
#include <stdio.h>
#include <stdlib.h>

int CompareAsc(const void* a, const void* b)
{
    int va = *(const int*)a;
    int vb = *(const int*)b;
    return (va > vb) - (va < vb); // (va - vb)는 오버플로우 위험이 있어 이 방식 권장
}

int main(void)
{
    int nums[] = { 42, 7, 19, 3 };
    size_t len = sizeof(nums) / sizeof(nums[0]);

    qsort(nums, len, sizeof(int), CompareAsc);

    for (size_t i = 0; i < len; i++) printf("%d ", nums[i]); // 3 7 19 42
    return 0;
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 함수 포인터 `반환형 (*변수명)(매개변수...)`를 사용하면 실행 중에 호출할 함수를 교체할 수 있다.
2. 문법이 길어지기 쉬우므로 **`typedef`**로 별칭을 정의해 가독성을 높인다.
3. C에서는 이벤트 핸들러, 상태 테이블, `qsort` 비교자 같은 **콜백 패턴**을 함수 포인터로 구현한다.
