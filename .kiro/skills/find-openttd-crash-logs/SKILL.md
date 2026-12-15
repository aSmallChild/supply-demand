---
name: find-openttd-crash-logs
description: Locate and read OpenTTD crash and GameScript error logs on this machine (Steam, Linux). Use when the user reports OpenTTD or the Supply & Demand script crashed, died, or misbehaved and no log is at hand.
---

# Finding OpenTTD crash logs

Two different failures look like "a crash". Work out which one first.

1. **GameScript died** (most common for this repo). OpenTTD keeps running. The error only goes to the console, never to a crash file.
2. **OpenTTD itself crashed**. The game writes `crash.log`, `crash.json` and `crash.dmp` (plus a `crash.sav`) into its personal directory.

## Where things are (Steam install on Linux)

- Game and personal dir are the same: `~/.local/share/Steam/steamapps/common/OpenTTD/`. It holds `openttd.cfg`, `save/` and `content_download/`.
- `~/.local/share/openttd` and `~/.config/openttd` exist but are not used by the Steam build.
- Steam captures the game's stdout/stderr in `~/.local/share/Steam/logs/console-linux.txt`. This is where script errors land.
- Process start/exit times: `~/.local/share/Steam/logs/gameprocess_log.txt` (search for AppID `1536610`).
- Installed script versions: `content_download/game/53445344-Supply_Demand-<version>.tar`.

## Steps

1. Check for a real game crash:
   ```fish
   find ~/.local/share/Steam/steamapps/common/OpenTTD -maxdepth 2 -iname 'crash*'
   coredumpctl list | grep -i ttd
   ```
   Also check `gameprocess_log.txt` for `no longer tracking ... exit code` on AppID 1536610 around the crash time. A non-zero exit code means the game died.
2. Check for a script error:
   ```fish
   grep -n "script died\|Your script made an error" ~/.local/share/Steam/logs/console-linux.txt | tail
   ```
3. Read the lines around the match with `sed -n 'START,ENDp'`. The useful part is:
   - `Your script made an error: ...` (the message)
   - `CALLSTACK` (function names and `file line [N]`)
   - `LOCALS` (variable values at the time of the error)
4. The callstack path contains the script version, for example `supply_demand-2026_01_05`. A save keeps running the script version it was created with. Compare that version with the repo's `changelog.txt` and `git log` to see whether the bug is already fixed. To see the old code:
   ```fish
   tar -xOf .../content_download/game/53445344-Supply_Demand-2026_01_05.tar --wildcards '*/util.nut'
   ```

## Gotchas

- `ls` may be aliased to a tool that rejects `-lt`. Use `command ls`.
- Steam log lines are prefixed with timestamps twice. Match on the message text, not the prefix.
- The console log is rotated when Steam restarts. If the crash is older, the lines may be gone.
- In-game, the script debug window (AI menu, "Script debug") shows the same errors live.
- The `translations ... Param idx ... doesn't match` warnings at script load are harmless noise from the `lang/` files.
