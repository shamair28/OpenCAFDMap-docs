+++
title = "Logs and troubleshooting"
weight = 4
+++

Logs are in `workspace\logs\` (OpenLauncher's **Logs** button opens the folder):

| File | Contents |
|---|---|
| `esys.log` | E-Sys's own output for the latest start (the previous one is `esys.prev.log`). Attach it to bug reports. |
| `agent.log` | Names and the tools inside E-Sys |
| `runtime_defs.log` | Definitions built on demand when you open a CAFD |
| `decrypt.log` | **Build definitions** |
| `decrypt_backups.log` | The Backup Editor decrypting your backups' CAFDs |

If E-Sys fails while starting, it closes instead of leaving the splash screen up, and OpenLauncher shows the reason
with the last lines of `esys.log`.

## Blank drop-down
In E-Sys 25.x and 26.x, the drop-down of a value can stay blank when you edit it. That happens when OpenLauncher's value
names are too long for the space E-Sys gives the list. It's fixed in v4.0.0-beta.5 and v3.1.0-beta.3. On an older version,
type the value in yourself:

1. Open the `wert_` entry you want. It shows its code, for example `Werte=01`.
2. Under **Ausgelesen**, edit the `Werte=` line and type that code.

The number in `wert_01` is only the entry's place in the list, not its code. The name above `Werte=` changes when you
save and reopen the file.

## Ruling out OpenLauncher
**[Launch options](@/getting-started/settings.md#launch-options) → Clean boot** starts your `E-Sys.bat` exactly as it
is, with none of OpenLauncher's features. If E-Sys misbehaves there too, the problem isn't OpenLauncher.

Problems and questions: [open an issue](https://github.com/shamair28/OpenCAFDMap/issues), say whether it's v3 or v4, and attach `esys.log` and
`agent.log`.
