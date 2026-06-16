# Algorithm: Mutation Precondition Check

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/mutation_precondition_check.pseudo.md` |
| Commit | `5b2aac39fcf8` |
| Synced (UTC) | 2026-06-16T06:13:50Z |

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

# Mutation Precondition Check

No mutation may execute without a precondition check tied to diagnostics.

```text
FUNCTION check_mutation_precondition(document, operation) -> PreconditionResult
  current = resolve_pointer(document, operation.path.pointer)
  IF operation.op == "replace" OR operation.op == "remove":
    IF current.pointsToMissing:
      RETURN BLOCKED with DiagnosticEnvelope(kind=JSON_SEMANTICS)
  IF operation.preconditionHash does not match canonical_hash(current.value):
    RETURN BLOCKED with DiagnosticEnvelope(kind=JSON_SEMANTICS)
  IF operation.op == "add" AND parent pointer is missing:
    RETURN BLOCKED with DiagnosticEnvelope(kind=JSON_SEMANTICS)
  RETURN ALLOWED
END FUNCTION
```
