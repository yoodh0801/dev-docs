[← 방법론 & 규격 목록](../README.md) | [용어 백과: 01. 기획 & 메커니즘](../../game-development-terminology-notes/01_Game_Design_And_Mechanics.md) | [다음: 02. 다직군 협업 & 핸드오프 →](./02_Cross_Discipline_Handoff_Workflow.md)

---

# 01. 게임 개발 수명주기 & 마일스톤 게이트 방법론

> **목적:** 아이디어 착수부터 프로토타입, 버티컬 슬라이스, 알파·베타, 라이브 서비스까지 각 단계에서 **"무엇을 검증하고 무엇을 버릴 것인가"**를 명확한 게이트(Gate) 기준으로 관리하는 실무 프로덕션 방법론을 정리합니다.

---

## 1. 게임 개발 5단계 수명주기 전체 흐름

게임 개발은 일반 웹/앱과 달리 **"정량 요구사항 충족"뿐 아니라 "실제로 플레이했을 때 재미있는가(Feel & Flow)"**를 검증해야 하므로, 불확실성을 단계적으로 제거하는 게이트 기반 반복 모델이 핵심입니다.

```text
[1. Concept / Pitch] ──▶ [2. Pre-Production] ──▶ [3. Production] ──▶ [4. Stabilization] ──▶ [5. Launch & LiveOps]
 • High Concept           • Prototype             • Full Content      • Beta / Feature Lock   • Soft Launch / OBT
 • Core Pillars           • First Playable (FP)   • Alpha (기능 완성)  • QA / Soak Test        • Patch / Hotfix
 • One-Pager              • Vertical Slice (VS)   • Art/Audio Passes  • Gold Master (GM)      • Seasonal Events
                          • Horizontal Slice
```

---

## 2. 마일스톤 단계별 목표 및 통과 게이트 (Gate Criteria)

| 마일스톤 | 핵심 질문 (검증 목표) | 필수 산출물 및 통과 게이트 (Exit Criteria) | 절대 하지 말아야 할 일 (Anti-Pattern) |
| :--- | :--- | :--- | :--- |
| **1. Concept & Pitch** | "누구에게 어떤 독특한 재미를 주는가?" | • `One-Pager` / `Pitch Deck`<br>• **Core Pillars 3~4개** 확정<br>• 타깃 플랫폼·BM·예상 스코프 합의 | 문서만 100페이지짜리 GDD를 먼저 쓰느라 손에 잡히는 검증이 늦어지는 것 |
| **2. Prototype** | "이 핵심 메커니즘(`Core Loop`)이 정말 재미있는가?" | • **Temp Art / Greybox** 기반 초고속 플레이 빌드<br>• 핵심 조작·전투·퍼즐의 재미 검증<br>• 재미없으면 과감히 피벗(Pivot) 또는 폐기 | 프로토타입 단계부터 고품질 3D 모델링·UI·사운드·아키텍처 완벽주의에 빠지는 것 |
| **3. First Playable (FP)** | "기본 조작과 최소 규칙이 끊김 없이 한 판 돌아가는가?" | • `Character Metrics` 및 기본 조작/물리 확정<br>• 시작 → 플레이 → 승패/재시작 최소 루프 동작 | 부가 콘텐츠(업적·상점·서브 퀘스트)를 미리 붙이는 것 |
| **4. Vertical Slice (VS)** | "최종 출시 품질의 1개 조각이 얼마나 비용과 시간이 드는가?" | • **1개 스테이지/보스**를 최종 아트·조명·VFX·사운드·UI 수준으로 완성<br>• 실제 제작 공수·성능 예산(`Frame Budget`) 실측<br>• 전 직군 제작 파이프라인 검증 | VS를 전체 본편 분량으로 착각해 끝없이 범위를 늘리는 것 |
| **5. Horizontal Slice** | "타이틀부터 보상·상점·종료까지 전체 흐름이 이어지는가?" | • `Meta Loop` 및 씬 전환·세이브/로드 골격 연결<br>• 전체 화면 플로우 및 네트워크/DB 기본 연동 | 각 화면 디테일만 파고 전체 흐름 연결을 뒤로 미루는 것 |
| **6. Alpha** | "기획된 모든 시스템이 구현되었는가?" | • **Feature Complete** (모든 핵심 기능 구현)<br>• 전 시스템 `Greybox` 또는 `First Pass` 수준 동작<br>• 주요 툴·로컬라이제이션(`I18n`) 파이프라인 가동 | 핵심 시스템이 계속 추가/변경되면서 안정화 일정을 잠식하는 것 |
| **7. Beta** | "콘텐츠가 다 채워졌고 출시 가능한 안정성인가?" | • **Content Complete & Feature Lock** (신규 기능 추가 동결)<br>• 밸런스 조정, 성능 최적화, `Smoke/Soak Test` 통과<br>• `Blocker/Critical` 버그 0건 | 베타 단계에서 새로운 기능이나 대규모 시스템 개편을 밀어 넣는 것 |
| **8. Gold Master (GM)** | "플랫폼 심의와 출시 준비가 끝났는가?" | • 스토어 인증(`TRC/XR/App Review`)·등급 심의 통과<br>• `IL2CPP` 출시 빌드 + 심볼(`.pdb`/`dSYM`) 아카이빙 완료 | 심볼 파일 백업 없이 배포하거나 직전 무리한 코드 수정 강행 |

---

## 3. 스코프 크립 (`Scope Creep`) 통제와 애자일 운영 전략

게임 프로젝트가 실패하는 가장 흔한 원인은 기술 부족보다 **일정 후반까지 계속 기능이 늘어나는 `Scope Creep`**입니다.

### 3.1 스코프 통제 3원칙
1. **코어 필라(Core Pillars) 필터링:** 새로운 기능 아이디어가 들어오면 *"우리의 Core Pillars 3가지 중 어디에 직접 기여하는가?"*를 먼저 묻고, 해당 없으면 과감히 **Out of Scope(차기 마일스톤 또는 DLC)**로 보냅니다.
2. **동등 교환(Trade-off) 규칙:** 마일스톤 도중 새 기능 A를 반드시 넣어야 한다면, 같은 공수 크기의 기존 예정 기능 B를 백로그에서 빼거나 우선순위를 내립니다.
3. **Art Pass 분리:** 배경·캐릭터를 처음부터 최종 품질로 깎지 않고 `Blockout → First Pass → Second Pass → Polish Pass`로 나누어, 일정이 밀려도 최소 플레이 가능 품질을 항상 확보합니다.

### 3.2 게임 스튜디오형 애자일 (Scrum + Kanban 하이브리드)
* **Pre-Production (탐색기) → Kanban / 1주 실험 스프린트:** 프로토타입과 `Vertical Slice` 단계는 불확실성이 커서 고정 계획보다 빠른 실험·폐기·피드백 주기가 유리합니다.
* **Production (양산기) → Scrum (2주 Sprint) + 마일스톤 게이트:** `Alpha` 이후 대량 에셋·콘텐츠 양산 단계에서는 `Sprint`마다 `Cross-Functional Team`(기획+아트+클라+QA 소규모 Feature Team)이 동작하는 기능을 완성하고 리뷰(`Playtest`)로 검증합니다.
* **Stabilization / LiveOps (안정화·운영기) → Kanban + 버그 트리아지:** `Beta` 이후에는 신규 개발보다 `Severity/Priority` 기반 버그 처리, `Hotfix`, `Remote Config` 운영이 중심이므로 작업 흐름 제한(WIP Limit) 중심의 칸반 보드가 효과적입니다.

---

## 4. 마일스톤 리뷰 및 포스트모템 (`Postmortem`) 운영

각 마일스톤(특히 VS, Alpha, Soft Launch, 정식 출시) 종료 시에는 다음 3가지 기록을 남깁니다.
1. **실측 데이터 비교:** 계획 공수 vs 실제 공수, 목표 성능(`16.67ms`) vs 실측 프레임, `D1/D7 Retention` 예측 vs 실제 수치.
2. **Keep / Problem / Try 회고:** 잘 작동한 협업 파이프라인(`Keep`), 병목이나 재작업을 부른 원인(`Problem`), 다음 마일스톤에서 바꿀 규칙(`Try`).
3. **규격 문서 갱신:** 회고에서 드러난 누락 규칙(예: 피벗 기준 불일치, `.meta` 누락)은 즉시 [규격 문서 템플릿](../02_Spec_Templates/01_Game_Design_And_Level_Spec_Template.md)과 팀 체크리스트에 반영합니다.

---

## 🔗 관련 문서

* [02. 다직군 협업 & 핸드오프(Hand-off) 파이프라인 →](./02_Cross_Discipline_Handoff_Workflow.md)
* [기획 & 레벨 디자인 규격서 템플릿](../02_Spec_Templates/01_Game_Design_And_Level_Spec_Template.md)
* [용어 백과: 01. 기획 & 메커니즘](../../game-development-terminology-notes/01_Game_Design_And_Mechanics.md) · [08. 프로덕션 & QA](../../game-development-terminology-notes/08_Production_QA_Platform_And_Release.md)
