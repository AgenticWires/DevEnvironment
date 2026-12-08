---
name: preparing-development-environments
description: "Prepares a project's development environment end to end: inspects the host, finds or creates the project, installs AgenticWires/Orchestrate into it, builds a DevContainer (or a Nix environment) with every tool needed, and optionally adapts it to mirror production. Use when asked to prepare, bootstrap, set up or get started with a development environment, or to start a new project ready for agents. Not for fixing one existing devcontainer, deployments or CI."
license: MIT
compatibility: Needs shell and write access to the project directory, network access, and a container runtime for the DevContainer path. Node.js 22.20 or later is needed for the Orchestrate skills installer, on the host or inside the environment.
---

# Preparing development environments

Take a directory, or nothing, to a project with Orchestrate installed and a verified environment that holds every tool the work needs. Production replication is the last step and optional.

Read `references/project.md` for Phase 2 and `references/environment.md` for Phases 3 to 5.

Terms: **receipt** = `path:line` or command output proving a fact. **environment** = the DevContainer, or the Nix environment when the user picks it. **host** = the machine the agent shell runs on.

## Hard rules

- Ask before any choice the evidence does not settle. One question at a time, recommended option first, through a question tool, else inline.
- No fact without a receipt. Never read `.env`; `.env.example` only.
- Never run `git init`, `git add` or a scaffold in the home directory or any directory the user did not name.
- Never overwrite an existing file or a non-empty directory. Ask first.
- Read an installer script before running it. Install nothing on the host that the environment can hold.
- Delegate to the named skill instead of redoing its work: DevContainer creation to `creating-devcontainers`, production replication to `replicating-production-locally`. If one is missing, say so and stop that phase.
- No success claim before Phase 4 verification passes.

## Procedure

Track: 1 Inspect, 2 Project, 3 Orchestrate, 4 Environment, 5 Production, 6 Report.

### 1. Inspect the host

Record, with commands: OS and whether it is immutable (`/etc/os-release`, `rpm-ostree` or `transactional-update` present), container runtimes (`command -v podman docker`) and rootless state, `devcontainer`, `devpod`, `devsy`, `nix`, `devenv`, `node`, `npx`, `git`, `gh`, and editors on PATH (`code`, `cursor`, `zed`, `idea`).

How each tool was installed matters: a path under `/usr` is the base system, `~/.nix-profile` is Nix, `~/.local/share/fnm` or `~/.nvm` is a version manager, a Flatpak sandbox path means the shell is sandboxed. A command missing in a sandbox may exist on the real host: look for a host bridge (such as `flatpak-spawn --host`) before declaring it absent. On an immutable host, never layer packages; use the environment instead.

### 2. Find or create the project

Follow `references/project.md`. Outcome: a project directory with a language receipt, or a new project the user chose, with git decided.

### 3. Install Orchestrate

Install `AgenticWires/Orchestrate` into the project, skills and subagents, per `references/environment.md`. If the host has no usable Node.js, do this after Phase 4, from inside the environment.

### 4. Build the environment

1. Choose the kind with the user. Default order: DevContainer driven by the user's IDE, then a DevContainer driven by Devsy, then Nix through devenv. Detect which are possible from Phase 1, show only those, recommended first. The user may name another.
2. DevContainer: load `creating-devcontainers` with the project and the tool list in `references/environment.md`. Its verification is this phase's verification.
3. Devsy: same DevContainer files, run through `devsy`. Suggest installing it only when the user chose it and it is missing.
4. devenv: write `devenv.nix` and `devenv.yaml` per `references/environment.md` and verify with `devenv shell -- <check>`.

The environment must hold: the project's runtime, package manager and services; git; the Node.js version Orchestrate needs; and the command-line tools the project's test, lint and build scripts call. Add a tool only with a receipt or because Orchestrate needs it.

### 5. Production replication

Ask once: should the environment mirror production? Recommended answer given by the receipts (a production Dockerfile, Compose, IaC or deploy job in the project means yes is worthwhile; nothing means ask what production is).

- **No:** stop here. Change nothing.
- **Yes:** load `replicating-production-locally`, and pass the four constraints it must keep, in this order of priority: development speed, convenience, debugging, testability. In practice: keep bind mounts and hot reload, keep debugger ports and dev-only tools, keep a disposable test database, and mirror only versions, operating system, services, ports and configuration. If production is not recorded anywhere, ask the user to describe it and record the answer as receipts. Re-run the Phase 4 verification afterwards.

List every difference from production that cannot be equal, with the reason.

### 6. Report

```
STATUS: OK | PARTIAL | FAILED | NEEDS_INPUT
PROJECT: <path> — language: <receipt> — git: <existing | initialized | none> — origin: <existing | new | cloned from <url>>
HOST: <os> — runtime: <name, rootless?> — notes: <immutable, sandboxed, ...>
ORCHESTRATE: <skills installed, agents installed, where>
ENVIRONMENT: <devcontainer | devsy | devenv> — files: <paths>
VERIFY: <check — PASS|FAIL — evidence>
PRODUCTION: <declined | mirrored via <file> — differences: <list>>
NEEDS FROM USER: <question + options, or "none">
```

`OK` means every VERIFY line is PASS.

## Gotchas

- `creating-devcontainers` stops on a pristine project. A new project needs a manifest first (Phase 2), so it has receipts.
- The Orchestrate agents installer overwrites installed files. Install into the project with its home variable, never into the user's global agent directory unless asked.
- Container and host user IDs must match on bind mounts; the delegated skill owns that proof.
- Production mirroring that removes bind mounts, debuggers or test tooling has failed the brief, even if it matches production perfectly.

## When to stop

Stop and ask when: there is no project and no answer on what to create; a clone target is not empty; no container runtime and no Nix exists; the same build error repeats; a required fact has no receipt.
