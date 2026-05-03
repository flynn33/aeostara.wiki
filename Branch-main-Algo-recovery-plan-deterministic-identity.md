# Algorithm: Recovery Plan Deterministic Identity

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_plan_deterministic_identity.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Recovery Plan Deterministic Identity

```text
FUNCTION recovery_plan_hash(plan_without_runtime_fields) -> SHA256_HEX
  semantic_plan = remove fields [createdAt, runtimeEventID, timestamps]
  canonical = canonicalize_json(semantic_plan)
  RETURN sha256(canonical)
END FUNCTION
```

Plan identity is separate from runtime execution event identity.
