# Prove that the product helps rather than adds friction

## Engineering QA
- Unit: manifest schema/migrations, ID stability, type contract checks, edge provenance, context budgeting/redaction, root confinement, revision invalidation, patch parsing and conflict detection.
- Index integration: aliases/barrels/import vs call, dynamic unresolved, shared node, rename/dirty branch, watch rebuild, ignored secrets, stale range and test impact.
- MCP protocol: discovery, each schema, error handling, pagination, stale snapshot, auth scopes, cancellation, limits; no hidden stdout logs for stdio. Real client matrix separate from SDK simulation.
- Browser: start preview, choose element desktop/touch/keyboard, exact source mapping, HMR/revision mismatch, unsupported wrapper state, graph navigation, trace inspect, copy task, diff view, error states, mobile clipping. No dummy success buttons.
- Security: path traversal, symlink/dirty tree, wrong origin messages, stale patch, prompt-injection content treated as data, secret leakage, unauth access, trace redaction, dev inspector absent from production app; hosted isolation if offered.
- Portability: reference repo/approved ZIP builds and starts clean with no Studio server/module in production, dependencies pinned. DB tests against disposable instances, ownership checks.
- Suggested scripts verify actual package manager during phase 0: lint, typecheck, test, test:integration, test:e2e, test:reference-build, benchmark. CI runs frozen install; skipped tests cannot be marked pass.

## Product benchmark — required before broad release
Compare same agent+model+effort settings if practical, same frozen initial repo state and task descriptions, with ordinary native repository tools versus Studio MCP/local context tools. No artificially huge full-codebase prompt for baseline: allow agent's normal file search, symbol tools, tests and project instructions. Use independent clean worktrees, reset task baseline, avoid cached solution contamination; randomize order or use paired runs. Record cache state, environment, client version, elapsed and actual usage when available. Keep provider-specific usage limitations visible; do not infer real token bill from context packet alone.

### Seed at least 6 representative tasks
1. One UI component style/local behavior fix using preview.
2. State bug or incorrect filter in a shared React component.
3. Server-side validation/authorization regression with upstream dependency.
4. DB error in a downstream node whose root cause is elsewhere (read-only/mock/disposable fixture).
5. Breaking contract change affecting two consumers and tests.
6. Feature addition requiring new function + manifest + workflow, with source ownership.
Vary simple vs cross-cutting tasks; do not tune system only for easy local bugs. Add human editing effort: manifest authoring/sync repairs, onboarding, setup, context calls/retries and review time.

### Metrics per run
- Task ID, agent/client/version, mode baseline/studio, model/settings if known, repo hash, test harness version.
- Correctness: hidden regression checks plus human review, whether task fully solved; no success if unrelated behavior broken.
- Actual input/output/cache/reasoning tokens/cost when client exposes them; unavailable = unknown. Estimated MCP packet size separate, not a substitute. Include tool schema overhead, conversation history/retries and context expansions where measured.
- End-to-end wall time (start to verified fix), human active time, prompt count, tool calls, files read/changed, patch size, time in setup/index/update.
- False mapping/graph warnings, stale recovery, failed attempts, data leaking, flaky runs.
Compare medians and paired differences, report sample sizes/range and unsuccessful runs separately, don't cherry pick. Small pilot is directional, not proof of market demand.

## Proposed go/no-go target (a hypothesis, not promised savings)
In initial 6+ paired tasks: correctness at least comparable, meaningful reduction in median input tokens or debugging time on targeted maintenance, no material increase in human maintenance overhead. Provisional target 20% median input or time reduction with no correctness regression; tune based on evidence. If token counters unavailable focus on end-to-end time, bounded packet sizes and correctness, explicitly not a measured cost saving. Then pilot with 10–20 developers, observe repeat use and willingness to pay. Stop broad features if native agent workflow wins consistently; refine smallest useful context/debugging capability.
