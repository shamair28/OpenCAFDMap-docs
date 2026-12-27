+++
title = "OpenLauncher v4 (beta)"
weight = 2
sort_by = "weight"
+++

OpenLauncher v4 is the launcher rewritten in Rust, with a new part inside E-Sys. It does what v3 does, faster and
without Python. It's still in beta: once it has proven itself, it replaces v3. Beta 5 is also the **release candidate**:
if nothing serious turns up, it becomes v4.0.0.

- [Get v4, update it, go back](@/v4/install.md)
- [Speed](@/v4/speed.md)

## What's different from v3

| | v4 | v3 |
|---|---|---|
| Program | one `OpenLauncher.exe` | Python program, needs Python 3.10 or newer |
| Install | extract a zip anywhere | `OpenLauncher-Setup.bat` |
| Inside E-Sys | a compiled Java agent | JavaScript, run by Java's old script engine |
| E-Sys 26.x | works, no extra download | from v3.1.0, downloads that script engine once |
| Launcher updates | downloads, checks and swaps itself, and undoes it if the new version doesn't start | runs the setup again |
| BimmerCode Backup Editor | redesigned, same functions | the original one |
| Command line | built in: `OpenLauncher.exe --help` | Python scripts in `ocm\` |

## What stays the same
- **The names.** Both read the same names files and packs, and get the same updates at the same time. 4,460 CAFDs
  labelled by both gave the same 11.2 million names, comments and value labels.
- **The tools in E-Sys:** Compare NCD, Cheat Sheet, FA Helper, DTC and the FA / SVT auto-backup.
- **Nothing is installed into E-Sys.** See [How it works](@/e-sys/how-it-works.md).

Everything in these docs applies to both, unless it says v3 or v4.

## New in beta 5
- **Every value can be chosen again.** In E-Sys 25.x and 26.x, the drop-down for values with a long name stayed blank
  ([issue 40](https://github.com/shamair28/OpenCAFDMap/issues/40)). On an older version, see
  [Blank drop-down](@/e-sys/logs.md#blank-drop-down) for a way around it.

That's the only change ([release notes](https://github.com/shamair28/OpenCAFDMap/releases/tag/v4.0.0-beta.5)).

## New in beta 4
- **E-Sys 3.35.3 gets everything E-Sys 25.x has:** the OpenLauncher section with all its tools, vehicle profile labels,
  the FA backup and names that are there with the file. **Build definitions** works there too. Only the FA Helper's
  **Check CAFDs** can't work with a current psdzdata, see [E-Sys 3.35](@/e-sys/versions.md#e-sys-3-35).
- **Opens in virtual machines.** Hyper-V has no OpenGL 2.0, and OpenLauncher didn't open there. See
  [Virtual machines](#virtual-machines).
- **No more "Try anyway".** Cheat Sheet and FA Helper **Apply** work on every E-Sys version, without a setting.
- **Tidier windows.** Cards, text fields, lists and buttons line up.

All changes are in the [release notes](https://github.com/shamair28/OpenCAFDMap/releases/tag/v4.0.0-beta.4).

## Virtual machines
OpenLauncher draws its windows with OpenGL. Where there's no OpenGL 2.0, as in a Hyper-V virtual machine, it switches by
itself to the Direct3D that's part of Windows 10 and 11 and works without a graphics card. Scrolling is less smooth
there. The Activity page says when that happened.

If the window opens on your PC but looks wrong, start OpenLauncher like this:

```
OpenLauncher.exe --graphics software
```

## Known issues
- E-Sys doesn't start if its own folder has a space in the path (for example `C:\EC-Apps\E-Sys - Copy`). v3 has the
  same problem.

## Help us test
- **Virtual machines.** Does OpenLauncher open? The missing OpenGL was only simulated on a normal PC.
- **E-Sys 3.35, and other 3.x versions.** Do the names and the tools work?
- **DTC and the FA / SVT backup with a car connected.** Both were rewritten, and so far they've only been tried with a
  simulated car.
- **Cars other than the G20.** Open the same CAFD in v3 and v4: is a name missing or different?
- **The Backup Editor.** Does it open your BimmerCode backups and show the same values as v3?
- **E-Sys crashes or hangs** that don't happen with v3.

Tell us in the [v4 discussion](https://github.com/shamair28/OpenCAFDMap/discussions/30), also when everything works.
Bugs go in [Issues](https://github.com/shamair28/OpenCAFDMap/issues): say that it's v4, and attach `esys.log` and
`agent.log` from `workspace\logs`.
