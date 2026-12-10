# Releasing

You don't need to know how to program. Everything is done by **double-clicking**
files in the `Eternum-IC` folder and answering questions in the console window that opens.

> The mod must be inside an Eternum `game/` folder, because the tools use the
> game's own Python.

## Why a release key?

Players' games install new versions automatically, so only trusted people may
release. Every release is **signed** with a personal key. A player's game
installs only versions signed by someone on the trusted list (`RELEASE_KEYS`
in `core/updater.rpy`).

## 1. Set up your key (once)

1. Double-click **`ReleaseKey.bat`**, type **`1`** and press Enter.
2. **Name:** type your GitHub name. It will be public.
3. **Password:** type a password of at least 10 characters, twice. You won't see what you type; that's normal.
4. **Recovery code:** answer `Y`. The code is saved as a text file on your desktop.
   **Print it**, then **delete the file**. Anyone who has this code can sign releases.
5. At the end, the tool shows your public key line and copies it for you. This line is **not** secret.
   - If you use git: commit and push `core/updater.rpy`.
   - If you don't: send the line to the owner (Lucifer-wen).

Your key counts once a release that contains your line is out, signed by someone who is already trusted.

**Back up your key file:** `%APPDATA%\Eternum-IC\release_key.json`. It is
encrypted with your password, so a cloud backup is safe.

## 2. Make a release

1. Commit and push all your changes.
2. *(Optional)* Run **`buildMod.bat`** to build `dist/Eternum-IC-<version>.zip` and test it locally.
3. Double-click **`UploadNewRelease.bat`**.
4. **GitHub account:** type your user name the first time. After that, just press Enter. If a browser opens, sign in.
5. **Password:** type it if asked. It is asked at most once a month.
6. Check the version and your account name, type `y` and press Enter.

Done. Players get the update the next time they start the game.

**Version numbers are handled for you.** If `VERSION` in `core/bootstrap.rpy`
isn't newer than the latest release, the tool raises the patch number
(for example from `2.0.1` to `2.0.2`). For a bigger step, set the version there yourself, for example `2.1.0`.

## 3. Other options in `ReleaseKey.bat`

| Key | What it does |
|---|---|
| `2` | Shows your status: your name, whether your key is unlocked, whether you have a recovery code |
| `3` | Copies your public key line |
| `4` | Creates a new recovery code |
| `5` | "I lost my key file or password" (see below) |
| `6` | Locks your key now, for example on a computer you don't own |

## 4. Lost your key or password?

1. Get the newest version of the mod.
2. Run `ReleaseKey.bat` → **`5`** and enter your **recovery code**.
3. Choose a new password.
4. Commit and push `core/updater.rpy`, or send the line to the owner.
5. Make the next release as usual. It is signed with your recovery code once,
   so players accept your new key.

Afterwards, create a new recovery code (`4`) and print it.

**No recovery code either?** Another trusted person can release your new key
line for you. If nobody can sign anymore, players have to download the next
version from GitHub manually once.

## 5. For the owner: managing trusted people

- **Add someone:** paste the line they sent you into `RELEASE_KEYS`, then commit, push and release.
- **Remove someone:** delete their `name` and `name-recovery` lines, then commit, push and release.

Full guide: `HOW-TO-RELEASE.md` in the repository.
