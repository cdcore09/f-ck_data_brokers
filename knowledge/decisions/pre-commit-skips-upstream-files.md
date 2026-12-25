---
type: Decision
title: Pre-commit fixers skip upstream-owned files
description: "The whitespace fixers, prettier, and codespell exclude every upstream file so cdc-agents never reformats upstream code, docs, or data."
tags: [pre-commit, prettier, codespell, upstream, formatting]
generated: { by: "claude-code:claude-opus-5-5", at: "2026-12-25T19:58:52Z" }
status: stable
governance: constraint
code_refs: [.pre-commit-config.yaml]
---

## Decision

The template's hooks (prettier `--prose-wrap=always`, codespell,
end-of-file/trailing-whitespace/mixed-line-ending fixers, the miscapitalized-GitHub
capitalization check) would rewrite most of upstream's Markdown, including the
59 KB README. The owner chose to exclude upstream files rather than reformat
them. Reformatting would cause conflicts on every merge from upstream.

The exclusion is the YAML anchor `&upstream`, defined on `end-of-file-fixer` in
`.pre-commit-config.yaml` and reused with `*upstream`. Prettier and
disallow-caps have their own exclude lists; prettier's also covers
`knowledge/`. It covers `src/`, `tests/`, `docs/`, `assets/`, `README.md`,
`SECURITY.md`, `policy.md`, `fuck_data_brokers.py`, `pyproject.toml`, `LICENSE`,
`.gitignore`, `.gitattributes`, and upstream's own workflows, issue template,
Dependabot config, and build requirements.

`check-yaml`, `check-github-workflows`, `check-dependabot`, and `detect-secrets`
still run on everything.

## Maintenance

When upstream adds a new top-level file or workflow, add it to the `&upstream`
pattern, or `pre-commit-all` will start reformatting it.

Pre-commit does not run the Python checks. Code changes also need
`pixi run test` and `pixi run lint`.
