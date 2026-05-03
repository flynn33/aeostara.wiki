# Contract: Ashstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/AshState.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AshState",
  "description": "Full 9-bit ASH state in F2^9.",
  "type": "object",
  "properties": {
    "stateID": {
      "type": "string"
    },
    "coordinates": {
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
    "sourceReference": {
      "type": "string"
    },
    "canonicalHash": {
      "type": "string"
    }
  },
  "required": [
    "stateID",
    "coordinates",
    "sourceReference",
    "canonicalHash"
  ],
  "additionalProperties": false
}
```
