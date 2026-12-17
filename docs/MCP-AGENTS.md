# Universal MCP and coding-agent integration

## Protocol
Single versioned MCP server with standard tool definitions and Zod I/O. Local stdio first (JSON-RPC only on stdout; logs stderr). Optionally Streamable HTTP on authenticated local/private service, HTTPS for real remote. Per-workspace authorization; bind requests to authorized root/session, never trust caller-supplied filesystem root. Validate tool arguments, limits, cancellation, error categories and timeouts. Server does not invoke provider LLM, consume proprietary agent tokens or impersonate external clients.

## Read tools (implement first)
| Tool | Inputs | Output |
|---|---|---|
| get_project_overview | workspaceId, budget | compact modules, routes, graph stats/status, snapshot |
| search_nodes | query, kind?, limit | IDs, responsibilities, source refs |
| get_selection | selectionId or taskId | selected UI/node locator, revision, ambiguity |
| get_node_context | nodeId, snapshotId?, budget | bounded packet (CONTEXT-INDEX) |
| get_source_excerpt | locatorId, range?, snapshotId | allowed snippet, hash |
| get_dependencies | nodeId, direction, depth, limit | declared/inferred/observed typed edges |
| analyze_impact | nodeId or changed paths, budget | callers, consumers, tests, uncertainty |
| get_execution_trace | traceId, nodeId?, limit | redacted frames, errors, revisions |
| get_diagnostics | filter, limit | index/manifest/contracts issues |
| get_change_status | taskId | file status/diff summary, validation |

Use explicit small JSON output schema, stable error code (STALE_SNAPSHOT, ACCESS_DENIED, NOT_FOUND, AMBIGUOUS, BUDGET_EXCEEDED, UNSUPPORTED), actionable next step. Never return arbitrary file read from untrusted path by default; locator IDs resolve within root. Do not register duplicate tools per node; keep tool schema concise.

## Controlled writes and tests (later)
- propose_patch: taskId, expected snapshot, unified diff, rationale; validate root-relative paths, allowed source locations, content hashes, size, conflicts, no binary/symlink/secret modifications. Create proposal, do not apply directly.
- apply_approved_patch: approved proposal ID, expected file hashes and user/session permission; atomic staging/review, no hidden commit; reject stale overlap. No bypass of Studio consent.
- register_node/update_node/propose_connection: validated manifest changes as reviewable patch, clarify metadata vs source changes.
- run_node_tests/verify_changes: select allowlisted command IDs, not arbitrary shell or test selectors from untrusted strings; run isolated/user-authorized dev runner with limits; stream bounded results and redacted logs. Tests can execute code; explicit permission/runner policy.
Native agent edits are allowed under its own permissions; Studio re-indexes and displays Git diff, not falsely claiming all changes were mediated by MCP. Never two independent writers for same task.

## Clients
- Codex: CLI/IDE MCP configuration. Read official docs at https://developers.openai.com/codex/mcp and https://developers.openai.com/learn/docs-mcp. Use AGENTS.md; local command or supported HTTP endpoint. Verify installed client config/version and tool discovery.
- Claude Code: project .mcp.json/local/user configuration or CLI mcp add. CLAUDE.md should point to shared AGENTS.md and relevant project instructions. Read https://code.claude.com/docs/en/mcp. Require project trust/consent per client.
- Antigravity: workspace MCP config .agents/mcp_config.json or global supported config; rules/AGENTS.md as documented. Read https://antigravity.google/docs/mcp/ and https://antigravity.google/docs/customization-discovery/. Verify installed product surface; use standard command/args or serverUrl for HTTP.
These references were selected from official documentation in the design discussion. Verify syntax on installed versions during implementation. Examples shipped separately describe the intended server executable, not an already installed product.

## Workflow and client launch
Studio creates task packet containing selection/node, user request, revision, suggested context tool. User copies compact instruction or invokes a documented, permitted client integration. No generic assumption that MCP can push a prompt, control a client's chat, read its token counters or make the agent run automatically. Prefer native client session; optional CLI launch only if documented and explicitly configured; no auto-sign-in, no subscription scraping. Acknowledgement of tool handshake ≠ active agent conversation. Show connected client when verified, otherwise instructions/status.

Remote/Codespaces: prefer agent running in same approved environment; remote agent needs private authenticated endpoint AND authorized repo access or reviewed patch handoff. Never expose stdio remotely. Use secrets via client-supported secure config, never git or example configs. Browser's localhost differs from remote workspace. Codespace port forwarding private by default; authenticate service independently.

## Acceptance matrix
For each real installed client: add server, discover tools, retrieve same fixture overview/context, handle stale snapshot/error, complete controlled patch/test workflow using native permissions, disconnect. Record client version, config surface, commands, results and limitations. If not available, protocol integration test can pass but label client unverified. No claim of all-three compatibility until verified independently.
