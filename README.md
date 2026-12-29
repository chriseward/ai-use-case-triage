# AI use-case triage skill

A reusable Claude skill that does the first review of an AI idea. Give it one intake request and it returns a decision, the simplest way to build it, the questions still open, and a ticket ready to file.

## Why it exists

AI ideas arrive faster than anyone can review them, and many aren't ready. This skill asks the same six questions of every request:

1. Does a named person own the result?
2. Is there a number to measure against?
3. Is the data named and usable?
4. Does the current process work?
5. What is the simplest approach that does the job?
6. Is there sensitive data, and who approves?

## How it decides

```mermaid
flowchart TD
    A[Intake request] --> B{Already covered by a tool we own?}
    B -- Yes --> T[Use an existing tool]
    B -- No --> C{Broken process?}
    C -- Yes --> P[Fix the process first]
    C -- No --> D{Any other rule failed?}
    D -- Yes --> X[Decline]
    D -- No --> E{Anything unclear?}
    E -- Yes --> Q[Needs more information]
    E -- No --> F[Fund, with the simplest build approach]
```

One principle sits behind the path: a Fail closes a request, and an Unclear keeps it open with questions for the requester.

## What's in the repo

| Path | What it is |
|---|---|
| `SKILL.md` | The skill: rules, decision path, output format and guardrails |
| `examples/requests.md` | Six made-up intake requests |
| `examples/expected-results.md` | The expected decision for each, used for regression testing |
| `docs/build-log.md` | What broke during testing and what I changed |

## Use it

1. Put `SKILL.md` in a folder named `ai-use-case-triage` and zip the folder.
2. Add it as a skill in Claude.
3. Replace the "Tools we own" list with your company's tools.
4. Paste in one intake request.

## How it was built

I set the standards, made the judgment calls and approved every change. AI drafted to my outline. The original went through 16 versions, with regression runs along the way to catch changes that broke something else. The [build log](docs/build-log.md) has the results.

This public version uses general wording, a sample tool list and new examples. It hasn't had its own regression run yet.

## What it doesn't do

It is a first pass, not an approval. A person should review every Fund decision before money is committed.
