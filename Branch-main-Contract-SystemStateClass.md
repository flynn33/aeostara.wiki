# Contract: Systemstateclass

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/SystemStateClass.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SystemStateClass",
  "description": "ASH system-state class enum.",
  "type": "string",
  "enum": [
    "STABLE",
    "UNSTABLE",
    "CORRECTABLE",
    "DEGRADED",
    "CONTAINED",
    "FAILED",
    "SAFE_HALT"
  ]
}
```
