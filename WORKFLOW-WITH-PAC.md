# Working alongside PAC and veraPDF

TagLint is a preflight and triage front end. PAC and veraPDF are the final check. This page describes a workflow that uses all three where each is strongest, and states the trade-offs without pretending one replaces another.

Nothing here is a conformance claim. Final conformance is decided by a third-party validator plus human review.

## 1. What PAC does well

PAC 2026 (PDF Accessibility Checker, from the PDF Association / axes4) is the reference free checker for most teams, and it deserves that position:

- **It is free.** No account, no payment, no feature gate for the checking half. This is the single biggest reason it is installed in every accessibility office.
- **It reports per-check results.** Not one pass/fail badge: each check is listed separately with its own result, so a reviewer can see which requirement failed rather than that "something" failed.
- **It cites the standard.** Findings reference the Matterhorn Protocol failure conditions and the PDF/UA requirement they map to, which is what makes a PAC report usable in a compliance conversation.
- **It is a validator, not a helper.** Its job is to judge the document as it is, which is exactly what a final check should do.

If you already have a Windows machine and a small number of documents, PAC alone is a legitimate workflow. The rest of this page is about the cases where it is not the whole answer.

## 2. What PAC does not cover

These are properties of the tool, not criticisms of it:

| Limit | Consequence |
|---|---|
| **Windows-only** | A macOS, Linux or ChromeOS reviewer cannot run it locally. Teams either keep a Windows VM or hand the file to a colleague, and both add latency to every iteration. |
| **One file at a time** | There is no folder batch triage: opening, checking, reading and noting results happens per document. For an archive of 200–500 files that is the dominant cost, and it is a cost in reviewer hours, not CPU time. |
| **It checks, it does not repair** | Correcting what PAC reports happens in an authoring tool, so every fix is a separate round trip: check → export findings → fix in another program → re-check. |

None of this makes PAC the wrong tool. It makes PAC the **last** step, and the expensive step to repeat.

## 3. What veraPDF adds

veraPDF is the open-source, Java-based PDF/UA validator (also available as a desktop build). It is the usual choice when the final check has to be scriptable:

- Cross-platform, so it runs on macOS and Linux without a VM.
- Command-line and batch-capable, so a whole folder can be validated and the machine-readable output archived.
- Validates the machine-checkable part of PDF/UA; like every validator, it cannot decide the requirements that need human judgement.

PAC and veraPDF are usually used as a pair: veraPDF for a bulk machine pass, PAC for the readable per-document report a reviewer signs off on. Neither performs remediation.

## 4. Where TagLint fits

TagLint runs a PDF/UA and WCAG 2.1 preflight inside the browser tab — the file is read with the File API, parsed in a web worker and never uploaded — and it reports each finding with its failure condition, page number and PDF object reference.

Its published coverage is deliberately narrow and stated in the same words everywhere:

- **19 of the 87 machine-testable Matterhorn Protocol 1.1 failure conditions (21.8%)**, plus
- **2 advisory checks**, which are reported but excluded from that fraction, plus
- **a 47-item manual review list** for the conditions that need human judgement.

The protocol has 136 failure conditions across 31 checkpoints; the remaining ones are outside TagLint's automated scope and are listed rather than judged.

What that buys a workflow:

| Property | Effect on the PAC step |
|---|---|
| Browser-local, four platforms | Triage happens on the reviewer's own machine, no Windows VM needed for the first pass |
| Batch triage of 1–500 files | The archive is narrowed to the documents that actually need attention before anyone opens PAC |
| Deterministic fixes with read-back verification | The high-frequency machine issues are resolved before the first validator run, not after |
| CSV + printable HTML ledger | The record of what was checked, by whom, and what was changed exists independently of the validator output |

What it does not buy: a conformance decision. Three file categories are skipped and never rewritten — image-only scans without a text layer, multi-column or merged-cell tables, and encrypted or already-signed files (original bytes kept in every case). Skipped files are reported as skipped, and they go on the manual list; a skip is never a pass.

## 5. The combined workflow

The order below is what makes the split worthwhile: cheap machine work first, expensive validator judgement last, on the smallest set of files.

### Step 0 — Inventory

List the archive and classify each document: keep as is, update, archive, or repair. Nothing is validated yet; this step decides what the validator budget is spent on.

### Step 1 — Triage (TagLint, any OS)

Run the folder batch. You get, per file: which machine-testable failures were found, where, and whether the issue is machine-fixable or manual. Files that fail parsing or exceed the hard limits (100 MB per file; 500 files per batch) are reported as skipped with a reason.

Output: a triage ledger, and a shortlist of documents worth spending remediation or validation time on.

### Step 2 — Repair the machine layer (TagLint, optional)

For documents on the shortlist, apply deterministic fixes for the high-frequency machine issues, with read-back verification. The remaining work — alt text, heading tree, table scope — is done in the repair tabs or in the authoring tool, in whichever order your team prefers.

Output: a second ledger showing what changed, per document.

### Step 3 — Human review of the 47 items

Work the manual list. This is the step no tool removes, and it is where the reviewer's time should go.

### Step 4 — Final validation (veraPDF for bulk, PAC for the readable report)

Now, and only now, the validator runs:

- **veraPDF** on the bulk set for a scriptable machine verdict and an archived output file, on macOS, Linux or Windows.
- **PAC** on the documents that need a per-check report a person will sign — the final candidates, not the whole archive.

Both are cross-checked against the ledgers from steps 1–3: a document that failed here but passed triage is a real finding, either in the document or in the checker, and both are worth reporting.

### Step 5 — Sign off and file

Attach the validator output plus the TagLint ledgers. The validator output is the conformance evidence; the ledgers are the evidence of process, coverage and reviewer sign-off.

## 6. Why the validator goes last

Running the validator first is the common shape, and it is the expensive one:

- Validator output on 500 un-triaged files produces 500 reports nobody has time to read, and the same machine-fixable defects appear in most of them.
- Re-validating after each fix round means paying the validator cost repeatedly.
- The validator's report is designed to be read by a person; it is a poor instrument for deciding *which* files need that person.

Triage first inverts this: the validator sees a small set, the reports are read, and the fixes that a machine can make are already made.

## 7. Cross-platform teams (macOS / Linux / ChromeOS)

Concretely, for a team without a Windows desktop:

1. **Daily preflight — on your own machine.** TagLint in Chrome, Edge, Safari or Firefox on macOS, Linux or ChromeOS. Triage, fix the machine layer, produce the ledgers.
2. **Human review — on your own machine.** The 47-item list, the alt text, the heading tree, the table structure.
3. **Hand-off — Windows for PAC, or veraPDF anywhere.** Export the shortlist (the ledgers name the files), and either run veraPDF on any of the four platforms, or have whoever holds a Windows machine — or a Windows VM — run PAC on that shortlist only.
4. **Reconcile.** Compare validator output against the ledgers; record disagreements in `support@taglint.com` — a false positive or a missed finding is a bug worth fixing.

The hand-off in step 3 is a shortlist, not an archive, which is what makes a Windows dependency tolerable at all.

Browser behaviour is not identical everywhere: the engine and the checks are the same, but PDF parsing paths and file-system-access APIs differ between browsers, so a batch run in Safari and a batch run in Chrome are not guaranteed to behave identically at the file-access layer. The compatibility matrix at <https://taglint.com/privacy#compatibility> lists which environments were actually verified, with dates; anything not listed is not claimed as verified. Spot-check the batch path on the browser your team standardises on before rolling it out.

## 8. When not to use this workflow

- **A handful of documents, one Windows machine, no backlog.** PAC alone is simpler. Adding a triage tool to a five-file job is overhead.
- **A signed or encrypted archive.** TagLint skips these files by design. Route them straight to the validator and to the signing owner.
- **A claims-grade conformance decision.** No preflight tool, including this one, produces one. Steps 4–5 are not optional.
- **A document set that is entirely image-only scans.** There is no text layer to check; OCR has to happen first, and it is out of TagLint's scope in this version.

## 9. Honest limits of this document

- PAC's own feature set changes between releases; this page describes the properties that have been stable (free, Windows, per-check reporting with standard references, check-only) and does not claim to enumerate its full feature list.
- No timing comparison between TagLint, PAC and veraPDF is published anywhere in this repository. They have not been measured on shared hardware or a shared corpus, so any statement about which is "faster" is `UNMEASURED`.
- No claim is made about which tool finds more defects. Coverage is stated per tool: TagLint's is 19 of the 87 machine-testable failure conditions (21.8%), plus 2 advisory checks and a 47-item manual list.

Related: [MATTERHORN-COVERAGE.md](MATTERHORN-COVERAGE.md) · [FAQ.md](FAQ.md) · [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md)

- PAC: <https://pac.pdf-accessibility.org/>
- veraPDF: <https://verapdf.org/>
