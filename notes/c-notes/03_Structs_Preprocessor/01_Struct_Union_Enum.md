# 01. 구조체, 공용체, 열거형

> **학습 목표:** 사용자 정의 복합 자료형인 `struct`, `union`, `enum`과 `typedef`를 익히고, 구조체 메모리 패딩(정렬) 원리를 이해한다.

---

## 1. 구조체 (`struct`)와 `typedef`

서로 다른 타입의 변수들을 하나의 논리적 단위로 묶어 관리한다.

```c
#include <stdio.h>

typedef struct Player
{
    int id;
    int hp;
    float speed;
} Player;

void Damage(Player* p, int amount)
{
    // 포인터로 구조체 멤버 접근 시 '->' 화살표 연산자 사용 ((*p).hp와 동일)
    p->hp -= amount;
}

int main(void)
{
    Player hero = { .id = 1, .hp = 100, .speed = 5.5f }; // 지정 초기화(C99)
    Damage(&hero, 25);
    printf("남은 체력: %d\n", hero.hp);
    return 0;
}
```

### 구조체 메모리 패딩 (Padding & Alignment)

CPU는 메모리를 4바이트 또는 8바이트 경계에 맞춰 읽을 때 가장 빠르기 때문에, 컴파일러는 멤버 사이에 빈 공간(패딩)을 삽입할 수 있다.
* `struct { char a; int b; char c; }`는 `1 + (3패딩) + 4 + 1 + (3패딩) = 12바이트`가 되지만,
* `struct { int b; char a; char c; }`처럼 **큰 타입부터 배치**하면 `4 + 1 + 1 + (2패딩) = 8바이트`로 줄어든다.

---

## 2. 공용체 (`union`)

모든 멤버가 **같은 메모리 공간을 공유**하며, 크기는 가장 큰 멤버의 크기를 따른다. 한 번에 하나의 멤버만 유효하게 쓸 때 메모리를 절약하기 위해 사용한다.

```c
union PacketData
{
    int asInt;
    float asFloat;
    unsigned char bytes[4];
};
```

---

## 3. 열거형 (`enum`)

관련된 정수 상수들에 의미 있는 이름을 붙인다.

```c
typedef enum GameState
{
    STATE_TITLE = 0,
    STATE_PLAYING,
    STATE_PAUSED,
    STATE_GAMEOVER
} GameState;
```

---

## 💡 핵심 요약 (Key Takeaways)

1. 구조체 값 자체는 `.`, 구조체 포인터는 `->`로 멤버에 접근한다.
2. 구조체 크기는 **메모리 정렬(Padding)** 때문에 단순 합보다 클 수 있으며, 멤버 배치 순서에 따라 달라진다.
3. **`union`**은 메모리를 공유하고, **`enum`**은 매직 넘버를 의미 있는 상수로 대체해 가독성을 높인다.
