# Contract: Repairaction

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RepairAction.schema.json` |
| Commit | `194c181637a9` |
| Synced (UTC) | 2026-05-03T12:20:35Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairActionActuatorStep",
  "description": "Authoritative downstream actuator mutation contract built under the ASH Pattern System. It realizes actuator steps selected by a RecoveryPlan.",
  "x-ash-role": "authoritative-downstream-actuator-step",
  "x-upstream-contract": "RecoveryPlan.schema.json",
  "type": "object",
  "properties": {
    "recoveryStepID": {
      "type": "string"
    },
    "keyPath": {
      "type": "string"
    },
    "actionType": {
      "type": "string",
      "enum": ["Set", "Add", "Remove"]
    },
    "fromValue": {},
    "toValue": {},
    "rationale": {
      "type": "string"
    }
  },
  "required": ["recoveryStepID", "keyPath", "actionType", "rationale"],
  "additionalProperties": false
}
```
