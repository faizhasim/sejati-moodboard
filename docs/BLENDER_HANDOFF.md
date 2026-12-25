# Milestone 2 Blender Handoff

**Status:** **M1 complete — R2 corrected 2026-12-26** — all three whole-floor Sculta scenes are modelled from the corrected specs (`revision: R2 corrected against designer drawings 2026-12-26`), strictly verified, exported to GLB and previewed. **M2 (Blender Cycles lighting and furniture swap) is pending.** This document is the import and replacement contract for M2; machine-readable values live in `specs/l*.json`, room summaries in `docs/ROOM_SPECS.md`, and assumptions/open questions in `docs/ASSUMPTIONS.md`.

**Reading conventions:** all coordinates and dimensions are millimetres (mm) unless marked `m`; Blender scene units are metres (see *Import, axes & units*). Scene-local origin `(0, 0, 0)` is the plan SW outer corner at that floor's finished floor level (FFL); X = east, Y = north, Z = up. World FFL elevations are L1 `0 mm`, L2 `+3400 mm`, L3 `+6550 mm`. `Pending M2` and status `Open` mark values deliberately chosen in M2; `TBD for M2` in the replacement map means asset, source and licence are not yet selected (status `Open`). No value needed to import the GLBs is left undecided. **Stairs are omitted on all floors by user decision — there are no stair parts to hide or delete.**

## M1 pre-handoff checklist

Verified 2026-12-26 (R2) per whole-floor scene unit. Every row passed.

| Floor | Spec complete | Assumptions logged | Strict eval | GLB (`--scene`) | Previews | Manifest |
| --- | --- | --- | --- | --- | --- | --- |
| L1 Ground | [x] `specs/l1-ground-floor.json`, 8 rooms, R2 | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] pass; 133/133 `WT=ok`, `NM=0`, `B=0`; 0 failures / 0 `PART_INTERSECTION` | [x] `exports/blender/l1-ground-floor.glb`; 133 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present | [x] row filled below |
| L2 First | [x] `specs/l2-first-floor.json`, 12 rooms, R2 | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] pass; 147/147 `WT=ok`, `NM=0`, `B=0`; 0 failures / 0 `PART_INTERSECTION` | [x] `exports/blender/l2-first-floor.glb`; 147 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present | [x] row filled below |
| L3 Second | [x] `specs/l3-second-floor.json`, 11 rooms, R2 | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] pass; 100/100 `WT=ok`, `NM=0`, `B=0`; 0 failures / 0 `PART_INTERSECTION` | [x] `exports/blender/l3-second-floor.glb`; 100 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present | [x] row filled below |

### M1 verification snapshot (R2)

- Strict `sculta eval --strict --critique --scene --json` passed for L1/L2/L3 (0 failures, 0 `PART_INTERSECTION`, watertight `WT=ok`, `NM=0`). `sculta inspect --json` exit 0 for all three GLBs.
- Spec/object coverage: all 44 placeholder IDs, 86 anchor IDs, 26 millwork IDs and 30 opening IDs (L1 12, L2 12, L3 6) from `specs/l*.json` exist in the corresponding model and GLB. No leading-`_` scratch parts; no `.001` duplicate names; no identical/duplicate bounding-box pairs within a GLB.
- Cross-floor naming: `LIGHT_ANCHOR_Stairs_Downlight_01` and `LIGHT_ANCHOR_Stairs_Downlight_02` exist in both L1 and L3 (84 unique anchor IDs across 86 anchor instances; each GLB is internally unique). No other name collisions exist across the three floors. If all floors are imported into one Blender file, prefix the L3 stair markers with `L3_` (or accept Blender's `.001` suffix on those two objects).
- R2 opening removals: L1 `open_L1_Living_Kitchen_Opening`, `open_L1_Stair_Opening`; L2 `open_L2_WIWJunior_Opening`, `open_L2_FamilyHall_Stair_Opening`; L3 `open_L3_WIWMaster_Slider`, `open_L3_WIWMaster_Window_N`. L2 now has **12** openings (not 14). L2 `ac-ledge-west` and L3 `ac-ledge-ne` rooms were removed; L3 `wiw-master` includes the east wing and L3 `ac-ledge-west`/`ac-ledge-central` were added.
- Stair omissions: L1 `stairs` and L2 `stairwell`/L3 `stairs` exist as floor/ceiling/slab rooms; there are no stair flights, treads, landings, handrails or stair bulkheads. L3 GLB Z range is `-150..+3150` mm (no stair flight below FFL; `arch_L3_RCFlatRoof_Slab` is the -150..0 deck slab).
- Lint advisories are `warn` severity only (no errors; strict checks passed); re-run `sculta eval --critique` for the current per-floor warning list.

## Export manifest

Bounds are scene-local (origin = floor SW outer corner at FFL), exact from `sculta inspect` on the GLBs (metres) and `sculta eval` (millimetres).

| Floor | Scene unit | Sculta script | GLB | Parts count | Bounds (X × Y × Z) | GLB size | Preview paths | Exported | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L1 Ground Floor | `ground-floor` (8 rooms) | `models/l1/ground-floor/ground-floor.sculta` | `exports/blender/l1-ground-floor.glb` | 133 = 73 `arch_*` (incl. 9 built-ins) + 12 `open_*` + 17 `furn_PLACEHOLDER_*` + 31 `LIGHT_ANCHOR_*` | mm: X 0..16690, Y 0..6705, Z −40..3400 (size 16690 × 6705 × 3440); m: 16.690 × 6.705 × 3.440 | 141,760 B | `exports/previews/l1-ground-floor.png` (1400×1400 iso), `l1-ground-floor-plan.png` (1500×1500), `l1-ground-floor-eye.png` (1400×933) | 2026-12-26 | M1 complete (R2) — ready for M2 |
| L2 First Floor | `first-floor` (12 rooms) | `models/l2/first-floor/first-floor.sculta` | `exports/blender/l2-first-floor.glb` | 147 = 83 `arch_*` (incl. 12 built-ins) + 12 `open_*` + 18 `furn_PLACEHOLDER_*` + 34 `LIGHT_ANCHOR_*` | mm: X 0..14760, Y 0..6705, Z −40..3150 (size 14760 × 6705 × 3190); m: 14.760 × 6.705 × 3.190 | 139,020 B | `exports/previews/l2-first-floor.png` (1400×1400 iso), `l2-first-floor-plan.png` (1500×1500), `l2-first-floor-eye.png` (1500×1000) | 2026-12-26 | M1 complete (R2) — ready for M2 |
| L3 Second Floor | `second-floor` (11 rooms) | `models/l3/second-floor/second-floor.sculta` | `exports/blender/l3-second-floor.glb` | 100 = 64 `arch_*` (incl. 5 built-ins) + 6 `open_*` + 9 `furn_PLACEHOLDER_*` + 21 `LIGHT_ANCHOR_*` | mm: X 0..14835, Y 0..6705, Z −150..3150 (size 14835 × 6705 × 3300); m: 14.835 × 6.705 × 3.300 | 96,740 B | `exports/previews/l3-second-floor.png` (1400×1400 iso), `l3-second-floor-plan.png` (1500×1500), `l3-second-floor-eye.png` (1400×900) | 2026-12-26 | M1 complete (R2) — ready for M2 |

Notes: L1/L2/L3 model extents are 16690 × 6705, 14760 × 6705, 14835 × 6705 mm. Floor build-up parts (`*_Floor`) sit at Z −40..0 mm below the local FFL; the overhead structural zone is `*_Slab*` at Z +3250..+3400 mm (L1) and +3000..+3150 mm (L2/L3). L3's Z minimum is −150 mm from `arch_L3_RCFlatRoof_Slab` (roof deck slab at FFL z=0 with 500 mm parapets, no roof at z=3000); there is no stair flight.

**Plan preview note:** the `*-plan.png` previews are clean architectural section plans (1500 × 1500): walls, floors, openings, low furniture and roof deck are visible, while tall joinery/furniture above the section cut is omitted for legibility. **Exception:** the L2 clean plan includes a lowered 700 mm-high plan proxy of the 1800 mm `furn_PLACEHOLDER_BunkBed` at the same footprint, so Bedroom 2 does not appear bedless; the GLB/model retain the true 1800 mm height. Iso and eye preview dimensions are unchanged from M1.

## Import, axes & units

1. Open Blender and create or open the M2 scene. Set **Scene Properties → Units**: Unit System `Metric`, Unit Scale `1.0`, Length `Metres`.
2. Import each GLB with **`File → Import → glTF 2.0 (.glb/.gltf)`**, one floor per import: `exports/blender/l1-ground-floor.glb`, `l2-first-floor.glb`, `l3-second-floor.glb`.
3. Sculta models are Z-up in mm; `sculta` GLB export writes metres and converts Z-up to glTF Y-up; Blender's glTF importer converts back to Z-up. Verify orientation (X east/width, Y north/depth, Z up), scale and dimensions against the manifest table.
4. Each floor scene has its local origin at the plan SW outer corner at that floor's FFL (`Z = 0`). To assemble the whole house, keep X/Y origins coincident and offset the floor collections only in Z:

| Floor | Suggested collection | Local origin | Blender collection Z offset | World FFL | Expected local Z bounds (m) | Expected world Z bounds (m) |
| --- | --- | --- | --- | --- | --- | --- |
| L1 Ground | `L1_GroundFloor` | plan SW outer corner @ L1 FFL | `0.000 m` | 0 mm | −0.040 .. +3.400 | −0.040 .. +3.400 |
| L2 First | `L2_FirstFloor` | plan SW outer corner @ L2 FFL | `+3.400 m` | +3400 mm | −0.040 .. +3.150 | +3.360 .. +6.550 |
| L3 Second | `L3_SecondFloor` | plan SW outer corner @ L3 FFL | `+6.550 m` | +6550 mm | −0.150 .. +3.150 | +6.400 .. +9.700 |

5. **Cross-floor stacking caveat:** each GLB is self-contained and includes its floor finish (Z −40..0 mm) plus the slab above (L1 to +3400 mm; L2/L3 to +3150 mm). When stacked at the offsets above, the lower scene's `*_Slab*` top and the next scene's `*_Floor` top are coplanar at the upper FFL and their 40 mm bands overlap (L1 slab top and L2 floor top both at +3.400 m; L2 slab top and L3 floor top both at +6.550 m). In addition, L3's RC roof deck slab sits at local −150..0 mm (world +6.400..+6.550 m), coincident with L2's overhead slab at +6.400..+6.550 m; do not render both coincident layers in the same shot. For whole-house assembly hide overlapping lower-floor slabs/upper-floor finishes as required. Within any single GLB there are no duplicate part names or identical overlapping bounding boxes.
6. Keep object names intact. Organise objects into per-floor collections, and create per-room swap collections named `furn_swap_<room>` (or one per floor); create a `light_anchors` collection for the `LIGHT_ANCHOR_*` markers while replacing them.
7. Replace every `LIGHT_ANCHOR_*` marker mesh with a Cycles light at the same location using the schedule below, then hide/delete the marker meshes. Keep `arch_*` and `open_*`; replace only `furn_PLACEHOLDER_*`.
8. Sculta preview materials are blockout readability only. Author Cycles materials in Blender; do not rely on imported preview colours or roughness.

### Naming & keep-list rules

| Pattern | Action | Notes |
| --- | --- | --- |
| `arch_*` (walls, floors, slabs, soffits, ceilings, columns, railings, RC roof deck/parapet, AC-ledge floors/louvers, built-ins) | **Keep** all; assign Cycles materials | Includes `*_Ceiling_Plaster`, `*_Bulkhead*`, `*_Slab*` / `*_Slab_Soffit`, `*_Floor` and all millwork built-ins. Stair rooms have floor/ceiling/slab parts only — no stair flight/treads/landings/handrails. Do **not** delete `*_Ceiling_Plaster`; assign plaster material and only hide for a deliberate camera cutaway. |
| `open_*` | **Keep** all | Thin (24–25 mm) opening infill panels for doors, windows, sliders and openings. Assign glazing/glass, frame and door-leaf materials; add frames/handles/balustrade detail in M2 if required. Do not delete openings. |
| `furn_PLACEHOLDER_*` | **Replace** under M2 | 44 placeholders (L1 17, L2 18, L3 9). Move to `furn_swap_<room>`, position the M2 asset at/within the as-built footprint, then hide/delete the placeholder. Record asset, source and licence in the replacement map. |
| `LIGHT_ANCHOR_*` | **Replace** with Cycles lights; delete/hide markers | 86 anchors (L1 31, L2 34, L3 21); 81 become luminaires and 5 exhaust anchors become vents/no light. See the light schedule. |
| Leading `_` names / `.001` suffixes | **None** allowed | No scratch parts exist in M1; avoid introducing duplicates when importing (import each floor once). Only cross-floor collision: L1 and L3 both have `LIGHT_ANCHOR_Stairs_Downlight_01/02`; prefix the L3 pair when both floors share one file. |

## Replacement map — all 44 `furn_PLACEHOLDER_*`

All R2 placeholder as-built centres and dimensions match `specs/l*.json` and the GLBs exactly (no M1.3 shifts remain). `M2 asset / source / license` is `Open — TBD for M2` for every row. L1 `bedroom-1` tilted rectangles in the designer plan are prayer mats, not furniture; they are omitted from the 3D model and this map.

| Placeholder (`furn_*`) | Floor / room | W × D × H (mm) | As-built center (x, y, z mm) | Suggested replacement category | M2 asset / source / license | Note |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Sofa_LShape` | L1 Ground Floor / `living-dining-entry` | 2800 × 1800 × 750 | [8400, 2250, 375] | Sofa — L-shaped modular | Open — TBD for M2 | R2 spec centre; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_TV` | L1 Ground Floor / `living-dining-entry` | 1400 × 80 × 800 | [8500, 700, 1250] | TV — 65–75 in panel | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_CoffeeTable` | L1 Ground Floor / `living-dining-entry` | 1100 × 600 × 400 | [8600, 1045, 200] | Coffee table | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningTable` | L1 Ground Floor / `living-dining-entry` | 1000 × 1800 × 750 | [11400, 1700, 375] | Dining table — 6 seat | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningChair_01` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [10670, 1200, 450] | Dining chair | Open — TBD for M2 | R2 spec centre; keep within envelope. |
| `furn_PLACEHOLDER_DiningChair_02` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [10670, 2200, 450] | Dining chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningChair_03` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [12355, 1200, 450] | Dining chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningChair_04` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [12355, 2200, 450] | Dining chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningChair_05` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [11400, 570, 450] | Dining chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_DiningChair_06` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [11400, 2830, 450] | Dining chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_BarStool_01` | L1 Ground Floor / `kitchen` | 380 × 380 × 700 | [12780, 1220, 350] | Bar stool / counter stool | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_BarStool_02` | L1 Ground Floor / `kitchen` | 380 × 380 × 700 | [12780, 1760, 350] | Bar stool / counter stool | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_Fridge` | L1 Ground Floor / `kitchen` | 850 × 590 × 1800 | [13750, 3670, 900] | Refrigerator | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_SofaBed` | L1 Ground Floor / `bedroom-1` | 2000 × 900 × 850 | [13130, 6050, 425] | Sofa bed / sleeper sofa | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_SideTable_Bedroom1` | L1 Ground Floor / `bedroom-1` | 450 × 450 × 500 | [11900, 6275, 250] | Side table | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_WC_Bath1` | L1 Ground Floor / `bath-1` | 380 × 650 × 420 | [16250, 4690, 420] | WC — wall-hung | Open — TBD for M2 | In corrected bath-1 wet room. |
| `furn_PLACEHOLDER_Shower_Bath1` | L1 Ground Floor / `bath-1` | 880 × 850 × 2000 | [14730, 4550, 1000] | Shower enclosure — glass | Open — TBD for M2 | Trimmed to 880 × 850 to fit corrected bath-1. |
| `furn_PLACEHOLDER_WC_JuniorBath` | L2 First Floor / `junior-master-bath` | 380 × 600 × 420 | [1220, 6200, 420] | WC — wall-hung | Open — TBD for M2 | R2 value; fits corrected west bath. |
| `furn_PLACEHOLDER_Shower_JuniorBath` | L2 First Floor / `junior-master-bath` | 800 × 900 × 2000 | [610, 6040, 1000] | Shower enclosure — glass | Open — TBD for M2 | R2 value; NW corner. |
| `furn_PLACEHOLDER_Bed_JuniorMaster` | L2 First Floor / `junior-master-bedroom` | 900 × 1900 × 600 | [3186, 1150, 300] | Bed — single, headboard at south wall | Open — TBD for M2 | R2.3 spec centre; matches p.4 single bed. |
| `furn_PLACEHOLDER_StudyTable_Junior` | L2 First Floor / `junior-master-bedroom` | 1600 × 500 × 750 | [4850, 455, 375] | Desk / study table along south wall | Open — TBD for M2 | R2.3 spec centre; east of bed. |
| `furn_PLACEHOLDER_StudyChair_Junior` | L2 First Floor / `junior-master-bedroom` | 500 × 500 × 850 | [4900, 960, 425] | Desk / study chair facing south | Open — TBD for M2 | R2.3 spec centre, north of table. |
| `furn_PLACEHOLDER_Fridge_Laundry` | L2 First Floor / `family-hall` | 800 × 700 × 1800 | [6230, 3720, 900] | Refrigerator | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_Washer` | L2 First Floor / `family-hall` | 560 × 650 × 850 | [8245, 580, 425] | Washer — front load (stacked) | Open — TBD for M2 | Stacked at [8245, 580], z 0..850. |
| `furn_PLACEHOLDER_Dryer` | L2 First Floor / `family-hall` | 560 × 650 × 850 | [8245, 580, 1275] | Dryer — heat pump (stacked) | Open — TBD for M2 | Stacked above washer, z 850..1700; upper cabinet above. |
| `furn_PLACEHOLDER_BunkBed` | L2 First Floor / `bedroom-2` | 2000 × 900 × 1800 | [10900, 6050, 900] | Bunk bed against north wall | Open — TBD for M2 | R2.3 spec centre; 5mm off north wall face; matches p.4 bunk. |
| `furn_PLACEHOLDER_StudyTable_02` | L2 First Floor / `bedroom-2` | 700 × 900 × 750 | [13375, 5900, 375] | Desk / study table | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_StudyChair_02` | L2 First Floor / `bedroom-2` | 500 × 500 × 850 | [12770, 5900, 425] | Desk / study chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_Bed_Bedroom3` | L2 First Floor / `bedroom-3` | 900 × 1900 × 600 | [10885, 1150, 300] | Bed — single, headboard at south wall | Open — TBD for M2 | R2.3 spec centre; matches p.4 single bed. |
| `furn_PLACEHOLDER_StudyTable_03` | L2 First Floor / `bedroom-3` | 700 × 1200 × 750 | [13375, 900, 375] | Desk / study table | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_StudyChair_03` | L2 First Floor / `bedroom-3` | 500 × 500 × 850 | [12770, 900, 425] | Desk / study chair | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_WC_Bath2` | L2 First Floor / `bath-2` | 600 × 380 × 420 | [13380, 4750, 420] | WC — wall-hung | Open — TBD for M2 | Fits 1650-wide bath-2. |
| `furn_PLACEHOLDER_Shower_Bath2` | L2 First Floor / `bath-2` | 800 × 780 × 2000 | [12760, 3950, 1000] | Shower enclosure — glass | Open — TBD for M2 | Fits 1650-wide bath-2 (clear X12355..13730). |
| `furn_PLACEHOLDER_WC_Bath3` | L2 First Floor / `bath-3` | 600 × 380 × 420 | [12670, 3180, 420] | WC — wall-hung | Open — TBD for M2 | R2 value. |
| `furn_PLACEHOLDER_Shower_Bath3` | L2 First Floor / `bath-3` | 750 × 670 × 2000 | [13355, 3035, 1000] | Shower enclosure — glass | Open — TBD for M2 | Fits 1650-wide bath-3. |
| `furn_PLACEHOLDER_Ottoman` | L3 Second Floor / `wiw-master` | 900 × 900 × 450 | [10000, 5100, 225] | Ottoman | Open — TBD for M2 | R2 spec centre in WIW main. |
| `furn_PLACEHOLDER_Bed_King` | L3 Second Floor / `master-bedroom` | 1800 × 2000 × 600 | [6750, 1205, 300] | Bed — king with headboard | Open — TBD for M2 | R2.1 spec centre (west of partition). |
| `furn_PLACEHOLDER_BedsideTable_01` | L3 Second Floor / `master-bedroom` | 450 × 450 × 500 | [5550, 430, 250] | Bedside table / nightstand | Open — TBD for M2 | R2.1 spec centre. |
| `furn_PLACEHOLDER_BedsideTable_02` | L3 Second Floor / `master-bedroom` | 450 × 450 × 500 | [7900, 430, 250] | Bedside table / nightstand | Open — TBD for M2 | R2.1 spec centre. |
| `furn_PLACEHOLDER_StudyTable_Master` | L3 Second Floor / `master-bedroom` | 3200 × 600 × 750 | [10600, 505, 375] | Desk / study table — long | Open — TBD for M2 | R2.1 spec centre, east of partition. |
| `furn_PLACEHOLDER_StudyChair_Master_01` | L3 Second Floor / `master-bedroom` | 450 × 450 × 800 | [9800, 1035, 400] | Desk / study chair | Open — TBD for M2 | R2.1 spec centre. |
| `furn_PLACEHOLDER_StudyChair_Master_02` | L3 Second Floor / `master-bedroom` | 450 × 450 × 800 | [11450, 1035, 400] | Desk / study chair | Open — TBD for M2 | R2.1 spec centre. |
| `furn_PLACEHOLDER_WC_MasterBath` | L3 Second Floor / `master-bath` | 600 × 380 × 420 | [13420, 3950, 420] | WC — wall-hung | Open — TBD for M2 | R2 spec centre. |
| `furn_PLACEHOLDER_Shower_MasterBath` | L3 Second Floor / `master-bath` | 900 × 800 × 2000 | [13150, 2760, 1000] | Shower enclosure — glass | Open — TBD for M2 | Resized to corrected master-bath footprint. |

**Swap procedure:** count check = 44 rows (L1 17, L2 18, L3 9). Replace each placeholder in place, keep furniture clear of door swings, sliders, wardrobes and each other, and verify bathroom fixtures against OQ-009/OQ-012/OQ-021. Record each chosen asset, source URL and licence in the ninth column when the swap is made.

**Keep-list for millwork (`arch_*`, 26 items; do not swap):** L1 9 built-ins (`arch_L1_Shoe_Cabinet`, `arch_L1_TV_Cabinet`, `arch_L1_Entry_Partition`, `arch_L1_Kitchen_Counter_South`, `arch_L1_Kitchen_Counter_East`, `arch_L1_Kitchen_Island`, `arch_L1_Kitchen_TallUnit`, `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`); L2 12 built-ins (`arch_L2_JuniorBath_Vanity`, `arch_L2_JuniorBath_MirrorCabinet`, `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E`, `arch_L2_Laundry_Counter`, `arch_L2_Laundry_TallCabinet`, `arch_L2_Bedroom2_Wardrobe_W`, `arch_L2_Bedroom3_Wardrobe_W`, `arch_L2_Bath2_Vanity`, `arch_L2_Bath2_MirrorCabinet`, `arch_L2_Bath3_Vanity`, `arch_L2_Bath3_MirrorCabinet`); L3 5 built-ins (`arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W`, `arch_L3_Master_Partition`, `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet`). Note L2 `arch_L2_Laundry_TallCabinet` is the R2 upper cabinet 560 × 700 × 700 at z 1700..2400 above the stacked washer/dryer; keep it as built-in millwork.

## Light anchors & Cycles light plan — all 86 `LIGHT_ANCHOR_*`

The anchors are assumed positions from the moodboard lighting intent (GA-011 / OQ-015; no reflected-ceiling plan was supplied). In M2 replace each marker with a Cycles light at the same location — these positions are the contract. Counts: **downlight 58, pendant 3, linear_cove 6, led_strip 7, track 2, wall_light 5, exhaust 5 = 86 anchors** (81 luminaires + 5 exhaust markers with no light). Warm white 2700–3000 K across all fixtures per GA-014; use moisture-rated fittings in bathrooms.

| Anchor type | Count | Suggested Cycles light | Placement / notes |
| --- | --- | --- | --- |
| `downlight` | 58 | Spot light with narrow beam (or small Area disc) at the anchor | 2700–3000 K; recessed ceiling downlight; moisture-rated in `bath-1`, `junior-master-bath`, `bath-2`, `bath-3`, `master-bath` |
| `pendant` | 3 | Point or small Area light, 2700 K | L1 kitchen island domes; drop ~700 mm from FCH anchor to shade at z ≈ 2400 mm |
| `linear_cove` | 6 | Area light or emissive strip, 2700–3000 K | Concealed in cove / curtain pelmet at FCH or bulkhead; aim into cove, not camera |
| `led_strip` | 7 | Area light or emissive strip, 2700–3000 K | Under-cabinet / millwork rack strips; z_ref `counter` or `millwork` |
| `track` | 2 | Spot light(s), 3000 K | Black track with spot heads (L1 living, L3 master bedroom); one or more heads per anchor |
| `wall_light` | 5 | Small Area light or emissive strip, 2700–3000 K | Mirror-cabinet LED backlight; z_ref `wall` |
| `exhaust` | 5 | **No light** — delete marker or keep as vent object | Ceiling exhaust; do not create a Cycles lamp |
| **Total** | **86** | **81 luminaires** | Replace/hide all `LIGHT_ANCHOR_*` marker meshes before final renders |

Positions are floor-local mm; **world Z = local Z + FFL** (L1 +0, L2 +3400, L3 +6550). `z_ref` records the datum: `FCH` = finished ceiling height, `bulkhead`, `wall`, `counter` or `millwork`. In each per-floor schedule below, the section heading gives the floor and the `Room` column gives the room ID; the Floor / room pair is therefore `L1`/`L2`/`L3` plus that room.

### L1 Ground Floor — 31 anchors (local origin = floor FFL; world Z = 0 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Living_Downlight_01` | `living-dining-entry` | downlight | [7300, 1300, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_02` | `living-dining-entry` | downlight | [7300, 3200, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_03` | `living-dining-entry` | downlight | [8600, 1300, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_04` | `living-dining-entry` | downlight | [8600, 3200, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_05` | `living-dining-entry` | downlight | [9900, 1300, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_06` | `living-dining-entry` | downlight | [9900, 3200, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Cove_01` | `living-dining-entry` | linear_cove | [8500, 250, 2889] | bulkhead | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Living_Track_01` | `living-dining-entry` | track | [8600, 2600, 2985] | FCH | Spot light(s), 3000 K |
| `LIGHT_ANCHOR_Dining_Downlight_01` | `living-dining-entry` | downlight | [11200, 1200, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Dining_Downlight_02` | `living-dining-entry` | downlight | [11200, 2200, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Entry_Downlight_01` | `living-dining-entry` | downlight | [6685, 4600, 2986] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Utility_Downlight_01` | `utility` | downlight | [7070, 6105, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [8700, 5850, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [9900, 5850, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_01` | `kitchen` | downlight | [12200, 1000, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_02` | `kitchen` | downlight | [12200, 3000, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_03` | `kitchen` | downlight | [14200, 1200, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_04` | `kitchen` | downlight | [14200, 2700, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Pendant_01` | `kitchen` | pendant | [13400, 1050, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Pendant_02` | `kitchen` | pendant | [13400, 1480, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Pendant_03` | `kitchen` | pendant | [13400, 1910, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Strip_01` | `kitchen` | led_strip | [14200, 320, 911] | counter | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Kitchen_Strip_02` | `kitchen` | led_strip | [16340, 1660, 911] | counter | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bedroom1_Downlight_01` | `bedroom-1` | downlight | [11800, 4500, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_02` | `bedroom-1` | downlight | [13000, 4800, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_03` | `bedroom-1` | downlight | [13150, 6100, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_04` | `bedroom-1` | downlight | [15200, 5950, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Downlight_01` | `bath-1` | downlight | [14800, 4550, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Downlight_02` | `bath-1` | downlight | [16000, 4700, 3086] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Exhaust_01` | `bath-1` | exhaust | [15750, 4600, 3090] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath1_MirrorLED_01` | `bath-1` | wall_light | [16365, 3780, 2095] | wall | Small Area / emissive strip, 2700–3000 K |

### L2 First Floor — 34 anchors (local origin = floor FFL; world Z = +3400 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_JuniorBath_Downlight_01` | `junior-master-bath` | downlight | [800, 4500, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBath_Downlight_02` | `junior-master-bath` | downlight | [800, 6000, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBath_Exhaust_01` | `junior-master-bath` | exhaust | [650, 6100, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_JuniorBath_MirrorLED_01` | `junior-master-bath` | wall_light | [700, 4275, 2095] | wall | Small Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWJunior_Downlight_01` | `wiw-junior` | downlight | [2590, 5100, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWJunior_Strip_01` | `wiw-junior` | led_strip | [2590, 5945, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWJunior_Strip_02` | `wiw-junior` | led_strip | [2915, 5080, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_JuniorBed_Downlight_01` | `junior-master-bedroom` | downlight | [2500, 1500, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_02` | `junior-master-bedroom` | downlight | [3600, 1500, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_03` | `junior-master-bedroom` | downlight | [2500, 3200, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_04` | `junior-master-bedroom` | downlight | [4500, 2600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Cove_01` | `junior-master-bedroom` | linear_cove | [3680, 515, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_FamilyHall_Downlight_01` | `family-hall` | downlight | [6600, 2500, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_FamilyHall_Downlight_02` | `family-hall` | downlight | [7600, 2300, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_FamilyHall_Strip_01` | `family-hall` | led_strip | [6925, 380, 1500] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Stairwell_Downlight_01` | `stairwell` | downlight | [4500, 5400, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairwell_Downlight_02` | `stairwell` | downlight | [7000, 5400, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_01` | `bedroom-2` | downlight | [9500, 4600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_02` | `bedroom-2` | downlight | [11100, 4600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_03` | `bedroom-2` | downlight | [10000, 5900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_04` | `bedroom-2` | downlight | [12000, 5900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Cove_01` | `bedroom-2` | linear_cove | [11250, 6190, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bath2_Downlight_01` | `bath-2` | downlight | [12700, 4700, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath2_Downlight_02` | `bath-2` | downlight | [13000, 3800, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath2_Exhaust_01` | `bath-2` | exhaust | [13600, 4200, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath2_MirrorLED_01` | `bath-2` | wall_light | [13455, 3700, 2095] | wall | Small Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bedroom3_Downlight_01` | `bedroom-3` | downlight | [9800, 1700, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Downlight_02` | `bedroom-3` | downlight | [11500, 1700, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Downlight_03` | `bedroom-3` | downlight | [13200, 900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Cove_01` | `bedroom-3` | linear_cove | [10800, 2990, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bath3_Downlight_01` | `bath-3` | downlight | [12800, 2900, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath3_Downlight_02` | `bath-3` | downlight | [13400, 2900, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath3_Exhaust_01` | `bath-3` | exhaust | [13000, 2100, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath3_MirrorLED_01` | `bath-3` | wall_light | [13455, 2050, 2095] | wall | Small Area / emissive strip, 2700–3000 K |

### L3 Second Floor — 21 anchors (local origin = floor FFL; world Z = +6550 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [4500, 5300, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [6200, 5300, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_01` | `wiw-master` | downlight | [9000, 5000, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_02` | `wiw-master` | downlight | [10400, 5000, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_03` | `wiw-master` | downlight | [13000, 5500, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_04` | `wiw-master` | downlight | [8700, 4600, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Strip_01` | `wiw-master` | led_strip | [10855, 5940, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWMaster_Strip_02` | `wiw-master` | led_strip | [8070, 5100, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_MasterBed_Downlight_01` | `master-bedroom` | downlight | [5300, 1300, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_02` | `master-bedroom` | downlight | [5300, 3200, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_03` | `master-bedroom` | downlight | [7300, 2400, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_04` | `master-bedroom` | downlight | [10200, 2400, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_05` | `master-bedroom` | downlight | [11200, 1300, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_06` | `master-bedroom` | downlight | [11200, 3100, 2736] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Cove_01` | `master-bedroom` | linear_cove | [8440, 215, 2635] | bulkhead | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_MasterBed_Cove_02` | `master-bedroom` | linear_cove | [8850, 1400, 2412] | millwork | Area / emissive strip above freestanding master partition, 2700–3000 K (no TV) |
| `LIGHT_ANCHOR_MasterBed_Track_01` | `master-bedroom` | track | [8500, 2500, 2736] | FCH | Spot light(s), 3000 K |
| `LIGHT_ANCHOR_MasterBath_Downlight_01` | `master-bath` | downlight | [12900, 3300, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBath_Downlight_02` | `master-bath` | downlight | [13100, 4650, 2836] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBath_Exhaust_01` | `master-bath` | exhaust | [12950, 3700, 2841] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_MasterBath_MirrorLED_01` | `master-bath` | wall_light | [13430, 4855, 2050] | wall | Small Area / emissive strip, 2700–3000 K |

## Camera list

### M1 preview cameras (validated; reuse as M2 starting points)

Eye and target are floor-local mm; world coordinates add the floor's FFL Z offset (X/Y unchanged). `up = [0, 0, 1]` for all three. All three `-eye.png` previews exist in `exports/previews/` (status Done for M1). Definitions are unchanged in R2; plan previews are clean section plans per the note above.

| Camera | Floor | Preview file | Eye local (mm) | Target local (mm) | Eye / target world Z (mm) | fov_y | Resolution | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L1 eye | L1 Ground | `exports/previews/l1-ground-floor-eye.png` | [7200, 3800, 1700] | [11200, 1300, 1000] | 1700 / 1000 | 70° | 1400 × 933 | Done (M1) — reuse for M2 |
| L2 eye | L2 First | `exports/previews/l2-first-floor-eye.png` | [8420, 3920, 1680] | [6400, 1300, 850] | 5080 / 4250 | 72° | 1500 × 1000 | Done (M1) — reuse for M2 |
| L3 eye | L3 Second | `exports/previews/l3-second-floor-eye.png` | [5050, 1550, 1600] | [10600, 1750, 800] | 8150 / 7350 | 74° | 1400 × 900 | Done (M1) — reuse for M2 |

### Reproduce the preview cameras

Save a JSON camera file, then run `sculta render --scene --camera <file> --out <png> <model.sculta>`. Template for L1 (replace values from the table for L2/L3):

```json
{
  "eye": [7200, 3800, 1700],
  "target": [11200, 1300, 1000],
  "up": [0, 0, 1],
  "width": 1400,
  "height": 933,
  "fov_y_degrees": 70
}
```

```bash
# Example: L1 eye camera (repeat for L2/L3 using their table values)
sculta render --scene --camera /tmp/camera-l1-eye.json \
  --out exports/previews/l1-ground-floor-eye.png \
  models/l1/ground-floor/ground-floor.sculta
```

The other two M1 preview types per floor are reproduced with:

```bash
# Primary isometric preview (1400 x 1400)
sculta eval --strict --critique --scene --view iso --size 1400 \
  --render exports/previews/<floor>.png models/<floor-path>/<file>.sculta

# Plan section preview (1500 x 1500; tall cut elements omitted for legibility)
sculta render --scene --view top --mode section --size 1500 \
  --out exports/previews/<floor>-plan.png models/<floor-path>/<file>.sculta
```

### M2 cameras

M2 final/hero cameras are **Open** — add approved cameras in Blender during M2, using the eye cameras above as the first framing pass and one or more additional room views (living/dining, kitchen island pendants, bathrooms, bedrooms, L3 master suite). Record the final camera list, focal length and resolution in this section when approved; run `sculta render` again only if a Sculta preview of the same camera is needed.

## Blender setup checklist

- [ ] **Blender version / device:** record Blender version when M2 starts — `Pending M2`; Cycles device `Pending M2`.
- [ ] **Units:** Metric, Unit Scale `1.0`, Length `Metres` (mm display optional); rotation degrees; no rescaling on import.
- [ ] **Collections:** per-floor collections (`L1_GroundFloor`, `L2_FirstFloor`, `L3_SecondFloor`), per-room `furn_swap_<room>` (or per-floor swap) collections, and a `light_anchors` collection while markers are replaced.
- [ ] **Cleanup:** purge orphan data (unused meshes/materials) after imports; verify all object names are intact and no `.001` suffixes exist on tracked objects.
- [ ] **Renderer:** Cycles; samples **64 preview / 512 final** (recommended starting values); adaptive sampling on; denoise **on** with **OIDN**; preview and final denoise enabled.
- [ ] **Color management:** view transform **AgX**; look `Pending M2` (recommended starting point: `AgX - Medium High Contrast` or `None`); exposure `0.0`; gamma `1.0`.
- [ ] **World:** HDRI / sky source `Pending M2` (licence-cleared); strength recommended start `0.6` then tune (record final); colour `Pending M2`; add a Sun (daylight) aligned through the west/east openings, strength/angle `Pending M2`.
- [ ] **Materials:** author Cycles materials from the design palette in `docs/ROOM_SPECS.md` and GA-014; do not rely on Sculta preview materials. Assign plaster to `*_Ceiling_Plaster` (keep parts), glazing/glass and frame materials to `open_*`, timber/stone/mirror to built-ins and floors/walls as appropriate.
- [ ] **Lights:** implement the 86-anchor schedule (81 luminaires, 5 exhaust markers as vents/no light); hide/delete marker meshes; check pendants hang ~700 mm below the anchor for the kitchen domes.
- [ ] **Geometry checks:** verify no z-fighting; if stacking floors, resolve the cross-floor coplanar slab/floor and L2-slab/L3-RC-deck overlaps described in *Import, axes & units*.

### World & light list

| Item | Name / location | Temperature / strength | Purpose | Status |
| --- | --- | --- | --- | --- |
| World | HDRI/sky — source `Pending M2` | Strength start `0.6` (tune); colour `Pending M2` | Ambient daylight and sky reflections | Open |
| Sun | Exterior daylight; direction/angle `Pending M2` | ~5500 K; strength `Pending M2` | Direct sun through west/east openings and sliders | Open |
| Interior luminaires | 81 fixtures from the anchor schedule (58 downlights, 3 pendants, 6 coves, 7 LED strips, 2 tracks, 5 wall lights) | 2700–3000 K; power per fixture `Pending M2` | Interior task / ambient / feature lighting | Open |
| Exhaust markers | 5 anchors (`Bath1_Exhaust_01`, `JuniorBath_Exhaust_01`, `Bath2_Exhaust_01`, `Bath3_Exhaust_01`, `MasterBath_Exhaust_01`) | No light | Vent grille or delete marker | Open |

### Render output presets

| Preset | Resolution | Samples | Denoise | Format | Output path | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Preview (Cycles lookdev) | Iso 1400 × 1400; plan 1500 × 1500; eye sizes from camera table (1400 × 933, 1500 × 1000, 1400 × 900) | 64 | OIDN on | PNG RGB 8-bit | `exports/previews/` | Open for Cycles; Sculta M1 previews already present |
| Final still | 1920 × 1080 recommended (16:9; confirm in M2) | 512 | OIDN on | PNG 16-bit (or EXR then grade) | `exports/previews/` (existing LFS `exports/previews/**/*.png` pattern) — for any other path add its LFS pattern to `.gitattributes` first | Open |

## M2 acceptance checklist

- [ ] All 3 floor GLBs imported at verified scale/dimensions matching the manifest; Z-up orientation correct; names intact; no duplicate `.001` objects.
- [ ] Collections per floor and per-room `furn_swap_<room>` (or per-floor swap) created; `arch_*` and `open_*` kept, `*_Ceiling_Plaster` retained and plastered; stair zones remain flat floor/ceiling/slab rooms (no stair flights to add unless separately commissioned).
- [ ] All 44 `furn_PLACEHOLDER_*` swapped or hidden after replacement; the replacement map is updated with chosen asset, source, licence and status for each row; fixtures clear door swings/each other and wet-area layouts are checked.
- [ ] All 86 light anchors resolved: 81 Cycles luminaires placed per schedule, 5 exhaust markers treated as vents/no light, and all marker meshes hidden/deleted.
- [ ] Cycles materials authored in Blender (no reliance on Sculta preview materials); glass/glazing assigned to `open_*`.
- [ ] World/sun/HDRI recorded; Cycles settings recorded (engine, device, samples, denoise, AgX, look, exposure).
- [ ] Approved camera list recorded and each final camera rendered at the final preset; renders reviewed against the design PDFs.
- [ ] `.blend` and final renders saved under `exports/` (or an agreed path); any new binary pattern added to `.gitattributes` first and verified with `git lfs ls-files` and `git lfs fsck` before commit.
- [ ] Open questions below resolved or carried as documented assumptions in `docs/ASSUMPTIONS.md`; README and this handoff updated to M2 complete.

## Open issues & sign-off

Open questions are logged in `docs/ASSUMPTIONS.md` (status `Open` unless marked `Resolved R2`). **None block importing or rendering the M1 R2 geometry**; they affect fidelity and should be confirmed before final M2 lookdev/furniture sign-off. Highest-impact open items: opening measured positions (OQ-014), RCP/cove and light layouts (OQ-015), L3 AC-ledge and roof deck details (OQ-006, OQ-017, OQ-023), L2 WIW door/finish intent (OQ-010), AC-louver details (OQ-011), L1 bath-1 fixture/swing confirmation (OQ-021), wall thicknesses/columns (OQ-019), and deferred stair design (OQ-024). R2 resolved geometry/decisions are recorded in the ASSUMPTIONS R2 table.

### R2 as-built caveats to confirm

| Item | R2 spec / as-built | Reason / linked question | Status |
| --- | --- | --- | --- |
| L1 `furn_PLACEHOLDER_Shower_Bath1` | 880 × 850 × 2000 at [14730, 4550, 1000] | Fits corrected wet room clear of south/north bath doors; trimmed from 900 × 1000 | Open — OQ-021 |
| L1 `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`, `LIGHT_ANCHOR_Bath1_MirrorLED_01` | Vanity 450 × 500 × 850 at [16265, 3780, 425]; mirror 100 × 500 × 800 at [16440, 3780, 1650]; LED [16365, 3780, 2095] | Moved to east wall of south vanity vestibule | Open — OQ-021 |
| L2 `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E` | Rack_N 1770 × 550 at [2590, 6230]; Rack_E 550 × 1750 at [3200, 5080] | Fit WIW X1630..3550 × Y4182..6705, open to bedroom at Y=4182 | Confirmed / R2 |
| L2 `arch_L2_Laundry_TallCabinet`, `furn_PLACEHOLDER_Washer`, `furn_PLACEHOLDER_Dryer` | Upper cabinet 560 × 700 × 700 at [8245, 580, 2050] (z 1700..2400); washer/dryer 560 × 650 × 850 stacked at [8245, 580] (z 0..850 / 850..1700) | Changed from full-height tall cabinet; fits family-hall south wall | Confirmed / R2 |
| L2 bath 2/3 fixtures | Vanities 550 × 800 × 850; mirrors 550 × 150 × 800; showers 800 × 780 / 750 × 670 | Fit 1650-wide baths (clear X12355..13730) | Open — confirm M2 fixture selection |
| L3 `arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W` | Rack_N 5600 × 550 at [10855, 6230]; Rack_W 550 × 1688 at [7780, 5106] | L-shaped WIW incl. east wing (former NE AC ledge); Rack_N ends 75 mm short of inner east wall X13730 | Open — OQ-022 |
| L3 `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet`, `furn_PLACEHOLDER_Shower_MasterBath` | Vanity/mirror 580 wide at [13430, 4775] / [13430, 4950]; shower 900 × 800 at [13150, 2760] | Fit master-bath clear footprint and N-wall door at X12330..13130 | Open — OQ-021 |
| L3 `arch_L3_Master_Partition`, `furn_PLACEHOLDER_Bed_King` and master study set | Transparent glass divider marker (alpha 0.12) 150 × 2400 × 2400 at [8850, 1400, 1200] (X8850, Y200..2600); bed/study per R2.1 spec | Corrected master-bedroom Y 0..4182, partition orientation/position and furniture layout; divider transparent per user request; no TV on second floor | Confirmed / R2.1 |
| Other millwork / placeholders | Match spec centres and dimensions | R2 model and spec are aligned; no M1.3 shifts remain | Assumed / confirmed by inspect |

### Open questions register (OQ-001 .. OQ-024)

| ID | Issue / affected room or asset | Default in M1 R2 models | M2 impact | Status |
| --- | --- | --- | --- | --- |
| OQ-001 | L1: utility/stair partitions and stair zone layout | Utility 6140..8000, stairs 8000..11040 × 5505..6705; open to living at Y=5505; no stair flight | L1 walls/camera framing | Resolved R2 |
| OQ-002 | L1: Bedroom 1 door location | Door S wall Y=4045, X11250..12150, 900 × 2100 | Bedroom-1 access | Resolved R2 |
| OQ-003 | L1: Bath-1 access and vestibule | L-shape wet room + vestibule; S door S Y=3455 X15400..16100, 700 × 2100; N door N Y=5105 X15350..16080, 730 × 2100 | Bath-1 access/fixtures | Resolved R2 |
| OQ-004 | L1: 10 mm Y right-chain closure | Chain 1600+1060+590+3455 = 6705 exact | L1 east rooms dimension | Resolved R2 |
| OQ-005 | L1: shoe cabinet inside west wall vs 575 bay | In 575 entry bay outside west wall, [5900, 3565], spans X5675..6125, Y2950..4180 | Entry millwork | Resolved R2 |
| OQ-006 | L3: overall X extent 14835 incl. 905 mm east AC strip vs printed 13930 | 14835 adopted per frozen convention and bottom chain | L3 east facade/AC ledge | Open |
| OQ-007 | L3: void extent and guard/balustrade | Void 1630..3550 × 2705..3905 (width 1920); ac-ledge-west/central added; glass rails on void edges | Void/roof/balcony geometry | Resolved R2 |
| OQ-008 | L2: family hall → stairwell relationship | Open landing X5890..8630 along Y=4182; stairwell flat FCH 2850; stairs skipped | L2 stair/family hall | Resolved R2 |
| OQ-009 | L2: bath-2/bath-3 door positions and widths | Bath-2 W Y4350..5050, 700 × 2100; bath-3 W Y2000..2750, 750 × 2100 | L2 bath access | Resolved R2 |
| OQ-010 | L2: WIW junior entry — open boundary vs fluted glass sliding doors | Full-width open boundary Y=4182 X1630..3475; 60 mm ceiling-step header | L2 WIW entry/finish | Open |
| OQ-011 | L2/L3: AC-ledge access/louver details | Louver screens only; no access doors | Exterior facade/screens | Open |
| OQ-012 | L3: master-bath entry and WIW-master entry | Bath door N wall Y=5105 X12330..13130, 800 × 2100; WIW opening S Y=4182 X10696..12280, 1584 × 2400 with header | L3 master-suite partitions | Resolved R2 |
| OQ-013 | L3: master bedroom south wall Y=0 has no window | No window on Y=0; slider W Y250..2450 | L3 south facade | Open |
| OQ-014 | All: measured positions/sizes of every door, window and slider (±100 mm) | Values in `specs/l*.json` | All envelope openings | Open |
| OQ-015 | All: reflected ceiling plan for cove/pelmet/bulkhead footprints, concealed AC, downlight/track layouts | Room drops 150/250 mm and anchor schedule in `specs/l*.json` | Ceiling geometry/lighting layout | Open |
| OQ-016 | L2: stairwell open to family hall or separated; ceiling/drop zones | Open landing X5890..8555, flat FCH 2850, no stair flight/handrail | L2 stairwell ceiling | Resolved R2 |
| OQ-017 | L3: AC ledges west/central/SE/east extents, levels, parapet, louvers | West 0..1630 × 2705..3905; central 3550..4600 × 2705..3905; SE 12280..13930 × 0..2255; east strip 13930..14835 × 0..6705; NE removed | L3 exterior | Open (levels/louvers) |
| OQ-018 | L1: service-block roof enclosure, partition at X=807 and door locations | Block 0..1615 × 5505..6705; doors on Y=5505 at X100..750 and X900..1550 (650 × 2100) | L1 service block | Open (swings/sizes) |
| OQ-019 | All: wall thicknesses and structural columns/beams | GA-005 values; no separate columns/beams except modelled porch columns | All clear dimensions/facade | Open |
| OQ-020 | L2: junior-master bedroom access door on X=5730 wall | Door E wall X=5730, Y3100..4000, 900 × 2100 from family hall | L2 junior bedroom access | Resolved R2 |
| OQ-021 | L1 bath-1 / L3 master-bath / bath fixtures: confirm sizes and swings | L1 shower 880 × 850 west, WC [16250, 4690], east-vestibule vanity/mirror, doors S/N; L2/L3 fixtures per spec | Wet-area M2 fixture selection | Open |
| OQ-022 | L3 master WIW: rack/window arrangement in expanded L-shape | Rack_N 5600 incl. east wing at [10855, 6230]; Rack_W 550 × 1688 at [7780, 5106]; E window Y5500..6300; Rack_N 75 mm short of inner east wall | L3 WIW layout/glazing | Resolved R2 (finish detail open) |
| OQ-023 | L3 rc-flat-roof: confirm deck finish/waterproofing and 200×500 parapet at FFL z=0 | Open RC deck at FFL z=0 (slab -150..0), parapet 0..500 | L3 roof deck finish | Open |
| OQ-024 | All: stair design, floor openings and guard/handrail details deferred (stairs skipped by user) | No stair flight/treads/landings/handrails/bulkheads; stair rooms are flat floor/ceiling zones | Stair zones / future design | Open (deferred) |

### Sign-off

| Date | Milestone | Signed off by | Notes |
| --- | --- | --- | --- |
| 2026-12-25 | M1 complete — M1.4 QA & Blender handoff | HandoffQA (independent QA) / Main (project lead) | Initial three floor scenes/GLBs/previews verified; superseded by R2 on 2026-12-26. |
| 2026-12-26 | M1 R2 correction | Main (task lead) / user request | Specs, models, GLBs and previews rebuilt from designer drawings pp.3–5; stairs omitted; L3 roof deck at FFL; L3 WIW east wing; L2 west inversion; L1 service/bath allocation. All strict eval and GLB inspect checks pass; 31 rooms, 44 placeholders, 86 anchors, 380 parts; 3 GLBs and 9 previews present. R2.1 removes L3 TV and matches master partition/bed/study layout to drawing. R2.2 removes L1 Bedroom-1 prayer-mat placeholders (drawing symbols are prayer mats, not furniture). R2.3 matches L2 bedroom beds/study table to plan p.4. M2 remains pending. |
| `Pending M2` | M2 complete — Cycles lighting & furniture swap | `Pending M2` | To be signed after the M2 acceptance checklist above is complete. |"}