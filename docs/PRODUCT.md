# Product definition

## Persona and problem
Primary: developers using external coding agents on Next.js codebases; solo founders/freelancers maintaining apps. They need to understand AI-generated architecture, identify precise source behind UI failures, trace data and fix regressions without re-sending irrelevant code. Secondary: teams that value explicit responsibilities and traceability. Do not position as no-code. No claim that visual graphs are always easier than code.

## Product modes
- Workspace: attach existing local Git repository or create reviewed reference template; root selection, branch/revision/dirty state, status and validation. User can inspect file tree and diff, no hidden cloud sync.
- Live preview + UI inspector: actual app running on a separate origin, one-click selection of elements/component instances, breadcrumb, source range, props summary, associated event/node, error and stale mapping state. Side-panel change request drafts, send via supported integration or copy into external agent; do not display a fake "agent connected" chat.
- Blueprint: views by feature/module/workflow, collapsible nested nodes, explicit data/control connections, filtered inferred dependencies, source links, effects and contract badges, trace overlay, issue focus and impact highlighting. Canvas layout independent of source.
- Code and diff: inspect actual file (Monaco optional, lazy load), jump to source, inspect patch, accept/reject proposed edits, native agent edits appear after indexing. No two-way arbitrary AST redesign promise.
- Debug/trace: list test/local requests, redacted execution details, link failure to node and relevant call stack, correlated UI event where feasible, replay only safe mocks, no real payment/DB retry by default.
- Agents: configure MCP with clear local/remote setup per agent, test connection, read acknowledgments, task selection/context packet, permission settings, audit activity. External client executes AI request; Studio is not an LLM gateway.
- Data: named connections and typed query/operation nodes for PostgreSQL, SQLite, MongoDB; preview schema/collection models, safe test operation and generated source pattern. Multiple connections per project; MySQL/Redis after core.
- Testing: node-specific test IDs/coverage, contract check, affected tests, full check, report actual pass/fail/unknown. Show distinction between static validity and business correctness.

## MVP workflows
A: create reference Next app, click a button in live preview, obtain exact TSX range and handler node, create a scoped task packet, copy/send it to a configured agent, inspect resulting source diff.
B: agent creates typed node manifest + function and explicit workflow, graph shows source links. Manual source change causes stale index/manifest warning, refresh/reconcile without losing custom code.
C: seed a reproducible task list bug (e.g. completed filter wrong), capture redacted failure, agent requests compact context plus relevant tests, fixes source, reruns targeted and integration tests, developer confirms regression fixed.
D: source change occurs outside Studio, index incrementally updates; stale task/patch rejected rather than clobber.
E: source repository or ZIP runs with ordinary pnpm install/build/start without Studio, MCP, instrumentation in production or hosted account.

## Product guardrails
No traditional canvas/UI compiler, full low-code workflow interpreter, arbitrary code-to-graph reverse engineering, model provider billing, team cloud sync, automatic production deployment, new AI agent engine or marketplace in MVP. Developer can use normal coding workflow whenever faster. Do not require every helper to become a node. Graph describes meaningful feature boundaries only.

## Success metrics
Primary: median total input tokens and elapsed time for successful maintenance tasks vs normal agent baseline, with no regression in correctness. Secondary: context packet size, lookup latency, mapping correctness, first-pass test success, repeated voluntary usage and willingness to pay. A product failure is if the extra metadata/graph costs outweigh benefits. See TEST-BENCHMARK.md.
