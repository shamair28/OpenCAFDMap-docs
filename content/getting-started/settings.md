+++
title = "Settings"
weight = 4
+++

Settings are saved to `config.json` next to OpenLauncher. It isn't shared and is kept on every update.

| Setting | Use |
|---|---|
| **E-Sys folder** | The folder that contains `E-Sys.bat`, `jre\` and `lib\`. |
| **psdzdata folder** | Leave empty to use the one E-Sys is set up with. |
| **Main series** | Your car's main series as BMW's CAFDs give it (`G020`, `F030`, `G005`, ...), listed with the chassis codes it covers. It isn't always the E-Sys connection target: an F82 is `F030` here. |
| **Reference vehicle** | Shortens value labels to what matters for that vehicle class (series, market, LCI, engine). |
| **E-Sys UI scale** | For E-Sys started by OpenLauncher: **E-Sys default** keeps E-Sys's own setting; 1, 1.25, 1.5 or 2 sets it. Try **1** if E-Sys's window gets drawn over itself on a scaled display. |
| **E-Sys language** | For E-Sys started by OpenLauncher: **English** or **German**; **E-Sys default** keeps E-Sys's own language. |
| **Workspace** | Where the definition DB, decrypted cache, definitions and logs go. Never shared. |
| **BimmerCode backups** | Your car's exact CAFD versions are always exported, and the Backup Editor can import the backups. |
| **Cheat sheets** | Extra FDL cheat-sheet XMLs you have. The public community sheets are already included. Imported locally only, never shared. |
| **ISTA DiagDocDb** | Optional: a decrypted ISTA database for factory option titles. The line under it shows whether the file can be used: ISTA's own DiagDocDb is encrypted, and only a decrypted copy works. Without one, the option titles that ship with Open CAFD Map are used. |
| **Export every CAFD version** | Exports all versions instead of the newest 3 plus the versions in your E-Sys folders and backups. |
| **Try anyway** | Allows Cheat Sheet **Apply** on E-Sys versions OpenLauncher wasn't tested with. |

## Main series and E-Sys connection target
BMW gives every chassis two codes, and they often look alike. They come from different BMW data and go in
different places:

- **Main series** (the setting above) groups the CAFDs and vehicle profiles a chassis uses. OpenLauncher works out
  value labels for it (see below).
- **E-Sys connection target** is what you select in E-Sys when connecting. It's the first part of the car's I-step
  (`S18A-26-11-520` → `S18A`).

| Chassis | Main series (Settings) | E-Sys connection target |
|---|---|---|
| F82 (M4) | `F030` | `F020` (E-Sys lists it as `F20`) |
| F87 (M2) | `F020` | `F020` (`F20`) |
| G20 (3 Series) | `G020` | `S18A` |
| G80 (M3) | `G020` | `S18A` |
| G01 (X3) | `G001` | `S15A` |

The two codes differ for 78 of the 175 chassis psdzdata has connection data for. Under the settings, the
**chassis lookup** gives the connection target for your chassis code; the main series dropdown lists the chassis
in each main series.

### What the main series changes in E-Sys
- **Value labels.** A value's label shows the options that select it, for example `wert_02 aktiv [SA5AC]`.
  OpenLauncher works them out from the CAFD's coding rules with your main series' FA→FP mapping (read once from your
  psdzdata) and the **Reference vehicle** setting. With the wrong main series, labels lose their option codes or
  show `[n/a ...]`.
- **Where definitions are kept:** `workspace\definitions\<main series>\`. After changing the main series, each CAFD
  is labelled again the first time you open it.
- **Build definitions** reads that main series' CAFDs.
- **Not affected:** names (they belong to the CAFD and its layout, whatever the main series), the vehicle profile's
  labels (they follow the profile's own main series), your coding data and what E-Sys connects to.

For example, labelling one G20 CAFD as `F030` instead of `G020` kept all 3,056 names and changed 1,511 value labels:
`R_GANG_AKUSTIK_ENABLE` went from `aktiv [SA807]` to `aktiv [n/a here]`.

E-Sys UI scale and language only apply to E-Sys started by OpenLauncher; E-Sys's own settings (`config\Esys.properties`) aren't changed. If the language picked here differs from E-Sys's own, a few texts E-Sys builds later through PsdZ (for example in a TAL) might still come out in E-Sys's own language.
