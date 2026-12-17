# Architecture and technology

## Candidate stack (verify during phase 0)
Node LTS, pnpm workspace, strict TS, Next.js App Router/React, Tailwind/shadcn/ui, React Flow, Zustand only for Studio transient UI, Zod schemas, TS compiler/project service or ts-morph for indexing/refactoring, development instrumentation via a verified Babel/SWC/other Next-compatible transform, Monaco or plain accessible code viewer, chokidar or supported FS watcher, SQLite for disposable derived index, MCP SDK, Git CLI with argument arrays, OpenTelemetry or lightweight scoped trace hooks, Vitest, Playwright. No Puck. Pin actual dependencies after spike; do not promise Next bundler plugin compatibility prior to test.

## Package plan
```
apps/studio/           Next.js UI and authenticated local workspace API
apps/cli/              init, index, doctor, context, serve, mcp
packages/contracts/   schemas, stable IDs, diagnostics, versions
packages/node-core/   manifest validation, workflow/graph semantic checks
packages/source-index/ TS symbols/imports, source hashes, incremental snapshots
packages/context/     bounded bundle retrieval and ranking
packages/mcp-server/  stdio/HTTP adapters, tool authorization
packages/inspector/   dev-only instrumentation and isolated preview protocol
packages/trace/       redacted trace storage, node association
packages/patch/       revision-aware diff/proposal, safe validation
packages/db-adapters/ registry and provider-specific descriptors
packages/fixtures/    seeded project and test data
examples/task-app/    standalone reference Next.js application
docs/
```
Start minimal (contracts, source-index, context, MCP, one app); split packages as implementations justify. Contracts are pure TS; graph and context consume contracts; no UI dependency in index/MCP. Only local server/CLI has filesystem access. Preview instrumentation in developer app only. Production code is ordinary React/TS; optional explicitly exported app helpers must be source or standard public dependencies, not Studio servers.

## Data ownership and execution
User Git repo: source, node manifests, declared workflow specs, per-project policy (no credentials). Derived cache: ignored .bragwave/cache or dedicated OS cache, index content hashes and diagnostic snapshot, ignored local sessions/traces. Do not commit local tokens, trace payloads, environment values or private runtime logs.
Separate Studio service, preview app process and external agent client. The external agent performs AI inference via its own supported subscription/API. Studio does not scrape client UI, impersonate subscription access or call private vendor endpoints. Use copyable task context as universal fallback. In hosted setups do not assume local agent filesystem equals remote repo.

## End-to-end flow
1. Attach authorized repo root and selected revision/working tree snapshot.
2. Index source + manifest, parse import/symbol relationships, generate inferred edges with provenance/confidence.
3. Developer select UI element or graph node. Resolve stable ID to latest source range, verify content hash.
4. Create task context id bound to workspace, node, snapshot, request and permissions.
5. Agent connects via standard MCP, calls overview then targeted context, fetches more dependencies only as justified.
6. Agent edits native working tree or proposes unified diff via controlled tool. Single writer for a task, explicit user approval for Studio-applied patch; native agent's own permissions remain its responsibility.
7. Watcher/index invalidates affected files, tests and traces. Validate contract graph, run allowlisted test tasks, present Git diff and result. Never silently stage/push.
8. Export/download Git-tracked application plus approved untracked source when explicitly selected; exclude .bragwave cache, secrets, debug traces, node_modules, Studio runtime; include README, lockfile, env names, migrations.

## Environment
Local-first. CLI and Studio supported on regular developer OS and GitHub Codespaces. Studio UI separate from preview app origins; forwarded codespace ports private by default. Remote access authenticated, avoid relying on localhost from external remote agent. Mobile inspector layout: bottom/drawer UI, touch selection, simple graph zoom/pan and list fallback. Do not require desktop extension.
