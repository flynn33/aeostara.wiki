# Algorithm: Audit Chain Lifecycle

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/audit_chain_lifecycle.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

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
