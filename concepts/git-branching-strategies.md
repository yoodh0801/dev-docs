[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](./git.md) | [GitHub 협업 가이드](../guides/github-collaboration.md)

---

# 💡 Git 브랜치 전략 (Git Flow · GitHub Flow · Trunk-Based)

> **핵심 요약:** 브랜치 전략은 팀원들이 어떤 규칙으로 브랜치를 생성하고 병합하며 배포할지를 정한 협업 약속으로, 프로젝트 규모와 배포 주기에 맞춰 선택해야 합니다.

* **분류:** 개발 도구 / 버전 관리 · 협업 워크플로우
* **관련 키워드:** `#Git` `#BranchingStrategy` `#GitFlow` `#GitHubFlow` `#TrunkBased` `#Merge`

---

## 1. 개요 및 등장 배경 (Why)

Git에서는 브랜치 생성과 전환이 매우 가볍지만, 정해진 규칙 없이 각자 브랜치를 만들고 병합하면 다음과 같은 문제가 발생합니다.

* 현재 **배포 중인 안정 코드**와 **개발 중인 미완성 코드**가 뒤섞임
* 긴급 버그 수정(Hotfix)이 필요할 때 어느 시점에서 분기해야 하는지 불명확함
* 장기 브랜치들이 방치되면서 대규모 병합 충돌(Merge Conflict)이 반복됨

이를 방지하기 위해 팀의 배포 주기와 품질 관리 방식에 맞는 **브랜치 전략**을 정해 운영합니다.

---

## 2. 주요 브랜치 전략과 동작 구조 (How)

### 2.1 Git Flow

명확한 릴리즈 주기와 다중 버전 유지보수가 필요한 프로젝트에 적합한 전통적 전략입니다.

```text
main     ──●──────────────────────────●──────────●── (실제 배포 이력)
            \                        /          /
release      \              ●───●───●          / (릴리즈 준비/버그 수정)
              \            /                  /
develop  ──────●───●───●──●────●───●─────────●──── (통합 개발 브랜치)
                    \         /              ▲
feature              ●───●───●               │
                                    hotfix ──●── (긴급 수정 후 main & develop 반영)
```

* **`main` (상시 유지):** 실제 프로덕션에 배포된 안정 상태만 유지합니다.
* **`develop` (상시 유지):** 다음 릴리즈를 위한 개발 기능이 모이는 통합 브랜치입니다.
* **`feature/*` (임시):** 신규 기능 개발용 (`develop`에서 분기 → `develop`으로 병합).
* **`release/*` (임시):** 배포 직전 QA, 버전 태깅, 사소한 버그 수정을 수행합니다.
* **`hotfix/*` (임시):** 운영 중인 `main`의 긴급 장애 수정 후 `main`과 `develop` 모두에 반영합니다.

### 2.2 GitHub Flow

지속적 배포(CD) 환경에 맞춰 구조를 단순화한 전략입니다.

```text
main          ──●───────────●──────────────●── (항상 배포 가능한 상태)
                 \         /              /
feature/login     ●───●───● (PR & Review)/
                                        /
fix/typo                        ●──────●
```

* **`main` 단일 상시 브랜치:** `main`은 언제든 배포 가능해야 합니다.
* **작업 절차:** `main`에서 기능/수정 브랜치를 생성 → 작업 및 커밋 → **Pull Request(PR)** 생성 → 코드 리뷰 및 CI 테스트 통과 → `main`에 병합 후 즉시 배포합니다.

### 2.3 Trunk-Based Development (TBD)

모든 개발자가 하나의 중심 브랜치(`main` 또는 `trunk`)에 매우 작은 단위로 자주 통합하는 전략입니다.

```text
main   ──●───●───●───●───●───●───●── (짧은 주기의 지속적 통합)
          \ /     \ /     \ /
short      ●       ●       ● (수시간~1~2일 내 짧은 수명 브랜치 또는 직접 커밋)
```

* 장기 브랜치를 두지 않고 **짧은 수명의 브랜치(1~2일 이내)**를 빠르게 `main`에 합칩니다.
* 미완성 기능이 노출되지 않도록 **Feature Flag(기능 토글)**와 강력한 **자동화 테스트/CI**가 함께 운영됩니다.

---

## 3. 전략 비교 및 병합 방식 선택

### 3.1 브랜치 전략 비교

| 구분 | Git Flow | GitHub Flow | Trunk-Based Development |
| :--- | :--- | :--- | :--- |
| **상시 브랜치** | `main`, `develop` | `main` | `main` (`trunk`) |
| **복잡도** | 높음 | 낮음 | 매우 낮음 (단, CI/테스트 요구 높음) |
| **배포 주기** | 정기 릴리즈 / 버전 단위 배포 | 수시 배포 / PR 머지 단위 | 매우 잦은 배포 (CI/CD 자동화) |
| **장점** | 릴리즈·핫픽스 구분이 명확함 | 배우기 쉽고 PR 중심 협업에 적합 | 병합 충돌 최소화, 빠른 피드백 |
| **단점** | 브랜치 관리 비용 및 충돌 부담 큼 | 다중 버전 동시 지원에 불리 | 테스트 자동화 미비 시 `main` 불안정 |
| **적합한 사례** | 패키지 게임/앱 스토어 심사 배포, 다중 버전 유지 | 웹 서비스, 소규모~중규모 팀 | 대규모 상시 통합, 성숙한 CI/CD 팀 |

### 3.2 Git 병합(Merge) 방식 비교

| 병합 방식 | 동작 결과 | 추천 상황 |
| :--- | :--- | :--- |
| **Merge Commit (`--no-ff`)** | 브랜치의 모든 커밋을 유지하고 병합 커밋 1개를 추가 | 어떤 기능 브랜치가 언제 합쳐졌는지 이력을 명확히 남길 때 |
| **Fast-Forward** | 대상 브랜치 포인터만 앞으로 이동 (병합 커밋 없음) | 선형 이력을 원할 때 (`main`이 그 사이 앞서가지 않았을 때) |
| **Squash & Merge** | 기능 브랜치의 자잘한 커밋들을 1개 커밋으로 합쳐 반영 | PR 단위로 깔끔한 커밋 1개만 `main`에 남기고 싶을 때 |
| **Rebase & Merge** | 기능 브랜치 커밋들을 `main` 최신 위로 재배치해 선형 반영 | 각 커밋의 의미를 살리면서도 직선 히스토리를 유지할 때 |

---

## 4. 예제 코드 (GitHub Flow 기본 흐름)

```bash
# 1. 항상 최신 main에서 작업 브랜치 생성
git switch main
git pull origin main
git switch -c feat/inventory-ui

# 2. 작업 후 작은 단위로 커밋 및 푸시
git add .
git commit -m "feat: add inventory slot grid layout"
git push -u origin feat/inventory-ui

# 3. GitHub에서 PR 생성 → 리뷰/CI 통과 후 병합 (예: Squash & Merge)
# 4. 병합 완료 후 로컬 정리
git switch main
git pull origin main
git branch -d feat/inventory-ui
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **무조건 Git Flow가 정답은 아님:** 소규모 팀이나 수시 배포 환경에 Git Flow를 그대로 도입하면 `develop`/`release` 동기화 비용만 커질 수 있습니다. 처음에는 **GitHub Flow**로 시작해 필요할 때 릴리즈 브랜치를 추가하는 편이 실용적입니다.
* **브랜치 수명은 짧게 유지:** 어떤 전략을 쓰든 브랜치를 오래 묵힐수록 충돌 해결 비용이 기하급수적으로 커집니다. 큰 기능도 작은 PR 단위로 쪼개 자주 병합하는 것이 좋습니다.
* **브랜치 네이밍 규칙 통일:** `feat/...`, `fix/...`, `docs/...`, `refactor/...`, `hotfix/...`처럼 접두사를 통일하면 브랜치 목적을 한눈에 파악할 수 있습니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **Git Flow**는 명확한 버전 릴리즈·핫픽스 관리에, **GitHub Flow**는 단순하고 빠른 PR 기반 배포에, **Trunk-Based**는 빈번한 통합과 자동화 테스트 환경에 적합합니다.
2. 병합 방식(**Merge Commit / Squash / Rebase**)은 `main` 히스토리를 어떻게 읽고 관리할지 팀 합의에 따라 선택합니다.
3. 어떤 전략이든 **브랜치를 작고 짧게 유지**하는 것이 충돌을 줄이는 가장 확실한 방법입니다.

---

## 🔗 참고 자료

- [A successful Git branching model (Git Flow 원문)](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Docs - GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)
- 관련 문서: [Git 개념 정리](./git.md) · [GitHub 협업 워크플로우 가이드](../guides/github-collaboration.md)
