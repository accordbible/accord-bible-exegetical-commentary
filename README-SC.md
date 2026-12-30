# 同心圣经释经注释（`ABEC-SC`）

> **依据《同心圣经译本（中文简体版）》（`ABT-SC`）与希伯来／亚兰／希腊原文形态资料全新逐节撰写的连贯学者级圣经释经注释，涵盖全本 66 卷正典（1,189 章／31,085 节）—— 提供英文（`ABEC`）、繁体中文（`ABEC-TC`）与简体中文（`ABEC-SC`）三语版本。**

不同于零碎条列式的摘要笔记，`ABEC` 为圣经的**每一节经文**都独立撰写了完整、连贯且具深度的释经散文，将上下文脉络、原文字词文法、历史背景、圣经神学与牧养洞见融为一体，专为认真研经的信徒、牧者、传道与神学生打造。

> 🌐 **语言版本：** [English (`README.md`)](README.md) · [繁體中文 (`README-TC.md`)](README-TC.md) · **简体中文**
>
> 🤝 **互补注释：** 建议与 **[《同心圣经研读注释》（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)** 搭配使用——后者以结构化多数据集视图整合并列译本对照、22 类研经注释、完整原文形态表与 4K 地图／资讯图表链接。

---

## `ABEC` 与 `ABSC` 如何互补搭配？

两套注释皆完整涵盖 **66 卷正典（1,189 章／31,085 节）**及英／繁／简三语，各自发挥截然不同却相辅相成的价值：

| | **同心圣经释经注释（`ABEC`）** *（本存储库）* | **[同心圣经研读注释（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)** |
|---|---|---|
| **风格定位** | 全新撰写、连贯流畅的**学者级释经散文** | 结构化、多面向**研经参考数据库** |
| **核心优势** | 阅读流畅、论证连贯、整合神学与牧养洞见 | 广度丰富、并列对照、原文字词验证、跨数据集联动 |
| **适合情境** | 讲道与教学预备、整章连贯研读、灵修默想 | 深入查考、字词研究、译法验证、跨卷交叉查询 |

---

## 版本与下载

| 版本代号 | 完整名称 | AccordBible 模块（`.zip`） | 浏览 Markdown | 涵盖节数 | 最短／平均／最长字数 |
|---|---|---|---|---:|---:|
| **`ABEC`** | Accord Bible Exegetical Commentary | [`modules/ABEC.commentary.zip`](modules/ABEC.commentary.zip)（`49.0 MB` → 解压 `~152 MB`） | [`en/README.md`](en/README.md)（66 卷） | **31,085**（`100%`） | `2,193` / **`4,357`** / `8,791` 字符 |
| **`ABEC-TC`** | 同心聖經釋經註釋（繁體中文） | [`modules/ABEC-TC.commentary.zip`](modules/ABEC-TC.commentary.zip)（`43.1 MB` → 解压 `~128 MB`） | [`tc/README.md`](tc/README.md)（66 卷） | **31,085**（`100%`） | `824` / **`1,572`** / `3,806` 字 |
| **`ABEC-SC`** | 同心圣经释经注释（简体中文） | [`modules/ABEC-SC.commentary.zip`](modules/ABEC-SC.commentary.zip)（`42.9 MB` → 解压 `~128 MB`） | [`sc/README.md`](sc/README.md)（66 卷） | **31,085**（`100%`） | `823` / **`1,571`** / `3,805` 字 |

> **总计：** **93,255 条逐节释经注释**（`31,085 × 3` 语）—— **全本圣经无任何敷衍简略之节**（英文最短 `2,193` 字符、中文最短 `823` 字），经完整验证：`0` 缺漏、`0` 多余、`0` 过短（`<200` 字），并附 [`SHA256SUMS.txt`](SHA256SUMS.txt) 校验码。

---

## 六大核心特色

1. **零跳过、零合并、零简略**：从创世记 1:1 到启示录 22:21，包含家谱、数点名单与律法条文，全部 **31,085 节**皆有独立且完整的释经条目。
2. **每节直连原文分析**：撰写时直接依据希伯来／亚兰／希腊原文与关键词形态资料（词干、音译、动词词干与文法功用），清楚说明经文原意与翻译细微处。
3. **连贯流畅的学者级散文**：以三段清晰结构（经文释义与脉络推进、原文字词文法与文本考证、历史背景与圣经神学及牧养洞见）呈现，兼具学术深度与可读性。
4. **诚实透明的制作方法**：仅以 `ABT`／`ABT-TC` 译文与原文形态数据库作为输入，**绝无抓取或抄袭任何第三方注释书**。详见 [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md)。
5. **严格遵循三语体例**：简体中文版由 `ABEC-TC` 透过 OpenCC（`t2s.json`）忠实转换，保留 `上主`／`神`、`他`、间隔号 `‧`、`公元前`／`公元` 体例，并同步更新全部 `ABT-SC` 标签。
6. **互动式跨卷互文链接**：`.commentary` 模块内所有经文引用均采用 AccordBible 可点击之 `<ref onclick="bcv(b,c,v)">...</ref>` 格式，一键跳转。

---

## 文档与生态系

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — 分波次撰写流程、编审标准、OpenCC 转换与完整品质稽核（英文）
- **互补注释：** [accord-bible-study-commentary（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)
- **同心圣经译本：** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **七十士译本：** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **开放资料生态系：** [AccordBible](https://github.com/orgs/accordbible/repositories)

---

## 致谢与授权

由 **[黄以乐牧师（Eliran Wong）](https://github.com/eliranwong)** 策划主持，并由多个 AI 模型协助释经撰写、原文分析、双语编辑、验证与封装。

> 本注释怀着谦卑服事的心免费公开，并非为了取代经典纸本注释或各家优秀译本，而是盼望为认真研读圣经的信徒与教导者提供连贯、扎实且连结原文的释经资源。

版权所有 © 2027 **[黄以乐牧师（Eliran Wong）](https://github.com/eliranwong)**。数字流通依据 **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0）** 授权免费分享（请标示出处 **[Eliran Wong](https://github.com/eliranwong)** 与 `https://accordbible.org`）。**纸本出版**或商业用途请洽 <support@accordbible.org>。详见 [`LICENSE.md`](LICENSE.md)。
