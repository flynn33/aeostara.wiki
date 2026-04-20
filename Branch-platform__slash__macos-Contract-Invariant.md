# Contract: Invariant

[Back to Branch Overview](Branch-platform__slash__macos-Overview)

| Field | Value |
|---|---|
| Branch | `platform/macos` |
| Source | `specs/contracts/Invariant.schema.json` |
| Commit | `b992a4b7f7b0` |
| Synced (UTC) | 2026-04-20T05:23:03Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Invariant",
  "description": "A constraint rule that must hold for a configuration to be valid",
  "type": "object",
  "properties": {
    "invariantID": {
      "type": "string",
      "description": "Unique identifier for this invariant"
    },
    "name": {
      "type": "string",
      "description": "Human-readable name"
    },
    "description": {
      "type": "string",
      "description": "What this invariant enforces"
    },
    "severity": {
      "type": "string",
      "enum": ["Low", "Medium", "High", "Critical"],
      "default": "Medium",
      "description": "How severe a violation of this invariant is"
    },
    "expression": {
      "type": "string",
      "description": "Evaluation expression in the format 'key.path operator value' (operators: ==, !=, >, <, >=, <=)"
    },
    "appliesTo": {
      "type": "array",
      "items": { "type": "string" },
      "description": "List of config types or paths this invariant applies to"
    },
    "autoRemediate": {
      "type": "boolean",
      "default": false,
      "description": "Whether violations of this invariant can be auto-repaired"
    }
  },
  "required": ["invariantID", "name", "expression"],
  "additionalProperties": false
}
```
