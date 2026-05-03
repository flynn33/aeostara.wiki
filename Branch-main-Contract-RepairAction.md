# Contract: Repairaction

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RepairAction.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairAction",
  "description": "Actuator projection subordinate to RecoveryStep.",
  "type": "object",
  "properties": {
    "repairActionID": {
      "type": "string"
    },
    "recoveryStep": {
      "$ref": "RecoveryStep.schema.json"
    },
    "actuatorParameters": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "required": [
    "repairActionID",
    "recoveryStep",
    "actuatorParameters"
  ],
  "additionalProperties": false
}
```
