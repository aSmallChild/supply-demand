---
name: check-bananas-listing
description: Check whether the latest Supply & Demand release is published on OpenTTD's BaNaNaS content library, and what versions and availability are listed. Use after cutting a release, or when asked if the mod is on BaNaNaS or which version players get.
---

# Checking the BaNaNaS listing

BaNaNaS is OpenTTD's in-game content library. Supply & Demand is a `game-script` with unique-id `53445344`.

- Web page: https://bananas.openttd.org/package/game-script/53445344
- API (JSON, no auth): https://bananas-api.openttd.org/package/game-script/53445344

## Steps

1. Find the latest version in this repo. It is the top entry of `changelog.txt` (format `vYYYY-MM-DD ...`). `git tag` should have the same `vYYYY-MM-DD`.
2. Fetch the listing:
   ```fish
   curl -s https://bananas-api.openttd.org/package/game-script/53445344 | python3 -m json.tool
   ```
   Do not fetch the whole `/package/game-script` list. It is about 70 KB for every script. If you must search it, filter by `unique-id`.
3. Compare. BaNaNaS versions drop the leading `v` (changelog `v2026-01-10` is listed as `2026-01-10`). The last item in `versions` is the newest. Check:
   - `version` equals the changelog version.
   - `availability` of the newest version is `new-games`.
   - `upload-date` is on or after the release date.
4. Report the result. If the listing is behind, the release needs uploading through https://bananas.openttd.org/manager (GitHub login). The upload is a user action. Do not attempt it.

## Reading `availability`

- `new-games`: players can pick it when starting a game. Only the newest version has this.
- `savegames-only`: kept only so existing saves still load. Older versions get this automatically when a new version is uploaded.

Consequence: a save made on an older version keeps running that old script. It does not pick up bug fixes. Fixes only reach a save if the user starts a new game or the save is moved to the new script version.

## Cross-check what the user has installed

Local downloads are in `~/.local/share/Steam/steamapps/common/OpenTTD/content_download/game/53445344-Supply_Demand-<version>.tar`. Compare against the API list to see if the user's copy is current.

## Last checked

2026-12-15: BaNaNaS lists versions 1, 2026-01-05, 2026-01-07 and 2026-01-10. The newest, 2026-01-10 (GPL v3, `new-games`, uploaded 2026-01-09), matches the repo's latest changelog entry.
