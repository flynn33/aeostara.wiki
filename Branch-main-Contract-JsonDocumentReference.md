# Contract: Jsondocumentreference

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/JsonDocumentReference.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "JsonDocumentReference",
  "description": "Reference to observed, desired, or canonical JSON document.",
  "type": "object",
  "properties": {
    "documentID": {
      "type": "string"
    },
    "role": {
      "type": "string",
      "enum": [
        "OBSERVED",
        "DESIRED",
        "CANONICALIZED",
        "BACKUP"
      ]
    },
    "canonicalHash": {
      "type": "string"
    },
    "sourceReference": {
      "type": "string"
    }
  },
  "required": [
    "documentID",
    "role",
    "canonicalHash",
    "sourceReference"
  ],
  "additionalProperties": false
}
```
