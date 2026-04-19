# Acceptance: Branch Alignment Targets

[Back to Branch Overview](Branch-platform__slash__windows-Overview)

| Field | Value |
|---|---|
| Branch | `platform/windows` |
| Source | `specs/acceptance/branch_alignment_targets.md` |
| Commit | `0b5072181eb0` |
| Synced (UTC) | 2026-04-19T05:15:49Z |

---

## Source Content

# Branch Alignment Targets

## Objective

Ensure all active branches remain semantically aligned after remediation.

## Targets

1. Each branch satisfies its declared profile in `branch_profiles/`.
2. Branch README language stays downstream ASH-conformance consistent.
3. Platform branch native technology posture is preserved (Windows C++ profile, Apple Swift profile).
4. Acceptance and conformance references are present on each branch.
5. Disallowed authority language is absent.

## Validation Command

- `python3 ci/branch_alignment_checker.py --profile main`
- `python3 ci/branch_alignment_checker.py --profile platform_windows`
- `python3 ci/branch_alignment_checker.py --profile platform_macos`
- `python3 ci/branch_alignment_checker.py --profile platform_ios`
