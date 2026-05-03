# Contract: Invariant

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/Invariant.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Invariant",
  "description": "ASH invariant reference.",
  "type": "object",
  "properties": {
    "invariantID": {
      "type": "string"
    },
    "conformanceCategory": {
      "type": "string"
    },
    "sourceReference": {
      "type": "string"
    },
    "diagnosticRule": {
      "$ref": "RuleReference.schema.json"
    }
  },
  "required": [
    "invariantID",
    "conformanceCategory",
    "sourceReference",
    "diagnosticRule"
  ],
  "additionalProperties": false
}
```
