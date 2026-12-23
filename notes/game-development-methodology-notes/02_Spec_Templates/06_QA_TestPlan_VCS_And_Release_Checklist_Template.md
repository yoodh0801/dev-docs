[← 이전: 05. 기술 설계·네트워크 규격서](./05_Technical_Architecture_And_Network_Spec_Template.md) | [방법론 & 규격 목록](../README.md) | [08. 프로덕션·QA·출시 용어](../../game-development-terminology-notes/08_Production_QA_Platform_And_Release.md)

---

# 06. QA 테스트 플랜 · VCS 규칙 · 출시 게이트 체크리스트

> **포함 양식:** ① QA 테스트 플랜 & 버그 리포트 표준 양식 · ② VCS(`Git LFS / Perforce`)·CI/CD·심볼 아카이빙 규격서 · ③ 플랫폼 인증·현지화(`L10n`)·접근성(`A11y`) 출시 게이트 체크리스트

---

## 1. QA 테스트 플랜 & 버그 리포트 표준 템플릿

### 1.1 마일스톤별 QA 테스트 플랜 양식

```markdown
# [버전/마일스톤명] QA 테스트 플랜

- **빌드 버전 / 브랜치 / 대상 플랫폼:** `<v0.8.0-rc1 / release/0.8 / Windows & Android>`
- **변경 요약 (Patch Notes):** <이번 테스트에서 집중 검증할 신규/수정 기능>

## 1. 테스트 계층별 통과 기준
- [ ] **자동화 테스트 (CI):** `EditMode / PlayMode` 전체 통과, 컴파일/경고 기준 충족
- [ ] **Smoke Test (15분 관문):** 앱 실행 → 로그인/타이틀 → 스테이지 1 진입 → 전투 → 세이브/종료 정상
- [ ] **Sanity & Regression Test:** 수정 버그 N건 재검증 및 기존 핵심 루프(`Core Loop`) 회귀 오류 0건
- [ ] **Soak Test (내구성 검증):** 자동 플레이 `4~12시간` 구동 후 메모리 누수(`OOM`), `ANR`, 프레임 `Hitch` 추이 정상

## 2. Severity(심각도) vs Priority(우선순위) 기준
| Severity (QA 판정) | 정의 | 출시 차단 여부 |
| :--- | :--- | :---: |
| **Blocker** | 빌드 불가, 실행 즉시 크래시, 진행 완전 차단 (`Hard/Soft Lock`) | **즉시 차단** |
| **Critical** | 치명적 데이터 유실, 결제 오류, 빈번한 크래시, 재화 복제(`Abusing`) | **출시 차단** |
| **Major** | 주요 기능 비정상 동작(단, 우회 가능), 심각한 프레임 드롭 | **우선 수정** |
| **Minor / Trivial** | 경미한 UI 어긋남, 오탈자, 사소한 연출 어색함 | `Priority`에 따라 배정 |
```

### 1.2 버그 리포트 표준 양식 (개발팀 즉시 재현용)

```markdown
# [Severity: Major / Priority: P1] [모듈명] 한 줄 증상 요약

- **발견 빌드 / 환경:** `<v0.8.0 (Commit abc1234) / Windows 11 / RTX 3060 / 1920x1080>`
- **재현 빈도 (Repro Rate):** `<Always (5/5) | Frequent (3/5) | Intermittent (1/5)>`
- **담당 추정 직군:** `<기획 / 아트 / 클라 / 서버>`

## 1. 재현 경로 (Repro Steps)
1. <스테이지 1 보스방 진입>
2. <보스 2페이즈 패턴 직전 회피(Space)와 일시정지(Esc) 동시 입력>
3. <결과 확인>

## 2. 기대 결과 vs 실제 결과
- **기대 결과:** 일시정지 메뉴가 열리고 해제 시 정상 전투가 이어져야 함
- **실제 결과:** 메뉴는 닫히지만 캐릭터 조작이 영구 잠김 (`Soft Lock`)

## 3. 첨부 증거
- 로그/스택트레이스(`Player.log` / `Crash Dump`), 스크린샷 또는 15초 재현 영상 링크
```

---

## 2. VCS · 폴더/네이밍 규칙 · CI/CD 규격서 템플릿

```markdown
# [프로젝트명] 형상관리(VCS) & 빌드 파이프라인 규격서

## 1. 저장소 도구 & 파일 잠금 정책
- **VCS:** `<Git + Git LFS | Perforce (P4V) | Unity Version Control>`
- **잠금(File Locking / Exclusive Checkout) 필수 확장자:**
  - `.unity`, `.prefab`, `.asset`, `.fbx`, `.psd`, `.tga`, `.wav`, `.mp4`
- **공용 씬 충돌 방지 원칙:** 1개의 `.unity` 씬은 한 번에 1명만 잠그고 편집 (다수 작업 시 프리팹 또는 Additive Sub-scene 분리)

## 2. 에셋 명명 규칙 & `.meta` 수칙
- **접두사 규칙:** `SM_`(Static Mesh), `SK_`(Skeletal), `M_`(Material), `T_`(Texture `_BC`/`_N`/`_ORM`), `A_`(Animation), `VFX_`, `SFX_`, `BGM_`, `UI_`, `P_`(Prefab), `SO_`(ScriptableObject)
- **임시 에셋 격리:** 모든 `Placeholder`는 `_Temp/` 폴더 및 `Temp_` 접두사 사용 (Beta 전 전수 제거)
- **`.meta` 무결성:** 파일 추가 시 짝꿍 `.meta` 필수 동반 커밋, 삭제 시 `.meta` 함께 삭제 (`Orphaned Meta` 0건)

## 3. CI/CD & 심볼 아카이빙 규격
- **PR 머지 게이트 (CI):** 자동 컴파일 + `EditMode` 테스트 + `.meta`/테이블 스키마 검증 통과 필수
- **배포 빌드 아카이빙:** 매 마일스톤/`RC` 빌드마다 실행 바이너리와 **매칭되는 심볼 파일(`.pdb` / `dSYM`)**을 반드시 심볼 서버/아카이브에 영구 보관 (`Crash Dump` 해독용)
```

---

## 3. 플랫폼 인증 · 현지화(`L10n`) · 접근성(`A11y`) 출시 게이트 체크리스트

```markdown
# [프로젝트명] Release Gate 최종 출시 체크리스트

## 1. 빌드 백엔드 & 기술 안정성
- [ ] 스토어 제출용 **`IL2CPP (AOT)`** 릴리즈 빌드 정상 동작 확인 (`Mono` 전용 아님)
- [ ] **`Managed Code Stripping`** 적용 후 리플렉션/직렬화 누락 크래시 없음 (`link.xml` / `[Preserve]` 확인)
- [ ] 모바일: `ANR`·`OOM` 테스트 통과, `Safe Area`(노치/다이나믹 아일랜드) UI 가림 없음
- [ ] `Shader Variant` 워밍업 적용으로 첫 실행/첫 스킬 시전 시 셰이더 컴파일 스터터 최소화

## 2. 현지화 (`I18n / L10n`) & 등급 심의
- [ ] 모든 UI 텍스트가 하드코딩 없이 **`String Table`** 키로 분리됨 (`I18n`)
- [ ] 최장 길이 언어(독일어 등) 기준 **130~150% 길이 확장 시 `Text Truncation` / Overflow 없음**
- [ ] **CJK**(한/중/일) 폰트 폴백 및 아틀라스 해상도/용량 점검 완료 (필요 시 `RTL` 레이아웃 대응)
- [ ] 연령 등급 심의(**`GRAC` / `ESRB` / `PEGI` / `CERO`**) 표기 및 확률형 아이템 고지(해당 시) 준수

## 3. 플랫폼 인증 (`TRC / XR / Lotcheck / App Review`) & 개인정보
- [ ] 컨트롤러 분리, 네트워크 연결 끊김 시 크래시 없이 명확한 안내 팝업 표시
- [ ] 저장 중 전원 끄기 경고 아이콘/안내 및 세이브 데이터 손상 시 백업 슬롯 복구 동작
- [ ] 계정 삭제, 개인정보 처리방침(`GDPR/COPPA`), EULA/이용약관 동의 UI 정상 동작

## 4. 접근성 (`Accessibility, A11y`) 점검
- [ ] 자막 ON/OFF 및 자막 크기 조절, 화자 구분 표시 지원
- [ ] 색맹/색약 대응 (위험/아군 구분을 색상뿐 아니라 **아이콘·패턴·형태**로 동시 표기)
- [ ] 키/패드 입력 리매핑 및 홀드 ↔ 토글 전환 옵션 제공
- [ ] 카메라 셰이크 강도 조절/끄기 및 과도한 광과민성 점멸 연출 완화 옵션 제공
```

---

## 🔗 관련 문서

* [← 05. 기술 설계(TDD) · 렌더링 예산 · 네트워크 규격서 템플릿](./05_Technical_Architecture_And_Network_Spec_Template.md)
* [02. 다직군 협업 & 핸드오프 파이프라인 방법론](../01_Methodologies/02_Cross_Discipline_Handoff_Workflow.md)
* [04. 성능 예산 · 최적화 · QA 검증 방법론](../01_Methodologies/04_Performance_Budget_And_QA_Verification.md)
* [가이드: Git LFS (대용량 바이너리 · File Locking)](../../../guides/git-lfs.md) · [GitHub 템플릿 & Actions CI](../../../guides/github-templates-and-actions.md)
