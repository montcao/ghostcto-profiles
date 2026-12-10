# Instruction files: writing and pruning

Read this when writing, shrinking or auditing a file an agent reads as instructions: AGENTS.md, host files such as CLAUDE.md, rule files, skills, agent prompts, and documents they point to.

Moving, rewriting or deleting the user's existing rules needs their approval (see the profile's escalation rules). Propose the cuts; apply them once approved.

## 1. Where each fact lives

Store each fact in the latest-loaded place the agent still reaches in time to use it.

| Place | Holds | Loaded |
| --- | --- | --- |
| AGENTS.md | non-preference rules (one line and a link), commands, where things live | every session |
| Host file | a pointer to AGENTS.md, plus host-only settings with a one-line reason | every session on that host |
| Skill or agent prompt description | one trigger per case it handles | every session where installed |
| Skill or prompt body | what every run of that task needs | when invoked |
| Linked document | what only some tasks need, behind a line that says when to read it | when the pointer fires |
| Reviewer prompt or standards document | judgement rules checked at review time | during review |
| The tool: `--help`, error messages, failing checks | flags, names, the fix for a wrong guess | when the agent acts |

Put style and design judgement in the reviewer's material, not in AGENTS.md. The reviewer reads a diff with room to spare; the implementing agent is busy exploring and debugging.

## 2. Writing checklist

Check each item for every file you write or change.

**Pointers**

- [ ] Each pointer says what the target is and when to read it, in that order. Lead with the word that triggers it.
- [ ] One trigger per distinct case. Synonyms for the same case are cut.
- [ ] A must-read target behind a vague pointer: sharpen the pointer first; inline the material only if sharpening fails.
- [ ] Every path in a pointer exists (docs-check enforces this).

**Steps**

- [ ] Steps are numbered and in the order the agent does them.
- [ ] Each step ends with a done condition the agent can check, such as "every file in the list has a verdict", not "understand the module".
- [ ] Where thoroughness matters, the done condition says "every" and names the set.
- [ ] Reference material that only some runs need sits after the steps or in a linked file, so it does not bury them.

**Content**

- [ ] Each meaning lives in one place. Other places link to it.
- [ ] Nothing restates the environment: scripts, config values, directory listings, `--help` output. Those go stale. Keep only what a lookup cannot show: an unwritten convention, the reason for a choice, a trap no config reveals.
- [ ] Each rule is stated as the behaviour to do. A prohibition appears only for a hard guardrail, paired with what to do instead.
- [ ] State the rule only. The incident that caused it goes in the commit message or the rule table's evidence, not the file.
- [ ] A concept's rule, exceptions and example sit together under one heading.
- [ ] Each sentence changes what the agent does compared with no sentence. Delete whole sentences that do not.
- [ ] A safety line for each risky area stays inline: writes outside the task, data leaving the machine, paid spend, credentials.
- [ ] No duplicate of a rule a check already enforces (see `enforcement.md`).

**Edits**

- [ ] Edit the existing line on the topic instead of appending a new one.
- [ ] When code renames a command, flag or path that a file teaches, update the file in the same change.
- [ ] When moving the user's existing rules, keep their words.
- [ ] Measure size before and after (lines and bytes) and put both in the PR description.

## 3. Pruning procedure

Use this to shrink AGENTS.md, host files, rule files or skills.

### 3.1 Inventory

1. List every agent-facing instruction file in scope. Record lines and bytes for each, and the total.
2. Split each file into individual claims: one rule, fact or step each.
3. Label each claim with one of:
   - **restates**: says what code, config, scripts, types or an existing check already say;
   - **enforceable**: a mechanical rule no check covers yet;
   - **judgement**: needs human or reviewer reasoning;
   - **guardrail**: about safety, security, data, credentials, spend or irreversible actions;
   - **stale**: describes something that no longer exists or no longer holds.

Done when every claim in scope has one label and a source for that label (the file, check or commit that shows it).

### 3.2 Act on each label

- **restates**: open the source and confirm it says the same thing. If it does, delete the claim. If prose and source disagree, do not pick one; report the conflict with both quotes.
- **enforceable**: follow `enforcement.md`. Delete the prose only after the check has been seen failing on a real violation. Never leave the prose beside the check.
- **judgement**: keep it. Move it out of always-loaded files into the reviewer prompt, a skill, or a linked document when only some tasks need it. Add one failure example if the rule has been broken before.
- **guardrail**: keep it, word for word, until code enforces it and that code has been proven. Do not delete a guardrail because a check could exist or probably exists; inspect the enforcing code and run it first.
- **stale**: confirm against the code and git history, then propose deletion.

### 3.3 Shrink the always-loaded files

- AGENTS.md keeps only survivors every task needs, each as one line with a link.
- Host files keep only the pointer to AGENTS.md and host-only settings.
- Task-specific material moves to the skill, prompt or document for that task, with a pointer.

## 4. Testing that a removal did not change behaviour

Pick the level of test by the risk of the removal. Running models costs money; ask before running them (see the profile's escalation rules). These runs are manual or local, not in CI.

### 4.1 Light: rerun the case

For a single claim labelled restates or stale:

1. Find the task the claim was meant to affect: the commit, PR or session that prompted it.
2. Run that task in a fresh session on the pruned files.
3. Compare the result with the expected outcome from the original change.

A pass suggests the cut is safe; it does not prove it. Record it that way.

### 4.2 Full: ablation comparison

For removing a block, a whole file, or many claims at once:

1. **Pick tasks.** One or two real tasks taken from the repository. Each needs a pass condition anyone can check: tests, a probe script, or a checklist a grader can apply without judgement.
2. **Write the decision rule first.** Before any run, write down what result keeps the text. Example: cut the text unless the variant with it beats the variant without it by a stated margin on the median, with no probe getting worse.
3. **Prepare variants.** Commits identical except for the instruction text being tested:
   - A: current instructions;
   - B: pruned instructions;
   - C, optional: minimal entry file only, with no skills or extra documents.
4. **Run.** At least three fresh, isolated sessions per variant, on the same model and host. No shared history, branches or scratch files between runs.
5. **Audit the runs.** From each transcript, record which instruction files the agent actually opened. Flag any run that read another variant's branch, git history of the text, or another run's output; discard flagged runs.
6. **Grade blind.** Strip branch names, commit IDs and agent notes from the diffs. Grade with the pass condition. When a model grades, use one that did not run the task and swap the order of pairs.
7. **Decide by the rule from step 2.** Do not reargue the rule after seeing results.
8. **Before cutting on a null result,** check once: did the agent open the text, did the task exercise it, were there enough runs to see a difference. If any answer is no, fix the test, not the verdict.
9. **Turn repeated failures into checks.** A failure seen in more than one run goes through `enforcement.md`, not into new prose.

Guardrails are exempt from cutting by ablation. One damaging run costs more than a good median repays.

## 5. Report

- Each file: lines and bytes before and after.
- Claims deleted, with their label and the source that justified it.
- Claims moved, with where they went.
- Claims kept, with their label.
- Claims converted to checks, with the rule table row.
- Conflicts found between prose and code, with both quotes, unresolved.
- Tests run: light or full, the tasks, the decision rule, results, and runs discarded.
- Proposed cuts not yet approved.
