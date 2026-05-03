# Algorithm: Safe Halt Semantics

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/safe_halt_semantics.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Safe Halt Semantics

```text
FUNCTION enter_safe_halt(trigger) -> SafeHaltDecision
  diagnostic = DiagnosticEnvelope(kind=SAFE_HALT, severity=CRITICAL)
  decision.terminal = true
  decision.blockedTransitions = ["*"]
  audit(decision)
  RETURN decision
END FUNCTION

FUNCTION attempt_transition_after_safe_halt(decision, transition) -> Result
  REQUIRE decision.terminal == true
  RETURN rejected with diagnostic; no state transition occurs
END FUNCTION
```
