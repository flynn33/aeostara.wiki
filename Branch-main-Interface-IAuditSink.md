# Interface: Iauditsink

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/interfaces/IAuditSink.pseudo.md` |
| Commit | `fb67d362b38d` |
| Synced (UTC) | 2026-05-03T11:56:06Z |

---

## Source Content

# IAuditSink Interface

Append-only audit sink for diagnosis/recovery/escalation lifecycle records.

## Methods

### record(event)

Persist a single `AuditEvent`.

### getEvents(chainRootReference) -> List[AuditEvent]

Return audit events linked to a specific diagnostic chain root.
