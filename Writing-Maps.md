# Writing Maps

Each mode is made of **map groups**, and each map group is a folder `maps/<group>/`
with one file per chapter (`ch01.rpy` … `ch09.rpy`) plus `labels.rpy`.
The full reference is at the top of `core/syntax.rpy`.

> **No coding needed:** in a developer install, **Active rewrite** (F8) writes
> all of this for you while you play. See [[Developer Tools]].

## Replacing a line

```renpy
icmod map mom:

    "Original line":
        "New line"
```

Write the original line **exactly** as it appears in the game's script. Copy it; don't type it.

## Lines that occur several times

Give one variant per place. The first variant whose condition fits wins. A
variant without a condition fits everywhere, so put it last.

```renpy
    "Same line, several places":
        "Version A" after "Line right before it"
        "Version B" at script5:1234
        "Version C" at script5:867 or script5:987
```

| Condition | Matches |
|---|---|
| `after "TEXT"` | only where the dialogue line just before it, in the same file, is TEXT. Write TEXT as in the **original** game. |
| `at FILE:LINE` | only that exact place, for example `script5:1234` |
| `… or …` | any of the listed places |

**Prefer `after`.** It works the same in the base game, the Bonus Mod and the
Multi-Mod, and it keeps working when a game update shifts line numbers.

## Injecting new content (follow-up blocks)

A colon after a variant opens a **follow-up block**. It runs after the player
clicks through the line; then the game continues with the next original line.
The block is normal Ren'Py script, so rollback, saving and translation work as usual.

```renpy
    "Our friend disappeared.":
        "My brother disappeared." after "Our...":
            show train 6 with dis
            a "Follow-up lines are normal Ren'Py."
```

To inject content without changing the line, write **`same`** instead of new text:

```renpy
    "Original line":
        same after "Line right before it":
            show nancy smile with dis
            n "A line the game doesn't have."
            mc "And an answer."
```

A follow-up block can contain:

- dialogue, `show`/`scene`/`hide`, `play`, `pause`, `$ x = ...`
- conditions: `if nancy_pts >= 3:`
- whole scenes: write them as a label in `labels/`, end it with `return`, and `call` it
- a `menu`: each choice returns here at its end

⚠️ Don't `jump` out of a follow-up block unless the scene never comes back.

`same` without a block keeps the original line at one place, even though the
line is replaced everywhere else:

```renpy
    "Hi, Nancy.":
        same at script3:120
        "Hi, Mom."
```

## Replacing whole scenes (label redirects)

In `maps/<group>/labels.rpy`:

```renpy
icmod labels mom:
    potionslabel -> potionslabel_mod
```

Whenever the game reaches `potionslabel`, whether by `jump`, by `call` or by
falling into it, `potionslabel_mod` from `labels/` runs instead.

## Good to know

- In modes where Nancy is Mom, the MC's lines say "Mom" instead of "Nancy"
  **automatically**, so you don't need a map entry for that. Exceptions go in
  `NANCY_KEEP` in `core/text.rpy`.
- A new game version gets new files: `maps/<group>/ch10.rpy`, and so on.
- Check your maps with `icmodcheck` (see [[Developer Tools]]).
