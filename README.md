# Bragwave Studio — source-first AI engineering studio (V2 agent kit)
This specification replaces the original drag-and-drop app builder concept. It is a new documentation pack, not implemented software. Do not merge the old roadmap into this one without reviewing conflicts.

## Goal
Build an agent-independent visual software engineering environment for Next.js/TypeScript projects. Humans inspect real UI, understand explicit node responsibilities and workflows, locate bugs and review changes. Codex, Claude Code, Google Antigravity and other authorized MCP-capable agents use shared project intelligence, scoped context and native coding tools. Ordinary source code and Git remain authoritative. No proprietary runtime required to deploy the application.

## Start
1. Extract into the root of a new Studio implementation repository. Review files before copying into an existing repo.
2. Give a coding agent MASTER-PROMPT.md. It reads AGENTS.md, docs/PRODUCT.md, docs/ARCHITECTURE.md, docs/NODE-SPEC.md, docs/CONTEXT-INDEX.md, docs/MCP-AGENTS.md, docs/UI-INSPECTOR.md, docs/SECURITY.md, docs/DATABASE-ADAPTERS.md, docs/TEST-BENCHMARK.md and ROADMAP.md.
3. Implement the next approved phase only, maintaining docs/STATUS.md; record actual test evidence.
4. In a new session, read the repo instructions and status, reconcile changes, continue the approved phase.
5. The agent-config-examples directory is illustrative installation configuration for the future Studio MCP server. No MCP server is implemented by this kit.

## Essential pivot
- DELETE from product scope: Puck, drag/drop canvas, visual CSS editor, visual-to-JSX application compiler, hundreds of math/function nodes, mandatory platform hosting, proprietary workflow runtime.
- KEEP: visual live preview selection; typed responsibility-level nodes; explicit workflow edges; source mapping; contextual retrieval; runtime traces; targeted fixes; test/impact analysis; normal Next.js output; multi-database adapters.
- ADD: generic MCP protocol, client configuration for three independent agents, git-aware indexing, safe patch proposal, source/graph consistency, benchmark against ordinary AI coding.
- Start with a controlled typed Next.js fixture and one agent. The long-term goal is support for all three; do not claim parity before testing.

A Next.js source repository (or downloaded ZIP of that repository) is the deliverable to app developers. There is no separate application generation runtime to export. Studio itself remains a developer-only tool.
