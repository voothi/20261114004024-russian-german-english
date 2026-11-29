**Language:** **English** | [Русский](README.ru.md)

# Goethe × Oxford 5000 — Russian-Anchored Trilingual Vocabulary (`RU → DE → EN`)

A unified, sense-aligned frequency vocabulary and standalone offline study app combining **German** and **English** core frequency lists through **Russian as the base (anchor) language**.

Each entry represents a single concrete meaning anchored in Russian (`RU → DE → EN`), separating polysemous meanings instead of collapsing unrelated translations into a single row.

---

## Source Repositories

This combined dataset was built using the following two frequency repositories:

* **[Oxford 3000 & Oxford 5000 Expanded (`voothi/20260715190122-oxford-3000-5000`)](https://github.com/voothi/20260715190122-oxford-3000-5000)** — 5,000 English frequency entries (`3,001` core Oxford 3000 + `1,999` Oxford 5000 Expanded).
* **[Goethe German 5000 (`voothi/20260716201616-german-5000`)](https://github.com/voothi/20260716201616-german-5000)** — 5,009 German frequency entries.

All **10,009** original source rows are accounted for in full traceability logs, while **Russian** serves as the semantic pivot (`RU ↔ DE` and `RU ↔ EN` checked for the same specific sense).

---

## Key Dataset Metrics (`ZID: 20261129211400`)

| Metric | Value |
|---|---|
| Active sense-aligned entries (`02_STUDY.tsv`) | **9,129** (continuous `common_rank` `1..9129`) |
| Original source entries tracked | **10,009** (5,009 Goethe + 3,001 Oxford 3000 + 1,999 Oxford 5000 Expanded) |
| Traceability records (`05_SOURCE_TRACE.tsv`) | **9,365** (9,129 active · 230 merged duplicates · 6 archive-only; all 8,349 historical IDs preserved) |
| Canonical `part_of_speech` labels | **22** standardized tags |
| Record statuses (`04_STATUS.tsv`) | `AI_OK`: **9,121** · `WIKTIONARY_VERIFIED`: **8** · `REVIEW`: **0** |
| Orthography & pronunciation standard | Standard German (*Hochdeutsch*, `ß` spelling) & British English (Oxford UK spelling & UK IPA) |

---

## Interactive Offline Viewer (`03_VIEW.html`)

Open `20261129211400_Goethe_Oxford_03_VIEW.html` directly in any modern browser — **no server, build step, or internet connection required**.

* **Bilingual Interface (`EN` / `RU`):** Instant language toggle in the top bar; auto-detects browser language on first open and remembers your choice.
* **Two Study Modes:**
  * **Flashcards:** Fixed non-jumping card geometry designed to fit cleanly on 14" laptop screens at 100% zoom, with locked button coordinates across front/back flips so you can study with minimal mouse movement (or keyboard shortcuts: `Space` to reveal, `←` / `→` to navigate, `1` for Review, `2` for Known).
  * **Study List:** 40 entries per page with instant search across all three languages, status/order filters, matte dark-mode-safe sticky headers, and fixed vertical columns for status marks and audio buttons so you can scroll with the wheel while keeping the cursor stationary.
* **Pronunciation (IPA + Audio):** Approximate Standard German and British English IPA (cleaned of eSpeak language tags and grammar metalanguage, with targeted corrections for major loanwords) plus Web Speech API audio (`de-DE`, `en-GB`) sanitized so case markers and parenthetical notes (`+ Dativ`, `(Plural)`, `+ infinitive`) are not read aloud.
* **Progress Persistence & Backup:** Study marks (*Known* / *Review*) and your active reading cursor are saved automatically in `localStorage`, with one-click JSON **Backup / Restore** for transferring progress across devices or renamed files.
* **Light & Dark Themes:** Automatically follows your system theme (`prefers-color-scheme`) with calm, low-glare typography.

---

## Data Format (`02_STUDY.tsv`)

The canonical learning file is a UTF-8 tab-separated table with **strictly 5 columns** and no internal metadata clutter:

`ru` · `de` · `en` · `part_of_speech` · `common_rank`

### Sample Rows

| `common_rank` | `ru` | `de` | `en` | `part_of_speech` |
|---:|---|---|---|---|
| 1 | определённый артикль | der | the | `article` |
| 7 | быть | sein | be | `verb` |
| 11 | посредством чего-либо (орудие действия) | durch + Akkusativ | by means of | `preposition` |
| 122 | да (утвердительный ответ) | ja | yes | `interjection` |
| 137 | следовало бы (совет, рекомендация) | sollte | should | `modal verb` |

---

## Release Files

| File | Description |
|---|---|
| `README.md` | Project overview in English (this file) |
| `README.ru.md` | Project overview in Russian |
| `20261129211400_Goethe_Oxford_01_INTENT.md` | Normative specification, editorial rules, and full release changelog |
| `20261129211400_Goethe_Oxford_02_STUDY.tsv` | Canonical 5-column trilingual learning dataset (9,129 rows) |
| `20261129211400_Goethe_Oxford_03_VIEW.html` | Standalone offline study app with EN/RU UI, flashcards, list, IPA, and TTS |
| `20261129211400_Goethe_Oxford_04_STATUS.tsv` | Per-entry status table (`source_id`, `status`, `note`) |
| `20261129211400_Goethe_Oxford_05_SOURCE_TRACE.tsv` | Complete source ID provenance and duplicate merge log (9,365 rows) |
| `20261129211400_Goethe_Oxford_06_QA_REPORT.json` | Automated integrity checks, metrics, and explicit limitations |
| `20261129211400_Goethe_Oxford_07_MANIFEST.json` | Ordered file inventory with byte sizes and SHA-256 checksums |

---

## How the Unified List Was Refined

Building on the initial combined dataset, this release incorporates a full multi-stage quality pass:

1. **Semantic, Grammar & Orthography Fixes:** Restored obligatory German reflexive pronouns (`sich bewegen`, `sich beteiligen`, `sich weigern`, etc.), standardized *Hochdeutsch* `ß` orthography, fixed verb valency and pronoun distinctions, and resolved all remaining `REVIEW` items (`REVIEW = 0`).
2. **Traceable Deduplication:** Merged **148** unambiguous semantic duplicates (including phrase wrappers like `etwas sagen` ↔ `sagen`) while strictly preserving genuine polysemy, distinct POS, and full `alias_of` traceability in `05_SOURCE_TRACE.tsv`.
3. **Frequency Integration & Register Alignment:** Integrated all 961 appended Stage-C entries into their true Goethe/Oxford frequency ranks (with homonym guards such as `die Dose | can [noun]`) and demoted 26 formal/niche entries from the top 1,000 so core everyday vocabulary is always learned first.
4. **POS, Format & UK Spelling Normalization:** Consolidated 112 ad-hoc POS labels into 22 canonical tags, removed all Cyrillic annotations from the `de` column, replaced truncated inflectional stems (`sein-`, `ander-`, `nächst-`) with clean forms, and unified Oxford British spelling (`behaviour`, `practise`, `cosy`).
5. **Viewer, Audio & IPA Cleanup:** Added `cleanSpeakText()` TTS sanitization, stripped all raw eSpeak `(en)/(de)` tags, synced stale IPA strings, removed grammar metalanguage from IPA, corrected 61 mangled loanword transcriptions, and redesigned the UI for 14" screens, dark mode, and EN/RU localization.

---

## Quality Scope & Honest Limitations

* **`AI_OK` vs `WIKTIONARY_VERIFIED`:** The status `AI_OK` (**9,121** entries) indicates editorial AI review of the narrow `RU → DE → EN` mapping without detected conflict. Only **8** entries carry full documented three-language Wiktionary verification (`WIKTIONARY_VERIFIED`). A complete manual triple-Wiktionary audit of all 10,009 original source senses is **not** claimed.
* **Approximate IPA & Device TTS:** IPA transcriptions originate from offline eSpeak G2P (`de` and `en-gb`) with targeted post-processing for tags, metalanguage, and common loanwords; they are not word-by-word dictionary-verified. Spoken playback uses your browser/OS Web Speech API voices.
* **Source Snapshots:** Original upstream HTML snapshots are linked via the source repositories above and recorded with SHA-256 hashes in `07_MANIFEST.json`.

---

## Quick Start

1. **Study offline in browser:** Double-click `20261129211400_Goethe_Oxford_03_VIEW.html` and switch between **EN / RU** or **Cards / List** in the top bar.
2. **Use the raw TSV (Anki, spreadsheets, Python):**
   ```python
   import pandas as pd
   df = pd.read_csv("20261129211400_Goethe_Oxford_02_STUDY.tsv", sep="\t")
   print(df.head())
   ```
