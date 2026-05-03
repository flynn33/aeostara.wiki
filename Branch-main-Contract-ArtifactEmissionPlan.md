# Contract: Artifactemissionplan

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/ArtifactEmissionPlan.schema.json` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ArtifactEmissionPlan",
  "description": "Materialization input from a generation plan.",
  "type": "object",
  "properties": {
    "emissionPlanID": {
      "type": "string"
    },
    "generationPlanID": {
      "type": "string"
    },
    "artifacts": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true
      },
      "minItems": 1
    },
    "traceability": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true
      },
      "minItems": 1
    }
  },
  "required": [
    "emissionPlanID",
    "generationPlanID",
    "artifacts",
    "traceability"
  ],
  "additionalProperties": false
}
```
