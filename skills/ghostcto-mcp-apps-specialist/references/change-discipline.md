# Change discipline

Use this to decide the scope and shape of a change and to restructure code without changing what it does. It applies to every change a profile makes to code, not only refactors. Running the checks, the repair limit and the list of ways not to weaken a check are in `check-loop.md`. Tests and their value are in `testing.md`.

## 1. Before the first edit

1. Restate the request as one or two sentences of observable behavior: what a user, caller or test will see that it does not see now.
2. List your assumptions: about inputs, formats, callers, scope and which files may change. Put them in the report.
3. If the request can be read two ways and the readings lead to different code, stop and name both. Do not pick one silently.
4. If a simpler approach than the one asked for would meet the goal, say so before building the larger one.
5. Turn the goal into checks you can run. Examples:
   - "Add validation" becomes "tests for each invalid input fail, then pass".
   - "Fix the bug" becomes "a test reproduces it, then passes" (see `debugging.md`).
   - "Refactor X" becomes "the behavior pin passes before and after".
6. For a change with more than one step, write a short plan where each step names its check:
   ```
   1. Add the parser case -> check: parser tests
   2. Wire it into the command -> check: command integration test
   ```
7. Run the checks you plan to use once before editing, and record which already fail (`check-loop.md`, section 2). Only a failure seen in this first run may be called pre-existing.

## 2. Scope: every changed line traces to the request

Read your diff before reporting. For each changed line, name the part of the request it serves. A line that serves none is removed.

Do not:

- Reword, reformat or reorder code next to your change.
- Rewrite comments you did not need to change, or add docstrings to code you did not write.
- Rename things you did not need to rename.
- Tighten or extend validation, logging or behavior beyond the request.
- Refactor code that works and is not in the way.

Match the file's existing style even where you would choose differently: quotes, naming, import order, error style, test layout. A formatter the repository runs on its own is fine; a style change you make by hand is not.

Dead code:

- Remove imports, variables, functions, types, tests and files that your change made unused.
- Leave pre-existing dead code outside the requested scope. Report it with its path, and record it as follow-up work under the profile's rules. When the user explicitly requests retirement or dead-code cleanup, verify active consumers before removing that code and its unused tooling.

How to recognise drift in your own diff:

- Lines changed in a function the request did not mention.
- Whitespace, quote or import-order changes outside your hunk.
- A new parameter, option or branch that no current caller uses.
- The diff is several times longer than the behavior change it delivers.

## 3. No speculative code

Build for the callers and cases that exist today. Add nothing on the grounds that it may be needed later.

- **Abstraction**: no interface, base class, factory, strategy or plugin point with one implementation. An abstraction earns its place when at least two real implementations use it now, or a test needs a second one in place of the real dependency. Imagine deleting a wrapper you wrote: if its callers would get simpler, it should not exist.
- **Configuration**: no new option, flag, environment variable or setting the request did not ask for. Hard-code the one value in use, in one place.
- **Error handling**: handle errors that can occur at this point: input from users, files, networks and other processes. Do not add checks for states the code's own types or callers already rule out. Do not catch an error only to log it and carry on.
- **Features**: no extra modes, formats or edge-case behaviors beyond the request.

If your change is much longer than the behavior needs, rewrite it shorter before reporting.

When an abstraction is warranted, make it easy to test: pass dependencies in rather than creating them inside, return results rather than changing shared state, and keep the interface small. Tests go through the same interface callers use.

## 4. Restructuring without changing behavior

A refactor changes structure and leaves behavior alone. Take only the refactors the profile and the task allow; for a profile limited to small changes, that means small refactors inside the named files. A reshape across a subsystem, or one that changes a public contract (an interface other code or other teams rely on), goes back as an escalation unless the task explicitly includes it.

If you find a real bug or a missing feature while restructuring, do not fix it inside the refactor. Finish the structural change against the current behavior, then report the bug or fix it as a separate change if it is in scope.

1. **Pin the behavior.** Before moving anything, write a test that records what the code does now: a characterization test (one that asserts current output, right or wrong), a snapshot, or a script that compares outputs for a set of inputs. If the area has no tests, write the pin first. A typecheck or lint pass is not a pin.
2. **Name the target shape.** In two or three sentences, say what the code should look like when done: which modules, which types, which calls. The target should remove branches, duplicate paths or states that should not exist. If it only adds a layer of indirection, do not make it.
3. **Subtract first.** Delete dead code, fold wrappers that have one caller, drop duplicate validation and remove stale references before adding anything new.
4. **Move in small steps.** Run the pin after each step. A step that turns the pin red is reverted, not patched.
5. **Migrate callers and delete the old path in the same change.** When you change a function's signature or replace a module, update every caller and remove the old version. Do not leave a compatibility wrapper or two parallel paths. If a caller sits outside the task's scope or outside the repository, stop and escalate instead.
6. **Check renames by search.** After a rename, search for the old name in code, strings, configuration, docs, comments and test names. Renames miss these.
7. **Prove behavior is unchanged** on the real output: rerun the pin, and for larger moves compare old and new outputs on the same inputs or run the feature itself. "It compiles" is not proof.
8. **Keep it only if it helps a reader.** If the result is not easier to read or change somewhere you can name, revert it.

Report the structure that changed, the pin and its result, the equivalence check, and what you reverted.

## 5. Before reporting

- [ ] Every changed line traces to the request (section 2).
- [ ] No abstraction, option or branch without a current caller (section 3).
- [ ] Imports, helpers and files the change made unused are gone; older dead code is reported, not removed.
- [ ] A refactor has its pin, its equivalence check and nothing reverted silently (section 4).
- [ ] No check was weakened (`check-loop.md`, section 5), and every reported check was rerun after the last edit.
- [ ] Assumptions, the readings you rejected, and follow-up work are in the report.
