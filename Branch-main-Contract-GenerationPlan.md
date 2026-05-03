# Contract: Generationplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/GenerationPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "GenerationPlan",
  "description": "Side-effect-free abstract generation plan.",
  "type": "object",
  "properties": {
    "planID": {
      "type": "string"
    },
    "planElements": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true
      },
      "minItems": 1
    },
    "semanticInputs": {
      "type": "object",
      "additionalProperties": true
    },
    "diagnosticReferences": {
      "type": "array",
      "items": {
        "$ref": "DiagnosticReference.schema.json"
      },
      "minItems": 1
    },
    "planHash": {
      "type": "string"
    }
  },
  "required": [
    "planID",
    "planElements",
    "semanticInputs",
    "diagnosticReferences",
    "planHash"
  ],
  "additionalProperties": false
}
```
