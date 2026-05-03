# Contract: Rulereference

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RuleReference.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RuleReference",
  "description": "ASH taxonomy-compliant rule reference.",
  "type": "object",
  "properties": {
    "ruleID": {
      "type": "string",
      "pattern": "^ASH-[A-Z]+-[A-Z]+-[0-9]{3}$"
    },
    "sourceReference": {
      "type": "string"
    },
    "ruleFamily": {
      "type": "string"
    }
  },
  "required": [
    "ruleID",
    "sourceReference",
    "ruleFamily"
  ],
  "additionalProperties": false
}
```
