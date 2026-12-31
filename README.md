# GhostCTO profiles

GhostCTO profiles by Montcao are portable [Agent Skills](https://agentskills.io/) for bounded software work. Each profile gives a compatible agent a focused workflow for one kind of task. A profile does not change host permissions or install anything by itself. In the Claude Code plugin, the issue triager, lint fixer and PR summarizer run on an inexpensive model by default, and a profile that delegates can spawn subagents for bounded steps when the host supports them and the user allows it.

## Install

The tested `skills` CLI (1.7.0) requires Node.js 22.20.0 or newer and Git. From your project directory, install one profile with:

```sh
npx skills add montcao/ghostcto-profiles --skill ghostcto-developer
```

Replace `ghostcto-developer` with another profile name from the catalog below. The CLI is interactive; review its target and confirmation prompts before accepting them.

To install from a local clone of this repository, run this command from the clone root:

```sh
npx skills add . --skill ghostcto-developer
```

Remote installation was verified for the first eight profiles and the three application specialists with skills CLI 1.7.0, Node.js 22.21.1, and the Codex installation target. This confirms distribution, not task quality or cost savings. For a safe local test, use a temporary project rather than your normal agent setup.

### Claude Code plugin

In a Claude Code session (2.1.275 or newer), install the `ghostcto` plugin to get every published profile at once:

```
/plugin install ghostcto --marketplace montcao/ghostcto-profiles
```

On an older version, add the marketplace first:

```
/plugin marketplace add montcao/ghostcto-profiles
/plugin install ghostcto@ghostcto-profiles
```

Plugin skills drop the `ghostcto-` prefix and take the plugin namespace instead, so `ghostcto-developer` becomes `ghostcto:developer`. The one exception is `ghostcto-bigboss`, which the plugin names `ghostcto:start`. The plugin under `plugins/ghostcto/` is generated from `skills/` with only that name changed. A plugin install from this repository was verified on 2026-11-13: the installed skills matched `plugins/ghostcto/skills/` exactly.

The plugin also ships one Claude Code hook, `herdr-ghosts` (`plugins/ghostcto/hooks/`). It does nothing unless Claude Code is running inside a [herdr](https://herdr.dev) pane. Inside one, it records what the session does so a herdr pane can show which GhostCTO profile is working, what each profile did, and a short recap. It writes to `~/.local/state/ghostcto/herdr/`, readable only by you: the herdr pane id, session id and time of each event; which GhostCTO profile started; each tool's name with one detail (a file path, a subagent type, or the program and subcommand of a shell command, never its arguments); and the end of each turn. It also keeps Claude's latest reply, cut to 4 KB with common token formats removed, and deletes it when the session ends. It stores no prompts, file contents or command output, prints nothing, and never blocks a prompt.

`plugins/ghostcto/contract/` describes the plugin for other tools: `contract.json` lists each profile's id, name, category, delivery role and skill names, and `herdr-events-v1.json` shows the exact events the hook writes. Both carry a version that changes only when a field is removed or changes meaning.

### Update

Each release is listed on the [releases page](https://github.com/montcao/ghostcto-profiles/releases).

Claude Code can update the plugin for you: run `/plugin`, open **Marketplaces**, select `ghostcto-profiles`, and choose **Enable auto-update**. Third-party marketplaces start with auto-update off. Once it is on, Claude Code refreshes in the background and shows `Plugin updated: ghostcto · Run /reload-plugins to apply`.

To update by hand, from a terminal; restart Claude Code to apply:

```sh
claude plugin marketplace update ghostcto-profiles
claude plugin update ghostcto@ghostcto-profiles
```

Skills CLI, from your project:

```sh
npx skills update                      # every installed skill
npx skills update ghostcto-security    # one skill
npx skills update -g                   # globally installed skills only
```

## Profiles

<p>
  <img src="assets/developer.svg" width="110" alt="Developer ghost" />
  <img src="assets/test-writer.svg" width="110" alt="Test Writer ghost" />
  <img src="assets/docs-writer.svg" width="110" alt="Docs Writer ghost" />
  <img src="assets/issue-triager.svg" width="110" alt="Issue Triager ghost" />
  <img src="assets/pr-summarizer.svg" width="110" alt="PR Summarizer ghost" />
  <img src="assets/lint-fixer.svg" width="110" alt="Lint Fixer ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/security.svg" width="110" alt="Security ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/cicd-infrastructure.svg" width="110" alt="CI/CD Infrastructure ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/harness-engineer.svg" width="110" alt="Harness Engineer ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/committer.svg" width="110" alt="Committer ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/merger.svg" width="110" alt="Merger ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/issue-writer.svg" width="110" alt="Issue Writer ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/bigboss.svg" width="110" alt="Big Boss ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/mcp-apps-specialist.svg" width="110" alt="MCP Apps Specialist ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/web-specialist.svg" width="110" alt="Web Specialist ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/web-designer.svg" width="110" alt="Web Designer ghost" />
  <img src="https://raw.githubusercontent.com/montcao/ghostcto-profiles/main/assets/desktop-specialist.svg" width="110" alt="Desktop Specialist ghost" />
</p>

| Profile | Use it for |
| --- | --- |
| `ghostcto-developer` | One small, clearly specified implementation change |
| `ghostcto-test-writer` | Focused regression tests for a specified behavior or defect |
| `ghostcto-docs-writer` | Documentation grounded in code or an approved diff |
| `ghostcto-issue-triager` | Evidence-based summaries and suggested labels for supplied issues |
| `ghostcto-pr-summarizer` | A factual summary of a supplied diff and its checks |
| `ghostcto-lint-fixer` | Mechanical fixes for an explicit diagnostic set |
| `ghostcto-security` | Scoped exposure reviews and authorized repository hardening |
| `ghostcto-cicd-infrastructure` | Bounded CI/CD repairs, validation, and release workflows |
| `ghostcto-harness-engineer` | Auditing a repository for agent readiness, then building the approved docs, checks, hooks, and agent bounds |
| `ghostcto-committer` | Splitting finished work into commits that follow the repository's conventions, with messages that state only what was done |
| `ghostcto-merger` | Merging an approved pull request once its required checks pass on the head, then following the runs and downstream pull requests the merge starts |
| `ghostcto-issue-writer` | Writing a GitHub issue another agent can pick up cold, with evidence, decisions, scope, pass/fail acceptance criteria and a delivery score |
| `ghostcto-bigboss` | Planning a build from a vague goal, making the CTO calls, holding code to first-principles design, untangling a named area one approved fix at a time, routing steps to the other profiles, and checking their work |
| `ghostcto-mcp-apps-specialist` | MCP app architecture, implementation, and verification boundaries |
| `ghostcto-web-specialist` | Web application work across client, server, and tenant isolation |
| `ghostcto-web-designer` | Measured visual design for websites: typography, spacing, layout, hierarchy, contrast, motion, and responsive composition |
| `ghostcto-desktop-specialist` | Desktop application work including process and IPC boundaries |

The first twelve are task profiles for a single kind of work. `ghostcto-bigboss` coordinates them: it plans, decides, delegates and verifies, and is the place to start when you are unsure which profile fits. In the plugin it is `ghostcto:start`. The four specialists are broader application profiles, scoped to one platform; `ghostcto-web-designer` is the design side of `ghostcto-web-specialist`.

Visual code changes pair the implementation profile with `ghostcto-web-designer` by default. Engineering checks and a rendered design review are both required before calling UI work ready to ship. Small changes use a focused inline pass; changes with no visual or interaction effect skip the design step.

These profiles are intentionally limited to routine, bounded work. They should escalate unclear requirements, broad architecture changes, security-sensitive decisions, and work that exceeds the profile's output contract. Review generated changes and run the repository's own checks.

No universal quality, cost, speed, or model-performance claim has been established for these profiles. Evaluate them with the same task inputs, tools, and checks as a baseline, and record failures, retries, escalation, latency, and review effort. Treat unavailable model or host coverage as untested rather than estimating savings.

## Credits

Profiles that build on outside work name it in their own instructions and here. Credited ideas are written in GhostCTO's own words unless noted; adapted text keeps its original license, listed in [`NOTICE`](NOTICE).

| Profile | Builds on | License | How |
| --- | --- | --- | --- |
| `ghostcto-security` | [security-audit-skill by Cloudflare](https://github.com/cloudflare/security-audit-skill) | MIT | Ideas for the codebase audit method; no upstream text included |

Credit is not endorsement. To propose building on other work, open an issue with the source, its license, and what you want to adapt.

## License

The profile content is available under the Apache License, Version 2.0 in [`LICENSE`](LICENSE). Dependencies, host tools, and the upstream `skills` CLI retain their own terms.

The Apache-2.0 license applies from this license-change revision onward. Earlier tagged releases retain their original MIT license. See [`NOTICE`](NOTICE) for attribution. Third-party licenses are unchanged.
