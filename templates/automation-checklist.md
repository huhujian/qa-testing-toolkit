# Test Automation Checklist

## Pick candidates
- [ ] Stable behavior, high frequency, core business path first
- [ ] Smoke suite: run on every build handed to QA
- [ ] Regression suite: run daily / before merge
- [ ] Keep flaky, environment-dependent cases manual until stable

## Structure
- [ ] Framework fits the stack (e.g. Python + pytest, Playwright, Selenium, Appium)
- [ ] Page Object / API client layer; credentials via environment variables, never hard-coded
- [ ] Test data setup and teardown are repeatable
- [ ] Assertions check user-visible outcomes, not just element disappearance
- [ ] Failure screenshots/logs attached automatically

## CI
- [ ] Trigger timing defined (on build, nightly, pre-merge)
- [ ] Report distinguishes script failures from product defects
- [ ] Failure notification goes to someone who acts on it
