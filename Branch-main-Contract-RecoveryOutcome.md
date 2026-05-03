# Contract: Recoveryoutcome

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RecoveryOutcome.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RecoveryOutcome",
  "description": "Outcome of plan execution and escalation branch.",
  "type": "object",
  "properties": {
    "outcomeID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "SUCCEEDED",
        "BLOCKED",
        "FAILED",
        "ESCALATED",
        "NO_ACTION"
      ]
    },
    "recoveryCategory": {
      "$ref": "RecoveryCategory.schema.json"
    },
    "escalationDecision": {
      "$ref": "EscalationDecision.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "outcomeID",
    "status",
    "recoveryCategory",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
