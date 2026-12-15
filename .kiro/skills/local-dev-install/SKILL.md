---
name: local-dev-install
description: How this repo is linked into the user's Steam OpenTTD install for local development, and how to test changes in game. Use when asked to run, test, reload or debug the script locally, or when the dev copy is not showing up or not being used.
---

# Local dev install

The Steam OpenTTD install loads the script straight from this repo through a symlink:

```
~/.local/share/Steam/steamapps/common/OpenTTD/game/supply_demand_dev  ->  /home/simeon/repos/supply-demand
```

Edits to `*.nut` and `lang/` files in the repo are what OpenTTD runs. No copy step is needed.

## Check or recreate the link

```fish
command ls -la ~/.local/share/Steam/steamapps/common/OpenTTD/game | grep supply
ln -s /home/simeon/repos/supply-demand ~/.local/share/Steam/steamapps/common/OpenTTD/game/supply_demand_dev
```

## Other copies on disk (leave them alone unless asked)

- `OpenTTD/content_download/game/53445344-Supply_Demand-<version>.tar` are the BaNaNaS releases. Saves made with a release keep using that release.
- `OpenTTD/gamescript/supply_and_demand/` is an old standalone clone from July 2025. OpenTTD does not scan `gamescript/` (it scans `game/`), so it is unused. It has its own `.git`, so do not delete it without asking.

## Testing a change

1. Edit the code in the repo.
2. Start a **new game** and pick "Supply & Demand" as the game script. Scripts are compiled at load, so after editing, restart the game or reload the save. The in-game `rescan_game` console command refreshes the script list without restarting.
3. Watch for errors in the in-game "Script debug" window, or afterwards in `~/.local/share/Steam/logs/console-linux.txt` (see the `find-openttd-crash-logs` skill).
4. To test against an existing save, load it. The save keeps the script version it was made with. To run the dev copy on it, pick the dev copy as the script before loading, or use a new game.

## Dev copy not being used

OpenTTD identifies scripts by short name (`SDSD`) and prefers the highest `GetVersion()`. The repo's `info.nut` returns `1`, so a downloaded BaNaNaS release can win over the dev copy. Fixes, from least to most invasive:

1. Locally bump `GetVersion()` in `info.nut` to a large number (for example `9999`). Do not commit it. The release workflow sets the real version from `changelog.txt`.
2. Move the downloaded `53445344-Supply_Demand-*.tar` files out of `content_download/game/` while developing, then move them back.

Confirm which copy ran by looking at the callstack paths in the console log. The dev copy shows a path under `game/supply_demand_dev`, while a release shows `53445344-supply_demand-<version>.tar/...`.

## Before releasing

Add a new top entry to `changelog.txt` (`vYYYY-MM-DD ...`) and merge to `main`. Then use the `check-bananas-listing` skill to confirm it is published.
