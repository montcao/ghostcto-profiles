# Security findings: evidence, severity and action

Use this after a candidate passes the gate in a codebase audit, or a category in `security-review.md` flags something in a change review. It covers what a finding must carry, how to keep or drop it, how to rate it, and what to fix versus ask about. The certainty ladder, the verdicts, the safety fact and rerun rules are in `evidence.md`. Commands that need a yes first are in `destructive-actions.md`.

## 1. Evidence each blocking finding carries

A finding blocks a push, merge or publication only when it carries all of these. A candidate missing the location, the quote or the trace is not a blocker: mark it needs validation, or drop it.

- **Location.** `path:line` at a stated revision.
- **Quoted code.** The few lines that matter, quoted as data. Redact any secret value.
- **Trigger trace.** The lower-trust principal, the input or action they control, and each hop from entry point to effect as `path:line`, ending at the result.
- **Callers.** Who reaches the code, the search that found them, and the siblings from the sibling sweep (`security-review.md`, section 15).
- **Missing control.** The check that should stop it and why it does not apply on this path.
- **Proof.** The command you ran and the output it printed, with its level on the ladder in `evidence.md`. If nothing could run safely, say why and give a check the owner can run.
- **Fix.** The smallest change that closes it at the source.

Never cite a command you did not run. Never present a mock, fixture or static read as a live check. Report unverified work as unverified; it is not the same as done.

## 2. Keep or drop a candidate

1. Push each fact the finding depends on down the ladder in `evidence.md`, and record where it stopped.
2. **Confirmed** needs level 4 (ran) or 5 (reproduced). Level 3 (traced) is enough only when running the code is not allowed under the profile's safe-execution rules and the owner can observe the result; say which.
3. **Needs validation** stops at level 2 or 3 because a fact outside the source blocks it. Name the blocking fact and a safe check the owner can run.
4. A candidate at level 1 is dropped and kept in the rejected list with the reason.
5. Rerun the command behind each finding yourself. A finding from a subagent, an earlier pass, a scanner or a bot is level 1 until rerun.
6. Before keeping a finding, look once more for the control or precondition that makes it unreachable.
7. Find the safety fact for the change (`evidence.md`, section 8) before listing maybes, and report cleared risks apart from confirmed ones.
8. Combine findings with one underlying cause only after each has been verified.

## 3. Severity

Use the scale critical, high, medium, low, informational, for confirmed findings only. When the profile defines its own scale, use that.

- **Rate at demonstrated impact.** Never above it. Never below it either: a confirmed defect is not lowered because the fix is hard, the code sits outside the diff, someone skipped it before, or a lower-priority pass found it.
- **One root cause, one finding.** Rate it on its worst sibling and list the siblings under it. Do not split one cause into many findings to raise the count, or merge different causes to lower it.
- **Groups are one decision.** A source change plus its regenerated snapshots, or one limit raised in many files, is one finding.
- **Keep certainty, likelihood and impact apart.** The verdict states certainty. Severity states impact. Likelihood is a separate line.
- **Do not inflate.** A crash is a crash until the trace shows more.

Whether a finding blocks is a separate call from its severity:

- **Blocks:** any confirmed critical or high finding; any confirmed data loss, credential exposure, authorization or tenancy bypass, skipped sandbox, signature, redaction or consent check, or spending with no ceiling (a paid request, a retry or a loop that has no cap), whatever its rated severity; and every gate integrity finding until the owner decides it.
- **Fix in this change:** a real defect a caller will hit in normal use, in code the change touches.
- **Follow-up:** the same kind of defect in code the change did not touch. Record it as an issue or in the tech-debt ledger.
- **Note:** low and informational findings and hardening notes. Never a reason for another review round.

A standing blocker is reported to the owner. Running out of review rounds approves nothing.

## 4. Fix or ask

Apply fixes only when remediation is authorized (the profile's remediation step), one finding at a time, each with a regression test shown failing on the old code and passing on the fixed code. Within that authorization, split each finding:

**Fix without asking** when the fix is mechanical, has one correct form, and does not change behavior for legitimate users:

- Replace string-built query text with bound parameters carrying the same values.
- Replace a shell command string with an argument list carrying the same arguments.
- Quote variables and turn on strict mode in a script CI depends on.
- Pin a CI action already in use to the full revision of the version it already resolves to.
- Add a format or shape check on model output before it is stored or acted on.
- Stop logging or returning a secret value.
- Use the framework's default escaping where a raw-output escape hatch is not needed.

**Ask the owner** when reasonable engineers could choose different fixes, or the fix touches access or behavior:

- Authorization, tenancy and authentication logic.
- Races that need a lock, constraint, migration or isolation change.
- Enum completeness, where the new value's handling is a product decision.
- Gate integrity, always. Offer the options: restore the gate, keep the change with a recorded justification, fix the underlying failure, or split the change.
- Removing functionality or changing behavior users can see.
- Fixes larger than about 20 lines.
- Migrations and data repairs.
- Adding, removing or upgrading a dependency.
- Credential revocation or rotation, which belongs to the authorized owner.
- Narrowing or widening workflow permissions, branch protection or runner trust, which are access changes.
- Anything on the ask-first list in `destructive-actions.md`.

Batch the questions into one message, each with the finding, the recommended fix and the alternatives.

**Data repairs.** A repair must be its own explicit command or flag, show a dry run that lists the affected rows before any write, and never run as part of an upgrade, a migration or application start. Report any repair that runs without being asked, changes data without showing a preview first, or is invoked during an upgrade, a migration or start.

## 5. Writing up a finding

Write each finding in this shape:

```
[<verdict>] [<severity or "unrated">] [<blocks | fix now | follow-up | note>] <one-line title>
Location: <path:line> at <revision>
Principal and input: <who, and what they control>
Trace: <entry path:line> -> ... -> <effect path:line>
Missing control: <what should stop it and why it does not>
Siblings: <path:line list, or "none; searched with <command>">
Proof (level <n>): <command> -> <output excerpt>
Fix: <smallest change at the source>
```

Then list cleared risks, rejected candidates with reasons, and the categories marked not applicable or not checked. Say "no findings in these checks", never "secure".
