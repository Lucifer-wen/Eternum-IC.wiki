# Developer Tools

The developer tools are available only in a **developer install**, that is, a git clone.
The `dev/` folder isn't in the release zip. You find them under
**Preferences → IC-MOD**, top right.

## In-game options

| Option | What it does |
|---|---|
| **Mark changed lines** | Shows an "IC-Mod" badge on every line the mod changed |
| **Show file:line** | Shows where the current line is in the script, for example `script5:1234`, ready to use with `at` |
| **Stop skip at changes** | Skip (Ctrl/Tab) stops at every change |
| **Active rewrite** | Press F8 (or the *Rewrite* button) to edit the line on screen. See below. |
| **Jump to chapter** | Jumps to chapter 1 to 9; later chapters are found automatically. Choices from skipped chapters keep their starting values. |
| **F10 reloads scripts** | F10 reloads the scripts without restarting the game |

## Active rewrite (F8)

Edit lines while you play. Press **Enter** to save the change into the right
map file. You don't need to know the map syntax.

- **Applies:** choose where the change applies: *Everywhere*, *After "previous line"*
  or *Only here*. The tool preselects the condition that tells this place apart.
- **Inject after this line:** add new lines after this one. Buttons add
  speakers, narration, pictures, pauses, conditions and scenes. You can type
  dialogue as `Nancy: Hello`.
- **Plain-language errors:** every problem is explained with an example
  (unknown speaker, missing quote, wrong indentation, missing label or picture, and so on).
- **Hover help:** hovering an option explains it. `[variables]` and `{tags}`
  are highlighted, and hovering one explains it.
- **Open file:** opens the map file at the place it writes to.
- If a file was changed on disk in the meantime, nothing is written.

New entries are inserted in script order, so the files stay tidy while you play forward.

## Command-line checks

Run these from a console in the game folder:

```
lib/py3-windows-x86_64/python.exe Eternum.py . icmodcheck
lib/py3-windows-x86_64/python.exe Eternum.py . icmodtest [old IncestMod.rpy]
```

| Command | Output | Checks |
|---|---|---|
| `icmodcheck` | `icmod_mapcheck.txt` | duplicate entries, original lines that don't exist in the game, `at`/`after` variants that never fit, missing labels. Run it once for each variant you support: base game, Bonus Mod and Multi-Mod. |
| `icmodtest` | `icmod_selftest.txt` | applies every mode and checks the script wiring and timings. Given the old `IncestMod.rpy`, it also compares every line with mod 1.x. |

`icmod_log.txt`, next to `log.txt`, records startup, timings and problems.

## Update test

A git checkout never updates itself. **Update test** in the settings runs the
real installer on a copy in `icmod_update_test/`, next to the game folder, and
writes the result to `icmod_update_test.txt`:

- **Latest release:** updates your working copy to the latest GitHub release.
- **Local build:** updates the latest release to your `dist/` build from
  `buildMod.bat`, which is what players will get. It also checks that your version number is newer.

Both tests also force a failure at the last step on a second copy and check
that every file is restored. The reload of the running game is not covered.
