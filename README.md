> 版本：v1.1.3 | 最后修改：2026-12-10

# TagLint documentation

Public documentation for [TagLint](https://taglint.com) — a **browser-local batch PDF/UA remediation and audit workbench** (1–500 files per batch) with a free single-file preflight.

This repository contains documentation only. It holds no product source code, no customer data and no credentials. The product itself is a closed-source hosted tool that runs inside the browser tab.

## What TagLint is

A workbench that reads PDFs where they already are — on your machine — triages a batch of 1–500 files, reports each machine-detectable failure with its Matterhorn failure condition, page number and PDF object reference, applies deterministic fixes with silent read-back verification, routes the judgement calls to a guided repair workbench, and writes an audit ledger. It is not a single-file checker and not a read-only validator.

## Two-Stage Compliance Workflow

TagLint is deliberately one stage of a two-stage process, not a replacement for a validator:

| Stage | Tool | What it does |
|---|---|---|
| **Stage 1 — triage and remediation** | TagLint | Zero-upload batch triage, deterministic auto-fixes, guided repair workbench, the 47-item manual review checklist, and a dual SHA-256 audit ledger (input and output hash per file) |
| **Stage 2 — final conformance sign-off** | PAC 2026, veraPDF or a comparable read-only full validator | Full Matterhorn validation and the per-check report a conformance claim cites |

The two stages are complementary. TagLint solves the part a validator does not do — how to fix a batch and leave audit evidence — and hands the result to Stage 2 for the decision. PAC 2026, veraPDF and axesCheck are check-only: they validate and report, and do not write fixes back into the file.

## Coverage: 18/87 + 3 advisory + 47 manual

- **Machine coverage is a fraction, and it says so.** TagLint implements **18 of the 87 machine-testable Matterhorn Protocol 1.1 failure conditions**, plus **3 advisory checks** that are excluded from that fraction, plus a **47-item manual review checklist**. The published figure is always `18/87`, never inflated by the advisory checks.
- **Finding-level location.** Every row carries the failure condition, the page and the PDF object, so a reviewer can jump to the object instead of re-reading the document.
- **Batch triage, then repair.** The free tier checks one file at a time. The one-time plan triages a folder of 1–500 files, applies deterministic fixes for the high-frequency machine issues with read-back verification, and exposes alt-text, heading-tree and table-scope repair tabs.
- **An audit ledger you can file.** CSV and a printable HTML record with reviewer sign-off and input/output SHA-256, for the paper trail a compliance review actually asks for.
- **Hard limits, stated up front.** 100 MB per file (soft warning at 30 MB), 500 files per batch.
- **Three file types are skipped, never rewritten.** Image-only scans without a text layer, multi-column or merged-cell tables, and encrypted or already-signed files. The original bytes are kept in each case.

See [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md) for the frozen rule list and [docs/rule-coverage-matrix.md](docs/rule-coverage-matrix.md) for the five-layer coverage matrix.

## What it does not do

- It is not a certification and not legal advice. Final conformance is decided by a third-party validator such as [veraPDF](https://verapdf.org/) or [PAC](https://pac.pdf-accessibility.org/) together with human review.
- It does not OCR image-only scans, re-flow complex tables, or rewrite signed files.
- It does not cover the 47 failure conditions that need human judgement — it lists them so a reviewer can work through them.

## Pricing

- **Free:** single-file check, no account, no card, no expiry.
- **$69 once:** batch local remediation of 1–500 files (writes corrected files to disk), deterministic fixes with read-back verification, the repair workbench tabs, and CSV/HTML audit ledgers. One payment, no recurring charge, no renewal, no per-seat licensing.
- First-time buyers have a 14-day refund window. EU, UK and Australian buyers also have a 14-day statutory right of withdrawal, which is waived once the licence key has been used.

## Benchmarks, and how to read them

Two measured baselines are published and they are deliberately kept apart, because they measure different code:

| Baseline | What it is | Median |
|---|---|---|
| A · project POC | Reference implementation, 20 real documents, 226 pages | 1.14 s wall clock for the set |
| B · shipped engine | Production TypeScript engine, 20 fixture documents, 201 pages, 7 serial runs | 11.77 ms (9.82–17.48 ms) |

They are not interchangeable, and neither is a throughput claim for a real archive. A 500-file batch of scanned-then-OCR'd documents has a different cost profile. The full method, plus what was not measured, is in [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) and on the site: <https://taglint.com/benchmarks/pdf-ua-checker-comparison>.

## Documentation map

| Document | What it covers |
|---|---|
| [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md) | Frozen list of the 18 machine conditions, 3 advisory checks and 47 manual items |
| [rules/matterhorn-1.1-rules.json](rules/matterhorn-1.1-rules.json) | Machine-readable rule specification exported from the engine registry |
| [docs/rule-coverage-matrix.md](docs/rule-coverage-matrix.md) | Five-layer coverage matrix (auto-fixable → guided → report → 47 manual → deferred to validators) |
| [docs/two-stage-workflow.md](docs/two-stage-workflow.md) | Four-layer engine pipeline and the hand-off to PAC 2026 / veraPDF |
| [docs/zero-upload-verification.md](docs/zero-upload-verification.md) | Reproducible zero-upload verification (DevTools, static network gate, offline run) |
| [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md) | Combined workflow with PAC and veraPDF |
| [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) | Measured baselines and what was not measured |
| [FAQ.md](FAQ.md) | Questions reviewers ask |

## Where to start

- Free single-file check: <https://taglint.com/pdf-accessibility-checker>
- Batch workbench: <https://taglint.com/batch-pdf-accessibility-checker>
- Measured benchmarks and the checker comparison: <https://taglint.com/benchmarks/pdf-ua-checker-comparison>
- Guide to reading a Matterhorn 1.1 report: <https://taglint.com/guides/pdf-accessibility-checker-guide>
- ADA Title II PDF checklist (2027-04-26 / 2028-04-26 deadlines, 12-week plan, budget arithmetic): <https://taglint.com/guides/ada-title-ii-2027-pdf-checklist>
- Checking PDF/UA when you cannot run PAC (macOS, Linux, ChromeOS): <https://taglint.com/guides/check-pdf-accessibility-on-mac>
- Working alongside PAC: [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md)

## Deutsch

Die deutschsprachige Fassung richtet sich an Teams, die nach EAA (Richtlinie (EU) 2019/882), BFSG und BITV 2.0 prüfen müssen und die drei Regelwerke auseinanderhalten wollen:
<https://taglint.com/de/guides/barrierefreie-pdf-pruefen-eaa>

Sie enthält die 18 maschinellen Prüfungen mit Matterhorn-Kennung, die 3 Advisory-Prüfungen, die 47 manuellen Punkte und die Spalten eines Prüfprotokolls. Das Werkzeug ist keine Zertifizierung: der abschließende Nachweis läuft über veraPDF oder PAC plus menschliche Prüfung.

## Licence of this repository

Documentation licensed under CC BY 4.0. The product itself is proprietary.

## Contact

`support@taglint.com` — support, refunds and procurement invoices.
