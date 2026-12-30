# Functional Testing Checklist

## Before you start
- [ ] Requirements / prototype / API docs
- [ ] Test environment URL and test accounts (never production credentials)
- [ ] Build/version under test, scope, known risks
- [ ] Acceptance criteria and priorities

## Test-point breakdown
- [ ] Business flow and state transitions
- [ ] Roles and permissions (who can see/do what)
- [ ] Happy path, error path, empty values, boundaries
- [ ] Duplicate submit, concurrent operations, retry behavior
- [ ] Data validation, error messages, logging and traceability

## Execution order
1. Smoke: core path works end to end
2. Detailed functional cases
3. Regression around the change

## Output
Test-point list, test cases, defect reports, functional test conclusion.
