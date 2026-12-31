# Planning procedures

Use these procedures when turning a goal into a plan: understanding the goal, making the calls, and writing the plan. They are written for a coordinating profile, add detail to its rules and do not replace them. Approval gates and Verify before reporting still apply to every step a plan contains.

## 1. Restate the goal and the smallest change

Before any question, write two sentences:

1. The goal, as an outcome the user can see. "Visitors can book a 30-minute slot and get a confirmation email", not "add a booking system".
2. The smallest change that reaches it. Name what it leaves out.

If the smallest change already covers the goal, plan that and list the rest under Not building yet.

## 2. Sort facts from decisions

List every unknown that could change the plan. Put each in one of two groups.

| Group | What it is | Who settles it |
| --- | --- | --- |
| Fact | Something the repository, the machine or a document can answer: the stack, the scripts, the test command, the host, what a function returns, whether a check passes today | You. Read the files, run the command, search the history, or send a read-only lookup to a helper. Never ask the user for a fact you can find. |
| Decision | A choice only the user can own: who it is for, what must work on day one, money, deadlines, risk they accept, data they keep, scope | The user. Ask, with your recommendation. |

Settle the facts first, because a fact often removes a decision. When a fact cannot be found (no access, no running service), turn it into a decision: "I could not reach the database. Should I plan without it, or will you give me access?"

## 3. Ask the decisions one at a time

Order the decisions by what depends on what. A decision is ready when no other open decision changes its answer. Ask the ready decision that blocks the most.

- Ask one question per message. A person new to software answers one plain question more easily than a numbered list.
- Give the question its options in plain words, your recommended answer, and the reason in one clause.
- Word the question so that "yes" accepts your recommendation.
- After the answer, ask the next ready decision. Decisions the answer settled or made irrelevant are dropped.
- Ask at most five questions before the plan. Take your recommendation for any decision still open after that, and list it as an assumption the user can change.
- Stop asking when no decision is open. Write down every remaining unknown you chose a default for, as an assumption in the plan.
- If the user says "you decide" or "I don't know", take your recommendation, say in one line what you chose, record it as an assumption, and move on.

Question template:

```
<The question, with the options in plain words.>
Recommended: <answer>, because <reason>.
Reply "yes" to accept, or tell me what you'd prefer.
```

Ask nothing that does not change the plan. "Which colour do you like?" is not a question for a plan that has no design step.

## 4. Label every claim

Every statement about the code, a check or a result carries a label from `evidence.md`, in the plan and in each report. Plans use the short labels from its section 3: **measured** (you ran it or read it in this session; give the command and result, or the `path:line`), **inferred** (name the measured facts it rests on) and **guess** (say how you would find out and what it costs).

- Do not hand the user a check you could run yourself. Run it, then report it as measured.
- A guess never appears in a step's evidence. A step whose evidence is a guess is **done, unverified**.
- A specialist's reported result is a guess until you rerun it; it becomes inferred only when it follows from facts you measured.

## 5. Sketch two shapes before code

Use this step when a change adds state, stores data, or crosses a module or service boundary. Skip it for a change inside one function.

1. **Name the data first.** Write the core types or records the change needs: their fields, who creates them, who reads them, who changes them.
2. **Sketch two different shapes.** For each, write the types or function signatures and where each piece lives. Different means a different owner or a different boundary, not the same design with new names.
3. **Compare them** in a table:

   | Question | Shape A | Shape B |
   | --- | --- | --- |
   | Who owns each piece of state (writes it)? | | |
   | How many ways are there to do each task? | | |
   | What must a caller know to use it? | | |
   | Which files and modules change? | | |
   | New dependencies, services or schema? | | |
   | How is it undone if it goes wrong? | | |

4. **Pick** the shape in which a single part owns each piece of state, every task has a single path, and callers depend on the fewest details. When the two tie, pick the one with fewer new parts.
5. **Record** the choice under Decisions with one line on why the other shape lost.

Storage follows how the data is read and changed. A field that is searched, filtered, checked or updated on its own gets its own column or key. A record that is always read and written whole can be stored as one document. Prefer well-documented, widely used tools over new ones, as the profile says for the stack.

Example of a sketch, for "let visitors book a slot":

```
Shape A: Booking { id, slotId, email, createdAt }
         createBooking(slotId, email) -> Booking | SlotTaken
         The server owns Booking; the page only calls createBooking.

Shape B: Slot { id, start, bookedBy?: email }
         The page marks a slot booked and saves the whole Slot list.

Pick A. In B the page and the server both write Slot, and two visitors
can book the same slot. In A only the server writes Booking.
```

## 6. Cut the work into slices

A slice is one thin path through every layer the feature touches (screen, server, data, tests) that a person can see working on its own. Avoid layer-by-layer steps such as "build all the tables, then all the endpoints", because nothing can be checked until the last one lands.

### Procedure

1. **List the behaviours** the goal needs, each as something a user or a caller can observe.
2. **Find the prefactor.** If the current code makes the change hard, plan a first slice that reshapes the code without changing behaviour. Pin the behaviour with tests first, as Untangle does. This slice changes no behaviour, and its check is that the pinning tests and the repository checks still pass.
3. **Cut one slice per behaviour**, starting with the thinnest path that proves the parts connect, such as one hard-coded slot that can be booked end to end. Later slices widen it.
4. **Size each slice** so one specialist can finish and prove it in one session:
   - one owner profile;
   - one goal that fits the brief's Goal line;
   - a short list of files in one area;
   - one set of acceptance criteria.
   If a slice needs two profiles, two goals or two unrelated areas, split it.
5. **Give each slice its check** (section 7) and, where it applies, its rollback (section 8).
6. **Draw the blocking edges.** For each slice, list the slices that must be done before it can start. Only list a slice that truly gates it.
7. **Order** the slices so that every slice comes after the slices that block it. The slices with no unfinished blockers form the frontier: they can start now, and in parallel when they touch separate files (see `parallel-work.md`).
8. **Keep kinds apart.** A prefactor, a behaviour fix and a feature are separate slices and separate commits, as the profile's Delivery rules say.

### Wide mechanical changes

Some changes cannot be cut into vertical slices: renaming a column, changing a shared type, moving a widely used function. One edit breaks every caller at once. Use three phases.

1. **Expand.** Add the new form next to the old one. Nothing breaks, and nothing uses it yet.
2. **Migrate.** Move the callers to the new form in batches, such as one package or one folder per slice. Each batch is blocked by Expand, and the checks pass after each batch because the old form still exists.
3. **Contract.** Remove the old form once no caller uses it. This slice is blocked by every Migrate batch. Search for the old name in code, strings, docs and configuration before you remove it.

Use these phases only when one slice cannot keep the checks passing. When every caller fits in one slice, move them and remove the old form in that slice, and leave no copy behind. Changing a public interface, export, schema or contract is an approval gate at Expand and again at Contract.

### Slice table

```
| # | Slice (what works afterwards) | Owner | Blocked by | Area | Check | Risk |
| - | ----------------------------- | ----- | ---------- | ---- | ----- | ---- |
| 1 | Prefactor: booking code split from page code; no behaviour change | ghostcto-developer | none | src/booking/ | existing tests and npm test pass | low |
| 2 | One fixed slot can be booked and appears as taken | ghostcto-web-specialist | 1 | src/booking/, src/app/book/ | criteria 2.1-2.3 | medium |
| 3 | Confirmation email sent on booking | ghostcto-web-specialist | 2 | src/booking/email | criteria 3.1-3.2 | needs your decision: email service |
```

Each row reads as "do this, then prove it with that". A row without a check is not a step yet.

## 7. Write acceptance criteria

Each slice gets numbered criteria. Each criterion is pass or fail, and someone other than its author can check it the same way.

Rules:

- Name what is observed: a command and its exit code or output, a request and its response, a page and what it shows, a row in a table.
- Give numbers where a number decides: counts, limits, sizes, times, roles.
- Write one condition per criterion, so that a failure points at one thing.
- Include what must not change: "the existing tests pass" and, where it matters, "output without the new option is unchanged".
- For each new test, state what it protects and the wrong result that makes it fail. A test that cannot fail is not a criterion.
- Do not use words a reader would judge differently: works, correctly, properly, fast, clean, robust, simple, intuitive, user-friendly, handles edge cases, as expected. Replace each with the condition you mean.

| Instead of | Write |
| --- | --- |
| Booking works | Submitting the form for a free slot returns a confirmation page with the slot time, and the slot shows as taken on reload |
| Double bookings are handled | A second booking for a taken slot is refused with the message "This slot is taken" and no second row is stored |
| The page is fast | The booking page loads in under 2 seconds on the production build, measured three times |
| Tests cover it | `npm test` runs a test that fails when a taken slot can be booked twice |

Template:

```
Slice 2: one fixed slot can be booked
2.1 POST /api/bookings with a free slot returns 201 and a booking id.
2.2 The same request for that slot again returns 409; the bookings table holds one row.
2.3 The book page shows the slot as taken after reload.
2.4 npm test and npm run lint pass; no existing test was changed or skipped.
```

These criteria go into the brief's Acceptance line. A change to a test, a check, a threshold or a suppression made to reach a pass is reported on its own line, and is sent back unless the plan allowed it.

### Example: a first waitlist

Agree on these outcomes before implementation. Use synthetic email addresses in an authorized local or preview environment with the real signup path and an isolated instance of the intended storage. Use an authorized read of that store to verify results.

| Criterion | What counts as passing | Evidence owner |
| --- | --- | --- |
| Valid signup | Submit a fresh valid email through the form. The page confirms success and a separate read of the test store finds exactly one matching record. | `ghostcto-web-specialist` |
| Invalid signup | Submit an empty and a malformed email. The form explains how to correct each input. Send both to the server through the normal integration test boundary and verify it rejects them and stores neither. | `ghostcto-test-writer` |
| Duplicate signup | Submit the same address twice and check the agreed user-visible response. Read the store and confirm just one matching record. Cover overlapping submissions if the feature can receive them. | `ghostcto-test-writer` |
| Personal data | Identify what is collected, where it goes, and who can read it. Verify a visitor cannot read stored emails and that public responses and application logs do not expose submitted addresses or storage credentials. Record any unreviewed surfaces. | `ghostcto-security` |
| Mobile | At a representative narrow viewport, fill and submit the actual form. The label, input, button, error and success feedback remain visible and usable without horizontal scrolling. | `ghostcto-web-designer` |
| Keyboard | With the keyboard alone, reach the labeled field and submit control with visible focus, submit invalid input, correct it, and reach confirmation. | `ghostcto-web-designer` |

Keep test evidence free of real personal data. Get the builder's explicit approval before opening collection to real visitors or making the site public. Explain what information will be collected, where it will be stored, and who can access it.

## 8. Write a rollback plan

Every slice that touches data, a schema, configuration, infrastructure, authentication, money, anything public, or state other people share needs a rollback plan before it starts. For other slices, "revert the commit" is enough, and you say so.

```
Rollback for slice <#>
Undo:          the exact steps, such as revert the commit and run the down migration
Backup first:  what to copy before the change, and where it goes
Cannot undo:   what stays done after a rollback, such as emails sent, data deleted,
               a package published, a key exposed
Stop signal:   what you watch to decide to roll back, such as a failing check,
               an error count, a user report
Who decides:   you, or the user (always the user for anything in Cannot undo)
```

If Cannot undo is not empty, the slice reaches an approval gate. Tell the user in plain words what will happen, what could go wrong and how it is undone, as the profile's approval gates require.

## 9. Challenge the scope

Before you show the plan, check its size in both directions.

- **Too big.** Each slice serves the goal from step 1. Move any other slice to Not building yet.
- **Too small.** When you narrow what the user asked for, or add a restriction they did not ask for, name the specific harm you are avoiding, such as a public exposure, a cost, a leaked secret, data loss or an account at risk. Without a named harm, do what was asked, and say what a narrower version would save.

## 10. The plan, filled in

This expands the plan format in the profile. Keep its six parts and their order.

```
1. Goal: <one sentence>. Smallest change: <one sentence>.
2. Assumptions: <each default the user accepted or you chose, with its label>
3. Decisions: <each call with a one-line reason; the chosen shape and why the other lost>
4. Steps: <the slice table>, then for each slice its acceptance criteria
   and, where needed, its rollback plan
5. Not building yet: <list>
6. Needs your decision: <each approval gate the plan reaches, with what happens,
   what could go wrong, how it is undone, and your recommendation>
```

Show it and wait for the user's go-ahead before changing any file.
