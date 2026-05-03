# Contract: Desiredstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DesiredState.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesiredState",
  "description": "Legacy desired-state helper demoted to input evidence.",
  "type": "object",
  "properties": {
    "desiredStateID": {
      "type": "string"
    },
    "desiredSystemIntent": {
      "$ref": "DesiredSystemIntent.schema.json"
    },
    "evidenceOnly": {
      "type": "boolean"
    }
  },
  "required": [
    "desiredStateID",
    "desiredSystemIntent",
    "evidenceOnly"
  ],
  "additionalProperties": false
}
```
