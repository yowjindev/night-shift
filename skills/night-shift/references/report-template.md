# Night Shift Report

The section order below is fixed. Keep every heading, and write "None" under any that is empty.

## 🚨 PRIORITY 1 — UNRESOLVED TEST FAILURES

For each unresolved failing test:

- Test name and location
- Related module
- Exact error
- Expected behavior and actual behavior
- Suspected root cause, and whether it lies in application code, test code, configuration, infrastructure or an external dependency
- Every attempt (up to five) and its outcome
- Relevant stack trace or log excerpt
- Recommended next action
- This statement, word for word: **THIS TEST WAS NOT REMOVED, DISABLED, OR WEAKENED. IT REMAINS IN THE PROJECT AND REQUIRES HUMAN REVIEW.**

## PRIORITY 2 — CRITICAL BLOCKERS AND RISKS

Anything that could stop the project from working correctly or progressing, including actions that were denied or need the Project Owner.

## EXECUTIVE SUMMARY

- Overall progress
- Completed milestones
- Current project status
- Whether the run finished or stopped early, and why if known

## COMPLETED WORK

For each completed objective:

- Description
- Reason
- Files changed, grouped by task so the Project Owner can commit one task at a time
- Implementation notes

## TESTING & VERIFICATION

- Counts: discovered, passed, failed, blocked, skipped, not executed
- Tests legitimately modified, each with its justification
- Results by type: unit, integration, feature, browser (which browsers and viewports), build, simulations, stress, performance
- Which results were verified and which are assumptions

## ENGINEERING DECISIONS

Significant decisions and the reasoning behind them.

## SCOPE & ARCHITECTURE CHANGES

Any change to existing specifications or architecture, and why it was necessary.

## OPTIONAL RECOMMENDATIONS

Useful ideas deliberately not implemented because they are outside the current scope.

## GIT REVIEW

- Current branch
- Changed files
- Uncommitted changes
- User changes that existed before the run
- Potential conflicts
- Review recommendations
- Confirmation that no push, pull request, merge or deployment occurred

## NEXT STEPS

The exact recommended order of actions for the Project Owner.
