+++
title = "v3 previews and coming from v2"
weight = 3
+++

OpenLauncher v3 is the stable release. Each install follows its own line: v3 installs update to newer v3 releases, and
v2 installs keep getting v2 releases until you switch. [OpenLauncher v4](@/v4/_index.md) isn't an update of v3: it goes
into a folder of its own, with **Updates → Try OpenLauncher v4**.

## Coming from v2
In OpenLauncher 2.3.4 or newer: **Updates → Try OpenLauncher v3**, or run the setup from the
[latest release](https://github.com/shamair28/OpenCAFDMap/releases/latest); it asks whether to upgrade to v3 or stay
on v2. Your workspace and settings are kept, and edited name files are backed up first.

## v3.1.0
The current v3 ([release notes](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.1.0)). What's new since 3.0.1:

- **E-Sys 26.x works**, with no setting to turn on. The first start downloads the script engine newer Java versions no
  longer include (about 2.4 MB, checked against its SHA-256).
- **New names reach CAFDs you've already opened**, also after switching the main series.
- **Option codes** such as `SA5AC` no longer go missing when OpenLauncher is installed in a folder with a space in its
  path.
- **Build definitions** tries CAFDs again that failed before, and a few that can't be decrypted no longer stop it.
- **Simplified Chinese interface:** **Settings > OpenLauncher language**.
- **OpenLauncher's own taskbar icon** on Windows.
- **Updates → Try OpenLauncher v4** sets up [v4](@/v4/install.md#from-v3) next to your v3.
- **Every value can be chosen**, also when its name is long. Before, its drop-down stayed blank in E-Sys 25.x and 26.x
  ([issue 40](https://github.com/shamair28/OpenCAFDMap/issues/40)).

### Linux test build
OpenLauncher 3.1.0 also runs on Linux, together with BMW's own E-Sys for Linux. No Wine needed.

1. Download **OpenLauncher-Linux-3.1.0.zip** from the
   [release](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.1.0) and unpack it in your home folder.
2. Run `./openlauncher.sh` in that folder. It needs Python 3.10 or newer with Tk, and tells you what to install if
   that's missing.
3. In **Settings**, set your E-Sys folder and main series, then press **Start E-Sys**.

It was tested with E-Sys 24.04 and 26.04 on Ubuntu (WSL), not with a car yet. On 24.04 you only get the names; the
OpenLauncher section needs 26.04. Tell us how it goes in the
[Linux discussion](https://github.com/shamair28/OpenCAFDMap/discussions/35). There's no Linux build of v4 yet.

## Try the preview
Upcoming v3 versions are published early as GitHub [pre-releases](https://github.com/shamair28/OpenCAFDMap/releases?q=prerelease%3Atrue&expanded=true).
In v3: **Updates → Try the preview**.

- **Release install:** installs the newest preview into the same folder. While you're on it, **Update launcher**
  offers newer previews and stable releases.
- **Git clone:** switches the clone to the `v3-testing` branch. Uncommitted changes go to a git stash and local
  commits to a backup branch first.

**Updates → Back to stable** installs the newest stable release (or switches a git clone back to `main`). Your
workspace is kept either way.

## Without OpenLauncher
Download `OpenLauncher-Setup.bat` from the latest stable release and run it with the environment variable
`OCM_SETUP_TAG` set to the release's tag (for example `v3.1.0`, or a preview's tag). See
[Install](@/getting-started/install.md).

## Going back to v2
Run setup with `OCM_SETUP_TAG` set to a v2 tag (for example `v2.3.11`). If v2 then saves its settings, v3's launch
options are reset to their defaults (everything on).
