# DevEnvironment
[![Latest stable test run](https://github.com/AgenticWires/DevEnvironment/workflows/Tests/badge.svg)](https://github.com/AgenticWires/DevEnvironment/actions)
![Subagents: 1](https://img.shields.io/badge/subagents-1-blue)
![Skills: 2](https://img.shields.io/badge/skills-2-blue)

A baseline library of subagents and skills to prepare development environments: containers that build, test data that matches the schema, and proof that both work before anyone reports success.

- **Evidence, not guesses.** Every choice traces back to a file in the repository: a lockfile, a migration, a type.
- **Proof before reports.** Definitions verify their own output — containers that build and match the host user, factories that follow the schema — before claiming success.
- **No model hard-wired.** A `complexity` tier per definition plus dispatch-time model assignment lets any harness pick the cheapest model that fits the task.

> [!TIP]
> 
> Skills change _how_ you work, subagents change _who_ does the work. When a task fits a narrower agent, dispatch it instead.

## Become a sponsor

[![](.github/assets/support.png)](https://github.com/sponsors/DarkGhostHunter)

Your support allows me to keep this package free, up-to-date and maintainable. Alternatively, you can **[spread the word!](http://x.com/share?text=I%20am%20using%20this%20cool%20agent%20library&url=https://github.com%2FAgenticWires%2FDevEnvironment)**

## Requirements

- An agent harness with native subagent and skill discovery (Claude, Codex, Cursor, OpenRouter, ZCode, to name some).
- MCP support for tool access. It is not required, since every definition falls back to plain search and file reads when a capability is missing.
- [Node.js](https://nodejs.org) 22.20 or later for the skills CLI. The agents script only needs `sh`, `tar` and `curl` or `wget`.

## Installation

You never need to clone this repository. The skills go in with the [skills.sh](https://skills.sh) CLI, which installs them into the discovery path of every agent harness it detects:

```bash
npx skills add AgenticWires/DevEnvironment
```

By default it asks which skills and harnesses to use. Add `--all -y` to install everything without questions, or `-g` to make the skills available across projects. Run the command again to update the installed skills.

The skills CLI only distributes skills, so the subagents go in with a small copy-only script:

```bash
curl -fsSL https://raw.githubusercontent.com/AgenticWires/DevEnvironment/1.x/install-agents.sh | sh
```

It copies `agents/` into `~/.agents/agents` and makes the installed files identical to the repository versions on every run. Files that are already equal are left untouched, and anything else in the target directory is never deleted, so it installs side by side with [Orchestrate](https://github.com/AgenticWires/Orchestrate).

> [!WARNING]
> 
> The script **overwrites** the installed files without asking. Adapt the copies elsewhere, or your changes will be gone on the next update.

| Option | Effect |
| --- | --- |
| `--dry-run` | Reports what would change and writes nothing. |

Environment variables: `DEVENVIRONMENT_REF` installs a tag or commit instead of `1.x`, `DEVENVIRONMENT_HOME` installs somewhere other than `~/.agents`, and `DEVENVIRONMENT_SOURCE` installs from a local checkout.

## Adapting to your harness

Neither installer configures any harness. Skills follow the Agent Skills spec, so a harness that supports it loads them directly, and you tune model and effort at dispatch time as described in [Assigning models](AGENTS.md#assigning-models).

Subagent definitions need translating into whatever the harness records, so ask it to adapt them: "Adapt the DevEnvironment subagents in `~/.agents/agents` to this harness, following AGENTS.md." Write the adapted copies to the harness's own discovery paths and leave the files in `~/.agents/agents` as they are.

After each update, adapt again the files the installer reports as installed or updated. To use the baselines in a single project only, run `npx skills add AgenticWires/DevEnvironment` inside it, which defaults to a project install, and bring the subagents with `DEVENVIRONMENT_HOME=<project> sh install-agents.sh`.

### Letting your agent install it

If your agent can run shell commands, paste this prompt. Replace `<harness>` with the agent's skills.sh name (for example `claude-code`):

```text
Install AgenticWires/DevEnvironment globally. Do not clone it.

1. Run: npx skills add AgenticWires/DevEnvironment --skill '*' --agent <harness> -g -y
2. Download https://raw.githubusercontent.com/AgenticWires/DevEnvironment/1.x/install-agents.sh to a temporary file and read it. Run `sh <file> --dry-run` and show me the report. Wait for my OK, then run `sh <file>`.
3. Download https://raw.githubusercontent.com/AgenticWires/DevEnvironment/1.x/AGENTS.md and read "Adapting into a harness" and "Assigning models". Adapt the subagents in ~/.agents/agents to this harness and write the copies to its own agent folder. Leave ~/.agents/agents unchanged. Set no model per definition, and tell me every choice you made.
4. Report what was installed, where, and anything you could not do.
```

`--all` is not the same as `--skill '*'`: it also installs into every harness the CLI knows. Naming one harness with `--agent` keeps the install small. The raw `AGENTS.md` is needed because neither installer copies it.

## How does it work?

Everything here is a platform-neutral source definition. An agent is a single Markdown document: a frontmatter with a `name`, a `description` and an optional `complexity`, one of five words, followed by the system prompt. A skill is a `SKILL.md` in a folder of the same name, with a frontmatter of `name`, `description` and an optional `license`, plus `references/` or `scripts/` when it needs templates or checks loaded on demand.

Nothing in the files points to a model, a provider or a harness. Baselines describe *what* to do and *when*, never *where*. The harness you import them into supplies the runtime: model, reasoning effort, tool access and permissions. The [baseline rules](AGENTS.md) govern imports and dispatches.

> [!IMPORTANT]
> 
> Treat imported baselines as read-only. Tune the runtime, not the baseline.

## The subagents

The complexity column is a suggestion, not a model choice.

| Agent | Complexity | Description |
| --- | --- | --- |
| `fixture-factory-generator` | routine | Generates factories, seeders and typed fixtures from existing schemas. |

## The skills

The complexity column is a suggestion, as for the agents.

| Skill | Complexity | Description |
| --- | --- | --- |
| `creating-devcontainers` | judgment | Builds and verifies a DevContainer from repository evidence, matching the host UID and GID. |
| `preparing-development-environments` | judgment | Takes a directory or nothing to a project with Orchestrate installed and a verified environment, optionally mirroring production. |

### It's working if

One observable signal per definition, to check an import or a run against.

- `fixture-factory-generator`: generated files imitate the repository's existing factories and never invent a field the schema does not have.
- `creating-devcontainers`: the container builds, the ownership probe matches the host UID and GID, and every VERIFY line is PASS with evidence.
- `preparing-development-environments`: Orchestrate is installed in the project, the chosen environment passes its VERIFY lines, and nothing production-related changes unless the user said yes.

## For maintainers

`references/` is the [AgenticWires/SkillsReferences](https://github.com/AgenticWires/SkillsReferences) submodule (clone with `--recurse-submodules`). It holds the researched guidance these definitions follow, with an index at [`references/INDEX.md`](references/INDEX.md) and an audit checklist at [`references/rules.md`](references/rules.md). It is not copied into harnesses. Behavior changes to a baseline are recorded in the commit history. Behavioral evals live in [`evals/`](evals/README.md).

## Security

If you discover any security-related issues, please [use the online form](https://github.com/AgenticWires/DevEnvironment/security).

# License

This specific package version is licensed under the terms of the [MIT License](LICENSE.md), at the time of publishing.
