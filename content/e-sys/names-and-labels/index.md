+++
title = "Names and labels"
weight = 1
+++

The same BDC NCD (CAFD 00007083) in E-Sys's FDL-Editor, first in stock E-Sys, then in E-Sys started from
OpenLauncher:

![Stock E-Sys: every group, function and value is "."](before.png)

![With Open CAFD Map: groups, functions and values are named](after.png)

## Where the names come from
- **BMW's untrimmed names.** BMW's own group, function and value names (including the `aktiv` / `nicht_aktiv`
  labels of on/off options) from untrimmed CAFD dumps. They're keyed by each datagroup's exact function layout, so
  they apply to every software version with that layout and never land where bits moved.
- **Names from the community.** Names people have found from BimmerCode, screenshots, coding tables and backup diffs.
  Each name is keyed by CAFD id, datagroup, byte and mask, so it applies to every software version that has that
  function.
- **Contributed definition files and cheat sheets**, including the public community cheat sheets.
- **Value labels from BMW's coding rules.** Every value still carries the rule that selects it, and it's turned into
  readable text, for example `wert_02 [SA5AC]`: "value 2, coded when option 5AC is fitted". `[n/a here]` means the
  rule never applies to your reference vehicle class.
- **Option titles.** FP criteria show the factory option's title (`SA5AC High-beam assistant`).
- **BMW-style placeholders** for everything not named yet: `<Group>_<start>_<end>_<mask>`, for example
  `PfFesMaster_9_9_255`.

## Names ending in (?)
A name ending in ` (?)` isn't proven for the CAFD version you have open: check it before coding. Its comment says
where it came from:

- **E-Sys Plus's reference CAFDs.** Most names for current CAFDs. E-Sys Plus's lists go by position, so a name lands on
  the wrong setting as soon as BMW inserts one. OpenLauncher follows every setting from one software version to the
  next, and only names it when all lists agree. Where that could be checked against BMW's own names, 98 to 99% were the
  same. Most of those checks were on older modules, so keep an eye on newer ones.
- **Another version of the same CAFD**, where this version's layout wasn't packaged. BMW sometimes reuses bits
  between versions.
- **Names files, cheat sheets and contributed definitions** on versions they weren't made for.

Names without the mark are BMW's own for that layout and version, names someone checked for that version, or your
own `my_names.tsv`. Where BMW renamed a setting between versions, your version gets its own name; a version that
wasn't packaged gets the nearest one, marked.

A value shown as `wert_01 ?` is one that no list has a name for. You can select it like any other.

See [Names and definitions](@/names/_index.md) for coverage and how the sources rank.
