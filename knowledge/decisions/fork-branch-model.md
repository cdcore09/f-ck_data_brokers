---
type: Decision
title: "Fork branch model: main mirrors upstream, cdc-agents carries agent tooling"
description: main tracks gary23w/f-ck_data_brokers untouched; cdc-agents is the default branch and adds the project-template agent tooling on top.
tags: [fork, upstream, branches, git, project-template]
generated: { by: "claude-code:claude-opus-5-5", at: "2026-12-25T19:57:43Z" }
status: stable
governance: constraint
code_refs: [AGENTS.md, .agents/rules/repository-map.md, .agents/rules/contribution-discipline.md, pixi.toml, .github/workflows/zizmor.yml, .github/workflows/copilot-setup-steps.yml]
---

## Decision

This repository is cdcore09's fork of `gary23w/f-ck_data_brokers` (remotes:
`origin` = fork, `upstream` = gary23w). On 2026-12-25 the owner applied the
`cdcore09/project-template` template and directed this branch layout:

- **`main`** is a clean line to upstream. It carries no fork-only files. Update
  it with `git fetch upstream && git merge --ff-only upstream/main`.
- **`cdc-agents`** is `main` plus the template's agent tooling (AGENTS.md,
  CLAUDE.md, `.agents/`, `.claude/skills/`, `pixi.toml`/`pixi.lock`,
  `.pre-commit-config.yaml`, `.secrets.baseline`, `.devcontainer/`,
  `knowledge/`, CODE_OF_CONDUCT.md, CONTRIBUTING.md, issue/PR templates,
  `zizmor.yml`, `copilot-setup-steps.yml`). It is the fork's GitHub default
  branch. Bring upstream in by merging `main` into it.

The template was first committed as `622bce3` on `cdc-agents`.

## Rules that follow

- Work meant for an upstream PR branches from `main` and must contain no
  fork-only files. PRs within the fork target `cdc-agents`.
- The fork's template workflows trigger on `cdc-agents`, not `main`.
- The project's MIT LICENSE and upstream README.md were kept. The template's
  UW BSD license does not apply to someone else's code. The template's README
  content went into CONTRIBUTING.md instead.
- The tool's zero-runtime-dependency promise stands. `pixi.toml` holds only dev
  tooling (python 3.13, pyflakes 3.4.0 matching CI, pre-commit, gh, okf) and
  `test`/`lint` tasks that mirror `.github/workflows/tests.yml`.

## Rejected alternatives

- **Template directly on `main`:** rejected because the fork's main would stop
  matching upstream, and every upstream PR would need a branch cut from
  `upstream/main`.

## Watch out

GitHub runs scheduled workflows (`update-brokers`, `check-addresses`,
`remind-refresh`, `backup-codeberg`) on the default branch, and keeps them
disabled in forks until someone enables them. If they are enabled,
`update-brokers` commits list updates to `cdc-agents`, not `main`.

# Related Concepts
- [Pre-commit fixers skip upstream-owned files](pre-commit-skips-upstream-files.md): The exclusions keep cdc-agents from reformatting upstream files, so merges from main stay clean.
- [Upstream leak check scans fork files: directory symlinks and literal home paths fail it](../facts/leak-check-scans-fork-files.md): Fork-only tooling on cdc-agents is scanned by upstream's leak check and must pass it.
