# Architecture

## How it works

Mod 1.x ran every line of dialogue through a filter while the game was running.
**Mod 2 changes the loaded script instead, once per mode:**

- Dialogue lines, menu choices and phone chat messages get their new text.
- Lines with a follow-up get a `call` into the follow-up block, which returns
  to the line after them.
- Redirected labels continue in the replacement label.

The very first mode switch of a session prepares everything once, in about half a second.
After that, a switch takes about a millisecond and costs nothing while you play.
None of this is saved. After a load, a rollback or a return to the main menu,
the mod applies the current game's mode again.

## Repository layout

```
core/        the engine
  bootstrap    `icmod` namespace, mod folder, logging, VERSION
  modes        the mode table (the one place that defines modes)
  syntax       the `icmod map` / `icmod labels` statements
  text         how lines are matched (quotes, dashes, tags, Multi-Mod points)
  patcher      applies a mode by rewriting the loaded script
  runtime      keeps the script in step with the saved mode; opt-in at start
  updater      opt-in updates from GitHub releases; RELEASE_KEYS
compat/      Multi-Mod / Bonus Mod detection, translation filter, old saves
ui/          opt-in menu, settings screen, update prompt, report window,
             last names, presplash
maps/        what each mode changes: maps/<group>/chNN.rpy + labels.rpy
labels/      whole scenes that replace a game label
assets/      pictures and fonts
tl/          translations of the mod
dev/         developer tools, self-test, map check   (not in the release zip)
tools/       release build/upload, release keys, 1.x map converter
server/      report-worker                           (not in the release zip)
.github/     issue forms for feedback and bug reports
```

## Map groups

| Group | Used by |
|---|---|
| `mom` | Full Incest, Nancy as Mom, Mom + Half-Sister |
| `sister_full` | Full Incest |
| `sister` | Annie as Sister |
| `half_sister` | Mom + Half-Sister |
| `aunt` | Aunt + Stepsister |

When a mode uses several groups, the later group wins wherever both change the
same line. See [[Modes]] and [[Writing Maps]].
