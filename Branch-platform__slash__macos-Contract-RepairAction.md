# Contract: Repairaction

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/RepairAction.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-30T05:32:27Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RepairAction",
  "description": "A single remediation step to correct a drift",
  "type": "object",
  "properties": {
    "keyPath": {
      "type": "string",
      "description": "Dot-path to the key being repaired"
    },
    "actionType": {
      "type": "string",
      "enum": ["Set", "Add", "Remove"],
      "description": "The type of repair action"
    },
    "fromValue": {
      "description": "The current value (before repair)"
    },
    "toValue": {
      "description": "The target value (after repair)"
    },
    "rationale": {
      "type": "string",
      "description": "Why this repair is needed"
    }
  },
  "required": ["keyPath", "actionType", "rationale"],
  "additionalProperties": false
}
```
