## 2026-12-25
* **Update**: Updated concept `decisions/pre-commit-skips-upstream-files.md`.
* **Update**: Updated concept `facts/leak-check-scans-fork-files.md`.
* **Update**: Linked `decisions/fork-branch-model.md` to `facts/leak-check-scans-fork-files.md` (Fork-only tooling on cdc-agents is scanned by upstream's leak check and must pass it.).
* **Update**: Linked `decisions/fork-branch-model.md` to `decisions/pre-commit-skips-upstream-files.md` (The exclusions keep cdc-agents from reformatting upstream files, so merges from main stay clean.).
* **Creation**: Documented concept `facts/leak-check-scans-fork-files.md` (Upstream leak check scans fork files: directory symlinks and literal home paths fail it).
* **Creation**: Documented concept `decisions/pre-commit-skips-upstream-files.md` (Pre-commit fixers skip upstream-owned files).
* **Creation**: Documented concept `decisions/fork-branch-model.md` (Fork branch model: main mirrors upstream, cdc-agents carries agent tooling).

## 2026-10-06
* **Creation**: Initialized OKF v0.2 knowledge bundle.
