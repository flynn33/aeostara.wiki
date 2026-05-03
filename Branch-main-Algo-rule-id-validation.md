# Algorithm: Rule Id Validation

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/rule_id_validation.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Rule ID Validation

```text
FUNCTION validate_rule_reference(rule) -> Result
  REQUIRE rule.ruleID matches ^ASH-[A-Z]+-[A-Z]+-[0-9]{3}$
  REQUIRE rule.sourceReference points to the ASH baseline or Aeostara binding that consumes it
END FUNCTION
```
