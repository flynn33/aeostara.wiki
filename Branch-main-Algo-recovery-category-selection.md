# Algorithm: Recovery Category Selection

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_category_selection.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Recovery Category Selection

```text
FUNCTION classify_recoverability(state_class) -> RecoveryCategory
  STABLE -> NO_ACTION
  UNSTABLE -> NORMALIZE_STATE
  CORRECTABLE -> APPLY_CORRECTION
  DEGRADED -> FALLBACK_REQUIRED
  CONTAINED -> CONTAINMENT_REQUIRED
  FAILED -> ESCALATION_REQUIRED
  SAFE_HALT -> TERMINAL_NO_RECOVERY
END FUNCTION
```
