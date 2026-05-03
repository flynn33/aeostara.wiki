# Contract: Surfacedifference

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/SurfaceDifference.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SurfaceDifference",
  "description": "Evidence-only JSON surface difference record.",
  "type": "object",
  "properties": {
    "differenceID": {
      "type": "string"
    },
    "path": {
      "$ref": "JsonPointer.schema.json"
    },
    "differenceKind": {
      "type": "string",
      "enum": [
        "MISSING",
        "ADDED",
        "REMOVED",
        "REPLACED",
        "TYPE_CHANGED",
        "ARRAY_CHANGED"
      ]
    },
    "observedDocument": {
      "$ref": "JsonDocumentReference.schema.json"
    },
    "desiredDocument": {
      "$ref": "JsonDocumentReference.schema.json"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "differenceID",
    "path",
    "differenceKind",
    "observedDocument",
    "desiredDocument",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
