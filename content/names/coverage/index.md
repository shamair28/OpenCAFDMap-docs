+++
title = "Coverage"
weight = 1
+++

![Coding names by chassis: every CAFD is named, with BMW's own names where they exist, E-Sys Plus names marked (?) and dynamically calculated names for the rest](coverage.svg)

The bars count CAFD ids per main series: those with BMW's own names, those with only E-Sys Plus's names (shown with
` (?)`), and the rest. A CAFD id counts when some of its functions are named, so this isn't the coverage of every
ECU or function on your car.

Not in the chart: BMW i (I001), Rolls-Royce (RR01/RR11/RR21), Motorrad (K-series) and the other ranges in psdzdata,
where 122 of 195 CAFD ids (63%) have BMW's own names and 33 more (17%) E-Sys Plus names.

## Settings without a name
The update of December 23, 2026 filled in most of what was missing. Settings that still show a placeholder like
`3001_0_0_1`:

| | Before | Now |
|---|---|---|
| G020 series | 40.7% | **10.2%** |
| F030 series | 9.0% | **0.9%** |
| All 320 modules in the database | 21.5% | **5.9%** |

What's left is mostly settings BMW added later, above all in the MGU head unit. OpenLauncher names those from their
group, byte and mask. Every OpenLauncher version gets these names, through
[Definition updates](@/names/updates.md).

## How sure the names are
BMW's own names come from psdzdata old enough to still carry them (PSdZData 54.1 and older). They apply to every CAFD
version with the same layout, but most current CAFD versions are newer than that. Across every G020 CAFD version:

- about **88%** of the settings have a name marked ` (?)`, nearly all from E-Sys Plus's lists;
- about **1%** carry BMW's own name for exactly that version, and a bit less than 1% one the community checked;
- about **10%** have no name yet.

A name marked ` (?)` isn't proven for your version, so check it before coding. See
[Names and labels](@/e-sys/names-and-labels/index.md#names-ending-in).

Decrypted CAFDs from older psdzdata raise the BMW share the most; see [Contributing](@/contributing/_index.md).

OpenLauncher works with any main series: set it in [Settings](@/getting-started/settings.md). The main series is the
one in the CAFDs (F030 for an F82), not the target you pick when connecting in E-Sys (F020 for an F82).
