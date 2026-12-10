> 版本：v1.1.3 | 最后修改：2026-12-10

# Rule coverage matrix (v1.1.3)

This is the authoritative coverage matrix for the TagLint engine. Every row is derived from the frozen rule registry in `src/engine/layer2-checks/registry.ts` and matches `rules/matterhorn-1.1-rules.json` 1:1. If the registry changes, this file changes first.

The headline is **18/87 machine-testable Matterhorn Protocol 1.1 failure conditions + 3 advisory checks + 47 manual review items**. The 3 advisory checks never enter the 18/87 numerator.

The 21 implemented rules (18 machine + 3 advisory) are split across five layers by what the engine can do with a finding.

## Layer 1 — Auto-Fixable Deterministic (9 machine + 2 advisory)

A correct value exists and needs no human decision. The engine writes it and silently re-reads the output to confirm the fix.

| ID | Checkpoint | Advisory | Detects |
|---|---|---|---|
| `01-007` | 01 Real content tagged | No | `MarkInfo /Suspects` is `true` |
| `06-001` | 06 Metadata | No | Catalog has no XMP metadata stream |
| `06-002` | 06 Metadata | No | XMP does not identify the file as PDF/UA-1 |
| `06-003` | 06 Metadata | No | XMP is missing `dc:title` |
| `07-001` | 07 Dictionary | No | `ViewerPreferences /DisplayDocTitle` is missing |
| `07-002` | 07 Dictionary | No | `ViewerPreferences /DisplayDocTitle` is false |
| `11-006` | 11 Declared Natural Language | No | Document `/Lang` is missing or empty |
| `28-008` | 28 Annotations | No | Page with annotations has no `/Tabs` entry |
| `28-009` | 28 Annotations | No | Page with annotations has `/Tabs` other than `/S` |
| `STRUCT-MARKED` | 01 Real content tagged (advisory) | Yes | `MarkInfo /Marked` is missing or false |
| `TABS-ALL` | 28 Annotations (advisory) | Yes | Page without annotations has no `/Tabs /S` |

## Layer 2 — Guided Workbench (7 machine)

The engine detects the failure but a person supplies the value (alt text, heading level, table scope, link description).

| ID | Checkpoint | Detects |
|---|---|---|
| `13-004` | 13 Graphics | Figure has neither `/Alt` nor `/ActualText` |
| `14-002` | 14 Headings | First numbered heading is not `H1` |
| `14-003` | 14 Headings | Numbered heading skips a level |
| `14-006` | 14 Headings | Several unnumbered `H` headings under one structure parent |
| `14-007` | 14 Headings | Document mixes unnumbered `H` with numbered `H1–H6` |
| `15-003` | 15 Tables | `TH` cell has no `/Scope` and the table has no `Headers`/`ID` association |
| `28-012` | 28 Annotations | Link annotation has no `/Contents` alternative description |

## Layer 3 — Report & Triage (2 machine + 1 advisory)

The finding is reported with page and object reference. The engine does not rewrite the file: encrypted files are skipped with the original bytes preserved, and a link outside the structure tree is routed to manual authoring-tool repair.

| ID | Checkpoint | Advisory | Handling |
|---|---|---|---|
| `26-001` | 26 Security | No | Skip and report; original bytes preserved (encrypted without accessibility permission) |
| `28-011` | 28 Annotations | No | Report and manual; re-tag in the authoring tool (link not nested in a `Link` element) |
| `STRUCT-ROOT` | 01 Real content tagged (advisory) | Yes | Report the structural precheck; tag the source and confirm in the validator |

## Layer 4 — 47-Item Manual Checklist

The 47 human-judgement failure conditions in Matterhorn 1.1. TagLint prints them as a checklist with the checkpoint each item belongs to and collects reviewer sign-off in the ledger; it does not produce a pass or fail for any of them. The full list is in [MATTERHORN-COVERAGE.md](../MATTERHORN-COVERAGE.md#3-manual-review-list-47-items-not-judged-by-the-engine).

## Layer 5 — Deferred to PAC 2026 / veraPDF

The remaining **69 machine-testable failure conditions** (`87 − 18`) and the final conformance decision. These are not implemented as automated checks in v1.1.3 and are not claimed. They are the Stage 2 of the two-stage workflow: a read-only full validator produces the per-check report a conformance claim cites.

| Item | Count | Owner |
|---|---|---|
| Machine-testable conditions not implemented in v1.1.3 | 69 | PAC 2026 / veraPDF / other full validator |
| Human-judgement conditions | 47 | Human reviewer (listed by TagLint) |
| No defined test procedure | 2 | Nobody; a property of the protocol |
| **Matterhorn 1.1 total** | **136** | Across 31 checkpoints |

## Consistency invariant

`18 machine + 3 advisory = 21` registry entries. The engine test suite asserts the machine count, the advisory count, the 47-item manual list, zero false positives on a conformant fixture, unchanged SHA-256 for skipped files, and a zero-finding second scan after repair.

Related: [two-stage-workflow.md](two-stage-workflow.md) · [zero-upload-verification.md](zero-upload-verification.md) · [MATTERHORN-COVERAGE.md](../MATTERHORN-COVERAGE.md) · <https://taglint.com/benchmarks/pdf-ua-checker-comparison>
