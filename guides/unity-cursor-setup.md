[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [IDE 개념 정리](../concepts/ide.md) | [C# 학습 노트](../notes/csharp-notes/README.md)

---

# 🛠️ Unity와 Cursor AI 연동 가이드

> **목적:** Unity의 외부 스크립트 에디터로 Cursor를 지정하고, C# 필수 확장 프로그램 3종과 Unity MCP를 연결하여 코드 자동완성·디버깅 및 AI 에이전트의 에디터 제어 환경을 구축합니다.

* **대상 환경:** Windows 10/11 또는 macOS, Unity (2021.3 LTS 이상 / Unity 6), Cursor
* **작성일 / 최종 수정일:** 2026-12-18

---

## 1. 사전 준비물 (Prerequisites)

- [ ] Unity Hub 및 Unity 에디터 설치 완료
- [ ] [Cursor](https://cursor.com/) 설치 완료
- [ ] (.NET SDK / 디버깅용) 로컬 환경에 호환되는 .NET SDK 설치 권장
- [ ] *(오픈소스 MCP for Unity 사용 시)* `Python 3.10+` 및 `uv` 패키지 매니저 설치 완료

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 유니티에서 기본 스크립트 에디터로 Cursor 지정하기

유니티에서 C# 스크립트를 더블 클릭했을 때 Cursor로 열리고 프로젝트 솔루션(`.sln`, `.csproj`)이 정상 인식되도록 연결합니다.

1. **Cursor 연동 패키지 설치 (선택 사항 — 목록 자동 등록용)**
   * 유니티 상단 메뉴에서 **`Window > Package Manager`**를 엽니다.
   * 왼쪽 상단 **`+`** 버튼을 눌러 **`Add package from git URL...`**을 선택합니다.
   * 아래 커뮤니티 Cursor IDE 연동 패키지 주소를 입력해 설치합니다.

```text
https://github.com/boxqkrtm/com.unity.ide.cursor.git
```

2. **외부 에디터(`External Script Editor`) 변경**
   * 유니티 상단 메뉴 **`Edit > Preferences`** (macOS는 **`Unity > Settings`**)로 이동합니다.
   * 좌측 탭에서 **`External Tools`**를 클릭한 뒤, **`External Script Editor`** 항목을 **Cursor**로 변경합니다.
3. **경로가 목록에 보이지 않을 경우 직접 지정**
   * 드롭다운에서 **`Browse...`**를 눌러 설치된 Cursor 실행 파일을 직접 선택합니다.
   * **Windows 기본 경로:** `C:\Users\<사용자명>\AppData\Local\Programs\cursor\Cursor.exe`
   * **macOS 기본 경로:** `응용 프로그램(Applications)` 폴더 내 `Cursor.app`
4. **프로젝트 파일(`.csproj`) 재생성**
   * 같은 화면 하단의 **`Generate .csproj files for:`** 항목에서 `Embedded packages`, `Local packages`, `Registry packages` 등을 체크합니다.
   * **`Regenerate project files`** 버튼을 클릭해 `.sln` / `.csproj` 파일을 갱신합니다.

---

### Step 2. Cursor 내부에 C# 및 Unity 필수 확장 프로그램 설치하기

Cursor가 Unity의 C# 문법과 엔진 API를 정확히 해석하고 IntelliSense(자동 완성) 및 디버깅을 지원하려면 전용 확장 3종이 필요합니다.

1. Cursor 화면 좌측 확장(Extensions) 아이콘을 누르거나 단축키 **`Ctrl + Shift + X`** (macOS: **`Cmd + Shift + X`**)를 입력합니다.
2. 검색창에서 **Microsoft 제작 확장 프로그램 3종**을 차례대로 검색해 `Install` 합니다.
   * **`C#`**: 기본 C# 언어 지원 및 문법 강조
   * **`C# Dev Kit`**: 솔루션 탐색기 및 IntelliSense 자동 완성 지원
   * **`Unity`**: Unity 전용 디버깅 및 `MonoBehaviour` 이벤트 함수 자동 완성 지원

---

### Step 3. AI 에이전트 제어용 Unity MCP 연결하기

단순 코드 편집을 넘어 Cursor AI 에이전트가 Unity 씬(Scene)의 오브젝트 배치와 콘솔 로그까지 직접 읽고 제어하게 만들려면 **Unity MCP**를 연결합니다.

#### 방법 A: Unity 6 공식 MCP 사용 시

1. Unity 에디터 상단 AI 메뉴에서 **AI Assistant 패키지**를 설치합니다.
2. **`Edit > Project Settings > AI > Unity MCP`**로 이동합니다.
3. **`Integrations`** 항목에서 **Cursor** 옆의 **`Configure`** 버튼을 눌러 자동 등록합니다.

#### 방법 B: 오픈소스 MCP for Unity 사용 시 (`Python` + `uv` 필요)

1. PC에 `Python`(3.10+)과 `uv` 패키지 매니저가 설치되어 있는지 터미널에서 확인합니다. (`python --version`, `uv --version`)
2. Unity **`Window > Package Manager`** → **`+`** → **`Add package from git URL...`**에 아래 주소를 입력해 설치합니다.

```text
https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main
```

3. Unity 상단 메뉴 **`Window > MCP for Unity`** 창을 열고, 클라이언트(Client)를 **Cursor**로 선택한 뒤 **`Auto Configure`**(및 브리지 실행 상태 확인)를 클릭합니다.

---

## 3. 동작 확인 (Verification)

1. **스크립트 편집 및 자동 완성 확인:** Unity 프로젝트 창에서 C# 스크립트를 더블 클릭했을 때 Cursor가 열리고, `MonoBehaviour`, `Transform` 입력 시 자동 완성 및 정의로 이동(`F12`)이 정상 작동하는지 확인합니다.
2. **MCP 서버 연결 확인:** Cursor 설정(**`Ctrl + Shift + J`** 또는 `Cursor Settings > MCP`)에서 `UnityMCP` 서버 옆에 **초록색 활성 표시(불)**가 켜져 있는지 확인합니다.

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| Cursor에서 Unity API(`MonoBehaviour` 등)가 빨간 줄로 뜨거나 자동 완성이 안 됨 | `.csproj` 미생성 또는 C# / Unity 확장 미설치 | `External Tools`에서 `Generate .csproj files for:` 체크 후 `Regenerate project files` 클릭, Cursor에서 C#·C# Dev Kit·Unity 확장 설치 확인 |
| 스크립트를 더블 클릭해도 Cursor가 열리지 않음 | `External Script Editor` 경로 미지정 | `Preferences > External Tools`에서 `Browse...`로 `Cursor.exe`(또는 `Cursor.app`) 직접 지정 |
| `MCP for Unity`에서 `uv` 또는 `Python`을 찾지 못함 | `Python` / `uv` 미설치 또는 `PATH` 미반영 | Python 3.10+ 및 `uv` 설치 후 Unity·Cursor·터미널을 완전히 재시작하여 `PATH` 갱신 |
| Cursor MCP 설정에서 서버 상태가 빨간색이거나 응답 없음 | Unity 에디터가 닫혀 있거나 Bridge가 중지됨 | Unity 에디터를 연 상태에서 `Window > MCP for Unity`의 브리지 실행(`Start Bridge`) 상태 확인 후 MCP 토글 재시작 |

---

## 🔗 참고 자료

- [Unity Manual - Integrated development environment (IDE) support](https://docs.unity3d.com/Manual/ScriptingToolsIDEs.html)
- [CoplayDev/unity-mcp (MCP for Unity) GitHub](https://github.com/CoplayDev/unity-mcp)
- [boxqkrtm/com.unity.ide.cursor GitHub](https://github.com/boxqkrtm/com.unity.ide.cursor)
- 관련 문서: [IDE 개념 정리](../concepts/ide.md) · [C# 코드 구성 요소](../concepts/csharp-code-structure.md)
