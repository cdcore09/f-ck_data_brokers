# Pre-commit & Quality Standards

**Load when:** you are about to commit, open a PR, or claim that checks pass.

## Pre-commit Checks (MANDATORY BEFORE PRs)

**Always run pre-commit checks before creating a pull request.** The PR template
requires this, and PRs will fail if checks don't pass.

```bash
# Install pre-commit hooks (run once per clone)
pixi run pre-commit-install
# ✓ Installs .git/hooks/pre-commit
# ✓ Hooks will automatically run on every commit

# Run pre-commit on staged files only
pixi run pre-commit
# ✓ Fast, only checks staged changes
# ✓ Will auto-fix many issues (trailing whitespace, end-of-file, formatting)
# ⚠️ If fixes are made, files are modified; you must re-stage them

# Run pre-commit on ALL files (required before PR submission)
pixi run pre-commit-all
# ✓ Takes 1-3 minutes on first run (installs hook environments)
# ✓ Subsequent runs are fast (environments are cached)
# ✓ Auto-fixes issues where possible
```

To check a specific file, pass it through the task:
`pixi run pre-commit --files <path>`.

**Pre-commit Hooks Configured:**

- check-added-large-files, check-case-conflict, check-merge-conflict
- check-yaml, check-symlinks
- fix-end-of-files, trim-trailing-whitespace, mixed-line-ending
- prettier (formats YAML, Markdown, HTML, CSS, JavaScript, JSON)
- codespell (spell checking)
- Disallow improper capitalization (e.g., incorrect → correct)
- Validate Dependabot config and GitHub workflows
- detect-secrets (blocks new secrets against `.secrets.baseline`)

**Files Excluded from Pre-commit:** `pixi.lock`, `.secrets.baseline`

**Upstream files are excluded from the fixers.** Everything that comes from
upstream (`src/`, `tests/`, `docs/`, `assets/`, `README.md`, `SECURITY.md`,
`policy.md`, `fuck_data_brokers.py`, `pyproject.toml`, and upstream's workflows,
issue template, and Dependabot config) is skipped by the whitespace fixers,
prettier, and codespell, so this branch never reformats upstream's files.
`check-yaml`, the workflow schema checks, and detect-secrets still cover them.
When upstream adds a top-level file, add it to the `&upstream` pattern in
`.pre-commit-config.yaml`.

## Tests and Lint

Pre-commit does not run the Python checks. For any change to code, tests, or
data, also run:

```bash
pixi run test   # python -m unittest: the whole suite, including the leak check
pixi run lint   # pyflakes, as CI runs it
```

The leak check (`tests/test_repository.py`) scans every file `git ls-files`
lists, so stage new files before running it. It fails on real email addresses
(only `example.com`-style and `users.noreply.github.com` addresses pass), phone
numbers, paths from someone's computer, private network addresses, and keys.

## Making Changes: Validated Workflow

1. **Setup (first time):**

   ```bash
   pixi install
   pixi run pre-commit-install
   ```

2. **Make your changes** to files — surgically, per
   [working-agreement.md](working-agreement.md).

3. **Test changes:**

   ```bash
   # Stage your changes
   git add <files>

   # Run pre-commit checks
   pixi run pre-commit

   # If checks fail and auto-fix issues, re-add the fixed files
   git add <files>
   ```

4. **Before creating a PR:**

   ```bash
   # Run all checks on all files
   pixi run pre-commit-all
   pixi run test
   pixi run lint

   # Verify all checks pass (should show all "Passed" or "Skipped")
   ```

5. **Create PR:** work through the checklist in
   [contribution-discipline.md](contribution-discipline.md) before submitting.
   - PR template requires confirming `pre-commit run --all-files` was run
   - Follow Conventional Commits for PR titles
   - Link related issues using "Resolves #<issue-number>"

## Documentation Standards

- Follow Conventional Commits for commit messages and PR titles
- Use Markdown with proper formatting (enforced by prettier)
- Spell check enabled (codespell)
- No trailing whitespace
- Files must end with newline
- Consistent line endings
