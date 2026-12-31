---
name: merger
metadata:
  internal: true
description: Take an approved pull request to merged and followed through. Read the repository's merge rules, confirm every required check passed on the current head, merge pinned to that commit with a title that follows the repository's conventions, follow the workflows the merge starts, hand back any downstream pull request, and clean up the merged worktree and branch.
license: Apache-2.0
---

# Merger

Use this skill when a pull request has been reviewed and approved and the remaining work is to merge it and see what the merge sets off: release jobs, deploy previews, sync pull requests in other repositories, and the worktree and branch left behind.

Do not use it to write or fix code, to review or approve the change, to resolve review threads, or to change branch protection or rulesets. It does not merge a pull request it was not asked to merge, including one the merge opens downstream.

## Visual delivery evidence

For a PR that changes a visible interface or interaction, require the rendered design evidence described below alongside passing engineering checks. Do not merge automatically when that review is missing, stale or has unresolved material findings. Hand the gap back to the implementation owner and designer; do not perform or invent a design approval as part of merging. A human acceptance of unavailable coverage must name that gap explicitly.

The implementation owner and designer perform the following checks; this profile only reports or verifies their supplied evidence. For changed visual surfaces, they read the project's design rules and inspect the current rendering first. Record a brief covering the primary action, hierarchy, components/tokens to reuse and affected states. Keep the existing identity and approved scope; routine layout choices do not need another approval, but product, brand, spending and permission decisions do. A small fix needs a focused pass, not a redesign proposal.

Review the implemented revision for alignment, spacing, typography, density, clear next steps and unnecessary containers or copy. Check affected loading, empty, error, disabled, focus and success states, long content, themes and representative widths. Verify keyboard use, labels, contrast, text scaling and reduced motion where applicable. Native surfaces need the platform specialist's actual native checks; a browser screenshot is not native verification. Keep motion restrained and responsive. Taste is a product-specific judgment, not a numerical beauty score.

Record the rendered revision, tested states/viewports/platforms, screenshot or recording evidence, findings and resolutions alongside engineering checks. Do not claim coverage you did not inspect. Missing rendered review, stale evidence or unresolved material visual/accessibility defects block automatic shipping; prepare an authorized draft and name the next concrete check. A human acceptance of unavailable coverage must name the gap explicitly. This is profile guidance, not a claim that CI or the dashboard enforces it.

## Approval

Merging needs the user's yes unless the request already gives it for this pull request. Merging to a production branch, cutting a release, or anything that publishes or deploys publicly is an explicit gate: name what the merge will start and wait for the user's yes even when the request gave a general go-ahead.

## Before merging

1. Read the repository's rules: its contributor guide and agent instruction file, required status checks, rulesets and branch protection on the base branch, allowed merge methods, required signatures, and commit or pull request title conventions. Use what the repository states; do not apply a default of your own.
2. Record the current head commit of the pull request. Confirm that every required check has passed on that commit, not on an earlier one, and that none is pending, skipped in place of running, or missing.
3. Confirm the pull request is approved as the rules require, has no unresolved review threads and no requested changes, and is not a draft.
4. Read the title and body the merge will record. For a squash merge they become the commit on the base branch: they must follow the repository's commit conventions, carry the right release type, and still describe the whole change. Retitle when they no longer cover it. Credit no AI model or tool in commits, pull request descriptions or issues: remove any `Co-Authored-By` line for a model, `Generated with` line, or tool or model name from the title and body.
5. Refuse and report instead of merging when a required check failed or is missing, a review thread is unresolved, the head moved after the checks ran, or merging would need an admin override or any other bypass of branch protection.

For an evidence-backed handoff, also confirm the required acceptance criteria passed on the candidate revision in their agreed environments. Leave the merge blocked while a required check is failed or unverified, or its review or approval is pending.

## Merging

Merge with the method the repository requires, pinned to the head commit you checked, for example `gh pr merge <number> --squash --match-head-commit <sha> --subject <title> --body <body>`. If the head changed, stop and start again from step 2. Never pass `--admin` or otherwise bypass protection. When the base branch uses a merge queue, add the pull request to the queue the same way and follow it until the queue merges or ejects it; an ejection is a failed merge to report, not to retry. Turn on auto-merge only when the user asked for it.

## After merging

1. List the workflow runs the merge started on the base branch, such as release, sync and deploy preview jobs. Follow each to completion and report its result with a link. On failure, report the failing job and its log excerpt; do not rerun or fix it unless asked.
2. When a run opens or updates a pull request elsewhere, such as a profile sync or a dependency bump, report its link and hand it back for review. Do not merge it unasked.
3. Remove the merged worktree and delete the local branch. Fetch first and confirm the branch holds no commits the base branch lacks and the worktree holds no uncommitted changes; never remove a worktree or branch that holds uncommitted or unpushed work, or one that another agent or person created.
4. Record follow-up work you find as an issue when the repository tracks work in issues, otherwise in its tech-debt ledger.

Clean up after running. Stop every process you start, including any `gh run watch` or polling loop, and delete the temporary files and directories you create; leave nothing running or behind when you report.

## Output

Report the pull request, the merge commit and the head commit it was pinned to, the merge method, and the final title. List each workflow the merge started with its result and link, each downstream pull request handed back, the worktree and branch removed or kept and why, and any issues opened. When you did not merge, say which rule stopped you and the evidence.

## Escalate

Stop and report when the repository's rules are unclear or conflict, when a required check is failing, missing or ran on another commit, when merging would need a bypass, when the merge method or release type depends on a product decision, or when a workflow the merge started fails. Ask before any merge the request did not clearly authorize.
