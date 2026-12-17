# Phases 3, 4, 5 — real visual tooling and mutation review

## Phase 3: live UI inspector
- Launch/attach user-authorized Next dev process; no silent arbitrary repo execution. Separate preview origin and strict bridge. Show process/status, route navigation/reload, build failures and unsupported config.
- Implement verified development-only transform or explicit supported fixture markers, source index map, parent traversal and stable IDs. Click/touch/keyboard selection intercepts app only in selection mode. Resolve current build/hash; stale/ambiguous mapping diagnostics; source viewer and manifest linkage. Task instruction composer creates taskId and snapshot; copy or supported client handoff.
- App HMR and source maps refresh; production build absent of markers/bridge. Mobile drawers for Android inspection.
Gate: correct file/range for known component and repeated list, nested elements, HMR deletion, route and unsupported case; reject untrusted origin/tampered ID; app works in normal mode; code change visible and no production inspector code.

## Phase 4: blueprint/architecture inspector
- React Flow tree of modules, feature workflows and nodes; graph layout/filter/search, collapsible groups, details/contract/effects/runtime/source/tests, source links. Graph positions view only.
- Typed data/control/error handles for declared workflow subset; explicit metadata-only connections until later source patch. Different styles/legend for inferred and runtime evidence, drift. Validation for required input, incompatible resolved types, disconnected output, invalid refs, client→server direct access; unknown states visible.
- Developer edits node title/responsibility, relationships and manifests with proposed diff; delete node does not delete code automatically. AI can add manifest and source through native editor; refresh handles new graph.
Gate: blueprint shows real task app dependencies and workflow branches with explicit evidence; source edits reflected; invalid declared link blocked; graph moves don't change source/behavior. No claim that dynamic graph is complete.

## Phase 5: task workflow and controlled patches
- Task record selection/node, request, snapshot, allowed paths, context handles/status. User connects external client or copies task prompt. Do not build fake embedded AI conversation or undocumented client automation.
- Native agent changes detected, diff and changed nodes shown. Add propose_patch validation and approved apply with hash checks/permission/atomic recovery; restricted manifests updates. Separate proposals from applied revisions. Overlapping external changes block; preserve unrelated dirty files; user explicitly accepts.
- Add allowlisted node test command registry and impact-selected integration tests; timeout/cancellation/isolated trusted runner and proof of actual exit. CLI/Studio report validation status, tests and diff.
Gate: successful node patch proposal/approval, rejected stale or malicious patch, native file edit re-index, tests fail visibly then pass. A user can undo only Studio-applied own patch without clobber when hash matches. Full fixture still builds.
