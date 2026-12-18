[← concepts 목록](./README.md) | [dev-docs 홈](../README.md) | [GitHub 개념](./github.md) | [저장소 LICENSE](../LICENSE)

---

# 💡 MIT 라이선스 (MIT License)

> **핵심 요약:** MIT 라이선스는 원저작권 고지와 라이선스 전문만 유지하면 사용, 복제, 수정, 배포, 상업적 이용 및 비공개 소스 전환까지 모두 허용하는 가장 간결하고 자유도가 높은 **허가형(Permissive) 오픈소스 라이선스**입니다.

* **분류:** 오픈소스 / 소프트웨어 라이선스 (Open Source License)
* **관련 키워드:** `#MITLicense` `#OpenSource` `#PermissiveLicense` `#Copyright` `#NoWarranty` `#Apache2` `#GPL`
* **사전 지식 / 대상 독자:** 기본적인 오픈소스 개념과 소프트웨어 저작권을 이해하고, 저장소에 라이선스를 적용하려는 개발자

---

## 1. 개요 및 등장 배경 (Why)

소프트웨어 소스코드를 공개하더라도 "어디까지 써도 되는지", "상업 제품에 넣어도 되는지", "수정본을 반드시 다시 공개해야 하는지"가 명시되어 있지 않으면, 저작권법상 타인은 해당 코드를 마음대로 복제·사용할 수 없습니다.

* **등장 배경:** 수정한 소스코드까지 모두 오픈소스로 공개해야 하는 강한 제약(Copyleft, 예: GPL)에서 벗어나, 학계와 기업이 코드를 부담 없이 자유롭게 공유하고 재사용할 수 있도록 **매사추세츠 공과대학교(MIT)**에서 제정한 허가형 라이선스입니다.
* **핵심 비유:** **"저작권자 이름표만 떼지 않으면 마음대로 고치고 팔아도 되며, 단 문제 발생 시 책임은 지지 않는다"**는 초간단 이용 허가서입니다.

---

## 2. 동작 원리 및 구조 (How)

### 2.1 MIT 라이선스의 3가지 핵심 요소

1. **보장되는 광범위한 권리:** 사용(Use), 복제(Copy), 수정(Modify), 병합(Merge), 출판(Publish), 배포(Distribute), **서브라이선스(Sublicense) 부여**, **상업적 판매(Sell)**를 모두 제한 없이 허용합니다.
2. **유일한 의무 (저작권 및 라이선스 고지):** 소프트웨어의 모든 복제본이나 상당 부분(substantial portions)을 배포할 때, **원저작권 표시(Copyright notice)**와 **MIT 라이선스 전문**을 반드시 함께 포함해야 합니다.
3. **면책 조항 (No Warranty / AS-IS):** 소프트웨어는 "있는 그대로(AS IS)" 제공되며, 버그·데이터 손실·상업적 손해 등 사용 중 발생하는 모든 문제에 대해 원저작자는 어떠한 보증이나 법적 책임도 지지 않습니다.

### 2.2 프로젝트 적용 절차 (3단계)

1. 프로젝트 루트 디렉터리에 **`LICENSE`** (또는 `LICENSE.txt`) 파일을 생성합니다.
2. 파일 내부에 **MIT 라이선스 전문**을 넣고, 저작권 연도(`YYYY`)와 저작권자 이름(개인 또는 팀/조직명)을 기입합니다.
3. 필요 시 `README.md` 하단이나 주요 소스 파일 상단에 라이선스 안내 배지·주석을 함께 명시합니다.

---

## 3. 특징 및 비교

### 3.1 주요 오픈소스 라이선스 비교 (`MIT` vs `Apache 2.0` vs `GPL v3`)

| 구분 | MIT License | Apache License 2.0 | GNU GPL v3 |
| :--- | :--- | :--- | :--- |
| **라이선스 성격** | **허가형 (Permissive)** | **허가형 (Permissive)** | **카피레프트 (Copyleft / 전염성)** |
| **상업적 이용** | 가능 | 가능 | 가능 (단, 소스 공개 의무 동반) |
| **소스 비공개(독점화)** | **허용** (수정 후 비공개 판매 가능) | **허용** (단, 변경 사항 고지 필요) | **불가** (파생 저작물도 GPL로 소스 공개 필수) |
| **특허권 명시 조항** | 명시적 특허 라이선스 부여 조항 없음 | **명시적 특허 라이선스 및 특허 소송 방어 조항 포함** | 명시적 특허 라이선스 조항 포함 |
| **핵심 의무** | 저작권 및 라이선스 전문 포함 | 저작권·라이선스·`NOTICE` 유지 및 변경 사항 명시 | 전체 소스코드 공개 및 동일 라이선스 유지 |
| **적합한 사용 사례** | 오픈소스 라이브러리, 개인/스타터 프로젝트, 교육용 저장소 | 기업 주도 대형 오픈소스, 특허 보호가 필요한 프레임워크 | 모든 파생 코드도 커뮤니티에 환원되길 원하는 프로젝트 |

### 3.2 장단점 및 안티 패턴

* **장점:** 조항이 한 문단 수준으로 극도로 간결해 법률 해석 분쟁 소지가 적고, 기업·개인 모두 도입 부담이 없어 수많은 생태계(예: React, Vue.js, .NET 오픈소스 등)가 표준으로 채택합니다.
* **단점 / 부적합 사례:**
  * 수정된 코드를 타인이 가져가 비공개 상용(Closed-source) 소프트웨어로 독점 판매하는 것을 막을 수 없습니다. (소스 공개 강제가 필요하면 **GPL 계열** 선택)
  * 특허권 취급이 명확히 적혀 있지 않아, 기여자 간 특허 보호가 중요한 기업용 프로젝트에는 **Apache 2.0**이 더 적합합니다.

---

## 4. 예제 코드 (`LICENSE` 파일 전문 형식)

```text
MIT License

Copyright (c) 2026 [저작권자 이름 또는 팀명]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 5. 주의사항 및 오해하기 쉬운 점

* **"MIT 라이선스니까 원저작자 이름을 지우고 내 이름으로 바꿔도 된다"는 오해:** 상업적 사용과 수정은 자유롭지만, 원저작자의 `Copyright` 표기와 라이선스 전문을 **삭제하거나 훼손하면 라이선스 위반**이 됩니다. 내가 수정·추가한 부분에 대해서는 내 저작권을 병기하되 원저작권 고지는 반드시 유지해야 합니다.
* **"라이선스 파일이 없으면 그냥 MIT와 같겠지"라는 오해:** GitHub 등에 `LICENSE` 파일 없이 공개된 저장소는 오픈소스가 아니라 **모든 권리가 유보된(All Rights Reserved)** 상태이므로 원칙적으로 타인이 무단 복제·사용할 수 없습니다. 공유 목적이라면 반드시 라이선스를 명시해야 합니다.
* **무보증(AS-IS) 조항의 의미:** MIT 라이선스 라이브러리를 프로덕션에 도입했을 때 발생하는 보안 취약점이나 버그에 대해 원저작자에게 법적 책임을 물을 수 없으므로, 도입하는 측이 직접 검증과 유지보수 책임을 져야 합니다.

---

## 💡 핵심 정리 (Key Takeaways)

1. **MIT 라이선스**는 저작권·라이선스 전문 고지와 면책 조항(AS-IS)을 조건으로 상업 이용·수정·비공개 배포까지 폭넓게 허용하는 **허가형 오픈소스 라이선스**입니다.
2. 프로젝트 루트에 **`LICENSE`** 파일을 추가하고 연도와 저작권자를 기입하는 것만으로 간편하게 적용할 수 있습니다.
3. 파생 코드의 소스 공개 강제가 필요하면 **GPL**, 명시적 특허 보호가 중요하면 **Apache 2.0**과 비교해 프로젝트 철학에 맞게 선택해야 합니다.

---

## 🔗 참고 자료

- [Open Source Initiative (OSI) - The MIT License](https://opensource.org/license/mit)
- [Choose a License (GitHub 제공 라이선스 선택 가이드)](https://choosealicense.com/licenses/mit/)
- 관련 문서: [GitHub 개념 정리](./github.md) · [현재 저장소 LICENSE](../LICENSE)
