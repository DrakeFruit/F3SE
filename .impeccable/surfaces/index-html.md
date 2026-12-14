---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief — Frickbear Editor (index.html, whole SPA)

Mode: Operate.
Audience: Frickbears 3 players editing their own saves, on desktop or phone.
Job: load a `.wario` / `.txt` save, understand and edit named values, download a valid replacement file.
Constraints: static HTML/CSS/JS, no backend, must stay responsive and keyboard-operable; the game art in `assets/icons` is the only shipped imagery.
Chosen direction: the editor is rendered as a working Frickbears 3-era Windows 95 application window. Chrome is neutral gray with hard bevels, white inset work areas and black text; the game's own character/trophy art supplies all saturation.
Memorable moment: every action is framed like a Win95 program — [X] title bar, menu-row toolbar with document tabs, sunken navigation list, segmented blue progress bars, and a live status bar that reports the loaded file and unsaved state.
Unresolved decisions: none.

## Direction contract

THESIS: A save editor that reads as another Frickbears 3 menu: a gray Win95 application window doing serious save work, refusing the dark neon dashboard the category ships.

OWN-WORLD: #c0c0c0 chrome, #ffffff sunken work areas, black 1px outlines, 2px white/dark bevels, #000080 selection, #008000/#800000 state text, Frickbears dialogue font, crisp pixel icons and game-art thumbnails as the only saturated colour.

STORY: The player sees this is a Frickbears tool, loads a save, finds every named value in dense lists and forms, watches the title bar and status bar track unsaved state, and downloads with confidence.

FIRST VIEWPORT: A full-width application window on a flat gray dithered desktop: [X] title bar, toolbar with document tabs and Upload/Download, then a two-column welcome work area — "FRICKBEARS 3 SAVE EDITOR" in Frickbears type with a beveled monitor showing the game, beside a large sunken white upload zone with the primary "Open a save file" button.

FORM: pinned whole — "Windows 95-style gray chrome, 2px bevels, black 1px outlines, white inset panels, chunky pixel arrows/checkboxes" (user, this session). The editor's layout, navigation model and standard controls stay those of a working save editor; the world supplies type, palette, density and the Win95 window grammar.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
