# Running slices with workers

Use this when a plan has several slices and the host can run subagents, called workers here. It adds detail to the coordinating profile's Delegation and Verify before reporting rules and does not replace them. Without subagents, or without the user's permission to use them, follow the same order one slice at a time yourself, and do not describe the work as parallel.

## 1. Before starting any worker

- The plan is approved, and every slice has an owner profile, its blocking edges, its acceptance criteria and, where needed, its rollback plan (see `planning.md`).
- Save the approved plan where workers can read it: the repository's plans folder, or a file in the task's temporary directory when the user asked for no files in the repository.
- Create an integration branch for the whole plan from the default branch, in its own worktree when the host supports worktrees.
- Run the repository's checks on the integration branch once and record the result. A check that already fails is a fact for every worker to know, not a failure to blame on one.

## 2. Pick the frontier

The frontier is every slice whose blockers are all merged into the integration branch.

- Start workers only for frontier slices.
- Two frontier slices run at the same time only when their file lists do not overlap. When they overlap, run one and hold the other.
- Each file has one owner at a time. Shared files such as a lockfile, a routes table or a schema belong to one slice; other slices wait for it.
- Stop adding workers when the host or the user sets a limit. Cost and model choice stay with them.

## 3. One worker per slice

- Start a fresh worker for each slice. Do not reuse a worker that finished another slice; its context holds details the new slice does not need.
- Give each worker its own checkout on its own branch, made from the current tip of the integration branch. On hosts with git worktrees, that is one worktree per worker. On hosts without them, run slices that touch the same repository one at a time.
- Before the worker starts, confirm its branch is based on the integration branch tip. If not, recreate it.
- Workers start the application with the repository's own scripts and do not hard-code ports, database names or other shared state that another worker could collide with.

## 4. Brief by pointer

A worker knows only what the brief says. Point to the sources instead of copying them, so the brief stays short and nothing drifts from the original.

Use the brief template from the profile's Delegation section, with these lines added:

```
Plan:         <path to the saved plan>; your slice is #<n>
Branch:       <worker branch>, based on <integration branch> at <commit>
Read first:   <paths to the decisions, notes or earlier commits this slice builds on>
Blocked by:   <slices already merged that this one builds on>
Issue:        <#n>, already labeled `claimed` for this worker; do not claim it again
```

- Copy a passage into the brief only when the worker cannot read the source, such as a decision made in conversation that is not yet written down. Write it into the plan first when you can, and point to it.
- Keep the Files, Acceptance, Constraints and Cleanup lines in full. Pointers do not replace them.
- The Acceptance line lists the slice's numbered criteria from the plan.
- When a lookup is needed by several slices, run it once, save the notes in the task's temporary directory, and point every worker to them. Delete the notes at the end with the rest of the temporary directory.

## 5. When a worker reports done

For each finished slice, in this order:

1. **Bring it up to date.** The worker's branch takes in the current integration branch tip, and its acceptance criteria are rerun there. A conflict goes back to the worker, or to a fresh worker with the original brief and the conflict.
2. **Verify.** Apply the profile's Verify before reporting rule: read the diff, rerun the criteria yourself, reject changes outside the slice's files or constraints, and check that the worker left no process or temporary directory behind.
3. **Commit.** Hand the worker's checkout to `ghostcto-committer` when the host lists it. Workers do not commit unless the brief's Constraints line says so.
4. **Merge** the slice into the integration branch, one slice at a time.
5. **Recheck.** Run the repository's checks on the integration branch after each merge. If they fail, the last merge caused it until shown otherwise; undo that merge or send a fix before merging anything else.
6. **Recompute the frontier.** Start workers for the slices this merge unblocked.

## 6. Failures and retries

- A slice that fails its criteria goes to a fresh worker with the original brief, every later instruction you gave, and the failed worker's report and branch. Resume the same worker only when the work depends on something that lives only in it, such as uncommitted changes or a running process.
- After a slice fails twice, stop starting workers on slices that depend on it, and re-plan as the profile requires.
- A worker that escalates gets an answer only when the plan settles the question. Otherwise the slice is blocked and the question goes to the user.
- Never report a slice as done because its worker said so. Each slice is **done** with its evidence, **done, unverified** with what is missing, or **blocked** with what would unblock it.

## 7. Finish

When every slice is merged:

1. Run the full set of repository checks on the integration branch and every slice's acceptance criteria once more.
2. Review the combined diff against the Engineering standards. Slices that were each acceptable can together copy a rule or add a second way to do one task.
3. Run `ghostcto-security` when any slice touches credentials, auth, personal data, payments or public exposure.
4. Push the integration branch and open the pull request as a draft, as the profile's ground rules say.
5. Remove each worker's worktree and local branch once its work is merged. Never remove one that holds uncommitted or unpushed work, or one another agent or person created.
6. Report each slice with its owner, outcome and evidence, in the profile's Output format.
