# Contract: Rollbackplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RollbackPlan.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-27T05:31:23Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RollbackPlan",
  "description": "Deterministic rollback plan used when execution verification fails or policy requires rollback.",
  "type": "object",
  "properties": {
    "rollbackPlanID": {
      "type": "string"
    },
    "recoveryPlanID": {
      "type": "string"
    },
    "backupReference": {
      "type": "string"
    },
    "restoreTargets": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1
    },
    "rollbackReason": {
      "type": "string"
    },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["rollbackPlanID", "recoveryPlanID", "backupReference", "restoreTargets", "rollbackReason", "createdAt"],
  "additionalProperties": false
}
```
