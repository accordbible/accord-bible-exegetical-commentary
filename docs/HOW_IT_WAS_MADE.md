# How `ABEC` Was Made

`ABEC` (**Accord Bible Exegetical Commentary**) was freshly authored from scratch across all **66 canonical books (1,189 chapters / 31,085 verses)** in both English (`ABEC`) and Traditional Chinese (`ABEC-TC`), then faithfully localized into Simplified Chinese (`ABEC-SC`).

For readers seeking a structured, multi-dataset reference companion (side-by-side `ABT`/`ABT-L`/`ABT-P`/`ABT-LXX` texts, 22-lane study notes, full morphology tables, 4K atlas & infographic links), `ABEC` pairs directly with **[Accord Bible Study Commentary (`ABSC`)](https://github.com/accordbible/accord-bible-study-commentary)**.

## 1. Input Sources & Transparency Note

The authoring pipeline took **only three local AccordBible/BibleMate databases** as direct input:
1. **`ABT` English Bible** (`VersesPlain` table) — verbatim English verse text.
2. **`ABT-TC` Traditional Chinese Bible** (`VersesPlain` table) — verbatim Traditional Chinese verse text.
3. **`morphology.sqlite`** — reconstructed original Hebrew/Aramaic (OT) or Greek (NT) verse line plus up to 8 key noun, verb, adjective, and proper-noun morphological tokens per verse (`Word`, `Lexeme`, `Transliteration`, `Morphology`, `Gloss`, `InterlinearABT`).

**No third-party commentaries, copyrighted reference books, or web pages were scraped, copied, or fed into the pipeline.** The exegetical prose, historical/cultural illumination, canonical cross-references, and theological synthesis were generated directly by AI models drawing on general biblical scholarship knowledge (with major academic series such as NICOT/NICNT/BECNT cited in the editorial brief strictly as a stylistic benchmark for rigor, never as source texts).

> **Scholarly caveat:** Because historical dates, textual-variant citations, and interpretive attributions were generated from general knowledge without live retrieval against external third-party publications, readers citing specific technical details in formal academic papers should cross-check primary sources.

## 2. Wave-Based Authoring Pipeline

1. **Chunked Chapter Authoring** — Chapters were authored in canonical waves (`Books 1–5`, `6–11`, `12–17`, `18–19`, `20–23`, `24–39`, `40–44`, `45–66`), split into `28`-verse chunks with per-chunk disk caching so every single chapter completed atomically with zero partial chapters.
2. **Strict Per-Verse Validation** — Every chunk passed automated JSON schema validation confirming:
   - Exact 1:1 verse coverage (zero omissions, zero merged verses, zero extras)
   - Minimum length gates per verse before acceptance (actual corpus minimum far exceeds the gate: `2,193` chars EN / `824` chars TC)
   - Required 3-section Markdown structure (`Exegetical Exposition & Flow`, `Lexical, Grammatical & Textual Analysis`, `Historical Context, Biblical Theology & Application`)
   - Interactive AccordBible `<ref onclick="bcv(b,c,v)">...</ref>` cross-references
3. **Editorial Consistency (`ABEC-TC`)** — Every Traditional Chinese entry followed `ABT-TC` conventions: divine names `上主` / `神`, pronoun `他`, middle dot `‧`, era markers `公元前` / `公元`, pure Traditional Chinese.
4. **Simplified Chinese Localization (`ABEC-SC`)** — Converted all `1,189` `ABEC-TC` chapter files deterministically via **OpenCC (`t2s.json`)**, updating every `ABT-TC` header and prose reference (`31,085` headers + `3,193` prose mentions) to `ABT-SC` (`0` leftovers).
5. **Packaging & Integrity Verification** — Built native AccordBible `.commentary` SQLite modules (`Details` + `Commentary` indexed on `(Book, Chapter, Verse)`), zipped cleanly for GitHub distribution, generated 66 per-book Markdown files per language (`198` total), and verified SHA-256 checksums across all files.

## 3. Full Corpus Audit Summary

| Check | `ABEC` (EN) | `ABEC-TC` (TC) | `ABEC-SC` (SC) |
|---|---:|---:|---:|
| Books / Chapters | `66` / `1,189` | `66` / `1,189` | `66` / `1,189` |
| Verses Covered | **`31,085 / 31,085`** | **`31,085 / 31,085`** | **`31,085 / 31,085`** |
| Missing / Extra / Short (`<200`) | `0` / `0` / `0` | `0` / `0` / `0` | `0` / `0` / `0` |
| Min / Avg / Max Length (chars/v) | `2,193` / **`4,357`** / `8,791` | `824` / **`1,572`** / `3,806` | `823` / **`1,571`** / `3,805` |
| Leftover `ABT-TC` tags in `SC` | — | — | `0` |
| Zipped module size | `49.0 MB` | `43.1 MB` | `42.9 MB` |

## 4. Production Credits

Directed and curated by **[Eliran Wong](https://github.com/eliranwong)** (黃以樂牧師), assisted by multiple AI models across biblical exegesis, original-language analysis, bilingual authoring, verification, and packaging.
