# Contract: Driftevent

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/contracts/DriftEvent.schema.json` |
| Commit | `194c181637a9` |
| Synced (UTC) | 2026-05-03T12:20:35Z |

---

## JSON Payload

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "DriftEventEvidence",
  "description": "Authoritative downstream surface-difference evidence contract built under the ASH Pattern System. Drift events feed the ASH-aligned diagnostic pipeline and actuator planning.",
  "x-ash-role": "authoritative-downstream-diagnostic-evidence",
  "x-upstream-contract": "StateValidityDiagnostic.schema.json",
  "type": "object",
  "properties": {
    "evidenceID": {
      "type": "string"
    },
    "keyPath": {
      "type": "string"
    },
    "type": {
      "type": "string",
      "enum": ["ValueChanged", "KeyAdded", "KeyRemoved"]
    },
    "observedValue": {},
    "desiredValue": {},
    "description": {
      "type": "string"
    },
    "diagnosticReferences": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": ["evidenceID", "keyPath", "type", "description"],
  "additionalProperties": false
}
```
