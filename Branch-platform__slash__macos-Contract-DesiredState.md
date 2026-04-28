# Contract: Desiredstate

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/DesiredState.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-28T05:32:33Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesiredState",
  "description": "Declared desired configuration state",
  "type": "object",
  "properties": {
    "data": {
      "type": "object",
      "description": "The desired configuration data"
    },
    "source": {
      "type": "string",
      "description": "Origin of this desired state (file path or identifier)"
    }
  },
  "required": ["data", "source"],
  "additionalProperties": false
}
```
