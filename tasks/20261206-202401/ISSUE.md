# Issue

`Repos::get_repos` (src/util/repos.rs) only accepts `.git` as a folder. Linked worktrees and submodules have a `.git`
*file*, so they are skipped. `read_dir` order depends on the filesystem, so the output order differs between machines.
