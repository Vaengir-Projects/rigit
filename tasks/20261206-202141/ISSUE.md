# Issue

`print_completions` (src/commands/cli.rs) prints separator lines and instructions to stdout next to the script. main.rs
also prints "Generated bash completion script" to stdout, whatever shell was chosen. As a result, `rigit -G zsh >
_rigit` produces a broken file.
