# Algorithm: Diagnostic Chain Integrity

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/diagnostic_chain_integrity.pseudo.md` |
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

# Diagnostic Chain Integrity

```text
FUNCTION validate_diagnostic_chain(chain) -> Result
  REQUIRE chain.diagnostics is non-empty
  REQUIRE first diagnostic diagnosticID == chain.rootDiagnosticID
  FOR diagnostic IN chain.diagnostics:
    REQUIRE diagnostic.chainRootReference == chain.rootDiagnosticID
    REQUIRE diagnostic.ruleReferences not empty
    IF diagnostic.diagnosticID == chain.rootDiagnosticID:
      REQUIRE diagnostic.parentDiagnosticID == null
    ELSE:
      REQUIRE diagnostic.parentDiagnosticID references an earlier diagnostic
END FUNCTION
```
