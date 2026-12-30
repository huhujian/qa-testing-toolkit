# Permission Consistency Verification

Use when many accounts should share identical permissions (e.g. batch-created
accounts in the same role) and clicking through every account is too slow.

## Method: permission fingerprint + diff
1. Pick one known-good baseline account per role.
2. For each account, capture a fingerprint:
   - roles
   - permission codes
   - visible menus / routes
   - data scope (which records are visible)
3. Normalize (sort, dedupe) and diff each fingerprint against its baseline.
4. Report only the differences, grouped by type; identical accounts pass silently.

## Order of work
- Functional: spot-check a few accounts in the UI to confirm the fingerprint
  source matches what users actually see.
- Automation: script the fingerprint capture + diff; run it after every
  batch account creation or role change.
- Performance: only if permission checks themselves are on a hot path;
  measure with realistic account counts.

## Pitfalls
- Cached permissions: re-login or clear cache before capturing.
- Baseline drift: re-verify the baseline after any role definition change.
- Data-scope differences can hide behind identical menus — include record
  visibility in the fingerprint, not just UI.
