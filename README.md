# playwright-traces-reader

Parse local [Playwright](https://playwright.dev) reports and traces into structured data. Use this reader when you have a report directory, a trace ZIP, or an extracted trace. To **find a report** by metadata or date, resolve a report reference, or read vault notes, use the [playwright-reports skill or API](https://github.com/Kremliovskyi/playwright-reports/blob/main/docs/agent-api.md) instead. Then pass the resolved local path to the reader. No hub is needed for local analysis.

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for the parser and CLI architecture.
See [CLI_REFERENCE.md](docs/CLI_REFERENCE.md) for the detailed CLI command reference.
See [CLI_JSON_CONTRACTS.md](docs/CLI_JSON_CONTRACTS.md) for the versioned JSON output contracts used by the CLI.
See [TESTING.md](docs/TESTING.md) for deterministic synthetic, real-fixture, and scheduled compatibility testing.
See [COMPATIBILITY.md](docs/COMPATIBILITY.md) for the supported trace schema and Playwright version policy.

## Features

- Digest every failing attempt in a report into one self-contained folder on disk — `failure.json`, extracted screenshots, the failure-moment DOM (`dom/<callId>.html`), NDJSON network/console errors (with 32 KB body spill), and a cleaned `error.md` — plus an `index.json` manifest (`failures` CLI command)
- Digest one whole trace (any status) into a chronological step tree linked to per-action DOM, screenshots, network, and console — for deep single-test analysis (`digest` CLI command)
- Summarize traces with root-step failures across a report, deduplicating retries (`getFailedTestSummaries`)
- One-call trace summary: title, error, step tree, slowest steps, network calls, issues, related-action diagnostics, and a reference to the failure DOM snapshot when available (`getSummary`)
- Extract test steps with timings and errors (`getTestSteps`, `getTopLevelFailures`)
- Extract API and browser network traffic with resolved request/response bodies (`getNetworkTraffic`)
- Correlate requests and issues to nearby browser actions via related callIds
- Extract browser console, page errors, and stdio output (`getConsoleEntries`, `getTraceIssues`)
- List and extract trace attachments (`getAttachments`, `extractAttachment`)
- Save screenshots from screencasts for human visual inspection (`extractScreenshots`)
- Extract full DOM snapshots (before / during / after each action) with back-reference resolution, recursive child-iframe inlining (child `<iframe>`/`<frame>` content is stitched into the parent as `srcdoc`, producing self-contained HTML), and filtering options (`getDomSnapshots`); the `dom` CLI command always writes to a file (`--output` required) and returns a lightweight confirmation on stdout
- Merged timeline of steps, screenshots, DOM snapshots, and network calls (`getTimeline`)
- Reliable unique test title for deduplication across retries (`getTestTitle`)
- Find traces for any test by name pattern, including passed tests, with outcome filtering (`findTraces`)
- Support for multi-test reports (many SHA1 trace entries in one `data/` directory)
- GitHub Copilot skill scaffold via `init-skills` CLI command

## Installation

```bash
npm install @andrii_kremlovskyi/playwright-traces-reader
```

## CLI

The package exposes a local CLI. In a repository that has the package installed, use it with `npx`:

```bash
npx playwright-traces-reader failures ./playwright-report ./trace-analysis
npx playwright-traces-reader find-traces ./playwright-report "test name"
# Set this to a tracePath returned by find-traces:
tracePath='/absolute/path/to/selected-trace.zip'
npx playwright-traces-reader digest "$tracePath" ./trace-analysis --report ./playwright-report
npx playwright-traces-reader summary "$tracePath"
npx playwright-traces-reader network "$tracePath"
```

Available commands:

- `init-skills [targetDir]` — scaffold the GitHub Copilot skill into a repository
- `failures <reportPath> <outputDir>` — digest failing attempts into self-contained folders on disk
- `digest <tracePath> <outputDir>` — digest one whole trace into a chronological step tree linked to DOM, screenshots, network (NDJSON), and console
- `find-traces <reportPath> <grep>` — find trace paths for tests matching a name pattern
- `summary <tracePath>` — one-call trace summary
- `slow-steps <tracePath>` — slowest steps from a single trace
- `steps <tracePath>` — step tree reconstruction
- `network <tracePath>` — API and browser network traffic
- `request <tracePath> <requestId>` — inspect one network request in detail
- `console <tracePath>` — browser console, page errors, stdout, and stderr
- `errors <tracePath>` — failed steps, page errors, and trace-level issues
- `dom <tracePath> --output <path>` — DOM snapshots before, during, and after actions (always writes to file)
- `timeline <tracePath>` — merged chronological trace timeline
- `attachments <tracePath>` — attachment manifest for a trace
- `attachment <tracePath> <attachmentId>` — extract one attachment
- `screenshots <tracePath> --out-dir <path>` — extract screenshots for human inspection

Commands return [versioned JSON](docs/CLI_JSON_CONTRACTS.md) by default. Use `--format text` for terminal output. For `dom`, the format applies to the saved file; stdout always returns a short JSON confirmation.

`failures` is the primary triage command. It requires an `<outputDir>` and writes one
self-contained folder per failed attempt (each failed retry included, no dedup) under
`<outputDir>/run-<timestamp>-<unique-suffix>/`. Inclusion is gated on each attempt's result `status` from
`report.json` (`failed`, `timedOut`, `interrupted`; `skipped` honored by
`--exclude-skipped`) — the same signal the HTML report uses — so attempts that aborted
mid-step (error only on a child step, no root-step error) are still captured; without
report metadata it falls back to scanning root-step failures.

Before opening trace ZIPs, `failures` excludes only attempts with an explicit
`passed` status in the HTML report (including its per-file detail records).
Test-level `expected`, `flaky`, and `ok` values are never used for this early
optimization: failed retries, expected failures, timeouts, interruptions, and
child-step-only failures remain candidates. Missing statuses or unreferenced
traces retain the existing preparation and selection path. Unknown statuses,
conflicting summary/detail records, or one trace referenced by multiple attempts
produce an explicit error instead of silently omitting evidence. Known-passing
trace contents are not validated; other trace-reading commands are unchanged.

Preparation uses four reusable worker processes by default. Each worker extracts
one candidate trace into the cache and writes its complete evidence folder before
taking another; there is no extract-everything-first barrier. Use `--workers 3`
or `--workers 5` to tune the limit, or `--workers 1` for in-process sequential
preparation. The library accepts the same setting as
`writeFailureDigests(dataDir, outputDir, { workers: 4 })`.

Manifest ordering, retry folders, duplicate-title suffixes, and evidence contents
do not depend on completion order. The manifest is emitted only after all workers
finish and exit. On a preparation error, no new jobs are dispatched; active jobs
drain before the incomplete run is removed and the error is returned. Existing
runs and source reports remain untouched. The limit is per invocation, so hosts
running several reports should also bound their total preparation workload.
This only prepares evidence; it does not invoke or change AI analysis.

Each folder holds `failure.json` with the title, step tree, issues, action diagnostics,
network counts, and references to the available evidence. Follow its `screenshots[]`
and `files` fields for screenshots, failure DOM, network or console errors, and
Playwright's `error.md` with the generic instructions removed. A manifest is printed
to stdout and mirrored to `<runDir>/index.json`. For the five slowest steps or the
full list of network calls for one attempt, use `summary` on that trace.

`find-traces` searches **within one local report**, including passed tests. It matches a literal, case-insensitive substring against the full test title and returns a `tracePath` for each matching attempt with a trace attachment. `--outcome` filters the test-level outcome, not the status of an individual retry.

`digest` captures one whole attempt, passed or failed. Open `<runDir>/<folder>/digest.json` using the paths in the returned manifest. Each step links to requests that started within its time window in `network.ndjson`; leaf actions can also link to Action-phase DOM and the nearest available screenshot. Large text request and response bodies (over 32 KB) are stored in `network-bodies.ndjson`, keyed by `(seq, direction)`. Console output goes to `console.ndjson`. All companion paths are relative to `digest.json`.

## GitHub Copilot Skill

Install a ready-made GitHub Copilot skill scaffold into your project:

```bash
npx @andrii_kremlovskyi/playwright-traces-reader init-skills
# or into a custom target directory:
npx @andrii_kremlovskyi/playwright-traces-reader init-skills ./my-project
```

This copies the skill template and its bundled `references/` into `.github/skills/analyze-playwright-traces/`. Re-running refreshes those files without removing unrelated local files. The skill uses supported `npx playwright-traces-reader ...` commands and direct artifact reads instead of temporary script generation. Separate [digest](templates/skills/analyze-playwright-traces/references/digest-output.md) and [failure output](templates/skills/analyze-playwright-traces/references/failures-output.md) contracts cover prepared output, including copied artifacts whose original trace is unavailable. Analyzer explanations and grouping remain the consuming workflow's responsibility.

The [playwright-reports skill](https://github.com/Kremliovskyi/playwright-reports/blob/main/docs/agent-api.md#installed-skill) is installed separately and covers catalog search, vault notes, and historical performance. Re-run the reader's `init-skills` command above to refresh older copies of the trace skill.

## Library Integration

The preferred interface for agents and test repositories is the CLI.

For in-process use, import the [public API](#api) and pass the same local artifacts.

## Trace Format

Playwright HTML reports have a report root that looks like this:

```
playwright-report/
├── index.html         ← HTML report shell; contains embedded base64 ZIP data
└── data/
  ├── <sha1>/
  ├── <sha1>.zip
  └── ...
```

The structured test results JSON does not live as a plain `report.json` file next to `index.html`.

Instead, Playwright embeds it inside `index.html` in a `<template id="playwrightReportBase64">` tag. That template contains a base64-encoded ZIP payload, and inside that ZIP there is a `report.json` file with the report-level test metadata and outcomes.

This is the data loaded by `getReportMetadata()` and used for fields such as:

- report stats
- test outcomes
- trace attachment paths like `data/<sha1>.zip`
- `testId`-based retry deduplication

Traces are normally stored as `data/<sha1>.zip`. The reader extracts ZIPs into a [shared temporary cache](docs/CLI_REFERENCE.md#trace-zip-cache) without modifying the report. An extracted trace looks like this (files vary by producer and recorded events):

```
<sha1>/
├── test.trace          ← step tree (getTestSteps / getTopLevelFailures / getSummary)
├── 0-trace.trace       ← browser actions, screenshots, DOM snapshots, context-options
├── 0-trace.network     ← network HAR entries (*.network)
├── resources/          ← request/response bodies and legacy blobs
├── screencast/         ← screencast frames in newer traces
└── attachments/        ← attachment files in newer traces
```

The `.trace` and `.network` event streams use **Newline-Delimited JSON (NDJSON)**.

## Quick Start

```typescript
import { getFailedTestSummaries } from "@andrii_kremlovskyi/playwright-traces-reader";

// One call — returns one TraceSummary per unique failing test.
// Only root-step failures are considered; failed retries are deduplicated.
const failures = await getFailedTestSummaries(
  "/path/to/playwright-report/data"
);

for (const f of failures) {
  console.log(`[FAILED] ${f.testTitle ?? f.title}`);
  console.log(`Error: ${f.error?.message}`);
  console.log(`Duration: ${f.durationMs}ms`);

  for (const call of f.networkCalls) {
    console.log(`  ${call.method} ${call.url} → ${call.status}`);
  }

  if (f.failureDomSnapshot) {
    console.log(
      `DOM ref: callId=${f.failureDomSnapshot.callId} phases=${f.failureDomSnapshot.phases}`
    );
    // Use getDomSnapshots() with { near: f.failureDomSnapshot.callId } to fetch full HTML
  }
}
```

### Single trace

```typescript
import {
  prepareTraceDir,
  getReportMetadata,
  getSummary
} from "@andrii_kremlovskyi/playwright-traces-reader";

// Point at a single extracted trace directory (or a .zip)
const ctx = await prepareTraceDir("/path/to/playwright-report/data/<sha1>");

// Load report metadata for outcome info (pass null if unavailable)
const meta = await getReportMetadata("/path/to/playwright-report");

// For a single trace, pass reportMetadata directly:
const summary = await getSummary(ctx, { reportMetadata: meta });

// For many traces, pre-build maps to avoid redundant work:
// const maps = meta ? buildReportTraceMaps(meta) : null;
// const summary = await getSummary(ctx, { reportMetadata: meta, reportTraceMaps: maps });
console.log(
  `[${summary.status.toUpperCase()}] ${summary.testTitle ?? summary.title}`
);
console.log(`Error: ${summary.error?.message}`);
```

## API

The API section below describes the exported library functions.

Important distinction:

- the CLI `failures` command digests failing attempts into self-contained folders on disk
- the library `getFailedTestSummaries()` function returns full `TraceSummary[]` in memory

### `getFailedTestSummaries(reportDataDir, options?)`

Report-level helper. Returns `TraceSummary[]` — one entry per **unique** failing test:

- Only traces with a root-step error are summarized. Use `failures` or `writeFailureDigests()` to include failed attempts identified by report status even without a root-step error.
- Retries are deduplicated by `testId` from `report.json` when available, falling back to `getTestTitle()` or `ctx.traceDir`. Among the failing traces, the one with the greatest failing root-step end time is selected.
- Each returned summary has the test-level `outcome` from `report.json` (`expected`, `unexpected`, `flaky`, or `skipped`), or `null` when unavailable.

**`GetFailedTestSummariesOptions`** (optional second argument):

| Option           | Type      | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `excludeSkipped` | `boolean` | `false` | Omit tests that were skipped via `test.skip()`. When `index.html` is found next to the `data/` directory, maps trace directories to test outcomes via `report.json` (each test result's trace attachment path contains the SHA1 directory name). Falls back to checking trace step annotations and error messages when `index.html` is not available. Pre-annotated skips (suite-level annotations or conditional `test.skip(condition)`) are already excluded automatically because they produce no root step failures. |

This is the recommended entry point for failure analysis. See [`TraceSummary`](#tracesummary) for the full field list.

### `getSummary(ctx, options)`

Builds a `TraceSummary` for a single `TraceContext`. Requires an `options: GetSummaryOptions` object:

| Option            | Type                      | Required | Description                                                                                                                                                            |
| ----------------- | ------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reportMetadata`  | `ReportMetadata \| null`  | Yes      | Parsed report metadata from `getReportMetadata()`. When provided, `outcome` is populated from `report.json`. Pass `null` when unavailable.                             |
| `reportTraceMaps` | `ReportTraceMaps \| null` | No       | Pre-built lookup maps from `buildReportTraceMaps()`. Avoids rebuilding maps on every call when invoking `getSummary` in a loop. If omitted, maps are built on-the-fly. |

### `listTraces(reportDataDir)`

Discovers all trace contexts inside a `data/` directory, including both passing and failing tests. Returns `TraceContext[]`. Each entry is either a directory (already extracted) or a `.zip` (auto-extracted). Non-trace files are ignored.

### `prepareTraceDir(tracePath)`

Takes a single path (extracted directory or `.zip`) and returns a `TraceContext`.

### `getTopLevelFailures(ctx)`

Returns the root-level failed steps as `TestStep[]` (only those with `error !== null`). Cheap — reads only `test.trace`. Each returned step contains the full `.children` tree for drilling down.

### `getTestTitle(ctx)`

Reads numbered trace files (`0-trace.trace`, …) for a `context-options` event and returns the full canonical test title: `"tests/auth.spec.ts:42 › describe › test name"`. Returns `null` for pure API traces with no browser context.

### `getTestSteps(ctx)`

Returns the full step tree from `test.trace` as `TestStep[]`. Each step has:

| Field         | Type                 | Description                                                  |
| ------------- | -------------------- | ------------------------------------------------------------ |
| `callId`      | `string`             | Unique step identifier                                       |
| `parentId`    | `string \| null`     | Parent step identifier, or `null` for a root                  |
| `title`       | `string`             | Human-readable step name                                     |
| `method`      | `string`             | API method if applicable                                     |
| `startTime`   | `number`             | Monotonic trace time in ms                                   |
| `endTime`     | `number \| null`     | Monotonic trace time in ms                                   |
| `durationMs`  | `number \| null`     | Elapsed time in ms                                           |
| `error`       | `TraceError \| null` | Error details if the step failed                             |
| `annotations` | `StepAnnotation[]`   | Step annotations (e.g. `{ type: 'skip' }` for skipped tests) |
| `children`    | `TestStep[]`         | Nested child steps                                           |

### `getNetworkTraffic(ctx, options?)`

Returns `NetworkEntry[]` from all `*.network` trace files. Supports optional filters for `source`, `grep`, `method`, `status`, `failed`, `near`, and `limit`. Each entry includes:

| Field             | Type                       | Description                                                                              |
| ----------------- | -------------------------- | ---------------------------------------------------------------------------------------- |
| `id`              | `number`                   | Per-trace request identifier used by `getNetworkRequest()` and the CLI `request` command |
| `source`          | `'api' \| 'browser'`       | `'api'` = Playwright `APIRequestContext`; `'browser'` = XHR / navigation                 |
| `pageId`          | `string \| null`           | Page identifier when the request belongs to a browser page                               |
| `method`          | `string`                   | HTTP method                                                                              |
| `url`             | `string`                   | Request URL                                                                              |
| `status`          | `number`                   | HTTP response status                                                                     |
| `statusText`      | `string`                   | HTTP status text                                                                         |
| `requestHeaders`  | `Array<{name,value}>`      | Request headers                                                                          |
| `responseHeaders` | `Array<{name,value}>`      | Response headers                                                                         |
| `requestBody`     | `string \| null`           | Resolved request body                                                                    |
| `responseBody`    | `string \| null`           | Resolved response body (binary → `[binary: ...]` placeholder)                            |
| `mimeType`        | `string`                   | Response content MIME type                                                               |
| `startedDateTime` | `string`                   | ISO 8601 request start time                                                              |
| `monotonicTime`   | `number \| null`           | Request start on the trace clock, when recorded                                          |
| `durationMs`      | `number`                   | Total request duration                                                                   |
| `relatedAction`   | `RelatedActionRef \| null` | Nearest correlated browser action for this request                                       |

### `getNetworkRequest(ctx, requestId)`

Returns one `NetworkEntry` by the per-trace `id` previously returned from `getNetworkTraffic()`.

### `getConsoleEntries(ctx)`

Returns `ConsoleEntry[]` combining browser console output, page errors promoted as console-style error entries, and trace `stdout` / `stderr` streams.

### `getTraceIssues(ctx)`

Returns `TraceIssue[]` combining:

- failed test steps
- page errors
- trace-level errors

Each issue may include a correlated `relatedAction` when the failure can be tied to a nearby browser action.

### `getAttachments(ctx)`

Returns `AttachmentEntry[]` for attachments captured in the trace. Each entry includes a per-trace numeric `id` used by `extractAttachment()` and the CLI `attachment` command.

### `extractAttachment(ctx, attachmentId, outputPath?)`

Resolves one attachment by its per-trace numeric `id`, writes it to disk, and returns `SavedAttachment` metadata including the final `savedPath`.

### `extractScreenshots(ctx, outDir)`

Writes available screencast frames to `outDir` as numbered `.jpeg` or `.png` files. Returns `Screenshot[]` with `savedPath`, `file`, `sha1`, `timestamp`, `pageId`, `width`, and `height`.

Use `getDomSnapshots()` for machine-readable UI state; screenshots are for visual inspection.

### `getDomSnapshots(ctx, options?)`

Returns `ActionDomSnapshots[]` — one entry per browser action that has DOM snapshots. Each entry groups three phases:

| Field    | Type                  | Description                             |
| -------- | --------------------- | --------------------------------------- |
| `callId` | `string`              | Action identifier                       |
| `before` | `DomSnapshot \| null` | DOM before the action                   |
| `action` | `DomSnapshot \| null` | DOM during the action (mid-interaction) |
| `after`  | `DomSnapshot \| null` | DOM after the action completed          |

Each `DomSnapshot` contains:

| Field           | Type                                | Description                                                          |
| --------------- | ----------------------------------- | -------------------------------------------------------------------- |
| `html`          | `string`                            | Full serialized HTML (back-references resolved, `<script>` stripped) |
| `phase`         | `'before' \| 'action' \| 'after'`   | Snapshot phase                                                       |
| `frameUrl`      | `string`                            | URL of the frame at snapshot time                                    |
| `targetElement` | `string \| null`                    | `callId` of the action that targeted an element, or `null`           |
| `viewport`      | `{ width: number; height: number }` | Viewport dimensions                                                  |
| `timestamp`     | `number`                            | Snapshot time on the trace clock, in ms                              |

**`DomSnapshotOptions`** (optional second argument):

| Option  | Type                              | Description                                                                          |
| ------- | --------------------------------- | ------------------------------------------------------------------------------------ |
| `near`  | `'last' \| string`                | `'last'` = last `limit` entries; any other string = window centred on that callId    |
| `phase` | `'before' \| 'action' \| 'after'` | Keep only the selected phase; omit actions without it                                |
| `limit` | `number`                          | Max entries to return (default 5 with `near: 'last'`; caps from beginning otherwise) |

### `getTimeline(ctx)`

Merges these event types into a `TimelineEntry[]` sorted by numeric timestamp:

| Field       | Type                                           | Description                    |
| ----------- | ---------------------------------------------- | ------------------------------ |
| `timestamp` | `number`                                       | Source timestamp in ms         |
| `type`      | `'step' \| 'screenshot' \| 'dom' \| 'network'` | Event category                 |
| `data`      | (typed union)                                  | Payload — cast based on `type` |

Steps are flattened (all nesting levels). Screenshots are `ScreenshotMetadata` (no `savedPath` — no disk writes). Network timestamps are epoch milliseconds; the other events retain their trace clock. For step-to-request timing, use the links in `digest` rather than comparing these clocks.

### `TraceSummary`

The bundle returned by `getSummary()` and `getFailedTestSummaries()`:

| Field                | Type                                                         | Description                                                                                                                                                                                                                                                          |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `testTitle`          | `string \| null`                                             | Full unique title from `context-options` (spec path + describe + test name). Use for display. `null` for pure API traces.                                                                                                                                            |
| `title`              | `string`                                                     | Root `test.step()` title (failing step or longest non-hook step)                                                                                                                                                                                                     |
| `status`             | `'passed' \| 'failed'`                                       | Test pass/fail from trace data                                                                                                                                                                                                                                       |
| `outcome`            | `'expected' \| 'unexpected' \| 'flaky' \| 'skipped' \| null` | Authoritative outcome from `report.json`. Populated when `reportMetadata` is passed to `getSummary()` or automatically by `getFailedTestSummaries()`. `null` when `reportMetadata` is `null` or trace SHA1 not found.                                                |
| `durationMs`         | `number \| null`                                             | Duration of the main root step                                                                                                                                                                                                                                       |
| `error`              | `TraceError \| null`                                         | Top-level error, or `null` if passed                                                                                                                                                                                                                                 |
| `topLevelSteps`      | `TestStep[]`                                                 | Non-hook root steps (the visible `test.step()` blocks), each with `.children`                                                                                                                                                                                        |
| `slowestSteps`       | `TestStep[]`                                                 | Top 5 slowest steps across the full step tree                                                                                                                                                                                                                        |
| `networkCalls`       | `NetworkEntry[]`                                             | All HTTP calls (`source: 'api'` = Node.js `APIRequestContext`; `source: 'browser'` = XHR / fetch / navigation)                                                                                                                                                       |
| `issues`             | `TraceIssue[]`                                               | Step failures, page errors, and trace-level issues for the trace                                                                                                                                                                                                     |
| `actionDiagnostics`  | `ActionDiagnosticSummary[]`                                  | Aggregated request and issue counts grouped by related browser action                                                                                                                                                                                                |
| `failureDomSnapshot` | `FailureDomSnapshotRef \| null`                              | Lightweight metadata reference (callId, phases, timestamp, frameUrl) to the DOM snapshot closest to the failure. Use `getDomSnapshots()` or the `dom` CLI command with `--near <callId>` to retrieve full HTML. `null` for passed traces or when no snapshots exist. |

### `writeFailureDigests(reportDataDir, outputDir, options?)`

Writes the same per-attempt evidence folders and returns the same manifest as the `failures` CLI command. Options include `excludeSkipped` and `workers` (1–5, default 4).

### `writeTraceDigest(ctx, outputDir, options?)`

Writes the same single-attempt digest as the `digest` CLI command. Pass a `TraceContext` from `prepareTraceDir()` and optional `reportMetadata`. The returned manifest locates the step tree at `<runDir>/<folder>/digest.json`.

### `getResourceBuffer(ctx, reference)`

Low-level helper. Resolves either a legacy bare resource name from `resources/` or a current trace-relative `file` / `_file` path. Paths are constrained to the trace root. Returns `null` if not found.

### `buildReportTraceMaps(meta)`

Builds SHA1-keyed lookup maps from parsed `ReportMetadata`. Returns `ReportTraceMaps` with:

- `outcomeByTraceSha1` — maps trace SHA1 to test outcome (`'expected'` | `'unexpected'` | `'flaky'` | `'skipped'`)
- `testIdByTraceSha1` — maps trace SHA1 to test ID
- `retryByTraceSha1` — maps trace SHA1 to its zero-based result index

Pre-build the maps and pass them to `getSummary()` via `reportTraceMaps` when calling it in a loop to avoid redundant work.

### `getReportMetadata(reportDir)`

Parses the `report.json` embedded inside a Playwright HTML report's `index.html`. Returns `ReportMetadata` with test outcomes, stats, and file summaries — or `null` if `index.html` is not found. Accepts either the report root directory or the `data/` subdirectory.

### `findTraces(reportDir, grep, options?)`

Searches a Playwright HTML report for tests matching a name pattern and returns trace paths for every matching result, including all retries.

- `grep` is a literal, case-insensitive substring matched against the report's title path and test name, joined with ` > `. The spec filename is returned separately in `file`; it is not automatically included in the search.
- `options.outcome` optionally filters by test outcome: `'expected'`, `'unexpected'`, `'flaky'`, or `'skipped'`.

Returns `FoundTrace[]` where each entry includes:

| Field         | Type     | Description                              |
| ------------- | -------- | ---------------------------------------- |
| `testTitle`   | `string` | Report title path plus test name         |
| `testId`      | `string` | Unique test identifier                   |
| `projectName` | `string` | Playwright project name                  |
| `file`        | `string` | Test file path                           |
| `outcome`     | `string` | Test-level outcome from `report.json`    |
| `resultIndex` | `number` | Zero-based retry index                   |
| `traceSha1`   | `string` | Trace directory name                     |
| `tracePath`   | `string` | Absolute path to the trace in `data/`    |

### `readNdjson<T>(filePath)`

Low-level async generator that streams an NDJSON file line by line. Blank lines are ignored; malformed JSON throws `NdjsonParseError` with the file path and one-based line number.

## License

MIT
