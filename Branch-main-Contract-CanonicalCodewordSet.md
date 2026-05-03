# Contract: Canonicalcodewordset

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/CanonicalCodewordSet.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CanonicalCodewordSet",
  "description": "Fixed 16-codeword canonical ASH set.",
  "type": "object",
  "properties": {
    "codewordSetID": {
      "type": "string"
    },
    "codewords": {
      "type": "array",
      "items": {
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
      "minItems": 16,
      "maxItems": 16
    },
    "sourceReference": {
      "type": "string"
    },
    "canonicalHash": {
      "type": "string"
    }
  },
  "required": [
    "codewordSetID",
    "codewords",
    "sourceReference",
    "canonicalHash"
  ],
  "additionalProperties": false
}
```
