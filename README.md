# Frickbear Editor

Unofficial, fully local save editor for **Frickbears 3 v2.2.1** (save files still use the `_v2-0-0` suffix).

Everything runs in the browser. Save files are never uploaded anywhere.

---

## Open it

```bash
./start.sh          # serves on http://localhost:8123/
# or
python3 -m http.server 8123

open http://localhost:8123/ in your browser
```

You can also open `index.html` directly, but a local server is recommended so browser storage and fonts behave consistently.

---

## What it edits

| File | Contents |
| --- | --- |
| `savedata_v2-0-0.wario` | Current run: night, difficulty, route, guard, start room, paycheck, run time, deaths, salvages, masks, scraps and upgrades |
| `records_v2-0-0.wario` | Permanent progress: gallery pages, death/salvage records, minigames, tokens, high scores, upgrades, trophies, challenges, guards, skins, stickers, endings, boss records, settings and unlock flags |
| `endlessdata_v2-0-0.txt` | Four Layers Down run: round, lives, guard, inventory, cartridges, consumables, upgrades, Eleanor state and repeat prevention |

Features:

- Load multiple files at once (drag and drop anywhere, or use **Upload**).
- Named entries for all animatronics, upgrades, minigames, achievements and challenges — no guessing array indices.
- **Achievements** are grouped by gem type (Ruby → Bloodstone) in the Extras menu order, with descriptions and trophy icons.
- **Animatronics** are grouped by category/set by default (Classics, Withereds, Toys, …), with tile icons, role/game grouping, and a details panel containing the gallery description and developer notes.
- **Minigames** are split into starter, arcade cabinet, shop and bonus cartridge groups, with menu icons.
- The 61 undescribed `UNKNOWN` development slots are hidden by default. A toggle reveals them if you need to inspect the raw array.
- **Upgrades** show their icon, description and price in both the run editor and the records editor.
- **Endless data** uses the inventory shapes expected by the game: cartridges are minigame ID lists, consumables are `{ Uses, ID }` objects, and repeat-prevention upgrades are `{ Duration, ID }` objects. Invalid old shapes are detected and can be repaired without losing values.
- **New in 2.2.1:** DJ Music Man, Ralph (the Fazbear Helpline character), Foxy.EXE and Endoplush are included with their own icons, descriptions and gallery entries. The base roster is now 91 characters.
- The 2.2.1 challenge presets, phone-call pool and room list are included. Older phone-call IDs are remapped by name on load, and older shuffle pools can be updated from the Shuffle data page.
- Bulk actions: unlock everything, max tokens/scores, complete challenges, complete salvage flags, max stickers, and more.
- Filters and search on large grids, with group-aware filtering.
- Undo/redo (`Ctrl+Z` / `Ctrl+Shift+Z`), session restore, and `Ctrl+S` to download.
- Readable settings (graphics/audio/gameplay/keybinds) and key capture.
- Raw JSON tab with validation and formatting.
- Templates to create fresh v2.2.1 run, records or endless files.
- Automatically detects older saves and offers to add missing fields.

---

## How to use it safely

1. **Close Frickbears 3.** The game may rewrite saves on exit.
2. Back up your save folder:
   `C:\users\<you>\AppData\Local\Frickbears3`
   (on this machine: `~/.wine/drive_c/users/davidg/AppData/Local/Frickbears3/`)
3. Open the editor, upload the `.wario` / `.txt` files.
4. Make your changes.
5. Click **Download** and put the downloaded file back into the same AppData folder, replacing the original.
6. Start the game.

The editor appends the trailing NUL byte the game's `buffer_string` expects. Existing values are kept when loading older saves; nothing is rewritten until you download.

---

## Notes / limitations

- The editor does not add a checksum or signature because the game does not use one; it reads plain JSON via `json_parse`.
- Some values are recalculated by the game (for example completion trophies when visiting Extras). Unlocking a gallery page does not retroactively grant its trophy.
- The 57 unused gallery slots (`91–117`, `144–153`, `180–199`) have no descriptions in the game data and are hidden by default.
- Skins are custom folder indices from the game's `skins` directory; `-1` means default.
- This is a fan tool. Back up first.

---

## Project layout

Game data (`data.js`) was extracted from `data.win` using UndertaleModTool/Underanalyzer, then parsed from the decompiled GML data tables (`AnimatronicData`, `ExtrasDescriptions`, `AnimatronicSortingData`, `UpgradeData`, `MinigameData`, `oExtras_Trophies_Create_0`, custom-night presets, rooms and phone-call assets).

Trophy order, descriptions, gem types and icons come from the Extras trophy menu (`Trophies[]`, `DisplayTrophies` sort, `sTrophy_Back` / `sTrophyIcons`). Minigame groups follow the shuffle and shop categories. Animatronic categories come from `get_animatronic_set`; gallery descriptions and dev notes come from `ExtrasDescriptions`; tile icons come from each character's `Tile` sprite. Upgrade descriptions come from `get_upgrades`, and upgrade icons come from `sShopItemSalvageIcons`.

---

## Credits

- **Frickbears 3** by 4LD. This tool is unofficial and not affiliated with or endorsed by the Frickbears team.
- **Frickbear's Dialogue Font** by Zavarski ([GameBanana](https://gamebanana.com/tools/24365)), licensed under [CC BY-NC-ND 4.0](http://creativecommons.org/licenses/by-nc-nd/4.0/). Used for the interface font.
- **UndertaleModTool / Underanalyzer** for GameMaker bytecode decompilation.
