[← guides 목록](./README.md) | [dev-docs 홈](../README.md) | [문서 템플릿](../templates/README.md) | [TIL 작성 가이드](./til-writing-guide.md)

---

# 🛠️ 마크다운(Markdown) 작성 가이드

> **목적:** 기술 문서, 학습 노트, TIL, GitHub README·PR 본문을 일관되고 읽기 쉽게 작성하기 위한 기본·확장 마크다운 문법을 익힙니다.

* **대상 환경:** GitHub Flavored Markdown (GFM), VS Code / Cursor 미리보기, GitHub 웹
* **작성일 / 최종 수정일:** 2026-12-18

---

## 1. 사전 준비물 (Prerequisites)

- [ ] 마크다운 파일(`.md`)을 편집할 텍스트 에디터 (VS Code, Cursor 등)
- [ ] (선택) 마크다운 실시간 미리보기 지원 환경 (`Ctrl + Shift + V` / `Cmd + Shift + V`)

---

## 2. 진행 절차 (Step-by-Step)

### Step 1. 제목과 텍스트 강조 작성하기

문서의 계층 구조는 `#` 개수(1~6단계)로 나누고, 핵심 용어나 코드 식별자는 강조 문법으로 구분합니다.

```markdown
# 제목 1 (H1 - 문서 대표 제목은 1개만 권장)
## 제목 2 (H2)
### 제목 3 (H3)
#### 제목 4 (H4)
##### 제목 5 (H5)
###### 제목 6 (H6)

- *기울임 (Italic)* 또는 _기울임_
- **굵게 (Bold)** 또는 __굵게__
- ***기울임 + 굵게***
- ~~취소선 (Strikethrough)~~
- `인라인 코드 (Inline Code)`
```

---

### Step 2. 목록, 체크리스트, 인용구 활용하기

```markdown
### 순서 없는 목록 (Unordered)
* 항목 1
  * 하위 항목 A
  * 하위 항목 B
- 항목 2
+ 항목 3

### 순서 있는 목록 (Ordered)
1. 첫 번째 항목
2. 두 번째 항목
3. 세 번째 항목

### 체크리스트 (Task Lists)
- [x] 마크다운 가이드 작성 완료
- [ ] 문서 링크 검증
- [ ] 코드 리뷰 진행

### 인용구 (Blockquotes)
> 핵심 요약이나 주의사항을 강조할 때 사용합니다.
> > 중첩된 인용구도 작성할 수 있습니다.
```

---

### Step 3. 링크, 이미지, 코드 블록, 수평선 넣기

코드 블록(`` ``` ``) 뒤에 언어 이름(`python`, `csharp`, `bash`, `text` 등)을 적으면 문법 강조(Syntax Highlighting)가 적용됩니다. 섹션 구분선(수평선)은 `*`, `-`, `_`를 3개 이상 연속 작성합니다.

````markdown
[구글 바로가기](https://www.google.com)

![대체 텍스트(Alt Text)](https://via.placeholder.com/150)

```python
def hello_world():
    print("안녕하세요, 마크다운!")

hello_world()
```

---
***
___
````

---

### Step 4. 표(Table)와 접기/펼치기(Details) 구성하기

표는 파이프(`|`)와 하이픈(`-`)으로 만들며, 콜론(`:`) 위치로 열 정렬(좌측 `:---`, 가운데 `:---:`, 우측 `---:`)을 지정합니다. 긴 로그나 부가 설명은 `<details>` HTML 태그로 접어 둘 수 있습니다.

```markdown
| 이름 | 직업 | 지역 |
| :--- | :---: | ---: |
| 홍길동 | 개발자 | 서울 |
| 김철수 | 디자이너 | 부산 |

<details>
<summary>여기를 눌러서 상세 내용을 확인하세요</summary>

숨겨져 있던 텍스트나 코드 블록이 나타납니다!
</details>
```

---

### Step 5. 확장 문법 활용하기 (각주 · 정의 목록 · 수식 · 이모지)

렌더러(GFM, KaTeX, Pandoc 등)에 따라 각주, 정의 목록, LaTeX 수식, 이모지 단축키를 추가로 사용할 수 있습니다.

```markdown
<!-- 1. 각주 (Footnotes) -->
마크다운은 존 그루버(John Gruber)가 개발했습니다[^1].

[^1]: 2004년에 아론 스와츠와 함께 공동 개발했습니다.

<!-- 2. 정의 목록 (Definition Lists - 일부 파서 지원) -->
마크다운
: 텍스트 기반의 마크업 언어로, 읽고 쓰기 쉬운 것이 특징입니다.

<!-- 3. 수식 표현 (LaTeX Math) -->
인라인 수식: $E = mc^2$

블록 수식:
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

<!-- 4. 이모지 단축키 (GitHub/GFM 등) -->
:smile: :tada: :fire: :rocket:
```

---

## 3. 동작 확인 (Verification)

1. VS Code / Cursor에서 `Ctrl + Shift + V` (macOS: `Cmd + Shift + V`)로 미리보기를 열어 표, 코드 블록, 링크가 의도대로 렌더링되는지 확인합니다.
2. 문서 내 상대 경로 링크(`[문서](./other.md)`)가 실제 파일명·대소문자와 정확히 일치하는지 점검합니다.

---

## 4. 자주 발생하는 오류 및 해결 방법 (Troubleshooting)

| 증상 / 문제 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 줄을 바꿔 썼는데 한 줄로 붙어 나옴 | 마크다운에서 단일 엔터는 공백으로 처리됨 | 문단 구분은 빈 줄 1줄 추가, 강제 줄바꿈은 줄 끝에 공백 2칸 또는 `<br>` 사용 |
| 표 안에 `|` 문자를 넣었더니 열이 깨짐 | 파이프(`|`)가 셀 구분 기호로 인식됨 | 본문 안의 파이프는 `\|`로 이스케이프하거나 인라인 코드 대신 유니코드 기호 사용 |
| 코드 블록 안에 백틱 3개(`` ``` ``) 예시를 넣었더니 블록이 중간에 닫힘 | 내부 백틱 3개가 외부 펜스를 닫아 버림 | 바깥 코드 펜스를 백틱 4개 이상 또는 물결표(`~~~`)로 감싸기 |
| 한 문단에 일반 `$` 기호 2개를 썼더니 글자가 수식처럼 기울어짐 | KaTeX/LaTeX 파서가 `$ ... $` 구간을 수식으로 해석 | 금액 등 일반 기호는 `\$100`처럼 백슬래시로 이스케이프하거나 인라인 코드(`$HOME`) 내부에 작성 |
| `<details>` 안에 빈 줄이 없으면 마크다운이 렌더링되지 않음 | `<summary>` 바로 다음 줄에 마크다운 블록이 붙음 | `<summary>...</summary>` 뒤에 **반드시 빈 줄 1줄**을 띄우고 내용 작성 |

---

## 🔗 참고 자료

- [GitHub Docs - Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Markdown Guide](https://www.markdownguide.org/)
- 관련 문서: [문서 템플릿 모음](../templates/README.md) · [TIL 작성 가이드](./til-writing-guide.md)
