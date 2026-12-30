[← 이전: 00. 전체 흐름 요약](./00_Overview_End_To_End_Workflow.md) | [목록으로](../README.md) | [Unity · Cursor 연동 가이드](../../../guides/unity-cursor-setup.md) | [다음: 02. 프로젝트 착수 · 프롬프트 · 메모리 →](./02_Project_Kickoff_Prompts_And_Memory.md)

---

# 01. Unity · VS Code · Antigravity 연동 가이드

> **목적:** Unity 프로젝트에서 **Visual Studio Code(VS Code)**로 C# 코드를 쾌적하게 편집·디버깅하고, **Google Antigravity**(VS Code 확장 / Antigravity App / `agy` CLI)가 **Unity 공식 플러그인 · `unity-cli` · `com.unity.pipeline`(또는 Unity MCP)**을 통해 살아 있는 Unity 에디터를 직접 제어할 수 있도록 단계별로 연결합니다.

---

## 0. 연동 전체 구조 한눈에 보기

Unity + VS Code + Antigravity 연동은 역할이 다른 **3개의 연결 고리**로 이루어집니다.

```text
[1. Unity ↔ VS Code]         C# 자동완성(IntelliSense) · 정의 이동 · 중단점 디버깅(F5)
    └─ com.unity.ide.visualstudio (v2.0.20+) + VS Code Microsoft Unity 확장

[2. VS Code ↔ Antigravity]   에디터 안에서 에이전트 채팅 · 인라인 편집 · 계획 수립
    └─ VS Code 'Google Antigravity' 확장 (또는 Antigravity IDE / Antigravity App + agy CLI)

[3. Antigravity ↔ Unity]     에디터 재컴파일 · 테스트 · Play Mode · 씬/오브젝트 제어
    ├─ 경로 A (권장): 공식 Unity Plugin + unity-cli + com.unity.pipeline (Unity 6+)
    └─ 경로 B (보조): Unity MCP Server (mcp_config.json 연동)
```

---

## 1. 사전 준비물 (Prerequisites)

- [ ] **Unity Hub 및 Unity 에디터** 설치 완료 *(공식 `com.unity.pipeline` 사용 시 **Unity 6.0 이상** 권장)*
- [ ] **Visual Studio Code (`1.90` 이상)** 설치 완료
- [ ] 호환되는 **.NET SDK** 설치 완료 *(VS Code의 `C# Dev Kit` 언어 서버 실행에 필요)*
- [ ] **Google Antigravity 이용 계정** 준비 *(개인 Google 계정 또는 Gemini Enterprise / Workspace 계정)*
- [ ] *(오픈소스 Unity MCP 사용 시)* `Node.js` 또는 `Python 3.10+` & `uv` 패키지 매니저

---

## 2. Step 1 — Unity와 VS Code 연동 (C# 편집 · 디버깅)

먼저 Unity에서 스크립트를 열었을 때 VS Code가 `.sln`/`.csproj` 솔루션을 정상 인식하고 자동완성과 디버깅이 작동하도록 연결합니다.

### 2.1 Unity 패키지 확인 (`Visual Studio Editor`)
> **주의:** 과거에 쓰이던 `Visual Studio Code Editor` 패키지는 **지원 중단(Deprecated)** 상태입니다. 최신 Microsoft `Unity` 확장은 **`Visual Studio Editor`** 패키지를 사용합니다.

1. Unity 에디터 상단 메뉴 **`Window > Package Manager`**를 엽니다.
2. 좌측 상단 필터를 **`Packages: Unity Registry`**로 바꾼 뒤 **`Visual Studio Editor`** (`com.unity.ide.visualstudio`)를 검색합니다.
3. 버전이 **`2.0.20` 이상**인지 확인하고, 구버전이면 **`Update`**를 클릭합니다.

### 2.2 외부 스크립트 에디터 지정 및 `.csproj` 생성
1. Unity 상단 메뉴 **`Edit > Preferences`** (macOS: **`Unity > Settings`**)로 이동합니다.
2. 좌측 **`External Tools`** 탭에서 **`External Script Editor`**를 **`Visual Studio Code`**로 선택합니다.
   * 목록에 보이지 않으면 **`Browse...`**로 실행 파일을 직접 지정합니다.
     * Windows 기본 경로 예: `C:\Users\<사용자명>\AppData\Local\Programs\Microsoft VS Code\Code.exe`
     * macOS 기본 경로 예: `/Applications/Visual Studio Code.app`
3. 하단 **`Generate .csproj files for:`** 옵션에서 필요한 항목(`Embedded packages`, `Local packages` 등)을 체크하고 **`Regenerate project files`**를 클릭합니다.

### 2.3 VS Code에 Microsoft 공식 `Unity` 확장 설치
1. VS Code를 열고 확장 패널(**`Ctrl + Shift + X`** / macOS **`Cmd + Shift + X`**)을 엽니다.
2. **Microsoft**가 게시한 **`Unity`** 확장을 검색해 **`Install`**합니다.
   * `Unity` 확장을 설치하면 필수 의존 확장인 **`C#`**, **`C# Dev Kit`**, **`.NET Install Tool`**이 함께 자동 설치됩니다.
3. Unity 프로젝트 창에서 C# 스크립트를 더블 클릭해 VS Code로 열었을 때 `MonoBehaviour`, `Transform` 자동완성과 `F12`(정의로 이동)가 정상 동작하는지 확인합니다.
   * *(SDK 안내 창이 뜨면 명령 팔레트 `Ctrl+Shift+P` → `.NET Install Tool: Install the .NET SDK System-Wide`로 SDK를 연결하거나 시스템 SDK 설치 후 VS Code를 재시작합니다.)*
4. **중단점 디버깅 확인:** VS Code 좌측 **Run and Debug(`Ctrl + Shift + D`)**에서 **`Unity Editor`** 구성을 선택해 **`F5`**를 누른 뒤, Unity 에디터에서 Play를 눌러 브레이크포인트가 걸리는지 확인합니다.

---

## 3. Step 2 — VS Code와 Antigravity 연동

작업 스타일과 Google 계정 유형에 따라 **VS Code 내부 확장**으로 붙이거나 **Antigravity App / 독립 Antigravity IDE**를 함께 사용할 수 있습니다.

### 방법 A: 기존 VS Code에 `Google Antigravity` 확장 설치 (권장)
1. VS Code (`1.90` 이상) 확장 패널(**`Ctrl + Shift + X`**)에서 **`Google Antigravity`** (Published by **Google**)를 검색해 **`Install`**합니다.
2. 좌측 Activity Bar에 새로 생긴 **Antigravity 아이콘**을 클릭하거나 하단 상태 표시줄의 Antigravity 메뉴를 눌러 Google 계정으로 로그인합니다.
   * 최초 실행 시 에이전트 구동을 위한 로컬 `agy` 백엔드 서비스가 자동으로 설치됩니다.
3. **단축키 스킴 선택 (선택 사항):** VS Code 설정에서 `antigravity.keybindingScheme`을 취향에 맞게 선택합니다.
   * `"vscode"` (기본값): 기존 VS Code 단축키를 유지하고 충돌 없는 단축키에 Antigravity를 배치
   * `"agy"`: Antigravity 전용 단축키 체계 사용

### 방법 B: Antigravity App 또는 독립 Antigravity IDE 병행
* **Antigravity App (데스크톱 앱):** VS Code로 코드를 보면서 별도 창에서 에이전트 오케스트레이션(Projects, Scheduled Tasks, Plugins 관리)을 돌리고 싶을 때 사용합니다. 개인 계정뿐 아니라 **Google Workspace, Team(Gemini for business), PAYG, Gemini Enterprise** 계정도 지원합니다.
* **독립 Antigravity IDE / `agy` CLI:** VS Code 기반 독립 AI IDE(개인 Google 계정용)나 터미널에서 `agy` 명령으로 바로 작업할 수도 있습니다.

---

## 4. Step 3 — Antigravity와 Unity 에디터 실시간 제어 연동

단순 코드 편집을 넘어 Antigravity가 **스크립트 재컴파일, Play Mode 테스트, 씬/오브젝트 검사, `script eval`**을 직접 수행하려면 아래 **경로 A(공식 Plugin + Pipeline)** 또는 **경로 B(Unity MCP)**를 연결합니다.

### 경로 A (공식 권장): Unity Agent Plugin + `unity-cli` + `com.unity.pipeline`

#### ① Antigravity에 공식 `Unity` 플러그인 설치
* **UI(Antigravity App)에서 설치:** 좌측 **`Plugins`** (또는 `Customizations > Plugins`) → **`Marketplace`** 탭에서 **`Unity`** 검색 후 **Add/Install**
* **CLI(`agy`)로 설치 및 확인:**
  ```powershell
  agy plugin install https://github.com/Unity-Technologies/unity-agent-plugin
  agy plugin list   # unity (enabled) 표시 확인
  ```

#### ② `unity-cli` 설치 및 Unity 계정 인증
* **Windows (PowerShell):**
  ```powershell
  $env:UNITY_CLI_CHANNEL='beta'; irm https://public-cdn.cloud.unity3d.com/hub/prod/cli/install.ps1 | iex
  ```
* **macOS / Linux:**
  ```bash
  curl -fsSL https://public-cdn.cloud.unity3d.com/hub/prod/cli/install.sh | UNITY_CLI_CHANNEL=beta bash
  ```
* 터미널을 다시 연 뒤 로그인합니다:
  ```powershell
  unity auth login
  ```

#### ③ Unity 프로젝트에 `com.unity.pipeline` 설치 및 연결 확인
1. 대상 프로젝트를 **Unity Editor(Unity 6.0 이상)**로 엽니다.
2. 프로젝트 루트 경로의 터미널에서 아래 명령을 실행합니다:
   ```powershell
   unity pipeline install
   ```
   *(프로젝트에 `com.unity.pipeline` 패키지 및 에이전트용 `unity-pipeline` 스킬 구성을 자동으로 추가합니다.)*
3. Unity 에디터가 포커스를 되찾아 컴파일을 마칠 때까지 잠시 기다린 뒤, 터미널에서 에디터 연결을 확인합니다:
   ```powershell
   unity pipeline editors
   ```
   *(실행 중인 에디터 경로와 연결 상태가 출력되면 완료입니다.)*

---

### 경로 B (선택/보조): Unity MCP (`mcp_config.json`) 연결

`com.unity.pipeline` 외에 MCP 프로토콜 기반 제어(또는 Unity 2022/LTS 등 구버전 호환)가 필요할 때 연결합니다.

1. **Unity 프로젝트에 MCP 패키지 설치:**
   * **Unity 6 공식 AI Assistant 사용 시:** AI Assistant 패키지 설치 후 `Edit > Project Settings > AI > Unity MCP Server` 설정 확인
   * **오픈소스 `CoplayDev/unity-mcp` 사용 시:** `Window > Package Manager > + > Add package from git URL...`에 아래 주소 입력
     ```text
     https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity
     ```
     이후 `Window > MCP For Unity > Toggle MCP Window`에서 Transport를 **Stdio**로 두고 **Start Session** 및 Client Configuration에서 **Antigravity**용 JSON 스니펫을 확인합니다.
2. **Antigravity `mcp_config.json` 등록:**
   * 전역 설정 파일 위치: `~/.gemini/config/mcp_config.json` *(Antigravity App에서는 `Plugins > Installed > MCP Servers > Copy Config File Path` 또는 에이전트 패널 `Manage MCP Servers > View raw config`로 바로 열 수 있음)*
   * `mcpServers` 블록 아래에 Unity MCP 서버 설정을 추가한 뒤 Antigravity에서 **Refresh** (또는 앱 재시작)합니다.

```json
{
  "mcpServers": {
    "unity": {
      "command": "node",
      "args": [
        "C:/Path/To/Your/Unity/Project/Library/PackageCache/.../unity-mcp-bridge.js"
      ]
    }
  }
}
```
*(실제 `command`와 `args` 경로는 Unity MCP 창의 Client Configuration이 생성해 준 로컬 환경 값에 맞추세요.)*

---

## 5. Step 4 — 최종 연동 검증 체크리스트

아래 4가지가 통과하면 개발에 바로 들어갈 수 있습니다.

- [ ] **VS Code C# 인식:** Unity에서 스크립트를 더블 클릭했을 때 VS Code가 열리고 Unity API 빨간 줄 없이 자동완성(`MonoBehaviour`)이 동작한다.
- [ ] **VS Code Antigravity 활성화:** VS Code 사이드바의 Antigravity 패널에서 로그인과 채팅 응답이 정상 동작한다.
- [ ] **Unity Plugin / Pipeline 연결:** `agy plugin list`에 `unity (enabled)`가 보이고, `unity pipeline editors` 또는 `unity status --project-path "<프로젝트경로>"`가 실행 중인 에디터를 찾는다.
- [ ] **에이전트 테스트 왕복:** Antigravity 채팅에 `"현재 프로젝트의 unity status를 확인하고 아키텍처 파일 목록만 읽어 줘(파일 수정 금지)"`라고 요청했을 때 정상 응답한다.

---

## 6. 연동 시 자주 겪는 문제 빠른 해결

| 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| VS Code에서 Unity API(`MonoBehaviour` 등)가 빨간 줄로 뜨거나 `Unsupported format` 오류 발생 | 구형 `Visual Studio Code Editor` 패키지 사용 또는 `.csproj` 미생성 | `Visual Studio Editor`(`com.unity.ide.visualstudio` 2.0.20+)로 교체 후 `External Tools > Regenerate project files` 실행 |
| `unity pipeline editors`가 실행 중인 에디터를 못 찾음 | 컴파일 에러로 에디터가 **Safe Mode** 진입, 또는 `--project-path` 불일치 | 에디터 Console의 컴파일 오류부터 해결해 Safe Mode를 빠져나온 뒤 다시 확인 ([07. 주의점](./07_Cautions_And_Troubleshooting_Playbook.md) 참고) |
| MCP 연결 시 `invalid trailing data at the end of stream` 오류 발생 | `stdio` 파이프의 `stdout`에 JSON-RPC 외 일반 로그가 출력됨 | MCP 래퍼/실행 스크립트가 일반 로그를 `stderr`로만 출력하도록 설정 확인 |

---

## 🔗 다음 단계

* [← 00. Antigravity × Unity 개발 전체 흐름 한눈에 보기](./00_Overview_End_To_End_Workflow.md)
* [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅 →](./02_Project_Kickoff_Prompts_And_Memory.md)
* [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)
