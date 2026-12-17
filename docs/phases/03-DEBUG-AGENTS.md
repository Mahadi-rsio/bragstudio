# Phases 6, 7 — runtime context and interoperable agents

## Phase 6: debugging / tracing
- Instrument registered task-app nodes via opt-in dev/test wrapper, correlation IDs and source revisions; trace statuses/timing/errors, bounded redacted type summaries, parent/child evidence. No raw credentials/PII/body logs, retention/purge controls.
- Trace list and blueprint highlight, failed span source jump, context includes relevant upstream frames. Node tests and workflow tests; mock replay for pure or disposable paths. No production mutation retry.
- Seed multi-node bug where failure surfaces downstream but root cause upstream. External agent retrieves relevant context and expands intelligently. Compare ordinary native tools baseline.
Gate: one real trace path succeeds, one fails with correct upstream evidence, redaction tests, revision mismatch and cancellation; correct fix verified with regression and wider workflow tests. Production app not dependent on Studio tracing. No token savings claim without usage.

## Phase 7: three real external clients
- Confirm documented CLI/IDE configuration for installed versions of Codex, Claude Code and Antigravity; native agent remains executor, Studio provides universal MCP. Setup wizard/docs and examples, client handshake, diagnostics; project instructions reference common AGENTS.md.
- Run same registered MCP tools for overview/lookup/context/deps/error in all three where authorized and available; real fix task/test workflow and status. Record actual client version and permission limitations. Unsupported or unavailable clients explicitly unverified. No UI automation of external chat if unsupported.
- Optional authenticated Streamable HTTP for remote agents: strict ACL, HTTPS/private endpoint, request limits/session/cancellation, revocation, audit; validate no cross-workspace access. Test Codespaces private-forwarding use from browser/mobile. No public unauth MCP listener. Local stdio remains preferred.
- Multiple clients sequentially share same project; Task writer lock/stale hashes. Do not enable simultaneous editing by default; dedicated worktrees and merge review future.
Gate: local stdio protocol and available client matrix pass; remote security integration if offered. Evidence for all three required before marketing full multi-client support. If client inaccessible, deliver conditional config without pretending verification.
