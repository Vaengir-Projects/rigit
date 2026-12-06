# Issue

`get_status` (src/commands/status.rs) searches git's human-readable output for 'up to date', 'modified' and
'untracked'.

- A branch without an upstream never prints 'up to date', so it is always 'not synchronized'.
- With a non-English LANG, every check fails.
- Staged new, deleted or renamed files don't contain 'modified', so they are missed.
- File or branch names containing these words cause false positives.
- The exit status is not checked.
