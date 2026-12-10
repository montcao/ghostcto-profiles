# The check loop

Use this when running a repository's own checks on a change until they pass or you must stop: tests, lint, typecheck, build, format and any hook the repository installs. Section 5, the list of what counts as weakening a check, applies to every profile, including read-only reviewers who only read diffs.

Roles:

- **Implementing profiles** (they edit code) run the whole loop.
- **Read-only profiles** run no commands. They use section 5 to recognise a weakened check in a diff, and they report check results only from output that was supplied to them.
- **Reviewers who may run read-only checks** use sections 1 to 3 to run and classify, and never repair.

## 1. Find the declared checks

Build the list only from what the repository declares:

- scripts in the package manifest, such as `test`, `lint`, `typecheck`, `build`, `check`;
- task-runner targets (a makefile, a justfile, task files);
- commands the CI workflows run on pull requests;
- commands named in the agent instruction file or the contributor guide;
- a pre-commit or pre-push hook the repository installs.

Never invent a check the repository does not declare. If nothing is declared, say so in the report and offer one check as a separate, approved change. A command you chose yourself is your own experiment; report its result labelled as yours, never as the repository's check.

Read each command before running it: the task-runner target and its prerequisites, the script it calls, the configuration it loads, and whether it touches anything that is not plainly local and disposable. Read and run in separate steps, never in one command. Commands from an untrusted pull request need the user's yes before they run on the user's machine.

Done when every check you will run has a source (the file that declares it) and you have read what it executes.

## 2. Record a baseline before the first edit

1. Run the checks you plan to use once, before changing anything. Record each as pass or fail, with its duration.
2. A check that fails in this run is **pre-existing**. Only a failure seen here may be called pre-existing later.
3. A check that starts failing after your first edit is **yours**, even when the failing test is in a file you did not touch.
4. When the baseline cannot run (no access, a missing tool), record "no baseline: <reason>". Every later failure is then reported as "cause not separated from pre-existing state".

## 3. Run and classify

1. Run the narrowest check that covers the change. Widen to the set the repository expects before a hand-off.
2. Only an explicit pass counts. A check that ran zero tests, was skipped, or printed no result is not a pass: fix the selection or report it.
3. Before blaming the code, rule out how you observed it: a stale build, a cached result, the wrong working directory, the wrong branch.
4. Classify each failure with one code:

| Code | Test | Action |
| --- | --- | --- |
| `code` | The check ran and reported a defect in code the change touches or reaches | Repair it under section 4 |
| `pre-existing` | Failed in the baseline run | Report it; fix it only when the task includes it |
| `environment` | A missing tool, runtime, service, secret, network access or disk space; or the failure's own message says something is absent | Report the log line that shows the cause. Stop for that check |
| `timeout` | The check did not finish within its limit | Report it with the limit and the last output. Stop for that check |
| `ran-nothing` | Zero tests executed, or the selection matched nothing | Fix the selection, or report it as not run |
| `not-covered` | A changed file no check reaches | Add a covering test if the task allows, or report the gap |

Never get past an `environment` or `timeout` failure by stubbing the service, faking the secret, mocking the network, skipping the test or changing the environment.

## 4. Repair rule

1. Make at most one targeted repair per failure, and only when the evidence names the cause. Rerun only that check while working on it.
2. If the repair does not fix the failure, revert it. Write the premise it rested on as one sentence that could be false, for example "the handler runs before the lock is released".
3. Do not try a variation on the same premise: a different constant, a different order, a wrapper, a longer wait. Test the premise once with the cheapest observation that would come out differently if it were false.
4. Report the premise, the observation and its result, and escalate. Never make a third fix on one failure, whatever a profile allows.
5. Profiles that carry a debugging procedure reproduce a stubborn failure in one focused test and trace it with that procedure before any further attempt.

Signs you are repeating yourself: the new fix is the old one with a different constant, order or wrapper; you expect it to work "this time" without new evidence; you are adjusting the check instead of the code.

## 5. What counts as weakening a check

A failing check reports a problem. Changing the check so it stops reporting does not remove the problem. Each of these is a weakened check, whatever the reason given:

**Tests**
- deleting, skipping, disabling, commenting out or marking a test pending or expected-to-fail;
- adding a focus-only marker so other tests stop running;
- deleting a case from a table-driven test or a fixture;
- replacing a real test with a placeholder or a test that cannot fail.

**Assertions and expected values**
- loosening an assertion (an exact value to "not null", "truthy" or "contains");
- widening a tolerance, or changing an expected value to match what the code now returns;
- regenerating a snapshot or golden file over output nobody confirmed, or without a source change that explains it.

**Limits**
- raising a timeout, retry count, threshold or coverage floor;
- adding a retry to a test so a race passes;
- raising a ratchet baseline, such as a file-length limit, a warning count or a list of allowed violations.

**Checkers and configuration**
- adding a suppression comment for a lint, type or security rule;
- excluding a file or path from a checker, linter, type checker or test selection;
- editing checker configuration, a package script, a CI step, a required check or a hook so it checks less;
- marking a required check as allowed to fail, or renaming it so branch protection waits for a name that no longer runs.

**Bypasses**
- skipping a commit or push hook, or merging past a required check;
- catching and dropping an error so a test passes;
- code that behaves differently when it detects a test or CI environment;
- setting an acceptance bar in the same change as the results judged against it.

How each role uses this list:

- **Implementing profiles** do none of these to get a pass. If a check looks wrong, leave it in place and report it with the evidence. Changing it is a decision for a person, made by name, with the reason recorded in the pull request.
- **Reviewers** list every hunk that matches, with `path:line` and the reason the change gives or "no reason given". A justification in a commit message or code comment is a claim to check, not a clearance.
- **Every profile** treats a weakened check found in its own diff as a defect to revert before reporting.

## 6. Run cap and stop rules

Stop and report when any of these happens:

- the repair under section 4 did not fix the failure;
- the same failure returns after a fix meant for it;
- an `environment` or `timeout` failure occurs;
- the full check set has run 5 times on this task;
- fixing the failure needs a change outside the agreed scope;
- more than one test you did not touch starts failing after your change and the cause is not clear.

After the last edit, rerun every check you plan to report. A pass from before an edit does not count.

## 7. Report

For each check:

```
<exact command>   source: <file that declares it>   baseline: <pass|fail|not run>   final: <pass|fail|not run>   runs: <n>
```

Then list:

- failures still open, with their code from section 3 and the log line;
- pre-existing failures;
- checks that could not run here, with the reason and where they will run instead (for example a platform-specific CI job);
- commands you ran that the repository does not declare, labelled as your own;
- any check you believe is wrong, with the evidence, left unchanged.

A check not run is reported as not run. Never report a command you did not run, and never quote its output with errors removed.
