+++
title = "Definition updates"
weight = 3
+++

New names and definition files are merged into the repository all the time; you don't need to reinstall to get them.
v2, v3 and v4 all get the same ones.
OpenLauncher's definitions button under **Updates**:

- **Check for updates.** Also runs quietly when OpenLauncher opens. The label shows your installed definitions
  version and the latest available one.
- **Update now.**
  1. Downloads the latest `names\`, `definitions\` and `data\` from GitHub and verifies every file against the
     published checksums.
  2. Backs up any of your own edits to those folders (to `workspace\backups\`) and swaps the new files in.
  3. Applies the new names to the definitions you already have, including the ones E-Sys built on demand, so E-Sys
     and the Backup Editor use them straight away.
- **Definitions up to date.** Nothing to do; clicking checks again.

Your workspace (DB, settings, `my_names.tsv`) is never touched. The definitions version (for example `2026.12.23.2`)
is bumped automatically on GitHub after every merged contribution.

Updates only ever come from the Open CAFD Map repository on GitHub, over HTTPS. The source is fixed in the code and
can't be changed in the settings.

Command line: `OpenLauncher.exe updater` checks and `OpenLauncher.exe updater --update` updates in v4. In v3 it's
`python ocm\updater.py`, with the same `--update`.
