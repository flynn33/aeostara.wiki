# Product Boundaries

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/architecture/product_boundaries.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-17T05:16:09Z |

---

## Source Content

# Aeostara Product Boundaries

## Product Boundary

Aeostara is a downstream ASH-based healing product specification. It orchestrates product-side execution mechanics while inheriting semantic meaning from ASH.

## Upstream vs Downstream Boundary

### ASH Upstream Authority

ASH governs:

- State-space semantics
- State-validity diagnostics
- System-state classification
- Recoverability semantics
- Recovery/fallback semantics
- Containment and safe-failure semantics
- Diagnostic schema and rule taxonomy

### Aeostara Downstream Scope

Aeostara governs:

- Observation ingestion and runtime/context extraction
- Mapping and normalization of product state into ASH-evaluable input
- Policy-gated execution orchestration
- Backup/rollback/verification/audit mechanics
- Platform adapter contracts for deterministic execution

## Non-Negotiable Rules

1. Aeostara must not redefine ASH semantic classes.
2. Aeostara must not elevate diff artifacts above ASH diagnostics.
3. Aeostara may preserve execution helpers only as subordinate mechanics.
4. Any ambiguity is resolved in favor of ASH definitions.
