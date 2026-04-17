# AutoLISP Reference — Automatic_wall_v01.lsp

This document describes the architecture, design patterns, execution flow, and function reference for the WallForge AutoLISP source file. An interactive HTML version of the function reference is also available 
[here](https://htmlpreview.github.io/?https://github.com/eva-molina/WallForge/blob/wallforge/04_docs/Automatic_wall_flow.html).

---

## Design principles

**Immutable context pattern**
All state is carried in a single association list called `ctx`. Every function receives `ctx` as its first argument and returns an updated copy — no global variables are used for runtime state. This makes the data flow explicit and each function independently testable.

```lisp
;; ctx is a flat association list
(setq ctx (list
  (cons 'doc        doc)        ; AutoCAD document object
  (cons 'wallIndex  0)          ; current wall counter
  (cons 'parts      nil)        ; calculated material parts
  ;; ... ~30 keys total
))

;; Every function follows this pattern
(defun wall-create-text (ctx / text insPt)
  ;; read from ctx
  (setq text (text-build-full ctx))
  ;; write back to ctx
  (setq ctx (ctx-insert-text ctx insPt text))
  ctx   ; always return updated ctx
)
```

**Separation of pure logic and side effects**
Sections 6, 7, and 8 contain only pure functions — no AutoCAD calls, no file I/O. All AutoCAD interaction is isolated in Sections 3, 9, 10, 11, and 12. This makes the material calculation and geometry processing logic independently verifiable.

**Layered sections**
The file is divided into 13 numbered sections, each with a clear responsibility. Higher sections orchestrate lower ones; lower sections never call upward.

---

## Execution flow

```
c:WAND
 │
 ├── wall-init
 │     open both CSV files, build ctx with all keys initialized to nil/0
 │
 ├── wall-read-titleblock
 │     read 02_plankopf_export.csv → wallTBRows + plotTBRows in ctx
 │
 ├── wall-process-all
 │     read headers from 01_wand_export.csv
 │     foreach CSV row:
 │       │
 │       └── wall-process-row
 │             ├── ctx-reset-wall          clear per-wall state
 │             ├── wall-insert-blocks      insert + configure all blocks
 │             ├── wall-materials          calculate material quantities
 │             ├── ctx-apply-dt-materials  write materials to DT block attributes
 │             ├── wall-create-text        generate MText annotation
 │             ├── wall-create-layouts     create WAND layout + viewports
 │             ├── drucklayout-create-layouts  create DL layouts (if any)
 │             └── ctx-apply-annotative-scale  assign annotative scale to attributes
 │
 └── wall-export-pdfs
       collect layouts → build DSD file → _.-PUBLISH → cleanup
```

### wall-insert-blocks detail

```
wall-insert-blocks
 ├── wall-insert-fixed-blocks
 │     foreach fixedBlocks: wall-insert-one-block
 │       └── ctx-insert-and-configure
 │             ├── ctx-insert-block        vla-InsertBlock
 │             ├── ctx-apply-props         write CSV values to dynamic params
 │             ├── ctx-apply-dim-visibility move zero-value dimension labels
 │             └── ctx-apply-frames        write LR_NR attribute text
 │
 ├── wall-insert-sideView
 │     if SB_ID ∈ {1,2,3}: insert BLK_WAND_AN_2
 │
 └── wall-insert-dependent-blocks
       based on BESP_ID and BESP_MAT_V/H:
       insert BLK_WAND_DT_G/K_V/H and BLK_WAND_DL_G/K_V/H
```

### wall-materials detail

```
wall-materials
 ├── ctx-build-wall-data      normalize CSV row → typed association list
 ├── calc-wall-materials      calculate all 12 component parts
 ├── piece-add-material-info  enrich each part with materialDB data
 ├── split-piece-if-needed    2D split for sheet materials that exceed stock size
 │     └── choose-best-orientation  optimize rotation before splitting
 └── group-pieces             aggregate identical parts into counted groups
```

### wall-create-layouts detail

```
wall-create-layouts
 ├── create-layout             copy A1 template → WAND_001, WAND_002...
 ├── create-viewports
 │     foreach vpConfig entry:
 │       └── ctx-create-viewport
 │             ├── ctx-create-viewport-entity  vla-AddPViewport
 │             ├── ctx-focus-viewport          ZOOM Object
 │             ├── ctx-compute-viewport-scale  auto-scale from wall dimensions
 │             └── ctx-apply-viewport-scale    ZOOM scale + CANNOSCALE
 ├── wall-create-text-viewport  separate viewport for the MText annotation
 └── wall-fill-titleblock       find BLK_LAYOUT_A1 → setBlockAttributes
```

---

## Context (ctx) key reference

| Key | Type | Set by | Description |
|-----|------|--------|-------------|
| `doc` | VLA object | `wall-init` | Active AutoCAD document |
| `modelSpace` | VLA object | `wall-init` | Model space collection |
| `dataFile` | file handle | `wall-init` | Open handle to wall data CSV |
| `titleBlockFile` | file handle | `wall-init` | Open handle to titleblock CSV |
| `wallIndex` | integer | `wall-process-all` | Current wall row counter (0-based) |
| `designplotIndex` | integer | `drucklayout-create-layouts` | Current DL layout counter (0-based) |
| `x` | real | `wall-process-all` | X insertion origin for current wall (increments by 70000) |
| `y` | real | `wall-process-all` | Y insertion origin (reset to 0 each wall) |
| `insertX` | real | *(reserved)* | — |
| `insertY` | real | `wall-start-insert` | Current Y cursor for block stacking |
| `dataheaders` | list | `wall-process-all` | CSV column names from first row |
| `currentdataRow` | list | `wall-process-all` | Current CSV row as list of strings |
| `tbheaders` | list | `wall-read-titleblock` | Titleblock CSV column names |
| `wallTBRows` | list of assoc lists | `wall-read-titleblock` | All `PLAN_TYP=WAND` rows |
| `plotTBRows` | list of assoc lists | `wall-read-titleblock` | All `PLAN_TYP=DRUCKLAYOUT` rows |
| `wallData` | assoc list | `ctx-build-wall-data` | Typed key→value map for current wall |
| `parts` | list | `wall-materials` | Raw calculated parts with dimensions |
| `partsGrouped` | list | `wall-materials` | Parts aggregated by material+dimensions |
| `wallHeight` | real | `wall-process-row` | `WAND_HOEHE` parsed from CSV |
| `wallMeta` | assoc list | `ctx-extract-wall-meta` | `position` and `title` for current wall |
| `currentBlock` | VLA object | `wall-insert-one-block` | Last inserted block |
| `insertedBlocks` | list | `ctx-add-inserted-block` | All blocks inserted for current wall |
| `dlBlocks` | list | `wall-insert-one-block` | Subset of blocks matching `*DL*` |
| `currentDLBlock` | VLA object | `drucklayout-create-layouts` | DL block being processed |
| `currentLayout` | VLA layout | `create-layout` / `dl-create-layout` | Active paper space layout |
| `currentVpScale` | string | `ctx-compute-viewport-scale` | Scale in XP format e.g. `"1/20XP"` |
| `wallScale` | string | `ctx-compute-viewport-scale` | Scale derived from main view geometry |
| `titleScale` | string | `ctx-compute-viewport-scale` | Scale in `"1:20"` format for titleblock |
| `lastViewport` | VLA object | `ctx-create-viewport-entity` | Most recently created viewport |
| `lastText` | VLA object | `ctx-insert-text` | Most recently inserted MText object |
| `dlLayouts` | list | `ctx-add-dl-layout` | All DL layout objects created |
| `designplotMaterials` | — | *(reserved)* | — |

---

## Section reference

### § 1 — Initialization

**`wall-init`** — Opens both CSV files via `getfiled`, creates the AutoCAD document and model space objects, and builds the initial `ctx` with all keys set to their zero/nil state.

---

### § 2 — Configuration

Global variables that define the block library contract and viewport layout.

| Variable | Type | Description |
|----------|------|-------------|
| `fixedBlocks` | list | Block names always inserted: GR, AN_UK, SC, AN_1 |
| `lrBlocks` | list | Blocks that receive the `LR_NR` annotative attribute |
| `dtBlocks` | list | Blocks that receive material attributes from `parts` |
| `materialDB` | assoc list | Material definitions keyed by material ID |
| `vpConfig` | list | Viewport position and size for each block name in paper space |
| `textVpConfig` | list | Viewport config for the MText annotation |
| `designplotVpConfig` | list | Viewport config for DL layouts |
| `dp-text-VpConfig` | list | Text viewport config for DL layouts |

**`besp-offset (bespID)`** — Returns the cladding thickness offset in mm for a given `BESP_ID`. Used in dimension calculations throughout Sections 6 and 10.

---

### § 3 — Context API

Low-level infrastructure. No business logic.

**3.1 Context manipulation**

**`update-ctx (ctx key val)`** — Returns a new `ctx` with the value for `key` replaced. Built on `subst` — the original list is not modified.

**3.2 AutoCAD primitives**

| Function | Description |
|----------|-------------|
| `makePoint (x y z)` | Creates a `vlax-3d-point` from coordinates |
| `ctx-cmd (args)` | Executes a command list with `CMDECHO=0` |
| `ctx-has-attribute (blk tag)` | Returns T if block has an attribute with the given tag |
| `set-attr (blk tag value)` | Writes a string value to a named attribute |
| `setDyn (obj tag val)` | Writes a value to a dynamic block property by name |
| `setDynMove (obj paramName value)` | Writes a value to a dynamic block movement parameter via `vlax-put` — used for parameters that `setDyn` cannot reach |

**3.3 Block operations**

| Function | Description |
|----------|-------------|
| `ctx-insert-block (ctx name x y z)` | Inserts a block reference if it exists in the drawing |
| `ctx-insert-and-configure (ctx name x y)` | Inserts a block and applies all properties: dynamic params, dim visibility, frame text, DT materials |
| `ctx-apply-props (ctx obj)` | Iterates `dataheaders` and writes each CSV value to the matching dynamic parameter. Applies `mapCsvValue` remapping rules before writing |
| `ctx-apply-dim-visibility (ctx obj)` | Moves dimension label parameters to position `0.0` (hidden behind wipeout) when their controlling dimension value is zero |
| `ctx-apply-frames (blk ctx)` | Writes the `LR_NR` attribute text to blocks in `lrBlocks` |
| `ctx-format-frames-text (ctx)` | Calculates the ladder frame spacing text from `BREITE_UK` |
| `ctx-apply-dt-materials (ctx)` | Reads `MATDB-NAME` from each part and writes it to the matching attribute in `dtBlocks` |
| `ctx-add-inserted-block (ctx obj)` | Prepends a block object to `insertedBlocks` in ctx |
| `ctx-find-block (ctx name)` | Finds an inserted block by name within X tolerance of the current wall origin |

**3.4 Viewport primitives**

| Function | Description |
|----------|-------------|
| `ctx-create-viewport (ctx lay target px py w h)` | Full viewport pipeline: create entity → focus → compute scale → apply scale |
| `ctx-create-viewport-entity (ctx lay px py w h)` | Creates a paper space viewport with `vla-AddPViewport`, places it on layer Defpoints |
| `ctx-focus-viewport (ctx vp target)` | Enters the viewport and zooms to the target block entity |
| `ctx-compute-viewport-scale (ctx target w h)` | Calculates the appropriate annotation scale. For `BLK_WAND_GR`: derives scale from both plan width and wall height and takes the larger. For `*DT*` blocks: fixed `1/2XP`. Otherwise: inherits `wallScale` |
| `ctx-apply-viewport-scale (ctx vp)` | Applies the scale via `ZOOM`, sets `CANNOSCALE`, locks the viewport |
| `ctx-apply-annotative-scale (ctx)` | Assigns the wall's annotation scale to the `LR_NR` attribute in `lrBlocks` using `_OBJECTSCALE` |

---

### § 4 — Data Access

**`split (str sep)`** — Splits a string by separator, returns a list. Used to parse CSV lines.

**`parse-value (v)`** — Converts a string to a number via `distof` if possible, otherwise returns the string as-is. Returns `nil` for empty strings.

**`getCtxVal (ctx tag)`** — Looks up a field by name in `currentdataRow` using `dataheaders` as the index. Case-insensitive. Returns `nil` for missing or empty values.

**`getCtxVal! (ctx tag)`** — Same as `getCtxVal` but prints a warning if the value is missing.

**`getCtxValParsed (ctx tag)`** — `getCtxVal` followed by `parse-value`.

**`wall-read-titleblock (ctx)`** — Reads `02_plankopf_export.csv` line by line, builds each row as an association list with uppercased keys, and routes rows to `wallTBRows` or `plotTBRows` based on `PLAN_TYP`.

---

### § 5 — Processing Pipeline

High-level orchestration only — no business logic, no AutoCAD calls.

**`wall-process-all (ctx)`** — Reads the CSV header row, then iterates data rows. After each wall: advances `x` by 70000, resets `y` to 0, increments `wallIndex`.

**`ctx-reset-wall (ctx)`** — Clears `dlBlocks`, `insertedBlocks`, `currentBlock`, and `lastViewport` at the start of each wall row.

**`wall-process-row (ctx)`** — The per-wall pipeline orchestrator. Calls all processing steps in sequence.

---

### § 6 — Domain Logic

Pure functions only. No AutoCAD calls.

**6.1 Data construction**

**`ctx-build-wall-data (ctx)`** — Converts `currentdataRow` into a typed association list keyed by symbols. Normalizes floats to integers.

**6.2 Material computation**

**`wall-materials (ctx)`** — Orchestrates the full material pipeline: build wall data → calculate parts → enrich with DB info → split oversized pieces → group identical pieces.

**`calc-wall-materials (wall)`** — Calls all 12 component calculation functions and removes nil results.

**6.3 Component calculations**

Each function takes `wall` (the typed association list) and returns a `part` association list or `nil`.

| Function | Part name | Key inputs |
|----------|-----------|------------|
| `calc-ladder-frame` | `LADDER_FRAME` | `UK_ID`, `TIEFE_UK`, `HOEHE_UK` |
| `calc-top-frame` | `TOP_FRAME` | `TIEFE_UK`, `AR_HOEHE` |
| `calc-wisa-strips` | `WISA_STRIP` | `BREITE_UK`, `HOEHE_UK`, `AR_HOEHE`, `BESP_ID`, `DC_VH` |
| `calc-base-plates` | `BASE_PLATE` | `TIEFE_UK` → selects 300 or 400 mm plate |
| `calc-wood-slats` | `WOOD_SLAT` | `BREITE_UK` |
| `calc-cladding-front` | `CLADDING_FRONT` | `BREITE_UK`, `WAND_HOEHE`, `DC_DICKE`, `BESP_ID`, `BESP_MAT_V` |
| `calc-cladding-back` | `CLADDING_BACK` | same + `BESP_MAT_H`, only for BESP_ID 3/4/5 |
| `calc-side-panel-left` | `SIDE_PANEL_LEFT` | delegates to `calc-side-panel` with `'LEFT` |
| `calc-side-panel-right` | `SIDE_PANEL_RIGHT` | delegates to `calc-side-panel` with `'RIGHT` |
| `calc-top-panel` | `TOP_PANEL` | `DC_VH`, `BREITE_UK`, `TIEFE_UK`, `BESP_ID`, `DC_MAT` |
| `calc-baseboard-front` | `BASEBOARD_FRONT` | delegates to `calc-baseboard` with `'FRONT` |
| `calc-baseboard-back` | `BASEBOARD_BACK` | delegates to `calc-baseboard` with `'BACK` |

**6.4 Calculation helpers**

**`w (wall key)`** — Safe accessor for wall data. Prints an error if the key is missing.

**`make-part (name material count dimX dimY)`** — Constructs a part association list. Only includes `dimX`/`dimY` if non-nil.

**`calc-number-of-frames (wall)`** — `1 + floor(BREITE_UK / 1000)`.

**`besp-offset (bespID)`** — Cladding thickness offset in mm: 18 / 35 / 36 / 70 / 53 for types 1–5.

---

### § 7 — Material System

**`mat-get (piece)`** — Extracts the material key from a part, normalizing strings and symbols to a symbol for lookup.

**`material-lookup (matKey)`** — Looks up a material in `materialDB` by key. Returns the property list or `nil`.

**`piece-add-material-info (piece)`** — Appends the `materialDB` entry to a part if found. This adds `MATDB-NAME`, `MATDB-TYP`, `MATDB-LENGTH`, `MATDB-WIDTH`, `ROTATE`, and `THICK` to the part.

---

### § 8 — Geometry Processing

Pure functions for splitting sheet materials and grouping identical parts.

**`split-piece-if-needed (piece)`** — Entry point. Only processes parts of type `SIDE_PANEL_LEFT/RIGHT`, `TOP_PANEL`, `BASEBOARD_FRONT/BACK`. For eligible parts: choose orientation → check if fits → split if needed.

**`choose-best-orientation (piece px py mx my canRotate)`** — Estimates piece count for both orientations and returns the piece (possibly rotated) that yields fewer cuts. Only rotates if `ROTATE=T` in the material definition.

**`piece-split-2d (piece mx my)`** — Splits first in X, then splits each X-piece in Y. Returns a flat list of pieces.

**`piece-split-x / piece-split-y`** — Split a piece along one axis into full-size pieces plus remainder.

**`group-pieces (pieces)`** — Aggregates pieces with identical material, color, thickness, and normalized dimensions into counted groups. Normalizes dimensions before grouping if rotation is allowed (always stores larger dimension in dimX).

**`int-ceil (a b)`** — Integer ceiling division: `floor((a - 1) / b) + 1`.

---

### § 9 — Drawing Generation

**9.1 Block insertion**

**`wall-insert-blocks`** — Orchestrates: fixed blocks → side view → dependent blocks.

**`wall-insert-one-block (ctx blockName)`** — Inserts one block, registers it in `insertedBlocks`, tracks DL blocks in `dlBlocks`, advances `insertY` cursor by 10000.

**`wall-get-side-block (ctx)`** — Returns `"BLK_WAND_AN_2"` if `SB_ID` ∈ {1, 2, 3}, otherwise `nil`.

**`wall-get-dependent-blocks (ctx)`** — Returns the list of DT and DL block names based on `BESP_ID`, `BESP_MAT_V`, and `BESP_MAT_H`. DL blocks are only included if the material matches `DD_*`.

**9.2 Block selection logic**

**`valid-mat (v)`** — Returns T if the value is a string starting with `DD_`.

**`wall-is-dl-block (blockName)`** — Returns T if the block name matches `*DL*`.

**9.3 Property application**

**`ctx-apply-props (ctx obj)`** — Iterates all CSV headers. For each value: applies `mapCsvValue` remapping rules first, then writes numeric or string values to dynamic block properties via `setDyn`.

**`mapCsvValue (tag val)`** — Special remapping rules:
- `DC_VH`: maps `"0"` → `0.0`, `"1"` → `18.0`
- `SL_DICKE_V`: when `"0"`, redirects to `SL_DICKE_V1` with value `0.0`

---

### § 10 — Text Generation

**`wall-create-text (ctx)`** — Builds the full annotation text and inserts it as MText at position `(x, -5000, 0)` using the `Standard` (non-annotative) text style.

**`text-build-full (ctx)`** — Assembles four text blocks: header (position + title), material list, description, and dimensions.

**`text-build-materials (partsGrouped)`** — Formats each grouped part as `N Stk. MaterialName, [extras] B×H mm`.

**`text-build-description (parts)`** — Builds a prose description of the wall construction listing each present component (cladding, side panels, baseboards, top panel).

**`text-build-dimensions (wall)`** — Formats total dimensions as `B × T × H mm` including side panel thickness offsets.

**`ctx-extract-wall-meta (ctx)`** — Reads `POSITION_NR` and `PLAN_TITEL` from the matching `wallTBRows` entry and stores them in `wallMeta`.

---

### § 11 — Layout Management

**11.1 WAND layouts**

**`create-layout (ctx)`** — Copies the `A1` template layout, names it `WAND_001`, `WAND_002`... (zero-padded), moves it to the end of the tab order, and activates it.

**`create-viewports-from-blocks (ctx)`** — Iterates `vpConfig`. For each entry, finds the matching inserted block and creates a viewport at the configured position and size.

**`wall-fill-titleblock (ctx)`** — Finds `BLK_LAYOUT_A1` in the current layout and writes all attributes from the matching `wallTBRows` entry. Also writes `titleScale` to the `MASSSTAB` attribute.

**`ctx-create-text-viewport (ctx)`** — Creates a separate viewport for the MText annotation at `textVpConfig` position, focused and locked at `1:1`.

**11.2 Layout utilities**

**`findBlockInLayout (lay blkName)`** — Iterates the layout's block table record to find a block reference by effective name.

**`setBlockAttributes (blk attrList)`** — Writes values to block attributes by matching tag names (case-insensitive).

**11.3 Drucklayout (DL) layouts**

Processes each DL block in reverse insertion order (to match the natural WAND/DL sequence).

**`drucklayout-create-layouts (ctx)`** — For each block in `dlBlocks`: create text → create A3 layout → create viewport → create text viewport → fill titleblock → increment `designplotIndex`.

**`dl-create-text (ctx blkObj)`** — Builds and inserts the DL annotation MText below the model space blocks.

**`designplot-text-build-full (ctx blk)`** — Builds the DL annotation: material name, visible area dimensions (`vX × vY`), print area dimensions (`cX × cY`), quantity. Appends `", umlaufend Gummilippe"` for `*_K_*` blocks.

**`designplot-text-build-dimensions (ctx blk)`** — Calculates visible and print dimensions from wall data. Adds bleed offset: 300/250 for getackert (`*_G_*`), 40/40 for Kederrahmen (`*_K_*`).

**`dl-get-dimensions (wall)`** — Returns `[BREITE_UK, WAND_HOEHE - DC_DICKE]` as the base visible area.

---

### § 12 — PDF Export

**`wall-export-pdfs (ctx)`** — Orchestrates: collect layouts → build DSD → publish → cleanup.

**`pdf-get-layouts (ctx)`** — Collects all non-model layouts sorted by tab order, excludes `A1` and `A3` templates, and enriches each layout name with a computed PDF filename.

**`pdf-build-pdf-name (ctx layName)`** — Builds the PDF filename from titleblock CSV data:
- Selects `wallTBRows` or `plotTBRows` based on `WAND_*` / `DL_*` prefix
- Derives 0-based row index from the trailing number in the layout name
- Assembles: `YYMMDD_Pos. XX_Plan Title_Project Nr`
- Sanitizes the result for Windows filenames

**`pdf-reformat-date (datum)`** — Converts `DD.MM.YYYY` → `YYMMDD` by splitting on `.` and reordering.

**`pdf-write-dsd (layouts dsdPath)`** — Writes the DSD file. Each layout becomes a `[DWF6Sheet:pdfName]` section with `Layout=layoutName` — AutoCAD uses the sheet name as the PDF filename and the Layout field to find the drawing content.

**`pdf-publish-dsd (dsdPath)`** — Sets `BACKGROUNDPLOT=0` for synchronous execution, calls `_.-PUBLISH`. The user confirms the DSD file in the dialog — one click required.

**`pdf-cleanup-dsd (dsdPath)`** — Deletes the temporary DSD file after publishing.

---

### § 13 — Entry Point

**`c:WAND`** — The user-facing AutoCAD command. Calls the four top-level functions in sequence, then closes both file handles.

```lisp
(defun c:WAND (/ ctx)
  (setq ctx (wall-init))
  (setq ctx (wall-read-titleblock ctx))
  (setq ctx (wall-process-all ctx))
  (setq ctx (wall-export-pdfs ctx))
  (if (cdr (assoc 'dataFile ctx))
    (close (cdr (assoc 'dataFile ctx))))
  (if (cdr (assoc 'titleBlockFile ctx))
    (close (cdr (assoc 'titleBlockFile ctx))))
  (princ)
)
```

---

## Adapting to a different block library

The block library contract is defined entirely in **Section 2**. To use WallForge with a different set of blocks:

1. Update `fixedBlocks` with the names of blocks that are always inserted
2. Update `lrBlocks` with blocks that have an annotative frame count attribute
3. Update `dtBlocks` with blocks that receive material name attributes
4. Update `vpConfig` with the paper space position and size for each block
5. Update `materialDB` if different materials or stock sizes apply
6. Review `mapCsvValue` in Section 9.3 if any CSV fields need remapping for the new blocks

The Drucklayout subsystem (Section 11.3) can be disabled by removing the `drucklayout-create-layouts` call from `wall-process-row` in Section 5.
