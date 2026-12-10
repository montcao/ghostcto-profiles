# Debugging procedure

Use this when the task is to fix or diagnose a bug, a failure or a slowdown whose cause is not already proven. Work the phases in order. Skip a phase only when you can say why in the report.

The aim is a fix that rests on evidence from running code. A change that "might help" is a guess, and a guess does not ship.

Roles:

- **Implementing profiles** work every phase.
- **Diagnosing profiles** (triage, review) stop after Phase 5 and report the root cause or the surviving candidates. They run commands only when authorized to run local checks, add a temporary probe only when authorized to edit, and leave no edit behind.

## Before you start

- Redact secrets in everything you show: commands, output, logs and captured requests. Write `<REDACTED>` in their place. Pass credentials through environment variables so they never appear in a command line. Quote only the lines of a log that carry the signal.
- Read the repository's glossary, architecture notes and decision records for the area, if they exist.
- Write down the symptom exactly as reported: the error text, the wrong value, the timing. Every later phase is checked against this sentence.
- Treat the bug report as a claim, not a fact. "The cache is stale" or "the retry is too short" names a suspected cause. Restate it and check it against something you can observe before you build on it.

## Phase 1: Build a pass/fail check

A pass/fail check is one command that fails while the bug is present and passes once it is gone. Without one, you cannot tell a fix from a coincidence. Spend most of your effort here.

Try these in order and take the first that reaches the bug:

1. A failing test at whatever level reaches the faulty path: unit, integration or end to end.
2. A request script against a locally running server.
3. A command-line run with a fixture input, compared against a known good output.
4. A headless browser script that drives the page and asserts on the page, console or network.
5. A replay: save a real request, payload or event log to a file and feed it through the code path alone.
6. A small throwaway harness: one function call into the faulty path with its dependencies stubbed.
7. A randomized loop: run many generated inputs and look for the bad output, when the bug is "sometimes wrong".
8. A bisect script: when the bug appeared between two known versions, script "build at version X, run the check" and let version control bisect with it. Return the working tree to its starting commit afterwards.
9. A differential run: feed the same input to the old and new version, or to two configurations, and compare outputs.
10. A guided manual script, last: when a person must click or sign in, write a script that prints one instruction at a time, waits for them, and records their answers as `KEY=value` lines you can read. Never have it capture a password; leave signing in as a plain step.

Then tighten the check:

- Faster: skip setup the bug does not need, cache fixtures, narrow the test selection. Aim for seconds.
- Sharper: assert the reported symptom, not "it did not crash".
- Repeatable: fix the clock, seed random numbers, isolate the filesystem, stub the network.

For a bug that appears only sometimes, raise the failure rate instead of chasing a clean repro: run the trigger 100 times, run in parallel, add load, or add delays to widen a timing window. A check that fails half the time can be worked with. One that fails 1 time in 100 cannot; keep raising the rate.

Phase 1 is done only when all of these hold, and you have run the command at least once and kept its output:

- [ ] It runs the real faulty path and asserts the reported symptom.
- [ ] It gives the same verdict on every run, or a stated, high failure rate for a flaky bug.
- [ ] It finishes in seconds.
- [ ] It runs without a person, or through the guided manual script.

If you cannot build such a check, stop. Report what you tried and ask for one of: access to an environment that reproduces the bug, a redacted captured artifact (log, request recording, crash dump, screen recording with timestamps), or permission to add temporary logging in a shared or production environment. Do not form hypotheses without a check. If you notice you are reading code to build a theory before the check exists, stop and return to Phase 1.

## Phase 2: Reproduce and minimise

1. Run the check and watch it fail.
2. Confirm it fails with the reported symptom, not a different failure nearby. A different failure leads to a different fix.
3. Run it several times and confirm the verdict holds.
4. Record the exact failure output for comparison later.
5. Minimise. Remove one input, caller, setting, data row or step at a time. Rerun after each removal. Keep a removal only if the check still fails.

Minimising is done when every element left is needed: removing any one of them makes the check pass. The smaller the repro, the fewer suspects in Phase 3, and it becomes the regression test in Phase 5.

## Phase 3: Rank hypotheses

1. Write 3 to 5 candidate causes before testing any. One candidate alone anchors you on the first idea that fits.
2. Make each one falsifiable, meaning it predicts an observation that could prove it wrong. Use this shape: "If A is the cause, then changing B makes the failure go away, and changing C makes it worse." A candidate without a prediction is a hunch; sharpen it or drop it.
3. Rank them by likelihood and by how cheap they are to test. Prefer the test that rules out the most candidates at once, like a binary search over the problem.
4. Seed the list from evidence: a trace of the affected path, recent history of the files involved, and what changed between a working and a failing version.
5. Include the ranked list in your report or hand-off. If someone is available who knows the area, show it to them before testing; they may rule out or re-rank candidates. Do not wait for an answer if none comes.

## Phase 4: Test one variable at a time

Each probe maps to one prediction from Phase 3. Change one thing, rerun the check, record the result, then change the next.

Prefer, in order:

1. A debugger or interactive shell at the point that separates the candidates.
2. Targeted log lines at the boundaries where the candidates predict different values.
3. Never log everything and search afterwards.

Tag every temporary log line, assertion or probe with one unique marker for this task, such as `DEBUG-7f3a`. Cleanup is then one search. An untagged probe tends to survive into the commit.

For a slowdown, logs usually mislead. Measure a baseline first with a timer, a profiler or a query plan, then bisect between a fast and a slow version against that measurement. Fix only after the measurement names the slow part.

When a probe refutes a candidate:

- Cross it off and note the evidence.
- Revert every edit that candidate motivated, including "while I'm here" changes made on its strength. Only edits backed by a surviving candidate stay.

Stop the phase when one candidate survives and you have observed its mechanism in the running code, not just inferred it.

## Phase 5: Find the root cause

The root cause is the earliest point where the code made a wrong choice: it acted when it should not have, or it met a state it is supposed to cope with and did not. The symptom often shows up somewhere later.

1. Start at the symptom and keep asking what caused the step before it. Stop when you reach a line of code that chose wrongly.
2. Decide whether the system is allowed to reach the state that set off the failure.
   - Legitimate, such as an empty list or a slow network: handle it where the code broke.
   - Not legitimate, such as a negative count or a missing required field: a check at the crash site hides the bug. Find and fix what produced the state.
3. Check for the same fault elsewhere: search for the same pattern. Fix other instances inside the task's files; report the rest with their paths.
4. If the deciding fact took a long dig, propose in the report something cheap that would have exposed it immediately, such as a clearer error message, an assertion or a log field. Do not add it unless it is in scope.

Patterns that hide a bug instead of fixing it, and how to recognise them:

- **Guard at the crash site**: a new `if (x == null) return` where `x` should never be null.
- **Retry or longer timeout**: the operation fails for a reason, and repeating it just fails later or less often.
- **Swallowed error**: a new catch block that logs or ignores the error and carries on.
- **Clamp or default**: forcing a bad value into range, or substituting a default, so the wrong value travels on silently.
- **Discarded state**: clearing a cache or resetting state to make the symptom vanish without knowing why it went wrong.

Each one is acceptable only when the system is allowed to reach the state it covers, and you can say why.

## Phase 6: Regression test, then fix

Write the test before the fix, at the right seam. A seam is a place where a test can drive the code without editing it, such as a public function, a module boundary or an HTTP endpoint. The right seam reproduces the bug the way it occurs in real use. A seam that is too shallow, such as a single-caller unit test for a bug that needs two callers, gives a passing test that proves nothing.

1. Turn the minimised repro into a test at the right seam.
2. Run it and watch it fail with the recorded symptom. If you forced the failure by changing code or a fixture, compare against an untouched copy to confirm the change took effect.
3. Make the smallest change the evidence supports. Every changed line traces to the confirmed cause.
4. Run the test and watch it pass.
5. Rerun the Phase 1 check against the original, un-minimised scenario, on the same surface where the bug was reported: same page, command or endpoint. A unit test passing shows one branch behaves; it does not show the bug is gone.
6. "Inconclusive", or a pass on a different surface, is not a pass. Report it as such.

If no right seam exists, do not write a shallow test for show. Record that the code's structure prevents locking the bug down, and say which seam would be needed. That is a finding for the report and follow-up work.

## When a fix fails

1. Make at most the number of repairs the profile allows, one for most profiles, and only on a candidate the evidence supports.
2. When a repair fails the check, revert it fully. A failed fix is evidence. Write down, in one sentence that could be false, the assumption it rested on (the premise). Example: "The handler runs before the lock is released."
3. Do not try another fix on the same premise. Test the premise once instead: find the cheapest observation that would come out differently if it were false, and make it. Look at which cases fail, not only how badly; a pattern in who fails often names the real cause.
4. Report the premise, the observation and its result, and escalate. Never make a third fix, whatever the profile allows.

Recognise these signs that you are repeating yourself:

- The new fix is the old fix with a different constant, order or wrapper.
- You expect it to work "this time" without new evidence.
- You are adjusting the check rather than the code.

## Phase 7: Clean up and report

Before calling the task done:

- [ ] The Phase 1 check passes against the original scenario.
- [ ] The regression test passes, or the missing seam is recorded.
- [ ] A search for the task's probe marker finds nothing.
- [ ] Throwaway harnesses, fixtures and scripts are deleted, or moved to a clearly marked location if the task asks to keep them.
- [ ] Edits motivated by refuted candidates are reverted. The diff holds only the fix and its test.
- [ ] Version control is back on the branch and commit you started from, if you bisected.

Report:

- What was broken: the symptom, in the user's terms.
- The root cause, and the candidate that proved correct, so a later reader learns it. Put it in the commit or pull request message too.
- The fix and the files changed.
- How you verified it: the check command, with its failing output before the fix and passing output after, redacted.
- Candidates ruled out and the evidence for each.
- Other instances of the same fault left outside scope, the missing seam if any, and the always-on signal you would propose.
