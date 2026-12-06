# Issue

Nothing has changed since February 2025.

- `cargo update`, and check new major versions of clap, clap_complete, colored and anyhow.
- .github/dependabot.yml ignores minor and patch updates for all cargo dependencies. Its own comment says to remove
  that rule for crates that ship binaries, which rigit does.
- compile.yml pins actions/checkout@v4.1.1 while the other workflows use @v4.
- Re-check the minimum Rust version (Cargo.toml `rust-version`, check.yml msrv matrix). Consider edition 2024 (needs
  1.85).
