# Algorithm: Axiom Evaluation Binding

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/axiom_evaluation_binding.pseudo.md` |
| Commit | `a8bea152e7f9` |
| Synced (UTC) | 2026-05-06T05:32:05Z |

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

# Axiom Evaluation Binding

```text
FUNCTION evaluate_axiom(axiom_id, evidence) -> AxiomDiagnostic
  result = deterministic_rule_evaluation(axiom_id, evidence)
  diagnostic = DiagnosticEnvelope(kind=STATE_VALIDITY, ruleReferences=[rule_for_axiom(axiom_id)])
  RETURN AxiomDiagnostic(axiom_id, diagnostic, result, evidence)
END FUNCTION
```
