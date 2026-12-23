[← notes 목록](../README.md) | [dev-docs 홈](../../README.md) | [방법론 & 규격 템플릿](../game-development-methodology-notes/README.md) | [게임 개발 개념 라이브러리](../game-concepts-notes/README.md) | [게임 개발자 로드맵](../game-developer-roadmap-notes/README.md)

---

# 📖 게임 개발 실무 용어 백과사전 (Game Development Terminology Encyclopedia)

게임 개발 현장(**기획 · 시스템/경제 · 아트 · 연출/VFX · 사운드 · 프로그래밍 · 렌더링/네트워크 · QA/라이브옵스/출시**)에서 직군 간 소통과 문서 작성에 실제로 쓰이는 핵심 전문 용어를 분야별로 정리한 실무 레퍼런스 백과사전입니다.

단순 사전적 정의에 그치지 않고, **영문 원어·관용 약어·현업 사용 맥락·자주 헷갈리는 개념 비교·타 직군 협업 시 주의점**까지 함께 정리했습니다.

---

## 📚 분야별 권별 목차 (총 8권)

| 권 | 문서 | 주요 수록 분야 |
| :---: | :--- | :--- |
| **01** | [게임 기획 · 레벨 디자인 · 메커니즘 용어](./01_Game_Design_And_Mechanics.md) | 기획 문서(GDD·VS), 코어 루프·페이싱·온보딩, 전투 프레임·히트박스·조작감, 레벨 디자인, 내러티브·UX |
| **02** | [시스템 기획 · 경제 · 밸런싱 · 라이브옵스 용어](./02_Game_Systems_Economy_And_LiveOps.md) | 데이터 테이블·확률·보정(천장), Faucet/Sink·재화 경제, BM·KPI 지표(ARPU·LTV·리텐션), 라이브옵스·매치메이킹·안티치트 |
| **03** | [게임 아트 (3D · 2D · 리깅 · 애니메이션) 용어](./03_Game_Art_3D_2D_And_Animation.md) | 컨셉·아트 바이블, 3D 토폴로지·트림시트·UV, PBR·채널 패킹·텍스처 압축, 2D 픽셀/9-Slice/Spine, 리깅·FK/IK·모션 |
| **04** | [연출 · 라이팅 · 셰이더 · VFX · 카메라 용어](./04_Directing_Lighting_VFX_And_Camera.md) | 실시간/베이크 라이팅·포스트 프로세싱, 셰이더·스텐실·툰 셰이딩, 파티클·플립북·오버드로우, 카메라 워킹·시네마틱·주스 |
| **05** | [게임 사운드 · 오디오 디자인 · 미들웨어 용어](./05_Game_Audio_And_Sound_Design.md) | Foley·SFX·Ambience·Stinger, 샘플레이트·LUFS·ADSR, EQ·더킹·리버브, 적응형 음악·거리 감쇠·Wwise/FMOD·보이스 제한 |
| **06** | [게임 프로그래밍 · 엔진 구조 · 수학/물리/AI 용어](./06_Game_Programming_Engine_And_Architecture.md) | 게임 루프·타임스텝·ECS·Addressables, 메모리/GC/풀링/스레딩·패턴, 벡터/쿼터니언/CCD·공간분할, FSM·BT·GOAP·A* |
| **07** | [클라이언트 최적화 · 그래픽스 · 게임 네트워크 용어](./07_Client_Rendering_Optimization_And_Network.md) | Forward/Deferred·드로우콜·배칭·컬링·LOD·RenderDoc, RUDP·클라예측·서버재조정·지연보상·AOI·NAT 홀펀칭, 서버 구조 |
| **08** | [프로덕션 · 형상관리 · QA · 플랫폼 · 출시 용어](./08_Production_QA_Platform_And_Release.md) | 애자일·스프린트·크런치, Git/Perforce(P4V)/`.meta`/CI·CD·크래시 덤프, QA 심각도/재현/테스트, 스토어 심의·L10n·접근성 |

---

## 🔍 직군 간 협업 시 자주 찾는 핵심 개념 빠른 색인

| 궁금한 상황 / 키워드 | 찾아볼 문서 |
| :--- | :--- |
| **빌드 단계 (`Vertical Slice` vs `Alpha` vs `CBT` · `Soft Launch`)** | [01. 기획 & 메커니즘](./01_Game_Design_And_Mechanics.md) · [08. 프로덕션 & QA](./08_Production_QA_Platform_And_Release.md) |
| **전투 판정·타격감 (`Hitbox/Hurtbox`, `Frame Data`, `Hitstop`, `Coyote Time`)** | [01. 기획 & 메커니즘](./01_Game_Design_And_Mechanics.md) |
| **확률·밸런스·지표 (`PRD`, `Pity/천장`, `Faucet & Sink`, `LTV`, `Retention`)** | [02. 시스템 & 라이브옵스](./02_Game_Systems_Economy_And_LiveOps.md) |
| **최적화 아트 규격 (`Texel Density`, `ORM Packing`, `LOD`, `Draw Call`, `Overdraw`)** | [03. 게임 아트](./03_Game_Art_3D_2D_And_Animation.md) · [04. 연출 & VFX](./04_Directing_Lighting_VFX_And_Camera.md) · [07. 렌더링 & 네트워크](./07_Client_Rendering_Optimization_And_Network.md) |
| **애니메이션·연출 연결 (`Root Motion`, `IK`, `Anim Notify`, `Camera Shake`, `Ducking`)** | [03. 게임 아트](./03_Game_Art_3D_2D_And_Animation.md) · [04. 연출 & VFX](./04_Directing_Lighting_VFX_And_Camera.md) · [05. 게임 사운드](./05_Game_Audio_And_Sound_Design.md) |
| **멀티플레이어·서버 동기화 (`Tick Rate`, `Prediction`, `Reconciliation`, `Lag Compensation`)** | [07. 렌더링 & 네트워크](./07_Client_Rendering_Optimization_And_Network.md) |
| **버그 보고·출시 심의 (`Severity vs Priority`, `Soak Test`, `.meta`, `IL2CPP`, `TRC/L10n`)** | [08. 프로덕션 & QA](./08_Production_QA_Platform_And_Release.md) |

---

## 📁 디렉터리 구조

```text
game-development-terminology-notes/
├── README.md
├── 01_Game_Design_And_Mechanics.md
├── 02_Game_Systems_Economy_And_LiveOps.md
├── 03_Game_Art_3D_2D_And_Animation.md
├── 04_Directing_Lighting_VFX_And_Camera.md
├── 05_Game_Audio_And_Sound_Design.md
├── 06_Game_Programming_Engine_And_Architecture.md
├── 07_Client_Rendering_Optimization_And_Network.md
└── 08_Production_QA_Platform_And_Release.md
```
