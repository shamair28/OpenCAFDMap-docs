+++
title = "Get v4"
weight = 1
+++

You need **Windows 10 or 11** with **E-Sys** and its **psdzdata**. Nothing else.

## From v3
In OpenLauncher 3.1.0 or newer: **Updates → Try OpenLauncher v4**. It downloads the newest v4 into its own folder
(`OpenLauncher4`, next to your v3), checks it, copies your settings and `my_names.tsv`, and puts a shortcut on your
desktop. Your v3 stays as it is. Once v4 is there, the same button starts it.

## By hand
1. Download **`OpenCAFDMap.zip`** from the newest
   [v4 pre-release](https://github.com/shamair28/OpenCAFDMap/releases?q=v4+prerelease%3Atrue&expanded=true).
2. Extract it into a **new folder**, not over your v3 install.
3. Start **`OpenLauncher.exe`**. It isn't signed, so Windows may warn about it: choose *More info* → *Run anyway* if
   you trust it.
4. Check the **E-Sys folder** and the **main series** in [Settings](@/getting-started/settings.md), then press
   **Start E-Sys**. The rest is the same as in [First start](@/getting-started/first-start.md).

**Using your v3 settings:** copy `config.json` from your v3 folder before you start v4. v4 makes its own `workspace\`.
If you have your own names, copy `workspace\my_names.tsv` too. The button above does both for you.

## Updating
OpenLauncher checks for a new version when it opens. Close E-Sys and press **Update launcher**:

1. The new version is downloaded, checked against its published checksum and started once to see that it runs on your
   PC. Up to here nothing has changed.
2. The program files are swapped and OpenLauncher restarts. If the new version doesn't start, the one you had is put
   back, also if the PC loses power halfway.

`workspace\`, `config.json` and anything else you keep in the folder stay. Definitions you edited are backed up to
`workspace\backups\`.

A beta follows newer betas and then the stable v4. **Open Updater...** lists every release, to go back to an older v4.
Names update separately, as in v3: see [Definition updates](@/names/updates.md).

## Going back to v3
Keep using your v3 folder: v4 doesn't change it. v2 and v3 don't offer v4 as an update either.

## Uninstall
Delete the folder.
