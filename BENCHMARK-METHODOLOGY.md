# Benchmark methodology

TagLint publishes two measured baselines. They measure **different code on different corpora**, so they are kept apart on purpose. This page states what each number is, how it was produced, how to reproduce the zero-network claim yourself, and which numbers must never be used in place of each other.

Short version: **do not swap A and B, and do not turn either of them into a throughput claim for a real document archive.**

## Baseline A — project POC

| Field | Value |
|---|---|
| Code measured | The project's proof-of-concept reference implementation, not the shipped engine |
| Corpus | 20 real-world documents |
| Pages | 226 |
| Headline number | **1.14 s wall clock for the set** |
| Unit of measure | Whole-set elapsed time (includes file read and parse of 20 files) |

Baseline A exists to answer "is a browser-local pass over a realistic set of real documents even fast enough to sit in front of a person". It is a single timing of a set, on real files.

It is **not** a per-document figure. 1.14 s / 20 files is not "57 ms per file" in any meaningful sense, because per-file cost is dominated by page count and content, not by file count.

## Baseline B — shipped engine

| Field | Value |
|---|---|
| Code measured | The production TypeScript engine that ships in the product |
| Corpus | 20 fixture documents |
| Pages | 201 |
| Runs | 7 serial runs |
| Median | **11.77 ms for the 20-file set** (0.59 ms per file / 0.059 ms per page) |
| Range | **9.82 ms – 17.48 ms** |

Baseline B is the number the product stands behind for engine work on a page: it is a median of seven serial runs on fixed fixtures, with the min–max spread reported rather than hidden.

Fixtures are synthetic and deliberately small in text volume. That makes B a clean measure of engine behaviour and a poor measure of what a scanned annual report will cost.

## Why the two are not interchangeable

| | Baseline A | Baseline B |
|---|---|---|
| Code | POC reference implementation | Shipped production engine |
| Corpus | 20 real documents, 226 pages | 20 fixture documents, 201 pages |
| Reported as | one wall-clock time for 20 files | median of 7 serial runs |
| Question answered | "Is this viable at all?" | "What does the shipped engine do across a 20-fixture set?" |

Concretely, these substitutions are **wrong** and this document does not make them:

- ❌ "1.14 s" is not the shipped engine's time.
- ❌ "11.77 ms" is not the time to process 20 real documents.
- ❌ `1.14 s ÷ 20 = 57 ms per file` is not a per-file claim.
- ❌ Extrapolating `11.77 ms` (20 synthetic fixtures) or `0.59 ms per file` to a 500-file real archive is **not** a valid batch estimate. Different corpus, different page counts, different content, and Baselines A and B were not measured on a 500-file archive.
- ❌ Neither number is a preview of network transfer time, because nothing is transferred.

There is no combined "TagLint processes N files per second" claim in this repository, and none should be inferred.

## Reproducing the zero-network claim (DevTools offline test)

The claim is not "we say we do not upload". The claim is that the check still completes with the network off. You can check that yourself in about a minute:

1. Open <https://taglint.com/pdf-accessibility-checker> in Chrome, Edge, Firefox or Safari.
2. Open DevTools (`F12` / `⌥⌘I`).
3. Go to **Network**, and tick **Offline** (Chrome/Edge: the "No throttling" dropdown → **Offline**; Firefox: **Network** → **Offline**).
4. Switch to the **Network** tab's request list and clear it, so only new requests appear.
5. Drag a PDF onto the drop zone (or pick one) and let a check run.
6. Expect: the findings table populates normally, and the request list shows **no request carrying the file**. There is no upload endpoint to hit — with the tab offline, an upload attempt would fail loudly rather than silently succeed.

Notes on what this test does and does not prove:

- It proves the check path does not depend on the network.
- It does **not** prove anything about the browser's own telemetry or about extensions you have installed; use a clean profile if you want to rule those out.
- Some hosting-level requests (the page itself, fonts, the JS bundle) happen before you go offline. Toggling offline after load is the intended procedure.

## `UNMEASURED` boundaries

The following are explicitly **not measured** and are not estimated anywhere in this repository:

| Item | Status |
|---|---|
| Wall-clock time for a real 500-file archive scan, including OCR'd scans | `UNMEASURED` |
| Memory high-water mark on a 100 MB file in Firefox vs. Safari | `UNMEASURED` |
| Per-file cost on documents with 1,000+ pages | `UNMEASURED` (above the documented 100 MB / practical page limits) |
| Browser-to-browser throughput ratios on identical corpora | `UNMEASURED` |
| Any comparison of these numbers against PAC, veraPDF, Lekt or PDFix timings | `UNMEASURED` — not run on shared hardware or a shared corpus |

If a number is not in the two tables at the top of this page, treat it as unmeasured.

## Measurement discipline used for Baseline B

- Seven **serial** runs, no parallelism, so the median is not flattered by concurrent throughput.
- Median reported, with min–max, instead of a best-case run.
- Same fixture set and same page count for every run, so the spread is engine variance, not corpus variance.
- Fixture pages are synthetic, which is why the number is small and why it is not generalised to real archives.

Published comparison page with the same two baselines: <https://taglint.com/benchmarks/pdf-ua-checker-comparison>

Related: [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md) · [FAQ.md](FAQ.md)
