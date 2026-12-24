+++
title = "Folder layout"
weight = 2
+++

```
OpenLauncher.exe           OpenLauncher v4
OpenLauncher.bat           OpenLauncher v3 (openlauncher.py)
Start-ESys-OpenCAFDMap.bat v3: E-Sys with names, using the saved settings
names\                     community names (CC0)          <- contributions go here
  cheatsheet\              BMW names from a cheat sheet that can't be shipped
definitions\               contributed definition XMLs and cheat sheets   <- and here
  community-cheatsheets\   public community cheat sheets (GPL-3.0, unchanged)
  untrimmed\               BMW's untrimmed names (bmw\) and E-Sys Plus's (transferred\), by CAFD id
definitions.json           definitions version + checksums (bumped by GitHub; used by the updater)
data\                      FP criteria labels, SA option titles, ECU names, reference vehicles (contexts)
  fa\                      FA Helper: type keys and their options, option classes, option / HO-word / E-word titles
  dtc\                     DTC: fault texts by module address + fault code, module titles
esys\                      what runs inside E-Sys: openlauncher-agent.jar (v4), scripts (v3)
ocm\                       v3: Python tools
docs\                      Backup Editor guide, examples
assets\                    OpenLauncher icon
workspace\                 (created locally, never shared) DB, decrypted cache, definitions, runtime_cafd, logs, backups
config.json                (created locally) your settings
```
