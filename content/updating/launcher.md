+++
title = "Launcher updates (v3)"
weight = 1
+++

*This page is about v3. v4 updates itself without the setup: see [Get v4](@/v4/install.md#updating).*

**Update launcher** (under **Updates**) downloads the latest release's `OpenLauncher-Setup.bat` and runs it for the
folder OpenLauncher is installed in, even if that isn't the default folder.

1. Close E-Sys first: it runs Open CAFD Map's files from the install folder.
2. OpenLauncher closes, setup replaces the program files and OpenLauncher starts again. `workspace\` and
   `config.json` are kept.
3. Any edits you made in `names\`, `definitions\` or `data\` are backed up to `workspace\backups\` first.

If the release's definitions are older than the ones you had, OpenLauncher offers the newer definitions again right
after.

On the first start after an update, OpenLauncher applies the installed names to the definitions you already have,
including the ones E-Sys built on demand, so new names and fixes reach them without pressing **Apply names**.
It takes a moment; **Start E-Sys** is available again when it's done.

Running setup again does the same. A source checkout without a `VERSION` file (not a release install) can't update
itself: install a release, or use a [git clone](@/updating/git-clones.md).
