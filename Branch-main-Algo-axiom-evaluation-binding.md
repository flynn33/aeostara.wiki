# Algorithm: Axiom Evaluation Binding

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/axiom_evaluation_binding.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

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
