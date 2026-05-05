# Algorithm: Json Path

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/json_path.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-05T05:24:17Z |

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

# JSON Path - Superseded

This legacy dot-path helper is superseded by `json_pointer_operations.pseudo.md`.

Normative Aeostara JSON addressing uses JSON Pointer-compatible operations, preserves missing versus `null`, supports object keys containing dots, supports arrays, and requires mutation preconditions.
