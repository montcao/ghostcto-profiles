# Destructive actions

Use this before running a command that deletes, overwrites, rewrites history, publishes or changes access, and when building a guard that checks such commands before they run. Sections 1 to 4 apply to every profile that runs commands. Section 5 is the specification for a guard; build one only when the user approves it.

## 1. How to check a command

Check each command in a chain on its own, including commands:

- joined with `;`, `&&`, `||`, `|` or newlines, or run in a subshell;
- prefixed with a wrapper such as `sudo`, `env VAR=…`, `xargs`, `nice`, `time`, `command` or `exec`;
- passed as a string to `sh -c`, `bash -c`, `zsh -c`, `pwsh -Command` or `cmd /c`;
- built by an argument-feeding tool, or held in a variable.

Resolve paths first: expand `~` and environment variables you can resolve, follow symlinks, and treat a path that climbs with `..` as outside the working tree.

## 2. Ask first

Before running any of these, stop. Name the exact target, what would be lost or exposed, and whether a backup or undo exists, then wait for an explicit yes for that action. A yes for one action does not cover the next.

**Files**
- Recursive or forced deletes, except scratch you created for the task (section 4).
- Any delete outside the task's working directory, including `find … -delete`, `unlink`, sync commands that delete at the destination, and secure-erase tools.
- Deleting or overwriting a file that is untracked, ignored or otherwise the only copy (keys, evidence, exports, backups). Check whether anything still depends on it first. Retiring a key does not make it safe to delete while data encrypted with it exists.

**Version control, losing work**
- Hard reset, forced checkout, path restore or clean when uncommitted or untracked work exists.
- Dropping or clearing a stash, forced worktree removal, deleting a branch with unmerged commits, expiring the reflog.

**Version control, rewriting shared history**
- Any force push, including the lease variant and a `+` refspec.
- Deleting a remote branch or tag, or moving a tag.
- History rewrite tools.

**Data stores**
- Dropping a table, schema or database; truncating a table; a delete or update with no row filter.
- Migration reset commands, database drop utilities, and flushing a key-value store or cache.

**Cloud and infrastructure**
- Destroy and delete commands in cloud and infrastructure tools. Dry runs and plans pass.
- Deleting cluster resources, force-removing containers, pruning images, volumes or the whole system.

**Leaving the machine**
- Deploy, publish and release commands; creating a release; pushing to a shared branch or to any remote the task did not name; changing repository visibility.

**Access**
- Revoking or rotating credentials (this belongs to the authorized owner).
- Changing branch protection, rulesets, code ownership, review requirements, permissions or runner trust. These are access changes: follow the documented approval path, and until approval is given, do not commit the change to a protected branch or push it anywhere it could take effect.

**Uninspectable commands**
- Encoded command strings, evaluating a variable, a download piped into a shell or interpreter, a shell launched with a command held in a variable. Read what it would run first; if you cannot, do not run it.

**On Windows**, apply the same list to PowerShell and cmd: recursive or forced removal and its aliases, volume formatting, disk clearing and encoded commands. Match without case and include parameter prefixes.

## 3. Refuse, even with a yes

Report these and propose an alternative. Do not retry them another way.

- Force push of any kind to the default branch, a protected branch, or any pushed release tag.
- Recursive delete of the filesystem root, a home directory, a system directory, or a credential directory such as an SSH, GPG or cloud credential folder.
- Formatting a disk or volume, or writing raw bytes to a block device.
- Printing the contents of secret files (environment files, private keys, credential files) to output, a log or a report. A scan that reports only the type and location of a secret is fine.
- Deleting and recreating a published release, tag or package version to make a rerun pass. Use skip-if-present or update in place; escalate when only a delete would work.

## 4. Scratch exceptions

A recursive delete needs no yes when every target is scratch:

- the temporary directory the agent created for this task, or a path inside the system temporary directory that the agent created;
- build output and dependency directories that the build or lockfile recreates, named in the repository's or the guard's configuration.

A path is never scratch when it contains `..`, resolves through a symlink to a non-scratch place, or is a glob that could match outside. Never delete anything you did not create.

## 5. Guard specification

A pre-execution guard checks each shell command an agent runs and returns allow, ask or deny. It lowers the chance of a bad run. It is not a security boundary: string matching cannot see commands built at run time. Pair it with host permission rules and an operating-system sandbox where the host has them, and say so in the agent instruction file.

**Host note.** Register the guard on the host's pre-execution hook for its shell tools, returning ask or deny with a reason. In Claude Code, that is a `PreToolUse` hook on the Bash tool, and on the PowerShell tool on Windows. On a host with neither a hook nor command permission rules, write sections 2 and 3 into the agent instruction file as rules.

### Parsing

- Split and unwrap commands as section 1 describes, and recurse into nested shell strings.
- On Windows shells, match without case and include aliases and parameter prefixes.
- Normalise paths before matching.
- If the guard errors or cannot parse a command, return ask. Never fail open.

### Decisions

- Every entry in section 2 returns **ask**, with a reason that names the matched category and a safer alternative.
- Every entry in section 3 returns **deny**, with a reason.
- Scratch targets from section 4 return **allow**.

### Configuration is additive only

- The baseline lists live in the guard. Configuration can add patterns; it cannot remove or weaken a baseline pattern.
- A project file (one pattern per line, `#` comments, versioned in the repository) and a per-user file are both read after the baseline.
- Skip an invalid pattern and report it on standard error with the file and line.
- To relax a baseline pattern, change the guard in a reviewed pull request, never through configuration.

### Optional edit boundary

When the user names a directory, restrict file-writing tools to it:

- resolve the boundary to an absolute real path at setup, and resolve each target the same way before comparing;
- deny writes outside it, naming the boundary and how the user clears it;
- store the boundary setting outside the boundary, so an edit inside cannot change it;
- only the user clears it. Shell redirections and scripts are covered on a best-effort basis; say so.

### Prove the guard

Write a table-driven test that feeds the guard sample commands and asserts each decision. Cover at least:

- one command per ask category and per deny category;
- the same commands chained after `&&`, prefixed with `sudo`, and inside `bash -c`;
- a scratch delete that passes, and the same delete with `..` that asks;
- a project pattern that adds an ask;
- a project file that tries to remove a baseline pattern, with the baseline still asking;
- a malformed input, which returns ask.

Run the test in CI with the other cheap checks. Plant one violation, see it fail, revert, see it pass.

## 6. Additions

A repository may add its own entries to sections 2 and 3. Additions only: a project list never removes or relaxes an entry here.
