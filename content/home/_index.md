+++
title = "Home"
weight = 1
sort_by = "weight"
+++

**OpenLauncher** is a free, open-source launcher for BMW E-Sys. It brings readable coding names back to F- and
G-chassis CAFDs and adds a few tools E-Sys doesn't have, without installing anything into E-Sys. **Open CAFD Map** is
the name data behind it.

**Downloads:** [![v4 beta](https://img.shields.io/github/v/release/shamair28/OpenCAFDMap?filter=v4.*&include_prereleases&sort=semver&label=v4%20beta&color=e5383b)](https://github.com/shamair28/OpenCAFDMap/releases?q=v4+prerelease%3Atrue&expanded=true) [![v3 stable](https://img.shields.io/github/v/release/shamair28/OpenCAFDMap?label=v3%20stable)](https://github.com/shamair28/OpenCAFDMap/releases/latest)

## OpenLauncher v4

![OpenLauncher v4: a dark window with Start E-Sys, status cards, Definitions and Updates](openlauncher-v4.0.0-beta.5.png)

v4 is OpenLauncher rewritten from the ground up in Rust. It's in beta, and it's going to replace v3. Beta 5 is also the
release candidate for v4.0.0.

- **One program.** Extract it and start `OpenLauncher.exe`. No Python, no setup.
- **Much faster in E-Sys.** Names are there as soon as a file opens. In v3 they follow 0.7 to 2.8 seconds later, and
  E-Sys freezes while they're added.
- **E-Sys 3.35, 25.x and 26.x**, with nothing extra to turn on or download.
- **Updates itself.** Press **Update launcher**. If a new version doesn't start, the one you had is put back.
- **The same names as v3**, checked on 4,460 CAFDs, and the same tools.

[Get v4](@/v4/install.md) · [What's different from v3](@/v4/_index.md) ·
[Tell us how it went](https://github.com/shamair28/OpenCAFDMap/discussions/30)

## Which one should I get?

| | v4 (beta) | v3 (stable) |
|---|---|---|
| **Get it if** | you want the speed and don't mind reporting a bug | you want the stable version |
| **Needs** | nothing else | Python 3.10 or newer (setup installs it) |
| **Names in E-Sys 25.10** | with the file | 0.7 to 2.8 seconds after it |
| **E-Sys 26.x** | yes | yes |
| **Tools in E-Sys** | all of them, in E-Sys 3.35 too | all of them, in E-Sys 25.x and 26.x |
| **Installs to** | any new folder, next to v3 | `%LOCALAPPDATA%\OpenCAFDMap` |

You can have both: they don't touch each other. In v3.1.0, **Updates → Try OpenLauncher v4** sets v4 up next to your v3,
with your settings. Name updates reach both at the same time.

[Get v3](@/getting-started/install.md) · On v2? See [Coming from v2](@/updating/v3-preview.md#coming-from-v2)

## What you get in E-Sys

- **[Names and value labels](@/e-sys/names-and-labels/index.md)** in the CAF / FDL trees and the vehicle profile
- **[Compare NCD](@/tools/compare-ncd.md)**: two NCDs side by side, with the differences highlighted
- **[Cheat Sheet](@/tools/cheat-sheet.md)**: cheat sheets right next to the FDL editor, checked against your CAFD
- **[FA Helper](@/tools/fa-helper/index.md)**: edit the vehicle order with every option checked against the type key,
  conflicts and the CAFDs your psdzdata has
- **[DTC](@/tools/dtc/index.md)**: read the car's fault codes and clear them after coding
- **[FA / SVT auto-backup](@/tools/fa-svt-backup.md)**: every FA and SVT you read from the car is saved

Outside E-Sys there's the **[BimmerCode Backup Editor](@/backup-editor/_index.md)**, for iOS and Android backups.

<div style="border-left: 4px solid #2e9e5b; background: #13261b; padding: 12px 16px; margin: 1.2em 0; border-radius: 0 4px 4px 0;">
<strong style="color: #4fd18a;">Compatibility</strong><br>
Tested on Windows with <strong>E-Sys 25.10</strong>, <strong>26.04</strong>, <strong>26.10</strong> and
<strong>3.35.3</strong>. What works on which version is in the <a href="../e-sys/versions/">version list</a>.
</div>

## Names for about 90% of G20 settings

Current psdzdata ships CAFDs without names, so E-Sys shows a tree of dots. After the update of December 23, 2026 only
10% of the settings in G020-series CAFDs and 1% in F030-series CAFDs are left with a placeholder. Values are labelled
with the options that select them, worked out from BMW's own coding rules. See [Coverage](@/names/coverage/index.md).

Most of the names for newer cars come from E-Sys Plus's lists. A name that isn't proven for your CAFD version ends in
` (?)`: check those before coding. See [Names and labels](@/e-sys/names-and-labels/index.md#names-ending-in).

## Built to stay out of the way

- **Nothing is installed into E-Sys.** Names are changed in E-Sys's tree in memory only. That never changes coding
  data or anything E-Sys sends to the car. [How it works](@/e-sys/how-it-works.md)
- **Your backups are kept.** Older FA and SVT copies are renamed, never overwritten.
- **Open and unlocked:** open source (MIT code, CC0 names). Everything runs on your PC, with no account, activation or
  hardware lock. Updates are optional.

If you want one-click coding presets, guided fault-code help or service resets, paid suites are built for that.
OpenLauncher doesn't try to be one.

OpenLauncher is free. If someone sold it to you, ask for your money back and grab it from
[GitHub](https://github.com/shamair28/OpenCAFDMap).

Gas, sadly, isn't. If OpenLauncher saved you a trip to the dealer,
<a class="kofi" href="https://ko-fi.com/shamair">top up the tank on Ko-fi</a>. It's completely optional:
every part of OpenLauncher is free and will stay that way, with no paid tier, locked features or nag screens.

Not affiliated with BMW. Your psdzdata and coding data stay on your PC. Code at your own risk.
