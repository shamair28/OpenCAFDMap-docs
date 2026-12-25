+++
title = "Command line"
weight = 1
+++

Run these in the folder OpenLauncher is in.

## v4
Everything is in `OpenLauncher.exe`; `OpenLauncher.exe --help` lists it all.

```
OpenLauncher.exe pipeline build | names | check    same as OpenLauncher's buttons
OpenLauncher.exe esys launch                       start E-Sys with Open CAFD Map
OpenLauncher.exe esys check-agent                  what does this E-Sys version lack?
OpenLauncher.exe runtime-defs --all                rebuild the definitions E-Sys made on demand
OpenLauncher.exe defdb search 5AC --cafd 000043AF  query the definition DB
OpenLauncher.exe bc-tool show latest:BDC_BODY3 --group 3221
OpenLauncher.exe cod-import --sheet                BimmerCode backup diffs -> a sheet to name
OpenLauncher.exe check-names --db                  which names match your DB
OpenLauncher.exe updater [--update]                check for (or install) definition updates
OpenLauncher.exe updater --launcher [--update] [--tag v4.0.0-beta.4]   the same for OpenLauncher itself
OpenLauncher.exe --graphics software               draw the window without the graphics card
```

## v3

```
python ocm\pipeline.py build | names | check     same as OpenLauncher's buttons
python ocm\esys.py launch                         start E-Sys with Open CAFD Map
python ocm\runtime_defs.py --all                  rebuild the definitions E-Sys made on demand
python ocm\defdb.py search 5AC --cafd 000043AF    query the definition DB
python ocm\bc_tool.py show latest:BDC_BODY3 --group 3221
python ocm\cod_import.py --sheet                  BimmerCode backup diffs -> a sheet to name
python ocm\check_names.py --db                    which names match your DB
python ocm\updater.py [--update]                  check for (or install) definition updates
```

The Backup Editor's commands are in [Backup Editor: Command line](@/backup-editor/command-line.md).
