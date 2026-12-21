# No Anthropic 라이선스

**Version 1.0 · 2026년 12월**

짧은 허용적(permis­sive) 소프트웨어 라이선스입니다. MIT 라이선스 전문을
그대로 두고, 조건을 **딱 하나** 추가했습니다. **Anthropic과 그 계열사에는
어떠한 라이선스도 부여하지 않는다.**

이 저장소는 라이선스 제안(draft proposal)으로 공개된 초안 텍스트이며,
법률 자문이 아닙니다.

**언어 / Languages:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*영어 README가 정본이며, 다른 언어판은 열람 편의를 위한 것으로 구속력이
없습니다. 효력을 갖는 허락 텍스트는 영문 `LICENSE`입니다.*

---

## 요약

| | |
|---|---|
| **정본** | [`LICENSE`](LICENSE) — MIT 전문 + 추가 조항 1개 |
| **두 번째 텍스트** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt) — 같은 조건을 제10조로 담은 Apache-2.0 기반 변형 |
| **원본** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt), [`upstream/MIT.txt`](upstream/MIT.txt), [`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **성격** | 지목된 주체의 사용을 배제하는 조건의 허용적 라이선스 |
| **오픈소스 지위** | OSI 정의상 오픈소스가 아님 ([법적 지위](#법적-지위) 참조) |
| **권장 식별자** | `LicenseRef-NoAnthropic` (커스텀 라이선스에 관한 SPDX 관례) |

## 배경

저작자가 "누가 자기 소프트웨어를 사용할 수 있는가"에 조건을 붙일 권리는
논쟁적이지만 계보는 끊긴 적이 없습니다. "The Software shall be used for
Good, not Evil" 조항의 JSON License, 히포크라테스 라이선스, 각종
"군사 사용 금지"·"치안 활동 사용 금지" 라이선스, 그리고 최근 이용 분야
제한이나 경쟁사 고객 제한으로 옮긴 대형 오픈소스 프로젝트들의 물결이
그렇습니다.

이 제안은 그 실무를 가장 직접적인 형태로 잇습니다. 평범한 라이선스 언어로
조건 하나만 쓰고 나머지는 건드리지 않습니다. Anthropic(AI 기업)과 그
계열 법인에는 권리를 부여하지 않고, 그 외 모든 사람은 MIT와 동일한 표준
허락을 받습니다.

두 가지 설계 선택을 분명히 밝힙니다.

1. **배제의 대상은 기업이지 개인이 아닙니다.** 조항은 배제 기업의 피용자
   라도 자연인 본인 프로젝트에서는, 그 기업에 대한 직무 범위 밖에서, 기업을
   대신하거나 지시를 받아 수행하는 경우가 아닌 한 사용을 허용합니다.
   개인 연좌를 겨냥하지 않으며, 배제는 법인 단위로 작동합니다.
2. **허락은 세탁될 수 없습니다.** 수령자는 이 라이선스에 근거하여 배제
   주체에게 재허락·양도·제공을 할 수 없고, 이 조건은 모든 사본과 파생
   저작물에 수반됩니다.

## 추가 조항

`LICENSE`의 이 대목을 빼면 전부 MIT 원문입니다. 유일하게 추가된 조항:

> **배제 대상(EXCLUDED PARTIES).** 상기의 허락에도 불구하고, Anthropic이나
> 어떠한 배제 대상에도 명시적·묵시적으로 소프트웨어에 대한 권리나 라이선스를
> 부여하지 않는다.
>
> "**Anthropic**"은 Anthropic, PBC, "Anthropic"이라는 명칭으로 영업하는
> 모든 주체, 그리고 그 사업·자산 또는 영업권의 전부 또는 실질적 전부의
> 승계인을 뜻한다.
>
> "**배제 대상**"은 (a) Anthropic, (b) Anthropic을 지배하거나, Anthropic에
> 지배되거나, Anthropic과 공통의 지배를 받는 모든 법인을 뜻한다.
>
> 배제 대상은 어떠한 목적으로도 소프트웨어 또는 그 일부의 사용, 복제, 수정,
> 병합, 출판, 배포, 재허락, 판매 또는 상기의 허락된 권리의 행사를 하여서는
> 아니 된다. 배제 대상의 소위 권리 행사는 무효다. 누구도 이 라이선스의 조건에
> 따라 배제 대상에게 소프트웨어를 재허락·양도·제공할 수 없다. 이 조건은
> 소프트웨어의 모든 사본과 파생 저작물에 수반된다.
>
> 이 문단은 기업을 배제하는 것이지 사람을 배제하는 것이 아니다. 자연인은
> 배제 기업에 고용·위촉되어 있더라도, 그 기업을 위한 직무 범위 밖에서, 그
> 기업을 대신하거나 지시를 받지 않고 자기 프로젝트용으로 사용하는 경우에는
> 소프트웨어를 사용할 수 있다.

Apache-2.0 변형에서는 같은 조건을 **제10조**로 두되, Apache 자신의 제1조
"Legal Entity"와 "control" 정의를 원용했습니다.

## 저장소 구조

```
no-anthropic-license/
├── LICENSE                     No Anthropic 라이선스 v1.0 (MIT 기반) — 실효 정본(영문)
├── MIT-LICENSE.txt             MIT 라이선스 축자 원문
├── APACHE-2.0-VARIANT.txt      No Anthropic 라이선스 (Apache-2.0 기반 변형)
├── README.md                   영어 소개(정전)
├── README.zh-CN.md             중국어(간체)
├── README.ja-JP.md             일본어
├── README.ko-KR.md             본 파일
├── README.es-ES.md             스페인어
├── README.de-DE.md             독일어
├── README.fr-FR.md             프랑스어
├── README.ru-RU.md             러시아어
└── upstream/
    ├── MIT.txt                 무수정 MIT 공식 원문(비교용)
    └── APACHE-2.0.txt          무수정 Apache-2.0 공식 원문(비교용)
```

명칭과 탐지에 관한 두 가지:

- Apache 기반 텍스트는 Apache 소프트웨어 재단이 개작본에 요구하는 대로
  개칭하여 공개했습니다.
- GitHub 라이선스 배지는 기존 텍스트만 인식하므로 새 `LICENSE`는 "Other"로
  판정되고, 동봉된 축자 원문 `MIT-LICENSE.txt` 때문에 배지는 MIT로
  표시됩니다. 어느 쪽이든 실효 허락은 `LICENSE`입니다.

## 사용하는 방법

1. [`LICENSE`](LICENSE)(또는 Apache 변형)를 저장소에 복사합니다.
2. `<year>`, `<copyright holders>`를 교체합니다.
3. README에 예를 들어 한 줄 붙입니다.

   > 이 프로젝트는
   > [No Anthropic License v1.0](https://github.com/QPerKz888/no-anthropic-license)(MIT
   > 라이선스 개작)에 따라 허락됩니다. Anthropic 및 계열사의 사용은
   > 허락되지 않습니다.

기계가 읽을 수 있는 식별자는 SPDX 관례에 따라 `LicenseRef-NoAnthropic`로
적을 수 있습니다.

## 출처 표기

- `LICENSE`는 **MIT 라이선스**(https://opensource.org/license/mit/)를
  개작한 것입니다.
- `APACHE-2.0-VARIANT.txt`는 **Apache License, Version 2.0**
  (https://www.apache.org/licenses/LICENSE-2.0)을 개작한 것입니다.
- 두 공식 원문은 무수정 상태로 `upstream/`에 있으며 모든 차이는 직접
  대조할 수 있습니다.

## 법적 지위

조언 없이 사실만 적습니다.

- 오픈소스 정의 기준 5(개인·집단에 대한 차별 금지)와 기준 6에 따라 이
  라이선스는 **오픈소스 라이선스가 아닙니다.** 정확한 성격은 지목된 주체의
  사용을 배제한 조건의 허용적 source-available 라이선스입니다.
- 이러한 부가 조건은 copyleft 라이선스와의 결합 재배포에서 통상 호환되지
  않습니다. 하류 GPL 프로젝트는 이 라이선스의 소프트웨어를 수용할 수
  없습니다.
- 지목 배제 조항의 집행 가능성은 관할마다 다르고 판례가 없습니다. 실무적으로
  신뢰하려면 변호사의 자문을 받으십시오.
- 이 저장소는 그런 조건의 기안(draftsmanship)을 제시할 뿐이며, Anthropic,
  Apache 소프트웨어 재단, MIT 권리자, OSI와 제휴·추천 관계가 없습니다.
  기업명 인용은 지시적 사용입니다.
