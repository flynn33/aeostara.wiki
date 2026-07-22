# Contract: Rollbackplan

[Back to Branch Overview](Branch-update-readme-apache-license-Overview)

| Field | Value |
|---|---|
| Branch | `update-readme-apache-license` |
| Source | `specs/contracts/RollbackPlan.schema.json` |
| Commit | `9d8cbaeb5f3f` |
| Synced (UTC) | 2026-07-22T23:24:34Z |

## Visual Context

> Contract pages define the machine-checkable object shape that crosses a lifecycle boundary.

```mermaid
flowchart LR
  Producer["Lifecycle producer"] --> Contract["Contract schema"]
  Contract --> Example["Schema example"]
  Example --> Validator["Schema validator"]
  Contract --> Fixture["Conformance fixture output"]
  Fixture --> Gate["Base-design gate"]
```

## Reading Checklist

| Question | Where to look |
|---|---|
| Which lifecycle boundary uses it? | Read `description`, required fields, and linked references. |
| What diagnostics are mandatory? | Inspect diagnostic reference fields and rule-reference links. |
| How is it validated? | Compare this schema with `fixtures/schema_examples/` and conformance vectors. |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "RollbackPlan",
  "description": "Rollback plan linked to backup and verification failure.",
  "type": "object",
  "properties": {
    "rollbackPlanID": {
      "type": "string"
    },
    "backupRecordID": {
      "type": "string"
    },
    "triggerVerificationResultID": {
      "type": "string"
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    }
  },
  "required": [
    "rollbackPlanID",
    "backupRecordID",
    "triggerVerificationResultID",
    "diagnosticReference"
  ],
  "additionalProperties": false
}
```
