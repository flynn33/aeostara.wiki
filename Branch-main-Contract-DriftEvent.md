# Contract: Driftevent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DriftEvent.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-27T05:31:23Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DriftEventLegacy",
  "description": "Deprecated drift-only evidence artifact. May be used as subordinate execution evidence but not as semantic authority.",
  "x-status": "legacy-non-authoritative",
  "x-replacement": "StateValidityDiagnostic.schema.json",
  "type": "object",
  "properties": {
    "keyPath": {
      "type": "string"
    },
    "type": {
      "type": "string",
      "enum": ["ValueChanged", "KeyAdded", "KeyRemoved"]
    },
    "observedValue": {},
    "desiredValue": {},
    "description": {
      "type": "string"
    },
    "deprecatedSince": {
      "type": "string",
      "format": "date"
    }
  },
  "required": ["keyPath", "type", "description"],
  "additionalProperties": false
}
```
