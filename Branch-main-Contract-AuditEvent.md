# Contract: Auditevent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AuditEvent.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AuditEvent",
  "description": "Audit event tied to diagnostic chain.",
  "type": "object",
  "properties": {
    "auditEventID": {
      "type": "string"
    },
    "eventSequence": {
      "type": "integer"
    },
    "eventType": {
      "type": "string",
      "enum": [
        "OBSERVE",
        "NORMALIZE",
        "PROJECT",
        "DIAGNOSE",
        "CLASSIFY",
        "PLAN",
        "POLICY_GATE",
        "BACKUP",
        "EXECUTE",
        "VERIFY",
        "ROLLBACK",
        "FALLBACK",
        "CONTAINMENT",
        "SAFE_HALT",
        "RESULT"
      ]
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    },
    "occurredAt": {
      "type": "string"
    },
    "details": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "required": [
    "auditEventID",
    "eventSequence",
    "eventType",
    "diagnosticReference",
    "occurredAt",
    "details"
  ],
  "additionalProperties": false
}
```
