# Contract: Recoverystep

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RecoveryStep.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RecoveryStep",
  "description": "Single platform-neutral recovery step.",
  "type": "object",
  "properties": {
    "stepID": {
      "type": "string"
    },
    "stepType": {
      "type": "string",
      "enum": [
        "NORMALIZE_STATE",
        "APPLY_CORRECTION",
        "SELECT_FALLBACK",
        "ENTER_CONTAINMENT",
        "ENTER_SAFE_HALT",
        "ROLLBACK",
        "VERIFY",
        "ESCALATE"
      ]
    },
    "description": {
      "type": "string"
    },
    "jsonMutationOperations": {
      "type": "array",
      "items": {
        "$ref": "JsonMutationOperation.schema.json"
      },
      "minItems": 0
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "stepID",
    "stepType",
    "description",
    "jsonMutationOperations",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
