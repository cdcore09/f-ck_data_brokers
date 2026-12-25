---
type: Fact
title: "Upstream leak check scans fork files: directory symlinks and literal home paths fail it"
description: "tests/test_repository.py reads every git-tracked file, so fork tooling must avoid directory symlinks and literal /home/<user>/ paths."
tags: [tests, leak-check, symlink, devcontainer, skills, quirk]
generated: { by: "claude-code:claude-opus-5-5", at: "2026-12-25T19:58:52Z" }
status: stable
governance: constraint
code_refs: [tests/test_repository.py, ".claude/skills/**", ".agents/skills/**", .devcontainer/Dockerfile]
---

## Fact

Upstream's leak check
(`test_nothing_personal_or_secret_is_in_the_repository` in
`tests/test_repository.py`) runs `git ls-files` and calls `read_text()` on every
tracked file, including fork-only files. It only sees staged or committed files,
so `git add` new files before running `pixi run test`.

Two template files failed it when the template was applied (2026-12-25):

1. **`.claude/skills` as a symlink to the `../.agents/skills` directory.** The
   test raised `IsADirectoryError` on it. Workaround: one file symlink per
   skill, `.claude/skills/<name>/SKILL.md -> ../../../.agents/skills/<name>/SKILL.md`.
   Skills keep a single source. **Adding a skill under `.agents/skills/` needs a
   matching file symlink under `.claude/skills/`.**
2. **A literal home-directory path (`/home/` + the user name + `/`) in `.devcontainer/Dockerfile`.** It matches
   the home-path pattern `/(?:home|Users)/(?!runner/)[a-z][a-z0-9_.-]+/`.
   Workaround: `ARG REMOTE_USER=vscode`, then `/home/${REMOTE_USER}/` in `ENV`
   and `${HOME}` in `RUN`. A Docker build confirmed that PATH and HOME come out
   unchanged.

The test also rejects real email addresses (only example.com-style and
users.noreply.github.com addresses pass), phone numbers, private network
addresses, and key or token shapes. Template files that carry any of these will
fail CI.

Upstream's test was deliberately left unmodified.
