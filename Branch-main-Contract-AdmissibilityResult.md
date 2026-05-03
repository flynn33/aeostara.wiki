# Contract: Admissibilityresult

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AdmissibilityResult.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AdmissibilityResult",
  "description": "ASH admissibility result.",
  "type": "object",
  "properties": {
    "resultID": {
      "type": "string"
    },
    "stateReference": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "VALID",
        "TRANSFORMATION_COMPATIBLE",
        "TRANSFORMATION_INCOMPATIBLE",
        "UNCLASSIFIED"
      ]
    },
    "orbitReference": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "resultID",
    "stateReference",
    "status",
    "orbitReference",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
