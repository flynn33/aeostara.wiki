# Contract: Recoveryplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RecoveryPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RecoveryPlan",
  "description": "Recoverability-driven plan with no executable NO_OP step.",
  "type": "object",
  "properties": {
    "recoveryPlanID": {
      "type": "string"
    },
    "planDisposition": {
      "type": "string",
      "enum": [
        "NO_ACTION",
        "MUTATION_REQUIRED",
        "ESCALATION_REQUIRED",
        "TERMINAL"
      ]
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    },
    "stateClass": {
      "$ref": "SystemStateClass.schema.json"
    },
    "recoveryCategory": {
      "$ref": "RecoveryCategory.schema.json"
    },
    "requiresPolicyGate": {
      "type": "boolean"
    },
    "requiresBackup": {
      "type": "boolean"
    },
    "recoverySteps": {
      "type": "array",
      "items": {
        "$ref": "RecoveryStep.schema.json"
      },
      "minItems": 0
    },
    "planHash": {
      "type": "string"
    },
    "createdAt": {
      "type": "string"
    }
  },
  "required": [
    "recoveryPlanID",
    "planDisposition",
    "diagnosticReference",
    "stateClass",
    "recoveryCategory",
    "requiresPolicyGate",
    "requiresBackup",
    "recoverySteps",
    "planHash",
    "createdAt"
  ],
  "additionalProperties": false
}
```
