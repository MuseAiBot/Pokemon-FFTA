# Pokemon FFTA

![Grid battle](images/grid-battle.jpg)

![Evolution in the clan](images/evolution-clan.jpg)

Pokemon Final Fantasy Tactics Advance by Git-FED. Replace all creatures with Pokemon. Pokemon teammates, FFTA jobs, grid battles, and evolution by level, item, or stone with sprite and stat change.

## Downloads saved and inventoried

| Source | Status Jan 1, 2027 | Count / size | Route |
|---|---|---|---|
| PokeAPI sprites https://github.com/PokeAPI/sprites | Downloading locally, passed 1,003 MB at last check, not finished | 1 zip, over 1 GB | Source repo is the saved route. A single zip over GitHub's 100 MB file limit cannot be pushed here as one file. |
| Bulbagarden Archives FireRed and LeafGreen sprites https://archives.bulbagarden.net/wiki/Category:FireRed_and_LeafGreen_sprites | Blocked from VM by Cloudflare 403 challenge, manifest not saved, browser sample only | 419 files in category | Category link above is the manifest route until files actually land. Not claimed complete. |
| Spriters Resource asset 3698 https://www.spriters-resource.com/game_boy_advance/pokemonfireredleafgreen/asset/3698/ | Cloudflare loop, sheet not landed | 0 files landed | Link saved for retry. |
| Spriters Resource asset 52432 https://www.spriters-resource.com/game_boy_advance/pokemonfireredleafgreen/asset/52432/ | Cloudflare loop, sheet not landed | 0 files landed | Link saved for retry. |

Local inventory at repo creation: `~/workspace/pokemon-ffta/sprites/` held 2 files, the PokeAPI zip still downloading and a 475 byte asset page stub. No Bulbagarden sprite files and no spriters-resource sheets were present, so none are claimed saved here.

## Base game rule

Edit only the exact game Git-FED gave. No substitute copy.

- File: Final_Fantasy_Tactics_Advance__USA.zip
- SHA-256: 5be9bb91842f887bbf6d58d9c526adb4c749b34439d875728b16d3d973c5a3b6
- Inside: Final Fantasy Tactics Advance (USA).gba, 16,777,216 bytes
- The ROM is not uploaded to this public repo. Copyrighted ROM stays local. Hash and manifest only.

## Design

- All monsters replaced with Pokemon.
- All creatures you can team up with become Pokemon teammates.
- Jobs stay FFTA jobs, species is Pokemon.
- Evolution system brought in by level, item, and stone.
- Grid battle sprites from FireRed and LeafGreen sources above.
- Recruitment is clan based.

## Status

Repo created Jan 1, 2027 to save downloads, manifests, tools, proof, and patches for this game. First playable slice is tracked in issues. No ROM, no checkout, no fake backend.
