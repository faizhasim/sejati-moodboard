# Milestone 2 Blender Handoff

**Status:** **M1 complete (2026-12-25)** — all three whole-floor Sculta scenes are modelled, strictly verified, exported to GLB and previewed. **M2 (Blender Cycles lighting and furniture swap) is pending.** This document is the import and replacement contract for M2; machine-readable values live in `specs/l*.json`, room summaries in `docs/ROOM_SPECS.md`, and assumptions/open questions in `docs/ASSUMPTIONS.md`.

**Reading conventions:** all coordinates and dimensions are millimetres (mm) unless marked `m`; Blender scene units are metres (see *Import, axes & units*). Scene-local origin `(0, 0, 0)` is the plan SW outer corner at that floor's finished floor level (FFL); X = east, Y = north, Z = up. World FFL elevations are L1 `0 mm`, L2 `+3400 mm`, L3 `+6550 mm`. `Pending M2` and status `Open` mark values deliberately chosen in M2; `TBD for M2` in the replacement map means asset, source and licence are not yet selected (status `Open`). No value needed to import the GLBs is left undecided.

## M1 pre-handoff checklist

Verified 2026-12-25 per whole-floor scene unit. Every row passed; detailed evidence is in the two tables below.

| Floor | Spec complete | Assumptions logged | Strict eval | GLB (`--scene`) | Previews | Manifest |
| --- | --- | --- | --- | --- | --- | --- |
| L1 Ground | [x] `specs/l1-ground-floor.json`, 8 rooms, no unresolved placeholders | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] exit 0; 146/146 `WT=ok`, `NM=0`, `B=0`; 3 advisory lint warnings | [x] `exports/blender/l1-ground-floor.glb`; 146 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present (>10 KB each) | [x] row filled below |
| L2 First | [x] `specs/l2-first-floor.json`, 13 rooms, no unresolved placeholders | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] exit 0; 164/164 `WT=ok`, `NM=0`, `B=0`; 3 advisory lint warnings | [x] `exports/blender/l2-first-floor.glb`; 164 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present (>10 KB each) | [x] row filled below |
| L3 Second | [x] `specs/l3-second-floor.json`, 10 rooms, no unresolved placeholders | [x] GA/ID/CD/OQ rows in `docs/ASSUMPTIONS.md`; no `Blocked` rows | [x] exit 0; 98/98 `WT=ok`, `NM=0`, `B=0`; 13 advisory lint warnings | [x] `exports/blender/l3-second-floor.glb`; 98 parts; `sculta inspect` exit 0 | [x] iso, plan, eye PNGs present (>10 KB each) | [x] row filled below |

### M1 verification snapshot

- Commands: `mise run lfs:check` exit 0; `mise run check` exit 0; `git lfs fsck` OK; `sculta eval --strict --critique --scene --json` exit 0 for L1/L2/L3; `sculta inspect --json` exit 0 for all three GLBs.
- LFS: 15 assets tracked (`git lfs ls-files`): 3 inputs, 3 GLBs, 9 preview PNGs (3 per floor: primary iso, plan, eye). Every file under `inputs/` and `exports/` is LFS-tracked; no untracked files in those directories.
- Spec/object coverage: all 47 placeholder IDs, 86 anchor IDs, 26 millwork IDs and 32 opening IDs from `specs/l*.json` exist in the corresponding model and GLB. No leading-`_` scratch parts; no `.001` duplicate names; no identical/duplicate bounding-box pairs within a GLB.
- Cross-floor naming: `LIGHT_ANCHOR_Stairs_Downlight_01` and `LIGHT_ANCHOR_Stairs_Downlight_02` exist in both L1 and L3 (84 unique anchor IDs across 86 anchor instances; each GLB is internally unique). No other name collisions exist across the three floors. If all floors are imported into one Blender file, prefix the L3 stair markers with `L3_` (or accept Blender's `.001` suffix on those two objects) to keep names unambiguous.
- Lint advisories are `warn` severity only (no errors; strict checks passed): L1 3 `EXTREME_ASPECT` (`LIGHT_ANCHOR_Kitchen_Strip_01`, `LIGHT_ANCHOR_Kitchen_Strip_02`, `LIGHT_ANCHOR_Living_Cove_01`); L2 1 `THIN_WALL` (`arch_L2_Balcony_Railing_W_Glass`) and 2 `EXTREME_ASPECT` (`arch_L2_Balcony_Railing_W_TopRail`, `arch_L2_Stairwell_Handrail_PostHigh`); L3 4 `THIN_WALL` (`arch_L3_Balcony_Rail_Glass_North`, `arch_L3_Balcony_Rail_Glass_South`, `arch_L3_MasterBedroom_Ceiling_Plaster`, `arch_L3_MasterBedroom_Floor`) and 9 `EXTREME_ASPECT` (`arch_L3_Balcony_Rail_Glass_North`, `arch_L3_Balcony_Rail_Glass_South`, `arch_L3_Balcony_Rail_Top_North`, `arch_L3_Balcony_Rail_Top_South`, `arch_L3_Balcony_Rail_Top_West`, `LIGHT_ANCHOR_MasterBed_Cove_01`, `LIGHT_ANCHOR_MasterBed_Cove_02`, `LIGHT_ANCHOR_WIWMaster_Strip_01`, `LIGHT_ANCHOR_WIWMaster_Strip_02`). These are expected for thin glass railings, floor/ceiling panels and LED/cove markers; none are blocking.
- L2 opening count is **14** in `specs/l2-first-floor.json`, the model and this handoff; it includes the assumed `open_L2_JuniorBed_Door` added on X=5730 (M1.2 spec fix, `OQ-020`). `docs/ROOM_SPECS.md` matches this count.

## Export manifest

Bounds are scene-local (origin = floor SW outer corner at FFL), exact from `sculta inspect` on the GLBs (metres) and `sculta eval` (millimetres). L3's Z range includes the stair flight descending below its FFL; L1/L2 include the slab at the top of the scene.

| Floor | Scene unit | Sculta script | GLB | Scene unit | Parts count | Bounds (X × Y × Z) | GLB size | Preview paths | Exported | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L1 Ground Floor | `ground-floor` (8 rooms) | `models/l1/ground-floor/ground-floor.sculta` | `exports/blender/l1-ground-floor.glb` | mm (model) / m (GLB) | 146 = 84 `arch_*` (incl. 9 built-ins) + 12 `open_*` + 19 `furn_PLACEHOLDER_*` + 31 `LIGHT_ANCHOR_*` | mm: X 0..16690, Y 0..6705, Z −40..3400 (size 16690 × 6705 × 3440); m: 16.690 × 6.705 × 3.440 | 143,652 B | `exports/previews/l1-ground-floor.png` (1400×1400 iso), `l1-ground-floor-plan.png` (1500×1500), `l1-ground-floor-eye.png` (1400×933) | 2026-12-25 | M1 complete — ready for M2 |
| L2 First Floor | `first-floor` (13 rooms) | `models/l2/first-floor/first-floor.sculta` | `exports/blender/l2-first-floor.glb` | mm (model) / m (GLB) | 164 = 98 `arch_*` (incl. 12 built-ins) + 14 `open_*` + 18 `furn_PLACEHOLDER_*` + 34 `LIGHT_ANCHOR_*` | mm: X 0..14760, Y 0..6705, Z −40..3150 (size 14760 × 6705 × 3190); m: 14.760 × 6.705 × 3.190 | 153,208 B | `exports/previews/l2-first-floor.png` (1400×1400 iso), `l2-first-floor-plan.png` (1500×1500), `l2-first-floor-eye.png` (1500×1000) | 2026-12-25 | M1 complete — ready for M2 |
| L3 Second Floor | `second-floor` (10 rooms) | `models/l3/second-floor/second-floor.sculta` | `exports/blender/l3-second-floor.glb` | mm (model) / m (GLB) | 98 = 61 `arch_*` (incl. 5 built-ins) + 6 `open_*` + 10 `furn_PLACEHOLDER_*` + 21 `LIGHT_ANCHOR_*` | mm: X 0..14835, Y 0..6705, Z −3150..3650 (size 14835 × 6705 × 6800); m: 14.835 × 6.705 × 6.800 | 110,048 B | `exports/previews/l3-second-floor.png` (1400×1400 iso), `l3-second-floor-plan.png` (1500×1500), `l3-second-floor-eye.png` (1400×900) | 2026-12-25 | M1 complete — ready for M2 |

Notes: L1/L2/L3 model extents are 16690 × 6705, 14760 × 6705, 14835 × 6705 mm. Floor build-up parts (`*_Floor`) sit at Z −40..0 mm below the local FFL; the overhead structural zone is `*_Slab*` at Z +3250..+3400 mm (L1) and +3000..+3150 mm (L2/L3). L3 adds roof slabs at +3000..+3150 mm and parapets to +3650 mm.

## Import, axes & units

1. Open Blender and create or open the M2 scene. Set **Scene Properties → Units**: Unit System `Metric`, Unit Scale `1.0`, Length `Metres` (switch display to Millimetres for spec checks if useful; never rescale the scene).
2. Import each GLB with **`File → Import → glTF 2.0 (.glb/.gltf)`**, one floor per import: `exports/blender/l1-ground-floor.glb`, `l2-first-floor.glb`, `l3-second-floor.glb`.
3. Sculta models are Z-up in mm; `sculta` GLB export writes metres and converts Z-up to glTF Y-up; Blender's glTF importer converts back to Z-up. After import, verify orientation (X east/width, Y north/depth, Z up), scale (no scale/rotation on imported roots beyond the importer conversion) and overall dimensions against the manifest table before starting lookdev.
4. Each floor scene has its local origin at the plan SW outer corner at that floor's FFL (`Z = 0`). To assemble the whole house, keep X/Y origins coincident and offset the floor collections only in Z:

| Floor | Suggested collection | Local origin | Blender collection Z offset | World FFL | Expected local Z bounds (m) | Expected world Z bounds (m) |
| --- | --- | --- | --- | --- | --- | --- |
| L1 Ground | `L1_GroundFloor` | plan SW outer corner @ L1 FFL | `0.000 m` | 0 mm | −0.040 .. +3.400 | −0.040 .. +3.400 |
| L2 First | `L2_FirstFloor` | plan SW outer corner @ L2 FFL | `+3.400 m` | +3400 mm | −0.040 .. +3.150 | +3.360 .. +6.550 |
| L3 Second | `L3_SecondFloor` | plan SW outer corner @ L3 FFL | `+6.550 m` | +6550 mm | −3.150 .. +3.650 | +3.400 .. +10.200 |

5. **Cross-floor stacking caveat:** each GLB is self-contained and includes its floor finish (Z −40..0 mm) plus the slab above (L1 to +3400 mm; L2/L3 to +3150 mm). When stacked at the offsets above, the lower scene's `*_Slab*` top and the next scene's `*_Floor` top are coplanar at the upper FFL and their 40 mm bands overlap (e.g. L1 slab top and L2 floor top both at +3.400 m; L2 slab top and L3 floor top both at +6.550 m). Do not render both coincident layers in the same shot: for whole-house assembly hide the lower-floor `*_Slab*` overhead where covered by the upper floor, or hide the upper-floor finish for that shot. Within any single GLB there are no duplicate part names or identical overlapping bounding boxes.
6. Keep object names intact. Organise objects into per-floor collections, and create per-room swap collections named `furn_swap_<room>` (for example `furn_swap_l1_living-dining-entry`), or one swap collection per floor if you prefer — either is acceptable provided each placeholder is isolated from `arch_*`/`open_*`. Create a `light_anchors` collection for the `LIGHT_ANCHOR_*` markers while replacing them.
7. Replace every `LIGHT_ANCHOR_*` marker mesh with a Cycles light at the same location using the schedule below, then hide/delete the marker meshes. Keep `arch_*` and `open_*`; replace only `furn_PLACEHOLDER_*`.
8. Sculta preview materials are blockout readability only. Author Cycles materials in Blender; do not rely on imported preview colours or roughness.

### Naming & keep-list rules

| Pattern | Action | Notes |
| --- | --- | --- |
| `arch_*` (walls, floors, slabs, soffits, ceilings, columns, stairs, railings, roof/parapet, built-ins) | **Keep** all; assign Cycles materials | Includes `*_Ceiling_Plaster`, `*_Bulkhead*`, `*_Slab*` / `*_Slab_Soffit`, `*_Floor` and all millwork built-ins (shoe/TV cabinets, kitchen counters/island/tall unit, laundry counter/tall cabinet, wardrobe racks/partitions, vanities, mirror cabinets). Do **not** delete `*_Ceiling_Plaster`; assign plaster material and only hide for a deliberate camera cutaway. |
| `open_*` | **Keep** all | Thin (24–25 mm) opening infill panels for doors, windows, sliders and openings. Assign glazing/glass, frame and door-leaf materials; add frames/handles/balustrade detail in M2 if required. Do not delete openings. |
| `furn_PLACEHOLDER_*` | **Replace** under M2 | 47 placeholders (L1 19, L2 18, L3 10). Move to `furn_swap_<room>`, position the M2 asset at/within the as-built footprint, then hide/delete the placeholder. Record asset, source and licence in the replacement map. |
| `LIGHT_ANCHOR_*` | **Replace** with Cycles lights; delete/hide markers | 86 anchors (L1 31, L2 34, L3 21); 81 become luminaires and 5 exhaust anchors become vents/no light. See the light schedule. |
| Leading `_` names / `.001` suffixes | **None** allowed | No scratch parts exist in M1; avoid introducing duplicates when importing (import each floor once). Only cross-floor collision: L1 and L3 both have `LIGHT_ANCHOR_Stairs_Downlight_01/02`; prefix the L3 pair when both floors share one file. |

## Replacement map — all 47 `furn_PLACEHOLDER_*`

`W × D × H` is the spec footprint (`specs/l*.json`) except where the note states an as-built change; the **as-built center** is the actual bounding-box centre in floor-local millimetres read from the evaluated M1 scene (use it or the GLB transform as placement truth). Most placeholders were shifted from spec centres by the M1.3 blockout for wall/opening clearance; dimensions are unchanged except `furn_PLACEHOLDER_Shower_Bath1` (trimmed to 880 × 850). `M2 asset / source / license` is `Open — TBD for M2` for every row: choose the asset in M2, then fill in the asset name, source and licence.

| Placeholder (`furn_*`) | Floor / room | W × D × H (mm) | As-built center (x, y, z mm) | Suggested replacement category | M2 asset / source / license | Note |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Sofa_LShape` | L1 Ground Floor / `living-dining-entry` | 2800 × 1800 × 750 | [8400, 2250, 375] | Sofa — L-shaped modular | Open — TBD for M2 | M1.3 shift 500 mm north of spec for wall clearance. |
| `furn_PLACEHOLDER_TV` | L1 Ground Floor / `living-dining-entry` | 1400 × 80 × 800 | [8500, 700, 1250] | TV — 65–75 in panel | Open — TBD for M2 | M1.3 shifted ~570 mm north of spec to clear wall face. |
| `furn_PLACEHOLDER_CoffeeTable` | L1 Ground Floor / `living-dining-entry` | 1100 × 600 × 400 | [8600, 1045, 200] | Coffee table | Open — TBD for M2 | M1.3 shift 445 mm north; sits in front of sofa. |
| `furn_PLACEHOLDER_DiningTable` | L1 Ground Floor / `living-dining-entry` | 1000 × 1800 × 750 | [11625, 1700, 375] | Dining table — 6 seat | Open — TBD for M2 | M1.3 shift 225 mm from spec center [11400, 1700, 375]. |
| `furn_PLACEHOLDER_DiningChair_01` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [10735, 1200, 450] | Dining chair | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_DiningChair_02` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [10735, 2200, 450] | Dining chair | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_DiningChair_03` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [12355, 1200, 450] | Dining chair | Open — TBD for M2 | M1.3 shift 335 mm from spec center [12020, 1200, 450]. |
| `furn_PLACEHOLDER_DiningChair_04` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [12355, 2200, 450] | Dining chair | Open — TBD for M2 | M1.3 shift 335 mm from spec center [12020, 2200, 450]. |
| `furn_PLACEHOLDER_DiningChair_05` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [11625, 570, 450] | Dining chair | Open — TBD for M2 | M1.3 shift 239 mm from spec center [11400, 650, 450]. |
| `furn_PLACEHOLDER_DiningChair_06` | L1 Ground Floor / `living-dining-entry` | 450 × 450 × 900 | [11625, 2830, 450] | Dining chair | Open — TBD for M2 | M1.3 shift 239 mm from spec center [11400, 2750, 450]. |
| `furn_PLACEHOLDER_BarStool_01` | L1 Ground Floor / `kitchen` | 380 × 380 × 700 | [12780, 1300, 350] | Bar stool / counter stool | Open — TBD for M2 | M1.3 shift 300 mm from spec center [12480, 1300, 350]. |
| `furn_PLACEHOLDER_BarStool_02` | L1 Ground Floor / `kitchen` | 380 × 380 × 700 | [12780, 1850, 350] | Bar stool / counter stool | Open — TBD for M2 | M1.3 shift 300 mm from spec center [12480, 1850, 350]. |
| `furn_PLACEHOLDER_Fridge` | L1 Ground Floor / `kitchen` | 850 × 590 × 1800 | [13750, 3670, 900] | Refrigerator | Open — TBD for M2 | M1.3 shift 85 mm from spec center [13750, 3755, 900]. |
| `furn_PLACEHOLDER_SofaBed` | L1 Ground Floor / `bedroom-1` | 2000 × 900 × 850 | [13130, 6050, 425] | Sofa bed / sleeper sofa | Open — TBD for M2 | M1.3 shift 161 mm from spec center [13150, 6210, 425]. |
| `furn_PLACEHOLDER_Armchair_01` | L1 Ground Floor / `bedroom-1` | 750 × 750 × 750 | [11644, 5520, 375] | Armchair / lounge chair | Open — TBD for M2 | M1.3 shift ~733 mm from spec; rot −20°. |
| `furn_PLACEHOLDER_Armchair_02` | L1 Ground Floor / `bedroom-1` | 750 × 750 × 750 | [12660, 5136, 375] | Armchair / lounge chair | Open — TBD for M2 | M1.3 shift ~736 mm from spec; rot +15°. |
| `furn_PLACEHOLDER_SideTable_Bedroom1` | L1 Ground Floor / `bedroom-1` | 450 × 450 × 500 | [11900, 6275, 250] | Side table | Open — TBD for M2 | M1.3 shift 965 mm from spec center [11400, 5450, 250]. |
| `furn_PLACEHOLDER_WC_Bath1` | L1 Ground Floor / `bath-1` | 380 × 650 × 420 | [16290, 4700, 420] | WC — wall-hung | Open — TBD for M2 | M1.3 shift 794 mm from spec center [15500, 4780, 420]. |
| `furn_PLACEHOLDER_Shower_Bath1` | L1 Ground Floor / `bath-1` | 900 × 1000 × 2000 | [14730, 4550, 1000] | Shower enclosure — glass | Open — TBD for M2 | As-built 880×850×2000 at [14730,4550,1000]; trimmed to fit bath-1 (OQ-021). |
| `furn_PLACEHOLDER_WC_JuniorBath` | L2 First Floor / `junior-master-bath` | 550 × 380 × 420 | [2010, 4600, 420] | WC — wall-hung | Open — TBD for M2 | M1.3 shift 105 mm from spec center [1905, 4600, 420]. |
| `furn_PLACEHOLDER_Shower_JuniorBath` | L2 First Floor / `junior-master-bath` | 900 × 900 × 2000 | [2185, 6050, 1000] | Shower enclosure — glass | Open — TBD for M2 | M1.3 shift 230 mm from spec center [2080, 6255, 1000]. |
| `furn_PLACEHOLDER_Bed_JuniorMaster` | L2 First Floor / `junior-master-bedroom` | 1800 × 2000 × 600 | [2635, 2825, 300] | Bed — queen | Open — TBD for M2 | M1.3 shift 307 mm from spec center [2600, 3130, 300]. |
| `furn_PLACEHOLDER_StudyTable_Junior` | L2 First Floor / `junior-master-bedroom` | 600 × 1200 × 750 | [5350, 900, 375] | Desk / study table | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_StudyChair_Junior` | L2 First Floor / `junior-master-bedroom` | 500 × 500 × 850 | [4795, 900, 425] | Desk / study chair | Open — TBD for M2 | M1.3 shift 105 mm from spec center [4900, 900, 425]. |
| `furn_PLACEHOLDER_Fridge_Laundry` | L2 First Floor / `family-hall` | 800 × 700 × 1800 | [6215, 3752, 900] | Refrigerator | Open — TBD for M2 | M1.3 shift 115 mm from spec center [6300, 3830, 900]. |
| `furn_PLACEHOLDER_Washer` | L2 First Floor / `family-hall` | 600 × 650 × 850 | [8130, 1840, 425] | Washer — front load (stacked) | Open — TBD for M2 | As-built stacked at [8130,1840], z 0..850; dryer above, z 850..1700 (M1.3). |
| `furn_PLACEHOLDER_Dryer` | L2 First Floor / `family-hall` | 600 × 650 × 850 | [8130, 1840, 1275] | Dryer — heat pump (stacked) | Open — TBD for M2 | As-built stacked above washer at [8130,1840], z 850..1700 (M1.3). |
| `furn_PLACEHOLDER_BunkBed` | L2 First Floor / `bedroom-2` | 2000 × 900 × 1800 | [10400, 6050, 900] | Bunk bed | Open — TBD for M2 | M1.3 shift 205 mm from spec center [10400, 6255, 900]. |
| `furn_PLACEHOLDER_StudyTable_02` | L2 First Floor / `bedroom-2` | 700 × 900 × 750 | [13375, 5900, 375] | Desk / study table | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_StudyChair_02` | L2 First Floor / `bedroom-2` | 500 × 500 × 850 | [12770, 5900, 425] | Desk / study chair | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_Bed_Bedroom3` | L2 First Floor / `bedroom-3` | 1000 × 2000 × 600 | [10800, 1750, 300] | Bed — single | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_StudyTable_03` | L2 First Floor / `bedroom-3` | 700 × 1200 × 750 | [13375, 900, 375] | Desk / study table | Open — TBD for M2 | M1.3 shift 75 mm from spec center [13450, 900, 375]. |
| `furn_PLACEHOLDER_StudyChair_03` | L2 First Floor / `bedroom-3` | 500 × 500 × 850 | [12770, 900, 425] | Desk / study chair | Open — TBD for M2 | M1.3 shift 130 mm from spec center [12900, 900, 425]. |
| `furn_PLACEHOLDER_WC_Bath2` | L2 First Floor / `bath-2` | 600 × 380 × 420 | [14255, 4600, 420] | WC — wall-hung | Open — TBD for M2 | M1.3 shift 205 mm from spec center [14460, 4600, 420]. |
| `furn_PLACEHOLDER_Shower_Bath2` | L2 First Floor / `bath-2` | 1000 × 900 × 2000 | [14060, 3910, 1000] | Shower enclosure — glass | Open — TBD for M2 | M1.3 shift 200 mm from spec center [14260, 3905, 1000]. |
| `furn_PLACEHOLDER_WC_Bath3` | L2 First Floor / `bath-3` | 600 × 380 × 420 | [14255, 2200, 420] | WC — wall-hung | Open — TBD for M2 | M1.3 shift 254 mm from spec center [14460, 2350, 420]. |
| `furn_PLACEHOLDER_Shower_Bath3` | L2 First Floor / `bath-3` | 960 × 900 × 2000 | [14075, 2850, 1000] | Shower enclosure — glass | Open — TBD for M2 | M1.3 shift 257 mm from spec center [14280, 3005, 1000]. |
| `furn_PLACEHOLDER_Ottoman` | L3 Second Floor / `wiw-master` | 900 × 900 × 450 | [9600, 5000, 225] | Ottoman | Open — TBD for M2 | Spec-placed; keep replacement within placeholder envelope. |
| `furn_PLACEHOLDER_Bed_King` | L3 Second Floor / `master-bedroom` | 1800 × 2000 × 600 | [8600, 1205, 300] | Bed — king with headboard | Open — TBD for M2 | M1.3 shift 205 mm from spec center [8600, 1000, 300]. |
| `furn_PLACEHOLDER_BedsideTable_01` | L3 Second Floor / `master-bedroom` | 450 × 450 × 500 | [7450, 430, 250] | Bedside table / nightstand | Open — TBD for M2 | M1.3 shift 80 mm from spec center [7450, 350, 250]. |
| `furn_PLACEHOLDER_BedsideTable_02` | L3 Second Floor / `master-bedroom` | 450 × 450 × 500 | [9750, 430, 250] | Bedside table / nightstand | Open — TBD for M2 | M1.3 shift 80 mm from spec center [9750, 350, 250]. |
| `furn_PLACEHOLDER_StudyTable_Master` | L3 Second Floor / `master-bedroom` | 1100 × 600 × 750 | [11600, 505, 375] | Desk / study table — long | Open — TBD for M2 | M1.3 shift 155 mm from spec center [11600, 350, 375]. |
| `furn_PLACEHOLDER_StudyChair_Master_01` | L3 Second Floor / `master-bedroom` | 450 × 450 × 800 | [11300, 1035, 400] | Desk / study chair | Open — TBD for M2 | M1.3 shift 235 mm from spec center [11300, 800, 400]. |
| `furn_PLACEHOLDER_StudyChair_Master_02` | L3 Second Floor / `master-bedroom` | 450 × 450 × 800 | [11900, 1035, 400] | Desk / study chair | Open — TBD for M2 | M1.3 shift 235 mm from spec center [11900, 800, 400]. |
| `furn_PLACEHOLDER_TV_Master` | L3 Second Floor / `master-bedroom` | 1400 × 80 × 800 | [9800, 3580, 1250] | TV — 65–75 in panel | Open — TBD for M2 | M1.3 shift 80 mm from spec center [9800, 3660, 1250]. |
| `furn_PLACEHOLDER_WC_MasterBath` | L3 Second Floor / `master-bath` | 600 × 380 × 420 | [13425, 3850, 420] | WC — wall-hung | Open — TBD for M2 | M1.3 shift 205 mm from spec center [13630, 3850, 420]. |
| `furn_PLACEHOLDER_Shower_MasterBath` | L3 Second Floor / `master-bath` | 730 × 800 × 2000 | [13360, 2860, 1000] | Shower enclosure — glass | Open — TBD for M2 | M1.3 shift 290 mm from spec center [13565, 2655, 1000]. |

**Swap procedure:** count check = 47 rows (L1 19, L2 18, L3 10). Replace each placeholder in place, keep the furniture clear of door swings, sliders, wardrobes and each other, and verify bathroom fixtures against OQ-009/OQ-012/OQ-021. Record each chosen asset, source URL and licence in the last column when the swap is made.

**Keep-list for millwork (`arch_*`, 26 items; do not swap):** L1 9 built-ins (`arch_L1_Shoe_Cabinet`, `arch_L1_TV_Cabinet`, `arch_L1_Entry_Partition`, `arch_L1_Kitchen_Counter_South`, `arch_L1_Kitchen_Counter_East`, `arch_L1_Kitchen_Island`, `arch_L1_Kitchen_TallUnit`, `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`); L2 12 built-ins (`arch_L2_JuniorBath_Vanity`, `arch_L2_JuniorBath_MirrorCabinet`, `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E`, `arch_L2_Laundry_Counter`, `arch_L2_Laundry_TallCabinet`, `arch_L2_Bedroom2_Wardrobe_W`, `arch_L2_Bedroom3_Wardrobe_W`, `arch_L2_Bath2_Vanity`, `arch_L2_Bath2_MirrorCabinet`, `arch_L2_Bath3_Vanity`, `arch_L2_Bath3_MirrorCabinet`); L3 5 built-ins (`arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W`, `arch_L3_Master_TV_Partition`, `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet`). These are permanent millwork: keep geometry and assign timber/stone/mirror/laminate Cycles materials.

## Light anchors & Cycles light plan — all 86 `LIGHT_ANCHOR_*`

The anchors are assumed positions from the moodboard lighting intent (GA-011 / OQ-015; no reflected-ceiling plan was supplied). In M2 replace each marker with a Cycles light at the same location — these positions are the contract. Counts: **downlight 58, pendant 3, linear_cove 6, led_strip 7, track 2, wall_light 5, exhaust 5 = 86 anchors** (81 luminaires + 5 exhaust markers with no light). Warm white 2700–3000 K across all fixtures per GA-014; use moisture-rated fittings in bathrooms.

| Anchor type | Count | Suggested Cycles light | Placement / notes |
| --- | --- | --- | --- |
| `downlight` | 58 | Spot light with narrow beam (or small Area disc) at the anchor | 2700–3000 K; recessed ceiling downlight; moisture-rated in `bath-1`, `junior-master-bath`, `bath-2`, `bath-3`, `master-bath` |
| `pendant` | 3 | Point or small Area light, 2700 K | L1 kitchen island domes; drop ~700 mm from FCH anchor to shade at z ≈ 2400 mm |
| `linear_cove` | 6 | Area light or emissive strip, 2700–3000 K | Concealed in cove / curtain pelmet at FCH; aim into cove, not camera |
| `led_strip` | 7 | Area light or emissive strip, 2700–3000 K | Under-cabinet / millwork rack strips; z_ref `counter` or `millwork` |
| `track` | 2 | Spot light(s), 3000 K | Black track with spot heads (L1 living, L3 master bedroom); one or more heads per anchor |
| `wall_light` | 5 | Small Area light or emissive strip, 2700–3000 K | Mirror-cabinet LED backlight; z_ref `wall` |
| `exhaust` | 5 | **No light** — delete marker or keep as vent object | Ceiling exhaust; do not create a Cycles lamp |
| **Total** | **86** | **81 luminaires** | Replace/hide all `LIGHT_ANCHOR_*` marker meshes before final renders |

Positions are floor-local mm; **world Z = local Z + FFL** (L1 +0, L2 +3400, L3 +6550). `z_ref` records the datum: `FCH` = finished ceiling height, `wall`, `counter` or `millwork`. In each per-floor schedule below, the section heading gives the floor and the `Room` column gives the room ID; the Floor / room pair is therefore `L1`/`L2`/`L3` plus that room.

### L1 Ground Floor — 31 anchors (local origin = floor FFL; world Z = 0 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Living_Downlight_01` | `living-dining-entry` | downlight | [7300, 1300, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_02` | `living-dining-entry` | downlight | [7300, 3200, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_03` | `living-dining-entry` | downlight | [8600, 1300, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_04` | `living-dining-entry` | downlight | [8600, 3200, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_05` | `living-dining-entry` | downlight | [9900, 1300, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Downlight_06` | `living-dining-entry` | downlight | [9900, 3200, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Living_Cove_01` | `living-dining-entry` | linear_cove | [8500, 150, 3000] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Living_Track_01` | `living-dining-entry` | track | [8600, 2600, 3000] | FCH | Spot light(s), 3000 K |
| `LIGHT_ANCHOR_Dining_Downlight_01` | `living-dining-entry` | downlight | [11200, 1200, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Dining_Downlight_02` | `living-dining-entry` | downlight | [11200, 2200, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Entry_Downlight_01` | `living-dining-entry` | downlight | [6600, 4600, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Utility_Downlight_01` | `utility` | downlight | [7070, 6105, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [8700, 5850, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [9900, 5850, 3000] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_01` | `kitchen` | downlight | [12200, 1000, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_02` | `kitchen` | downlight | [12200, 3000, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_03` | `kitchen` | downlight | [14200, 1200, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Downlight_04` | `kitchen` | downlight | [14200, 2700, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Kitchen_Pendant_01` | `kitchen` | pendant | [13100, 1150, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Pendant_02` | `kitchen` | pendant | [13100, 1560, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Pendant_03` | `kitchen` | pendant | [13100, 1970, 3100] | FCH | Point or small Area, 2700 K; drop ~700 mm to shade (kitchen pendants) |
| `LIGHT_ANCHOR_Kitchen_Strip_01` | `kitchen` | led_strip | [14200, 320, 900] | counter | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Kitchen_Strip_02` | `kitchen` | led_strip | [16340, 1400, 900] | counter | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bedroom1_Downlight_01` | `bedroom-1` | downlight | [11800, 4500, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_02` | `bedroom-1` | downlight | [13000, 4800, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_03` | `bedroom-1` | downlight | [13150, 6100, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom1_Downlight_04` | `bedroom-1` | downlight | [15200, 5950, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Downlight_01` | `bath-1` | downlight | [14800, 4550, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Downlight_02` | `bath-1` | downlight | [16000, 4550, 3100] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath1_Exhaust_01` | `bath-1` | exhaust | [15750, 4575, 3100] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath1_MirrorLED_01` | `bath-1` | wall_light | [14800, 5040, 2050] | wall | Small Area / emissive strip, 2700–3000 K |

### L2 First Floor — 34 anchors (local origin = floor FFL; world Z = +3400 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_JuniorBath_Downlight_01` | `junior-master-bath` | downlight | [2400, 4500, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBath_Downlight_02` | `junior-master-bath` | downlight | [2400, 6000, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBath_Exhaust_01` | `junior-master-bath` | exhaust | [2200, 6255, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_JuniorBath_MirrorLED_01` | `junior-master-bath` | wall_light | [3470, 5000, 2100] | wall | Small Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWJunior_Downlight_01` | `wiw-junior` | downlight | [4600, 5200, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWJunior_Strip_01` | `wiw-junior` | led_strip | [4640, 6300, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWJunior_Strip_02` | `wiw-junior` | led_strip | [5455, 5225, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_JuniorBed_Downlight_01` | `junior-master-bedroom` | downlight | [2500, 1500, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_02` | `junior-master-bedroom` | downlight | [3600, 1500, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_03` | `junior-master-bedroom` | downlight | [2500, 3200, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Downlight_04` | `junior-master-bedroom` | downlight | [4500, 2600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_JuniorBed_Cove_01` | `junior-master-bedroom` | linear_cove | [3680, 120, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_FamilyHall_Downlight_01` | `family-hall` | downlight | [6600, 2500, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_FamilyHall_Downlight_02` | `family-hall` | downlight | [7600, 2300, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_FamilyHall_Strip_01` | `family-hall` | led_strip | [6925, 380, 1500] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Stairwell_Downlight_01` | `stairwell` | downlight | [6400, 5400, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairwell_Downlight_02` | `stairwell` | downlight | [7600, 5400, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_01` | `bedroom-2` | downlight | [9500, 4600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_02` | `bedroom-2` | downlight | [11100, 4600, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_03` | `bedroom-2` | downlight | [10000, 5900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Downlight_04` | `bedroom-2` | downlight | [12000, 5900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom2_Cove_01` | `bedroom-2` | linear_cove | [11250, 6630, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bath2_Downlight_01` | `bath-2` | downlight | [12700, 4700, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath2_Downlight_02` | `bath-2` | downlight | [13000, 3800, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath2_Exhaust_01` | `bath-2` | exhaust | [13600, 4200, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath2_MirrorLED_01` | `bath-2` | wall_light | [12975, 3500, 2050] | wall | Small Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bedroom3_Downlight_01` | `bedroom-3` | downlight | [9800, 1700, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Downlight_02` | `bedroom-3` | downlight | [11500, 1700, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Downlight_03` | `bedroom-3` | downlight | [13200, 900, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bedroom3_Cove_01` | `bedroom-3` | linear_cove | [10800, 3380, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_Bath3_Downlight_01` | `bath-3` | downlight | [12800, 2900, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath3_Downlight_02` | `bath-3` | downlight | [13400, 2900, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Bath3_Exhaust_01` | `bath-3` | exhaust | [14000, 3000, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_Bath3_MirrorLED_01` | `bath-3` | wall_light | [13400, 1880, 2050] | wall | Small Area / emissive strip, 2700–3000 K |

### L3 Second Floor — 21 anchors (local origin = floor FFL; world Z = +6550 mm)

| Anchor ID | Room | Type | Position (x, y, z) mm | z_ref | Suggested Cycles light |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [4500, 5300, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [6200, 5300, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_01` | `wiw-master` | downlight | [9000, 5100, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_02` | `wiw-master` | downlight | [10100, 5100, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_03` | `wiw-master` | downlight | [11000, 4600, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Downlight_04` | `wiw-master` | downlight | [8700, 4500, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_WIWMaster_Strip_01` | `wiw-master` | led_strip | [9375, 6250, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_WIWMaster_Strip_02` | `wiw-master` | led_strip | [7705, 5100, 2300] | millwork | Area / emissive strip, 2700–3000 K |
| `LIGHT_ANCHOR_MasterBed_Downlight_01` | `master-bedroom` | downlight | [5300, 1300, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_02` | `master-bedroom` | downlight | [5300, 3200, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_03` | `master-bedroom` | downlight | [7300, 2400, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_04` | `master-bedroom` | downlight | [10200, 2400, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_05` | `master-bedroom` | downlight | [11200, 1300, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Downlight_06` | `master-bedroom` | downlight | [11200, 3100, 2750] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBed_Cove_01` | `master-bedroom` | linear_cove | [8440, 150, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_MasterBed_Cove_02` | `master-bedroom` | linear_cove | [9800, 3700, 2750] | FCH | Area / emissive cove strip, 2700–3000 K |
| `LIGHT_ANCHOR_MasterBed_Track_01` | `master-bedroom` | track | [8500, 2500, 2750] | FCH | Spot light(s), 3000 K |
| `LIGHT_ANCHOR_MasterBath_Downlight_01` | `master-bath` | downlight | [12900, 3300, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBath_Downlight_02` | `master-bath` | downlight | [13100, 4650, 2850] | FCH | Spot (narrow) or small Area, 2700–3000 K, at anchor |
| `LIGHT_ANCHOR_MasterBath_Exhaust_01` | `master-bath` | exhaust | [12950, 3700, 2850] | FCH | No light — delete marker or keep as vent |
| `LIGHT_ANCHOR_MasterBath_MirrorLED_01` | `master-bath` | wall_light | [13290, 5030, 2050] | wall | Small Area / emissive strip, 2700–3000 K |

## Camera list

### M1 preview cameras (validated; reuse as M2 starting points)

Eye and target are floor-local mm; world coordinates add the floor's FFL Z offset (X/Y unchanged). `up = [0, 0, 1]` for all three. All three `-eye.png` previews exist in `exports/previews/` (status Done for M1).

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

# Plan section preview (1500 x 1500)
sculta render --scene --view top --mode section --size 1500 \
  --out exports/previews/<floor>-plan.png models/<floor-path>/<file>.sculta
```

### M2 cameras

M2 final/hero cameras are **Open** — add approved cameras in Blender during M2, using the eye cameras above as the first framing pass and one or more additional room views (living/dining, kitchen island pendants, bathrooms, bedrooms, L3 master suite). Record the final camera list, focal length and resolution in this section when approved; run `sculta render` again only if a Sculta preview of the same camera is needed.

## Blender setup checklist

- [ ] **Blender version / device:** record Blender version when M2 starts — `Pending M2`; Cycles device `Pending M2` (benchmark available GPU vs CPU; record the chosen device).
- [ ] **Units:** Metric, Unit Scale `1.0`, Length `Metres` (mm display optional); rotation degrees; no rescaling on import.
- [ ] **Collections:** per-floor collections (`L1_GroundFloor`, `L2_FirstFloor`, `L3_SecondFloor`), per-room `furn_swap_<room>` (or per-floor swap) collections, and a `light_anchors` collection while markers are replaced.
- [ ] **Cleanup:** purge orphan data (unused meshes/materials) after imports; verify all object names are intact and no `.001` suffixes exist on tracked objects.
- [ ] **Renderer:** Cycles; samples **64 preview / 512 final** (recommended starting values); adaptive sampling on; denoise **on** with **OIDN** (OpenImageDenoise); preview and final denoise enabled.
- [ ] **Color management:** view transform **AgX**; look `Pending M2` (recommended starting point: `AgX - Medium High Contrast` or `None`; record chosen look); exposure `0.0`; gamma `1.0`.
- [ ] **World:** HDRI / sky source `Pending M2` (licence-cleared); strength recommended start `0.6` then tune (record final); colour `Pending M2`; add a Sun (daylight) aligned through the west/east openings, strength/angle `Pending M2`.
- [ ] **Materials:** author Cycles materials from the design palette in `docs/ROOM_SPECS.md` and GA-014; do not rely on Sculta preview materials. Assign plaster to `*_Ceiling_Plaster` (keep parts), glazing/glass and frame materials to `open_*`, timber/stone/mirror to built-ins and floors/walls as appropriate.
- [ ] **Lights:** implement the 86-anchor schedule (81 luminaires, 5 exhaust markers as vents/no light); hide/delete marker meshes; check pendants hang ~700 mm below the anchor for the kitchen domes.
- [ ] **Geometry checks:** verify no z-fighting; if stacking floors, resolve the cross-floor coplanar slab/floor overlap described in *Import, axes & units*.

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
- [ ] Collections per floor and per-room `furn_swap_<room>` (or per-floor swap) created; `arch_*` and `open_*` kept, `*_Ceiling_Plaster` retained and plastered.
- [ ] All 47 `furn_PLACEHOLDER_*` swapped or hidden after replacement; the replacement map is updated with chosen asset, source, licence and status for each row; fixtures clear door swings/each other and wet-area layouts are checked.
- [ ] All 86 light anchors resolved: 81 Cycles luminaires placed per schedule, 5 exhaust markers treated as vents/no light, and all marker meshes hidden/deleted.
- [ ] Cycles materials authored in Blender (no reliance on Sculta preview materials); glass/glazing assigned to `open_*`.
- [ ] World/sun/HDRI recorded; Cycles settings recorded (engine, device, samples, denoise, AgX, look, exposure).
- [ ] Approved camera list recorded and each final camera rendered at the final preset; renders reviewed against the design PDFs.
- [ ] `.blend` and final renders saved under `exports/` (or an agreed path); any new binary pattern added to `.gitattributes` first and verified with `git lfs ls-files` and `git lfs fsck` before commit.
- [ ] Open questions below resolved or carried as documented assumptions in `docs/ASSUMPTIONS.md`; README and this handoff updated to M2 complete.

## Open issues & sign-off

All 22 open questions are logged in `docs/ASSUMPTIONS.md` (status `Open`, designer via Main). **None block importing or rendering the M1 geometry**; they affect fidelity and should be confirmed before final M2 lookdev/furniture sign-off. Highest-impact items: opening/door positions and sizes (OQ-001–003, OQ-008–010, OQ-012–014, OQ-020), L1 bath-1 layout/shower trim (OQ-021), L3 WIW rack/window conflict (OQ-022), void/AC-ledge extents (OQ-006, OQ-007, OQ-017), and wall thicknesses/columns (OQ-019). L2 WIW rack trim and laundry stack are M1.3 as-built caveats (table below).

### M1.3 as-built caveats to confirm

| Item | As-built | Reason / linked question | Status |
| --- | --- | --- | --- |
| L1 `furn_PLACEHOLDER_Shower_Bath1` | 880 × 850 × 2000 at [14730, 4550, 1000] | Bath-1 clear interior is 2205 × 910; trimmed from 900 × 1000; vanity/mirror moved east, 405 mm depth in front of door | Open — OQ-021 |
| L2 `arch_L2_WIWJunior_Rack_E` | Depth 1850 → 1698 at [5380, 5106, 1200] | 2248 mm WIW clear depth minus Rack_N 550 leaves 1698; butts Rack_N, leaves 950 opening clear | Open — designer confirm |
| L2 `arch_L2_Laundry_TallCabinet`, `furn_PLACEHOLDER_Washer`, `furn_PLACEHOLDER_Dryer` | Cabinet [8130, 1160]; washer/dryer stacked at [8130, 1840], z 0..850 / 850..1700 | Counter 1950 + cabinet 830 exceeds 2750 width; cabinet pulled north, appliances stacked in front, no overlap | Open — designer confirm |
| L3 `arch_L3_WIW_Master_Rack_N` | [9890, 6225, 1200] | Full 3650 rack cannot clear Rack_W in 2248 interior without covering north window X 11300..11700; rack partly in front of window | Open — OQ-022 |
| L3 `arch_L3_Master_TV_Partition`, `furn_PLACEHOLDER_Bed_King` and master study set | Shifted 80–235 mm | Shell wall faces, partition and door/aisle clearance | Open — confirm in M2 |
| Other millwork / placeholders | Shifted 5–965 mm from spec centres | Wall/threshold/object clearance; dimensions unchanged (except Shower_Bath1) | Assumed / M1.3 logged in ASSUMPTIONS |

### Open questions register (OQ-001 .. OQ-022)

| ID | Issue / affected room or asset | Default in M1 models | M2 impact | Status |
| --- | --- | --- | --- | --- |
| OQ-001 | L1: confirm utility/stair partitions and how the stair flight cuts the living hall at X 8000..11040, Y 5050..5505 | Living Y1 = 5505, stairs Y0 = 5050; boundary Y = 5050 east of X = 8000; utility door 6950..7650 on Y = 5505 | L1 walls/floor cut-out and camera framing | Open |
| OQ-002 | L1: Bedroom 1 door on south wall Y = 4045 vs west wall X = 11040 | Door on S wall Y = 4045, X 11250..12150, 900 × 2100 | Bedroom-1 access and wall opening | Open |
| OQ-003 | L1: Bath-1 access from south wall (kitchen/dining) vs bedroom alcove north wall | Door on S wall Y = 4045, X 15300..16050, 750 × 2100 | Bath-1 access and fixtures | Open |
| OQ-004 | L1: resolve 10 mm Y right-chain closure (6695 vs 6705); kitchen/bedroom-1 boundary | Extents 6705 kept; boundary Y = 4045; discrepancy absorbed east | L1 east rooms dimension | Open |
| OQ-005 | L1: shoe cabinet inside west wall X = 6140 vs recessed in 575 mm bay X 5565..6140 | Inside west wall: X 6140..6590, Y 2950..4180 | Entry millwork | Open |
| OQ-006 | L3: overall X extent 14835 incl. 905 mm east AC strip vs printed 13930 | 14835 adopted per frozen convention and bottom chain | L3 east facade/AC ledge | Open |
| OQ-007 | L3: void extent (left edge X = 1630 assumed) and strip X 0..1630, Y 2705..3905; guard/balustrade | Void 1630..4600 × 2705..3905; strip treated as `rc-flat-roof` extra rect | Void/roof/balcony geometry | Open |
| OQ-008 | L2: family hall → stairwell open landing vs wall/guard; landing geometry | 1900 opening at X 6530..8430 on Y = 4182; no door; header 2750 | L2 stair/family hall | Open |
| OQ-009 | L2: bath-2 and bath-3 door positions/swings on X = 12280 wall and widths | Bath-2 Y 4300..5100, 800 wide; bath-3 Y 1850..2600, 750 wide; H 2100 | L2 bath access | Open |
| OQ-010 | L2: WIW junior entry open doorway vs fluted glass sliding doors | 950 open doorway on Y = 4182 at X 3650..4600; no leaf | L2 WIW entry | Open |
| OQ-011 | L2/L3: AC-ledge access/louver details (panels, maintenance doors, screens) | Louver screens only; no access doors | Exterior facade/screens | Open |
| OQ-012 | L3: master-bath entry and WIW-master entry | Bath door on X = 12280, Y 4300..5050, 750 × 2100; WIW slider at Y = 3905, X 11150..12250, 1100 × 2400 fluted glass | L3 master-suite partitions | Open |
| OQ-013 | L3: master bedroom south wall Y = 0 has no window (only balcony slider) | No window on Y = 0 | L3 south facade | Open |
| OQ-014 | All: confirm measured positions/sizes of every door, window and slider (currently ±100 mm assumed) | Assumed values in `specs/l*.json` | All envelope openings | Open |
| OQ-015 | All: reflected ceiling plan for cove/pelmet/bulkhead footprints, concealed AC, downlight/track layouts | Room drops 150/250 mm and grid-based anchors in `specs/l*.json` | Ceiling geometry and lighting layout | Open |
| OQ-016 | L2: stairwell open to family hall or separated; ceiling/drop zones | Separate `stairwell` room with 250 drop; 1900 opening from family hall | L2 stairwell ceiling | Open |
| OQ-017 | L3: AC ledges NE/SE/east extents, levels, parapet | Frozen rects: NE 12280..13930 × 5105..6705; SE 12280..13930 × 0..2255; east strip 13930..14835 × 0..6705 | L3 exterior | Open |
| OQ-018 | L1: service-block roof enclosure and door locations | Two 800 × 2100 metal doors on Y = 5505 at X 300..1100 and 1700..2500 | L1 service block | Open |
| OQ-019 | All: wall thicknesses (exterior 200 / interior 150 assumed) and structural columns/beams | GA-005 values; no separate columns/beams except modelled porch column | All clear dimensions/facade | Open |
| OQ-020 | L2: junior-master bedroom access door on X = 5730 wall | Door at Y 3100..4000, 900 × 2100 from family hall | L2 junior bedroom access | Open |
| OQ-021 | L1: bath-1 clear 2205 × 910 cannot fit 900 × 1000 shower + 900 vanity + 380 WC; confirm layout | Shower trimmed to 880 × 850 west; vanity/mirror moved east; WC NE; 405 mm clear in front of door | L1 bath-1 and M2 fixture selection | Open |
| OQ-022 | L3: master WIW 3650 mm rack on north wall conflicts with north window X 11300..11700 | Rack_N shifted east to [9890, 6225]; window partly behind rack | L3 WIW layout and glazing | Open |

### Sign-off

| Date | Milestone | Signed off by | Notes |
| --- | --- | --- | --- |
| 2026-12-25 | M1 complete — M1.4 QA & Blender handoff | HandoffQA (independent QA) / Main (project lead) | Three floor scenes, 3 GLBs and 9 previews verified; 47 placeholders and 86 anchors mapped for M2; strict eval and GLB inspect pass for all floors; lead commits/tags `m1.4` and M2 remains pending. |
| `Pending M2` | M2 complete — Cycles lighting & furniture swap | `Pending M2` | To be signed after the M2 acceptance checklist above is complete. |
