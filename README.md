# Accord Bible Exegetical Commentary (`ABEC`)

> **A freshly authored, continuous, scholarly verse-by-verse Bible commentary covering all 66 canonical books (1,189 chapters / 31,085 verses) — in English (`ABEC`), Traditional Chinese (`ABEC-TC`), and Simplified Chinese (`ABEC-SC`).**

Grounded directly in the **[Accord Bible Translation (`ABT`)](https://github.com/accordbible/ABT)** and original Hebrew, Aramaic, and Greek word-level morphology, `ABEC` offers **every single verse** of Scripture its own full, flowing, freshly written exegetical exposition — crafted for serious readers, pastors, teachers, and students who want cohesive literary, grammatical, historical, and theological insight without wading through fragmented shorthand notes.

> 🌐 **Languages:** **English** · [繁體中文 (`README-TC.md`)](README-TC.md) · [简体中文 (`README-SC.md`)](README-SC.md)
>
> 🤝 **Companion Commentary:** Read alongside **[Accord Bible Study Commentary (`ABSC`)](https://github.com/accordbible/accord-bible-study-commentary)** — our structured, dataset-rich reference companion featuring comparative translations, 22-lane study notes, full morphology tables, and 4K atlas/infographic links.

---

## Why Use `ABEC` & `ABSC` Together?

Both commentaries cover all **66 canonical books (1,189 chapters / 31,085 verses)** in **English, Traditional Chinese, and Simplified Chinese** — and they are designed to **complement each other**, not duplicate each other:

| | **Accord Bible Exegetical Commentary (`ABEC`)** *(this repo)* | **[Accord Bible Study Commentary (`ABSC`)](https://github.com/accordbible/accord-bible-study-commentary)** |
|---|---|---|
| **Style** | Continuous, freshly authored **scholarly prose** | Structured, multi-panel **reference hub** |
| **Core Strength** | Cohesive reading flow, exegetical argument, integrated theology & application | Breadth, side-by-side data, word-level verification, cross-dataset links |
| **Inside Every Verse** | Header + verbatim `ABT` + original text · (1) Exegetical Exposition & Flow · (2) Lexical, Grammatical & Textual Analysis · (3) Historical Context, Biblical Theology & Application | `ABT`/`ABT-L`/`ABT-P`/`ABT-LXX` comparison · 22-lane study notes · original-language morphology table · direct speech & taxonomies · named people · atlas & infographic links · NT-in-OT · reception history |
| **Best For** | Sermon/teaching preparation, devotional study, reading a chapter end-to-end | Deep lookup, word studies, translation verification, cross-referencing |

---

## Editions & Downloads

| Edition | Full Name | AccordBible Module (`.zip`) | Browse Markdown | Verses | Min / Avg / Max Length |
|---|---|---|---|---:|---:|
| **`ABEC`** | Accord Bible Exegetical Commentary | [`modules/ABEC.commentary.zip`](modules/ABEC.commentary.zip) (`49.0 MB` → `~152 MB` SQLite) | [`en/README.md`](en/README.md) (`66` books) | **31,085** (`100%`) | `2,193` / **`4,357`** / `8,791` chars |
| **`ABEC-TC`** | Accord Bible Exegetical Commentary (Traditional Chinese) 同心聖經釋經註釋 | [`modules/ABEC-TC.commentary.zip`](modules/ABEC-TC.commentary.zip) (`43.1 MB` → `~128 MB` SQLite) | [`tc/README.md`](tc/README.md) (`66` books) | **31,085** (`100%`) | `824` / **`1,572`** / `3,806` chars |
| **`ABEC-SC`** | Accord Bible Exegetical Commentary (Simplified Chinese) 同心圣经释经注释 | [`modules/ABEC-SC.commentary.zip`](modules/ABEC-SC.commentary.zip) (`42.9 MB` → `~128 MB` SQLite) | [`sc/README.md`](sc/README.md) (`66` books) | **31,085** (`100%`) | `823` / **`1,571`** / `3,805` chars |

> **Total corpus:** **93,255 verse entries** (`31,085 × 3` languages) — **not a single thin verse across the entire Bible** (minimum `2,193` chars in English and `823` chars in Chinese!), verified with `0` missing verses, `0` extra verses, `0` short entries (`<200` chars), and verified SHA-256 checksums in [`SHA256SUMS.txt`](SHA256SUMS.txt).

### How to Use
- **Read directly on GitHub:** Open [`en/`](en/README.md), [`tc/`](tc/README.md), or [`sc/`](sc/README.md) and browse any of the 66 canonical books in clean Markdown.
- **Load into AccordBible:** Download and unzip `modules/ABEC*.commentary.zip` to extract the native SQLite `.commentary` file (`Details` + `Commentary(Book, Chapter, Verse, Content)` indexed on `(Book, Chapter, Verse)` with clickable `<ref onclick="bcv(b,c,v)">...</ref>` cross-references).

---

## The Edge of `ABEC` — What Sets It Apart

1. **Zero Skipped, Zero Merged, Zero Thin Verses** — Unlike many commentaries that skip "minor" verses or summarize entire paragraphs in two sentences, every single one of the **31,085 canonical verses** — from Genesis 1:1 to Revelation 22:21, including genealogies, census lists, and legal codes — receives its own full, dedicated exegetical entry.
2. **Original-Language Grounding in Every Verse** — Each verse is authored directly against the reconstructed Hebrew, Aramaic, or Greek text and key morphological data (lemmas, transliterations, verbal stems, cases, syntactic force) so readers always see *why* the text means what it says.
3. **Cohesive, Readable Scholarly Prose** — Written in flowing, well-structured exposition rather than cryptic abbreviations — connecting discourse flow, grammatical nuance, historical background, canonical intertextuality, and pastoral reflection in one smooth reading experience.
4. **Honest & Transparent Methodology** — Authored strictly from `ABT`/`ABT-TC` and AccordBible's original-language morphology database with **no third-party commentaries scraped or copied**. See [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) for the exact workflow and scholarly caveat.
5. **Consistent Trilingual Editions** — English (`ABEC`), Traditional Chinese (`ABEC-TC`, strictly honoring `上主` / `神`, `他`, `‧`, `公元前` / `公元` conventions), and OpenCC-converted Simplified Chinese (`ABEC-SC`).
6. **Clickable Cross-References** — Every biblical citation inside the `.commentary` modules uses AccordBible's interactive `<ref onclick="bcv(b,c,v)">...</ref>` syntax for instant navigation.

---

## Structure of Every Verse Entry

Every verse entry follows a consistent, deeply readable three-part exegetical structure:

1. **Header & Scriptural Anchor** — Clickable `<ref>` anchor, verbatim `ABT` / `ABT-TC` / `ABT-SC` text, and the original Hebrew/Aramaic or Greek verse line.
2. **1. Exegetical Exposition & Flow** — Continuous scholarly prose tracing the verse's argument, tone, rhetorical role, and movement from preceding and following verses.
3. **2. Lexical, Grammatical & Textual Analysis** — Key Hebrew/Aramaic/Greek terms, transliterations, morphological and syntactic force, `ABT` translation nuances, and significant MT ↔ LXX or NT textual variants.
4. **3. Historical Context, Biblical Theology & Application** — Ancient Near Eastern, Second Temple, and Greco-Roman context, canonical intertextuality with clickable cross-references, theological trajectories, and concise pastoral insight.

---

## Documentation

- [`docs/HOW_IT_WAS_MADE.md`](docs/HOW_IT_WAS_MADE.md) — Wave-based authoring pipeline, editorial standards, OpenCC TC→SC localization, full audit, and transparency note.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) — SHA-256 checksums for all 3 zipped `.commentary` modules and all 201 Markdown files.

---

## AccordBible Open-Data Ecosystem

`ABEC` is built for the **[AccordBible](https://github.com/orgs/accordbible/repositories)** open-data ecosystem:

- **Companion Commentary:** [accord-bible-study-commentary (`ABSC`)](https://github.com/accordbible/accord-bible-study-commentary)
- **Primary Translations:** [ABT](https://github.com/accordbible/ABT) · [ABT-TC](https://github.com/accordbible/ABT-TC) · [ABT-SC](https://github.com/accordbible/ABT-SC)
- **Septuagint Translations:** [ABT-LXX](https://github.com/accordbible/ABT-LXX) · [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) · [ABT-LXX-SC](https://github.com/accordbible/ABT-LXX-SC)
- **Reference Bases:** [accord-hebrew-bible](https://github.com/accordbible/accord-hebrew-bible) · [accord-greek-new-testament](https://github.com/accordbible/accord-greek-new-testament) · [accord-hebrew-greek-lexicon](https://github.com/accordbible/accord-hebrew-greek-lexicon) · [bible-names](https://github.com/accordbible/bible-names) · [bible-chronology](https://github.com/accordbible/bible-chronology) · [mapping-hebrew-bible-greek-septuagint](https://github.com/accordbible/mapping-hebrew-bible-greek-septuagint)

---

## Credits & License

Curated and directed by **[Eliran Wong](https://github.com/eliranwong)**, assisted by multiple AI models across biblical exegesis, original-language analysis, bilingual authoring, verification, and packaging.

> This commentary is offered humbly to serve serious Bible readers and teachers everywhere — not to replace classic print commentaries or other trusted translations, but to make thoughtful, original-language-grounded verse-by-verse exposition freely accessible to all.

Digital distribution is freely permitted under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** with proper attribution to **[Eliran Wong](https://github.com/eliranwong)** and AccordBible (`https://accordbible.org`). © 2027 **[Eliran Wong](https://github.com/eliranwong)**. For **printed publishing** or commercial permissions, please contact <support@accordbible.org>. See [`LICENSE.md`](LICENSE.md) for full details.
