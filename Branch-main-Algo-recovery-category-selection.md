# Algorithm: Recovery Category Selection

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/recovery_category_selection.pseudo.md` |
| Commit | `8ea5fdb8c6d9` |
| Synced (UTC) | 2026-04-26T05:22:15Z |

---

## Source Content

# Recovery Category Selection

Maps state class to deterministic recovery category.

## select_recovery_category(system_state_class) -> RecoveryCategory

```text
FUNCTION select_recovery_category(system_state_class):
  SWITCH system_state_class:
    CASE STABLE:     RETURN NO_ACTION
    CASE UNSTABLE:   RETURN NORMALIZE_STATE
    CASE CORRECTABLE: RETURN APPLY_CORRECTION
    CASE DEGRADED:   RETURN FALLBACK_REQUIRED
    CASE CONTAINED:  RETURN CONTAINMENT_REQUIRED
    CASE FAILED:     RETURN ESCALATION_REQUIRED
    CASE SAFE_HALT:  RETURN TERMINAL_NO_RECOVERY
  END SWITCH
END FUNCTION
```

Blocked paths must escalate to a more severe category; never de-escalate silently.
