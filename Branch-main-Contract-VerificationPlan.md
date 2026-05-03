# Contract: Verificationplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/VerificationPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "VerificationPlan",
  "description": "Checks generated before mutation.",
  "type": "object",
  "properties": {
    "verificationPlanID": {
      "type": "string"
    },
    "checks": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true
      },
      "minItems": 1
    },
    "expectedSemanticState": {
      "$ref": "AshState.schema.json"
    },
    "generatedBeforeMutation": {
      "type": "boolean"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "verificationPlanID",
    "checks",
    "expectedSemanticState",
    "generatedBeforeMutation",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
