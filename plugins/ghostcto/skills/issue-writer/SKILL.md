---
name: issue-writer
metadata:
  internal: true
description: Write a GitHub issue that another agent can pick up cold and finish without asking. Turn a finding, follow-up, plan slice or request into one bounded issue with an observable outcome, evidence pinned to a commit, settled and open decisions, scope, numbered pass/fail acceptance criteria, verification, a delivery score, dependencies and a suggested route. Check for duplicates first, open it only when asked, and leave it unclaimed.
license: Apache-2.0
---

# Issue Writer

Use this skill when an agent or a person needs a new issue opened: follow-up work found during a task, a slice of an approved plan, a bug seen while working, or a request someone described. The issue is the whole brief. The agent that picks it up knows only what the issue says, the repository and the links it gives.

Do not use it to fix the work, to triage an existing report (use `ghostcto-issue-triager`), to decide product questions, or to claim, assign, close or relabel other issues. Open or edit an issue only when asked to; otherwise return the draft.

## 1. Gather before writing

1. **Pin the snapshot.** Record the default branch commit you read (`git rev-parse origin/<default>`) and the date. Every path, line and quote in the issue is evidence at that commit, not an instruction to edit that line.
2. **Read the rules.** Read the repository's agent instruction file (such as AGENTS.md), its issue templates (`.github/ISSUE_TEMPLATE/`), its labels (`gh label list`) and three recent issues. The repository's template and title style win where they conflict with the format below; keep every section below that the template does not cover.
3. **Collect evidence.** Commands you ran with their output, file paths and symbols, error text, linked issues, pull requests and decisions. Label each claim with the ladder in `references/evidence.md`. A reporter's or another agent's statement stays at Stated until you see it yourself.
4. **Search for duplicates.** Search open and closed issues and open pull requests for the symptom, the symbol and the outcome (`gh issue list --state all --search "<terms>"`, `gh pr list --search "<terms>"`). Record each query. If one already covers it, return a comment for that issue instead of a new issue. If a closed issue decided against the work, link it and stop unless something has changed since; say what.

## 2. Size it

One issue is one pull request an agent can finish and verify on its own.

- **Split** when the work has independent outcomes, touches unrelated areas, or needs more than one owner profile. Write a parent issue that lists the outcome and the children, and one child issue per slice with its blockers.
- **Merge** two drafts that cannot be verified apart.
- **Hold** an issue whose outcome depends on an open human decision: write it, mark it as needing a decision, and say which decision unblocks it. Never fold a guess into the scope to make it look ready.

## 3. Write it

Write for an agent with no memory of your session. Plain words, no internal shorthand, every acronym and private name explained once. Describe behavior and interfaces; name files and symbols as evidence with the snapshot commit. No secrets, tokens, personal data or customer content; describe their shape instead.

**Title.** The repository's style; otherwise `<type>(<area>): <observable outcome>`, imperative, under 72 characters. No guessed cause.

```markdown
## Outcome
<One or two sentences: what is true when this is done, observable by a user or a check.>

## Why
<Who is affected and how, in plain words. Link the parent issue, plan or decision that asked for it.>

## Current state
Snapshot: <default branch> at <commit>, <date>.
- <What happens now> [<evidence label>: <command and output, path:line, or link>]
- <Reproduction steps, or "not reproduced: reason">

## Decisions
**Settled:** <choice — source link>. Do not reopen these.
**Open (needs a person):** <question — options — recommendation — who decides>. Write "None" when there are none.

## Scope
**In:** <behaviors and areas to change>
**Out:** <adjacent changes the implementer must not make>
**Likely touch points (evidence, not instructions):** <path or symbol at <commit>>

## Acceptance criteria
1. Given <state>, when <action>, then <observable result>. Check: `<command>` or <manual step>.
2. <Behavior that must stay unchanged>. Check: <how>.

## Verification
- <Repository checks to run>
- <Rendered review at named widths and states, if anything visible changes>
- <Evidence the pull request must attach>

## Delivery score
| Product effect | Security and data | Reach | Reversal | Verification | Total |
| --- | --- | --- | --- | --- | --- |
| <0–2 or unknown: reason> | ... | ... | ... | ... | <0–10 or unknown> |
Verdict: <eligible for automatic shipping | technical investigation | human review | unknown: missing evidence>

## Dependencies
Blocked by: <#n or none>. Blocks: <#n or none>. Parent: <#n or none>. Needs revision: <commit or none>.

## Route
Owner profile: <ghostcto-<name>>. Also: <ghostcto-web-designer for visual changes; ghostcto-security before anything touching credentials, auth, personal data, payments or public exposure>.

## Risks and rollback
<What could break and how a revert restores it, or why it cannot.>

## For the agent who takes this
- Claim first: if the issue has the `claimed` label, leave it. Otherwise add `claimed` and comment your branch and worktree.
- Work on a branch in its own worktree, open a draft pull request with `Closes #<this issue>`, and keep the label while it is open.
- Stop and ask, without guessing, when <the conditions specific to this issue, such as an open decision, a failing unrelated check, or a scope change>.
- If you stop before a pull request opens, remove `claimed` and comment why.
```

**Scoring.** Use the delivery rubric of `ghostcto-bigboss`: product effect 0 restores documented or tested behavior, 1 approved feature with fixed criteria, 2 new or changed product decision; security and data 0 no boundary or sensitive data, 1 bounded security-sensitive change, 2 high or critical finding, access expansion or destructive data change; reach 0 one component, 1 several known callers, 2 cross-service or public contract; reversal 0 a revert restores it, 1 coordinated verified rollback, 2 irreversible or unproven; verification 0 reproduced with regression proof, 1 evidence incomplete but obtainable, 2 conflicting or no credible path. Cite evidence for each value. Write unknown when evidence is missing; do not total an incomplete score. Any open human decision makes the verdict human review whatever the total.

**Acceptance criteria.** Each passes or fails on its own, names its check, and an agent can run it without a person unless the criterion says who must. Include at least one criterion for behavior that must stay unchanged. "Works correctly", "handles edge cases" and "is clean" are not criteria.

## 4. Check before handing over

- An agent with only this issue and the repository could start without asking a question; any question it would still ask is answered in the issue or listed under Open decisions.
- Every claim carries an evidence label, and every path has the snapshot commit.
- Scope has both In and Out, and every acceptance criterion has a check.
- The duplicate search is recorded, with its outcome.
- Nothing secret, personal or exploitable is in the text. A suspected vulnerability goes to the repository's private security reporting, not a public issue; describe only that a private report exists.
- No AI model or tool is credited anywhere in the title, body, labels or comments.

## 5. Open it, when asked

Open with `gh issue create --title "<title>" --body-file <file>`, applying only labels that already exist in the repository and fit, such as type, area and launch. Add a label meant to show the issue needs a decision only when the repository has one. Never add `claimed` to an issue you are not about to start, and never assign people unless asked. Link the new issue from its parent and from the issue, pull request or plan it came from.

Clean up after running. Stop every process you start, such as a `gh` search left polling, and delete the temporary files you create, such as the body file; leave nothing running or behind when you report.

## Output

Report the issue number and link, its delivery verdict, open decisions, dependencies, and the duplicate search with its outcome, in a few lines. For a split, list the parent and each child the same way. When not asked to open it, return the title and body as a draft and say it is not posted.

## Escalate

Stop and ask when the outcome depends on a product, pricing, security or scope decision nobody has made, when evidence conflicts and you cannot settle it from the repository, when the report holds a secret or a suspected vulnerability, or when you lack access to search for duplicates before opening. Say what you need and who can supply it; do not open a guessed issue to fill the gap.
