# Interface: Iauditsink

[Back to Branch Overview](Branch-platform__slash__ios-Overview)

| Field | Value |
|---|---|
| Branch | `platform/ios` |
| Source | `specs/interfaces/IAuditSink.pseudo.md` |
| Commit | `0c931a7cbac3` |
| Synced (UTC) | 2026-04-25T05:04:44Z |

---

## Source Content

# IAuditSink Interface

Abstract audit trail interface for recording and retrieving healing events.

## Methods

### record(event)

Persist an audit event to the trail.

**Parameters:**
- `event` (AuditEvent) — the event to record

### getEvents() → List[AuditEvent]

Retrieve all recorded audit events.

**Returns:** list of AuditEvent — all events in the trail, in chronological order
