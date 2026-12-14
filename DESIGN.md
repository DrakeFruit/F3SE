---
name: Frickbear Editor
description: Unofficial local save editor for Frickbears 3, built as another Windows-95-era Frickbears menu.
colors:
  chrome: "#c0c0c0"
  chrome-light: "#dfdfdf"
  chrome-mid: "#a0a0a0"
  chrome-dark: "#808080"
  chrome-deep: "#404040"
  paper: "#ffffff"
  ink: "#000000"
  selection: "#000080"
  selection-hover: "#0000a8"
  success: "#006000"
  danger: "#800000"
  gold-label: "#5a4700"
  tooltip: "#ffffe1"
  gallery-wall: "#160c25"
  gallery-wall-dark: "#11081c"
typography:
  display:
    fontFamily: "Frickbears, MS Sans Serif, Tahoma, sans-serif"
    fontSize: "34px"
    fontWeight: 400
    lineHeight: 0.95
  headline:
    fontFamily: "Frickbears, MS Sans Serif, Tahoma, sans-serif"
    fontSize: "23px"
    fontWeight: 400
    lineHeight: 1.05
  title:
    fontFamily: "Frickbears, MS Sans Serif, Tahoma, sans-serif"
    fontSize: "16.5px"
    fontWeight: 400
    lineHeight: 1.1
  body:
    fontFamily: "Frickbears, MS Sans Serif, Tahoma, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.4
  copy:
    fontFamily: "Tahoma, Verdana, DejaVu Sans, sans-serif"
    fontSize: "13.5px"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Frickbears, MS Sans Serif, Tahoma, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    letterSpacing: "0.04em"
rounded:
  all: "0px"
spacing:
  xs: "4px"
  sm: "6px"
  md: "10px"
  lg: "13px"
  xl: "16px"
  xxl: "24px"
components:
  button:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink}"
    rounded: "{rounded.all}"
    padding: "4px 10px"
    height: "30px"
  button-primary:
    backgroundColor: "{colors.selection}"
    textColor: "{colors.paper}"
    rounded: "{rounded.all}"
    padding: "4px 10px"
    height: "30px"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.all}"
    padding: "4px 7px"
    height: "31px"
  nav-active:
    backgroundColor: "{colors.selection}"
    textColor: "{colors.paper}"
    rounded: "{rounded.all}"
    padding: "4px 6px"
  tag:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink}"
    rounded: "{rounded.all}"
    padding: "0 4px"
  gallery-tile:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink}"
    rounded: "{rounded.all}"
    padding: "0px"
---

# Design System: Frickbear Editor

## Overview

**Creative North Star: "The Backstage Console"**

Frickbear Editor is framed as a working Windows 95 program running inside the Frickbears 3 Extras menu: a gray application window with a beveled [X] title bar, a menu row of document tabs, a sunken navigation list and white inset work areas. The world is not a skin over a generic dashboard; the chrome, density, state language and control shapes are those of the game's own utility menus.

The screen has two registers. Administrative work — forms, lists, counters, settings, raw JSON — stays flat Win95 gray with black text and navy selection. Collections open a dark, purple-lit gallery room where the game's own pixel art is the only saturated colour. This split keeps the editor scannable while letting the collection pages carry the game's character.

The interface is deliberately dense and rectangular. Borders are 1–2px, corners are square, depth comes from bevels rather than blur, and running copy switches to a crisp UI face so small prose remains readable against the pixel display face.

**Key Characteristics:**
- Gray Win95 chrome, hard inner and outer bevels, zero radius.
- White sunken work areas and pale-gray raised tiles.
- Navy selection and primary actions; green, maroon and ochre only for state.
- Frickbears display face for chrome and names; Tahoma for running copy.
- Game art as the only saturated imagery.
- Dark, purple-dithered gallery rooms inside the gray shell.

## Colors

The palette is a neutral Windows-95 gray system with one navy structural accent and a dark violet gallery field. State colours are used only where they carry meaning.

### Primary
- **Selection Navy** (`#000080`): active navigation, primary buttons, selected tiles, caret and focus emphasis. Hover is `#0000a8`.
- **Chrome Gray** (`#c0c0c0`): every window, toolbar, panel head, button and tile background.

### Neutral
- **Paper White** (`#ffffff`): panel bodies, inputs, gallery notes, check badges.
- **Chrome Light** (`#dfdfdf`): chip faces, file-tab badges, info buttons.
- **Chrome Dark** (`#808080`): inner shadow edges, separators, disabled borders.
- **Chrome Deep** (`#404040`): outer shadow edge and secondary text.
- **Ink Black** (`#000000`): body text, outlines, bevel highlights that invert on press.
- **Gallery Wall** (`#160c25` / `#11081c`): dithered violet field behind collection tiles only.

### State
- **Success Green** (`#006000`): owned/complete counts and positive progress.
- **Danger Maroon** (`#800000`): destructive actions and locked-state locks.
- **Ochre Gold** (`#5a4700`): "unlock all"/bulk highlight labels; darkened to hold 4.5:1 on gray.
- **Tooltip Cream** (`#ffffe1`): backup and safety notes.

**The Flat Chrome Rule.** All surfaces are gray at rest. A white field only appears where the user reads or edits; a violet field only appears inside a collection wall.

**The Navy Is Selection Rule.** Navy marks the thing that is active, owned or primary. It is never used as decoration.

## Typography

**Display Font:** Frickbears (with MS Sans Serif, Tahoma, sans-serif)
**Copy Font:** Tahoma (with Verdana, DejaVu Sans, sans-serif)
**Data Font:** Frickbears for numerals inside chrome; Courier New only for raw JSON.

**Character:** The game's handwritten pixel dialogue face carries the window, page titles, navigation, names and data. Tahoma carries running prose, descriptions, metadata, hints and status text where the pixel face would lose its counters below 12px. The split is functional, not stylistic.

### Hierarchy
- **Display** (400, 34px page / 44–76px welcome, 0.95): page and welcome titles.
- **Headline** (400, 23px, 1.05): welcome section headings and grouped page heads.
- **Title** (400, 16.5px, 1.1): panel titles and window title bars.
- **Body** (400, 17px, 1.4): chrome text, navigation, buttons, names, values.
- **Copy** (400, 13.5px, 1.45): descriptions, hints, notes, metadata, status copy.
- **Label** (400, 12px, 0.04em, uppercase): tags, group counts, badges, column labels.

**The 12px Floor Rule.** No shipping text is set below 12px. Pixel-face controls may be 12–17px; reading copy is 13.5–14px.

**The Two-Face Rule.** Frickbears is for identity, chrome and short data. Tahoma is for any sentence the user has to read. Never set a paragraph in the pixel face.

## Layout

The product is a single application window up to 1560px wide, centered on a dithered flat-gray desktop with a 10px margin. A sticky title bar and toolbar sit above a two-column shell: a 248px sunken navigation column and a fluid work area. Panels stack in single or two-column sections; forms flow in two or three columns.

Collections use the full work-area width for a dense tile wall: `repeat(auto-fill, minmax(96px, 1fr))` with 8px gaps, so roughly 10 tiles fit at 1440px and 3 at 390px. Every tile is a bare square whose art fills it edge to edge; the name lives in an aria-label/tooltip, and the hover description reads in the notes strip.

At 960px the sidebar becomes a horizontal scrollable list above the work area, and the document tabs collapse to a select. At 640px forms drop to one column, stats stay two-up, buttons become full width in the welcome hero, and all collection walls remain grids rather than stacking into long rows.

Spacing rhythm: 4px inside controls, 6–8px between related controls, 10–13px inside panel bodies, 16–24px between sections. The status bar is sticky to the bottom of the window.

## Elevation & Depth

Depth is structural, not atmospheric. Raised surfaces use a 2px outer bevel — white on top/left, `#404040` on bottom/right — with an inner 1px bevel of `#dfdfdf`/`#808080`. Sunken fields invert the bevel: dark on top/left, white on bottom/right, plus a 1px inset shadow at `#404040`. There is no blur, no ambient glow and no soft card shadow.

The gallery wall is the only dark field. Its violet dither is a pixel-glitch texture (`textures/gallery-glitch.png`, scaled with integer scaling and `image-rendering: pixelated` so the blocks stay crisp), not a shadow. Tiles are raised gray squares on that field; locked art is dimmed to a grayscale silhouette with a black lock badge.

### Shadow Vocabulary
- **Window lift** (`box-shadow: 1px 1px 0 #808080`): top-level window and raised tiles.
- **Deeper dialog lift** (`box-shadow: 2px 2px 0 #000`): modals and toasts.
- **Sunken field** (`box-shadow: inset 1px 1px 0 #404040`): inputs, list boxes, progress troughs, gallery notes.

**The Bevel Is the Shadow Rule.** If a surface needs depth, invert or stack a 2px bevel. Do not add blur, glass or a colored halo.

## Shapes

Everything is rectangular. Radius is 0px everywhere: buttons, inputs, panels, tiles, dialogs, tags and progress bars. Borders are 1px or 2px; the bevel is the recurring silhouette. No circles, pills, rounded cards or clipped corners. The only non-rectangular forms are the game's own pixel-art icons and the decorative monitor illustration.

## Components

### Buttons
- **Shape:** square, 2px raised bevel, 30px minimum height, 4px 10px padding.
- **Primary:** navy fill, white text, same bevel; used once per screen for the main action.
- **Hover / Active:** background lightens on hover; active inverts the bevel and nudges content down 1px.
- **Quiet:** same gray face with no fill change; destructive actions turn maroon text.

### Tags & Chips
- **Style:** gray face, 1px `#808080` border, inset white highlight, 12px uppercase labels. Chips carry a small beveled × button.
- **State:** gold, green, maroon and navy text variants for type/state; no colored fills.

### Panels
- **Shape:** 2px raised frame, gray head with 16.5px title and 13px sub, white body.
- **Padding:** 13px body, 5px 7px head.
- **Behavior:** panel actions sit in the head; long panels do not nest.

### Inputs / Fields
- **Style:** white sunken field, 2px bevel, 31px height, 15px Frickbears text.
- **Focus:** 1px dotted black inner outline and a pale `#ffffef` fill.
- **Disabled:** gray fill, gray text, flat border.

### Navigation
- **Style:** white sunken list box inside the gray sidebar; small uppercase section labels; 14.5px rows with 17px icons.
- **Active:** navy fill, white text, white count pill. The mobile rail scrolls horizontally.

### Collection Tile
- **Shape:** 2px raised gray square tile, `1/1` aspect ratio, no name plate — the pixel art fills the tile edge to edge.
- **States:** owned = full-colour art + white check badge (top-left); locked = grayscale silhouette + black lock badge (top-left); new-in-2.2.1 = small red `!` badge (bottom-right); focused = 2px gold (`#ffe9a3`) outer outline (2px offset).
- **Affordance:** a square info button floats top-right, hidden until hover/focus (always shown on touch).
- **Context:** the tile wall sits on the dark violet glitch-texture field; the page's description strip above it is a white sunken pane that follows the hovered tile.

### Window Chrome
- **Title bar:** 30px gray strip with [X] at the left, bear icon, bold 14.5px file title, and a `?` action at the right.
- **Toolbar:** file tabs and Upload/Download actions below the title bar.
- **Status bar:** sticky 3-cell bar at the bottom reporting file, bytes and dirty state.

## Do's and Don'ts

### Do:
- **Do** keep every surface square and beveled; use 1–2px borders, never radius.
- **Do** reserve navy for selection, ownership and the primary action.
- **Do** set running copy in Tahoma at 13.5px or larger and chrome/names in Frickbears at 12px or larger.
- **Do** let game art carry saturation; gray is the default for all chrome.
- **Do** use the dark violet wall only inside collection pages, with light-gray tiles on top.
- **Do** show a check for owned and a lock for locked in the same corner of each tile.
- **Do** keep the description strip white and fully readable; it is a working pane, not decoration.

### Don't:
- **Don't** add rounded corners, soft shadows, blur, glass or gradient text.
- **Don't** use navy as a background wash or decorative accent.
- **Don't** put paragraphs in the Frickbears face or set text below 12px.
- **Don't** use the dark gallery wall for forms, settings, raw JSON or the welcome screen.
- **Don't** add per-tile controls beyond the ownership toggle, lock/check badge and one info affordance.
- **Don't** let a collection tile show a truncated ID, price or second description; the tile holds art only, and the name/description live in the aria-label and the notes strip.
- **Don't** invent a second visual world for the welcome page or modals; they are part of the same application window.
