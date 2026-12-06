# Issue

Both commands run `git` in one repo after another (status.rs, fetch.rs). With many repos, fetch is slow because each
one waits on the network. Use `std::thread::scope` (no new dependency) or rayon, and sort the results before printing
so the output order stays the same. Do this after #20261206-201212.
