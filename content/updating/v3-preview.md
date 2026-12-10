+++
title = "Previews, v2 and launch options"
weight = 3
+++

OpenLauncher v3 is the current release: a dark design, **Launch options**, the [FA Helper](@/tools/fa-helper/index.md)
and [DTC](@/tools/dtc/index.md). Each install follows its own line: v3 installs update to newer v3 releases, and v2
installs keep getting v2 releases until you switch.

## Coming from v2
In OpenLauncher 2.3.4 or newer: **Updates → Try OpenLauncher v3**, or run the setup from the
[latest release](https://github.com/shamair28/OpenCAFDMap/releases/latest); it asks whether to upgrade to v3 or stay
on v2. Your workspace and settings are kept, and edited name files are backed up first.

## Try the preview
Upcoming v3 versions are published early as GitHub [pre-releases](https://github.com/shamair28/OpenCAFDMap/releases?q=prerelease%3Atrue&expanded=true).
In v3: **Updates → Try the preview**.

- **Release install:** installs the newest preview into the same folder. While you're on it, **Update launcher**
  offers newer previews and stable releases.
- **Git clone:** switches the clone to the `v3-testing` branch. Uncommitted changes go to a git stash and local
  commits to a backup branch first.

**Updates → Back to stable** installs the newest stable release (or switches a git clone back to `main`). Your
workspace is kept either way.

## Launch options
Under **Start E-Sys**, **Launch options** chooses what E-Sys gets when OpenLauncher starts it. Changes apply from the
next E-Sys start.

| Option | What it does |
|---|---|
| **Name Injection** | Names and value labels in the CAF / FDL trees and the vehicle profile |
| **Build labels on demand** | New CAFD versions are labelled in the background (needs Name Injection) |
| **Additional Utilities** | Compare NCD, Cheat Sheet, FA Helper and DTC in E-Sys's navigation bar |
| **FA / SVT auto-backup** | Copies every FA / SVT read from the car to `FA\FABak` and `SVT\SVTBak` |
| **Clean boot** | Troubleshooting: starts your `E-Sys.bat` exactly as it is, with none of OpenLauncher's features |

**Turn all features on** resets them.

## Without OpenLauncher
Download `OpenLauncher-Setup.bat` from the latest stable release and run it with the environment variable
`OCM_SETUP_TAG` set to the release's tag (for example `v3.0.1`, or a preview's tag). See
[Install](@/getting-started/install.md).

## Going back to v2
Run setup with `OCM_SETUP_TAG` set to a v2 tag (for example `v2.3.11`). If v2 then saves its settings, v3's launch
options are reset to their defaults (everything on).
