# Contract: Repairplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RepairPlan.schema.json` |
| Commit | `194c181637a9` |
| Synced (UTC) | 2026-05-03T12:20:35Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairPlanActuatorProjection",
  "description": "Authoritative downstream actuator projection of a RecoveryPlan into deterministic repair mutations built under the ASH Pattern System.",
  "x-ash-role": "authoritative-downstream-actuator-plan",
  "x-upstream-contract": "RecoveryPlan.schema.json",
  "type": "object",
  "properties": {
    "planID": {
      "type": "string"
    },
    "recoveryPlanID": {
      "type": "string"
    },
    "actions": {
      "type": "array",
      "items": {
        "$ref": "RepairAction.schema.json"
      }
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    },
    "requiresBackup": {
      "type": "boolean"
    },
    "policyGateID": {
      "type": "string"
    }
  },
  "required": ["planID", "recoveryPlanID", "actions", "timestamp", "requiresBackup", "policyGateID"],
  "additionalProperties": false
}
```
