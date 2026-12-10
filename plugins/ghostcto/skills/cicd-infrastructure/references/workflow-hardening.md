# Workflow hardening and rerun safety

Use the hardening checklist on every workflow you add or change, and when asked to review one. Use the rerun-safety procedure on every step that publishes, releases, deploys, migrates or sends something. Items marked "On GitHub Actions" are platform-specific; on another CI platform, find the equivalent setting and apply the same intent.

## Part 1: Hardening checklist

Work through each section for the workflow in scope. Record each item as pass, fail with the line, or not applicable with the reason.

### Third-party code

- Pin every third-party action or reusable workflow to a full commit SHA. Add a comment with the version it matches, such as `# v4.2.1`, so updates stay readable. Verify the SHA against the action's own repository and confirm it is a tagged release, not a fork or an orphan commit.
- Do not pin to a branch such as `@main` or `@master`. A tag alone can be moved; only a full commit SHA is a pin.
- Actions owned by the same repository (`uses: ./...`) do not need a SHA.
- Pin container images by digest when the job runs inside them or starts them as services.
- Install tools at an exact version. Do not use `latest` or an unpinned download script piped into a shell.
- Use the lockfile install command (`npm ci`, `pnpm install --frozen-lockfile`, `poetry install --sync`, and so on). Fail when the lockfile is out of date rather than updating it in CI.
- Set the runtime version explicitly, matching the version the repository declares (`.nvmrc`, `engines`, `.python-version`, `go.mod`, a tool-versions file).
- Do not add a second tool for a job the repository already does: a second task runner, linter, formatter or install script beside the existing one. Use the repository's languages and naming for new scripts, and make sure they run on the CI runners' OS.

### Token permissions

- Set permissions to read-only at the top of the workflow. On GitHub Actions, `permissions: contents: read`, or `permissions: {}` when the jobs need nothing.
- Grant write scopes per job, only to the job that needs them, and only the scopes it uses (`contents: write` for a release, `id-token: write` for OIDC, `packages: write` for a registry push).
- Run the write job after validation passes, through `needs`. Do not give write scopes to the job that builds or tests pull request code.
- On GitHub Actions, set `persist-credentials: false` on `actions/checkout` unless a later step pushes with that token.
- Prefer short-lived credentials. Use an existing OIDC trust for cloud access. Creating or widening a trust policy is a separate access decision that needs the user's yes.

### Untrusted input

Treat as untrusted anything a pull request author or outside user can set: titles, bodies, branch names, commit messages, labels, comment text, issue fields, file names and changed file contents.

- Never place an untrusted value directly inside a `run:` script. On GitHub Actions, `${{ github.event.pull_request.title }}` inside `run:` is substituted before the shell starts and can run as code.
- Pass the value through an environment variable instead, and quote it in the script: set `env: TITLE: ${{ github.event.pull_request.title }}`, then use `"$TITLE"`.
- The same applies to `actions/github-script` and any step that builds code from strings: read untrusted values as data, not as source text.
- Do not use untrusted values to build a cache key, artifact name or path without restricting the characters.
- Do not write untrusted values to `GITHUB_ENV` or `GITHUB_OUTPUT` without filtering newlines; a newline can inject another variable.

### Trust boundaries between triggers

- On GitHub Actions, `pull_request` runs fork code with a read-only token and no secrets. Use it for building and testing pull request code.
- `pull_request_target` runs with the base repository's token and secrets. Never check out or run the pull request's code in it: no `ref: ${{ github.event.pull_request.head.sha }}` followed by install, build, test or any script from that checkout. Use it only for steps that read metadata, such as labelling.
- `workflow_run` runs privileged after another workflow. Treat artifacts and caches from the triggering run as untrusted input. Unpack them to a temporary directory, validate them, and never execute them.
- `issue_comment` and similar triggers can be started by anyone who can comment. Check the commenter's permission before doing anything privileged.
- Self-hosted runners must not run jobs from public forks.

### Secrets

- Read secrets from the host's secret store only. On GitHub Actions, reference them through the workflow's secrets context, never as literals. Never commit a secret to a file, a workflow, a default value or an example.
- Pass a secret to the one step that needs it, through `env:` on that step, not to the whole job or workflow.
- Do not print secrets or values derived from them. Masking only hides the exact string; a base64, URL-encoded or partial copy is not masked. On GitHub Actions, register derived values with `::add-mask::` before any step could print them.
- Do not turn on shell tracing (`set -x`) or verbose HTTP logging in a step that holds a secret.
- Do not dump the environment (`env`, `printenv`, `set`) in a step that holds a secret. To check that a secret exists, test that it is non-empty and print only "set" or "missing".
- Do not upload a file that holds a secret as an artifact, and do not bake one into a published image or package.

### Shell scripts

- Start every bash script, and every multi-line `run:` block, with strict mode: `set -euo pipefail`, or the repository's equivalent. On GitHub Actions, a `run:` step with no `shell` set uses `bash -e` only; naming `shell: bash` adds `pipefail` but still not `-u`, so add the `set` line.
- Quote every variable expansion.
- Check that each command exists on the runner OS the job uses. A script that only works on one OS needs a guard or a matrix exclusion.
- Do not hide a failure with `|| true` unless the failure is expected and the next line handles it. Say why in a one-line comment.

### Run limits and triggers

- Set an explicit timeout on every job.
- Set concurrency per `pipeline-audit.md`, Step 5: cancel stale pull request runs; queue, never cancel, release and deploy runs.
- Match trigger branches and paths to what branch protection requires. A required check that a path filter skips leaves the pull request blocked; use a job-level skip that still reports a result.
- Keep required check names stable. Renaming a job changes the check name branch protection waits for.
- Do not mark a required check as allowed to fail.

## Part 2: Rerun-safety procedure

Assume every publish, release, deploy, migration and notification eventually executes more than once, through a timed-out retry, someone rerunning it by hand, or a job that resumes. Design each one so a second run, or a run after a crash at any point, reaches the same end state without manual repair.

### Step 1: List the side effects

Write down every step that changes something outside the runner: pushes a tag or commit, creates a release, uploads an asset, publishes a package, pushes an image, deploys, migrates a database, writes to a bucket, sends a message, calls a webhook, charges or bills.

### Step 2: Walk the crash points

For each step in order, assume the run died just after that step finished, and just before the next one started. Write down:

- What exists now that did not exist before the run.
- What a rerun from the start would do when it reaches each earlier step.
- Whether the rerun reaches the correct end state, fails, or produces a duplicate.

Do this for every step, not only the last one.

### Step 3: Make each step converge

For each step that fails or duplicates on rerun, apply one of these, in this order of preference:

- **Check, then act.** Read the current state and apply only what is missing. If the release exists, skip creating it. If this exact version is already published to the registry, skip the publish and compare its contents with the build.
- **Create or update.** Use an operation that sets the final state whatever the starting state: an upsert, a declarative apply, an asset upload that replaces an asset of the same name.
- **Write then rename.** Write files to a temporary path in the same directory, then rename into place, so a reader never sees half a file.
- **Mark done last.** Write a completion marker or record only after the work it describes is finished. A marker written first lies after a crash.
- **Tolerate absence in cleanup.** A cleanup step must succeed when the thing it removes is already gone.
- **Recognize leftovers.** A lock, temp file, half-written record or claimed job left by a dead run must be identifiable as stale by the next run, for example by owner run ID and age, without assuming where the old run stopped.

Do not reach convergence by deleting and recreating a published release, tag or package version. Deleting and recreating a published release, tag or package version is refused (`destructive-actions.md`, section 3), and a destructive step is never retried automatically. Prefer skip-if-present or update in place; escalate when only a delete would work.

### Step 4: Non-repeatable actions

Some actions cannot be undone or made idempotent: sending an email or chat message, charging a card, calling a webhook that triggers work elsewhere, publishing an immutable package version.

- Make each one distinguishable instead. Derive a deduplication key from stable inputs, such as the release version and the commit SHA, not from the run ID or the time.
- Record the key before the action, in a place the next run reads: the receiver's idempotency header, a release record, a tag, an issue comment, a state file in the store.
- On rerun, look the key up first. If it is present, skip the action and report it as already done.
- When the receiver supports an idempotency key, send it.

### Step 5: Shared state between concurrent runs

When two runs or jobs might write the same file, branch, tag, key or record:

1. First ask whether they need to share it. Give each writer its own artifact name, cache key, branch, directory or record, and merge where the result is read. Two jobs updating different fields of one state file still share it.
2. Use serialization only when one shared target is a real requirement, such as a version counter or the push to the release branch. Name the single writer.
3. Serialize with a mechanism, not a hope: a queued concurrency group, a single release job, sequential `needs`, or a compare-and-swap such as a lease-protected push. A written note that "only one runs at a time" is not a control.

### Step 6: Recovery after an uncertain run

When a publish or deploy run ends in an unknown state (a timeout, a lost connection, a cancelled job):

1. Do not rerun the whole workflow first.
2. Inspect what exists: remote branches and tags, release records, registry versions, uploaded assets, deployed revision, migration state.
3. Compare with what Step 2 says the run should have produced.
4. Rerun only the missing safe steps. Report anything that needs a destructive repair and wait for the user.

The crash-point walk from Step 2 tells you what to check.

### Release rules that still apply

- Never hand-edit a version number or a generated changelog. Let the release tool derive them.
- Never force-push a shared or default branch, and never move or delete a published tag, without explicit authorization and the profile's steps for history repair; force push to the default branch or a pushed release tag is refused outright (`destructive-actions.md`, section 3).
- Keep the tag format the repository already uses (`v1.2.3` or `1.2.3`) the same across tags, version files and publish scripts.
- For a new artifact type, confirm a release workflow builds it for every target platform, or list the untested ones.
