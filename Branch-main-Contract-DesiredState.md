# Contract: Desiredstate

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DesiredState.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-05-01T05:34:50Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DesiredStateLegacy",
  "description": "Deprecated legacy artifact retained for transition support only. Non-authoritative for ASH semantic decisions.",
  "x-status": "legacy-non-authoritative",
  "x-replacement": "DesiredSystemIntent.schema.json",
  "type": "object",
  "properties": {
    "data": {
      "type": "object"
    },
    "source": {
      "type": "string"
    },
    "deprecatedSince": {
      "type": "string",
      "format": "date"
    }
  },
  "required": ["data", "source"],
  "additionalProperties": false
}
```
