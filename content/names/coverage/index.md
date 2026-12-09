+++
title = "Coverage"
weight = 1
+++

![Coding names by chassis: every CAFD is named, with BMW's own names where they exist, E-Sys Plus names marked (?) and dynamically calculated names for the rest](coverage.svg)

The bars count CAFD ids per main series: those with BMW's own names, those with only E-Sys Plus's names (shown with
` (?)`), and the rest. A CAFD id counts when some of its functions are named, so this isn't the coverage of every
ECU or function on your car.

Not in the chart: BMW i (I001), Rolls-Royce (RR01/RR11/RR21), Motorrad (K-series) and the other ranges in psdzdata,
where 109 of 195 CAFD ids (56%) have BMW's own names and 43 more (22%) E-Sys Plus names.

Every CAFD is named. BMW's own names, from psdzdata old enough to still carry them (PSdZData 54.1 and older), cover
about 100,000 functions and 257,000 values. They apply to every CAFD version with the same layout, but most current
CAFD versions are newer than that: across every G020 CAFD version, only about 0.5% of functions carry BMW's own
names. E-Sys Plus's names, put back on the settings they belong to, add about 96,000 functions; with the other marked
names, about 56% of the functions across every G020 CAFD version carry a name marked ` (?)`: check those before coding.

OpenLauncher dynamically calculates the rest: functions are named from their group, byte and mask, and values are
labelled with their coding rules. Decrypted CAFDs from older psdzdata raise the BMW share the most; see
[Contributing](@/contributing/_index.md).

OpenLauncher works with any main series: set it in [Settings](@/getting-started/settings.md). The main series is the
one in the CAFDs (F030 for an F82), not the target you pick when connecting in E-Sys (F020 for an F82).
