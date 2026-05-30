# Workflow: Triage and fix a production bug

Reproduce, fix with a regression test, and ship safely.

## Pipeline
1. **testing-agent** → write a failing regression test reproducing the bug.
2. Relevant layer agent (api/domain/ui) → minimal fix.
3. **security-agent** (if data/auth touched) → audit.
4. **review-agent** → checklist. 5. **release-agent** → hotfix release.

## Exit criteria
Regression test now passes; checklist passes; hotfix released.
