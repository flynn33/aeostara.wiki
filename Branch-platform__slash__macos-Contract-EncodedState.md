# Contract: Encodedstate

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/EncodedState.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-21T05:14:57Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EncodedState",
  "description": "Flattened canonical representations of observed and desired states for drift comparison. Keys are dot-paths, values are the leaf values at those paths.",
  "type": "object",
  "properties": {
    "observed": {
      "type": "object",
      "description": "Flattened map of observed state (dot-path keys to values)",
      "additionalProperties": true
    },
    "desired": {
      "type": "object",
      "description": "Flattened map of desired state (dot-path keys to values)",
      "additionalProperties": true
    }
  },
  "required": ["observed", "desired"],
  "additionalProperties": false
}
```
