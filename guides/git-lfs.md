[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [Git 개념](../concepts/git.md) | [커밋/무시 설정 가이드](./git-history-and-ignore.md)

---

# 🛠️ Git LFS (Large File Storage) 가이드

> **목적:** 이미지, 사운드, 3D 모델 등 대용량 바이너리 파일을 Git LFS로 분리 관리해 저장소 비대화를 막고, 파일 잠금(File Locking)으로 바이너리 충돌을 예방합니다.

* **대상 환경:** Windows / macOS / Linux, 게임 개발(Unity / Unreal) 및 대용량 에셋 포함 프로젝트
* **작성일 / 최종 수정일:** 2026-12-08

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Git 설치 완료 ([Git 설치 가이드](./git-installation.md) 참고)
- [ ] Git LFS 지원하는 원격 저장소 (GitHub, GitLab, Bitbucket 등)
- [ ] (참고) GitHub 무료/유료 요금제별 LFS 스토리지 및 대역폭 한도 확인

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. Git LFS 동작 원리 이해 및 설치

일반 Git은 대용량 바이너리를 수정할 때마다 전체 파일 복사본을 히스토리에 쌓아 `clone` 속도가 급격히 느려집니다. **Git LFS**는 저장소 내부에 **가벼운 텍스트 포인터 파일**만 커밋하고, 실제 대용량 파일은 별도의 LFS 서버에 저장합니다.

* **설치하기**
  * Windows: Git for Windows 설치 시 기본적으로 포함되는 경우가 많으며, 누락 시 `winget install --id GitHub.GitLFS -e` 실행
  * macOS: `brew install git-lfs`
  * Linux (Ubuntu/Debian): `sudo apt install -y git-lfs`

* **초기 활성화 (사용자 계정당 최초 1회)**

```bash
git lfs install
```

---

### Step 2. 추적할 대용량 파일 확장자 지정하기 (`git lfs track`)

저장소 루트에서 LFS로 관리할 파일 패턴을 지정하면 `.gitattributes` 파일에 자동으로 규칙이 추가됩니다.

```bash
# 예시: 게임 개발에서 자주 사용하는 바이너리 에셋 등록
git lfs track "*.png"
git lfs track "*.psd"
git lfs track "*.wav"
git lfs track "*.mp3"
git lfs track "*.ogg"
git lfs track "*.fbx"
git lfs track "*.tga"
git lfs track "*.uasset"   # Unreal 에셋
git lfs track "*.umap"     # Unreal 맵

# 중요: 생성/수정된 .gitattributes 파일을 반드시 먼저 커밋해야 함
git add .gitattributes
git commit -m "chore: configure Git LFS tracking rules"
```

---

### Step 3. 파일 잠금으로 바이너리 충돌 막기 (`git lfs lock`)

바이너리 파일(씬, 3D 모델, PSD 등)은 텍스트처럼 줄 단위 병합(Merge)이 불가능하므로 **한 번에 한 사람만 수정**하도록 잠금(Lock)을 거는 것이 안전합니다.

```bash
# 특정 에셋을 잠가서 다른 팀원의 수정을 방지
git lfs lock "Assets/Scenes/MainStage.unity"

# 현재 잠긴 파일 목록 확인
git lfs locks

# 작업 커밋·푸시 완료 후 잠금 해제
git lfs unlock "Assets/Scenes/MainStage.unity"
```

---

### Step 4. (이미 일반 Git에 올린 경우) 기존 대용량 파일 마이그레이션

이미 일반 커밋으로 들어간 대용량 파일을 LFS로 옮기려면 히스토리를 재작성해야 합니다. (팀원과 사전 합의 후 진행)

```bash
# 최근 히스토리 포함 *.fbx, *.wav 파일을 LFS 포인터로 변환
git lfs migrate import --include="*.fbx,*.wav" --everything
```

---

## 3. 동작 확인 (Verification)

```bash
# 1. Git LFS 버전 및 훅 활성화 확인
git lfs version

# 2. 현재 설정된 LFS 추적 패턴 목록 확인
git lfs track

# 3. 현재 커밋에서 실제로 LFS가 관리 중인 파일 목록 확인
git lfs ls-files
```

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `clone`은 됐는데 이미지/모델 파일 크기가 수십 바이트(`version https://git-lfs...`)로만 보임 | 해당 PC에 `git lfs install`이 안 되었거나 LFS 객체를 내려받지 못함 | `git lfs install` 실행 후 `git lfs pull`로 실제 바이너리 파일 다운로드 |
| `git lfs track` 했는데 대용량 경고가 계속 뜸 | `.gitattributes`를 커밋하지 않았거나, 이미 이전 커밋에 일반 파일로 들어가 있음 | `.gitattributes` 커밋 여부 확인, 기존 커밋 포함 파일은 `git lfs migrate import` 검토 |
| `This repository is over its data quota` | GitHub/원격 서버의 LFS 무료 스토리지 또는 월간 대역폭 초과 | 불필요한 대용량 에셋 정리 또는 LFS 데이터 팩/스토리지 한도 확인 |
| 잠겨 있는 파일(`lock`)을 수정해서 푸시할 수 없음 | 다른 팀원이 해당 에셋을 작업 중(`git lfs lock`)임 | `git lfs locks`로 잠금 소유자 확인 후 협업 조율 (긴급 시 관리자 권한으로 `--force` 해제 가능) |

---

## 🔗 참고 자료

- [Git LFS 공식 사이트](https://git-lfs.com/)
- [GitHub Docs - Managing large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files)
- 관련 문서: [Git 개념 정리](../concepts/git.md) · [커밋 컨벤션 및 .gitignore 가이드](./git-history-and-ignore.md)
