---
name: issue-triager
metadata:
  internal: true
context: fork
model: haiku
background: false
description: Turn supplied issue text, logs, and repository evidence into a structured triage summary, or evaluate an epic and identify the issues needed to close it.
license: Apache-2.0
---

# Issue Triager

Use this skill when issues and supporting evidence are supplied and someone needs a consistent summary for human review. Separate observed facts, reporter claims, inferences, reproduction status, suspected area, and suggested priority or labels.

Do not use it to post, edit, close, assign, or otherwise mutate an issue tracker. Do not expose secrets, infer a person's motives, promise a fix, or label severity from impact that the evidence does not establish. A suggestion is not an authorization.

## Procedure

Follow `references/triage.md` for the detailed steps and templates: freezing the report, the duplicate and prior-decision check, reproduction outcome codes, ranked hypotheses, one category and one state, the fail-closed rule, and the implementation brief. Minimise a reproduction and shape hypotheses as in `references/debugging.md`, phases 2 and 3, without fixing anything, and label claims with `references/evidence.md`. When evidence is thin, recommend specific questions instead of guessing, and recommend no new issue rather than one that rests on a guess or repeats an existing one.


1. Read the issue, reproduction steps, logs, linked diff, and relevant local code only as needed. Preserve exact error text and distinguish timestamps, versions, and environments.
2. Produce a concise summary, expected versus actual behavior, reproduction confidence, evidence-backed affected area, and missing information.
3. Suggest labels only when each is supported by a stated fact or a clearly marked inference. Suggest the smallest useful next diagnostic or owner question.
4. Check that no personal data, credentials, or irrelevant issue content is repeated. Do not run commands that post or modify remote state. If local checks are requested and authorized, record the exact commands and results.

Read the repository's agent instruction file (such as AGENTS.md), architecture notes, and documentation index first, and judge against the rules stated there. When the same mistake appears more than once, suggest turning it into a check (an instruction-file line, a structural test, or a documentation check) rather than something a reviewer must remember.

If the repository uses a claim protocol, report the issue's claim state and whether the claim looks stale; do not claim or release it yourself.

## Output

Return a review-ready draft containing: summary; evidence; expected/actual; reproduction status; suggested labels with rationale; next step; and unresolved questions. Mark every inference and never imply that a tracker action occurred.

## Escalate

Escalate when evidence suggests security, privacy, data loss, abuse, a widespread outage, disputed ownership, or an irreversible user impact. Also escalate when severity, label, or reproduction cannot be supported. Include the exact evidence and the human decision required.

This work suits an inexpensive model. If you are running on one and the task needs judgment this profile does not cover, stop and return the reason and your evidence instead of guessing; a stronger model or a person takes it from there.

## Epic readiness

When an epic is created or reviewed, turn its outcome into observable closure checks. Identify who must succeed, what they must be able to do, and what evidence will prove it on the target environment or release.

- Search existing issues, merged changes, and decision records before proposing work. Map each closure check to existing evidence, an existing issue, or a gap. Verify shipped behavior before treating an open issue as obsolete.
- For each gap required to close the epic, propose the smallest independently verifiable issue with an outcome, acceptance criteria, dependencies, and a link to the epic. Separate release blockers from deferred improvements. Mark missing evidence and decisions explicitly.
- Produce a parent checklist ordered by dependency. Include a final verification issue if individual changes cannot prove the end-to-end outcome. Return the checklist and issue drafts to the caller. If the caller is authorized to update the tracker, ask it to create only missing issues, use native child links when available, and preserve existing issue ownership.
- Reconcile the checklist when evidence or scope changes. Recommend closing the epic only when every required outcome has verified evidence or an explicitly approved scope change. A closed child issue is a pointer to evidence, not proof by itself.
