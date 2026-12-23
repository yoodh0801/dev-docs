[← 이전: 07. 최적화·네트워크](./07_Client_Rendering_Optimization_And_Network.md) | [용어 백과사전 목록](./README.md) | [notes 목록](../README.md)

---

# 08. 프로덕션 · 형상관리 · QA · 플랫폼 · 출시 용어

> **수록 범위:** 게임 스튜디오 개발 프로세스·테스트 단계, 형상관리(Git/Perforce)·CI/CD·크래시 분석, QA 버그 분류·성능 안정성 검증, 플랫폼 인증·빌드 백엔드·현지화(L10n)·접근성 실무 용어를 정리합니다.

---

## 1. 프로덕션 관리 · 테스트 단계 · 스튜디오 문화

* **애자일 (Agile) · 스크럼 (Scrum) · 칸반 (Kanban):** 1~4주 단위의 짧은 주기(**Sprint**)마다 동작하는 결과물을 만들며 피드백을 반영하는 개발 방식(`Scrum`)과, 작업 흐름(To Do → In Progress → Review → Done)의 병목을 시각화해 처리하는 방식(`Kanban`).
* **백로그 (Backlog) & 스토리 포인트 (Story Point):** 아직 구현하지 않은 모든 기능·작업 목록(`Backlog`)과 절대 시간이 아닌 작업 난이도·복잡도의 상대 점수(`Story Point`).
* **핸드오프 (Hand-off):** 기획 → 아트 → 클라이언트 → QA처럼 한 직군의 산출물이 다음 직군으로 넘어가는 인계 지점. 인계 기준(Definition of Done)이 모호하면 재작업이 폭발한다.
* **FGT (Focus Group Test):** 소수의 타깃 유저를 초대해 실제 플레이를 관찰하고 심층 인터뷰로 코어 재미와 UI 직관성을 검증하는 소규모 사전 테스트.
* **CBT (Closed Beta Test) vs OBT (Open Beta Test):**
  * **CBT:** 선발된 제한 인원에게 서버 부하·밸런스·초기 잔존율을 검증하는 비공개 베타.
  * **OBT:** 누구나 참여 가능하며 사실상 정식 출시 직전 대규모 트래픽과 과금/운영을 최종 검증하는 공개 베타(유저 데이터 초기화 없음이 보편적).
* **얼리 액세스 (Early Access):** 미완성 상태에서 유저에게 먼저 공개 판매하며 피드백을 받아 수개월~수년간 정식 버전으로 완성해 나가는 출시 전략(Steam 주류).
* **기술 부채 (Tech Debt) & 버스 팩터 (Bus Factor):**
  * **Tech Debt:** 당장 일정을 맞추기 위해 임시방편으로 짜 둔 코드·구조가 나중에 수정 속도를 크게 깎아 먹는 비용.
  * **Bus Factor:** 프로젝트 핵심 지식을 독점한 인원 수(예: "그 사람 1명이 빠지면 프로젝트가 멈춘다 = Bus Factor 1"). 문서화와 코드 리뷰로 늘려야 한다.
* **크런치 (Crunch):** 출시나 마일스톤 마감 직전 일정 압박으로 장기간 야근·주말 근무를 지속하는 현상(번아웃과 버그 양산을 유발해 현대 프로덕션에서는 스코프 조정을 통한 회피를 지향).

---

## 2. 형상관리 (VCS) · 빌드 파이프라인 · 장애 분석

* **Git + Git LFS vs Perforce (P4V) vs Unity Version Control (Plastic SCM):**
  * **Git (+ LFS):** 텍스트 코드·인디/중소규모에 강하지만, 바이너리 에셋(`.unity`, `.fbx`, `.psd`)이 거대해지면 관리와 동시 편집 충돌 방지가 까다로워 **File Locking**이 필요하다.
  * **Perforce (P4V):** 대용량 바이너리 파일과 수백 기가바이트 에셋을 다루는 대형(AAA) 게임 스튜디오 표준 VCS. 파일 잠금(`Exclusive Checkout`)과 체크인 목록(`Changelist`), 작업 임시 보관(`Shelve`) 기능이 강력하다.
* **체인지리스트 (Changelist) & 셸브 (Shelve):** 아직 커밋/제출하기 전에 로컬 변경 파일들을 작업 주제별로 묶어 두거나(`Changelist`) 서버에 임시 백업해 리뷰/테스트를 공유하는 기능(`Shelve`).
* **`.meta` 파일 & 고아 메타 (Orphaned `.meta`):** Unity에서 에셋·폴더와 1:1로 짝을 이루는 GUID 메타데이터 파일. 파일은 추가했는데 `.meta`를 커밋하지 않거나, 파일만 지우고 `.meta`가 남으면(`Orphaned Meta`) 다른 팀원 PC에서 참조가 깨지거나 경고가 뜬다.
* **CI / CD (Continuous Integration / Continuous Delivery):** 커밋이나 PR이 올라올 때마다 자동으로 빌드, 단위 테스트, 정적 분석을 돌려 깨진 빌드를 조기에 잡아내고(`CI`) 테스트/스토어용 빌드를 자동 패키징(`CD`)하는 파이프라인(GitHub Actions, Jenkins, TeamCity, Unity Build Automation).
* **심볼 파일 (`.pdb` / `dSYM`) & 크래시 덤프 (Crash Dump):** 라이브 빌드에서 크래시가 났을 때 메모리 스냅샷(`.dmp` / `core`)을 함수명과 소스 코드 줄 번호로 해독하기 위해 반드시 빌드 시 아카이빙해야 하는 디버그 심볼 파일(Windows `.pdb`, Apple `dSYM`).

---

## 3. QA · 버그 분류 · 안정성 검증

### 3.1 심각도 (`Severity`) vs 우선순위 (`Priority`)

| 구분 | 의미 | 분류 기준 예시 |
| :--- | :--- | :--- |
| **Severity (심각도)** | 버그가 게임/시스템에 끼치는 **객관적 피해 크기** (QA 판단) | **Blocker/Showstopper**(빌드 불가·진행 불가) → **Critical**(크래시·데이터 손실) → **Major**(핵심 기능 오류) → **Minor**(사소한 UI 어긋남) → **Trivial**(오탈자) |
| **Priority (우선순위)** | 이번 패치에서 **언제까지 고쳐야 하는지 비즈니스 긴급도** (PM/리드 판단) | 예: 로고 오타는 `Severity: Trivial`이지만 법적/브랜딩 문제라면 `Priority: P0(최우선)`가 될 수 있음 |

* **재현 경로 (Repro Steps / Reproduction Rate):** 버그 리포트에 반드시 적어야 하는 재현 순서와 발생 빈도(`Always 100%` / `Frequent` / `Intermittent 간헐적` / `CNR - Could Not Reproduce 재현 불가`).
* **회귀 버그 (Regression Bug):** 이전에 잘 작동하던 기능이나 이미 고쳤던 버그가 다른 수정 때문에 다시 깨지는 현상.
* **스모크 테스트 (Smoke Test) & 새니티 테스트 (Sanity Test):**
  * **Smoke Test:** 매일 아침 생성된 데일리 빌드가 부팅·로그인·스테이지 진입 같은 최소 핵심 흐름을 깨지지 않고 도는지 확인하는 1차 관문 테스트.
  * **Sanity Test:** 특정 버그 수정 패치 후 해당 부분과 인접 기능이 의도대로 고쳐졌는지 빠르게 확인하는 좁은 범위 테스트.
* **소크 테스트 (Soak Test / Endurance Test):** 클라이언트를 몇 시간~며칠 동안 켜 두고 자동 전투·씬 반복 전환을 돌려 **서서히 새는 메모리 누수(Memory Leak), 핸들 고갈, 장기 구동 크래시**를 잡는 내구성 테스트.
* **히치 / 스터터 / 스파이크 (Hitch / Stutter / Spike):** 평균 프레임은 60fps인데 특정 순간(셰이더 컴파일, GC 수거, 대용량 에셋 동기 로드)에만 화면이 0.1~0.5초씩 뚝 끊기는 **프레임 페이싱(Frame Pacing)** 불량 현상.
* **ANR (Application Not Responding) & OOM (Out of Memory):** 모바일(Android/iOS)에서 메인 스레드가 수 초 이상 멈춰 OS가 강제 종료 팝업을 띄우는 현상(`ANR`)과, RAM 한도를 넘어 OS가 앱을 킬(Kill)해 버리는 현상(`OOM`).

---

## 4. 플랫폼 · 빌드 · 인증 · 현지화 · 접근성

* **IL2CPP vs Mono & AOT vs JIT:**
  * **Mono (JIT):** 실행 중(Just-In-Time) 코드를 컴파일해 빌드 속도가 빠르지만 성능·보안·iOS/콘솔 지원에 제약이 있음(개발/에디터 테스트용).
  * **IL2CPP (AOT):** C# 중간 언어(IL)를 C++ 코드로 변환한 뒤 플랫폼 네이티브 바이너리로 사전 컴파일(**Ahead-Of-Time**)해 실행 속도와 역컴파일 보안을 높임(스토어 출시 빌드 표준).
* **코드 스트리핑 (Managed Code Stripping):** IL2CPP 빌드 용량을 줄이기 위해 사용하지 않는 클래스·메서드를 제거하는 과정. *(주의: 리플렉션이나 `UnityEngine.Scripting.Preserve` 없이 동적 호출되는 코드는 잘못 삭제되어 런타임 오류가 날 수 있음).*
* **플랫폼 인증 규정 (TRC / XR / Lotcheck / App Review):** 콘솔(PlayStation `TRC`, Xbox `XR`, Nintendo `Lotcheck`) 및 모바일(Apple App Store, Google Play) 스토어가 출시 전 요구하는 엄격한 기술·정책 준수 기준(컨트롤러 분리 팝업, 저장 중 전원 끄기 안내, 계정 삭제 기능, 세이프 에어리어 등).
* **등급 심의 (Age Rating):** 한국 **GRAC**(게임물관리위원회), 북미 **ESRB**, 유럽 **PEGI**, 일본 **CERO** 등 출시 국가별 연령 등급 심사.
* **I18n (Internationalization, 국제화) vs L10n (Localization, 현지화):**
  * **I18n:** 코드와 UI를 수정하지 않고도 다국어를 수용할 수 있게 구조화하는 설계(문자열 키 테이블 분리, 날짜/통화 포맷, 텍스트 길이 여유, **RTL 아랍어 우→좌 배치** 대응).
  * **L10n:** 특정 국가 언어와 문화적 뉘앙스에 맞춰 번역·폰트·음성·심의 요소를 실제로 적용하는 작업.
* **스트링 테이블 (String Table) & 텍스트 잘림 (Text Truncation / Overflow):** 번역된 문장이 원문보다 길어질 때(예: 영어 `"Save"` → 독일어 `"Speichern"`) UI 버튼 밖으로 글자가 삐져나오거나 말줄임표(`...`)로 잘리는 현상. 한중일(**CJK**) 폰트 아틀라스 용량 관리와 함께 QA 필수 체크 항목이다.
* **접근성 (Accessibility, A11y):** 장애 여부와 무관하게 누구나 게임을 즐길 수 있도록 제공하는 옵션 — 색맹/색약 필터(색상 외 도형·아이콘 병기), 자막 크기/화자 표시, 키 리매핑, 홀드↔토글 전환, 화면 흔들림(Camera Shake)·광과민성 점멸 끄기, 난이도 보조 옵션.

---

## 💡 직군 간 협업 핵심 포인트

1. Unity/Unreal 팀에서 파일이 깨지는 사고의 상당수는 **`.meta` 누락, 공용 씬(`.unity`) 동시 편집, 플랫폼별 줄바꿈/바이너리 잠금 미설정**에서 나온다. Git LFS Lock 또는 Perforce 워크플로우를 온보딩 첫날 문서화해야 한다.
2. 글로벌 출시와 콘솔 심의(TRC/XR/App Review)를 염두에 둔다면, UI 제작 시점부터 **텍스트 130~150% 길이 여유(`L10n`), 화면 안전 영역(`Safe Area`), 계정 삭제/권한 안내, 세이브 실패 대응**을 함께 반영해 출시 막판 대공사를 방지해야 한다.

---

## 🔗 관련 문서

* [← 07. 클라이언트 최적화 · 그래픽스 · 게임 네트워크 용어](./07_Client_Rendering_Optimization_And_Network.md)
* [용어 백과사전 목록](./README.md)
* [가이드: Git LFS (대용량 바이너리 · File Locking)](../../guides/git-lfs.md) · [GitHub 협업 워크플로우](../../guides/github-collaboration.md)
* [개념 정리: MIT 라이선스](../../concepts/mit-license.md) · [서버 프로그래밍 기법(덤프 분석)](../../concepts/server-programming-techniques.md)
