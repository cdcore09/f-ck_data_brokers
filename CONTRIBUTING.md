# Contributing to fuck_data_brokers

Thank you for your interest in contributing to **fuck_data_brokers**! This guide
provides step-by-step instructions to set up the project locally. Follow these
guidelines to get started.

This repository is a fork of
[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers). The
help the project needs most (a missing law, a missing registry, a broker on no
registry) is described in the
[Contributing section of the README](README.md#contributing).

Read our [Code of Conduct](CODE_OF_CONDUCT.md) to keep our community
approachable and respectable.

## Pull Requests

We welcome contributions! Please follow these guidelines when submitting a Pull
Request:

- It may be helpful to review
  [this tutorial](https://www.dataschool.io/how-to-contribute-on-github/) on how
  to contribute to open source projects. A typical task workflow is:

  - [Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the
    code repository specified in the task and
    [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
    it locally.
  - Review the repo's README.md and CONTRIBUTING.md files to understand what is
    required to run and modify this code.
  - Create a branch in your local repo to implement the task.
  - Commit your changes to the branch and push it to the remote repo.
  - Create a pull request, adding the task owner as the reviewer.

- Changes to the tool itself belong upstream. Cut your branch from `main`, which
  mirrors upstream, and open the pull request against
  `gary23w/f-ck_data_brokers`. Keep fork-only files (`AGENTS.md`, `.agents/`,
  `pixi.toml`, `.pre-commit-config.yaml`, `.devcontainer/`, `knowledge/`) out of
  it.
- Changes to this fork's development and agent tooling go to the `cdc-agents`
  branch, the default branch here.
- The tool has no runtime dependencies, so it runs from a plain download. Pull
  requests that add one will not be accepted.

- Please follow the
  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) naming
  for pull request titles.

Your contributions make this project better—thank you for your support! 🚀

## Development

### Prerequisites

#### Install Pixi

Pixi is used in this project to manage dependencies and environments and to set
up some convenient ways to run code and tools within those environments.

To get started, install [Pixi](https://pixi.sh/latest/) using either the
[instructions on their website](https://pixi.sh/latest/#installation), or the
commands below:

**macOS/Linux:**

```bash
curl -fsSL https://pixi.sh/install.sh | sh
```

**Windows:**

```powershell
powershell -ExecutionPolicy ByPass -c "irm -useb https://pixi.sh/install.ps1 | iex"
```

### Install the development environment

```bash
pixi install
```

This gives you the Python and pyflakes versions CI uses, plus pre-commit, the
GitHub CLI, and the `okf` CLI. The tool itself needs only Python 3.8 or newer.

### Run the tests and lint

```bash
pixi run test   # the whole suite, including the leak check
pixi run lint   # pyflakes, the same way CI runs it
```

The tests use made-up people and brokers. Nothing is sent and nothing is
downloaded. The leak check fails if a change adds a real email address, phone
number, path from someone's computer, or key to any tracked file.

### Configure pre-commit

PRs will fail style and formatting checks as configured by
[pre-commit](https://pre-commit.com/), but you can set up your local repository
such that precommit runs every time you commit. This way, you can fix any errors
before you send out pull requests!

#### Configure pre-commit to run on every commit

Then, once Pixi is installed, run the following command to set up pre-commit
checks on every commit

```
pixi run pre-commit-install
```

#### Manually run pre-commit on non-committed files

```
pixi run pre-commit
```

#### Manually run pre-commit on all files

```
pixi run pre-commit-all
```

The hooks skip files that come from upstream, so they never reformat upstream's
code, docs, or data.

## AI Agents

The repository is set up for AI coding agents such as Claude Code, Codex,
Copilot, Cursor, and Gemini CLI:

- [`AGENTS.md`](AGENTS.md) is the agent entry point. It points to the rules in
  [`.agents/rules/`](.agents/rules/), which agents load on demand.
- [`.agents/skills/`](.agents/skills/) holds task skills such as `commit`,
  `push`, `create-pr`, `merge-pr`, and `okf-memory`; `.claude/skills` links
  there so Claude Code finds them.
- [`knowledge/`](knowledge/) is project memory: an OKF bundle that agents read
  and write with `pixi run okf`, as the `okf-memory` skill describes.
- [`.devcontainer/`](.devcontainer/) builds a GitHub Codespaces / Dev Containers
  image with Pixi and the Claude Code, Codex, Copilot CLI, and OpenCode agent
  CLIs preinstalled.
