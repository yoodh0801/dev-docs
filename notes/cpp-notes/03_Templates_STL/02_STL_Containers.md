# 02. STL 컨테이너 (`vector`, `array`, `map`, `unordered_map`)

> **학습 목표:** C++ 표준 템플릿 라이브러리(STL) 주요 컨테이너의 내부 자료구조와 성능 특성을 구분해 적재적소에 선택한다.

---

## 1. 주요 컨테이너 비교

| 컨테이너 | 내부 구조 | 탐색 속도 | 삽입/삭제 (중간 / 끝) | 주 사용처 |
| :--- | :--- | :---: | :---: | :--- |
| **`std::array<T, N>`** | 고정 크기 스택 배열 | `O(1)` | 불가 | 크기가 컴파일 타임에 고정된 배열 |
| **`std::vector<T>`** | 동적 연속 메모리 배열 | 인덱스 `O(1)` | `O(N)` / 끝 `O(1)` | **가장 기본적인 컨테이너 1순위** |
| **`std::deque<T>`** | 청크 기반 양방향 배열 | `O(1)` | 앞·끝 `O(1)` | 앞뒤 삽입/삭제가 모두 잦을 때 |
| **`std::list<T>`** | 이중 연결 리스트 | `O(N)` | 위치 알 때 `O(1)` | 반복자 무효화 없이 중간 삽입/삭제 시 |
| **`std::map<K, V>`** | 균형 이진 트리 (Red-Black) | `O(log N)` | `O(log N)` | **키 정렬 유지** 및 범위 검색 필요 시 |
| **`std::unordered_map`** | 해시 테이블 | 평균 `O(1)` | 평균 `O(1)` | 정렬 불필요, **빠른 키 조회** 필요 시 |
| **`std::set` / `unordered_set`** | Red-Black / 해시 | `O(log N)` / `O(1)` | `O(log N)` / `O(1)` | 중복 제거 및 포함 여부 확인 |

---

## 2. `std::vector` 성능 최적화 팁 (`reserve` & `emplace_back`)

```cpp
#include <vector>
#include <string>

int main()
{
    std::vector<std::string> names;
    names.reserve(100); // 재할당과 복사를 막기 위해 예상 크기를 미리 확보

    names.emplace_back("Warrior"); // 임시 객체 생성 없이 컨테이너 내부에 직접 생성
    return 0;
}
```

> **주의:** `vector`에 원소를 `push_back` 하다가 용량(`capacity`)이 초과되어 재할당이 일어나면, 기존에 저장해 둔 포인터와 반복자(Iterator)가 모두 무효화된다.

---

## 💡 핵심 요약 (Key Takeaways)

1. 특별한 이유가 없다면 캐시 효율이 가장 좋은 **`std::vector`**를 기본 선택으로 삼는다.
2. 키 정렬이나 범위 탐색이 필요하면 `std::map`, 단순 고속 조회면 **`std::unordered_map`**을 선택한다.
3. `vector` 크기를 대략 알 때는 **`reserve()`**로 재할당을 줄이고, 직접 생성 시 **`emplace_back()`**을 활용한다.
