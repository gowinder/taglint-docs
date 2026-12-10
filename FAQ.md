# FAQ

Engineering and compliance answers, kept deliberately narrow. Where something is not measured, it says `UNMEASURED`.

## 1. How do I verify that nothing is uploaded?

Run the DevTools offline test on <https://taglint.com/pdf-accessibility-checker>:

1. Load the page, open DevTools → **Network**.
2. Set the throttling dropdown to **Offline**.
3. Clear the request list so only new requests appear.
4. Drop in a PDF and let the check run.

The findings table populates normally and no request carries the file. There is no upload endpoint in the product: the file is read with the File API and parsed in a web worker in the tab. Full procedure: [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md).

Note the limit of the test: it covers the check path. Browser telemetry or an installed extension is outside it — use a clean profile if you want those ruled out.

## 2. Is the free tier a trial?

No. It does not expire, needs no account, no email address and no card. It checks one file at a time and reports every finding with its Matterhorn failure condition, page number and PDF object reference.

The free tier produces findings. What it does not produce is batch triage, deterministic fixes, the repair workbench and CSV/HTML audit ledgers — those are the paid plan.

## 3. What exactly does `$69` buy, and is it a subscription?

`$69` once, no recurring charge, no renewal, no per-seat licensing. It unlocks:

- batch triage of 1–500 files,
- deterministic fixes for the high-frequency machine issues, with read-back verification,
- alt-text, heading-tree and table-scope repair tabs,
- CSV and printable HTML audit ledgers.

Price and terms: <https://taglint.com/pricing>. Terms of use: <https://taglint.com/terms>.

## 4. What are the size and count limits?

| Limit | Value | Behaviour |
|---|---|---|
| Single file, hard limit | 100 MB | File is skipped (`skipped-oversize`) |
| Single file, soft warning | 30 MB | Warning only, the check still runs |
| Files per batch | 500 | Hard limit |

Above 100 MB the file is not processed at all; it is not partially processed and it is not rewritten.

## 5. Which files are skipped, and what happens to them?

Three categories are skipped and **never rewritten**. The original bytes are preserved byte-for-byte in every case.

| Skipped category | Why |
|---|---|
| Image-only scans without a text layer | There is no text layer to check or repair; OCR is out of scope in this version |
| Multi-column or merged-cell tables (complex tables) | Reliable cell/tag reconstruction is a layout-analysis problem, not a check |
| Encrypted or already-signed files | Decryption is out of scope, and any rewrite would invalidate an existing signature |

Additional skip paths exist for corrupt files (parse failure or zero pages). Encrypted files still produce a `26-001` finding so the reviewer sees *why* nothing was done.

## 6. Does a skip mean the document is fine?

No. A skip means TagLint did not evaluate it. Every skipped file is reported as skipped, with the reason, so it does not disappear into a green summary. Skipped files go on the manual list.

## 7. Does TagLint replace PAC or veraPDF?

No. It is a triage and repair front end; PAC and veraPDF remain the final check. A conformance claim still needs a third-party validator plus human review. Practical split in [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md).

## 8. Can I file the output as proof of conformance?

You can file the audit ledger as evidence of *what was checked and by whom* — that is what the CSV and printable HTML records are for, including reviewer sign-off. It is not a certification, not a conformance claim and not legal advice.

## 9. What is 18/87 and why not a percentage of "all" checks?

`18/87 = 20.7%` is the number of machine-testable Matterhorn Protocol 1.1 failure conditions the engine decides, over the 87 that are machine-testable in the protocol. The protocol has 136 failure conditions in total across 31 checkpoints; 47 need human judgement and 2 have no defined test procedure.

Three further checks are reported as `advisory` and are deliberately **excluded** from the 18/87 numerator. The published figure is always `18/87`. Detail: [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md).

## 10. What does the 47-item manual list give me if it is not automated?

A checklist with the protocol checkpoint for each item, so a reviewer works through a known list instead of guessing what a machine cannot decide. It also stops the machine findings from being mistaken for the whole job — which is the common failure mode in PDF/UA work.

## 11. Which browsers and operating systems are supported?

Chrome, Edge, Safari and Firefox on macOS, Windows, Linux and ChromeOS. It runs in the tab, so there is nothing to install. Where a browser imposes an API limit, the product degrades rather than silently failing; the runtime behaviour is one of the things cross-platform teams should spot-check before rolling out (see question 14).

## 12. What is the refund policy?

First-time buyers have a **14-day refund window**.

EU, UK and Australian buyers additionally have a **14-day statutory right of withdrawal**, which is waived once the licence key has been activated/used. Details are in <https://taglint.com/refund>. Refund requests and invoices: `support@taglint.com`.

## 13. Is a macOS or Linux team expected to install Windows for PAC?

No. That is the reason this workflow exists: TagLint runs in the browser on any of the four platforms above, so a macOS/Linux/ChromeOS team can do triage and deterministic repair without a Windows machine, and only the final third-party check needs PAC — which can be run by whoever on the team has Windows, or on a Windows VM, on the final candidates rather than on the whole archive.

## 14. Does running in the browser mean identical behaviour everywhere?

No. The engine and the checks are the same, but PDF parsing paths and file-system-access APIs differ between browsers, so a batch run on Safari and a batch run on Chrome are not guaranteed to behave identically at the file-access layer. The compatibility matrix on <https://taglint.com/privacy#compatibility> states which environments were actually verified, with dates. Anything not listed there is not claimed as verified.

## 15. Where do I report a wrong finding?

`support@taglint.com` with the file (or a minimal reproduction) and the failure condition ID. False positives matter more than misses here: a checker that flags conformant documents trains reviewers to ignore it. The test suite asserts zero false positives on a conformant tagged-PDF fixture, so a counter-example is a real bug.

Related: [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md) · [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) · [WORKFLOW-WITH-PAC.md](WORKFLOW-WITH-PAC.md)
