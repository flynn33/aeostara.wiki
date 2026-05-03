# Contract: Transitiondefinition

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/TransitionDefinition.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "TransitionDefinition",
  "description": "Transition registry entry.",
  "type": "object",
  "properties": {
    "transitionID": {
      "type": "string"
    },
    "codewordReference": {
      "type": "string"
    },
    "preconditions": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1
    },
    "diagnosticRules": {
      "type": "array",
      "items": {
        "$ref": "RuleReference.schema.json"
      },
      "minItems": 1
    }
  },
  "required": [
    "transitionID",
    "codewordReference",
    "preconditions",
    "diagnosticRules"
  ],
  "additionalProperties": false
}
```
