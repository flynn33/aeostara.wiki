# Algorithm: Json Canonicalization

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/json_canonicalization.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-23T05:34:00Z |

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

# JSON Canonicalization

Canonicalization creates stable semantic evidence and hashes. It does not classify state by itself.

```text
FUNCTION canonicalize_json(value) -> bytes
  IF value is object:
    emit "{"
    FOR key IN keys(value) sorted by UTF-8 code unit order:
      emit canonicalize_string(key)
      emit ":"
      emit canonicalize_json(value[key])
      emit comma between entries only
    emit "}"
  ELSE IF value is array:
    emit elements in original array order
  ELSE IF value is string:
    emit canonical JSON string escaping
  ELSE IF value is number:
    emit canonical JSON number representation
  ELSE IF value is true, false, or null:
    emit lowercase JSON literal
END FUNCTION

FUNCTION canonical_hash(value) -> SHA256_HEX
  RETURN sha256(canonicalize_json(value))
END FUNCTION
```
