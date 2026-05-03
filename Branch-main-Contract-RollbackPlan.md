# Contract: Rollbackplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RollbackPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RollbackPlan",
  "description": "Rollback plan linked to backup and verification failure.",
  "type": "object",
  "properties": {
    "rollbackPlanID": {
      "type": "string"
    },
    "backupRecordID": {
      "type": "string"
    },
    "triggerVerificationResultID": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "rollbackPlanID",
    "backupRecordID",
    "triggerVerificationResultID",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
