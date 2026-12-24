+++
title = "Speed"
weight = 2
+++

What v4's new part inside E-Sys changed. Measured on one PC with the same files, so your times will differ, but the
proportions should be similar. v3 works like the "before" column.

## E-Sys 25.10

| | Before | v4 since beta 3 | E-Sys on its own |
|---|---|---|---|
| Names appear after a file opens | 0.7 to 2.8 s later | **with the file** | |
| Full labels, the first time you open a CAFD version | about 1.1 s later (first file: 3.2 to 3.4 s) | **about 0.4 s later** | |
| E-Sys frozen while a file opens | 1.4 to 4.4 s | **0.8 to 1.3 s** | 0.8 to 1.2 s |
| E-Sys's window is up after | 20 to 21 s | **15 to 18 s** | 16 to 18 s |
| Memory with six files open | 296 MB | **246 MB** | 210 MB |
| Decrypting 7,179 CAFDs for **Build definitions** | 7 min 12 s | **1 min 57 s** | |

E-Sys 26.10 gains a bit less: names used to follow 0.6 to 1.1 s after the file and are there with it now.

## Why
- **Names go on before E-Sys draws the tree.** E-Sys tells OpenLauncher the moment it shows a file. v3 looks through
  E-Sys's windows about once a second, and the tree stands there without names until the next look.
- **It's compiled.** Matching several thousand names in a script kept E-Sys's window busy.
- **It decrypts on several processor cores at once.**

The technical side, and how it was compared with the old scripts, is in
[docs/AGENT.md](https://github.com/shamair28/OpenCAFDMap/blob/rust-test/docs/AGENT.md).
