# Algorithm: Rule Id Validation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/rule_id_validation.pseudo.md` |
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

# Rule ID Validation

```text
FUNCTION validate_rule_reference(rule) -> Result
  REQUIRE rule.ruleID matches ^ASH-[A-Z]+-[A-Z]+-[0-9]{3}$
  REQUIRE rule.sourceReference points to the ASH baseline or Aeostara binding that consumes it
END FUNCTION
```
