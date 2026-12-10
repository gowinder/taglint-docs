> 版本：v1.1.3 | 最后修改：2026-12-10

# Zero-upload verification

"Nothing is uploaded" is a claim like any other, and it is cheap to test. This document gives three reproducible checks: a browser DevTools procedure, the static source gate the build runs, and an offline run.

## 1. DevTools Network procedure

1. Open the product in a Chromium or Firefox tab and open DevTools → **Network**.
2. Enable **Preserve log** and clear the log.
3. Drag a PDF into the checker or the batch workbench and let it finish.
4. Filter by `XHR`, `Fetch` and `WS`. Read the request list:
   - Page-load assets (the static HTML/JS/CSS and the fonts) are expected.
   - After the file is selected, **no request carries the PDF bytes**. There is no upload endpoint in the product.

A stronger variant: set the network to **Offline** after the page has loaded, then run the check. The check still completes, because parsing happens in a web worker over the File API in the same tab.

## 2. Static zero-network gate

The build runs a static gate over the engine and workbench source:

```
bun run check:no-network   # node scripts/check-no-network.mjs
```

The script scans every file under `src/engine` and `src/components/workbench` for networking symbols — `fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, `axios` and `node:*` imports — and fails the build if any is found. In v1.1.3 it reports `19 file(s) … contain no networking symbols`.

This is the structural guarantee: the code path that parses PDFs has no way to open a network connection, so an upload cannot be reintroduced by accident without failing CI.

## 3. Offline test flow

1. Load the page once so the static assets are cached.
2. Switch the browser to Offline (DevTools → Network → Offline, or disable Wi-Fi).
3. Run a single-file check and, where the browser supports the File System Access API, a batch run.
4. Confirm the report renders with findings, pages and object references while offline.

If a check completes offline, the PDF never left the machine.

## What this does and does not prove

- **Proven:** the parsing and remediation code has no network capability, and a check completes with the network disabled.
- **Not proven by this alone:** the behaviour of any future build. Re-run the two checks against the build you are using; the static gate is part of the build precisely so this stays true.

Related: [two-stage-workflow.md](two-stage-workflow.md) · [rule-coverage-matrix.md](rule-coverage-matrix.md) · <https://taglint.com/benchmarks/pdf-ua-checker-comparison>
