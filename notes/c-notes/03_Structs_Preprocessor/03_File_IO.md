# 03. 파일 입출력 (`FILE*`)

> **학습 목표:** `<stdio.h>`의 `fopen`, `fclose`, 텍스트 입출력(`fprintf`/`fgets`)과 바이너리 입출력(`fread`/`fwrite`)을 안전하게 사용한다.

---

## 1. 파일 열기, 읽기/쓰기, 닫기

파일을 열 때는 항상 `fopen` 반환값이 `NULL`인지 검사하고, 사용 후 반드시 `fclose`로 닫아야 리소스 누수가 발생하지 않는다.

```c
#include <stdio.h>

int main(void)
{
    FILE* fp = fopen("save.txt", "w"); // "r": 읽기, "w": 쓰기(덮어쓰기), "a": 이어쓰기
    if (fp == NULL)
    {
        perror("파일 열기 실패");
        return 1;
    }

    fprintf(fp, "Player: %s, Score: %d\n", "Hero", 1500);
    fclose(fp);

    // 한 줄씩 읽기
    fp = fopen("save.txt", "r");
    if (fp == NULL) return 1;

    char line[128];
    while (fgets(line, sizeof(line), fp) != NULL)
    {
        printf("%s", line);
    }
    fclose(fp);
    return 0;
}
```

---

## 2. 바이너리 모드 (`"rb"`, `"wb"`)

구조체나 raw 바이트 배열을 변환 없이 그대로 저장·복원할 때는 바이너리 모드를 사용한다(특히 Windows에서는 `"b"`를 붙이지 않으면 `\n` ↔ `\r\n` 자동 변환이 일어나 데이터가 깨질 수 있다).

```c
typedef struct { int level; int gold; } SaveData;

SaveData out = { 10, 500 };
FILE* bin = fopen("save.bin", "wb");
if (bin != NULL)
{
    fwrite(&out, sizeof(SaveData), 1, bin);
    fclose(bin);
}
```

---

## 💡 핵심 요약 (Key Takeaways)

1. `fopen` 결과는 반드시 `NULL` 여부를 확인하고, 작업이 끝나면 `fclose`로 닫는다.
2. 한 줄 입력에는 버퍼 크기를 지정할 수 있는 **`fgets`**를 사용한다.
3. 바이너리 데이터를 다룰 때는 모드에 **`b`**(`"rb"`, `"wb"`)를 반드시 명시한다.
