# QA Testing Toolkit

Reusable QA templates that follow one order: **functional testing → test automation → performance testing**.

Built for testers who want a repeatable starting point instead of a blank page for every feature.

## What's inside

| Path | What it gives you |
|---|---|
| `templates/functional-testing-checklist.md` | Test-point breakdown: happy path, error path, boundaries, permissions, state transitions |
| `templates/automation-checklist.md` | How to pick automation candidates, structure smoke/regression suites, and wire CI |
| `templates/performance-testing-checklist.md` | Targets first (concurrency, TPS, P95/P99, error rate), then baseline → load → stress → soak |
| `templates/bug-report.md` | A defect template that developers can reproduce without a follow-up round |
| `templates/permission-consistency.md` | Verify many accounts share the same permissions by diffing permission fingerprints against a baseline account |
| `examples/login-test-cases.md` | Worked example: 18 login cases (P0–P2, automation candidates marked), automation suite split, performance risks |

## How to use

1. Copy the functional checklist for your feature; replace the examples with your rules.
2. Mark stable, high-frequency, core-path cases as automation candidates.
3. Only after functional behavior is stable, set performance targets and design load scenarios.

## License

MIT
