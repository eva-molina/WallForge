# Excel Schema — WAENDE_SCHEMA_V01.xlsm

This document describes the structure of the Excel workbook, the purpose of each sheet, the field definitions, the validation logic enforced by VBA macros, and the CSV export format consumed by the AutoCAD LSP.

---

## Overview

The workbook acts as a guided form for wall specification. It has two functional sheets where the user enters data (`WAND_DATA` and `PLANKOPF`) and seven reference sheets that drive validation and dropdown lists. A VBA macro exports both functional sheets as semicolon-separated CSV files.

```
WAND_DATA       ← one row per wall, user input
PLANKOPF        ← one row per layout, auto-generated + user input
─────────────────────────────────────────────────────────────────
UK_TYP          reference: frame types and structural dimensions
BESP_TYP        reference: cladding types and WISA offsets
BESP_MAT        reference: valid cladding materials
SB_TYPEN        reference: side panel configurations
SB_MAT          reference: valid side panel materials
SL_MAT          reference: valid baseboard materials
DC_MAT          reference: valid top panel materials
```

---

## Sheet: WAND_DATA

One row per wall. Columns are semicolon-exported to `01_wand_export.csv`.

### Field reference

| Col | Field | Type | Description |
|-----|-------|------|-------------|
| A | `UK_ID` | string | Frame type ID — must match a value in `UK_TYP.A`. Triggers auto-fill of `TIEFE_UK` and `HOEHE_UK` |
| B | `BREITE_UK` | integer (mm) | Width of the substructure |
| C | `WAND_HOEHE` | integer (mm) | Total wall height |
| D | `TIEFE_UK` | integer (mm) | Depth of substructure — **auto-filled** from `UK_TYP` when `UK_ID` is set |
| E | `HOEHE_UK` | integer (mm) | Height of substructure frame — **auto-filled** from `UK_TYP` when `UK_ID` is set |
| F | `AR_HOEHE` | integer (mm) | Height of top frame (Aufsatzrahmen) — **calculated by formula**, editable only when `UK_ID = 2000` |
| G | `BESP_ID` | integer (1–5) | Cladding configuration type — see `BESP_TYP`. Controls which side and baseboard fields are active |
| H | `SB_ID` | integer (0–3) | Side panel configuration — see `SB_TYPEN`. Controls `SB_DICKE_L` and `SB_DICKE_R` |
| I | `SB_DICKE_L` | integer (mm) | Left side panel thickness — locked to 0 if `SB_ID` is 0 or 2 |
| J | `SB_DICKE_R` | integer (mm) | Right side panel thickness — locked to 0 if `SB_ID` is 0 or 1 |
| K | `SL_DICKE_V` | integer (mm) | Front baseboard thickness — locked to 0 for certain `BESP_ID` values |
| L | `SL_DICKE_H` | integer (mm) | Rear baseboard thickness — locked to 0 for certain `BESP_ID` values |
| M | `DC_VH` | integer (0/1) | Top panel present: 0 = no, 1 = yes. Controls `DC_DICKE` |
| N | `DC_DICKE` | integer (mm) | Top panel thickness — locked to 0 if `DC_VH = 0` |
| O | `WISA_OBEN` | integer (mm) | WISA strip offset at top — **auto-calculated** from `BESP_ID` and `DC_VH` |
| P | `BESP_MAT_V` | string | Front cladding material — must match `BESP_MAT`. Triggers Drucklayout row if `DD_*` |
| Q | `BESP_MAT_H` | string | Rear cladding material — must match `BESP_MAT`. Only active for `BESP_ID` 3, 4, 5 |
| R | `SB_L_MAT` | string | Left side panel material — only active if `SB_DICKE_L ≠ 0` |
| S | `SB_L_FARBE` | string | Left side panel color |
| T | `SB_R_MAT` | string | Right side panel material — only active if `SB_DICKE_R ≠ 0` |
| U | `SB_R_FARBE` | string | Right side panel color |
| V | `SL_V_MAT` | string | Front baseboard material — only active if `SL_DICKE_V ≠ 0` |
| W | `SL_V_FARBE` | string | Front baseboard color |
| X | `SL_H_MAT` | string | Rear baseboard material — only active if `SL_DICKE_H ≠ 0` |
| Y | `SL_H_FARBE` | string | Rear baseboard color |
| Z | `DC_MAT` | string | Top panel material — only active if `DC_VH = 1` |
| AA | `DC_FARBE` | string | Top panel color |

### AR_HOEHE formula

`AR_HOEHE` is calculated automatically using an XLOOKUP formula that derives the available height for the top frame from the total wall height minus the substructure height, top panel thickness, and cladding offsets defined in `BESP_TYP`:

```
= MAX(0, MIN(1500, WAND_HOEHE - HOEHE_UK - DC_DICKE
    - INDEX(XLOOKUP(BESP_ID, BESP_TYP!A:A, BESP_TYP!C:D), 1)
    - IF(DC_VH > 0, INDEX(XLOOKUP(BESP_ID, BESP_TYP!A:A, BESP_TYP!C:D), 2), 0)))
```

The result is clamped between 0 and 1500 mm. When `UK_ID = 2000` (custom substructure) the formula is removed and the cell becomes editable.

---

## Sheet: PLANKOPF

One row per layout. Exports to `02_plankopf_export.csv`. Most rows are created automatically by the `UpdatePlankopf` macro — the user only needs to fill in the text fields.

### Field reference

| Col | Field | Type | Description |
|-----|-------|------|-------------|
| A | `PLAN_TYP` | string | `WAND` or `DRUCKLAYOUT` — set automatically by macro |
| B | `PROJEKT_NR` | string | Project number — used in PDF filename |
| C | `PROJEKT_NAME` | string | Project name |
| D | `PROJEKT_ORT` | string | Project location |
| E | `PLAN_TITEL` | string | Drawing title — used in PDF filename |
| F | `POSITION_NR` | string | Position number — used in PDF filename |
| G | `GEZEICHNET_VON` | string | Author initials |
| H | `DATUM_PLAN` | string (DD.MM.YYYY) | Drawing date — used in PDF filename, reformatted to YYMMDD by the LSP |
| K | *(internal)* | integer | Row reference back to `WAND_DATA` — used by macro for synchronization, not exported |

### Row structure

For each wall in `WAND_DATA`, the sheet contains:
- One `WAND` row — titleblock data for the A1 wall layout
- Zero, one, or two `DRUCKLAYOUT` rows — titleblock data for the A3 digital print sheets, created automatically based on whether `BESP_MAT_V` and/or `BESP_MAT_H` are `DD_*` materials

---

## Reference sheets

These sheets are read-only and drive the dropdown validation lists in `WAND_DATA`.

| Sheet | Contents |
|-------|----------|
| `UK_TYP` | Frame type IDs with structural dimensions (`BREITE`, `HÖHE`) — referenced by `UK_ID` auto-fill |
| `BESP_TYP` | Cladding configuration IDs with WISA offset and top panel offset values |
| `BESP_MAT` | Valid cladding material codes (`BLACKBACK`, `WHITEBACK`, `DD_BLACKBACK`, etc.) |
| `SB_TYPEN` | Side panel configuration IDs (0 = none, 1 = left, 2 = right, 3 = both) |
| `SB_MAT` | Valid side panel material codes |
| `SL_MAT` | Valid baseboard material codes |
| `DC_MAT` | Valid top panel material codes |

---

## VBA macro logic

### `Worksheet_Change` — WAND_DATA

Fires on every cell change in `WAND_DATA`. Handles six independent rules:

**UK_ID auto-fill (column A)**
When `UK_ID` is set, looks up the matching row in `UK_TYP` and copies `TIEFE_UK` and `HOEHE_UK` into the current row.

**BESP_ID controls baseboard fields (column G)**
Sets `SL_DICKE_V` and/or `SL_DICKE_H` to 0 and locks them for cladding types where baseboards are not applicable:
- Type 1: locks rear baseboard (`SL_DICKE_H`)
- Type 2 and 4: locks both baseboards
- Type 5: locks rear baseboard

**SB_ID controls side panel thickness (column H)**
Sets and locks `SB_DICKE_L` and/or `SB_DICKE_R` based on side panel configuration:
- 0 (none): locks both
- 1 (left only): locks right
- 2 (right only): locks left
- 3 (both): both editable

**DC_VH controls top panel thickness (column M)**
Locks `DC_DICKE` to 0 when `DC_VH = 0`.

**AR_HOEHE formula management (columns A, C, E, G, N)**
Recalculates the `AR_HOEHE` formula when any of its dependencies change. Removes the formula and unlocks the cell when `UK_ID = 2000`.

**WISA_OBEN auto-calculation (columns G, M)**
Calculates the WISA strip top offset based on cladding type and whether a top panel is present:
- Types 1, 3, 5: `WISA_OBEN = 18`
- Types 2, 4: `WISA_OBEN = DC_VH × 18`

After these rules, calls `UpdateLocks` to refresh cell colors and lock states, then calls the six `Rule_*` subroutines to cascade material field visibility, and finally calls `UpdatePlankopf` to synchronize the `PLANKOPF` sheet.

### `UpdateLocks`

Resets and reapplies the visual lock state (grey background + locked) for columns I through N based on the current values of `SB_ID`, `BESP_ID`, and `DC_VH`. Locked cells show a grey background (`RGB(220, 220, 220)`); editable cells are reset to no fill.

### `Rule_G` through `Rule_N`

Six subroutines that cascade material and color field visibility based on dimension values:

| Rule | Condition | Effect |
|------|-----------|--------|
| `Rule_G` | `BESP_ID` ∈ {3, 4, 5} | Unlocks `BESP_MAT_H` (col Q); otherwise clears and locks |
| `Rule_I` | `SB_DICKE_L ≠ 0` | Unlocks `SB_L_MAT` and `SB_L_FARBE`; otherwise clears and locks |
| `Rule_J` | `SB_DICKE_R ≠ 0` | Unlocks `SB_R_MAT` and `SB_R_FARBE`; otherwise clears and locks |
| `Rule_K` | `SL_DICKE_V ≠ 0` | Unlocks `SL_V_MAT` and `SL_V_FARBE`; otherwise clears and locks |
| `Rule_L` | `SL_DICKE_H ≠ 0` | Unlocks `SL_H_MAT` and `SL_H_FARBE`; otherwise clears and locks |
| `Rule_N` | `DC_DICKE ≠ 0` | Unlocks `DC_MAT` and `DC_FARBE`; otherwise clears and locks |

### `UpdatePlankopf`

Keeps `PLANKOPF` synchronized with `WAND_DATA` in real time. Two triggers:

**Wall creation (column A)**
When `UK_ID` is set in a new row, checks if a `WAND` row already exists in `PLANKOPF` for that `WAND_DATA` row. If not, creates one.

**Drucklayout management (columns P and Q)**
When `BESP_MAT_V` or `BESP_MAT_H` change, counts how many `DD_*` materials are present (0, 1, or 2) and adjusts the number of `DRUCKLAYOUT` rows in `PLANKOPF` to match — inserting rows after the last existing Drucklayout for that wall, or deleting surplus rows from the bottom up.

### `ExportCSV` — Module 1

The main export macro. Validates that both required sheets exist, prompts for a save location, and calls `ExportSheetCSV` for both `WAND_DATA` and `PLANKOPF`. Output files are named `01_wand_export.csv` and `02_plankopf_export.csv` and saved to the chosen folder.

`ExportSheetCSV` writes the sheet content as semicolon-separated text using `.Text` (not `.Value`) to preserve the formatted display values — this ensures that numbers, dates, and calculated fields are exported exactly as shown in the cell.

---

## CSV output format

Both files use `;` as separator, UTF-8 encoding, and include a header row.

**01_wand_export.csv** — columns A through AA of `WAND_DATA`, data rows only (empty rows excluded by `xlUp` detection).

**02_plankopf_export.csv** — columns A through H of `PLANKOPF` (the internal reference column K is not exported).

The LSP reads both files sequentially: `01_wand_export.csv` drives the main processing loop (one wall per row), and `02_plankopf_export.csv` provides titleblock metadata indexed by layout type and position.
