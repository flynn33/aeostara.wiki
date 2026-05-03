# Contract: Escalationdecision

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/EscalationDecision.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EscalationDecision",
  "description": "Monotonic escalation decision.",
  "type": "object",
  "properties": {
    "decisionID": {
      "type": "string"
    },
    "fromCategory": {
      "$ref": "RecoveryCategory.schema.json"
    },
    "toCategory": {
      "$ref": "RecoveryCategory.schema.json"
    },
    "reason": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "decisionID",
    "fromCategory",
    "toCategory",
    "reason",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
