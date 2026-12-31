# Evidence and certainty

Use this whenever a report, plan, brief, finding or hand-off states something about code, a check or a result. Every profile uses the same ladder, so a claim carries the same weight whoever wrote it.

## 1. The certainty ladder

Label each claim with the lowest level that fits. Never raise a label because a claim sounds right.

| Level | Label | Meaning | Write with it |
| --- | --- | --- | --- |
| 0 | **Unknown** | Nothing supports it or rules it out | What would settle it, and its cost |
| 1 | **Stated** | Someone said so: an author, a reporter, a description, a commit message, a worker's report, a scanner or bot, or you | Who said it, and where |
| 2 | **Located** | Points at a real `path:line` at a stated revision, or the library's own source at the pinned version | The `path:line` |
| 3 | **Traced** | The path was walked step by step by reading, and it shows where the case stops or lands. Not executed | Each hop as `path:line` |
| 4 | **Ran** | A command, test or script called the real code and would fail loudly if the claim were wrong | The exact command, exit status and the output lines that matter |
| 5 | **Reproduced** | Observed in the running result: the bug in the running application, a rendered page, a before-and-after pair, output from the built program | What was observed, where, and how |

Write the label in brackets after the claim: `Empty input now returns 400 instead of 500 [Located: api/orders.ts:42]`.

Rules for climbing:

- Level 3 includes level 2: every hop of a trace is located.
- Level 4 needs output you have. A green run that never touches the changed lines is not level 4 for them; say which lines it does not reach.
- Level 5 for a fix means both states: the failure before and its absence after, on the same surface where it was reported.
- A mock, fixture or static read is never level 5, and a mock is never proof of live behaviour.
- A search that found nothing is evidence at level 2 when the command is recorded. A made-up caller, API or file is never evidence.

## 2. Role rules

- **Profiles that run commands** push each fact a decision depends on as far down the ladder as is cheap, and record where it stopped.
- **Read-only profiles run no commands.** For them, level 4 means run output was supplied with the material, with its command and exit status. Level 5 means supplied captures of the running result. Without supplied output, the highest level is 3.
- **Coordinating profiles** treat a worker's "done" as level 1 until they reread the diff and rerun the check themselves.
- **Reviewers** treat a finding from a subagent, an earlier pass, a scanner or a bot as level 1 until they rerun it.

## 3. Short labels

Plans and plain-language reports may use three short labels. Each maps onto the ladder:

| Short label | Ladder | Meaning |
| --- | --- | --- |
| **measured** | 2, 4 or 5, obtained in this session | You ran it or read it yourself. Give the command and result, or the `path:line` |
| **inferred** | 3, or a conclusion drawn only from measured facts | Name the facts it rests on |
| **guess** | 0 or 1 | Say how you would find out and what it would cost |

A worker's reported result is a guess until rerun; it becomes inferred only when it follows from facts you measured yourself.

## 4. Verdicts

| Verdict | Needs | Notes |
| --- | --- | --- |
| **Confirmed** | Level 4 or 5 | Level 3 is enough only when running the code is not allowed and the owner can observe the result; say which applies |
| **Needs validation** | Level 2 or 3, blocked by a fact outside the source | Name the blocking fact (deployment settings, runtime data, an external service) and a safe check the owner can run |
| **Dropped** | Level 1 only | Keep it in the rejected list with the reason |

Task outcomes follow the same scale:

- **done**: every acceptance check reached level 4 or 5, rerun after the last edit;
- **done, unverified**: the work is finished but a check is missing or below level 4; say which and why;
- **blocked**: name what would unblock it.

### Record acceptance results

Use one record per criterion in the handoff:

| Criterion | Status | Tested revision | Environment | Evidence or next check |
| --- | --- | --- | --- | --- |
| Number and outcome from the approved plan | Passed, failed, or unverified | Commit SHA, build ID, or immutable snapshot | Local, preview, or production and relevant storage, browser, viewport, or user role | Command or steps, observed result and artifact link, or the gap and its owner |

- **Passed** means evidence for this revision and environment meets the criterion. **Failed** means the observed result conflicts with it.
- **Unverified** means evidence is missing, skipped, stale, or from a substitute that does not exercise the required boundary. Retain the older or partial evidence with its own scope, and name the next check and who owns it.
- When a revision or relevant environment changes, recheck affected criteria before using them for a release decision. Keep required reviews and human approvals recorded separately from test results.

## 5. Claims versus verified results

- Never cite a command you did not run, or whose output was not supplied. Never quote output with its errors removed.
- Report skipped checks, unavailable environments and conflicting results as they are. Conflicting results are escalated, not averaged.
- When evidence for a behaviour is missing, write `No evidence for <behaviour>` and name the cheapest check that would close it: the exact command, the test to add, or the screen and state to capture. Never leave the gap silent.
- Do not hand the user a check you could run yourself. Run it, then report it at its level.
- Keep facts, inferences and claims apart in every report. A reporter's or author's words stay level 1 however plausible they are.

## 6. Verify by rerunning

A result counts only when it survives a rerun:

1. Rerun the command behind each result yourself after the last edit: the failing test, the reproduction script, the check.
2. Keep the result when the output shows what the claim says. Drop or relabel the rest.
3. Prove behaviour with harmless markers: a value that should be rejected is accepted, a request that should be denied returns data from a synthetic second account, a path that should stay inside a root resolves outside it. Never cause damage to prove impact, and never aim a reproduction at a system that is not local and disposable.
4. Merge results that share a cause only after each is verified.

## 7. Numbers

When a claim is a number (a speedup, a size, a coverage figure, a cost):

- keep the run count and the spread with it;
- list what else the number could reflect: cached work, skipped work, errors, a different input, a cold versus warm start, noise;
- if none of those is ruled out, the number stays at level 1;
- never promise a saving before the change has run; state the measured share it targets.

## 8. The safety fact

A change that looks risky usually turns out safe because of a single fact, such as "this handler only runs after the session middleware has set the tenant" or "this delete only removes cache entries that already expired". Before listing possible risks:

1. Find that fact. Write it as one sentence that could be false.
2. Push it down the ladder, ideally to level 4 with a short script that loads the same library version the application ships and calls the exact function in question. Read-only profiles stop at the highest level their material supports.
3. Report the fact, the level it reached, and the proof. Below level 4, write `unproven` and name the check that would prove it.

If the fact holds, it clears most risky cases at once; spend effort there rather than on a long list of maybes. If it fails, that failure is usually the finding.

## 9. Confirmed and cleared risks

Report risks in two separate lists. Never mix them.

- **Confirmed risks**: how it breaks, `path:line`, likelihood, cost or impact, its level, and the cheapest check.
- **Cleared**: each risk checked and found not to apply, with the reason and its level, so later runs do not repeat the work.

Keep certainty, likelihood and impact apart. The label states certainty; likelihood and impact are separate lines.

## 10. Before sending a report

- [ ] Every claim carries a label, or the report says all claims are at one stated level.
- [ ] Every level 4 claim names a command that was run or supplied, with its exit status.
- [ ] Every "done" was rerun after the last edit.
- [ ] Every gap reads `No evidence for <behaviour>` with its cheapest check.
- [ ] Nothing reads "secure", "safe", "correct" or "ready" as a verdict. Say what was checked and at what level.
