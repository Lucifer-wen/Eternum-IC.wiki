# Installation

**Requires:** Eternum **0.9.5** (Ren'Py 8.3). Works with the base game, the **Bonus Mod** and the **Multi-Mod**.

## Install

1. Download `Eternum-IC-<version>.zip` from the [latest release](https://github.com/Lucifer-wen/Eternum-IC/releases/latest).
2. Extract it into the game's `game/` folder. The zip already contains the `Eternum-IC` folder, so you end up with:
   ```
   Eternum/
   └── game/
       └── Eternum-IC/
           ├── core/
           ├── maps/
           └── ...
   ```
3. Start the game. When you start a **new game**, it asks you which [[Modes|mode]] to use.

You can change the mode at any time under **Preferences → IC-MOD**.

## Update

- **Automatically:** turn on **Check online** under Preferences → IC-MOD. See [[Updates]].
- **Manually:** download the new zip and extract it over the old one, replacing the existing files.

## Uninstall

Delete the folder `game/Eternum-IC/`.

## Developer install

Clone the repository into `game/` instead:

```
cd Eternum/game
git clone https://github.com/Lucifer-wen/Eternum-IC.git
```

A git checkout never updates itself, and it adds the [[Developer Tools]].
