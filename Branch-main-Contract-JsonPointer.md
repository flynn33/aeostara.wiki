# Contract: Jsonpointer

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/JsonPointer.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "JsonPointer",
  "description": "JSON Pointer-compatible address model.",
  "type": "object",
  "properties": {
    "pointer": {
      "type": "string",
      "pattern": "^($|/.*)"
    },
    "tokens": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 0
    },
    "pointsToMissing": {
      "type": "boolean"
    },
    "pointsToNull": {
      "type": "boolean"
    }
  },
  "required": [
    "pointer",
    "tokens",
    "pointsToMissing",
    "pointsToNull"
  ],
  "additionalProperties": false
}
```
