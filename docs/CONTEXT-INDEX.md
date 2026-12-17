# Project intelligence and context retrieval

## Index
For each authorized Git root, record workspace ID, branch, HEAD, working-tree content hashes, index snapshot ID/time, supported TS configs, file path, symbol ID, source range, import/reference/call edges, manifest IDs/source locator, test selectors, diagnostics. HEAD alone does not capture dirty changes; snapshot includes relevant file hashes. Respect ignore rules plus explicit deny patterns (.env*, secrets, key files, node_modules, .git internals, build outputs, vendor binaries, logs). Do not index third-party full dependency source or arbitrary files outside project root. Distinguish non-project TS source, unresolved dynamic import and unsupported syntax. Bound source file size, total indexing time and graph traversal; expose partial status.

Initial index uses TypeScript compiler service or ts-morph; avoid executing tsconfig plugins, arbitrary imports or source. For large projects incremental file watch with debounce, content hash and reverse dependencies; invalidate changed symbols, type/contracts and dependent conclusions. On watcher overflow or branch switch re-scan; no sleeping on stale index. Cache derived data can be discarded/rebuilt, does not become source of truth.

## Retrieval strategy
1. Accept task text and authorized selected node/element, snapshot and requested budget. Resolve locator and exact source hash; reject stale selection or refresh with clear notice.
2. Return compact node summary, responsibility, runtime, input/output, redacted errors, manifest status, available test references, primary definition range and direct dependency summaries.
3. Retrieve only relevant implementation snippets (including necessary enclosing imports/types), stack frame and relevant test assertions. Rank explicit graph edges, failing trace, symbol references and task keywords. Include reverse callers/consumers only if relevant to change; unresolved/incomplete context stated.
4. Provide IDs/handles for further snippets, type definitions, upstream/downstream source, tests or trace events. Paginate everything; bounded depth and count; avoid recursive full-project dump.
5. On agent request context expansion, use explicit budget, allowlisted path and current revision. Deduplicate source slices by path/hash/range across a packet. Summarize safely from metadata; no required AI model for retrieval. Use token estimator or documented byte/character limit; actual agent usage may differ.
6. Include provenance/revision in every item. Return actual truncation notes, estimates, missing files and next suggested lookup, not unmarked omission. Never store secret data in context. Scrub detected credentials; acknowledge redaction cannot perfectly identify all sensitive text.

## Suggested response contract
```json
{
  "workspaceId":"w-demo",
  "snapshotId":"s-rev-123",
  "taskId":"t-42",
  "nodeId":"tasks.create",
  "status":"ready",
  "summary":{"responsibility":"Create owned task","runtime":"server"},
  "source":[{"path":"src/server/tasks.ts","symbol":"createTask","startLine":12,"endLine":38,"hash":"sha256:example","text":"..."}],
  "dependencies":[{"id":"auth.requireSession","kind":"declared-call","status":"observed","locator":"source-id"}],
  "tests":[{"path":"test/tasks.test.ts","selector":"reject unauthorized"}],
  "trace":{"id":"trace-1","errorCode":"DB_TIMEOUT","redacted":true},
  "budget":{"estimatedTokens":1800,"limit":3000,"truncated":false},
  "warnings":[]
}
```
Illustrative values only. Default overview budget target ~1,000 tokens, targeted packet ~3,000, caller-adjustable capped on server; tune by benchmark and actual models. Do not mistake MCP tool/schema overhead or agent history for zero tokens. Never claim fixed savings; normal coding agents already use scoped searches.

## Impact analysis
Given changed path/symbol/contract, traverse reverse references and declared edges, trace observed consumers, map tests. Output direct, transitive, possible/unknown impacts and reason/provenance. Tests selected conservatively: run relevant node tests, integration workflow, typecheck/build when signature or shared component changes. Unknown dynamic paths warrant broader tests. Do not claim absence of reported dependency means no risk.

## Evaluation
Use fixtures for symbol aliases, barrel exports, path aliases, overloads, dynamic imports, route/component instance ambiguity, stale dirty worktree, rename, branch switch, deleted node and cyclic dependency. Measure cold/warm index time and bounded retrieval. Verify no out-of-root or secret file reads. Test small context packet can lead to correct fix with token metrics from external agent when available; record fallback expansions and correctness, not only packet length.
