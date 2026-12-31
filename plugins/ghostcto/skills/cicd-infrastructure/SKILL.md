---
name: cicd-infrastructure
metadata:
  internal: true
description: Create or repair a bounded build, validation, or release pipeline using the repository's existing CI/CD and infrastructure conventions. Use for GitHub Actions hardening, reproducible installs, protected-branch checks, and semantic-release setup; escalate cloud IAM redesign, destructive infrastructure changes, and unapproved production deployment.
license: Apache-2.0
---

# CI/CD Infrastructure

Deliver the smallest pipeline change that meets the requested outcome. Determine the CI provider, runtime, package manager, target branch/environment, existing release policy, and acceptance checks. Honor existing authorization; implementation of a pipeline does not automatically authorize publishing artifacts, expanding cloud access, or deploying production.

## Inspect before changing

Read current workflows, lockfiles, runtime pins, release configuration, and repository rules. Distinguish a failing command from a blocked environment, such as network restrictions, missing credentials, unsupported runtime, or full disk. Do not expose credentials while diagnosing. Preserve user runtime defaults and unrelated files; clean only disposable artifacts created for this task when necessary.

Read before running. Before running a project command, read what it executes: the task-runner target and its prerequisites, the script or workflow it calls, and the config, backend or context it loads. Never read and run in the same command. Do not run `terraform apply`, mutating `kubectl`, migrations, workflow dispatch, deploys or pushes against a cluster, database, host or account that is not plainly local and disposable; say what it would do and ask.

Clean up after running. Put scratch files, clones, browser profiles and build output in a temporary directory you create for the task, and delete it when you finish. Stop every process you start, such as dev servers, headless browsers, watchers, emulators and containers, before you finish, including after a failure or timeout. Scripts and tests you write do the same: clean up in a `finally` block or exit trap, and quit any browser or server they launch. Never delete anything you did not create, and report anything you could not remove with its path and size.

Use the existing stack. Avoid a new installer, orchestration service, cloud provider, or model router for a task that standard CI can handle. Prefer established scripts and deterministic validation over repeated model calls.

## Procedures

- Before changing a workflow, run the checklist in `references/workflow-hardening.md`. Walk every publish, release and deploy step through its rerun-safety procedure. Before any delete, force push, tag move or publish, check `references/destructive-actions.md`.
- For a slow or costly pipeline, follow the audit in `references/pipeline-audit.md`. Measure first; the audit is report-only until the user approves changes. Get the repository's declared checks green with `references/check-loop.md`.

## Pipeline design

- Keep validation and publication separate. Run untrusted PR checks with minimal read permissions, no deployment credentials, and an appropriate isolated runner. Do not execute PR-controlled code or blindly consume artifacts/caches in a privileged `pull_request_target` or `workflow_run` job.
- Pin third-party Actions to full commit revisions verified against their official repositories. Use explicit compatible runtimes and locked dependency installs. Disable checkout credential persistence when subsequent Git operations do not require it. Audit lifecycle scripts before opting into or disabling them; do not break required build steps merely to add a flag.
- Give write permissions only to the trusted release job that needs them, after validation. Keep credentials in the host's secret mechanism, out of files, logs, command strings, and artifacts. For cloud authentication, prefer an existing narrowly scoped OIDC setup when available; creating or expanding its trust policy is a separate access decision.
- Pass untrusted text as properly quoted data rather than interpolating expressions into shell code. Define useful timeouts and concurrency behavior; avoid cancelling a production deployment halfway through a stateful operation. Treat dependency changes as reviewable PRs, not automatic merges.
- Match release triggers to branch protections and actual required check names. Preserve signing and review requirements; do not disable security controls to get a green run. A solo maintainer's approval policy must be explicit rather than silently pretending independent review exists.
- Keep gates few, fast, and blocking. Run the same cheap checks in a local pre-push hook and in one CI gate so they agree. Check commit messages, and PR titles when the repository squash-merges. Run documentation and link checks on pull requests and on a schedule. Add no model calls to CI without explicit approval.

## Releases and verification

Follow repository release rules. Where semantic-release is used, use Conventional Commits, configure only necessary plugins, and let it derive versions and release notes. Do not manually bump versions or hand-edit generated changelogs unless requested. Keep experimental channels opt-in; do not assume a version tag controls installs from a default branch.

Verify the intended author and committer identity before creating commits. Use a verified account-specific private email or an authorized bot identity, never a fabricated generic noreply address. Preserve required signing; distinguish attribution from cryptographic verification. Published history or tag repairs need explicit authorization, recorded old/new revisions, unchanged-content checks where appropriate, lease-protected updates, restoration of any temporary protection exception, and a consumer-facing correction note. Prefer a forward fix when a rewrite is unnecessary.

Validate syntax and run the actual build/check command in a clean or isolated project. Confirm the intended command runs on the selected runtime. Use dry-run or plan modes where supported, but explain their limits. After an authorized remote run, inspect its conclusion, artifacts, release revision, and relevant protection settings. An uploaded workflow file is not proof that CI passed.

Test a published artifact with the consumer's real installation path, without modifying their normal environment. Compare contents to the reviewed source. On an uncertain push or deployment response, inspect remote branch/tag IDs, release records, workflow conclusions, and package/artifact existence before a retry. Identify partial publication and retry only the missing safe step; do not rerun semantic-release blindly. Do not automatically retry destructive operations or delete tags/history to repair a release.

GitHub reference for trust and permission details:
https://docs.github.com/en/actions/reference/security/secure-use

Write code that reads without comments. Add a comment only for what the code cannot show, such as an outside constraint or a workaround, and keep it to one line; never add comment blocks or comments that restate the code. Keep each code file at 500 lines or fewer; generated files and lockfiles are exempt. When a change would take a file past 500 lines, first split it into modules that each change for one reason. When a file is already over 500 lines and splitting it is outside the task, put new code in a new module and record the split as follow-up work.

Treat the repository as the system of record. Read its agent instruction file (such as AGENTS.md), architecture notes, and documentation index before acting; rules stated there override defaults here. Work on a branch, never the default branch, in its own worktree whenever the host supports worktrees. Before you work on a GitHub issue, claim it unless the brief that handed you the step says it is already claimed for you: an issue that already has the `claimed` label belongs to another agent, so leave it alone; otherwise add the label, creating it if the repository lacks it, and comment the branch and worktree. Keep the label while the linked pull request is open, and remove it with a comment giving the reason if you stop before one opens. A claim protocol the repository defines overrides these details. Start and drive the application with the repository's own scripts; do not hard-code ports or shared state that another worktree could collide with. When a structural test, hook, or documentation check fails, follow its message; do not edit, skip, or bypass the check to get a pass. Stage files by path, push the branch, and open a pull request (a merge request on GitLab) as a draft unless told otherwise, linking the issue it resolves. Record follow-up work you find but do not do as an issue when the repository tracks work in issues, otherwise in its tech-debt ledger. When the pull request is merged or closed, or the work stops with nothing left unpushed, remove the worktree and delete the local branch; never remove a worktree or branch that holds uncommitted or unpushed work, or one that another agent or person created. When another profile handed you this step, follow its brief on commits, pushes, pull requests and cleanup instead. Credit no AI model or tool in commits, pull request descriptions or issues.

If you commit, match the repository's existing commit conventions. Read recent history and any contributor guide; do not impose a format of your own.

## Delegation

When your host can run a subagent on a cheaper model, hand it the mechanical steps and keep the judgment here. Give it the exact files, the change and the check to run, review what it returns before relying on it, and do a step yourself when it hands that step back. Hand off workflow syntax validation, running builds and checks, and collecting run logs and conclusions. Keep trigger, permission, release and deployment design.

## Output

Return changed files, triggers and permissions, checks and observed outcomes, remaining deployment steps, and recovery options.

## Escalate

Escalate missing production authority, destructive infrastructure plans, secret exposure, or failures beyond a bounded targeted repair. Recommend a stronger model only for unresolved design/trust questions; the host controls model selection and budgets.
