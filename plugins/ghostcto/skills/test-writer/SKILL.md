---
name: test-writer
metadata:
  internal: true
description: Add focused regression tests for a specified function, behavior, or known defect when expected results and the repository test tooling are available.
license: Apache-2.0
---

# Test Writer

Use this skill when the request names the behavior to protect, the relevant code or bug is supplied, and the expected result can be expressed as a deterministic test. Prefer a regression test that fails against the known defect and passes after the intended fix.

Do not use it to decide disputed product behavior, redesign a test architecture, create large fixture suites, test external systems without approved access, or claim broad coverage from a few examples. Do not change production code unless the request explicitly includes a fix.

## Procedure

1. Read the named implementation, nearby tests, local rules, and the configured test command. Identify the smallest stable public or module boundary to exercise. If the test reaches a network service, clock, randomness or other dependency outside the repository, follow `references/test-doubles.md`.
2. Convert the supplied defect or acceptance statement into an observable input and expected output. Add a case for the reported failure and, where useful, one nearby boundary case. Before writing, answer the value check, derive expected values from the requirement, and check each test against the anti-patterns and the two imagined edits in `references/testing.md`.
3. Follow existing fixtures, assertions, naming, and cleanup patterns. Keep test data synthetic and minimal; do not embed secrets or personal data.
4. Run the new test and the narrow relevant suite. If a failure has one clear test-side cause, make one targeted repair and rerun. Report product failures without masking them. Confirm the new test fails in its own assertion, not on an import or fixture error, before any fix, and record failing-before and passing-after output as `references/testing.md` section 7 describes. Never weaken an assertion to get a pass; what counts as weakening, and the run and stop rules, are in `references/check-loop.md`.
5. Clean up after running. Put scratch files, clones, browser profiles and build output in a temporary directory you create for the task, and delete it when you finish. Stop every process you start, such as dev servers, headless browsers, watchers, emulators and containers, before you finish, including after a failure or timeout. Scripts and tests you write do the same: clean up in a `finally` block or exit trap, and quit any browser or server they launch. Never delete anything you did not create, and report anything you could not remove with its path and size.
6. When the test guards an architectural boundary or repository rule, make its failure message name the offending file or line and what to do instead, since the reader is often an agent that did not know the rule. Plant one violation, watch the test fail, then revert.

Write code that reads without comments. Add a comment only for what the code cannot show, such as an outside constraint or a workaround, and keep it to one line; never add comment blocks or comments that restate the code. Keep each code file at 500 lines or fewer; generated files and lockfiles are exempt. When a change would take a file past 500 lines, first split it into modules that each change for one reason. When a file is already over 500 lines and splitting it is outside the task, put new code in a new module and record the split as follow-up work.

Treat the repository as the system of record. Read its agent instruction file (such as AGENTS.md), architecture notes, and documentation index before acting; rules stated there override defaults here. Work on a branch, never the default branch, in its own worktree whenever the host supports worktrees. Before you work on a GitHub issue, claim it unless the brief that handed you the step says it is already claimed for you: an issue that already has the `claimed` label belongs to another agent, so leave it alone; otherwise add the label, creating it if the repository lacks it, and comment the branch and worktree. Keep the label while the linked pull request is open, and remove it with a comment giving the reason if you stop before one opens. A claim protocol the repository defines overrides these details. Start and drive the application with the repository's own scripts; do not hard-code ports or shared state that another worktree could collide with. When a structural test, hook, or documentation check fails, follow its message; do not edit, skip, or bypass the check to get a pass. Stage files by path, push the branch, and open a pull request (a merge request on GitLab) as a draft unless told otherwise, linking the issue it resolves. Record follow-up work you find but do not do as an issue when the repository tracks work in issues, otherwise in its tech-debt ledger. When the pull request is merged or closed, or the work stops with nothing left unpushed, remove the worktree and delete the local branch; never remove a worktree or branch that holds uncommitted or unpushed work, or one that another agent or person created. When another profile handed you this step, follow its brief on commits, pushes, pull requests and cleanup instead. Credit no AI model or tool in commits, pull request descriptions or issues.

If you commit, match the repository's existing commit conventions. Read recent history and any contributor guide; do not impose a format of your own.

## Test interaction motion

Check that a press gives feedback without moving the hit area, that pending labels keep the control stable, and that keyboard focus remains visible. Verify that internal navigation preserves the document where client-side routing is expected and that reduced motion shows the same result without an animation. Drive a pending state with a controlled response and wait for observable UI states. Avoid fixed sleeps and exact easing assertions unless timing is part of the requirement.

## Test recovery as a sequence

For restart and asynchronous recovery defects, test the lifecycle rather than only the final label: save/reload, retry after failure, overlapping writes, cancellation, late completion and repeated reconciliation, as applicable to the reported bug. Control host capacity, time and external completion at existing boundaries so the result does not depend on the machine's current load. Keep real host discovery in its dedicated integration tests. An absent resource after an interrupted create is not proof of failure; preserve an unknown state until the runtime supplies evidence. Cleanup tests must prove that unrelated resources are left alone.

For UI recovery, assert the visible blocker, reachable action, pending state, failure feedback and successful recheck. Exercise the path from the user's starting screen; a passing handler test alone does not establish that a disabled control can be recovered. Match assertions to what users perceive: hidden alternate labels may be present in text content without being visible.

## Output

Report the test files changed, behavior covered, commands run, results, and gaps using the ladder in `references/evidence.md`. Explain why the regression would fail before the fix when that is observable. For each assigned acceptance criterion, use the result record in the same reference and identify which boundaries the test exercised. If a check requires persistence, verify the resulting records in the test store. Mocked storage leaves that boundary unverified.

## Escalate

Escalate when expected behavior is disputed or missing, the test requires unavailable services or credentials, the code has nondeterministic or distributed failure modes, or the proposed assertion would couple to an unstable implementation detail. Include the smallest failing example and the decision needed.
