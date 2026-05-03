# Contract: Driftevent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DriftEvent.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DriftEvent",
  "description": "Surface-difference evidence only.",
  "type": "object",
  "properties": {
    "driftEventID": {
      "type": "string"
    },
    "surfaceDifferences": {
      "type": "array",
      "items": {
        "$ref": "SurfaceDifference.schema.json"
      },
      "minItems": 1
    },
    "evidenceOnly": {
      "type": "boolean"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "driftEventID",
    "surfaceDifferences",
    "evidenceOnly",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
