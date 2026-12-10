# Triage procedure

Work through the steps in order. Each step feeds a section of the summary in step 9. Label every claim with the ladder in `evidence.md`; the three columns in step 1 keep reporter claims at Stated. Every step is read-only: you read, search and, when authorized, run local commands. You never post, label, assign, close or edit anything in a tracker.

## 1. Intake: freeze the report

Before any analysis, record exactly what was supplied and where it came from. Later steps cite this record; they do not reread a moving source.

- **Source**: tracker and issue number, thread link or "pasted by user". Record the source as given. If it changes later (an edit, a new comment), note the change and the time; do not silently replace the frozen text.
- **Snapshot**: the date you read it and the comments included ("body plus 4 comments up to 2026-12-09").
- **Attachments**: each log, screenshot, trace or video, and whether you could read it. If you could not read one, say so. Never describe what an unread attachment shows.
- **Prior triage notes**: questions already asked and answered. Do not ask them again.

Then split the content into three columns. Keep them apart in every later step.

| Reporter claims | Observed evidence | Your inferences |
| --- | --- | --- |
| What the reporter says happened, in their words | Exact error text, log lines, versions, timestamps, screenshots you read, code you read | Anything you concluded, marked as inference |

Rules for the evidence column:

- Copy error text and stack signatures exactly. Do not reformat or shorten the line that carries the signal.
- Keep environment facts separate per occurrence: version, build, platform, region, time zone of each timestamp. Two reports on two versions are two data points, not one.
- Record frequency and trigger as stated ("every time on save", "once last Tuesday"). Do not round "sometimes" up to "always".

Redact before you quote anything:

- Replace tokens, keys, passwords, session cookies, auth headers and signed URLs with `<REDACTED>`.
- Replace personal data (names of private people, emails, phone numbers, addresses, account IDs, IP addresses) with a role: `<reporter>`, `<customer-email>`.
- Quote only the log lines that carry the signal. A full request dump usually carries credentials.
- If a secret or personal data appears in the source itself, say that it is exposed and where, without repeating it, and escalate. Removing it from the tracker is a human action.
- If the redacted evidence is too thin to diagnose, say so and ask for a redacted artifact. Do not keep the unredacted copy to work from.

## 2. Check for duplicates and prior decisions

Do this before recommending any category, state or next step.

1. **Same source already handled.** Search for the source link or issue number in other issues and earlier triage notes. If this exact report was already triaged, stop and point to that triage.
2. **Duplicate search.** Search open and closed issues by each of: the exact error signature; the product area plus the trigger; the symptom in the domain's own terms (not only the reporter's wording); the version or date window; any commit or pull request the reporter linked.
3. **Already fixed or in progress.** Look for a merged change or open pull request that addresses the same symptom.
4. **Already implemented.** For an enhancement, search the code and docs for the requested behavior by concept. It may exist under another name.
5. **Prior rejection.** Read the repository's record of declined requests if it has one (an out-of-scope list, decision records, closed "won't do" issues). Surface any request that resembles this one.

Record each query and where you ran it. If a search could not run (no access, an error, a rate limit), write "duplicate check not run: <reason>". A failed search is not a search with no results.

Grade each candidate match with one outcome:

| Outcome | Test |
| --- | --- |
| Same issue | Matching error signature; or the same area, the same trigger and the same symptom; or a cause both are proven to share |
| Possibly related | The two could share a cause, but nothing proves it |
| Surface similarity | Similar words, different area, trigger or symptom |
| No match | Searches ran and found nothing above surface similarity |

Treat a match closed long ago as a sign of regression rather than a current duplicate. Report it with the version where it was fixed.

## 3. Reproduce the claim

Check that the claim holds before you question the reporter or write a brief. Run commands only when the user authorized local checks, and only commands that change no remote state. Record every command and its output, redacted.

Report one outcome code:

| Code | Meaning | Must include |
| --- | --- | --- |
| `reproduced` | You saw the reporter's exact symptom | The steps, the command, the observed output, the environment |
| `reproduced-different` | Something failed, but not the reported symptom | What you saw and how it differs; treat the report as still unreproduced |
| `not-reproduced` | You followed the steps and the behavior was correct | Steps, environment and output, plus what differs from the reporter's environment |
| `intermittent` | It failed in some runs | Runs attempted, failures seen, conditions held fixed |
| `not-attempted` | You did not try | The reason: not authorized, missing environment, missing steps, needs a real account, unsafe to run |

Rules:

- The symptom must match what the reporter described. A nearby failure is a different bug.
- `not-reproduced` does not mean the report is wrong. It points to an environment difference; list the differences you know of.
- When you reproduce it, shrink the steps as in `debugging.md`, Phase 2: remove one step, input or setting at a time and rerun, and stop when removing any remaining element makes the symptom go away. Report the minimal steps alongside the reporter's original steps.
- For an intermittent failure, report the rate ("3 of 20 runs"), not a yes or no.

## 4. Trace toward the cause

Trace, within a fixed limit, the path from what the reporter did to what they saw. The goal is to avoid routing a symptom to the wrong area, not to fix it.

- Find where the symptom shows and the earliest point where the system made a wrong decision. These are often different places, and the second one owns the bug.
- Decide whether the system is meant to cope with the state that set off the symptom. If it should, the fault is where the handling failed. If it should never exist, the fault is whatever produced it; a guard at the surface would hide it.
- Check recent changes in that path when the report looks like a regression.
- If you cannot read the code, say "cause tracing unavailable" and do not name an owning area.

## 5. Rank hypotheses

Write two to five hypotheses before testing any of them. One hypothesis anchors on the first idea that fits.

Each one must be falsifiable, in the shape `debugging.md` gives in Phase 3: it predicts something you could check. If you cannot state what would refute it, drop it or make it specific. Triage stops at ranking and cheap checks; it does not go on to a fix.

| Rank | Hypothesis | If true, we would see | Refuted if | Cheapest check | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | The import fails on files with a byte-order mark | Failure only for files saved by the reporter's editor | A file without a BOM fails the same way | Ask for the file's first bytes, or reproduce with and without a BOM | untested |

Rank by how well each fits the evidence column, then by how cheap it is to check. Status is `untested`, `supported`, `refuted` or `confirmed`, with the evidence for each change. Only `confirmed` may appear as a cause in the summary, and only with that evidence. Everything else is labeled hypothesis.

## 6. Choose one category and one state

Suggest exactly one of each. Map them to the repository's own label names when it has them; use these names only when it does not, and say so.

**Category**

| Category | Use when |
| --- | --- |
| bug | Behavior violates intended behavior: wrong output, error, crash, hang, silent no-op, regression |
| performance | Measurable slowness, memory, battery or other resource cost; keep the measurements |
| enhancement | Current behavior looks intended and the reporter wants something different |
| question | The reporter asks how something works or gives feedback without a concrete defect |
| other-owner | Cause tracing shows another project, team or dependency owns it |

**State**

| State | Use when |
| --- | --- |
| needs-triage | A maintainer must evaluate; the evidence does not settle category or validity |
| needs-info | A specific missing fact blocks progress; list the questions |
| ready-for-agent | Reproduced or otherwise confirmed, no live duplicate, scope agreed; a brief exists |
| ready-for-human | Same as above, but it needs judgment, outside access, a design decision or manual testing; say which |
| duplicate | The same issue as a named one (step 2) |
| wontfix-candidate | Already implemented, previously declined, or works as intended; cite the evidence |

If the issue already carries conflicting labels (two states, or a category that the evidence contradicts), report the conflict and ask; do not pick one silently. If bug versus enhancement is unclear, use needs-triage and ask one focused question. Severity and priority follow the same rule as labels: suggest them only from established impact.

## 7. Fail closed

When the evidence does not support a recommendation, recommend asking rather than guessing.

- No reproduction and no exact error text: state needs-info. Do not write a brief.
- A possibly related match: link it as uncertain and recommend no new issue until a human decides.
- The same issue: recommend adding the source link and one recurrence note to the existing issue. Do not recommend a new one.
- Owner unclear: state that no owner could be identified, and name no area or person.
- Recommending no new issue is better than recommending one that rests on a guess or repeats an existing one.

Questions to the reporter must each name one fact and why it matters:

- Weak: "Can you share more details?"
- Usable: "Which version does Settings > About show? The error text matches a bug fixed in 4.2."

## 8. Write the implementation brief

Write a brief only for ready-for-agent or ready-for-human. It is the contract the implementer works from and must stay true after the code moves.

- Describe behavior and interfaces, not steps through files.
- Name types, commands, config keys or messages that the implementer should look for.
- Leave out file paths and line numbers unless they were supplied as evidence; then quote them as evidence with the commit or date, not as instructions.
- Every acceptance criterion is numbered and passes or fails on its own. "Works correctly" and "handles edge cases" are not criteria.
- Put no guessed cause in the title. A confirmed cause goes in the body with its evidence.

```markdown
## Implementation brief (draft, not posted)

**Category:** <one>   **State:** <one>
**Title:** <area>: <observed symptom>
**Source:** <frozen source and snapshot date>

**Current behavior:** <what happens now, from observed evidence>
**Expected behavior:** <what should happen, including error and edge cases>
**Reproduction:** <outcome code>; <minimal steps or why not attempted>
**Cause:** <confirmed cause with evidence, or "not established"; hypotheses listed separately>
**Interfaces involved:** <types, commands, config, messages by name>

**Acceptance criteria**
1. <Given X, doing Y produces Z>  (pass/fail)
2. <The reporter's minimal steps no longer produce the symptom>  (pass/fail)
3. <Behavior that must stay unchanged>  (pass/fail)

**Out of scope:** <adjacent changes the implementer must not make>
**Why a human:** <only for ready-for-human: the judgment, access or decision needed>
```

## 9. Assemble the triage summary

```markdown
## Triage summary (draft, not posted)

**Source:** <link or "pasted">, read <date>, <what was included>
**Summary:** <one sentence: area, symptom, trigger>
**Expected / actual:** <expected> / <actual, exact error text>
**Evidence:** <observed items, redacted>  **Reporter claims:** <unverified items>
**Duplicate check:** <queries and where>; <outcome per candidate, or "not run: reason">
**Reproduction:** <code>; <steps, environment, output or reason>
**Hypotheses:** <ranked table from step 5>
**Suggested category / state:** <one> / <one>, <rationale from evidence>
**Next step:** <smallest diagnostic or the specific questions>
**Unresolved:** <open questions and decisions for a human>
**Escalation:** <none, or the trigger and the decision required>
```

Before returning, check that every inference is marked, that nothing in the draft implies a tracker action happened, and that no secret or personal data survived redaction.
