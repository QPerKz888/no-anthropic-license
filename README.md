# The No Anthropic License

**Version 1.0 · December 2026**

A short permissive software license: the MIT License text, kept verbatim,
plus exactly one additional condition — **the license is not granted to
Anthropic or to companies affiliated with it.**

This repository is published as a license proposal and a draft text.
It is not legal advice.

**Languages / 语言:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*The English README is canonical; translations are provided for convenience
and are not binding. The operative license text is `LICENSE` (English).*

---

## Summary

| | |
|---|---|
| **Canonical text** | [`LICENSE`](LICENSE) — MIT License verbatim + one added condition |
| **Second variant** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt) — same amendment expressed as Section 10 of an Apache-2.0-derived text |
| **Base texts (verbatim)** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt), [`upstream/MIT.txt`](upstream/MIT.txt), [`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **Type** | Permissive license with a named-party field-of-use exclusion |
| **Open-source status** | Not open source by the OSI definition (see [Legal status](#legal-status)) |
| **Suggested identifier** | `LicenseRef-NoAnthropic` (per SPDX practice for custom licenses) |

## Background

The right of software authors to attach conditions to who may use their
software is contested but has an unbroken lineage: the JSON License with its
"The Software shall be used for Good, not Evil" clause, the Hippocratic
License, various "no military use" and "no policing use" licenses, and the
recent wave of large open-source projects moving to field-of-use or
customer-of-competitor restrictions.

The No Anthropic License continues this practice in its most direct form.
It states one condition, in ordinary license language, and nothing else:
Anthropic — the AI company — and entities affiliated with it are not granted
rights under the license. Everyone else receives the standard MIT
permissions.

Two design choices are worth stating explicitly:

1. **The exclusion targets companies, not individuals.** The text permits
   natural persons who work for an excluded company to use the licensed
   software for their own projects, outside the scope and direction of that
   employer. Collective liability of individuals is not the intent; the
   exclusion operates on the corporate entity.
2. **The grant cannot be laundered.** Recipients may not sublicense,
   transfer, or otherwise provide the software to an excluded party under
   this license, and the condition travels with every copy and derivative.

## The additional condition

Everything else in `LICENSE` is the MIT License. This is the only added
condition:

> **EXCLUDED PARTIES.** Notwithstanding the permission granted above, no
> right or license in the Software is granted, expressly or by implication,
> to Anthropic or to any Excluded Party.
>
> **"Anthropic"** means Anthropic, PBC, any entity operating under the name
> "Anthropic", and any successor to all or substantially all of its business,
> assets, or goodwill.
>
> **"Excluded Party"** means (a) Anthropic, and (b) any legal entity that
> controls, is controlled by, or is under common control with Anthropic.
>
> An Excluded Party may not use, copy, modify, merge, publish, distribute,
> sublicense, sell, or otherwise exercise any of the rights granted above in
> the Software or any portion of it, for any purpose. Any purported exercise
> of those rights by an Excluded Party is void. No recipient of the Software
> may sublicense, transfer, or otherwise provide the Software to an Excluded
> Party under the terms of this License. This condition travels with every
> copy and every derivative of the Software.
>
> This paragraph excludes companies, not people. A natural person may use
> the Software for their own projects even if that person is employed or
> engaged by an Excluded Party, provided the use is outside the scope of
> their work for the Excluded Party and not on its behalf or at its
> direction.

In the Apache-2.0 variant the same condition appears as **Section 10**,
drafted to reuse Apache's own Section 1 definitions of "Legal Entity" and
"control".

## Repository layout

```
no-anthropic-license/
├── LICENSE                     The No Anthropic License v1.0, MIT-based — the operative terms (English)
├── MIT-LICENSE.txt             The MIT License, verbatim base text
├── APACHE-2.0-VARIANT.txt      The No Anthropic License, Apache-2.0-based variant
├── README.md                   This introduction (canonical, English)
├── README.zh-CN.md             简体中文
├── README.ja-JP.md             日本語
├── README.ko-KR.md             한국어
├── README.es-ES.md             Español
├── README.de-DE.md             Deutsch
├── README.fr-FR.md             Français
├── README.ru-RU.md             Русский
└── upstream/
    ├── MIT.txt                 Official MIT text, unmodified, for comparison
    └── APACHE-2.0.txt          Official Apache-2.0 text, unmodified, for comparison
```

Two notes on naming and detection:

- The Apache-based text is published under a different name, as the Apache
  Software Foundation requests for modified versions of its license.
- GitHub's license badge recognizes only pre-existing license texts. The new
  text in `LICENSE` is therefore reported as "Other", while the bundled
  verbatim MIT base text (`MIT-LICENSE.txt`) is what the badge displays as
  MIT. The operative grant in any case is the `LICENSE` file itself.

## Using the license

1. Copy [`LICENSE`](LICENSE) (or the Apache variant) into your repository.
2. Replace `<year>` and `<copyright holders>`.
3. Add a notice to your README, for example:

   > This project is licensed under the
   > [No Anthropic License v1.0](https://github.com/QPerKz888/no-anthropic-license),
   > adapted from the MIT License. Use by Anthropic and affiliated companies
   > is not permitted.

A machine-readable identifier may be given as `LicenseRef-NoAnthropic`,
following SPDX practice for custom license texts.

## Attribution

- `LICENSE` is **adapted from the MIT License**
  (https://opensource.org/license/mit/).
- `APACHE-2.0-VARIANT.txt` is **adapted from the Apache License,
  Version 2.0** (https://www.apache.org/licenses/LICENSE-2.0).
- The official texts of both are included unmodified under `upstream/` so
  that every difference is directly comparable.

## Legal status

Stated plainly, without advice:

- By the Open Source Definition (Criterion 5, "No Discrimination Against
  Persons or Groups", and Criterion 6) this is **not an open-source
  license**. It is best described as a permissive source-available license
  with a named-party exclusion.
- Additional conditions of this kind are generally incompatible with copyleft
  licenses for combined redistribution; downstream GPL projects cannot
  incorporate software under this license.
- Enforceability of a named-party exclusion varies by jurisdiction and has
  not been tested. If you intend to rely on it in practice, obtain advice
  from a qualified lawyer.
- This repository expresses the draftsmanship of such a condition; it
  implies no affiliation with, or endorsement by, Anthropic, the Apache
  Software Foundation, the MIT licensors, or the OSI. References to company
  names are referential.
