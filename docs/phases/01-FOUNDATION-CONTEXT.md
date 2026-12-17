# Phases 0, 1, 2 — validate core before visual polish

## Phase 0: bootstrap/spikes
- Inspect repo; initialize minimal pnpm/strict TS/Next.js workspace, lock versions, CI, lint/test/typecheck and README. Avoid empty package sprawl.
- Create standalone task app fixture: list/filter/form UI, typed task service, safe local in-memory/test DB initially, deterministic seed, known bugs on separate test fixtures. Do not label mocked DB/auth real. Ensure normal build/start without Studio.
- Prove TS symbol/import resolution on alias/barrel and dirty path. Spike source JSX mapping on chosen Next bundler + HMR; document unsupported strategy and fallback explicit markers. Spike React Flow render only when needed. Verify MCP SDK connects to one real client or document unavailable client and protocol-only spike.
- Set baseline benchmark task set and harness. Choose index storage, watcher, trusted repo execution policy and local stdio path. Record licensing and versions.
Gate: reproducible repo setup, exact commands, standalone build, compatible source-map candidate or documented explicit opt-in fallback, protocol handshake and baseline harness. No actual agent configured? Mark that client verification pending; do not claim real handshake.

## Phase 1: workspace/node contracts/source index
- Attach approved Git root and inspect branch/HEAD/dirty file hashes, prevent traversal/symlink/secret reads, local config storage; create workspace view CLI or minimal UI. Versioned manifest schema, migration fixtures and stable node IDs.
- TS index source definitions/symbols/imports/calls, resolve contract refs conservatively. Declared vs inferred edge evidence and drift states. Source references exact locator/range/hash. Test rename/update and stale revision, ignored files. Derived cache separate from repo, watcher updates reverse refs; branch switch full invalidation.
- Add CLI init/index/doctor/get node/overview; no hidden mutation beyond explicit init. Populate 8–12 meaningful task app node manifests; do not manually label every JSX helper.
Gate: actual fixture index valid with source location; stale manifest/source edits surfaced, runtime unknowns clearly identified; unsafe path reads fail; changed file re-index without whole repo if possible.

## Phase 2: context + MCP first product slice
- Implement bounded overview/search/node context, source excerpt, dependencies, impact and diagnostics with snapshot IDs, typed error contracts. Ranking, dedup, pagination, secret policy and limits. Add MCP stdio server and config examples, logs stderr, integration test tool discovery/calls. No write tools yet.
- Hand real external agent compact task instruction + registered MCP from same repo. Agent uses native tools to fix seeded node bug; index detects and updates. Collect actual diffs/test evidence and baseline normal-agent run in clean worktree. Compare time/tokens when exposed; fallback estimate clearly marked.
- Document local and Codespaces setup for first validated client; universal copy-context fallback. Provide simple selection by node ID before UI Inspector.
Gate: targeted node context relates to actual files/tests; correct fix with full regression test, stale/unauthorized read fails, real client validated if available. Product checkpoint: evaluate whether context reduces friction; if baseline wins, refine before phase 3. Do not claim savings from packet size alone.
