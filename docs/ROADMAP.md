# Step-by-step implementation gates

One phase at a time unless user approves range. V2 path deliberately tests context/MCP value early, before investing in polished UI or database catalog.

| Phase | Build | Mandatory gate |
|---|---|---|
| 0 | Bootstrap, compatibility spikes, reference repo and baseline | Pinned stack, standalone Next fixture, MCP handshake spike, source mapping feasibility, baseline tasks |
| 1 | Workspace, versioned node contracts and index | Git-aware source index; declared vs inferred edges, stale recovery and scoped lookup |
| 2 | Context engine and MCP vertical slice | External agent discovers tools; solves seeded node bug with targeted context; baseline measured |
| 3 | Live preview and UI inspector | Real clicked element maps to expected source; mobile/keyboard; stale and unsupported states |
| 4 | Visual blueprint graph | Architecture and workflow views; source links, typed declared edges and drift; no fake execution |
| 5 | Safe task handoff and patch workflow | Scoped task context, reviewable diff, stale conflict, native edits re-index, tests |
| 6 | Runtime tracing and debugger | Redacted failure trace and impact context, upstream issue fixed, no live mutation replay |
| 7 | Cross-agent client support | Same tools verified with Codex, Claude Code and Antigravity where available; matrix |
| 8 | Multi-database operation nodes | Postgres, SQLite and MongoDB tested with native source/connection policies |
| 9 | Portability, extensibility and release pilot | Reference repo/ZIP independently runnable, module SDK, measured benchmark, security and usability |

Detailed tasks in docs/phases. Every gate also requires lint/typecheck/unit and relevant integrations, status ledger, actual command results, known limits. Mandatory unavailable test => mark blocked/partial, not pass. Release market claim depends on benchmark; do not build marketplace or full visual editor afterwards unless user revises scope.
