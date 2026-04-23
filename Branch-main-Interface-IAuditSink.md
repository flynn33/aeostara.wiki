# Interface: Iauditsink

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/interfaces/IAuditSink.pseudo.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-23T05:16:13Z |

---

## Source Content

# IAuditSink Interface

Append-only audit sink for diagnosis/recovery/escalation lifecycle records.

## Methods

### record(event)

Persist a single `AuditEvent`.

### getEvents(chainRootReference) -> List[AuditEvent]

Return audit events linked to a specific diagnostic chain root.
