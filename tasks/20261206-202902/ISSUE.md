# Issue

`Status.status` is `Result<Vec<String>, String>` (src/commands/status.rs), where `Ok` means the repo has problems and
`Err` means it is clean. In verbose mode the full git output is stored up to three times (status.rs), but only `r[0]`
is printed. The commented-out `dbg!` lines (status.rs, fetch.rs) are left over.
