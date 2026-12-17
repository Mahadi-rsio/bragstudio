# Implementation ledger
Specification only; no Studio code written, no MCP server implemented, no client validated. First approved scope when master prompt is used: Phase 0 only.

| Phase | Status | Evidence |
|---|---|---|
| 0 Bootstrap | Not started | — |
| 1 Node/index | Not started | — |
| 2 Context/MCP | Not started | — |
| 3 UI inspector | Not started | — |
| 4 Blueprint | Not started | — |
| 5 Patches | Not started | — |
| 6 Trace | Not started | — |
| 7 Clients | Not started | — |
| 8 DB | Not started | — |
| 9 Release | Not started | — |

## Initial decisions (proposed)
D1 Source/Git authority; explicit manifest vs inferred/observed graph.
D2 No traditional UI builder or full graph compiler; development-only selector.
D3 MCP read-only first, external provider agents; no own model service.
D4 Local/Codespaces workspace, optional secured HTTP transport after stdio.
D5 Postgres + SQLite + Mongo first adapters, MySQL/Redis later.
D6 Benchmark ahead of expansion; token savings hypothesis, not guarantee.
D7 Single writer; explicit patch review; later parallel worktrees only after validation.

## Completion template
Phase, date, commit/current dirty state:
Approved scope and changes:
Files/packages:
Commands and exit codes:
Fixture/real client versions and results:
Benchmark metrics / unavailable values:
Security and source mapping evidence:
Known limitations, failures and unrun gates:
Decision/migration:
Phase result PASS / PARTIAL / BLOCKED:
Next phase request:
