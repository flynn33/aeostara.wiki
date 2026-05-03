# Contract: Codewordtransformation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/CodewordTransformation.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CodewordTransformation",
  "description": "XOR-by-codeword transition.",
  "type": "object",
  "properties": {
    "transformationID": {
      "type": "string"
    },
    "inputState": {
      "$ref": "AshState.schema.json"
    },
    "codeword": {
      "type": "array",
      "items": {
        "type": "integer",
        "enum": [
          0,
          1
        ]
      },
      "minItems": 9,
      "maxItems": 9
    },
    "outputState": {
      "$ref": "AshState.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "transformationID",
    "inputState",
    "codeword",
    "outputState",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
