# Finding or creating the project

## Contents
- Is there a project
- No project: ask
- Scaffold the minimum
- Git

## Is there a project

A project exists when the working directory, or the path the user named, holds a manifest or lockfile (`composer.json`, `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Gemfile`, `*.csproj`, `pom.xml`, `deno.json`) or source files of one language. Record the language and the receipt. A directory holding only dotfiles, a README or a LICENSE is not a project.

If the directory is inside another repository, report it and ask which root to use.

## No project: ask

Ask one question with three options, recommended first:

1. **New project.** Then ask the language or framework (and the framework's major version if it matters), and the target directory if it is not the current one.
2. **Clone one.** Then ask for the URL. Clone into a new, empty directory with the repository name, never into the current directory unless it is empty. Check the clone for a project (above). Do not ask for credentials; if the clone needs them, tell the user to authenticate and stop.
3. **Stop.**

## Scaffold the minimum

For a new project, create only the manifest and one entry file, so the environment skill has receipts. Use the ecosystem's own initializer, never a hand-written lockfile:

| Language | Initializer |
| --- | --- |
| Rust | `cargo init` |
| Node | `npm init -y` (or the package manager the user names) |
| Python | `uv init` |
| PHP | `composer init --no-interaction`; a framework: its `create-project` command |
| Go | `go mod init <module>` |

The initializer is often missing on the host. Run it once from the official container image of the language, with the project directory mounted and the host user (`--user "$(id -u):$(id -g)"`), so the files belong to the user. If no runtime exists either, stop and ask.

Frameworks (Laravel, Next, Rails, Django) use their own create command through the same one-off container. Ask which starter; do not guess.

## Git

- Existing repository: leave it alone.
- Cloned: the clone is the repository.
- New project: ask whether to initialize git. If yes: `git init -b main` in the project directory only, add a `.gitignore` for the language (the generator the initializer provides, else a minimal one), and make no commit unless the user asks.
