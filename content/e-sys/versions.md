+++
title = "E-Sys versions"
weight = 3
+++

| E-Sys | Java | v4 (beta 3) | v3.1.0 (beta) | v3.0.1 (stable) |
|---|---|---|---|---|
| 26.04, 26.10 | 17 | Everything | Everything | Only with the [3.0.1.2 side build](#e-sys-26-x-with-v3-0-1) |
| 25.10 | 11 | Everything | Everything | Everything |
| 3.35.3 | 8 | Names, definitions on demand. Everything else [with the next beta](#e-sys-3-35) | Names, definitions on demand | Names, definitions on demand |
| Others, for example 22 to 24 | 8 to 17 | Tried, see [Other versions](#other-versions) | Tried | Tried up to Java 14 |

**Everything** means: names and value labels, definitions built on demand, **Build definitions**, and the
OpenLauncher section with Compare NCD, Cheat Sheet, FA Helper, DTC and the FA / SVT auto-backup.

On E-Sys 26.x, DTC and the FA / SVT backup haven't been tried with a car connected yet. In v4 both were rewritten and
have only been tried with a simulated car, on every E-Sys version. [Reports are welcome](https://github.com/shamair28/OpenCAFDMap/discussions/30).

## E-Sys 3.35
E-Sys 3.x keeps its CAFDs, vehicle orders and profiles in a different way, so OpenLauncher needs a part of its own for
it. That part is done for v4 and comes with the next beta. E-Sys 3.35.3 then has the OpenLauncher section with all its
tools, vehicle profile labels, the FA backup and **Build definitions**, and names are there as soon as a file opens.

Until then, set E-Sys 25.x or 26.x in OpenLauncher for **Build definitions** and for the Backup Editor's definitions: both
decrypt your psdzdata with the E-Sys that's set, and that fails with 3.35.3.

One thing can't work there: the FA Helper's **Check CAFDs** with a current psdzdata. E-Sys 3.35 can't calculate a
target SVT with it, with or without OpenLauncher. With an older psdzdata it works.

## Other versions
Other E-Sys versions are tried rather than blocked. Each part runs wherever E-Sys has what it needs, and switches
itself off (with a line in `agent.log`) where it doesn't.

- **v4:** `OpenLauncher.exe esys check-agent` lists what your E-Sys version lacks.
- **Cheat Sheet and FA Helper Apply** are held back on versions OpenLauncher wasn't tested with: tick **Try anyway**
  in Settings to allow them there. That's gone in the next v4 beta, where Apply works everywhere.

## E-Sys 26.x with v3.0.1
Java 15 removed the script engine v3 uses inside E-Sys, so 3.0.1 doesn't start E-Sys 26.x. The easy ways to use it:
[OpenLauncher v4](@/v4/_index.md), which doesn't need that engine, or the
[v3.1.0 preview](@/updating/v3-preview.md#v3-1-0-beta), which downloads it on the first start (about 2.4 MB, checked
against its SHA-256).

The older [3.0.1.2 side build](https://github.com/shamair28/OpenCAFDMap/releases/tag/v3.0.1.2) still works, with
**Settings > Options > Experimental: E-Sys 26.x (Java 17)** turned on. v3.1.0 replaces it.
