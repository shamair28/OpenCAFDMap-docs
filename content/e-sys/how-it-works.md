+++
title = "How it works"
weight = 2
+++

Open CAFD Map **only runs inside an E-Sys it starts itself**, with OpenLauncher's **Start E-Sys** button (or
`OpenLauncher.exe esys launch` in v4, `Start-ESys-OpenCAFDMap.bat` in v3).

- It starts a **new** E-Sys process from E-Sys's own JRE, classpath and VM options, read from your E-Sys version's
  own `E-Sys.bat`. Only the classpath, working folder, `-X` / `-D` options and main class are taken; other additions
  such as `-javaagent` are left out. OpenLauncher's agent is the entry point, and then calls E-Sys's normal main class.
- **Nothing is installed into E-Sys**: no edited `.bat`, jar, config file, `-javaagent` hook or environment variable.
  The E-Sys folder is only read. E-Sys started any other way (`E-Sys.exe`, `E-Sys.bat`, another launcher) never sees
  Open CAFD Map's code.
- The agent **refuses to run** unless OpenLauncher's `-Docm.launcher=1` switch is present.
- The agent only **renames tree nodes in memory**. It never changes coding data, NCDs or anything E-Sys sends to the
  car. The only files it writes in E-Sys's data folder are the [FA / SVT backups](@/tools/fa-svt-backup.md). If it
  fails to load, E-Sys starts normally without names.
- When you open a CAFD that has no definition file yet, it's kept in `workspace\runtime_cafd\` and its definition is
  built with the same code as **Build definitions**. Everything stays on your machine. **Apply names** refreshes these
  definitions too.
- The agent also adds an **OpenLauncher** section to E-Sys's navigation bar with the
  [tools inside E-Sys](@/tools/_index.md).

If you use a commercial launcher, keep using it as before. It runs its own E-Sys without Open CAFD Map; use
OpenLauncher when you want the names.

## The agent in v4 and v3

| | v4 | v3 |
|---|---|---|
| What it is | Compiled Java: `esys\openlauncher-agent.jar` ([source](https://github.com/shamair28/OpenCAFDMap/tree/rust-test/agent)). In beta 3 for E-Sys 25.x and 26.x; E-Sys 3.x follows with the next beta | Scripts (`esys\bootstrap.js`, `agent.js`, ...), run by Nashorn, Java's old script engine |
| When names are put on | The moment E-Sys shows a file, before it's drawn | When it looks through E-Sys's windows the next time, about once a second |
| Decrypting a CAFD you open | From your psdzdata, with the PsdZ of the E-Sys that's running | Saved as E-Sys loaded it |

What that changes in practice is under [Speed](@/v4/speed.md). For the technical side, see
[docs/AGENT.md](https://github.com/shamair28/OpenCAFDMap/blob/rust-test/docs/AGENT.md).
