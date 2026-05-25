# Algorithm: Recovery Plan Deterministic Identity

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_plan_deterministic_identity.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-25T05:50:40Z |

## Visual Context

> Algorithm pages define deterministic platform-neutral behavior that downstream repos implement behind native adapters.

```mermaid
flowchart LR
  Input["Input contract"] --> Preconditions["Preconditions"]
  Preconditions --> Decision["Deterministic decision"]
  Decision --> Output["Output contract"]
  Decision --> Diagnostic["Diagnostic envelope"]
  Diagnostic --> Audit["Audit chain"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| What is deterministic? | Read the pseudocode branch table and preconditions. |
| What blocks unsafe behavior? | Look for blocked, ambiguous, policy, or precondition paths. |
| How is the decision reconstructable? | Trace diagnostic and audit requirements. |

---

## Source Content

# Recovery Plan Deterministic Identity

```text
FUNCTION recovery_plan_hash(plan_without_runtime_fields) -> SHA256_HEX
  semantic_plan = remove fields [createdAt, runtimeEventID, timestamps]
  canonical = canonicalize_json(semantic_plan)
  RETURN sha256(canonical)
END FUNCTION
```

Plan identity is separate from runtime execution event identity.
