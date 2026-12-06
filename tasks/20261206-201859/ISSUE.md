# Issue

tests/fetch_tests.rs is empty and tests/status_tests.rs has one empty test. The crate is binary-only with `pub(crate)`
items, so tests/ can't reach any code, and the Codecov badge measures nothing.
