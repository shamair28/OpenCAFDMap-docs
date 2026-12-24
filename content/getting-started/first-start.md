+++
title = "First start"
weight = 3
+++

1. Open **OpenLauncher**: `OpenLauncher.exe` in v4, the shortcut or `OpenLauncher.bat` in v3.
2. Check the **E-Sys folder** (found automatically if it's in the usual place) and the **main series**
   (`G020` covers G20/G21/G22/G23/G26/G28/G8x; `F030` for an F82). It isn't always the code you connect to in E-Sys:
   see [Main series and E-Sys connection target](@/getting-started/settings.md#main-series-and-e-sys-connection-target). Leave **psdzdata** empty to use the one E-Sys is set up with.
   Press **Save settings**.
3. Press **Start E-Sys**, connect (select your chassis's E-Sys connection target, `S18A` for a
   G20) or open your coding data as usual, and open a CAFD: the tree shows names and labels.
   - The first start reads your psdzdata's FA→FP mapping once (about 20 seconds), so option codes like `SA5AC`
     show up.
   - A CAFD opened for the first time shows the names that ship with Open CAFD Map straight away. Its full definition,
     with value labels, is built in the background and the tree updates by itself: within about half a second in v4,
     within a few seconds in v3. After that it's all there when you open it.
4. You don't need **Build definitions**: E-Sys builds each CAFD's definition when you open it, and the
   [BimmerCode Backup Editor](@/backup-editor/_index.md) builds definitions for just your backups' CAFDs. A full
   build is only for the command-line search tools.

After editing names, press **Apply names** (a few seconds), then reopen the CAFD in E-Sys.
