# Contract: Healresult

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/contracts/HealResult.schema.json` |
| Commit | `774b981ef226` |
| Synced (UTC) | 2026-07-22T22:55:04Z |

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
  "title": "HealResult",
  "description": "Top-level healing result.",
  "type": "object",
  "properties": {
    "healResultID": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "NO_ACTION",
        "HEALED",
        "BLOCKED",
        "ESCALATED",
        "SAFE_HALT"
      ]
    },
    "recoveryPlan": {
      "$ref": "RecoveryPlan.schema.json"
    },
    "auditChain": {
      "$ref": "AuditChain.schema.json"
    },
    "diagnosticChain": {
      "$ref": "DiagnosticChain.schema.json"
    }
  },
  "required": [
    "healResultID",
    "status",
    "recoveryPlan",
    "auditChain",
    "diagnosticChain"
  ],
  "additionalProperties": false
}
```
