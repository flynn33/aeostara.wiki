# Algorithm: Mapping Failure Handling

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/mapping_failure_handling.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-16T05:31:38Z |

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

# Mapping Failure Handling

Ambiguous or blocked mapping must emit diagnostics and must not silently coerce state.

```text
FUNCTION mapping_failure_handling(status, coordinate, evidence) -> MappingResult
  diagnostic = DiagnosticEnvelope(kind=MAPPING, severity=ERROR, ruleReferences=[ASH-STATE-VALIDITY-001])
  IF status == AMBIGUOUS:
    ambiguity = MappingAmbiguity(coordinate, evidence, diagnostic)
    RETURN MappingResult(status=AMBIGUOUS, ambiguities=[ambiguity], diagnosticReferences=[diagnostic.ref])
  IF status IN [BLOCKED, FAILED]:
    RETURN MappingResult(status=status, diagnosticReferences=[diagnostic.ref])
END FUNCTION
```
