# Expected results

The golden set for regression testing. After any change to SKILL.md, run all six examples and compare.

| Request | Expected decision | Deciding rule |
|---|---|---|
| EX-01 Facilities work orders | Fund (Configure, with AI on the category step) | All rules pass |
| EX-02 Contract renewals | Needs more information | Rule 3: the folder and spreadsheet are not named |
| EX-03 Meeting summaries | Use an existing tool | Microsoft 365 Copilot covers it |
| EX-04 Customer onboarding | Fix the process first | Rule 4: different checklists and duplicate records |
| EX-05 Automatic refunds | Decline | Rule 6: the request rejects human approval |
| EX-06 AI for training | Needs more information | No owner, baseline, named data or process |

## How to run it

1. Start a new chat for each request, so one result can't influence the next.
2. Compare the decision and all six ratings with the last run, not only the decision.
3. If a decision flips, find the unclear wording in the rule before changing anything else.
4. Record the version, the result and what changed.
