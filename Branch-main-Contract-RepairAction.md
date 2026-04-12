# Contract: Repairaction

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RepairAction.schema.json` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-12T05:12:25Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairActionLegacy",
  "description": "Deprecated CRUD-style action artifact retained as optional low-level actuator helper. Not top-level recovery authority.",
  "x-status": "legacy-non-authoritative",
  "x-replacement": "RecoveryPlan.schema.json",
  "type": "object",
  "properties": {
    "keyPath": {
      "type": "string"
    },
    "actionType": {
      "type": "string",
      "enum": ["Set", "Add", "Remove"]
    },
    "fromValue": {},
    "toValue": {},
    "rationale": {
      "type": "string"
    },
    "deprecatedSince": {
      "type": "string",
      "format": "date"
    }
  },
  "required": ["keyPath", "actionType", "rationale"],
  "additionalProperties": false
}
```
