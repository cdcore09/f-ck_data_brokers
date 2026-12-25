# Facts
* [Upstream leak check scans fork files: directory symlinks and literal home paths fail it](leak-check-scans-fork-files.md) - tests/test_repository.py reads every git-tracked file, so fork tooling must avoid directory symlinks and literal /home/<user>/ paths.
