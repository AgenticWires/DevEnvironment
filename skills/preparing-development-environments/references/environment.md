# Orchestrate and the environment

## Contents
- Installing Orchestrate
- Tools the environment must hold
- Choosing the environment kind
- devenv
- Sources

## Installing Orchestrate

Run these inside the project directory, which makes a project install, not a global one.

1. Skills: `npx skills add AgenticWires/Orchestrate --skill '*' --agent <harness> -y`. Name the harness in use (the skills CLI lists its names); without `--agent` it installs into every harness it knows.
2. Subagents: download `https://raw.githubusercontent.com/AgenticWires/Orchestrate/1.x/install-agents.sh` to a temporary file outside the project, read it, run `sh <file> --dry-run`, then `SOFTCHESTRATE_HOME=<project> sh <file>`. Running the script as `curl | sh` is not allowed here: the script is read first.
3. Adapt the installed subagents to the harness following Orchestrate's `AGENTS.md` (sections "Adapting into a harness" and "Assigning models"). Leave the copies in `<project>/.agents/agents` unchanged and set no model per definition.
4. The installed files belong to the project. Ask whether to commit or ignore them; do neither on your own.

If `npx` is missing, defer to after the environment exists and run the same commands inside it.

## Tools the environment must hold

Orchestrate's installers need `sh`, `tar`, `curl` or `wget`, `git`, and Node.js 22.20 or later. Add them to every environment, whatever the project language. Then add what the receipts show:

- the language runtime at the version from the receipts, and its package manager;
- services (database, cache, queue, search, mail catcher) from the project's Compose, `.env.example` keys or CI `services:`;
- the CLIs the project's scripts call (`composer.json` scripts, `package.json` scripts, `Makefile`, CI steps): test runner, linter, static analyzer, formatter, build tool;
- a debugger for the language, with its port published, and the editor extensions the user's editor needs (`.vscode/extensions.json`);
- `gh` only when the project has a GitHub remote and the user uses it.

Anything else is not "required for operation".

## Choosing the environment kind

Detect from the host (Phase 1); offer only what can work.

| Kind | Possible when | Notes |
| --- | --- | --- |
| DevContainer through the IDE | A container runtime exists, and an editor with Dev Containers support is on PATH or named by the user (VS Code, Cursor, JetBrains, Zed) | First choice: the editor builds and attaches natively. Verification still uses the reference CLI, owned by `creating-devcontainers`. |
| DevContainer through Devsy | A container runtime exists, and the user has no editor with native support, or prefers a client-neutral setup | Same `devcontainer.json`. If `devsy` is missing, suggest installing it and let the user do it; read `devsy --help` before use, its flags are not verified here. |
| devenv | No container runtime is possible or wanted, or the user asks for Nix | Needs Nix. Not isolated like a container, so the production mirror is limited to versions and services. |

Default answer to the user's question is the first row that is possible.

## devenv

Write the smallest working `devenv.nix` from the receipts: `languages.<name>.enable = true` with the version, `services.<name>.enable = true` for each service, `packages = [ ... ]` for the CLIs, and a `scripts` entry per project command that has no receipt-backed script already. Add `devenv.yaml` pinning `nixpkgs`. Verify with `devenv shell -- <runtime> --version` and one project command (the test runner with no tests selected is enough), and report both outputs. If `nix` is missing, say so and stop; do not install Nix on an immutable host without the user's decision.

## Sources

- Orchestrate installation: https://github.com/AgenticWires/Orchestrate (README, "Installation" and "Letting your agent install it").
- Skills CLI: https://skills.sh
- devenv: https://devenv.sh
- Dev Containers specification and CLI: https://containers.dev and https://github.com/devcontainers/cli
