# Decisions
* [Fork branch model: main mirrors upstream, cdc-agents carries agent tooling](fork-branch-model.md) - main tracks gary23w/f-ck_data_brokers untouched; cdc-agents is the default branch and adds the project-template agent tooling on top.
* [Pre-commit fixers skip upstream-owned files](pre-commit-skips-upstream-files.md) - The whitespace fixers, prettier, and codespell exclude every upstream file so cdc-agents never reformats upstream code, docs, or data.
