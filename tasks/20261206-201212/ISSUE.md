# Issue

`execute_fetch` (src/commands/fetch.rs) treats any stderr output as "something was fetched". git also writes errors to
stderr and the exit status is never checked, so auth errors, network errors and repos without a remote are listed as
fetched.
