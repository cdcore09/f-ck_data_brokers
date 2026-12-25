# Repository Map

**Load when:** you need to know what this repository is, where a file lives, or
what CI runs against it.

## Repository Overview

**fuck_data_brokers** makes data brokers delete people: it writes legal deletion
letters, helps with opt-out forms, reads broker replies, and chases the ones
that don't answer. It runs as a command-line tool, an interactive menu, and an
MCP server for AI assistants. The public site is https://databrokers.dev/.

This checkout is a fork of
[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers):

| Remote     | Repository                   | Use                                     |
| ---------- | ---------------------------- | --------------------------------------- |
| `origin`   | `cdcore09/f-ck_data_brokers` | The fork; push branches here            |
| `upstream` | `gary23w/f-ck_data_brokers`  | The original project; pull updates from |

Branches:

- **`main`** tracks `upstream/main` and carries no fork-only files. Update it
  with `git fetch upstream && git merge --ff-only upstream/main` on `main`.
  Branch from it for anything meant to go upstream.
- **`cdc-agents`** is the default branch: `main` plus the agent tooling (from
  the `cdcore09/project-template` template). Keep it current by merging `main`
  into it. Pull requests from it must never go to upstream.

**Repository Stats:**

- **Type:** Python application (CLI, interactive menu, MCP server)
- **Language:** Python 3.8+, standard library only; no runtime dependencies
- **Packaging:** `pyproject.toml` with hatchling (PyPI name `fuck-data-brokers`)
- **Dev environment:** Pixi (`pixi.toml`), development tooling only
- **Platform:** the tool runs on Linux, macOS, and Windows; the Pixi workspace
  targets osx-arm64, linux-64, and linux-aarch64
- **License:** MIT (the broker list is a public record, not covered)

## Project Structure & Key Files

```
.
├── fuck_data_brokers.py          # Launcher: `python fuck_data_brokers.py` runs the tool from a download
├── src/fuck_data_brokers/        # The package
│   ├── cli.py, commands.py       # Command-line entry point and subcommands
│   ├── menu.py, prompts.py       # Interactive menu
│   ├── mcp_server.py             # MCP server for AI assistants
│   ├── laws.py                   # PLACES, LAW_TEXT, REGULATOR: one entry per jurisdiction
│   ├── registry.py               # Loads and updates the broker lists
│   ├── outbound.py, inbound.py   # Sending letters over SMTP, reading replies over IMAP
│   ├── gmail.py, mailapi.py, ... # Other mail routes (Gmail sign-in, Microsoft Graph, SimpleLogin)
│   └── data/                     # brokers.json, more_brokers.json, platforms.json, telecom.json, ...
├── tests/                        # unittest suite, including the leak check (test_repository.py)
├── docs/                         # Coverage reviews and the offline regional guide builder
├── policy.md                     # Usage policy every user accepts
├── pyproject.toml                # Packaging metadata (no dependencies, by design)
├── .github/
│   ├── workflows/                # Upstream: tests, update-brokers, check-addresses, publish, ...
│   │                             # Fork: zizmor.yml, copilot-setup-steps.yml
│   ├── ISSUE_TEMPLATE/           # report-a-broker.yml (upstream) + bug/feature/docs/performance (fork)
│   ├── dependabot.yml            # Upstream: GitHub Actions and .github/build-requirements.txt
│   ├── pull_request_template.md  # Fork
│   └── release.yml               # Fork
│
│   # Fork-only agent tooling (lives on cdc-agents, never on main):
├── AGENTS.md                     # Entry point for AI assistants
├── CLAUDE.md                     # Points Claude Code at AGENTS.md (@AGENTS.md)
├── .agents/rules/                # On-demand rules referenced by AGENTS.md
├── .agents/skills/               # User-invocable skills (/commit, /create-pr, ...)
├── .claude/skills -> ../.agents/skills
├── .devcontainer/                # Codespaces / Dev Containers image: pixi + coding agent CLIs
├── knowledge/                    # OKF project memory, managed by the okf CLI (okf-memory skill)
├── pixi.toml, pixi.lock          # Dev environment: python, pyflakes, pre-commit, gh, okf
├── .pre-commit-config.yaml       # Hooks; upstream files are excluded from the fixers
├── .secrets.baseline             # detect-secrets baseline
├── CODE_OF_CONDUCT.md
└── CONTRIBUTING.md
```

## Continuous Integration & Validation

**Upstream workflows** (unchanged from upstream):

- `tests.yml`: on every push and pull request, runs `python -m unittest` on
  Linux, Windows, and macOS (Python 3.8 and 3.13), pyflakes, and a build of the
  sdist and wheel. The suite includes the **leak check**
  (`tests/test_repository.py`), which fails on any committed path from someone's
  computer, real email address, phone number, private network address, or key.
  It scans every tracked file, the fork's files included.
- `update-brokers.yml`, `check-addresses.yml`, `remind-refresh.yml`,
  `backup-codeberg.yml`, `publish.yml`: scheduled or release jobs. GitHub runs
  scheduled workflows on the default branch, and keeps them disabled in forks
  until someone enables them in the Actions tab.

**Fork workflows:**

- `zizmor.yml` runs [zizmor](https://github.com/zizmorcore/zizmor) on changes
  under `.github/workflows/` (report-only).
- `copilot-setup-steps.yml` prepares the GitHub Copilot coding agent's
  environment. Keep its pinned `pixi-version` in sync with
  `.devcontainer/Dockerfile`.

Run the same checks locally with `pixi run test`, `pixi run lint`, and
`pixi run pre-commit-all`.

**Dependabot:** upstream's config updates GitHub Actions and the pip
requirements in `.github/build-requirements.txt` weekly.
