# Interface: Iauditsink

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/interfaces/IAuditSink.pseudo.md` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-30T05:32:27Z |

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
