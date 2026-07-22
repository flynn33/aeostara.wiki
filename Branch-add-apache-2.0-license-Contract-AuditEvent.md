# Contract: Auditevent

[Back to Branch Overview](Branch-add-apache-2.0-license-Overview)

| Field | Value |
|---|---|
| Branch | `add-apache-2.0-license` |
| Source | `specs/contracts/AuditEvent.schema.json` |
| Commit | `e0103606fd36` |
| Synced (UTC) | 2026-07-22T22:57:15Z |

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
  "title": "AuditEvent",
  "description": "Audit event tied to diagnostic chain.",
  "type": "object",
  "properties": {
    "auditEventID": {
      "type": "string"
    },
    "eventSequence": {
      "type": "integer"
    },
    "eventType": {
      "type": "string",
      "enum": [
        "OBSERVE",
        "NORMALIZE",
        "PROJECT",
        "DIAGNOSE",
        "CLASSIFY",
        "PLAN",
        "POLICY_GATE",
        "BACKUP",
        "EXECUTE",
        "VERIFY",
        "ROLLBACK",
        "FALLBACK",
        "CONTAINMENT",
        "SAFE_HALT",
        "RESULT"
      ]
    },
    "diagnosticReference": {
      "$ref": "DiagnosticReference.schema.json"
    },
    "occurredAt": {
      "type": "string"
    },
    "details": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "required": [
    "auditEventID",
    "eventSequence",
    "eventType",
    "diagnosticReference",
    "occurredAt",
    "details"
  ],
  "additionalProperties": false
}
```
