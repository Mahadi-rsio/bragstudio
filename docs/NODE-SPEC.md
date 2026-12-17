# Responsibility nodes and blueprint contracts

A node describes a meaningful software unit with a stable ID: exported UI component, function, service/module, workflow, DB operation, API route or task. Do not turn each arithmetic operation into a node. A node can reference many files for a module but one primary symbol where applicable. Files themselves remain source of truth.

## Proposed manifest (JSON validated, version 1)
```json
{
  "schemaVersion": 1,
  "id": "tasks.create",
  "kind": "function",
  "title": "Create task",
  "responsibility": "Validate and insert a task owned by the authenticated user",
  "runtime": "server",
  "entry": {"path":"src/server/tasks/create.ts","symbol":"createTask"},
  "contract": {
    "input": {"ref":"src/types/tasks.ts#CreateTaskInput"},
    "output": {"ref":"src/types/tasks.ts#CreateTaskResult"}
  },
  "effects":["db:tasks:write"],
  "dependencies":[{"nodeId":"auth.requireSession","kind":"calls"}],
  "tests":[{"path":"test/tasks/create.test.ts","selector":"createTask"}],
  "permissions":{"dbConnections":["main"],"network":[]},
  "tags":["tasks","mutation"]
}
```
This example is a proposed interface, not executable code. Use discriminated manifest schemas by kind; paths relative to authorized root, no traversal or symlink escape. Resolve imported contract types statically where possible; unknown dynamic/generic type yields explicit unknown, never fake compatibility. Types do not enforce runtime security; Zod/server validation for untrusted values. IDs stable across source moves: update locator via explicit rename/refactor migration or validated exact symbol match. Do not reuse retired IDs.

## Evidence model
- Declared edge: manifest/blueprint author says A calls B, consumes output, triggers event, owns child or accesses resource. May be out of date.
- Static observed edge: indexer found import/reference/call evidence with source range/hash; distinguish import vs actual call, type-only imports, dynamic/unknown. Conservative analysis, not complete execution graph.
- Runtime observed edge: correlation from opted-in trace across instrumented functions; exists only for tested request paths.
- Compare declared with observed, mark drift (missing, unknown, stale revision, unexpected dependency). Never delete declarations based only on incomplete analysis. Label edges provenance and confidence.
- Runtime kind client/server/universal; enforce declared constraints in validators, detect obvious server-only imports into client tree, use actual Next build to verify boundaries. No direct client DB/secret nodes.
- Typed ports for declared workflow endpoints: distinguish data flow, execution/control, error and ownership. Structural TS compatibility where resolvable, versioned schema/runtime validation; unknown allowed in draft with warning. Cyclic call graph may be legitimate; reject arbitrary cycles only in constrained workflow composition subset. Represent explicit loops/recursion/async with subgraph or source reference; no graph interpreter.

## Blueprint projection
Architecture map (modules/routes/resources), feature map (auth/tasks/orders), workflow map (event→validation→server mutation→result/error), source drill-down. React Flow renders; positions and filters editor metadata only. User can declare/add connection, label evidence, assign responsibilities, open file, inspect tests, propose code change. Graph connect in MVP is metadata-only until authorized source patch implementation. Never show unimplemented edges as live execution. Reordering canvas must not alter runtime behavior.

Optional simple workflow scaffold in later phase: choose typed function nodes and explicit branches to generate ordinary TS wrapper function using AST/templates with declared imports and safe runtime boundary; user reviews diff. Full arbitrary graph compilation and reverse engineering are out of scope. AI writes ordinary code and manifests, not mandatory scaffolding DSL.

## Node lifecycle
Create proposed manifest with ID; validate locator, type references, effects and tests; index exact source hash and revision; approve mapping; run tests; observe runtime when available. Source moved/changed -> mark stale, reindex, infer stable locator only with strong evidence or ask for repair; changed contract -> impact list/path, test affected nodes. Delete manifest not code by default; mark missing source if file deleted. Keep review provenance in Git and local audit.
