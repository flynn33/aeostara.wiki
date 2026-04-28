# Native Target Architecture

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/architecture/native_target_architecture.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-28T05:32:33Z |

---

## Source Content

# Native Target Architecture

## Architecture Layers

1. Upstream semantic authority (ASH)
2. Downstream conformance/orchestration (Aeostara)
3. Platform-native realization (Windows/macOS/iOS)

## Aeostara Layer Responsibilities

- Observe runtime/product state
- Normalize and map to ASH-aligned state representation
- Evaluate diagnostics/classification/recoverability using ASH semantics
- Build recovery plans with deterministic gating
- Execute and verify actuator steps with backup/rollback/audit
- Escalate via fallback, containment, and safe-halt pathways

## Platform Layer Responsibilities

- Implement adapters/services using native frameworks/toolchains
- Preserve deterministic behavior and interface contracts
- Provide platform-specific observability and operations integration

## Semantic Constraint

Platform differences may change implementation details but cannot change state-class meaning, recovery category semantics, or escalation rules.
