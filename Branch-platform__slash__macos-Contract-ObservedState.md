# Contract: Observedstate

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/ObservedState.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-17T05:16:09Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ObservedState",
  "description": "Snapshot of real system configuration at observation time",
  "type": "object",
  "properties": {
    "sourceFile": {
      "type": "string",
      "description": "Path to the configuration file that was observed"
    },
    "data": {
      "type": "object",
      "description": "The raw parsed configuration data"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "ISO 8601 timestamp of when the observation was taken"
    }
  },
  "required": ["sourceFile", "data", "timestamp"],
  "additionalProperties": false
}
```
