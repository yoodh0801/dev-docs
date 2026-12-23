[← notes 목록](../README.md) | [dev-docs 홈](../../README.md) | [게임 개발 실무 용어 백과사전](../game-development-terminology-notes/README.md) | [게임 개발 개념 라이브러리](../game-concepts-notes/README.md)

---

# 📐 게임 개발 방법론 & 실무 규격 문서 템플릿 (Game Development Methodology & Spec Templates)

[게임 개발 실무 용어 백과사전](../game-development-terminology-notes/README.md)에서 정리한 **기획 · 시스템/경제 · 아트 · 연출/VFX · 사운드 · 프로그래밍/네트워크 · QA/출시** 전 분야의 실무 개념을 실제 스튜디오 개발 공정에 적용하기 위한 **개발 방법론 가이드**와 **복사용 규격 문서(Spec) 템플릿** 모음입니다.

용어만 아는 단계를 넘어, **직군 간 핸드오프(Hand-off) 기준, 마일스톤 게이트, 성능·에셋 수치 규격, QA·출시 검증 체크리스트**를 프로젝트 초기에 문서로 합의할 때 바로 활용할 수 있도록 구성했습니다.

---

## 📚 구성 목차

### 🧭 1부. 게임 개발 방법론 (`01_Methodologies`)

| 번호 | 문서 | 다루는 핵심 방법론 | 연계 용어 사전 |
| :---: | :--- | :--- | :--- |
| **01** | [게임 개발 수명주기 & 마일스톤 게이트 방법론](./01_Methodologies/01_Production_Lifecycle_And_Milestones.md) | Prototype → FP → Vertical/Horizontal Slice → Alpha → Beta → GM → LiveOps 단계별 게이트 기준, `Scope Creep` 통제, Scrum/Kanban 결합 | [01. 기획](../game-development-terminology-notes/01_Game_Design_And_Mechanics.md) · [08. 프로덕션](../game-development-terminology-notes/08_Production_QA_Platform_And_Release.md) |
| **02** | [다직군 협업 & 핸드오프(Hand-off) 파이프라인](./01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md) | 기획·아트·연출·사운드·클라이언트·서버·QA 간 DoD 기준, `Character Metrics` 합의, 에셋/VCS(`.meta`/LFS/Perforce) 운영, FGT·Postmortem 루프 | [01. 기획](../game-development-terminology-notes/01_Game_Design_And_Mechanics.md) · [03. 아트](../game-development-terminology-notes/03_Game_Art_3D_2D_And_Animation.md) · [08. 프로덕션](../game-development-terminology-notes/08_Production_QA_Platform_And_Release.md) |
| **03** | [데이터 주도 설계 · 경제 밸런싱 · 라이브옵스 방법론](./01_Methodologies/03_Data_Driven_And_Balance_Methodology.md) | `Master/Dynamic` 분리, `Soft/Hard Cap`·수확 체감(`DR`), `PRD/Pity` 시뮬레이션, `Faucet/Sink` 경제 감시, KPI(`Retention/LTV`)·`Remote Config`·`Kill Switch` | [02. 시스템·라이브옵스](../game-development-terminology-notes/02_Game_Systems_Economy_And_LiveOps.md) |
| **04** | [성능 예산 · 최적화 · QA 검증 방법론](./01_Methodologies/04_Performance_Budget_And_QA_Verification.md) | 타깃 플랫폼별 프레임/메모리/아트/사운드 예산 책정, `CPU vs GPU Bound` 프로파일링 루틴, QA 테스트 피라미드(`Smoke/Sanity/Soak`), `IL2CPP/L10n/TRC` 출시 게이트 | [04. 연출](../game-development-terminology-notes/04_Directing_Lighting_VFX_And_Camera.md) · [05. 사운드](../game-development-terminology-notes/05_Game_Audio_And_Sound_Design.md) · [07. 최적화·네트워크](../game-development-terminology-notes/07_Client_Rendering_Optimization_And_Network.md) |

### 📋 2부. 실무 규격 문서 템플릿 (`02_Spec_Templates`)

| 번호 | 템플릿 문서 | 포함된 복사용 규격 양식 |
| :---: | :--- | :--- |
| **01** | [기획 & 레벨 디자인 규격서 템플릿](./02_Spec_Templates/01_Game_Design_And_Level_Spec_Template.md) | One-Pager(Core Pillars), 기능 상세 기획서(Feature Spec), 전투 프레임·판정(`Hitbox/Hitstop/Input Buffer`) 규격서, 레벨 & `Character Metrics` 규격서 |
| **02** | [시스템 테이블 · 경제 · 라이브옵스 규격서 템플릿](./02_Spec_Templates/02_System_Data_And_LiveOps_Spec_Template.md) | 마스터 데이터 테이블 스키마 명세서, 확률·천장·`Faucet/Sink` 경제 균형표, Telemetry 이벤트 & `Remote Config / Kill Switch` 명세서 |
| **03** | [아트 바이블 · 3D/2D 에셋 · 애니메이션 규격서 템플릿](./02_Spec_Templates/03_Art_Asset_And_Animation_Spec_Template.md) | 아트 바이블 요약서, 3D 메시·UV·`ORM/MRAO`·압축(`BCn/ASTC`)·`LOD` 규격서, 2D/픽셀(`PPU/9-Slice`) 규격서, 리깅·`Anim Notify` 동기화 시트 |
| **04** | [연출 · 라이팅 · VFX · 사운드 규격서 템플릿](./02_Spec_Templates/04_Directing_VFX_And_Audio_Spec_Template.md) | 씬 룩뎁·라이팅 규격서, VFX 파티클·`Overdraw`·`Telegraph` 규격서, 카메라·컷신 큐시트, 사운드·`LUFS/Bus/Ducking/Voice Limit/Load Type` 규격서 |
| **05** | [기술 설계(TDD) · 렌더링 예산 · 네트워크 규격서 템플릿](./02_Spec_Templates/05_Technical_Architecture_And_Network_Spec_Template.md) | 클라이언트 기술 설계서(TDD), 렌더링·프레임 성능 예산표(`Draw Call/GC Alloc`), 멀티플레이어 넷코드(`Authoritative/Prediction/Lag Comp/AOI`) 규격서 |
| **06** | [QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트](./02_Spec_Templates/06_QA_TestPlan_VCS_And_Release_Checklist_Template.md) | QA 테스트 플랜·버그 리포트 양식(`Severity/Priority/Repro`), VCS(`Git LFS/Perforce`/`.meta`)·심볼 아카이빙 규칙, 플랫폼(`TRC/IL2CPP/L10n/A11y`) 출시 게이트 |

---

## 📁 디렉터리 구조

```text
game-development-methodology-notes/
├── README.md
├── 01_Methodologies/
│   ├── 01_Production_Lifecycle_And_Milestones.md
│   ├── 02_Cross_Discipline_Handoff_Workflow.md
│   ├── 03_Data_Driven_And_Balance_Methodology.md
│   └── 04_Performance_Budget_And_QA_Verification.md
└── 02_Spec_Templates/
    ├── 01_Game_Design_And_Level_Spec_Template.md
    ├── 02_System_Data_And_LiveOps_Spec_Template.md
    ├── 03_Art_Asset_And_Animation_Spec_Template.md
    ├── 04_Directing_VFX_And_Audio_Spec_Template.md
    ├── 05_Technical_Architecture_And_Network_Spec_Template.md
    └── 06_QA_TestPlan_VCS_And_Release_Checklist_Template.md
```
