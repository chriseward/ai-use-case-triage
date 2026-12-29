# Build log: what testing taught me

I built the original of this skill in November 2026 for a private exercise, using a set of eight sample requests that isn't included here. This is a short version of the log.

## How the work was split

- **Me:** the outline, the pass and fail standards, every judgment call, and approval of every change. I ran the tests.
- **AI:** drafted the skill to my outline, suggested some changes and flagged drift between runs.

## Main changes

| Version | What went wrong | What changed |
|---|---|---|
| v4 to v5 | Requests don't say what problem they solve, so process ratings varied | Inferred the problem from the baseline and expected benefit |
| v8 | The risk rating flipped between runs of the same request | Tightened the definition of Pass |
| v11 | Data ratings flipped too, because the rule had no definition | Defined Pass, Fail and Unclear for data. Made human approval a condition of funding |
| v13 | A regression: one request moved to Fund because "a spreadsheet" was read as a core system | Caught by re-running all eight samples |
| v14 | Same | Listed "a spreadsheet" as vague. Removed the inferred problem step, which no longer earned its place |
| v15 | Unclear requests and failed requests were treated too much alike | Rebuilt the path on one principle: a Fail closes a request, an Unclear keeps it open |

## Regression results on the original eight samples

| Version | Decisions as expected | Note |
|---|---|---|
| v11 | 8 of 8 | |
| v13 | 7 of 8 | Regression, fixed in v14 |
| v14 | 8 of 8 | |
| v15 | 7 of 8 | One request got a different closing decision |
| v16 | 8 of 8 | |

## Lessons

1. **Consistency comes from written boundaries.** Most flips between runs came from a rule that didn't say where Pass ends and Unclear begins.
2. **Re-run everything after every change.** The v13 change looked safe and broke a request it wasn't about.
3. **Fix principles, not examples.** No rule was written for one request.
4. **Remove what doesn't earn its place.** The inferred problem step was my idea. I took it out when a clearer rule did the job.

## Known limits

- The skill trusts what the request says, so someone could word a request to get funded. A person should approve every Fund.
- One request moved between two closing decisions across runs. The outcome was the same: not funded.
- The reason sometimes runs to three sentences instead of two.
