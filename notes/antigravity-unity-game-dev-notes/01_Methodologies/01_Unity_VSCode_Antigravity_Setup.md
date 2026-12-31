[← 이전: 00. 전체 흐름 요약](./00_Overview_End_To_End_Workflow.md) | [목록으로](../README.md) | [Unity · Cursor 연동 가이드](../../../guides/unity-cursor-setup.md) | [다음: 02. 프로젝트 착수 · 프롬프트 · 메모리 →](./02_Project_Kickoff_Prompts_And_Memory.md)

---

# 01. Unity 연동 가이드: VS Code · Antigravity IDE · Antigravity App

> **목적:** Unity 프로젝트에서 Antigravity를 연동하는 **세 가지 방식**인 **① `Unity + VS Code + Antigravity`(VS Code 확장형)**, **② `Unity + Antigravity IDE`(독립 AI 코드 에디터형)**, **③ `Unity + Antigravity App`(독립 앱 오케스트레이션형)**의 설치·설정 절차와, 세 방식 모두에서 공통으로 연결하는 **Unity 실시간 제어(`unity-cli` · `com.unity.pipeline` / `Unity MCP`)** 방법을 정리합니다.

---

## 0. 세 가지 연동 방식 비교 & 전체 구조

개발 환경, Google 계정 유형, 선호하는 에디터 스타일에 따라 아래 세 가지 중 가장 잘 맞는 방식을 선택(또는 병행)합니다.

| 구분 | 방식 1. `Unity + VS Code + Antigravity` | 방식 2. `Unity + Antigravity IDE` | 방식 3. `Unity + Antigravity App` |
| :--- | :--- | :--- | :--- |
| **핵심 형태** | 기존 VS Code에 **Microsoft `Unity` 확장** + **`Google Antigravity` 확장**을 함께 설치해 사용 | VS Code 기반의 독립 AI IDE인 **Antigravity IDE** 자체를 Unity 외부 에디터로 연결해 사용 | 독립 데스크톱 앱 **Antigravity App**에서 프로젝트 폴더를 열어 에이전트·플러그인·서브에이전트 중심 운용 |
| **지원 Google 계정** | 개인 계정 + **Workspace · Team · PAYG · Enterprise** 모두 지원 | **개인 Google 계정(`@gmail.com`) 전용** *(Workspace/Team/PAYG/Enterprise 미지원)* | 개인 계정 + **Workspace · Team · PAYG · Enterprise** 모두 지원 |
| **C# 자동완성 / 디버깅** | Microsoft 공식 **`Unity` 확장**(`C#`, `C# Dev Kit` 포함) 및 `F5` 디버깅 공식 지원 | Open VSX 기반이므로 `C# Dev Kit` 사용 불가 → **오픈소스 C# 확장(OmniSharp 등)** 및 커뮤니티 Unity IDE 패키지 연동 | 별도 C# 편집/디버깅 필요 시 Unity `External Script Editor`로 VS Code·Rider·Visual Studio를 병행 연결 |
| **AI 인터페이스** | 에디터 내 사이드 패널·인라인 Diff·`agy` 백엔드 | **Antigravity Tab / Supercomplete / Tab-to-Jump**, `Ctrl+I`(`⌘+I`) 인라인 명령, Code Lens, 사이드바 에이전트 | 멀티 프로젝트/Worktree, Scheduled Tasks, Plugins/Marketplace, MCP Apps 전체 UI, Artifacts 패널 |
| **Unity 에디터 제어** | 공통: 공식 `Unity` Plugin + `unity-cli` + `com.unity.pipeline` (또는 `Unity MCP`) | 공통: 공식 `Unity` Plugin + `unity-cli` + `com.unity.pipeline` (또는 `Unity MCP`) | 공통: 공식 `Unity` Plugin + `unity-cli` + `com.unity.pipeline` (또는 `Unity MCP`) |

```text
[방식 1: Unity + VS Code + Antigravity]
  Unity ──(com.unity.ide.visualstudio)──▶ VS Code (Microsoft Unity 확장 + Google Antigravity 확장) ──┐
                                                                                                   │
[방식 2: Unity + Antigravity IDE (개인 계정 전용)]                                                 │
  Unity ──(unity-ide-antigravity / 실행 파일)──▶ Antigravity IDE (오픈소스 C# 확장 + 내장 AI) ────┼──▶ [공통 5장]
                                                                                                   │    Unity 실시간 제어
[방식 3: Unity + Antigravity App]                                                                  │    (Pipeline / MCP)
  Unity 프로젝트 폴더 ──(Projects 워크스페이스)──▶ Antigravity App (Plugins / MCP / Agents) ───────┘
```

---

## 1. 공통 사전 준비물 (Prerequisites)

- [ ] **Unity Hub 및 Unity 에디터** 설치 완료 *(공식 `com.unity.pipeline` 사용 시 **Unity 6.0 이상** 권장)*
- [ ] **Google Antigravity 이용 계정** 준비 *(독립형 Antigravity IDE는 개인 Google 계정만 지원, Workspace/Team/PAYG/Enterprise는 방식 1·3 사용)*
- [ ] 호환되는 **.NET SDK** 설치 완료 *(방식 1·2의 C# 언어 서버 구동에 필요)*
- [ ] *(방식 1 사용 시)* **Visual Studio Code (`1.90` 이상)** 설치 완료
- [ ] *(오픈소스 Unity MCP 사용 시)* `Node.js` 또는 `Python 3.10+` & `uv` 패키지 매니저

---

## 2. 방식 1 — `Unity + VS Code + Antigravity` 연동 (VS Code 확장형)

Microsoft 공식 C# Dev Kit 환경과 Google Workspace/기업 계정 지원이 모두 필요할 때 가장 안정적인 방식입니다.

### 2.1 Unity ↔ VS Code 연결 (C# 편집 · IntelliSense · `F5` 디버깅)

> **주의:** 과거에 쓰이던 `Visual Studio Code Editor` 패키지는 **지원 중단(Deprecated)** 상태입니다. 최신 Microsoft `Unity` 확장은 **`Visual Studio Editor`** 패키지를 사용합니다.

1. **Unity 패키지 확인 (`Visual Studio Editor`):**
   * Unity 상단 메뉴 **`Window > Package Manager`** → 좌측 상단 필터를 **`Packages: Unity Registry`**로 전환합니다.
   * **`Visual Studio Editor`** (`com.unity.ide.visualstudio`) 버전이 **`2.0.20` 이상**인지 확인하고 구버전이면 **`Update`**합니다.
2. **외부 스크립트 에디터 지정 및 `.csproj` 재생성:**
   * **`Edit > Preferences`** (macOS: **`Unity > Settings`**) → **`External Tools`**에서 **`External Script Editor`**를 **`Visual Studio Code`**로 선택합니다.
   * 목록에 없으면 **`Browse...`**로 실행 파일을 직접 지정합니다.
     * Windows 기본 경로 예: `C:\Users\<사용자명>\AppData\Local\Programs\Microsoft VS Code\Code.exe`
     * macOS 기본 경로 예: `/Applications/Visual Studio Code.app`
   * 하단 **`Generate .csproj files for:`** 항목(`Embedded packages`, `Local packages` 등)을 체크하고 **`Regenerate project files`**를 클릭합니다.
3. **VS Code에 Microsoft 공식 `Unity` 확장 설치:**
   * VS Code 확장 패널(**`Ctrl + Shift + X`** / macOS **`Cmd + Shift + X`**)에서 **Microsoft**가 게시한 **`Unity`** 확장을 설치합니다. *(의존 확장인 **`C#`**, **`C# Dev Kit`**, **`.NET Install Tool`**이 자동 동반 설치됩니다.)*
   * Unity에서 C# 스크립트를 더블 클릭해 VS Code로 열었을 때 `MonoBehaviour` 자동완성과 `F12`(정의로 이동)가 동작하는지 확인합니다. *(SDK 안내가 뜨면 `Ctrl+Shift+P` → `.NET Install Tool: Install the .NET SDK System-Wide` 실행)*
   * **디버깅 확인:** VS Code **Run and Debug(`Ctrl + Shift + D`)**에서 **`Unity Editor`** 구성을 선택해 **`F5`**를 누른 뒤, Unity에서 Play를 눌러 중단점이 걸리는지 확인합니다.

### 2.2 VS Code ↔ `Google Antigravity` 확장 연결

1. VS Code(`1.90` 이상) 확장 패널(**`Ctrl + Shift + X`**)에서 **`Google Antigravity`** (Published by **Google**)를 검색해 **`Install`**합니다.
2. 좌측 Activity Bar의 **Antigravity 아이콘**(또는 하단 상태 표시줄 메뉴 `Antigravity: Show Menu`)을 클릭해 Google 계정으로 로그인합니다.
   * 최초 실행 시 에이전트 구동을 위한 로컬 `agy` 백엔드 서비스가 자동 설치됩니다.
3. **단축키 스킴 선택 (선택 사항):** VS Code 설정에서 `antigravity.keybindingScheme`을 선택합니다.
   * `"vscode"` (기본값): 기존 VS Code 단축키를 유지하고 충돌 없는 단축키에 Antigravity를 배치
   * `"agy"`: Antigravity App과 동일한 단축키 체계 사용
4. 이제 **5장(공통 Unity 에디터 실시간 제어 연동)**으로 이동해 Unity 제어 브리지를 연결합니다.

---

## 3. 방식 2 — `Unity + Antigravity IDE` 연동 (독립 AI 코드 에디터형)

VS Code 기반의 독립형 **Antigravity IDE** 자체를 Unity의 외부 스크립트 에디터로 연결해, Antigravity Tab(Supercomplete / Tab-to-Jump) · 인라인 명령(`Ctrl+I` / `⌘+I`) · Inline Code Lens · Visual Diff Overlay를 코드 에디터 안에서 네이티브로 사용하는 방식입니다.

> **사전 확인 (계정 및 확장 제약 2가지):**
> 1. **개인 Google 계정 전용:** 독립형 Antigravity IDE는 개인 Google 계정(`@gmail.com`)만 지원합니다. Google Workspace·Team·PAYG·Gemini Enterprise 계정은 **방식 1(VS Code 확장)** 또는 **방식 3(Antigravity App)**을 사용하세요.
> 2. **`C# Dev Kit` 미지원 (Open VSX):** Antigravity IDE는 Open VSX 기반 독립 포크이므로 Microsoft의 독점 확장(`C# Dev Kit` 등)은 라이선스 제약으로 설치되지 않습니다. 아래 3.3절의 오픈소스 C# 확장을 사용하세요.

### 3.1 Antigravity IDE 설치 및 로그인
1. 공식 사이트([antigravity.google](https://antigravity.google))에서 OS(Windows / macOS / Linux)용 **Antigravity IDE**를 다운로드해 설치합니다. *(이미 Antigravity App이 설치되어 있다면 앱 우측 상단 **`Install IDE`** 버튼으로도 설치 가능)*
2. 실행 후 **개인 Google 계정**으로 브라우저 인증 로그인을 마칩니다.
   * 초기 설정 마법사에서 새로 시작(`Start fresh`)하거나 기존 VS Code의 설정·키바인딩을 가져올(`Import existing settings`) 수 있습니다.

### 3.2 Unity ↔ Antigravity IDE 외부 에디터 연결 (`.csproj` 생성)
Unity가 Antigravity IDE를 일반 텍스트 편집기가 아니라 `.sln`/`.csproj`를 생성하는 코드 에디터로 인식하도록 연결합니다.

1. **커뮤니티 Unity 연동 패키지 설치 (권장):**
   * Unity **`Window > Package Manager`** → 좌측 상단 **`+`** → **`Add package from git URL...`** 클릭
   * Antigravity IDE 경로 자동 탐색 및 `.csproj` 생성을 지원하는 커뮤니티 패키지 중 하나를 추가합니다:
     ```text
     https://github.com/TermWay/unity-ide-antigravity.git
     ```
     *(유사 패키지 예: `BadranRaza/com.unity.ide.antigravity`, `tndh/com.unity.ide.antigravity`)*
2. **External Script Editor 지정:**
   * Unity **`Edit > Preferences`** (macOS: **`Unity > Settings`**) → **`External Tools`**에서 **`Antigravity IDE`**를 선택합니다.
   * 목록에 보이지 않으면 **`Browse...`**로 **Antigravity IDE 실행 파일**을 직접 지정한 뒤 **`Regenerate project files`**를 클릭합니다.
     * **Windows 경로 주의:** `%LOCALAPPDATA%\Programs\Antigravity IDE\antigravity.exe` *(독립 에이전트 앱인 `antigravity` 폴더가 아니라 **`Antigravity IDE`** 폴더의 실행 파일을 지정해야 합니다.)*

### 3.3 Antigravity IDE 내 C# 자동완성 · 디버깅 · MCP 설정
1. **오픈소스 C# 확장 설치 (Open VSX):**
   * 확장 패널(**`Ctrl + Shift + X`**)에서 Microsoft `C# Dev Kit` 대신 Open VSX에서 제공되는 아래 확장 중 하나를 설치해 IntelliSense를 활성화합니다.
     * **[DotRush (`nromanov.dotrush`)](https://open-vsx.org/extension/nromanov/dotrush)** *(권장)* — Roslyn 기반 경량 C# 언어 서버로 IntelliSense·리팩토링·코드 수정을 지원하며, 아래 `Unity Code Pro`의 기반 엔진으로도 동작합니다.
     * **[C# (`muhammad-sammy.csharp`)](https://open-vsx.org/extension/muhammad-sammy/csharp)** — OmniSharp와 `NetCoreDbg` 기반의 자유/오픈소스 C# 지원 확장입니다.
   * *(선택 편의 확장)*
     * **[C# Extensions (`jchannon.csharpextensions`)](https://open-vsx.org/extension/jchannon/csharpextensions)** (커뮤니티 포크: [Xmasjos.csharpextensions](https://open-vsx.org/extension/Xmasjos/csharpextensions)) — 탐색기 우클릭 메뉴에서 C# 클래스·인터페이스·생성자를 빠르게 생성합니다.
     * **[Unity Tools (`Tobiah.unity-tools`)](https://open-vsx.org/extension/Tobiah/unity-tools)** — 에디터에서 선택한 심볼의 Unity 공식 문서를 바로 검색·열람하는 보조 유틸리티입니다.
2. **(선택) 중단점 디버깅 연결:**
   * 아래 두 가지 중 하나를 선택해 Unity 에디터와 디버거를 연결합니다.
     * **[Unity Code Pro (`hackerzhuli.unity-code-pro`)](https://open-vsx.org/extension/hackerzhuli/unity-code-pro)** *(Open VSX 직접 설치 가능)* — `DotRush` 기반으로 동작하는 오픈소스 Unity 통합 확장으로, Unity 디버거·Console·Test Explorer를 함께 제공합니다.
     * **[Debugger for Unity (`Unity.unity-debug`)](https://marketplace.visualstudio.com/items?itemName=Unity.unity-debug)** *(수동 `.vsix` 설치용)* — Open VSX 검색에 나오지 않을 경우 Visual Studio Marketplace에서 `.vsix`를 내려받아 **`Extensions > ... > Install from VSIX...`**로 설치한 뒤, 프로젝트 루트 `.vscode/launch.json`에 `"type": "unity"`, `"request": "attach"` 구성을 추가해 **`F5`**로 Unity Editor에 연결합니다.
3. **워크스페이스 규칙 & MCP 설정 ([Antigravity MCP 공식 문서](https://antigravity.google/docs/mcp)):**
   * Unity 프로젝트 루트를 열면 `<project-root>/.agents/`(규칙·스킬·플러그인)가 자동 인식됩니다.
   * 에이전트 사이드 패널 상단 **`...` > `MCP Servers`**에서 사전 등록된 서버를 설치하거나, **`Manage MCP Servers > View raw config`**를 눌러 전역 **`~/.gemini/config/mcp_config.json`**(Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`) 또는 워크스페이스 **`.agents/mcp_config.json`**에 Unity MCP([CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) 등)를 등록합니다.
4. 이제 **5장(공통 Unity 에디터 실시간 제어 연동)**으로 이동해 Unity 제어 브리지를 연결합니다.

---

## 4. 방식 3 — `Unity + Antigravity App` 연동 (독립 앱 오케스트레이션형)

코드 에디터 확장에 얽매이지 않고 **독립 데스크톱 앱(Antigravity App)**에서 Unity 프로젝트 폴더를 열어, 멀티 프로젝트/Worktree · Scheduled Tasks · Plugins/Marketplace · MCP Apps 전체 UI · Artifacts를 통합 운용하는 방식입니다.

### 4.1 Antigravity App 설치 · 로그인 · Unity 프로젝트 열기
1. **Antigravity App 설치 및 실행:** OS용 Antigravity App을 설치해 실행합니다.
2. **계정 로그인:** 개인 Google 계정 또는 **Google Workspace · Team(Team Standard/Premium) · PAYG · Gemini Enterprise** 계정으로 로그인합니다.
3. **Unity 프로젝트 열기 (`Projects`):**
   * 좌측 사이드바 **`Projects`**에서 로컬 **Unity 프로젝트 루트 폴더**(`Assets/`, `Packages/`, `ProjectSettings/`가 있는 최상위 폴더) 또는 격리된 Git Worktree를 엽니다.
   * **Workspace Trust 허용:** 저장소 내부 설정(`.agents/skills/`, `.agents/mcp_config.json`, `GEMINI.md`)이 정상 로드되도록 프로젝트 폴더의 신뢰(Trust)를 승인합니다. *(신뢰 승인 전에는 프로젝트 범위 MCP 등 저장소 설정이 보안상 차단됩니다.)*

### 4.2 App 레이아웃 설정 & 공식 `Unity` 플러그인 설치
1. **인터페이스 레이아웃 확인 (`Software Engineering`):**
   * 좌측 **`Settings > General > Interface Layout`**이 **`Software Engineering`**으로 설정되어 있는지 확인합니다.
   * *(중요: `Knowledge Work` 레이아웃에서는 `Plugins > Installed` 안의 **Skills & Rules**, **Custom Agents**, **MCP Servers** 섹션과 커스텀 MCP 추가 버튼이 숨겨집니다.)*
2. **Unity 공식 플러그인 설치 (`Plugins > Marketplace`):**
   * 좌측 사이드바 **`Plugins`** → **`Marketplace`** 탭에서 **`Unity`**를 검색해 **`Add` / `Install`**합니다.
   * **`Installed`** 탭으로 이동해 `Unity` 플러그인이 활성화되었는지 확인합니다. *(설치 직후 목록에 바로 보이지 않으면 앱을 새로고침하거나 재시작합니다.)*
3. **에이전트 권한 정책 및 C# 에디터 병행:**
   * `Settings`에서 프로젝트별 **File Access Policy**, **Sandbox Mode**, **Auto-Execution Policy**를 조정할 수 있습니다.
   * C# 코드 직접 탐색·중단점 디버깅이 필요할 때는 **2.1절**대로 Unity `External Script Editor`에 VS Code(또는 Rider/Visual Studio)를 연결해 코드 뷰어·디버거로 병행 사용하면 됩니다.
4. 이제 아래 **5장(공통 Unity 에디터 실시간 제어 연동)**으로 이동해 `unity-cli` + `com.unity.pipeline`(또는 Unity MCP)을 연결합니다.

---

## 5. 공통 마무리 — Antigravity ↔ Unity 에디터 실시간 제어 연동

방식 1(VS Code) · 방식 2(Antigravity IDE) · 방식 3(Antigravity App) 모두 **Unity 에디터를 직접 재컴파일·테스트·Play Mode 제어**하려면 아래 **경로 A(공식 권장)** 또는 **경로 B(Unity MCP)**를 연결합니다.

### 경로 A (공식 권장): Unity Agent Plugin + `unity-cli` + `com.unity.pipeline`

#### ① 공식 `Unity` 플러그인 설치 확인 (`agy` CLI / App)
* **Antigravity App(방식 3)** 또는 **IDE Marketplace**에서 이미 `Unity` 플러그인을 추가했다면 `agy plugin list`로 활성화 여부만 확인합니다.
* **CLI(`agy`)로 직접 설치할 때:**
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
* 터미널을 새로 연 뒤 Unity 계정에 로그인합니다:
  ```powershell
  unity auth login
  ```

#### ③ Unity 프로젝트에 `com.unity.pipeline` 설치 및 연결 확인
1. 대상 프로젝트를 **Unity Editor(Unity 6.0 이상)**로 엽니다.
2. Unity 프로젝트 루트 경로의 터미널에서 아래 명령을 실행합니다:
   ```powershell
   unity pipeline install
   ```
   *(프로젝트에 `com.unity.pipeline` 패키지 및 에이전트용 `unity-pipeline` 스킬 구성을 자동으로 설치합니다.)*
3. Unity 에디터가 컴파일을 마칠 때까지 기다린 뒤, 연결 상태를 확인합니다:
   ```powershell
   unity pipeline editors
   ```
   *(실행 중인 에디터 경로와 연결 상태가 출력되면 완료입니다.)*

---

### 경로 B (선택/보조): Unity MCP (`mcp_config.json`) 연결

`com.unity.pipeline` 외에 MCP 프로토콜 기반 제어(또는 Unity 2022 LTS 등 구버전 호환)가 필요할 때 연결합니다.

1. **Unity 프로젝트에 MCP 패키지 설치:**
   * **Unity 6 공식 AI Assistant 사용 시:** AI Assistant 패키지 설치 후 `Edit > Project Settings > AI > Unity MCP Server` 설정 확인
   * **오픈소스 `CoplayDev/unity-mcp` 사용 시:** `Window > Package Manager > + > Add package from git URL...`에 아래 주소 입력
     ```text
     https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity
     ```
     이후 `Window > MCP For Unity > Toggle MCP Window`에서 Transport를 **Stdio**로 두고 **Start Session** 및 Client Configuration에서 **Antigravity**용 JSON 스니펫을 복사합니다.
2. **Antigravity `mcp_config.json` 등록:**
   * **전역 적용 경로:** `~/.gemini/config/mcp_config.json` *(Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`)*
   * **프로젝트 전용 경로:** `<UnityProjectRoot>/.agents/mcp_config.json` *(Workspace Trust 승인 필요)*
   * **UI에서 바로 열기:**
     * Antigravity App: `Plugins > Installed > MCP Servers > Copy Config File Path`
     * Antigravity IDE / 확장: Agent 사이드 패널 상단 `...` > `MCP Servers` > `Manage MCP Servers > View raw config`
   * `mcpServers` 블록 아래에 Unity MCP 서버 설정을 붙여넣은 뒤 **Refresh** (또는 앱/IDE 재시작)합니다.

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

## 6. 최종 연동 검증 체크리스트

선택한 방식의 체크리스트와 공통 항목이 모두 통과하면 개발을 시작할 수 있습니다.

* **방식 1 (`VS Code + Antigravity`) 확인:**
  - [ ] Unity에서 C# 스크립트를 더블 클릭했을 때 VS Code가 열리고 `MonoBehaviour` 자동완성이 동작한다.
  - [ ] VS Code `Google Antigravity` 패널에서 로그인과 채팅 응답이 정상 동작한다.
* **방식 2 (`Antigravity IDE`) 확인:**
  - [ ] 개인 Google 계정으로 로그인되었고 Unity에서 스크립트를 열면 Antigravity IDE가 열린다.
  - [ ] 오픈소스 C# 확장 기반으로 `.csproj` 심볼과 자동완성이 동작한다.
* **방식 3 (`Antigravity App`) 확인:**
  - [ ] Antigravity App `Projects`에서 Unity 프로젝트 루트를 열고 Workspace Trust를 승인했다.
  - [ ] `Settings > General > Interface Layout`이 `Software Engineering`이며 `Plugins > Installed`에 `Unity`가 활성화되어 있다.
* **공통 (`Unity 에디터 제어`) 확인:**
  - [ ] `agy plugin list`에 `unity (enabled)`가 보이고, `unity pipeline editors` 또는 `unity status --project-path "<프로젝트경로>"`가 실행 중인 에디터를 찾는다.
  - [ ] Antigravity 채팅에 `"현재 프로젝트의 unity status를 확인하고 폴더 구조만 읽어 줘(파일 수정 금지)"`라고 요청했을 때 정상 응답한다.

---

## 7. 연동 시 자주 겪는 문제 빠른 해결

| 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| **VS Code에서 `MonoBehaviour` 빨간 줄 / `.csproj Unsupported format` 오류** | 구형 `Visual Studio Code Editor` 패키지 사용 또는 `.csproj` 미생성 | `Visual Studio Editor`(`com.unity.ide.visualstudio` 2.0.20+)로 교체 후 `External Tools > Regenerate project files` 실행 |
| **Antigravity IDE에서 `C# Dev Kit` 설치 실패 / 라이선스 오류** | Open VSX 기반 독립 포크라 Microsoft 독점 확장 설치가 차단됨 | `C# Dev Kit` 대신 Open VSX의 오픈소스 C# 확장(OmniSharp 기반 등)을 설치해 사용 |
| **Antigravity IDE에서 Workspace / Team 계정 로그인 불가** | 독립형 Antigravity IDE는 개인 Google 계정 전용 | **방식 1(VS Code 확장)** 또는 **방식 3(Antigravity App)**으로 전환해 사용 |
| **Unity에서 더블 클릭 시 Antigravity IDE 대신 App이 열리거나 `.csproj`가 안 생김** | `External Script Editor`가 App 경로를 가리키거나 IDE 연동 패키지 누락 | `unity-ide-antigravity` 패키지 설치 후 Windows 기준 `Antigravity IDE\antigravity.exe` 지정 + `Regenerate project files` |
| **Antigravity App에서 `MCP Servers`나 `Skills & Rules` 메뉴가 안 보임** | `Interface Layout`이 `Knowledge Work`로 설정됨 | `Settings > General > Interface Layout`을 **`Software Engineering`**으로 변경 |
| **`.agents/` 아래 설정이나 프로젝트 MCP가 적용되지 않음** | 프로젝트 폴더의 Workspace Trust가 승인되지 않음 | 프로젝트 폴더 신뢰(Trust) 승인 후 새로고침/재시작 |
| **`unity pipeline editors`가 실행 중인 에디터를 못 찾음** | 컴파일 에러로 에디터가 **Safe Mode** 진입, 또는 `--project-path` 불일치 | 에디터 Console의 컴파일 오류부터 해결해 Safe Mode를 빠져나온 뒤 다시 확인 ([07. 주의점](./07_Cautions_And_Troubleshooting_Playbook.md) 참고) |
| **MCP 연결 시 `invalid trailing data at the end of stream` 오류** | `stdio` 파이프의 `stdout`에 JSON-RPC 외 일반 로그가 출력됨 | MCP 래퍼/실행 스크립트가 일반 로그를 `stderr`로만 출력하도록 설정 확인 |

---

## 🔗 다음 단계

* [← 00. Antigravity × Unity 개발 전체 흐름 한눈에 보기](./00_Overview_End_To_End_Workflow.md)
* [02. 프로젝트 착수 · 프롬프트 설계 · 메모리 세팅 →](./02_Project_Kickoff_Prompts_And_Memory.md)
* [07. 주의점 & 트러블슈팅 총정리](./07_Cautions_And_Troubleshooting_Playbook.md)
