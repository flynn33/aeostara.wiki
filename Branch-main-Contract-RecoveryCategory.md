# Contract: Recoverycategory

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/RecoveryCategory.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RecoveryCategory",
  "description": "ASH recovery category enum.",
  "type": "string",
  "enum": [
    "NO_ACTION",
    "NORMALIZE_STATE",
    "APPLY_CORRECTION",
    "FALLBACK_REQUIRED",
    "CONTAINMENT_REQUIRED",
    "ESCALATION_REQUIRED",
    "TERMINAL_NO_RECOVERY"
  ]
}
```
