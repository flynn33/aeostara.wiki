# Algorithm: Fallback Selection

[Back to Branch Overview](Branch-main-Overview)

| Field | Value |
|---|---|
| Branch | `main` |
| Source | `specs/algorithms/fallback_selection.pseudo.md` |
| Commit | `12b5efbfe557` |
| Synced (UTC) | 2026-05-03T14:42:41Z |

---

## Source Content

# Fallback Selection

Fallback is registry-driven and policy-constrained.

```text
FUNCTION select_fallback(registry, diagnostic, policy) -> FallbackDecision
  candidates = registry.candidates ordered by registry priority
  FOR candidate IN candidates:
    IF policy allows candidate and candidate validates against ASH state semantics:
      RETURN SELECTED with diagnosticReference
  RETURN UNAVAILABLE with escalation diagnostic
END FUNCTION
```
