> 版本：v1.1.3 | 最后修改：2026-12-10

# The two-stage compliance workflow

TagLint is Stage 1 of a two-stage workflow: batch triage and remediation in the browser, then final conformance sign-off in a read-only full validator. This document describes the engine pipeline behind Stage 1 and the exact hand-off to Stage 2 (PAC 2026, veraPDF or a comparable validator).

Nothing here is a conformance claim. Final conformance is decided by a third-party validator plus human review.

## Stage 1 / Stage 2 at a glance

| Stage | Tool | Output |
|---|---|---|
| **Stage 1 — triage and remediation** | TagLint | Remediated files written to disk, plus a JSON/CSV/HTML audit ledger |
| **Stage 2 — final conformance sign-off** | PAC 2026, veraPDF, other full validator | Per-check validation report and conformance verdict |

PAC 2026, veraPDF and axesCheck are check-only. They validate and report and do not write fixes back into the file. TagLint does not replace them; it performs the batch remediation and auditing they leave out and hands the result to them.

## The four-layer engine pipeline

### Layer 1 — Safe-skip triage gate

Before any rule runs, the file is triaged. A file that must not be rewritten is skipped and its original bytes are preserved byte-for-byte:

| Triage status | Meaning |
|---|---|
| `skipped-encrypted` | Encrypted file without accessibility permission (also reported as `26-001`) |
| `skipped-signed` | A signature would be invalidated by a rewrite |
| `skipped-scanned` | Image-only scan: sampled pages carry images but almost no text |
| `skipped-complex` | Multi-column or merged-cell table that cannot be re-flowed safely |
| `skipped-oversize` | Above the per-file hard limit |
| `skipped-corrupt` | The file cannot be parsed |

Hard limits: 100 MB per file (soft warning at 30 MB), 500 files per batch. A skipped file is reported as skipped, never as a pass.

### Layer 2 — Rule checks (18 machine + 3 advisory)

The registry runs 18 machine-testable Matterhorn 1.1 failure conditions plus 3 advisory checks. Each finding carries the failure condition ID, checkpoint, page number and PDF object reference. The advisory checks are labelled advisory everywhere and never enter the 18/87 numerator. The full list is in [rule-coverage-matrix.md](rule-coverage-matrix.md).

### Layer 3 — Deterministic writes and silent read-back verification

Only rules with a deterministic fix are written automatically. After writing, the engine re-reads the output and verifies it before returning it:

- the page count must be unchanged;
- sampled page text must match;
- if verification fails, the output is discarded rather than returned.

Guided repairs (alt text, heading level, table scope, link `/Contents`) are applied only from explicit workbench edits. Input buffers are never mutated in place.

### Layer 4 — Dual SHA-256 audit ledger

The ledger records, per file, the input SHA-256 and the output SHA-256, the written output name, the findings, and the reviewer field. It is exported as CSV and as a printable HTML record and includes the 47-item manual review list with sign-off columns. The ledger is the evidence of process; the Stage 2 report is the evidence of conformance.

## Hand-off to PAC 2026 / veraPDF

1. **Triage in TagLint.** Run the batch, close the deterministic fixes, and route judgement calls to a named reviewer.
2. **Review the 47 manual items.** TagLint lists them; a person decides them.
3. **Verify in Stage 2.** Run the remediated files through veraPDF (bulk, scriptable) or PAC (per-check report a reviewer signs). These implement far more of the 87 than v1.1.3 does.
4. **Reconcile and file.** Compare the validator output against the ledgers. A document that failed validation but passed triage is a real finding in the document or in the checker, and both are worth reporting.

The hand-off is a shortlist, not the whole archive, which is what keeps the Stage 2 cost bounded. See [WORKFLOW-WITH-PAC.md](../WORKFLOW-WITH-PAC.md) for the step-by-step combined workflow.

## Why the validator goes last

Validator output on an un-triaged archive produces one report per file and the same machine-fixable defects appear in most of them. Triage first means the validator sees the smallest set of files that still need a judgement, and the deterministic fixes are already applied before the first validation run.

Related: [rule-coverage-matrix.md](rule-coverage-matrix.md) · [zero-upload-verification.md](zero-upload-verification.md) · [MATTERHORN-COVERAGE.md](../MATTERHORN-COVERAGE.md) · <https://taglint.com/guides/pdf-accessibility-checker-guide>
