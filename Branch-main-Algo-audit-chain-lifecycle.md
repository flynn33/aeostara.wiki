# Algorithm: Audit Chain Lifecycle

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/audit_chain_lifecycle.pseudo.md` |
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

# Audit Chain Lifecycle

```text
FUNCTION append_audit_event(chain, event_type, diagnostic_reference, details) -> AuditChain
  REQUIRE diagnostic_reference.chainRootReference exists
  event.eventSequence = previous max sequence + 1
  event.diagnosticReference = diagnostic_reference
  append event
  RETURN chain
END FUNCTION
```

No lifecycle phase may complete without an audit event linked to the diagnostic chain.
