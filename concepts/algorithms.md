[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [자료구조 개념](./data-structures.md) | [클라이언트 로드맵](../notes/game-developer-roadmap-notes/02_Client_Roadmap.md)

---

# 💡 핵심 알고리즘 (탐색 · 정렬 · 그래프 · 최적화)

> **핵심 요약:** 알고리즘은 입력 데이터를 원하는 결과로 변환하는 절차이며, 문제 구조(정렬 여부, 가중치 유무, 최적 부분 구조)에 맞는 탐색·정렬·최적화 기법을 적용해 계산량을 획기적으로 줄일 수 있습니다.

* **분류:** CS 기초 / 알고리즘 (Algorithms)
* **관련 키워드:** `#BinarySearch` `#Sorting` `#BFS` `#DFS` `#Dijkstra` `#AStar` `#DP` `#Greedy`

---

## 1. 개요 및 등장 배경 (Why)

무작정 모든 경우의 수를 확인하는 완전 탐색(Brute Force)은 입력 크기 $N$이 조금만 커져도 실시간 응답(예: 게임의 60fps = 프레임당 16.6ms 예산)을 맞출 수 없습니다.

* 정렬된 데이터에서 **이진 탐색**을 쓰면 100만 개 데이터도 최대 20번 비교만으로 찾을 수 있고,
* 2D/3D 맵 길찾기에서는 모든 칸을 도는 대신 휴리스틱을 결합한 **`A*`** 알고리즘으로 탐색 범위를 크게 줄일 수 있습니다.

---

## 2. 주요 알고리즘 분류와 동작 원리 (How)

### 2.1 탐색 알고리즘 (Searching)

* **선형 탐색 (Linear Search, `O(N)`):** 처음부터 끝까지 순서대로 확인. 정렬되지 않았거나 크기가 작을 때 사용합니다.
* **이진 탐색 (Binary Search, `O(log N)`):** **정렬된 배열**에서 중간값을 기준으로 탐색 범위를 절반씩 줄여 나갑니다.
* **매개변수 탐색 (Parametric Search):** 최적화 문제를 결정 문제("값 $X$로 조건을 만족하는가?")로 바꿔 이진 탐색으로 최적 경계를 찾습니다.

### 2.2 정렬 알고리즘 (Sorting)

* **단순 정렬 (`O(N²)`):** 버블(Bubble), 선택(Selection), 삽입(Insertion) 정렬. 거의 정렬된 아주 작은 배열(`N < 32`)에서는 오버헤드가 적어 삽입 정렬이 빠릅니다.
* **효율적 비교 정렬 (`O(N log N)`):**
  * **퀵 정렬 (Quick Sort):** 피벗 기준 분할 정복. 평균 매우 빠르고 추가 메모리가 적지만 최악 `O(N²)`, 불안정(Unstable) 정렬입니다.
  * **병합 정렬 (Merge Sort):** 항상 `O(N log N)` 보장, 안정(Stable) 정렬이지만 `O(N)` 추가 메모리 사용.
  * **팀 정렬 (Timsort) / 인트로 정렬 (Introsort):** 실무 언어 표준 라이브러리(Python/Java `Timsort`, C++ `std::sort`/C# `Array.Sort` `Introsort`)는 퀵·병합·힙·삽입 정렬을 혼합해 최악 케이스를 방지합니다.

### 2.3 그래프 탐색 및 최단 경로 (Graph & Pathfinding)

```text
가중치 없음 ──────────────────▶ BFS (최단 거리/최소 이동 횟수 보장)
                                DFS (연결 요소, 사이클 탐지, 백트래킹)
가중치 있음 (음수 간선 없음) ──▶ Dijkstra (시작점 → 모든 정점 최단 경로)
목표 지점(Goal) 명확 + 휴리스틱 ─▶ A* (게임 맵/타일 길찾기 표준)
```

* **DFS (깊이 우선 탐색, `O(V + E)`):** 스택/재귀 사용. 경로 존재 여부, 백트래킹, 위상 정렬에 적합합니다.
* **BFS (너비 우선 탐색, `O(V + E)`):** 큐 사용. 가중치가 동일한 그래프에서 **최단 거리**를 보장합니다.
* **다익스트라 (Dijkstra, `O((V + E) log V)`):** 우선순위 큐를 이용해 간선 가중치(비용)가 음수가 아닐 때 최단 경로를 찾습니다.
* **`A*` (A-Star):** `f(n) = g(n) + h(n)` (출발점까지 실제 비용 $g$ + 목적지까지 추정 비용 휴리스틱 $h$)를 사용해 목적지 방향으로 우선 탐색합니다. 게임 클라이언트 길찾기의 핵심입니다.

### 2.4 최적화 패러다임 (DP · Greedy · Two Pointers)

* **탐욕법 (Greedy):** 매 단계에서 당장 최선인 선택을 고르는 방식. 탐욕 선택 속성이 성립할 때만 전역 최적해를 보장합니다(예: 다익스트라, 크루스칼 MST).
* **동적 계획법 (Dynamic Programming, DP):** 큰 문제를 겹치는 작은 부분 문제(Overlapping Subproblems)로 나누고 결과(Memoization / Tabulation)를 재사용해 중복 계산을 제거합니다.
* **투 포인터 / 슬라이딩 윈도우 (`O(N)`):** 배열 위에서 두 포인터를 이동시키며 연속 구간 조건을 빠르게 계산합니다.

---

## 3. 대표 알고리즘 비교

| 알고리즘 | 시간 복잡도 | 공간 복잡도 | 특징 및 주의점 |
| :--- | :---: | :---: | :--- |
| **이진 탐색** | `O(log N)` | `O(1)` | 데이터가 사전에 정렬되어 있어야 함 |
| **퀵 정렬** | 평균 `O(N log N)` | `O(log N)` | 캐시 효율 우수, 최악 `O(N²)` 가능 |
| **병합 정렬** | 항상 `O(N log N)` | `O(N)` | 동일 값 순서 유지(Stable Sort) |
| **DFS / BFS** | `O(V + E)` | `O(V)` | 방문 체크(`visited`) 누락 시 무한 루프 |
| **Dijkstra** | `O((V + E) log V)` | `O(V)` | 음수 간선 포함 시 사용 불가 |
| **`A*`** | 휴리스틱에 의존 | `O(V)` | $h(n)$이 실제 거리를 과대평가하지 않아야(Admissible) 최단 경로 보장 |

---

## 4. 예제 코드 (이진 탐색 & BFS 기본 형태)

```csharp
// 1. 정렬된 배열에서 이진 탐색 (O(log N))
int BinarySearch(int[] sorted, int target)
{
    int left = 0, right = sorted.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2; // (left + right) 오버플로우 방지
        if (sorted[mid] == target) return mid;
        if (sorted[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **중간값 계산 오버플로우:** `(left + right) / 2`는 `left + right`가 `int.MaxValue`를 넘길 수 있으므로 `left + (right - left) / 2`로 작성하는 것이 안전합니다.
* **재귀 깊이 제한 (Stack Overflow):** 그래프 크기가 크거나 깊은 트리에서 재귀 DFS를 돌리면 콜 스택이 넘칠 수 있으므로 반복문 + 명시적 `Stack`으로 전환하는 편이 안전합니다.
* **직접 구현 전 표준 라이브러리 활용:** 실무에서는 직접 정렬을 짜기보다 언어 표준 라이브러리(`List.Sort`, `Array.Sort`, `std::sort`)를 사용하고, 알고리즘 원리는 커스텀 비교자·성능 병목 분석·특수 탐색(`A*`, 공간 분할)에 집중해 활용합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. 정렬된 데이터에는 **이진 탐색(`O(log N)`)**, 가중치 없는 최단 경로에는 **BFS**, 가중치 있는 길찾기에는 **Dijkstra / `A*`**를 적용합니다.
2. **DP**는 중복 부분 문제를 메모이제이션으로 해결하고, **Greedy**는 지역 최적이 전역 최적으로 이어질 때만 적용할 수 있습니다.
3. 실제 코드에서는 **시간·공간 복잡도**와 더불어 **오버플로우·재귀 깊이·캐시 효율**을 함께 챙겨야 합니다.

---

## 🔗 참고 자료

- [Visualgo (자료구조·알고리즘 시각화)](https://visualgo.net/)
- [Red Blob Games - Introduction to A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- 관련 문서: [자료구조 개념 정리](./data-structures.md) · [클라이언트 로드맵 (Game AI)](../notes/game-developer-roadmap-notes/02_Client_Roadmap.md)
