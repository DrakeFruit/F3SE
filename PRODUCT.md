# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Frickbears 3 players and fan-tool tinkerers who want to change their own save files. They are comfortable finding an AppData folder, but not necessarily comfortable editing raw JSON arrays or guessing which index is which animatronic. They often use the tool at a desktop browser, and sometimes on a phone while away from the game.

## Product Purpose

A local-only save editor for Frickbears 3. It opens `savedata*.wario`, `records*.wario` and `endlessdata*.txt`, turns the game's opaque arrays into named, grouped controls, and downloads a file the game accepts. Success means a player can confidently make a change, understand what it affects, and replace the save without breaking their progress.

## Positioning

Every ID is named and grouped from data read out of `data.win`, and the whole editor runs in a tab with no install, no account and no upload. A neighbouring save editor could not truthfully copy the naming work or the local-only guarantee without doing the same extraction and hosting commitment.

## Operating Context

Players close Frickbears 3, back up the save folder, load one or more saves into the editor, edit run/records/endless values, then download the result and manually put it back into `%LOCALAPPDATA%\Frickbears3`. The app remembers the working session in browser storage. It is served as plain static files and can also be opened directly from disk.

## Capabilities and Constraints

- Static HTML/CSS/JS; no backend, no build step, no framework.
- Reads JSON save bodies with a trailing NUL and writes that NUL back on download.
- Undo/redo, keyboard shortcuts, drag-and-drop multi-file loading, session restore, raw JSON view with validation, and templates for fresh saves.
- All labels, groups, icons and descriptions are derived from the game data in `assets/data.js`; icons live under `assets/icons/`.
- Must keep working at desktop and phone widths, and with keyboard-only navigation.
- Unofficial tool. It must not imply endorsement by 4LD or the Frickbears team.

## Brand Commitments

- The interface must look and feel like Frickbears 3's own menus: Windows-95-era gray chrome, beveled borders, black outlines, white inset panels, chunky pixel controls and the game's dialogue font. The user supplied in-game screenshots as a binding reference.
- The font is Frickbear's Dialogue Font by Zavarski (GameBanana, CC BY-NC-ND 4.0), credited in the README and About dialog.
- Frickbears 3 is by 4LD; the editor is an unofficial fan tool.

## Evidence on Hand

- Real game art already bundled: `assets/icons/anim`, `assets/icons/trophy`, `assets/icons/upgrade`, `assets/icons/minigame`.
- Extracted game data: `assets/data.js`.
- Reference screenshots supplied by the user showing the in-game Debug, Extras, Trophies and Gallery menus.
- Real save files are available locally for testing; no save files ship in the repo.

## Product Principles

1. Name everything. No raw index should be the only label a player sees.
2. Make the safe path obvious. Backups and "close the game first" are part of the product, not fine print.
3. Stay local. Nothing leaves the tab, and the download is the only write.
4. Look like the game, work like a tool. The world is the flavour; editing speed and clarity are the job.
5. Show state honestly. Dirty files, invalid raw JSON and failed loads are visible and recoverable.

## Accessibility & Inclusion

Keyboard-only editing, visible focus, labelled controls, and contrast at or above WCAG AA for body text. No interaction may depend on colour alone.
