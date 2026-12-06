# Issue

`status` and `fetch` read the same `path` argument with different error handling: `status` uses `expect` and adds no
context, while `fetch` uses `ok_or` + `context`. Move this into one helper, or use `value_parser!(PathBuf)`, so both
commands report a bad path the same way.
