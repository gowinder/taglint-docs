# TagLint documentation

Public documentation for [TagLint](https://taglint.com) — a browser-local PDF/UA and WCAG 2.1 accessibility preflight checker with a batch remediation workbench.

This repository contains documentation only. It holds no product source code, no customer data and no credentials. The product itself is a closed-source hosted tool that runs inside the browser tab.

## What TagLint is

A checker that reads a PDF where it already is — on your machine — and reports each machine-detectable failure with the Matterhorn failure condition, the page number and the PDF object reference, separated into what a machine can fix and what a person has to review.

- **Browser-local parsing.** The file is read with the File API, parsed in a web worker, and never uploaded. There is no upload endpoint in the product. A DevTools "go offline, then run a check" test still completes.
- **Machine coverage is a fraction, and it says so.** 19 of the 87 machine-testable Matterhorn Protocol 1.1 failure conditions (21.8%), plus 2 advisory checks that are not counted in that fraction, plus a 47-item manual review list. See [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md).
- **Finding-level location.** Every row carries the failure condition, the page and the PDF object, so a reviewer can jump to the object instead of re-reading the document.
- **Batch triage, then repair.** The free tier checks one file at a time. The one-time plan triages a folder of 1–500 files, applies deterministic fixes for the high-frequency machine issues with read-back verification, and exposes alt-text, heading-tree and table-scope repair tabs.
- **An audit ledger you can file.** CSV and a printable HTML record with reviewer sign-off, for the paper trail a compliance review actually asks for.
- **Hard limits, stated up front.** 100 MB per file (soft warning at 30 MB), 500 files per batch.
- **Three file types are skipped, never rewritten.** Image-only scans without a text layer, multi-column or merged-cell tables, and encrypted or already-signed files. The original bytes are kept in each case.

## What it does not do

- It is not a certification and not legal advice. Final conformance is decided by a third-party validator such as [veraPDF](https://verapdf.org/) or [PAC](https://pac.pdf-accessibility.org/) together with human review.
- It does not OCR image-only scans, re-flow complex tables, or rewrite signed files.
- It does not cover the 47 failure conditions that need human judgement — it lists them so a reviewer can work through them.

## Pricing

- **Free:** single-file check, no account, no card, no expiry.
- **$69 once:** batch triage of 1–500 files, deterministic remediation with read-back verification, the repair workbench tabs, and CSV/HTML audit ledgers. One payment, no recurring charge, no renewal, no per-seat licensing.
- First-time buyers have a 14-day refund window. EU, UK and Australian buyers also have a 14-day statutory right of withdrawal, which is waived once the licence key has been used.

## Benchmarks, and how to read them

Two measured baselines are published and they are deliberately kept apart, because they measure different code:

| Baseline | What it is | Median |
|---|---|---|
| A · project POC | Reference implementation, 20 real documents, 226 pages | 1.14 s wall clock for the set |
| B · shipped engine | Production TypeScript engine, 20 fixture documents, 201 pages, 7 serial runs | 11.77 ms (9.82–17.48 ms) |

They are not interchangeable, and neither is a throughput claim for a real archive. A 500-file batch of scanned-then-OCR'd documents has a different cost profile. The full method, plus what was not measured, is in [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) and on the site: <https://taglint.com/benchmarks/pdf-ua-checker-comparison>.

## Where to start

- Free single-file check: <https://taglint.com/pdf-accessibility-checker>
- Measured benchmarks and the checker comparison: <https://taglint.com/benchmarks/pdf-ua-checker-comparison>
- ADA Title II PDF checklist (2027-04-26 / 2028-04-26 deadlines, 12-week plan, budget arithmetic): <https://taglint.com/guides/ada-title-ii-2027-pdf-checklist>
- Checking PDF/UA when you cannot run PAC (macOS, Linux, ChromeOS): <https://taglint.com/guides/check-pdf-accessibility-on-mac>
- Working alongside PAC: [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md)

## Deutsch

Die deutschsprachige Fassung richtet sich an Teams, die nach EAA (Richtlinie (EU) 2019/882), BFSG und BITV 2.0 prüfen müssen und die drei Regelwerke auseinanderhalten wollen:
<https://taglint.com/de/guides/barrierefreie-pdf-pruefen-eaa>

Sie enthält die 19 maschinellen Prüfungen mit Matterhorn-Kennung, die 47 manuellen Punkte und die Spalten eines Prüfprotokolls. Das Werkzeug ist keine Zertifizierung: der abschließende Nachweis läuft über veraPDF oder PAC plus menschliche Prüfung.

## Licence of this repository

Documentation licensed under CC BY 4.0. The product itself is proprietary.

## Contact

`support@taglint.com` — support, refunds and procurement invoices.
