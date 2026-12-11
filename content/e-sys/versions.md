+++
title = "E-Sys versions"
weight = 3
+++

| E-Sys | Java | Status |
|---|---|---|
| 25.10 | 11 | Tested: names, on-demand definitions, Compare NCD, Cheat Sheet, FA / SVT backup, FA Helper and DTC (v3) |
| 3.35.3 | 8 | Tested: names and on-demand definitions. The OpenLauncher section needs E-Sys 25.x's navigation bar. |
| 26.04, 26.10 | 17 | **Experimental**, in the [3.0.1.2 side build](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1.2) only. Tested: names, on-demand definitions, Cheat Sheet (Apply included), Build definitions and the FA Helper's Check CAFDs. Not tested yet: Compare NCD; with a car, FA Helper Apply, DTC and FA / SVT backup. |
| Other Java 15+ | | OpenLauncher 3.0.1 doesn't start them. |

## E-Sys 26.x (Java 17)
Java 15 removed the JavaScript engine OpenLauncher runs its scripts with, so E-Sys 26.x needs a separate build:
[OpenLauncher 3.0.1.2](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1.2), a pre-release that OpenLauncher's updates don't offer.

1. Close OpenLauncher and E-Sys, download **OpenCAFDMap.zip** from that release and extract it over your
   OpenLauncher folder. Your workspace and settings are kept.
2. Turn on **Settings > Options > Experimental: E-Sys 26.x (Java 17)**.
3. Start E-Sys. The first start downloads OpenJDK's standalone Nashorn (about 2.4 MB) from the Open CAFD Map
   repository, checked against its SHA-256. E-Sys 25.x and older never need it.

To go back, run OpenLauncher-Setup.bat from the [latest release](https://github.com/shamair28/OpenCAFDMap/releases/latest).

## Other versions
**Other E-Sys versions on Java 8 or 11** (for example 22-24) are tried rather than blocked. Names, Compare NCD, the Cheat Sheet
window and the FA / SVT backup run wherever E-Sys has what they need, and switch themselves off (with a line in
`agent.log`) where it doesn't. Only Cheat Sheet **Apply**, which edits through E-Sys's FDL Editor, is held back on
versions OpenLauncher wasn't tested with: tick **Try anyway** in OpenLauncher's settings to allow it there.
