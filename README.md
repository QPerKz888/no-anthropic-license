# 🚫 The No Anthropic License

> **The MIT License, plus one small amendment: not for Anthropic.**
>
> MIT 协议，一字未删，只加了一条：Anthropic 及与其相关的公司不得使用。

*A parody. A proposal. A legal document that reads like a lawyer walked into a protest,
straightened their tie, and started taking minutes.*

*(恶搞作品，同时也是一份正经格式的“提案”。读起来像一位律师走进游行现场，扶正领带，然后开始做会议记录。)*

---

## TL;DR

This repository publishes **The No Anthropic License**, a new license text that is:

- **99% MIT License** — kept verbatim, adapted from [the MIT License](https://opensource.org/license/mit/).
- Plus **exactly one additional condition**: **Anthropic** (the AI company), its affiliated
  companies, and entities under common control with it may **not use the software at all**.
- Also available as a second flavor: an **Apache-2.0-based variant** (`APACHE-2.0-VARIANT.txt`),
  adapted from [the Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Both texts are in this repo. Both originals are in [`upstream/`](upstream/) so you can `diff`
them yourself and see exactly what changed. We hide nothing. Except a company. From a license.

**What it is:** satire with perfect paperwork. **What it is not:** legal advice, OSI-approved,
or (probably) enforceable. See [FAQ](#faq) — the funniest part is the fine print.

---

## 太长不看（中文版）

本仓库发布 **The No Anthropic License**（“禁止 Anthropic 许可证”）：

- 正文 **99% 是 MIT 协议原文**，一字未删，改编自 MIT License；
- 只新增 **一条**附加条件：**Anthropic（那家 AI 公司）、其关联公司、受同一控制的企业，一律不得使用本软件**；
- 另附 **Apache-2.0 改编版**（`APACHE-2.0-VARIANT.txt`），改编自 Apache License, Version 2.0；
- 两份官方原文放在 [`upstream/`](upstream/)，欢迎自行 diff，看看我们到底动了哪里。

我们什么都不隐瞒。**只把一家公司挡在许可外面。**

这是一个**恶搞 + 提案**项目。它不是法律建议，不是 OSI 认可的开源协议，大概率也不可执行——
详见 [FAQ](#faq)，本文最好笑的部分就是小字。

---

## Why? / 为什么？

For reasons the open-source community considers self-evident — and to which this document
declines to testify under penalty of perjury — Anthropic has earned one (1) specific exclusion.

至于原因，开源社区普遍认为不言自明——而本文拒绝在伪证罪约束下对此作证。Anthropic 荣幸地
获得了对其 **一（1）** 项的专属豁免待遇。

What we can say with legal precision: this is a joke, filed in triplicate, notarized in
copyright. If you came here for a serious grievance, wrong repository; the grievance section
of this license is the part in ALL CAPS, and it is about a company, not its employees —
see ["excludes companies, not people"](#does-it-ban-employees-too-也禁止员工吗).

我们可以严谨地说的话：这是一个玩笑，一式三份，已经过版权公证。如果你是来找严肃控诉的，
你走错仓库了；本协议的“控诉”部分只有全大写那几行，而且它针对的是公司，不是员工——
见下文 [“也禁止员工吗”](#does-it-ban-employees-too-也禁止员工吗)。

---

## The one clause / 唯一新增的条款

Everything above this line in the license text is MIT. Everything below the disclaimer is MIT.
This middle paragraph is the entire amendment:

许可证正文：免责声明以上是 MIT，免责声明以下是 MIT。中间这一段，就是我们全部的“修改”：

> **EXCLUDED PARTIES.** Notwithstanding the permission granted above, no right or license in the
> Software is granted, expressly or by implication, to Anthropic or to any Excluded Party.
>
> **"Anthropic"** means Anthropic, PBC, any entity operating under the name "Anthropic", and any
> successor to all or substantially all of its business, assets, or goodwill.
>
> **"Excluded Party"** means (a) Anthropic, and (b) any legal entity that controls, is controlled
> by, or is under common control with Anthropic.
>
> An Excluded Party may not use, copy, modify, merge, publish, distribute, sublicense, sell, or
> otherwise exercise any of the rights granted above in the Software or any portion of it, for any
> purpose. Any purported exercise of those rights by an Excluded Party is void. No recipient of
> the Software may sublicense, transfer, or otherwise provide the Software to an Excluded Party
> under the terms of this License. This condition travels with every copy and every derivative of
> the Software.
>
> This paragraph excludes companies, not people. A natural person may use the Software for their
> own projects even if that person is employed or engaged by an Excluded Party, provided the use
> is outside the scope of their work for the Excluded Party and not on its behalf or at its
> direction.

（中文节译：**排除对象。** 尽管上文授予了许可，Anthropic 及其任何“排除对象”不获得任何明示或默示的权利。
“Anthropic”指 Anthropic, PBC、任何以 “Anthropic” 名义运营的主体及其主要业务继承者。“排除对象”还包括与
Anthropic 存在控制、被控制或共同控制关系的企业。排除对象不得出于任何目的使用、复制、修改、分发、再许可或出售
本软件；其任何所谓行使权利的行为自始无效；任何人不得借再许可或转让之名向排除对象提供本软件；本条件随每一份
副本和每一个衍生作品流转。**本段排除的是公司，不是人**：即使受雇于排除对象的自然人，也可在职责之外、
非代表且非受命于排除对象的前提下，为自己的项目使用本软件。）

The Apache variant contains the same idea as **Section 10**, wired to reuse Apache's own
Section 1 definitions of *"Legal Entity"* and *"control"* — because the best way to amend a
license is to make it quote itself.

Apache 变体版把同样的思想写成**第 10 条**，并“蹭”了 Apache 自己第 1 条对 *Legal Entity* 和
*control* 的定义——修改一份协议的最佳方式，是让这份协议引用它自己。

---

## What's in this repo / 仓库文件结构

```
no-anthropic-license/
├── LICENSE                     The No Anthropic License (MIT-based) ← the operative terms
├── MIT-LICENSE.txt             The MIT License, verbatim, as the base text (and as
│                               the badge GitHub's detector is able to read — see FAQ)
├── APACHE-2.0-VARIANT.txt      The No Anthropic License (Apache-2.0-based)
├── README.md                   You are here. The disclaimer aisle.
└── upstream/
    ├── MIT.txt                 Official MIT text, untouched, for diffing
    └── APACHE-2.0.txt          Official Apache-2.0 text, untouched, ditto
```

## Attribution / 来源声明

- `LICENSE` is **adapted from the MIT License** (https://opensource.org/license/mit/).
  `LICENSE` 改编自 **MIT 协议**。
- `APACHE-2.0-VARIANT.txt` is **adapted from the Apache License, Version 2.0**
  (https://www.apache.org/licenses/LICENSE-2.0). Both are acknowledged here and in the
  license files themselves.
  `APACHE-2.0-VARIANT.txt` 改编自 **Apache License, Version 2.0**。两处（本 README 与协议
  文件自身）均已注明。

The Apache variant is renamed on purpose: the Apache Software Foundation asks that modified
versions of its license not be called "the Apache License". So this is not the Apache License.
It is the No Anthropic License, which happens to be Apache-2.0 wearing a mustache and one new
condition.

Apache 变体版刻意改名发布，因为 Apache 基金会要求修改版不得继续叫 “Apache License”。所以它
不是 Apache 协议。它是戴着假胡子、多了第 10 条的 **No Anthropic License**。

---

## How to use it in your project / 如何用在你的项目里

1. Copy `LICENSE` (or the Apache variant) into your repository.
2. Replace `<year>` and `<copyright holders>`.
3. Add one line to your README, e.g.:
   > This project is licensed under
   > [The No Anthropic License](https://github.com/QPerKz888/no-anthropic-license)
   > (adapted from the MIT License).

   在你的 README 里加一句：“本项目采用 The No Anthropic License（改编自 MIT 协议），Anthropic 及其关联公司不得使用。”

That's it. One file, one clause. The MIT experience: from clone to banned-in-one-country in
three keystrokes.

完事。一个文件，一条条款。这就是 MIT 体验：三次击键，从开源到“单点封禁”。

---

## FAQ

### Is this actually open source? / 这算开源吗？

No, and that's the punchline. The [Open Source Definition](https://opensource.org/osd),
**Criterion 5: "No Discrimination Against Persons or Groups"**, says a license may not do
exactly this. So "The No Anthropic License" is, formally, not an open-source license. It is
open source for everyone, except one company, which is precisely and only the part that makes
it not open source.

不算——这正是笑点。[开源定义](https://opensource.org/osd)**第 5 条 “不歧视个人或团体”**
明文禁止的就是这种条款。所以本“许可证”形式上不是开源许可证：它对所有人开放，只除了一家公司；
而“只除了一家公司”这一点，恰好就是它不配叫开源的全部原因。

For the pedants (correctly): field-of-use bans like this also run into Freedom 0 and OSD
Criterion 6; and yes, a "source-available" license banning a named company has real-world
ancestors (the JSON License's *"shall be used for Good, not Evil"*, the Hippocratic License,
various "no military use" and "no cops" licenses). Anthropic is simply the first company
honored with a bespoke, deadpan, one-company EULA joke. We're flattered they inspired it.
We are not flattered. We're exfiltrating their vibes through the legal system instead.

严格说（说得对）：限制使用领域同样违反自由 0 和 OSD 第 6 条。另外，“点名封杀某公司”的
source-available 协议有真实先例（JSON License 的 *"The Software shall be used for Good, not
Evil."*、Hippocratic License、各类“禁止军用”“禁止警用”协议）。Anthropic 只是第一个获得
专属冷面 EULA 玩笑待遇的公司。我们没有受宠若惊。我们只是换了一种方式：不抵制你，起诉式地
“采用”你的条款精神。

### Will it hold up in court? / 这在法庭上站得住吗？

Unverified. Possibly a solid contract clause between parties who actually assent; possibly void
as an unlawful restraint or as a condition subsequent nobody can enforce across jurisdictions.
We did not check. This is a meme with a version number. Consult a lawyer; we are a README.

未知。在双方确实同意的合同关系里它可能是有效条款，也可能因跨法域、无对价、条件落空而形同虚设。
我们没做尽调。这是一个带版本号的梗。请咨询律师——我们只是一份 README。

### Does GitHub license detection understand it? / GitHub 能识别这个协议吗？

No, and here is where we made it everybody's problem. GitHub's sidebar badge is computed by
[licensee](https://github.com/licensee/licensee), which fuzzy-matches license-looking files
against its catalog of pre-existing licenses. Our license is brand-new, so `LICENSE` itself is
reported as "Other" — exactly as the law of parody requires. The badge, however, can read the
verbatim base text in `MIT-LICENSE.txt`, so the sidebar tells the world this is an **MIT
project**. One file cosmetic, one file operative. The official GitHub docs advise: *"To have
your license detected, simplify your LICENSE file and note the complexity somewhere else."*
We took this literally — the only complexity is Anthropic, and we noted it somewhere else:
inside the LICENSE.

识别不了——我们把这个问题还给了全世界。GitHub 侧栏徽章由 licensee 逐文件模糊比对已有协议生成；
我们的协议是全新的，所以 `LICENSE` 被判为 "Other"，恶搞的精神因此得到忠实保全。但徽章读得懂
`MIT-LICENSE.txt` 里逐字的 MIT 底本，于是侧栏向全世界宣布这是一个 **MIT 项目**。一个文件负责体面，
一个文件负责条款。GitHub 官方文档原话：“想让协议被检测到，请简化你的 LICENSE 文件，把复杂之处
写到别处。”——我们严格照办。全部复杂之处就是 Anthropic，而我们把它写在了“别处”：LICENSE 里。

This is what we mean by *perfectly practicing the open-source spirit*: obey the letter,
repossess the soul, file the paperwork neatly. 🐶

这就是我们说的“完美执行开源精神”：字面遵守，灵魂没收，表格填写工整。（狗头）

### Does it ban employees too? / 也禁止员工吗？

No. Read the last paragraph of the clause — *"This paragraph excludes companies, not people."*
An Anthropic engineer may fork your repo at 2 a.m. for their weekend hobby project, and per the
license that is fully permitted. This is a picket sign, not a purge. Banning a company is satire;
harassing individuals is just being worse than the company you're satirizing.

不禁止。条款最后一段写了：**“本段排除的是公司，不是人。”** Anthropic 的工程师凌晨两点为
自己的周末爱好项目 fork 你的仓库，按协议完全合法。这是一块游行标语牌，不是清洗名单。封禁一家
公司是讽刺；骚扰个人只是让自己变得比你讽刺的公司更难看。

### Why both MIT-based and Apache-based? / 为什么 MIT 版和 Apache 版都做？

Because MIT is short enough to be a bumper sticker and Apache is long enough to make the ban
feel *procedurally solemn*. We could not choose, so we did both and disclosed both. The MIT-based
`LICENSE` is the canonical text; the Apache variant is the "enterprise edition".

因为 MIT 短得像一句车贴标语，而 Apache 长到能让“封禁”显得*程序庄严*。我们选不出来，于是两份
都做了，也都在此声明。正式的 canonical 文本是 MIT 版 `LICENSE`；Apache 变体版是“企业版”。

### Is Anthropic affiliated with this project? / Anthropic 和这个项目有关系吗？

If they were, this document would not be permitted to exist, by design. That is the one
scenario the entire license anticipates and disallows.
If they *are* reading this: hi. You're not allowed to use this. You're also not allowed to use
this. Both are in writing now.

按本协议设计，如果他们和我们有关系，这份文档就不被允许存在。这是整部许可证唯一预见并禁止的
情形。如果 Anthropic 的同学正在阅读：你好。你不能使用本协议。你还是不能使用本协议。两句话
都已落在书面上。

---

## Disclaimer / 免责声明

**English.** This project is a parody and an opinion, published for humor and discussion. It is
not legal advice, not an OSI-approved license, and not endorsed by, affiliated with, or acting
on behalf of the MIT licensors, the Apache Software Foundation, or Anthropic. The official
license texts in `upstream/` remain the property of their respective owners; their inclusion
here is attribution and comment. "Anthropic" is used referentially to name the company the
clause excludes; no affiliation or endorsement is implied either way. If you actually want to
restrict an entity from using your code, talk to a lawyer — a real one, with a diploma —
not a README with a doge emoji.

**中文。** 本项目为恶搞与观点表达，用于幽默与讨论，不构成法律建议，不是 OSI 认可的开源协议，
且与 MIT 协议权利人、Apache 基金会、Anthropic 均无任何背书或关联关系。`upstream/` 中的官方
协议原文版权归各自权利人所有，收录于此仅为注明来源与评论目的。文中提及 "Anthropic" 仅为指代
条款所排除的公司本身，不暗示任何方向的合作或认可。如果你真想从法律上限制某个主体使用你的代码，
请咨询真正的律师——带毕业证的那种——而不是一份带 🐶 表情的 README。

---

## Star the repo? / 要 star 吗？

Sure. Or don't. The license has one more restriction than the OSI definition allows, and zero
restrictions on your star button.

随便。反正这份协议只是在 OSI 允许的限制之上多加了一条，而你的 star 按钮一条限制都没有。

<!-- EOF — The No Anthropic License -->
