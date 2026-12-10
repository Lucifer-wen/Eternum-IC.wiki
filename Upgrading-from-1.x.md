# Upgrading from 1.x

Mod 2 is a rewrite. Version 1.x ran every line of dialogue through a filter
while you played. Mod 2 changes the loaded script once per mode, so it costs
nothing while you play. See [[Architecture]].

## Old saves

- If it is clear which mode a save used, the mod takes that mode over.
- Otherwise the mod tells you and asks you to choose a mode.
- A save made **inside** a scene that mod 1.x replaced may not load, because
  those scenes moved to new files. Load an earlier save from before that scene.

## Old maps (contributors)

`tools/convert_legacy_maps.py` converts 1.x maps to the new
[[Writing Maps|map format]]. This has already been done for 0.9.5. The tool
never guesses: anything it can't carry over exactly stays in the file as a
commented-out original marked `NOT CONVERTED`.

To compare mod 2 with mod 1.x line by line:

```
lib/py3-windows-x86_64/python.exe Eternum.py . icmodtest path/to/IncestMod.rpy
```
