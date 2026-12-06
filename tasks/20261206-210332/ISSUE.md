# Issue

`run_fetch` (src/commands/fetch.rs) calls `.unwrap()` on the result of `execute_fetch` and returns nothing, so main.rs
can't handle fetch errors the way it handles errors from `status`. `execute_fetch` returns an error, when `git` can't
be started for a repo, e.g. git is not on PATH, or a repo directory was removed or renamed after rigit found it. rigit
then panics:

- It prints a panic message and the `RUST_BACKTRACE` hin instead of a normal error message.
- It exits with code 101, while `status` exits with 1 for the same kind of error.
- The run stops at that repo. Repos fetched before it are not listed, and repos after it are not fetched.
