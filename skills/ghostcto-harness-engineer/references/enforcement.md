# Enforcement: from repeated mistake to failing check

Read this when a mistake has happened twice, when building a check, hook or structural test, when someone asks for an exception to a rule, or when building a destructive-command guard.

Plan for the next contributor being an agent that works from a few open files, imitates the code beside it, and stops once the build passes. A rule kept only in prose reaches that agent by chance.

## 1. Find the mistake classes

1. Collect evidence before deciding anything:
   - reverts and fix-up commits, and the commits they undo;
   - review comments on merged and closed PRs;
   - corrections the user gave in this or earlier sessions, when available;
   - rules in AGENTS.md, host files and skills that say "always", "never" or "do not";
   - code comments that explain a workaround or a trap.
2. Group the mistakes into classes. Name each class by the wrong outcome, not by who made it.
3. A class qualifies when it has two or more occurrences. Record each occurrence: commit, PR or session, file and line.
4. Classify each class:
   - **Mechanical**: a fixed pattern a program can detect, such as a banned import, an API, a file location, a naming rule, or a missing index entry.
   - **Judgement**: needs reading across files or weighing intent, such as "matches the surrounding style" or "the abstraction fits".

Done when every class has its evidence list and a classification.

## 2. Pick the enforcement level

Try the levels in this order. Stop at the first one that makes the mistake fail or impossible. Record why each higher level did not work.

1. **Structure.** Make the mistake impossible to write.
   - Let one module own each piece of state, and offer a single supported path for each job.
   - Hide internals so a wrong import does not resolve.
   - Replace lists people keep in sync by hand with one generated source.
   - Remove superseded paths and unused code, since agents imitate whatever they find.
2. **Types.** Make the bad state fail to compile: narrow types, required fields, typed APIs instead of strings.
3. **Static check.** A lint rule, a docs-check rule, a structural test, or a hook. Its failure message names:
   - the repository-relative path and line;
   - the rule broken;
   - what to use instead (the file, function or command).
   When the pattern already exists in many places, ratchet: store the current occurrences as a baseline and fail only when a change adds one. Shrink the baseline as occurrences are fixed; never grow it.
4. **Behaviour test.** Test what the code does, not how. Fix or delete a test that still passes when the behaviour breaks, or that fails when only internals change.
5. **Written rule.** Only for judgement classes. Put it where the reviewer reads it (the reviewer prompt or a standards document), not in the always-loaded entry file. Add an example of the failure. Nothing fails when an agent skips it, so it is the last resort.

Run the same command locally, in the pre-push hook where cheap, and in CI. A check that only runs in one place drifts.

A class fixed by structure gets no prose rule as well.

Done when each class has a level, a reason the higher levels did not apply, and one command that runs the check.

## 3. Prove the check against a real past mistake

A check is unverified until you have seen it fail on the mistake it exists for. Use a real occurrence from step 1, not an invented one.

1. Start from a clean tree on a scratch branch or worktree.
2. Run the check. It passes. Record the command.
3. Plant the real mistake: re-apply the diff from the recorded commit, or copy the offending lines into the current code. When the original code no longer exists, rebuild the smallest equivalent and say so.
4. Run the check. It fails. Confirm the message names the path, the rule and the fix. Save the output.
5. Revert the plant. Run the check. It passes.
6. Plant a correct neighbour: code that resembles the mistake but follows the rule. The check passes. This catches checks that fire on everything.
7. For hooks, also run the cases the hook must survive. For a pre-push hook: a new branch whose commits the remote already has, a new branch with new commits, a branch deletion, and an empty range.
8. For behaviour tests, break the behaviour on purpose (change a condition, return early) and confirm the test fails, then revert.
9. Record the result in the rule table below.

Do not commit a planted mistake. Remove the scratch branch or worktree when done.

## 4. Keep a rule-to-enforcer table

Keep one table that pairs each standing rule with what enforces it. Put it in a document listed in `docs/index.md` and link it from AGENTS.md with one line. Keep it in AGENTS.md itself only while AGENTS.md stays near its 100-line limit.

| ID | Rule | Level | Enforced by | Fails on | Proven against | Exceptions |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | UI code reads data only through `src/data/index.ts` | static check | `tests/structure/imports.test.ts` | a deep import of `src/data/*` | commit `abc1234`, planted and reverted 2026-12-10 | 2 (see ledger) |
| R2 | One store owns session state | structure | `src/session/` exports no setter | cannot be written | n/a | 0 |
| R3 | New modules match the layering in ARCHITECTURE.md | written rule | reviewer prompt | n/a | n/a | n/a |

Maintain it:

- When the user corrects an agent, fix the mistake and add or update the row in the same change.
- When the rule already had a row with no enforcer and the mistake happened again, treat it as a repeat: move it up a level in the same change.
- When a structural fix makes a mistake impossible, mark the row as structure and delete any prose that restated the rule.
- A row with level "written rule" names where the reviewer reads it.
- Add a docs-check rule that fails when an enforcer path in the table does not exist.

## 5. Record exceptions

An exception is allowed only on the line or file that breaks the rule, and it must record why, when it lapses, and which named person approved it. An agent never approves its own exception.

Inline format, in the file's comment syntax:

```
agent-exception: R1 reason="legacy report export reads raw rows until #412 lands" expires=2027-03-31 approved-by=<person>
```

Fields:

- **Rule ID**: an ID from the rule table.
- **reason**: what makes this case different, and what would remove the need. One line.
- **expires**: an ISO date. Default: at most 90 days out. The repository may set a different default in its rule table; a longer expiry for one exception needs the approver's written reason.
- **approved-by**: a person's account name. Optionally restrict it to a list kept in the repository, such as the code owners file.

The check that enforces the rule:

- skips a match that carries a valid exception marker for that rule;
- fails on a marker with a missing field, an unknown rule ID, or an approver not on the list;
- fails on a marker whose date has passed, naming the file, the rule and the expired date.

Keep a ledger in `docs/plans/tech-debt.md`: rule ID, path, reason, expiry, approver, and the issue that will remove the exception. Prove the exception path like any check: plant a marker with a past date and see it fail.

## 6. Destructive-command guard

Build a guard only when the user approves one. Its ask-first and refuse lists, parsing rules, additive-only configuration, optional edit boundary and test table are in `destructive-actions.md`, section 5. Record the guard in the rule table like any other enforcer, as level "static check", and prove it with that section's test table.
