# Contract: Policybundle

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/PolicyBundle.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PolicyBundle",
  "description": "Policy source bundle consumed by gate evaluation.",
  "type": "object",
  "properties": {
    "policyBundleID": {
      "type": "string"
    },
    "sourceReferences": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1
    },
    "rules": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true
      },
      "minItems": 1
    },
    "bundleHash": {
      "type": "string"
    }
  },
  "required": [
    "policyBundleID",
    "sourceReferences",
    "rules",
    "bundleHash"
  ],
  "additionalProperties": false
}
```
