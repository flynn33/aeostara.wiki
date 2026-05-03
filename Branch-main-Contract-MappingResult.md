# Contract: Mappingresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/MappingResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MappingResult",
  "description": "Projection output mapped, ambiguous, blocked, or failed.",
  "type": "object",
  "properties": {
    "mappingResultID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "MAPPED",
        "AMBIGUOUS",
        "BLOCKED",
        "FAILED"
      ]
    },
    "projectedState": {
      "$ref": "AshState.schema.json"
    },
    "dimensionBindings": {
      "type": "array",
      "items": {
        "$ref": "SemanticDimensionBinding.schema.json"
      },
      "minItems": 9,
      "maxItems": 9
    },
    "ambiguities": {
      "type": "array",
      "items": {
        "$ref": "MappingAmbiguity.schema.json"
      },
      "minItems": 0
    },
    "diagnosticReferences": {
      "type": "array",
      "items": {
        "$ref": "DiagnosticReference.schema.json"
      },
      "minItems": 1
    }
  },
  "required": [
    "mappingResultID",
    "status",
    "projectedState",
    "dimensionBindings",
    "ambiguities",
    "diagnosticReferences"
  ],
  "additionalProperties": false
}
```
