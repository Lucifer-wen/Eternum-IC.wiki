# Updates

Update checks are **off by default**. Until you turn on **Check online** under
**Preferences → IC-MOD**, the mod makes no network requests at all.

## Options

| Setting | What happens |
|---|---|
| **Ask me** | The game tells you about a new version. You choose *Update now*, *Later* or *Skip this version*. |
| **Auto update** | The update downloads and installs in the background. The game then reloads and continues where you were. |
| **Check now** | Checks for a new version right away. |

At game start, the mod downloads one small file: the latest release's `version.json`.

## Safety

- **Signed releases:** the mod only offers and installs a release that carries
  a valid signature from a trusted release key. A stolen GitHub login alone is
  not enough to push an update to players.
- **Checksums:** the update is installed only if the download and every file in it match.
- **Your own files are safe:** translations and other files that aren't part
  of a release are never touched. Files that the new version no longer contains are removed.
- **Rollback:** if anything fails, the mod restores everything as it was.

## Developer installs

A git checkout never updates itself. See [[Developer Tools#update-test]] for testing the updater.
