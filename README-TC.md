# 同心聖經釋經註釋（`ABEC-TC`）

> **依據《同心聖經譯本》（`ABT-TC`）與希伯來／亞蘭／希臘原文形態資料全新逐節撰寫的連貫學者級聖經釋經註釋，涵蓋全本 66 卷正典（1,189 章／31,085 節）—— 提供英文（`ABEC`）、繁體中文（`ABEC-TC`）與簡體中文（`ABEC-SC`）三語版本。**

不同於零碎條列式的摘要筆記，`ABEC` 為聖經的**每一節經文**都獨立撰寫了完整、連貫且具深度的釋經散文，將上下文脈絡、原文字詞文法、歷史背景、聖經神學與牧養洞見融為一體，專為認真研經的信徒、牧者、傳道與神學生打造。

> 🌐 **語言版本：** [English (`README.md`)](README.md) · **繁體中文** · [简体中文 (`README-SC.md`)](README-SC.md)
>
> 🤝 **互補註釋：** 建議與 **[《同心聖經研讀註釋》（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)** 搭配使用——後者以結構化多資料集視圖整合並列譯本對照、22 類研經註釋、完整原文形態表與 4K 地圖／資訊圖表連結。

---

## `ABEC` 與 `ABSC` 如何互補搭配？

兩套註釋皆完整涵蓋 **66 卷正典（1,189 章／31,085 節）**及英／繁／簡三語，各自發揮截然不同卻相輔相成的價值：

| | **同心聖經釋經註釋（`ABEC`）** *（本儲存庫）* | **[同心聖經研讀註釋（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)** |
|---|---|---|
| **風格定位** | 全新撰寫、連貫流暢的**學者級釋經散文** | 結構化、多面向**研經參考資料庫** |
| **核心優勢** | 閱讀流暢、論證連貫、整合神學與牧養洞見 | 廣度豐富、並列對照、原文字詞驗證、跨資料集連動 |
| **適合情境** | 講道與教學預備、整章連貫研讀、靈修默想 | 深入查考、字詞研究、譯法驗證、跨卷交叉查詢 |

---

## 版本與下載

| 版本代號 | 完整名稱 | AccordBible 模組（`.zip`） | 瀏覽 Markdown | 涵蓋節數 | 最短／平均／最長字數 |
|---|---|---|---|---:|---:|
| **`ABEC`** | Accord Bible Exegetical Commentary | [`modules/ABEC.commentary.zip`](modules/ABEC.commentary.zip)（`49.0 MB` → 解壓 `~152 MB`） | [`en/README.md`](en/README.md)（66 卷） | **31,085**（`100%`） | `2,193` / **`4,357`** / `8,791` 字元 |
| **`ABEC-TC`** | 同心聖經釋經註釋（繁體中文） | [`modules/ABEC-TC.commentary.zip`](modules/ABEC-TC.commentary.zip)（`43.1 MB` → 解壓 `~128 MB`） | [`tc/README.md`](tc/README.md)（66 卷） | **31,085**（`100%`） | `824` / **`1,572`** / `3,806` 字 |
| **`ABEC-SC`** | 同心圣经释经注释（简体中文） | [`modules/ABEC-SC.commentary.zip`](modules/ABEC-SC.commentary.zip)（`42.9 MB` → 解壓 `~128 MB`） | [`sc/README.md`](sc/README.md)（66 卷） | **31,085**（`100%`） | `823` / **`1,571`** / `3,805` 字 |

> **總計：** **93,255 條逐節釋經註釋**（`31,085 × 3` 語）—— **全本聖經無任何敷衍簡略之節**（英文最短 `2,193` 字元、中文最短 `823` 字），經完整驗證：`0` 缺漏、`0` 多餘、`0` 過短（`<200` 字），並附 [`SHA256SUMS.txt`](SHA256SUMS.txt) 校驗碼。

---

## 六大核心特色

1. **零跳過、零合併、零簡略**：從創世記 1:1 到啟示錄 22:21，包含家譜、數點名單與律法條文，全部 **31,085 節**皆有獨立且完整的釋經條目。
2. **每節直連原文分析**：撰寫時直接依據希伯來／亞蘭／希臘原文與關鍵詞形態資料（詞幹、音譯、動詞詞幹與文法功用），清楚說明經文原意與翻譯細微處。
3. **連貫流暢的學者級散文**：以三段清晰結構（經文釋義與脈絡推進、原文字詞文法與文本考證、歷史背景與聖經神學及牧養洞見）呈現，兼具學術深度與可讀性。
4. **誠實透明的製作方法**：僅以 `ABT`／`ABT-TC` 譯文與原文形態資料庫作為輸入，**絕無抓取或抄襲任何第三方註釋書**。詳見 [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md)。
5. **嚴格遵循三語體例**：繁體中文版嚴格遵守 `ABT-TC` 規範（`上主`／`神`、`他`、間隔號 `‧`、`公元前`／`公元`），簡體中文版透過 OpenCC（`t2s.json`）忠實轉換並同步更新版本標籤。
6. **互動式跨卷互文連結**：`.commentary` 模組內所有經文引用均採用 AccordBible 可點擊之 `<ref onclick="bcv(b,c,v)">...</ref>` 格式，一鍵跳轉。

---

## 文件與生態系

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — 分波次撰寫流程、編審標準、OpenCC 轉換與完整品質稽核（英文）
- **互補註釋：** [accord-bible-study-commentary（`ABSC`）](https://github.com/accordbible/accord-bible-study-commentary)
- **同心聖經譯本：** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **七十士譯本：** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **開放資料生態系：** [AccordBible](https://github.com/orgs/accordbible/repositories)

---

## 致謝與授權

由 **[黃以樂牧師（Eliran Wong）](https://github.com/eliranwong)** 策劃主持，並由多個 AI 模型協助釋經撰寫、原文分析、雙語編輯、驗證與封裝。

> 本註釋懷著謙卑服事的心免費公開，並非為了取代經典紙本註釋或各家優秀譯本，而是盼望為認真研讀聖經的信徒與教導者提供連貫、紮實且連結原文的釋經資源。

版權所有 © 2027 **[黃以樂牧師（Eliran Wong）](https://github.com/eliranwong)**。數位流通依據 **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International（CC BY-NC-SA 4.0）** 授權免費分享（請標示出處 **[Eliran Wong](https://github.com/eliranwong)** 與 `https://accordbible.org`）。**紙本出版**或商業用途請洽 <support@accordbible.org>。詳見 [`LICENSE.md`](LICENSE.md)。
