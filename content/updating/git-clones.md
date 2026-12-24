+++
title = "Git clones"
weight = 2
+++

A git clone follows `origin/main` instead of releases (or `origin/v3-testing` while it runs the
[preview](@/updating/v3-preview.md#try-the-preview)). Git must be on `PATH`.

- **Update launcher** runs `git pull --ff-only`, then restarts OpenLauncher.
- **Force update** also works when a plain pull can't run (local edits or commits). It first saves everything, then
  moves the branch to its origin:
  - uncommitted changes go to a git stash (`git stash list`);
  - local commits get a branch named `openlauncher-backup-<time>`.

`workspace\` and `config.json` are git-ignored, so git never touches them. Definition updates in a clone also use
`git pull --ff-only`.

A clone has no `VERSION` file, so new launcher code alone doesn't make OpenLauncher re-apply names to your
definitions; new definitions do. After pulling code that changes how names are applied, press **Apply names**.

## v4
v4 lives on the [`rust-test`](https://github.com/shamair28/OpenCAFDMap/tree/rust-test) branch, and a clone follows the
branch it's on. **Update launcher** and **Force update** work the same way. If the program itself changed, OpenLauncher
asks you to run `build.ps1`, which needs [Rust](https://rustup.rs/).
