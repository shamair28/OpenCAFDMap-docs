+++
title = "Build definitions and Apply names"
weight = 2
+++

## E-Sys doesn't need a build
When E-Sys opens a CAFD that has no definition yet, its definition is built in the background, in well under a second
with v4 and within seconds with v3.
See [How it works](@/e-sys/how-it-works.md).

## Build definitions
**You don't need this.** E-Sys builds each CAFD's definition the first time you open it, and the
[BimmerCode Backup Editor](@/backup-editor/setup.md#definitions-for-your-backups) builds definitions for just the
CAFDs in your backups, usually in under a minute.

A full build decrypts and indexes all of your psdzdata's CAFDs for the main series into the definition DB in your
workspace. In v4 that takes about 6 minutes for the G020 series on a fast PC, in v3 half an hour or more. Only the
command-line search tools need it. OpenLauncher asks before it starts, and says where option titles will come from.

If **ISTA DiagDocDb** in [Settings](@/getting-started/settings.md) points to a file that can't be read (most often
ISTA's own, encrypted DiagDocDb), the build says so and uses the option titles that ship with Open CAFD Map.

By default it exports the newest 3 versions of each CAFD plus the versions in your E-Sys SVT, CAF and NCD folders and
your BimmerCode backups. **Export every CAFD version** in [Settings](@/getting-started/settings.md) exports them all.

In v3, a full build doesn't work with E-Sys 3.35.3; see [E-Sys 3.35](@/e-sys/versions.md#e-sys-3-35).

## Apply names
After you edit names (`my_names.tsv`, `names\*.tsv`) press **Apply names**. It takes a few seconds, refreshes the
definitions E-Sys built on demand and, if you have one, the full build. It doesn't need a full build. Then reopen the
CAFD in E-Sys.

After a [definitions update](@/names/updates.md) or a [launcher update](@/updating/launcher.md) you don't need to
press it: OpenLauncher applies the installed names to your definitions by itself.

## Check contributions
Checks the names and definition XMLs before you contribute them; see
[Before you open a pull request](@/contributing/pull-requests.md).
