# Matterhorn Protocol 1.1 coverage

> 版本：v1.1.3 | 最后修改：2026-12-10

This document states exactly what TagLint checks, what it only lists for a human, and what it does not touch. It is the public version of the frozen rule registry that the engine is tested against.

## How to read the numbers

The Matterhorn Protocol 1.1, published by the PDF Association, defines **31 checkpoints / 136 failure conditions**:

| Group | Count | Meaning |
|---|---|---|
| Machine-testable | **87** | A program can decide pass or fail from the file |
| Human judgement | **47** | A person has to look at the document |
| No defined test procedure | **2** | Neither a program nor a reviewer can settle it mechanically |

TagLint implements **18 of the 87 machine-testable failure conditions** → **18/87 = 20.7%**.

It also runs **3 advisory checks** that are *not* part of that fraction. They are best-practice signals with no separate failure condition in Matterhorn 1.1, so they are reported as `advisory` and **never counted in the numerator**. The fraction published everywhere stays `18/87`.

The remaining **47 failure conditions** are printed as a **manual review list**: TagLint names them and tells you which checkpoint they belong to, but it does not decide them.

So the three quantities are separate and not additive in the coverage figure:

```
18 machine-testable conditions  (numerator 18 / denominator 87 = 20.7%)
+3 advisory checks              (reported, excluded from the fraction)
+47 human-review items          (listed, not judged)
```

Nothing here is a conformance claim. Final conformance is decided by a third-party validator (veraPDF, PAC) plus human review. See [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md).

## 1. Machine-testable conditions implemented (18)

Every finding carries the failure condition ID, the page number and the PDF object it was found in. The "handling" column says what the product does about it.

| # | Failure condition | Checkpoint | What is detected | Handling |
|---|---|---|---|---|
| 1 | `01-007` | 01 Real content tagged | `MarkInfo /Suspects` is `true` | Deterministic fix (writes `false`) |
| 2 | `06-001` | 06 Metadata | Catalog has no XMP metadata stream | Deterministic fix (writes an XMP packet) |
| 3 | `06-002` | 06 Metadata | XMP has no PDF/UA-1 identifier `pdfuaid:part=1` | Deterministic fix (adds `pdfuaid:part="1"` and the namespace) |
| 4 | `06-003` | 06 Metadata | XMP has no `dc:title` | Deterministic fix (adds `dc:title`, x-default) |
| 5 | `07-001` | 07 Dictionary | `ViewerPreferences` has no `DisplayDocTitle` | Deterministic fix (creates the dictionary, writes `true`) |
| 6 | `07-002` | 07 Dictionary | `DisplayDocTitle` is `false` | Deterministic fix (writes `true`) |
| 7 | `11-006` | 11 Declared natural language | Document `/Lang` is missing or empty | Deterministic fix (writes the language code you specify, e.g. `en-US`, `de-DE`) |
| 8 | `13-004` | 13 Graphics | `Figure` has neither `Alt` nor `ActualText` | Guided workbench (write `/Alt`, or mark the figure decorative) |
| 9 | `14-002` | 14 Headings | Numbered headings are used but the first one is not `H1` | Guided workbench (change the structure element `/S`) |
| 10 | `14-003` | 14 Headings | Numbered heading levels skip (e.g. `H1 → H3`) | Guided workbench (change `/S`) |
| 11 | `14-006` | 14 Headings | One structure parent holds several unnumbered `H` tags | Guided workbench / report |
| 12 | `14-007` | 14 Headings | Document mixes unnumbered `H` with numbered `H1–H6` | Guided workbench (turn the unnumbered `H` into a concrete level) |
| 13 | `15-003` | 15 Tables | Without `Headers`+`ID`, `TH` has no `Scope` | Guided workbench (default `Column`, switchable to `Row` / `Both`) |
| 14 | `26-001` | 26 Security | File is encrypted and does not grant the accessibility permission | Skip, report only — original bytes preserved |
| 15 | `28-008` | 28 Annotations | A page containing annotations has no `/Tabs` | Deterministic fix (page-level `/Tabs /S`) |
| 16 | `28-009` | 28 Annotations | `/Tabs` on such a page is not `/S` | Deterministic fix (normalises to `/S`) |
| 17 | `28-011` | 28 Annotations | A Link annotation is not nested inside a `Link` structure element | Report and manual (re-tagging in the authoring tool) |
| 18 | `28-012` | 28 Annotations | A Link annotation has no `/Contents` alternative description | Guided workbench (write the annotation `/Contents`) |

## 2. Advisory checks (3, excluded from 18/87)

| ID | Related checkpoint | What is detected | Handling |
|---|---|---|---|
| `STRUCT-ROOT` | 01 Real content tagged (advisory) | Document has no `/StructTreeRoot` (document-level structural precheck) | Report only — re-tag in the authoring tool, confirm in the validator |
| `STRUCT-MARKED` | 01 Real content tagged (advisory) | `MarkInfo /Marked` missing or `false` | Deterministic fix (writes `true`) |
| `TABS-ALL` | 28 Annotations (advisory) | Pages without annotations also lack `/Tabs /S` | Deterministic fix (all pages get `/Tabs /S`) |

These three are close relatives of the `01-xxx`, `28-008` and `28-009` conditions, so they are detected alongside the machine conditions. They have no standalone failure condition in Matterhorn 1.1 and therefore do not move the coverage figure. The published figure is always `18/87`.

## 3. Manual review list (47 items, not judged by the engine)

These are the human-judgement failure conditions in the protocol. TagLint prints them as a checklist with the checkpoint they belong to; it does not produce a pass or fail for any of them.

The 47 items follow the protocol's *body text*. The protocol's summary table reads as 48 rows because of line-splitting in the published document; this list is built on the body-text count of 47, which is the count the protocol itself states.

Where a failure condition number has been verified, the checkpoint prefix is given. Where no individual number was verified, the column says `n/a` — no number is invented.

| # | Checkpoint | FC prefix | What a reviewer has to check |
|---|---|---|---|
| 1 | 01 Real content tagged | `01-xxx` | All visible text is inside the structure tree |
| 2 | 01 Real content tagged | `01-xxx` | Running headers, footers, page numbers and watermarks are marked as artifacts |
| 3 | 01 Real content tagged | `01-xxx` | Decorative rules, borders and background graphics are artifacts |
| 4 | 01 Real content tagged | `01-xxx` | Reading order matches visual order |
| 5 | 01 Real content tagged | `01-xxx` | Multi-column layouts are read column by column |
| 6 | 01 Real content tagged | `01-xxx` | A hidden OCR text layer on a scan has been handled deliberately |
| 7 | 02 Role mapping | `n/a` | Non-standard tags are mapped to standard types through RoleMap |
| 8 | 02 Role mapping | `n/a` | RoleMap does not map standard types to non-standard names |
| 9 | 03 Alternative descriptions | `n/a` | Alt text describes the purpose, not the appearance or file name |
| 10 | 03 Alternative descriptions | `n/a` | ActualText preserves ligatures and unusual glyphs |
| 11 | 03 Alternative descriptions | `n/a` | Alt / ActualText language matches the document language |
| 12 | 03 Alternative descriptions | `n/a` | Cross-references still make sense out of context |
| 13 | 04 Character encodings | `n/a` | Every embedded font has a complete ToUnicode map |
| 14 | 04 Character encodings | `n/a` | No glyph maps to U+FFFD or is missing |
| 15 | 06 Metadata | `06-xxx` | `dc:title` matches the actual document |
| 16 | 06 Metadata | `06-xxx` | Declared language matches the content |
| 17 | 06 Metadata | `06-xxx` | XMP and the Info dictionary do not contradict each other |
| 18 | 07 Dictionary | `07-xxx` | Bookmarks / outline match the document sections |
| 19 | 07 Dictionary | `07-xxx` | Page labels match the printed page numbers |
| 20 | 07 Dictionary | `07-xxx` | The initial view does not hide the title bar |
| 21 | 11 Declared natural language | `11-xxx` | `Lang` is a valid BCP 47 tag |
| 22 | 11 Declared natural language | `11-xxx` | Passages in another language carry `Span /Lang` |
| 23 | 11 Declared natural language | `11-xxx` | Runs in a different writing system carry their own language tag |
| 24 | 13 Graphics | `13-xxx` | Meaningful images are Figures, decorative ones are artifacts |
| 25 | 13 Graphics | `13-xxx` | Alt text conveys the content, not "an image" |
| 26 | 13 Graphics | `13-xxx` | Captions are tagged as `Caption` and associated with the figure |
| 27 | 13 Graphics | `13-xxx` | Charts that exist only as images have a text equivalent |
| 28 | 14 Headings | `14-xxx` | Heading levels match the visual hierarchy |
| 29 | 14 Headings | `14-xxx` | Every section has a heading |
| 30 | 14 Headings | `14-xxx` | A heading still means something read on its own |
| 31 | 14 Headings | `14-xxx` | Numbered headings are not just bold body text |
| 32 | 15 Tables | `15-xxx` | Cells match the visual grid (no fake merges) |
| 33 | 15 Tables | `15-xxx` | Header cells are associated with the right rows and columns |
| 34 | 15 Tables | `15-xxx` | Complex tables have a caption or summary |
| 35 | 15 Tables | `15-xxx` | Tables are not used for page layout |
| 36 | 16 Lists | `n/a` | List structure (L/LI/Lbl/LBody) matches the visual bullets |
| 37 | 16 Lists | `n/a` | List labels are read in the right order |
| 38 | 16 Lists | `n/a` | Nested lists keep their hierarchy |
| 39 | Interactive forms | `n/a` | Every field has a tooltip or alternative description |
| 40 | Interactive forms | `n/a` | Field tab order matches visual order |
| 41 | Interactive forms | `n/a` | Required fields and instructions are conveyed as text |
| 42 | 28 Annotations | `28-xxx` | Comment, highlight and note content is accessible |
| 43 | 28 Annotations | `28-xxx` | Link text describes the destination |
| 44 | 28 Annotations | `28-xxx` | Link targets are valid and resolvable |
| 45 | 28 Annotations | `28-xxx` | Annotation tab order follows reading order |
| 46 | 26 Security | `26-xxx` | Encrypted files allow assistive technology access |
| 47 | 26 Security | `n/a` | A digital signature does not block accessibility processing |

## 4. What is not covered at all

- The **2 failure conditions with no defined test procedure**. Neither TagLint nor a reviewer can settle these mechanically, and no claim is made about them.
- **OCR of image-only scans.** Those files are skipped (see [FAQ.md](FAQ.md)).
- **Re-flowing complex tables** such as merged cells or multi-column page layouts.
- **Rewriting encrypted or already-signed files.** They are reported and left byte-identical.

## 5. How this list is kept honest

The rule registry is frozen: the engine's test suite asserts the counts (18 machine, 3 advisory, 47 manual), asserts zero false positives on a conformant tagged-PDF fixture, asserts that skipped files keep an unchanged SHA-256, and asserts that a second scan after repair returns zero findings. If a rule is added or removed, this document is changed first.

Related: [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) · [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md) · [FAQ.md](FAQ.md)
