# Pipeline audit

The pipeline audit answers "why is CI slow or costly, and what would change that?". Getting the repository's own checks green on a change is the loop in `check-loop.md`. Hardening and rerun safety live in `workflow-hardening.md`.

An audit is a report. Do not edit workflows, scripts or runner settings during an audit unless the user asked for fixes. Present findings, then wait for a yes before changing anything.

## Step 1: Inventory

List every workflow file and, for each one, record:

- Triggers: which events, branches, paths and tags start it.
- Jobs: name, runner type and size, `needs` edges, matrix axes, timeout.
- Steps that install, restore or save caches, build, test, upload or download artifacts, publish or deploy.
- Concurrency settings at the workflow and job level.
- Which checks branch protection marks as required, by their exact names.

On GitHub Actions, read `.github/workflows/*.yml`, any reusable workflows they call through `uses: ./.github/workflows/...`, and any composite actions under `.github/actions/`. Read the scripts each step calls; a one-line `run: make ci` can hide most of the pipeline.

## Step 2: Measure before proposing

Use run history, not guesses. Collect, for a recent window such as the last 14 days or the last 50 to 100 runs of each workflow:

- Wall time from trigger to the last required check finishing, per pull request. Report the median and a high percentile such as p90.
- Per-job durations, queue time, and step durations for the slowest jobs.
- Failure, cancellation and rerun counts per job.
- Runner minutes per job and per workflow, split by runner type when sizes differ in price.
- Cache hit and miss counts, and time spent restoring and saving.

On GitHub Actions, run, job and step timings come from the runs API (`gh run list`, `gh run view --json jobs`, or `gh api repos/{owner}/{repo}/actions/runs/{id}/jobs`). Billing reports give minutes by runner type. Reading these needs a token; if none is available, say the audit is static only and mark every timing claim as unmeasured.

Rules for numbers:

- Report measured values and say where each came from.
- Do not promise "saves N minutes". State the measured share of the critical path a job holds; the saving is only known after the change runs.
- Mark partial data plainly: a truncated window, a missing token, an estimate from minutes instead of timings, a sample too small to trust.
- Do not compare a cold run with a warm one.

## Step 3: Map the critical path

The critical path is the longest chain of `needs` edges from trigger to the last required check. Only work on that chain shortens pull request wall time; work off it only saves money.

For each pull request run:

1. Draw the job graph from `needs`.
2. Put the measured duration and queue time on each node.
3. Find the longest chain. Name each job on it with its share of the total.
4. Check for jobs that wait on another job without using its outputs, artifacts or result. A lint, format or type-check job gated behind a full build or test run is a common case. Before removing the edge, check whether the wait was used on purpose to skip work when an earlier job fails.
5. Check the longest single job. If its median is long and its work splits cleanly, consider sharding. If shards already exist, compare their durations; a slow tail shard sets the pace for all of them.

## Step 4: Caches

For each cache step, record and check:

- **Key.** What goes into it. A key built from the lockfile hash and the runtime version is stable. A key that includes the commit SHA, a timestamp or the run ID misses on every run and only adds save time.
- **Restore keys.** Whether a partial match is allowed, and whether a stale partial restore can break the build. A dependency cache can usually take a prefix match; a build-output cache often cannot.
- **Scope.** On GitHub Actions, caches are scoped by branch, and a pull request can read caches from its base branch. A cache saved only on pull request branches is rarely reused. Save on the default branch.
- **Save cost.** Time spent saving on every pull request run. If the save takes longer than the restore saves, save only on the default branch or drop the cache.
- **Size and churn.** On GitHub Actions, a repository has a total cache quota; old entries are evicted when it fills. Many large, rarely reused entries push out the useful ones.
- **Uncached installs.** A dependency install with no cache and no lockfile-based fast path, run on every job. Check whether the package manager's own cache or the setup action's built-in cache option covers it before adding a separate cache step.

Do not report a cache as worthwhile without a measured hit rate and the time a hit saves.

## Step 5: Concurrency and cancellation

- Pull request workflows should cancel an older run for the same pull request when a new commit arrives. On GitHub Actions, set `concurrency` with a group that includes the workflow name and the pull request number or ref, and `cancel-in-progress: true`.
- Check that the group key cannot collide across unrelated runs. A group made only of the workflow name cancels runs on other branches.
- Never cancel a release, publish, deploy or migration run in progress. Give those a group that queues (`cancel-in-progress: false`) so a second run waits. Stopping a production deployment partway through a stateful step can leave it in a state no rerun repairs.
- Check for duplicate runs: the same commit run by both `push` and `pull_request`, or by several workflows that do the same checks. Count how many runs one pull request commit starts.

## Step 6: Timeouts and waste

- Every job has an explicit timeout set near its normal duration plus margin. A missing timeout lets a hung job burn hours. On GitHub Actions, the default is 360 minutes.
- Look for `sleep` loops and polling steps, most of all on large or paid runners.
- Check fetch depth. A full-history checkout on every pull request job costs time; use a shallow fetch unless a step needs history (version calculation, changed-file diff against base, release notes).
- Count failed and cancelled minutes as a share of total. A high share points at flaky tests, broken caches or missing cancellation.
- Check runner size against need. A large runner used for lint is waste; a small runner that makes a long-pole job longer may cost wall time.
- Check whether public-repository jobs could use free standard runners.

## Step 7: Report

For each finding, give:

| Finding | Evidence (measured value and source) | Critical-path share or minutes spent | Proposed change | Risk | Confidence |
| --- | --- | --- | --- | --- | --- |

Then list what could not be measured and why. Wait for approval before editing. After an approved change merges, measure the same window again and report before and after with the same method.
