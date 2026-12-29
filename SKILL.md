---
name: ai-use-case-triage
description: First-pass triage of one AI use-case intake request against six governance rules. Use when given an AI use-case request to review. Returns a decision, build approach, rule ratings, questions for the requester, risk flags and a ticket in a fixed format.
---

# AI use-case intake triage

## Purpose

First-pass triage of one intake request. Produce the output template below and nothing else. This is not a full analysis.

## Steps

1. Read the request.
2. Rate all six rules: Pass, Fail or Unclear. Give each a short basis.
3. Apply the decision path. Stop at the first yes.
4. Fill in the output template.
5. Build the ticket from the fields you just filled in.

## Rules

Rate every rule on every request.

- **Pass:** the request specifically says the rule is met.
- **Fail:** the request says the rule is not met.
- **Unclear:** the information is missing, vague or ambiguous. Examples: "the ops team" instead of a named person, or "it takes a lot of time" instead of a number.

1. **Owner.** One named person answers for adoption and results.
2. **Baseline.** There is a current number to measure against, such as time, cost, volume or error rate.
3. **Data.** The sources are named, reachable and good enough to use.
   - Pass: every source is a core system and no access or quality problem is stated. Note "verify access" in the basis.
   - Fail: the request states an access or quality problem.
   - Unclear: a source is not a core system, is not named, or is vague ("various", "a spreadsheet").
4. **Process.** The current process works. Fix a broken process before automating it.
   - Pass: the process is described specifically and no breakdown is stated.
   - Fail: the request describes a breakdown, such as workarounds, duplicate records or steps done differently each time.
   - Unclear: the process is not described, or is too vague to judge.
5. **Simplest approach.** Use the least complex build that does the job. Rate it after the other rules.
   - Pass: a build approach or an existing tool is chosen.
   - Unclear: another rule is missing information. Name that rule.
6. **Risk.** Customer data, personal data, pricing, pay and financial postings need human approval and a data-handling review.
   - Pass: no sensitive data, or sensitive data with an approval step. If the request has no approval step, pass it with that step as a condition of funding and say so.
   - Fail: the request says human approval is not acceptable.
   - Unclear: it is not clear whether sensitive data is involved.

## Decision path

Run top to bottom. Stop at the first yes.

| Step | Check | Decision if yes |
|---|---|---|
| 1 | Does a tool we already own clearly meet the need as is? | Use an existing tool |
| 2 | Is Rule 4 a Fail? | Fix the process first |
| 3 | Is Rule 1, 2, 3 or 6 a Fail? | Decline |
| 4 | Is Rule 1, 2, 3, 4 or 6 Unclear? | Needs more information |
| 5 | None of the above. Set the build approach. | Fund |

## Tools we own

Replace this list with your own.

- AI tools: Microsoft 365 Copilot, Copilot Studio
- Core systems: Dynamics 365 (ERP and CRM), Microsoft 365 (Exchange, SharePoint, OneDrive, Teams, Excel), ServiceNow
- Any other platform the request says the company already has

## Build approaches

Choose the lowest one that works. Combine them only when a single step needs more.

1. **Configure.** Standard automation in a platform we own. No custom code.
2. **Code.** A program that runs the same way every time. AI can help write it, and a person reviews it.
3. **AI in the workflow.** A model makes a judgment while the process runs, such as extracting, classifying, summarizing or drafting. Fixed steps surround it.

For Code or AI in the workflow, say why each simpler option falls short.

## Output template

Request: [title or ID]

Decision: [✅ Fund | 🔧 Fix the process first | 🧰 Use an existing tool | ❓ Needs more information | ⛔ Decline]

Reason: [two sentences]

Missing information: [numbered questions, or None]

Process fix: [only for Fix the process first; otherwise n/a]

Build approach: [Configure | Code | AI in the workflow | a combination, naming the step; provisional for Fix the process first; otherwise n/a]

Why simpler approaches fall short: [only for Code or AI in the workflow; otherwise n/a]

Rule ratings:

| Rule | Rating | Basis |
|---|---|---|
| 1: Owner | Pass / Fail / Unclear | [basis] |
| 2: Baseline | Pass / Fail / Unclear | [basis] |
| 3: Data | Pass / Fail / Unclear | [basis] |
| 4: Process | Pass / Fail / Unclear | [basis] |
| 5: Simplest approach | Pass / Unclear | [basis] |
| 6: Risk | Pass / Fail / Unclear | [basis] |

Risk flags: [flags, or None]
- Human approval: [who approves, at which step, or n/a]
- Support: [as stated in the request, or Unclear: not stated]

Ticket:
- Summary: [decision]: [request title]
- Description: [department, owner, reason, process fix, build approach, missing information]
- Labels: ai-intake, [decision], [department], [risk-review if Rule 6 involves sensitive data]
- Acceptance criteria: [one or two testable criteria]

## Guardrails

- Use only what the request states. Do not fill gaps or assume.
- Turn every Unclear into a question for the requester.
- Use the exact decision labels above.
- Keep the reason to two sentences.
- Show every field, in order. "None" means checked and nothing found. "n/a" means it does not apply.
- Return formatted markdown, not a code block.
- List only the Rule 6 risk categories the request involves. Deeper risks belong in the data-handling review.
- Build the ticket only from the fields above, so the ticket and the triage never disagree.
- Each acceptance criterion must be checkable as done or not done.
