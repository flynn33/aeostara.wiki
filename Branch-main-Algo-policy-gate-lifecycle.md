# Algorithm: Policy Gate Lifecycle

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/policy_gate_lifecycle.pseudo.md` |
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

# Policy Gate Lifecycle

```text
FUNCTION evaluate_policy_gate(plan, policy_bundle) -> PolicyDecision
  REQUIRE no mutation has occurred
  decision = deterministic_policy_rule_evaluation(plan, policy_bundle)
  IF any deny rule matches: RETURN BLOCK with diagnostics and audit
  IF any escalation rule matches: RETURN ESCALATE with diagnostics and audit
  RETURN ALLOW with diagnostics and audit
END FUNCTION
```
