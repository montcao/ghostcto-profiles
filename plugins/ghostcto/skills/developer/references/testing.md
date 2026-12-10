# Testing: test value and regression evidence

Use this file at three points: before you write a test (the value check), while you write it (expected values, assertions, anti-patterns), and when you run it (failing-before and passing-after evidence). Fakes and mocks are in `test-doubles.md`. The repository's check loop and the list of ways a check can be weakened are in `check-loop.md`.

Terms used below:

- **Behavior**: what a caller sees by using the code's interface: return values, raised errors, state it can read back through the same interface, and effects on systems outside the code (a request sent, a file written, a message queued).
- **Implementation**: everything else: private helpers, internal call order, intermediate data, which internal module did the work.
- **Seam**: the boundary the test drives and observes, such as a public function, a module export, an HTTP route or a command line.
- **Base**: the commit before the defect, or the last commit where the behavior was correct, when one is known.
- **Head**: the current commit, with the defect still present.

## 1. Value check before writing

Answer all four in writing before you add a test. If any answer is missing, extend an existing test instead, or do not add one and say why.

1. **Protects**: which observable behavior, invariant or external contract does the test guard? Name it in one sentence a reviewer could check against the request.
2. **Fails when**: which specific, believable code change makes it fail? "The guard on empty input is removed" is an answer. "Something breaks" is not.
3. **Why new**: why does no existing test already catch that change? Search the nearby tests for the same input and outcome. If a table-driven test (one test body run over a list of input and expected-output rows) or a shared fixture already covers this boundary, add a row there instead of a near-copy.
4. **Seam**: does the test need anything that no production caller needs, such as a new export, a flag, a wrapper or an injection hook? If yes, test at a boundary that already exists. Adding production code for a test is a production change and needs the request to include one.

Record the four answers, plus one sentence on what a pass does not prove, in your report:

```
protects:   <behavior or contract>
fails when: <the regression that turns it red>
why new:    <what existing tests miss, with the file you checked>
seam:       none | <name of the seam and why it already exists>
not proven: <what stays unverified, and what each fake stands in for>
```

Keep this record in the report, not as a comment block in the test file (see "Role notes" at the end).

## 2. Choosing the seam

1. List the callers of the code you are about to test. The seam is the highest boundary those callers use that still runs fast and deterministically.
2. Prefer the boundary the request names. If none is named, prefer the module's public interface over an inner function, and an inner function only when the public path needs services you may not use.
3. Do not test a private function directly when the same behavior is reachable through its public caller. If the private function has no public path that reaches the case, report that instead of exporting it.
4. If you cannot find a stable seam without changing production code, stop and escalate with the smallest example of what you would need.

## 3. Deriving expected values

Write the expected value from the requirement, never from the code under test.

- Take the expected value from the bug report, the acceptance statement, a specification, or a worked example you compute by hand. Write it as a literal in the test.
- Do not call the function under test, or a helper it uses, to produce the expected value.
- Do not repeat the code's formula in the test. If the code sums prices with a loop, the test does not sum prices with a loop; it states that items priced 10 and 5 total 15.
- Choose inputs whose correct answer is easy to verify by hand and differs from the wrong answer. If the bug is an off-by-one in a count, pick an input where the correct and the buggy counts differ.
- If the only source for the expected value is the current behavior of the code, you do not have a requirement. Escalate with the input and the value the code returns now.
- When exact output is the declared contract (a wire format, a file format, a stored golden file the repository maintains), compare the exact output. Regenerate a golden only when the request says the contract changed.

## 4. Writing assertions

- Assert the behavior named in "protects", and only that. One logical outcome per test; several assertion lines are fine when they check one outcome.
- Assert specific values. `is not null`, `is truthy`, "length greater than zero" and "does not throw" pass for most wrong answers. Use them only when the requirement is exactly that.
- For errors, assert the type, code or category a caller uses to decide what to do next. Do not assert the full message text unless the message is the contract.
- When the requirement says an event must not occur, also write a case in which it does occur, so you know the test can see the event. A check that a payment is never charged twice needs a case where one charge is observed.
- For effects outside the code, assert what the outside system received (the request body, the file contents, the queued message), not which internal function sent it.
- Read state back through the same interface a caller uses. Do not reach past the interface (querying a database table directly, reading a private field) when the interface can return the value.
- Never weaken an existing assertion to get a pass. Loosening a value, widening a tolerance, deleting a case, adding a skip or changing the expected value to match what the code now returns all count as weakening; the full list is `check-loop.md`, section 5. If an existing assertion looks wrong, report it with the requirement that contradicts it and let the owner decide.

## 5. The two imagined edits

Judge every test you write, and every existing test you extend, against two edits:

1. **Wrong-result edit.** Picture the production code returning a wrong value, skipping an effect, or doing it twice. The test must go red. If it stays green, look first for an assertion too loose to tell right from wrong, an expected value that came from the code being tested, or a check on values the test set up itself.
2. **Rewrite edit.** Picture the production code restructured (helpers renamed, logic moved, a loop replaced) while every observable result stays the same. The test must stay green. If it goes red, it depends on the implementation.

A test is worth keeping only if it goes red under the wrong-result edit and stays green under the rewrite edit. Fix or remove any test that misses either.

When the break is cheap to make, make it for real instead of imagining it:

1. Change one line of production code to produce the wrong result named in "fails when".
2. Run the new test. Confirm it fails in its own assertion.
3. Revert the change and confirm the file matches its original state (for example, an empty diff for that file).
4. Record the edit you made and the failure it produced.

This is the procedure used to prove a repository rule test (plant a violation, watch it fail, revert), applied to behavior.

## 6. Anti-patterns and how to recognise them

Check each new test against this list. A match means rewrite at the right seam, fold into an existing test, or do not add it.

| Anti-pattern | How to recognise it | What to do instead |
| --- | --- | --- |
| Implementation-coupled | Mocks your own modules; asserts call counts or call order on internal functions; tests a private method; its name says how ("calls the helper") rather than what. It would go red under the rewrite edit in section 5. | Drive the public seam and assert the outcome. Call order is behavior only when an outside observer can see it. |
| Tautological | The expected value is computed by the code under test or by a copy of its logic; a value is compared with itself; a snapshot was produced by running the code and accepted unread. It cannot go red under the wrong-result edit. | Use an independent literal from the requirement. |
| Assertion on test-built data | The test creates an object, passes it through code that does not change it, and asserts on fields it set itself. | Assert on what the code produced. |
| Assertion-free probe | The test runs code and has no assertion, or only "does not throw" where the requirement is a value. It exists to raise coverage numbers. | Add the assertion the requirement implies, or do not add the test. |
| Side-channel verification | The test checks a database row, a log line or a private field instead of reading back through the interface. | Read back through the interface, unless the side channel is the contract (a migration writes this column; the audit log must contain this entry). |
| Copied inventory | The test restates a list from the code (exported names, config keys, a list of routes) so any addition fails it. | Assert the property that matters, such as "every route requires authentication". Keep an exact list only when the list is the published contract. |
| Source grep | The test reads a source file and searches for a string. | Test the behavior. Keep a grep only for a repository rule with no cheaper guard, and give it a failure message that names the file and the fix. |
| Near-duplicate | Same seam, same kind of input, same outcome as an existing test, with a different literal. | Add a row to the existing table or fixture. |
| Per-caller replay | Each caller of a shared helper repeats the helper's own tests. | Test the helper once; test each caller only for what it adds. |
| Production code only tests call | A function, export, flag or wrapper with no production caller, kept alive by a test. Search the repository for the name, excluding test files and folders; zero hits outside tests is the sign. | Do not add one. If you find an existing one, report it as follow-up; removing production code is outside a test-only task unless asked. |
| Horizontal slicing | Writing every test for a feature before running any of them, or several tests up front from an imagined design. They describe a shape, not observed behavior, and tend to pass or fail together for one cause. | Work one test at a time: write it, run it, confirm the failure reason, then move to the next. |
| Timing or order dependent | Sleeps, real clocks, random values without a fixed seed, reliance on test run order or on shared global state. | Control time and randomness at the boundary (see `test-doubles.md`); give each test its own state. |

## 7. Failing-before evidence

A regression test is a test that encodes a known defect. It must be shown failing on the defect before anyone relies on it.

1. Run the new test alone at head, before any production fix. Use the repository's own test command with a filter for the one test.
2. Read the full failure output. Confirm the failure is in the test's own assertion, and that the actual value in the output is the defect described in the request.
3. Classify the failure:
   - **Fails in its assertion, with the defect's value**: valid. Keep the output.
   - **Passes at head**: the test does not reproduce the defect. It may still be a useful passing test for an uncovered contract, but do not call it a regression test. Recheck the input against the reproduction steps once; if it still passes, report that the defect did not reproduce at this seam.
   - **Fails before reaching the assertion** (import error, missing module, fixture error, setup crash, missing environment variable, unavailable service, compile error, timeout): this is a test defect, not evidence. Make one targeted repair and rerun. If it still fails this way, stop and report the error; do not count it as failing-before.
   - **Fails in its assertion with a different value from the defect**: the test asserts the wrong thing or the input is wrong. Correct it once, or report.
4. When a base commit is known and cheap to check out in a separate worktree or temporary directory, run the test there as a control. It should pass. If it fails in its assertion at base, the expected value is wrong. If it cannot run at base for another reason, record "base control unavailable" with the reason.
5. If the request includes the fix, apply it and rerun the same test. Then run the narrow relevant suite. The test should now pass with no other change to it.
6. If the request does not include the fix, leave the test failing, mark it as expected to fail only if the repository has a convention for that, and say so in the report. Do not change production code.

Do not edit the test between the failing-before run and the passing-after run, except for the one targeted repair in step 3, which must happen before the failing-before evidence is recorded.

Record the evidence in the report:

```
failing before: <command> -> <test name> failed: <assertion line, expected vs actual>
base control:   passed | unavailable (<reason>) | not run
passing after:  <command> -> passed | pending (fix not in scope)
nearby suite:   <command> -> <passed/failed counts>
break check:    <edit made and failure seen> | imagined only
```

If failing-before evidence cannot be produced, say why and name the closest check you ran instead, such as a script that reproduces the defect, a command with its output, or a browser step.

## 8. When not to add a test

Add no test, and report why, when the only available test would:

- mostly exercise fakes rather than the code;
- assert current implementation details;
- depend on timing, run order or shared global state you cannot control;
- need large new fixtures or slow infrastructure for a small defect;
- need credentials or services you were not given;
- be deleted as soon as the fix is proven.

No test is better than a test that fails for the wrong reasons or passes for any code.

## 9. Stop rules

- One targeted repair per test-side failure, then rerun. A second failure of the same kind ends the attempt; report it.
- If expected behavior is missing, disputed, or only available from the code itself, escalate before writing the assertion.
- If the defect will not reproduce at the chosen seam after one adjustment, report that rather than moving to a broader or more coupled seam on your own.
- If more than one nearby test fails after your change and you did not touch them, stop and report; do not repair tests outside the request.

## Role notes

- The value record and any issue reference stay in the report. Comments in tests follow the profile's comment rule; where only one-line comments are allowed, do not add a header comment block. A single-line reference to the issue number is allowed only if nearby tests already do this.
- Running a base control needs a second checkout. Use a worktree or a temporary directory you create, and remove it afterwards, following the profile's clean-up step.
- A test-only task adds tests. It does not retire tests or delete production code unless the request says so; report test-only production code and low-value tests as follow-up work.
- A profile that also writes the fix writes the regression test first, records failing-before evidence, then applies the fix (section 7, step 5).
