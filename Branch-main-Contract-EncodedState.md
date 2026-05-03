# Contract: Encodedstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/EncodedState.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EncodedState",
  "description": "Projection/evidence helper, not semantic authority.",
  "type": "object",
  "properties": {
    "encodedStateID": {
      "type": "string"
    },
    "encoding": {
      "type": "string"
    },
    "ashState": {
      "$ref": "AshState.schema.json"
    },
    "evidenceOnly": {
      "type": "boolean"
    }
  },
  "required": [
    "encodedStateID",
    "encoding",
    "ashState",
    "evidenceOnly"
  ],
  "additionalProperties": false
}
```
