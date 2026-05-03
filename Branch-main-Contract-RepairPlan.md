# Contract: Repairplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RepairPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairPlan",
  "description": "Actuator projection subordinate to RecoveryPlan.",
  "type": "object",
  "properties": {
    "repairPlanID": {
      "type": "string"
    },
    "recoveryPlan": {
      "$ref": "RecoveryPlan.schema.json"
    },
    "repairActions": {
      "type": "array",
      "items": {
        "$ref": "RepairAction.schema.json"
      },
      "minItems": 0
    }
  },
  "required": [
    "repairPlanID",
    "recoveryPlan",
    "repairActions"
  ],
  "additionalProperties": false
}
```
