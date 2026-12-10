# Translations

## For players

Language packs are **separate downloads** and are not part of the mod's zip.
To install one, put its language folder (for example `German/`) into
`game/Eternum-IC/tl/` and restart the game.

If no language pack is installed, the mod's text simply stays in English.
That is not an error.

A base-game translation in `game/tl/<language>/` keeps working and handles the
original text. The mod's language pack covers only the lines the mod changes.

## For translators

### Start a new language

1. Create the folder `tl/<Language>/`. The name must match the Ren'Py language
   **exactly, including capitalization**: `German`, not `german`.
2. Open the in-game console (`Shift+O`) and run:
   ```python
   im_tl_extract("<Language>")
   ```
   This writes `<Language>/dialogue.json` with every mod line and an empty value for each.
3. Fill in the values. An empty value means the line stays in English.
4. Restart the game, or run `_im_tl_reload()` in the console.

After a game or mod update, run `im_tl_extract` again. It keeps your existing
translations and adds only the new lines. Lines the mod no longer uses move to
`stale.json`, so you can reuse them.

### Fill in open lines

`<Language>/UNTRANSLATED.txt` lists everything that has no translation yet:

```
[0385]
EN: <English line>
DE: <your translation>
```

Then merge your translations back into the JSON file:

```
cd Eternum-IC/tl
python im_tl_txt_merge.py <Language>/UNTRANSLATED.txt
```

Before it applies a line, the script checks that the text tags and
`[mc]`/`[lastname]` match between the English line and your translation. If
they don't, it reports the line and skips it.

### Rules

- **Never type keys by hand.** Always take them from the template: `’` and `'` are different keys.
- Keep **`[mc]`** and **`[lastname]`** in place, in both the key and the translation.
- Keep **text tags** such as `{i}`, `{size=...}` and `{w}` in your translation.
- Keys that start with `_` are ignored, so you can use them for comments (for example `_comment`).

### Conflicts with the base translation

By default the base translation wins. To make the mod's translation win instead,
set this in `im_translation.rpy`:

```python
_im_tl_override_base = True
```

### Third-party translations

Many translations use `translate <language> <id>:` blocks. Those would bypass
the mod's changes. `im_tl_convert.rpy` therefore converts them into string
translations, in memory only, when you switch language. The files in
`game/tl/<language>/` are not changed. You can disable the converter with
`_im_tl_convert_enabled = False`.

### Self-test

```
Eternum.exe . imtl
```

Full technical details: `tl/README.md` in the repository.
