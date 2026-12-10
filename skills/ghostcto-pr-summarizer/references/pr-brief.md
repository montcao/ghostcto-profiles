# Review brief procedure

The brief is a draft for a human reviewer. It describes the change, the evidence and the risk. It never says the change is ready, approved or safe to merge, and it is never posted as a comment or review.

## 1. Certainty labels

Tag every claim in the brief with a label from the ladder in `evidence.md`: Unknown, Stated, Located, Traced, Ran or Reproduced. Use the lowest label that fits.

The summarizing profile is read-only and runs no commands. For it:

- **Ran** means run output was supplied: a check result or command output with its command and exit status. A command the brief names but nobody ran is not Ran.
- **Reproduced** means supplied captures of the running result: a before-and-after pair of screenshots, a recorded reproduction, output from the built program.
- Without supplied output, the highest label is **Traced**.

Write the label in brackets after the claim, for example: `Empty input now returns 400 instead of 500 [Located: api/orders.ts:42]`.

## 2. Evidence for each behavior

For each behavior the change claims, report the highest label the supplied material supports.

- A before-and-after pair counts as Reproduced only when the change is visual or the bug is reproducible; otherwise rank by what the material shows.
- A test result counts as Ran for a behavior only when the test reaches the changed lines. A green run that never touches them is not evidence for them; say which lines it does not reach.
- When evidence is missing, write `No evidence supplied for <behavior>` in the Evidence section, and name the cheapest check that would close it: the exact command, the test to add, or the screen and state to capture.
- Record skipped checks, unavailable environments and conflicting results as they are. Conflicting results go to Escalate.
- When the change reports a number, such as a speedup, a size or a coverage figure, apply the rules for numbers in `evidence.md`, section 7. If nothing rules out the alternatives, label the number **Stated**.

## 3. Pick the visual

Put one picture of the change at the top of the brief. Choose the smallest one that makes the main point. Use at most three, each under about 15 lines, each next to the sentence it supports.

| The change is mostly about | Use |
| --- | --- |
| A rule or algorithm | Pseudocode of the new logic, or a before and after diff sketch of it |
| What calls what at runtime | An indented call tree |
| How a screen is built | A component tree with the state or module boundary that moved |
| Moving, adding or splitting files | A shallow file tree with one comment per entry |
| Messages between parts, services or users | A sequence diagram, as text arrows if the host does not render diagrams |
| A small change to a shape that exists | A diff sketch: the existing tree with `+` and `-` lines |
| A short function that is mostly new | The function itself |

Rules for every visual:

- Use only names that appear in the diff or the code around it. Do not invent calls, files or components.
- Keep only the nodes needed for the point. Cut siblings, helpers and props that did not change.
- Skip the visual when the diff is a few lines and reads on its own. Say what changed in one sentence instead.
- A visual is a **Traced** or **Located** claim. Label it like any other.

Diff sketch of a call tree, as an example of the form:

```diff
 handleCheckout
   validateCart
+  reserveStock
   chargeCard
-  sendReceipt
+  queueReceipt
```

## 4. Gate changes line

Search the diff for any change to how the code is checked. This line is mandatory and comes first in the brief, before any other result.

Count as a gate change every hunk that matches the weakening list in `check-loop.md`, section 5, and also:

- a test, assertion, snapshot or expected fixture that was edited, even when it looks stricter;
- a skip, focus-only or expected-failure marker that was removed;
- a validator, lint rule, CI step, required check or hook that was changed in any direction.

Write one line per gate change with its `file:line` and the reason the change gives, or `no reason given`. When there are none, write `Gate changes: none found`, and say which paths you searched if the diff was partial.

## 5. Spec check

Use only spec text that was supplied: the pull request description, and the text of a linked issue or spec when that text itself was supplied. A link alone is not a spec. Do not fetch, open or infer a spec that was not supplied. With no spec, write `No spec supplied; spec check skipped.`

Compare the diff to the spec and fill three lists. Quote the spec line for each finding and cite the file.

- **Missing or partial:** the spec asks for it and the diff does not do it, or does only part.
- **Out of scope:** the diff does it and the spec did not ask. Include refactors, renames, dependency bumps and formatting churn mixed into a behavior change.
- **Looks wrong:** the diff addresses the spec line but the behavior differs from what it asks.

Keep this apart from the standards check: the rules in the repository's instruction file and contributor docs. Report each separately. Do not merge or rank findings across the two; a change can match its spec and break a house rule, or the reverse.

## 6. Merge danger

Describe the risk; do not decide it. The reviewer decides.

**Door.** Say whether merging can be undone by a revert.

- Two-way: a revert restores the prior behavior with no leftover effect.
- One-way: a revert does not undo it. Examples: a migration that drops or rewrites data, deleted files or records, a published package or API version, a contract other services already consume, sent messages or emails, changed permissions or rotated secrets.
- Mixed: name which part is one-way.

**Blast radius.** Say what could break and who or what is affected: end users, a named screen, API consumers, other services, background jobs, stored data, CI, other contributors, the deploy. Stay within the supplied scope: the diff, the files it changes and the immediate surrounding code. Within that scope, look past the changed lines for shared callers, data formats, config, flags and anything that reads the same records. Name what lies beyond it under Not checked rather than guessing.

**Safety fact.** Most risky-looking changes depend on one fact, such as "this path only runs for new accounts" (`evidence.md`, section 8). State it with its certainty label. If it is not **Ran** or **Reproduced**, write `unproven` and name the check that would prove it.

**Risks.** List each open risk: how it breaks, where (`file:line`), how likely and how costly, and the cheapest check. List risks you checked and cleared in a separate **Cleared** list with the reason (`evidence.md`, section 9). Do not mix the two.

**Rollback.** Say what undoing the change takes, or `Unknown`.

## 7. Template

Drop a section only where marked optional. Keep the order.

```markdown
Gate changes: <one line per change with file:line and reason | none found>

## Summary
<one or two sentences: the problem and the resulting behavior, labeled>
<the visual from section 3, or omit for a tiny diff>

## Key changes
- <observed change> [label: file:line]
- <interpretation, marked as such> [Traced]

## Spec check
- Missing or partial: <spec quote> -> <file or "not found">
- Out of scope: <file> -> <what it does that was not asked>
- Looks wrong: <spec quote> -> <file:line and the difference>
<or: No spec supplied; spec check skipped.>

## Standards (optional: only with a finding)
- <rule and where it is written> -> <file:line>

## Evidence
- <behavior>: <label and source: supplied command, exit status, counts | supplied screenshot pair | file:line>
- No evidence supplied for <behavior>. Cheapest check: <command or capture>.
- Skipped or unavailable: <check and reason>

## Merge danger
Door: <two-way | one-way | mixed: which part>
Blast radius: <who and what is affected>
Safety fact: <fact> [label | unproven: check that would prove it]
Risks:
- <how it breaks> at <file:line>; likelihood <low/medium/high>; cost <low/medium/high>; check: <cheapest check>
Cleared:
- <risk> cleared because <reason> [label]
Rollback: <steps | Unknown>

## Open questions
- <decision the reviewer or author must make>

## Not checked
- <areas, files or environments the brief did not cover>
```

## 8. Length budget

- Aim for 40 lines for a typical change and stay under 80 for a large one. Count the visual.
- One line per key change, per risk and per gate change. No paragraphs over three sentences.
- Large diff: summarize by area, list the files you did not read under Not checked, and do not stretch the brief to cover them.
- Cut adjectives, praise and quality claims. Cut any sentence a label cannot be attached to.
