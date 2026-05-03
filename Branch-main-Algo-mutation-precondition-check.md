# Algorithm: Mutation Precondition Check

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/mutation_precondition_check.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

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
