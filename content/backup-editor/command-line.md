+++
title = "Command line"
weight = 4
+++

## v4

```
OpenLauncher.exe bc-tool list
OpenLauncher.exe bc-tool show latest:BDC_BODY3 --group 3221
OpenLauncher.exe bc-tool values latest:BDC_BODY3 3221:12:12:11111111b
OpenLauncher.exe bc-tool apply latest:BDC_BODY3 "3221:12:12:11111111b=mode Comfort+" --note "test"
OpenLauncher.exe bc-tool apply latest:HU_MGU workspace\bimmercode\edits\my_changes.tsv
OpenLauncher.exe bc-tool diff <backup A> <backup B>
```

## v3

```
python ocm\bc_tool.py list
python ocm\bc_tool.py show latest:BDC_BODY3 --group 3221
python ocm\bc_tool.py values latest:BDC_BODY3 3221:12:12:11111111b
python ocm\bc_tool.py set latest:BDC_BODY3 "3221:12:12:11111111b=mode Comfort+" --note "test"
python ocm\bc_tool.py apply latest:HU_MGU workspace\bimmercode\edits\my_changes.tsv
python ocm\bc_tool.py diff <backup A> <backup B>
```

## Backups and values
`<backup>` is `latest:<ECU name | 0x63 | CAFD id>` or any unique part of a file name. Values can be hex, a label, or
`wert_NN`. Values outside the CAFD's list are refused unless you add `--allow-custom`.
