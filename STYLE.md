# Schematic Style Guide

Conventions for KiCad schematic capture. Scope: schematic only — not layout, footprints, or symbol library.

## Page

- Paper: A4 (210 × 297 mm).
- One functional block per sheet. Split by function, not by count. If a block outgrows a sheet, promote it to a hierarchical sub-sheet rather than shrinking spacing.
- Leave breathing room around groups; do not pack to the margins.

## Grid & Spacing

- Default grid: 50 mil (1.27 mm).
- Wire segments: increments of **2 grid points (100 mil / 2.54 mm)**. Half-grid (1.27 mm) only for short stubs into pin pitch that cannot be reached otherwise.
- Symbol origins snap to 2.54 mm grid.
- Prefer orthogonal routing; no diagonal wires.
- Keep parallel wires spaced by at least 2.54 mm.

## Net Labels

- **All labels ALL_CAPS.**
- Words separated by `_` (e.g. `EN_UVLO`, `FDCAN1_RX`).
- Single-word nets stay un-suffixed (`VIN`, `VREG`).
- `+` / `-` allowed as suffix for sense lines and differential pairs (`ISENSE+`, `CAN_H`/`CAN_L` style is also fine; pick one per project).
- Numeric instance suffixes attach without underscore when part of a peripheral name (`FDCAN1`, `USART2`); domain numbers use underscore (`FMU1_ISENSE`).
- **Domain prefix `<DOMAIN>_<SIGNAL>` only when ambiguity exists** (multiple instances of same subsystem, cross-domain signals). Do not prefix every label.
- Label kinds:
  - **Local label** — single sheet, short scope.
  - **Hierarchical label** — sheet boundary pin. Direction set explicitly (input/output/bidirectional/passive); no bidirectional unless truly bidirectional.
  - **Global label** — cross-sheet nets not routed through hierarchy. Use sparingly; prefer hierarchical when the topology is known.
- Power symbols: `+<RAIL>` for positive rails (`+3V3`, `+5V`, `+12V`), `GND` for ground. One canonical name per rail per project.

## Text & Annotations

- Default text size: 1.27 mm (matches grid).
- Place a short label at the **top-left of each functional group** naming the block (e.g. `SMPS Regulator`, `Voltage/Current Sense`, `Enable Override`).
- Inline parameter notes near the relevant components when they encode design intent (e.g. `fSW = 400 kHz`, `L = 15 µH`, `VOUT = 5 V`). Keep to short multi-line text, not paragraphs.
- Optional bounding rectangle (`stroke width 0`, `fill none`) around a functional group when visual separation helps; align edges to 2.54 mm grid.

## Title Block

- **Title** and **revision** filled on every sheet. Date and company optional.
- Sheet title matches the functional block name used in the parent sheet.

## Hierarchy

- Root sheet contains only top-level sheet symbols + system-level interconnect (labels, power, connectors that span domains).
- **Max nesting depth: 2 levels.** Use a *grouping sheet* (a sheet whose body is mostly sub-sheets) when several related blocks belong together (e.g. multiple regulator variants under one `regulators` sheet).
- Sheet file name = functional domain, lowercase, underscored (`regulator_highpower.kicad_sch`). Sheet display name may be human-readable.
- Hierarchical pins listed in a stable order: power → inputs → outputs → status/feedback.

## Connectivity Details

- **Junctions** placed explicitly at every T and 4-way wire intersection.
- **No-connect flags** on every intentionally unconnected pin (ERC-clean policy). Use sparingly — only where the pin is truly unused.
- **No buses.** Multi-signal groups route as parallel wires with individually named labels.
- Net ties only when electrically required (e.g. analog/digital ground stitch); document with adjacent text.

## Anti-patterns

- Wires not on the 2.54 mm grid.
- Mixed-case or hyphenated label names.
- Hidden cross-sheet connections via global labels when a hierarchical pin would express the topology.
- Dense pages with no group titles or visual separation.
- Long uninterrupted wire runs across a sheet; prefer labels.
