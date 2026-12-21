# 禁止 Anthropic 许可证（The No Anthropic License）

**1.0 版 · 2026 年 12 月**

一份简短的宽松型软件许可证：MIT 协议原文一字未改，仅增加一条附加条件——
**不向 Anthropic 及其关联公司授予任何许可**。

本仓库以“协议提案”的形式发布，所附文本为草案，不构成法律建议。

**语言 / Languages:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*英文 README 为规范文本，其他语言版本仅为阅读便利，不具约束力。
实际生效的许可文本为英文 `LICENSE`。*

---

## 概要

| | |
|---|---|
| **正式文本** | [`LICENSE`](LICENSE)——MIT 原文 + 一条新增条件 |
| **第二种文本** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt)——以 Apache-2.0 为基础、将同一条件写成第 10 条的变体 |
| **底本原文** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt)、[`upstream/MIT.txt`](upstream/MIT.txt)、[`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **性质** | 附带“点名主体”使用排除条件的宽松型许可证 |
| **开源认定** | 不符合 OSI 开源定义（见[法律状态](#法律状态)） |
| **建议标识符** | `LicenseRef-NoAnthropic`（按 SPDX 对自定义协议的惯例） |

## 背景

软件作者是否有权对“谁可以使用其软件”附加条件，在法律与社区层面都有争议，
但这一实践从未中断：JSON 协议中的 "The Software shall be used for Good,
not Evil" 条款、希波克拉底许可证（Hippocratic License）、各类“禁止军用”
“禁止警务用途”许可证，以及近年多个大型开源项目转向使用领域限制或
“竞争对手客户”限制的许可调整。

本提案将这一实践推到最直接的形态：用普通许可证语言写明一条条件，此外
别无其他——Anthropic（那家人工智能公司）及其关联主体不被授予任何权利；
其余所有人获得 MIT 协议的全部标准授权。

两个设计选择需要明确说明：

1. **排除对象是公司，不是个人。** 文本明确允许受雇于被排除公司的自然人
   在非职务范围、非代表且非受命于该公司的情况下，为自己的项目使用被许可
   软件。本条款不追求对个人的连带责任，排除机制作用于法人主体。
2. **授权不可转手洗白。** 接收人不得依据本许可证向被排除主体再许可、
   转让或提供软件，且该条件随每一份副本及每一个衍生作品流转。

## 新增条件全文

`LICENSE` 中除本段以外全部为 MIT 原文。唯一新增条件如下
（以下为中文参考译文，正式文本以英文为准）：

> **排除对象。** 尽管上文授予了许可，Anthropic 及任何“排除对象”不通过
> 明示或默示方式获得本软件的任何权利或许可。
>
> “**Anthropic**”指 Anthropic, PBC、任何以 “Anthropic” 名义运营的主体，
> 以及其全部或实质全部业务、资产或商誉的继承者。
>
> “**排除对象**”指 (a) Anthropic，以及 (b) 任何控制 Anthropic、受
> Anthropic 控制、或与 Anthropic 受同一主体控制的法律实体。
>
> 排除对象不得出于任何目的使用、复制、修改、合并、发布、分发、再许可、
> 出售本软件或其任何部分，亦不得行使上文授予的任何其他权利。排除对象
> 对前述权利的任何所谓行使均属无效。任何人不得依据本许可证向排除对象
> 再许可、转让或以其他方式提供本软件。本条件随本软件的每一份副本和
> 每一个衍生作品流转。
>
> 本段排除的是公司，不是人。自然人即使受雇或受聘于排除对象，仍可为其
> 自身项目使用本软件，条件是该使用处于其为排除对象工作的职责范围之外，
> 且非代表排除对象、非受其指示。

Apache-2.0 变体文本将同一条件写入**第 10 条**，并复用 Apache 自身
第 1 条对 “Legal Entity” 与 “control” 的定义。

## 仓库结构

```
no-anthropic-license/
├── LICENSE                     禁止 Anthropic 许可证 v1.0（MIT 基础）——实际生效文本（英文）
├── MIT-LICENSE.txt             MIT 协议原文（底本）
├── APACHE-2.0-VARIANT.txt      禁止 Anthropic 许可证（Apache-2.0 基础变体）
├── README.md                   英文介绍（规范文本）
├── README.zh-CN.md             本文件
├── README.ja-JP.md             日本語
├── README.ko-KR.md             한국어
├── README.es-ES.md             Español
├── README.de-DE.md             Deutsch
├── README.fr-FR.md             Français
├── README.ru-RU.md             Русский
└── upstream/
    ├── MIT.txt                 未改动的 MIT 官方原文，供比对
    └── APACHE-2.0.txt          未改动的 Apache-2.0 官方原文，供比对
```

关于命名与识别的两点说明：

- Apache 基础文本按 Apache 基金会对修改版协议的要求另行命名发布，
  故不称 “Apache License”。
- GitHub 的协议徽章只识别既有协议文本，因此新的 `LICENSE` 文本被判为
  “Other”，徽章所显示的 MIT 来自仓库内附的逐字底本 `MIT-LICENSE.txt`。
  无论徽章显示为何，实际授权文本以 `LICENSE` 为准。

## 在你的项目中使用

1. 将 [`LICENSE`](LICENSE)（或 Apache 变体）复制到你的仓库；
2. 替换 `<year>` 与 `<copyright holders>`；
3. 在你的 README 中加一句声明，例如：

   > 本项目采用
   > [禁止 Anthropic 许可证 v1.0](https://github.com/QPerKz888/no-anthropic-license)
   > （改编自 MIT 协议）授权。禁止 Anthropic 及其关联公司使用。

机器可读标识可按 SPDX 惯例写为 `LicenseRef-NoAnthropic`。

## 来源声明

- `LICENSE` 改编自 **MIT 协议**（https://opensource.org/license/mit/）。
- `APACHE-2.0-VARIANT.txt` 改编自 **Apache License, Version 2.0**
  （https://www.apache.org/licenses/LICENSE-2.0）。
- 两份官方原文均完整地放在 `upstream/`，任何差异都可以直接比对得出。

## 法律状态

直陈如下，不提供建议：

- 按开源定义第 5 条（不歧视个人或团体）及第 6 条，本许可证**不是**
  开源许可证；其准确定位是“附带点名主体排除条件的宽松型
  source-available（源码可得）许可证”。
- 此类附加条件在与 copyleft 许可证的作品合并再分发时通常不兼容；
  下游 GPL 项目无法纳入按本许可证分发的软件。
- 点名排除条款在各法域的可执行性不一，亦未经司法检验。如需实际依赖
  该条款，请咨询有执业资格的律师。
- 本仓库仅呈现该条件的起草文本；与 Anthropic、Apache 基金会、MIT 协议
  权利人及 OSI 均无任何关联或背书关系，文中公司名称均为指代性使用。
