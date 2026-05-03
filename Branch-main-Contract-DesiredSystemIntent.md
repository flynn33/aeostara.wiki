# Contract: Desiredsystemintent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DesiredSystemIntent.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesiredSystemIntent",
  "description": "Platform-neutral desired system intent.",
  "type": "object",
  "properties": {
    "desiredSystemIntentID": {
      "type": "string"
    },
    "documentReference": {
      "$ref": "JsonDocumentReference.schema.json"
    },
    "partialIntent": {
      "type": "boolean"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "desiredSystemIntentID",
    "documentReference",
    "partialIntent",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
