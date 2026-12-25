# Room Specifications

Source of truth for room dimensions, openings, millwork, furniture placeholders, and light anchors. **The frozen, machine-readable contract lives in `specs/l1-ground-floor.json`, `specs/l2-first-floor.json`, and `specs/l3-second-floor.json`.** This document summarises those files; if anything here conflicts with `specs/l*.json`, the JSON files win. Every assumed value is logged in `docs/ASSUMPTIONS.md`.

> **Revision R2 — corrected against designer drawings (2026-12-26).** The previous M1.1 plan layout was rejected because room allocation and wall lines did not match the designer drawings (`inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.3–5: L1 ground, L2 first, L3 second floor layouts). All three specs and floor models were rebuilt from the drawings. Stairs are **omitted by user decision**: stair rooms remain floor/ceiling/slab zones only, with no flights, treads, landings, handrails or stair bulkheads. See `docs/ASSUMPTIONS.md` for the full R2 decision log.

## Conventions

- **Units:** millimetres (mm).
- **Axes:** right-handed Z-up. X = east, Y = north, Z = up. Floor scene local origin `(0,0,0)` at the plan SW outer corner on finished floor level (FFL).
- **FFL datum:** `world_z_mm` is the floor's FFL elevation within the building datum: L1 = 0, L2 = +3400, L3 = +6550; Ceiling Height datum = +9700.
- **Inputs:** `inputs/` is read-only supplied material. Never modify files there.
- **Status legend:** `Open` (unresolved / discrepancy logged) / `Assumed` (working value, logged in ASSUMPTIONS) / `Confirmed` (matches frozen source data or verified from source) / `Corrected` (R2 value rebuilt from designer drawings) / `Deviated` (as-built model value differs from a named reference or was adjusted to fit) / `Blocked` (cannot model until answered).
- **Ceiling rule:** assumed RC slab/roof 150 mm; structural slab-to-slab = L1 3250, L2 3000, L3 3000. Plaster drop = 150 mm typical flat (recessed downlights/drivers) and 250 mm at cove / bulkhead / concealed AC zones. FCH = structural height − drop: L1 3100 typical / 3000 cove; L2 2850 / 2750; L3 2850 / 2750.
- **Exterior / open zones:** plaster drop 0; `fch_mm` is null (no ceiling) except the roofed car porch and service block where 3250 is the structural roof soffit.
- **Stairs:** skipped by user instruction on all floors. No stair flights, treads, landings, handrails or stair bulkheads exist; `stairs`/`stairwell` rooms are floor/ceiling zones.
- **Areas of responsibility:** architecture objects use `arch_<Floor>_<Room>_<Element>`; openings use `open_<Floor>_<Room>_<Name>`; M2 furniture placeholders use `furn_PLACEHOLDER_<Item>`; light anchors use `LIGHT_ANCHOR_<Room>_<Type>_<NN>`.

## File & naming map

| Floor | Spec file | Floor scene model target | Scene GLB | Preview |
| --- | --- | --- | --- | --- |
| L1 Ground Floor | `specs/l1-ground-floor.json` | `models/l1/ground-floor/ground-floor.sculta` | `exports/blender/l1-ground-floor.glb` | `exports/previews/l1-ground-floor.png` (+ `-plan.png`, `-eye.png`) |
| L2 First Floor | `specs/l2-first-floor.json` | `models/l2/first-floor/first-floor.sculta` | `exports/blender/l2-first-floor.glb` | `exports/previews/l2-first-floor.png` (+ `-plan.png`, `-eye.png`) |
| L3 Second Floor | `specs/l3-second-floor.json` | `models/l3/second-floor/second-floor.sculta` | `exports/blender/l3-second-floor.glb` | `exports/previews/l3-second-floor.png` (+ `-plan.png`, `-eye.png`) |

Naming rules: `snake_case` IDs; `arch_*` permanent architecture (floors, walls, ceilings, soffits, columns, built-ins); `open_*` doors/windows/openings; `furn_*` M2 replaceable furniture placeholders; `LIGHT_ANCHOR_*` light positions.

## Building summary schedule

| Item | Value | Unit | Note / source | Status |
| --- | --- | --- | --- | --- |
| Floors | 3 modelled levels: L1 Ground, L2 First, L3 Second | — | L1/L2/L3 floor scenes; L3 roof/ceiling-height datum +9700 | Confirmed |
| Rooms per floor | L1: 8 / L2: 12 / L3: 11 | count | Sum 31 room programmes after R2; L2 `stairwell`, L3 `void` and L3 AC ledges added from drawings | Confirmed |
| Object counts | L1: 12 openings, 9 millwork, 19 placeholders, 31 anchors (135 parts); L2: 12, 12, 18, 34 (147 parts); L3: 6, 5, 10, 21 (103 parts) | count | Specs and GLB `sculta inspect`; totals: 30 openings, 26 millwork, 47 placeholders, 86 anchors, 385 parts | Confirmed |
| FFL elevations | L1 0; L2 +3400; L3 +6550; Ceiling Height +9700 | mm | Elevation references `inputs/ceiling-height-reference-front.png` and `-rear.png` | Confirmed |
| Floor-to-floor height | L1→L2 3400; L2→L3 3150; L3→Ceiling Height 3150 | mm | Elevation references | Confirmed |
| Assumed slab / roof thickness | 150 | mm | `GA-002`; structural clear = F2F − 150 | Assumed |
| Structural clear height | L1 3250; L2 3000; L3 3000 | mm | `GA-002` | Assumed |
| Plaster drop — typical / cove-bulkhead | 150 / 250 | mm | `GA-003`, `GA-004`; CD table in ASSUMPTIONS | Assumed |
| Clear height FCH — typical / cove-bulkhead | L1 3100 / 3000; L2 2850 / 2750; L3 2850 / 2750 | mm | `GA-003`, `GA-004` | Assumed |
| Overall extents | L1 16690 × 6705; L2 14760 × 6705; L3 14835 × 6705 | mm | R2 drawing chains; L3 printed top overall 13930 vs bottom 14835 (905 mm east AC strip, `ID-006`) | Assumed / Open |
| Wall thickness assumptions | Exterior 200; interior 150 | mm | `GA-005` | Assumed |
| Stairs | Omitted on all floors | — | User decision 2026-12-26; stair rooms are floor/ceiling/slab zones only | Confirmed |
| Source PDF | `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` (15 pages) | — | Plans on PDF pp.3–5; moodboard pp.6–14; SHA256 in ASSUMPTIONS | Confirmed |
| Source elevation references | `inputs/ceiling-height-reference-front.png`, `inputs/ceiling-height-reference-rear.png` | — | Level bands; SHA256 in ASSUMPTIONS | Confirmed |
| Overall status | R2 specs/models corrected against designer drawings | — | M1 rebuild complete; ready for M2 | Confirmed |

## L1 — Ground Floor (`ground-floor`, `specs/l1-ground-floor.json`)

- Revision: `R2 corrected against designer drawings 2026-12-26`.
- Floor scene world Z = 0 mm; extents 16690 × 6705 mm; FFL local = 0.
- Levels: FFL 0 mm; upper FFL 3400 mm; F2F 3400 mm; structural clear 3250 mm; FCH typical 3100 mm / cove-bulkhead 3000 mm.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `car-porch` | Car Porch | exterior | 0..5565 × 0..5505 | 1615..5565 × 5505..6705 | 0 | 3250 | Confirmed |
| `service-block` | Service Block (TNB / Refuse) | exterior | 0..1615 × 5505..6705 | — | 0 | 3250 | Confirmed |
| `living-dining-entry` | Living / Dining / Entry | interior | 6140..11040 × 0..5505 | — | 250 | 3000 | Confirmed |
| `utility` | Utility | interior | 6140..8000 × 5505..6705 | — | 150 | 3100 | Confirmed |
| `stairs` | Stairwell Zone (Ground to First) | interior | 8000..11040 × 5505..6705 | — | 150 | 3100 | Confirmed |
| `kitchen` | Kitchen | interior | 11040..15300 × 0..4045 | 15300..16690 × 0..3455 | 150 | 3100 | Confirmed |
| `bedroom-1` | Bedroom 1 (Sofa Bed / Guest / Family Room) | interior | 11040..14210 × 4045..6705 | 14210..16690 × 5105..6705 | 150 | 3100 | Confirmed |
| `bath-1` | Bathroom 1 | interior | 14210..16690 × 4045..5105 | 15300..16690 × 3455..4045 | 150 | 3100 | Confirmed |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L1_Entry_Door` | door | `living-dining-entry` | W | 4300..5200 | 900 × 2200 | 0 / 2200 | Confirmed |
| `open_L1_Living_Window_W_01` | window | `living-dining-entry` | W | 500..1350 | 850 × 1500 | 900 / 2400 | Confirmed |
| `open_L1_Living_Window_W_02` | window | `living-dining-entry` | W | 2100..2950 | 850 × 1500 | 900 / 2400 | Confirmed |
| `open_L1_Utility_Door` | door | `utility` | S | 7100..7800 | 700 × 2100 | 0 / 2100 | Confirmed |
| `open_L1_Kitchen_Window_E` | window | `kitchen` | E | 1000..2000 | 1000 × 1200 | 1100 / 2300 | Confirmed |
| `open_L1_Bedroom1_Door` | door | `bedroom-1` | S | 11250..12150 | 900 × 2100 | 0 / 2100 | Confirmed |
| `open_L1_Bedroom1_Window_E` | window | `bedroom-1` | E | 5250..6450 | 1200 × 1500 | 900 / 2400 | Confirmed |
| `open_L1_Bath1_Door_S` | door | `bath-1` | S | 15400..16100 | 700 × 2100 | 0 / 2100 | Confirmed |
| `open_L1_Bath1_Door_N` | door | `bath-1` | N | 15350..16080 | 730 × 2100 | 0 / 2100 | Confirmed |
| `open_L1_Bath1_Window_E` | window | `bath-1` | E | 4400..5000 | 600 × 900 | 1500 / 2400 | Confirmed |
| `open_L1_TNB_Door` | door | `service-block` | S | 100..750 | 650 × 2100 | 0 / 2100 | Confirmed |
| `open_L1_Refuse_Door` | door | `service-block` | S | 900..1550 | 650 × 2100 | 0 / 2100 | Confirmed |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L1_Shoe_Cabinet` | `living-dining-entry` | Shoe cabinet (tall + bench/nook) | 450 × 1230 × 2400 | [5900, 3565, 1200] | Confirmed |
| `arch_L1_TV_Cabinet` | `living-dining-entry` | TV cabinet (low console) + feature wall panel | 3000 × 450 × 2400 | [8500, 430, 1200] | Confirmed |
| `arch_L1_Entry_Partition` | `living-dining-entry` | Entry partition screen (reeded glass + wood sliding panel) | 900 × 100 × 2400 | [7250, 4150, 1200] | Assumed |
| `arch_L1_Kitchen_Counter_South` | `kitchen` | Base counter run along south wall (with cooktop) | 4040 × 650 × 900 | [14465, 530, 450] | Confirmed |
| `arch_L1_Kitchen_Counter_East` | `kitchen` | Base counter run along east wall | 650 × 1600 × 900 | [16160, 1660, 450] | Confirmed |
| `arch_L1_Kitchen_Island` | `kitchen` | Kitchen peninsula / island with breakfast bar | 810 × 1250 × 900 | [13400, 1480, 450] | Confirmed |
| `arch_L1_Kitchen_TallUnit` | `kitchen` | Tall unit / pantry cabinet along north edge of kitchen | 800 × 590 × 2400 | [14650, 3670, 1200] | Confirmed |
| `arch_L1_Bath1_Vanity` | `bath-1` | Wall-hung vanity + vessel basin | 450 × 500 × 850 | [16265, 3780, 425] | Confirmed |
| `arch_L1_Bath1_MirrorCabinet` | `bath-1` | Mirror cabinet with open shelves | 100 × 500 × 800 | [16440, 3780, 1650] | Confirmed |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Sofa_LShape` | `living-dining-entry` | L-shape sofa | 2800 × 1800 × 750 | [8400, 2250, 375] | 0° | Confirmed |
| `furn_PLACEHOLDER_TV` | `living-dining-entry` | Television (65-75 inch) | 1400 × 80 × 800 | [8500, 700, 1250] | 0° | Confirmed |
| `furn_PLACEHOLDER_CoffeeTable` | `living-dining-entry` | Coffee table | 1100 × 600 × 400 | [8600, 1045, 200] | 0° | Confirmed |
| `furn_PLACEHOLDER_DiningTable` | `living-dining-entry` | Dining table (6 seat) | 1000 × 1800 × 750 | [11400, 1700, 375] | 0° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_01` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [10670, 1200, 450] | 90° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_02` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [10670, 2200, 450] | 90° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_03` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [12355, 1200, 450] | 270° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_04` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [12355, 2200, 450] | 270° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_05` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [11400, 570, 450] | 180° | Confirmed |
| `furn_PLACEHOLDER_DiningChair_06` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [11400, 2830, 450] | 0° | Confirmed |
| `furn_PLACEHOLDER_BarStool_01` | `kitchen` | Bar stool | 380 × 380 × 700 | [12780, 1220, 350] | 90° | Confirmed |
| `furn_PLACEHOLDER_BarStool_02` | `kitchen` | Bar stool | 380 × 380 × 700 | [12780, 1760, 350] | 90° | Confirmed |
| `furn_PLACEHOLDER_Fridge` | `kitchen` | Refrigerator | 850 × 590 × 1800 | [13750, 3670, 900] | 0° | Confirmed |
| `furn_PLACEHOLDER_SofaBed` | `bedroom-1` | Sofa bed | 2000 × 900 × 850 | [13130, 6050, 425] | 0° | Confirmed |
| `furn_PLACEHOLDER_Armchair_01` | `bedroom-1` | Lounge armchair | 750 × 750 × 750 | [11644, 5520, 375] | -20° | Confirmed |
| `furn_PLACEHOLDER_Armchair_02` | `bedroom-1` | Lounge armchair | 750 × 750 × 750 | [12660, 5136, 375] | 15° | Confirmed |
| `furn_PLACEHOLDER_SideTable_Bedroom1` | `bedroom-1` | Side table | 450 × 450 × 500 | [11900, 6275, 250] | 0° | Confirmed |
| `furn_PLACEHOLDER_WC_Bath1` | `bath-1` | Wall-hung WC | 380 × 650 × 420 | [16250, 4690, 420] | 0° | Confirmed |
| `furn_PLACEHOLDER_Shower_Bath1` | `bath-1` | Glass shower enclosure | 880 × 850 × 2000 | [14730, 4550, 1000] | 0° | Confirmed |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Living_Downlight_01` | `living-dining-entry` | downlight | [7300, 1300, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Downlight_02` | `living-dining-entry` | downlight | [7300, 3200, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Downlight_03` | `living-dining-entry` | downlight | [8600, 1300, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Downlight_04` | `living-dining-entry` | downlight | [8600, 3200, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Downlight_05` | `living-dining-entry` | downlight | [9900, 1300, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Downlight_06` | `living-dining-entry` | downlight | [9900, 3200, 2986] | FCH | Recessed LED downlight; FCH 3000 |
| `LIGHT_ANCHOR_Living_Cove_01` | `living-dining-entry` | linear_cove | [8500, 250, 2889] | bulkhead | Perimeter cove strip under south bulkhead (bulkhead underside z=2900) |
| `LIGHT_ANCHOR_Living_Track_01` | `living-dining-entry` | track | [8600, 2600, 2985] | FCH | Black track with spotlights, running E-W |
| `LIGHT_ANCHOR_Dining_Downlight_01` | `living-dining-entry` | downlight | [11200, 1200, 3086] | FCH | Under kitchen FCH 3100 at open living/kitchen boundary |
| `LIGHT_ANCHOR_Dining_Downlight_02` | `living-dining-entry` | downlight | [11200, 2200, 3086] | FCH | Under kitchen FCH 3100 at open living/kitchen boundary |
| `LIGHT_ANCHOR_Entry_Downlight_01` | `living-dining-entry` | downlight | [6685, 4600, 2986] | FCH | Entry foyer downlight; 5 mm clear of west cove bulkhead |
| `LIGHT_ANCHOR_Utility_Downlight_01` | `utility` | downlight | [7070, 6105, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [8700, 5850, 3086] | FCH | Downlight in simple stair zone ceiling FCH 3100 |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [9900, 5850, 3086] | FCH | Downlight in simple stair zone ceiling FCH 3100 |
| `LIGHT_ANCHOR_Kitchen_Downlight_01` | `kitchen` | downlight | [12200, 1000, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Kitchen_Downlight_02` | `kitchen` | downlight | [12200, 3000, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Kitchen_Downlight_03` | `kitchen` | downlight | [14200, 1200, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Kitchen_Downlight_04` | `kitchen` | downlight | [14200, 2700, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Kitchen_Pendant_01` | `kitchen` | pendant | [13400, 1050, 3100] | FCH | Dome pendant over island at X=13400; ceiling attachment z=3100, drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Pendant_02` | `kitchen` | pendant | [13400, 1480, 3100] | FCH | Dome pendant over island center at X=13400; ceiling attachment z=3100, drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Pendant_03` | `kitchen` | pendant | [13400, 1910, 3100] | FCH | Dome pendant over island at X=13400; ceiling attachment z=3100, drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Strip_01` | `kitchen` | led_strip | [14200, 320, 911] | counter | Under-cabinet LED strip above south counter (top z=900) |
| `LIGHT_ANCHOR_Kitchen_Strip_02` | `kitchen` | led_strip | [16340, 1660, 911] | counter | Under-cabinet LED strip above east counter (top z=900) |
| `LIGHT_ANCHOR_Bedroom1_Downlight_01` | `bedroom-1` | downlight | [11800, 4500, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Bedroom1_Downlight_02` | `bedroom-1` | downlight | [13000, 4800, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Bedroom1_Downlight_03` | `bedroom-1` | downlight | [13150, 6100, 3086] | FCH | Recessed LED downlight; FCH 3100 |
| `LIGHT_ANCHOR_Bedroom1_Downlight_04` | `bedroom-1` | downlight | [15200, 5950, 3086] | FCH | Recessed LED downlight in east alcove; FCH 3100 |
| `LIGHT_ANCHOR_Bath1_Downlight_01` | `bath-1` | downlight | [14800, 4550, 3086] | FCH | Moisture-rated recessed downlight; FCH 3100 |
| `LIGHT_ANCHOR_Bath1_Downlight_02` | `bath-1` | downlight | [16000, 4700, 3086] | FCH | Moisture-rated recessed downlight; FCH 3100 |
| `LIGHT_ANCHOR_Bath1_Exhaust_01` | `bath-1` | exhaust | [15750, 4600, 3090] | FCH | Ceiling exhaust marker; FCH 3100 |
| `LIGHT_ANCHOR_Bath1_MirrorLED_01` | `bath-1` | wall_light | [16365, 3780, 2095] | wall | Mirror cabinet LED strip at front face X=16390 of mirror, above mirror top z=2050 |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents | 5565, 575, 4900, 3170, 2480 | 16690 | 16690 | 0 mm | Confirmed |
| X bottom chain sums to extents | 5565, 575, 4900, 4260, 1390 | 16690 | 16690 | 0 mm | Confirmed — 4260 = kitchen main X11040..15300; 1390 = kitchen east X15300..16690 |
| Y left chain sums to extents | 1200, 1460, 4045 | 6705 | 6705 | 0 mm | Confirmed |
| Y right chain sums to extents | 1600, 1060, 590, 3455 | 6705 | 6705 | 0 mm | Confirmed — 1600 bedroom alcove, 1060 bath wet room, 590 bath vestibule, 3455 kitchen east |
| Room coverage X 0..16690, Y 0..6705 | 16690, 6705 | — | — | — | Confirmed — Rooms cover full footprint: car-porch extra X1615..5565 Y5505..6705 open yard remainder, service-block X0..1615 Y5505..6705, 575 entry bay floor strip X5565..6140 Y0..6705 outside west wall, kitchen/bath-1/bedroom-1 L-shapes interlock at X15300/Y3455/4045 bands; no room overlaps; slab partition matches corrected room polygons |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.3, 4, 6, 7, 8, 9, 11, 14 (Ground floor furniture layout plan + moodboard p6 shoe cabinet, p7 TV cabinet, p8 kitchen, p9 bathroom 1, p11 partition, p14 plaster ceiling; R2 corrected against designer drawing dimension chains and wall lines); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; FFL L2 = +3400); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 1 to Level 2 = 3150; Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## L2 — First Floor (`first-floor`, `specs/l2-first-floor.json`)

- Revision: `R2 corrected against designer drawings 2026-12-26`.
- Floor scene world Z = 3400 mm; extents 14760 × 6705 mm; FFL local = 0.
- Levels: FFL 3400 mm; upper FFL 6550 mm; F2F 3150 mm; structural clear 3000 mm; FCH typical 2850 mm / cove-bulkhead 2750 mm.
- R2 corrections: west-side allocation inverted — balcony (X0..1630, Y0..3905) and junior-master-bath (X0..1630, Y3905..6705) replace the old AC-ledge-west/bath split; WIW junior moved to X1630..3550 and is open to the bedroom; stairwell spans X3550..8630, Y4182..6705; baths 2/3 are 1650 wide (X12280..13930) with AC ledges NE/SE east of X13930. Removed: `ac-ledge-west` room, `open_L2_WIWJunior_Opening`, `open_L2_FamilyHall_Stair_Opening` (see `removed_ids` in spec). Stairs skipped.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `balcony` | Balcony | exterior | 0..1630 × 0..3905 | — | 0 | — | Confirmed |
| `junior-master-bath` | Junior Master Bathroom | interior | 0..1630 × 3905..6705 | — | 150 | 2850 | Confirmed |
| `wiw-junior` | Walk-in Wardrobe (Junior Master) | interior | 1630..3550 × 4182..6705 | — | 150 | 2850 | Confirmed |
| `junior-master-bedroom` | Junior Master Bedroom | interior | 1630..5730 × 0..4182 | — | 250 | 2750 | Confirmed |
| `family-hall` | Family Hall / Laundry | interior | 5730..8630 × 0..4182 | — | 150 | 2850 | Confirmed |
| `stairwell` | Stairwell (First to Second) | interior | 3550..8630 × 4182..6705 | — | 150 | 2850 | Confirmed |
| `bedroom-2` | Bedroom 2 | interior | 8630..12280 × 3455..6705 | 12280..13930 × 5105..6705 | 250 | 2750 | Confirmed |
| `bath-2` | Bathroom 2 | interior | 12280..13930 × 3455..5105 | — | 150 | 2850 | Confirmed |
| `bedroom-3` | Bedroom 3 | interior | 8630..12280 × 0..3455 | 12280..13930 × 0..1805 | 250 | 2750 | Confirmed |
| `bath-3` | Bathroom 3 | interior | 12280..13930 × 1805..3455 | — | 150 | 2850 | Confirmed |
| `ac-ledge-ne` | AC Ledge (North-East) | exterior | 13930..14760 × 5105..6705 | — | 0 | — | Confirmed |
| `ac-ledge-se` | AC Ledge (South-East) | exterior | 13930..14760 × 0..1805 | — | 0 | — | Confirmed |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L2_JuniorBath_Door` | door | `junior-master-bath` | E | 4300..5050 | 750 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_JuniorBath_Window_W` | window | `junior-master-bath` | W | 5500..6200 | 700 × 1200 | 1500 / 2700 | Confirmed |
| `open_L2_JuniorBed_Slider_Balcony` | slider | `junior-master-bedroom` | W | 250..2050 | 1800 × 2400 | 0 / 2400 | Confirmed |
| `open_L2_JuniorBed_Door` | door | `junior-master-bedroom` | E | 3100..4000 | 900 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_Bedroom2_Door` | door | `bedroom-2` | W | 3500..4300 | 800 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_Bedroom2_Window_E` | window | `bedroom-2` | E | 5600..6400 | 800 × 1500 | 900 / 2400 | Confirmed |
| `open_L2_Bedroom3_Door` | door | `bedroom-3` | W | 2600..3400 | 800 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_Bedroom3_Window_E` | window | `bedroom-3` | E | 250..1050 | 800 × 1500 | 900 / 2400 | Confirmed |
| `open_L2_Bath2_Door` | door | `bath-2` | W | 4350..5050 | 700 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_Bath2_Window_E` | window | `bath-2` | E | 4200..4900 | 700 × 1200 | 1500 / 2700 | Confirmed |
| `open_L2_Bath3_Door` | door | `bath-3` | W | 2000..2750 | 750 × 2100 | 0 / 2100 | Confirmed |
| `open_L2_Bath3_Window_E` | window | `bath-3` | E | 2150..2850 | 700 × 1200 | 1500 / 2700 | Confirmed |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L2_JuniorBath_Vanity` | `junior-master-bath` | Wall-hung vanity + vessel basin | 900 × 500 × 850 | [700, 4360, 425] | Confirmed |
| `arch_L2_JuniorBath_MirrorCabinet` | `junior-master-bath` | Mirror cabinet | 900 × 150 × 800 | [700, 4185, 1650] | Confirmed |
| `arch_L2_WIWJunior_Rack_N` | `wiw-junior` | WIW wardrobe racks along north wall | 1770 × 550 × 2400 | [2590, 6230, 1200] | Confirmed |
| `arch_L2_WIWJunior_Rack_E` | `wiw-junior` | WIW wardrobe racks along east wall | 550 × 1750 × 2400 | [3200, 5080, 1200] | Confirmed |
| `arch_L2_Laundry_Counter` | `family-hall` | Laundry cabinet run with sink | 1950 × 600 × 900 | [6900, 530, 450] | Confirmed |
| `arch_L2_Laundry_TallCabinet` | `family-hall` | Upper laundry cabinet above washer/dryer stack | 560 × 700 × 700 | [8245, 580, 2050] | Deviated |
| `arch_L2_Bedroom2_Wardrobe_W` | `bedroom-2` | Full-height built-in wardrobe along west wall | 550 × 1900 × 2400 | [8980, 5500, 1200] | Confirmed |
| `arch_L2_Bedroom3_Wardrobe_W` | `bedroom-3` | Full-height built-in wardrobe along west wall | 550 × 1900 × 2400 | [8980, 1250, 1200] | Confirmed |
| `arch_L2_Bath2_Vanity` | `bath-2` | Wall-hung vanity + basin | 550 × 800 × 850 | [13455, 3970, 425] | Deviated |
| `arch_L2_Bath2_MirrorCabinet` | `bath-2` | Mirror cabinet + open shelf | 550 × 150 × 800 | [13455, 3610, 1650] | Deviated |
| `arch_L2_Bath3_Vanity` | `bath-3` | Wall-hung vanity + basin | 550 × 800 × 850 | [13455, 2290, 425] | Deviated |
| `arch_L2_Bath3_MirrorCabinet` | `bath-3` | Mirror cabinet + open shelf | 550 × 150 × 800 | [13455, 1960, 1650] | Deviated |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_WC_JuniorBath` | `junior-master-bath` | Wall-hung WC | 380 × 600 × 420 | [1220, 6200, 420] | 0° | Deviated |
| `furn_PLACEHOLDER_Shower_JuniorBath` | `junior-master-bath` | Glass shower enclosure | 800 × 900 × 2000 | [610, 6040, 1000] | 0° | Deviated |
| `furn_PLACEHOLDER_Bed_JuniorMaster` | `junior-master-bedroom` | Queen bed | 1800 × 2000 × 600 | [2550, 3130, 300] | 0° | Deviated |
| `furn_PLACEHOLDER_StudyTable_Junior` | `junior-master-bedroom` | Study table | 600 × 1200 × 750 | [5350, 900, 375] | 0° | Confirmed |
| `furn_PLACEHOLDER_StudyChair_Junior` | `junior-master-bedroom` | Study chair | 500 × 500 × 850 | [4795, 900, 425] | 90° | Confirmed |
| `furn_PLACEHOLDER_Fridge_Laundry` | `family-hall` | Refrigerator (family area) | 800 × 700 × 1800 | [6230, 3720, 900] | 0° | Confirmed |
| `furn_PLACEHOLDER_Washer` | `family-hall` | Washing machine (stacked) | 560 × 650 × 850 | [8245, 580, 425] | 0° | Confirmed |
| `furn_PLACEHOLDER_Dryer` | `family-hall` | Dryer (stacked above washer) | 560 × 650 × 850 | [8245, 580, 1275] | 0° | Confirmed |
| `furn_PLACEHOLDER_BunkBed` | `bedroom-2` | Bunk bed | 2000 × 900 × 1800 | [10400, 6050, 900] | 0° | Confirmed |
| `furn_PLACEHOLDER_StudyTable_02` | `bedroom-2` | Loose study table | 700 × 900 × 750 | [13375, 5900, 375] | 0° | Confirmed |
| `furn_PLACEHOLDER_StudyChair_02` | `bedroom-2` | Study chair | 500 × 500 × 850 | [12770, 5900, 425] | 90° | Confirmed |
| `furn_PLACEHOLDER_Bed_Bedroom3` | `bedroom-3` | Single bed | 1000 × 2000 × 600 | [10900, 1300, 300] | 0° | Confirmed |
| `furn_PLACEHOLDER_StudyTable_03` | `bedroom-3` | Loose study table | 700 × 1200 × 750 | [13375, 900, 375] | 0° | Confirmed |
| `furn_PLACEHOLDER_StudyChair_03` | `bedroom-3` | Study chair | 500 × 500 × 850 | [12770, 900, 425] | 90° | Confirmed |
| `furn_PLACEHOLDER_WC_Bath2` | `bath-2` | Wall-hung WC | 600 × 380 × 420 | [13380, 4750, 420] | 0° | Confirmed |
| `furn_PLACEHOLDER_Shower_Bath2` | `bath-2` | Glass shower enclosure | 800 × 780 × 2000 | [12760, 3950, 1000] | 0° | Deviated |
| `furn_PLACEHOLDER_WC_Bath3` | `bath-3` | Wall-hung WC | 600 × 380 × 420 | [12670, 3180, 420] | 0° | Deviated |
| `furn_PLACEHOLDER_Shower_Bath3` | `bath-3` | Glass shower enclosure | 750 × 670 × 2000 | [13355, 3035, 1000] | 0° | Deviated |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_JuniorBath_Downlight_01` | `junior-master-bath` | downlight | [800, 4500, 2850] | FCH | Moisture-rated recessed downlight; inside bath X200..1430, Y4105..6505 |
| `LIGHT_ANCHOR_JuniorBath_Downlight_02` | `junior-master-bath` | downlight | [800, 6000, 2850] | FCH | Moisture-rated recessed downlight above shower zone |
| `LIGHT_ANCHOR_JuniorBath_Exhaust_01` | `junior-master-bath` | exhaust | [650, 6100, 2850] | FCH | Ceiling exhaust over shower zone |
| `LIGHT_ANCHOR_JuniorBath_MirrorLED_01` | `junior-master-bath` | wall_light | [700, 4275, 2095] | wall | Mirror cabinet warm LED; marker 5 mm in front of mirror face Y4260 on south-wall mirror |
| `LIGHT_ANCHOR_WIWJunior_Downlight_01` | `wiw-junior` | downlight | [2590, 5100, 2850] | FCH | Recessed downlight in WIW X1630..3475, Y4182..6505 |
| `LIGHT_ANCHOR_WIWJunior_Strip_01` | `wiw-junior` | led_strip | [2590, 5945, 2300] | millwork | Warm LED strip along north wardrobe rack front (p12); X2290..2890, 5 mm/butt clear of Rack_N |
| `LIGHT_ANCHOR_WIWJunior_Strip_02` | `wiw-junior` | led_strip | [2915, 5080, 2300] | millwork | Warm LED strip along east wardrobe rack front (p12); X2905..2925, touches Rack_E face X2925 |
| `LIGHT_ANCHOR_JuniorBed_Downlight_01` | `junior-master-bedroom` | downlight | [2500, 1500, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_02` | `junior-master-bedroom` | downlight | [3600, 1500, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_03` | `junior-master-bedroom` | downlight | [2500, 3200, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_04` | `junior-master-bedroom` | downlight | [4500, 2600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Cove_01` | `junior-master-bedroom` | linear_cove | [3680, 515, 2750] | FCH | Perimeter cove / curtain pelmet marker (p14); 5 mm clear of south bulkhead face Y500 |
| `LIGHT_ANCHOR_FamilyHall_Downlight_01` | `family-hall` | downlight | [6600, 2500, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_FamilyHall_Downlight_02` | `family-hall` | downlight | [7600, 2300, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_FamilyHall_Strip_01` | `family-hall` | led_strip | [6925, 380, 1500] | millwork | Under-cabinet LED strip along laundry run above counter |
| `LIGHT_ANCHOR_Stairwell_Downlight_01` | `stairwell` | downlight | [4500, 5400, 2850] | FCH | Downlight in stair zone X3550..8630, Y4182..6705; flat FCH 2850 |
| `LIGHT_ANCHOR_Stairwell_Downlight_02` | `stairwell` | downlight | [7000, 5400, 2850] | FCH | Downlight in stair zone |
| `LIGHT_ANCHOR_Bedroom2_Downlight_01` | `bedroom-2` | downlight | [9500, 4600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_02` | `bedroom-2` | downlight | [11100, 4600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_03` | `bedroom-2` | downlight | [10000, 5900, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_04` | `bedroom-2` | downlight | [12000, 5900, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Cove_01` | `bedroom-2` | linear_cove | [11250, 6190, 2750] | FCH | Cove / curtain pelmet at bed alcove north wall (p14); 5 mm clear of north bulkhead face Y6205 |
| `LIGHT_ANCHOR_Bath2_Downlight_01` | `bath-2` | downlight | [12700, 4700, 2850] | FCH | Moisture-rated recessed downlight inside bath 2 (X12355..13730, Y3530..5030) |
| `LIGHT_ANCHOR_Bath2_Downlight_02` | `bath-2` | downlight | [13000, 3800, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath2_Exhaust_01` | `bath-2` | exhaust | [13600, 4200, 2850] | FCH | Ceiling exhaust |
| `LIGHT_ANCHOR_Bath2_MirrorLED_01` | `bath-2` | wall_light | [13455, 3700, 2095] | wall | Mirror cabinet LED; marker in front of south-wall mirror (face Y3685), X13415..13495, Y3690..3710 |
| `LIGHT_ANCHOR_Bedroom3_Downlight_01` | `bedroom-3` | downlight | [9800, 1700, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom3_Downlight_02` | `bedroom-3` | downlight | [11500, 1700, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom3_Downlight_03` | `bedroom-3` | downlight | [13200, 900, 2750] | FCH | Recessed downlight in alcove |
| `LIGHT_ANCHOR_Bedroom3_Cove_01` | `bedroom-3` | linear_cove | [10800, 2990, 2750] | FCH | Cove / curtain pelmet at north wall (p14); inside bedroom clear zone |
| `LIGHT_ANCHOR_Bath3_Downlight_01` | `bath-3` | downlight | [12800, 2900, 2850] | FCH | Moisture-rated recessed downlight inside bath 3 (X12355..13730, Y1880..3380) |
| `LIGHT_ANCHOR_Bath3_Downlight_02` | `bath-3` | downlight | [13400, 2900, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath3_Exhaust_01` | `bath-3` | exhaust | [13000, 2100, 2850] | FCH | Ceiling exhaust inside bath 3 |
| `LIGHT_ANCHOR_Bath3_MirrorLED_01` | `bath-3` | wall_light | [13455, 2050, 2095] | wall | Mirror cabinet LED; marker in front of south-wall mirror (face Y2035), X13415..13495, Y2040..2060 |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents (north: bath + WIW + stair + bedroom2 + bath2 + AC ledge) | 1630, 1920, 5080, 3650, 1650, 830 | 14760 | 14760 | 0 mm | Confirmed |
| X bottom chain sums to extents (south: balcony + junior bed + family hall + bedroom3 + bath3 + AC ledge) | 1630, 4100, 2900, 3650, 1650, 830 | 14760 | 14760 | 0 mm | Confirmed |
| Y left chain sums to extents (balcony + junior master bath) | 3905, 2800 | 6705 | 6705 | 0 mm | Confirmed |
| Y right chain sums to extents (NE AC ledge + bath2 + bath3 + SE AC ledge) | 1600, 1650, 1650, 1805 | 6705 | 6705 | 0 mm | Confirmed |
| West column allocation: bath X0..1630 (Y3905..6705), balcony X0..1630 (Y0..3905) | 3905, 2800 | 6705 | 6705 | 0 mm | Confirmed — ac-ledge-west removed; AC condenser platform marker omitted (optional) |
| WIW/bedroom open boundary Y=4182 from X1630..3550 has no wall (full-width opening) | 1630, 3475 | 3475 | 3475 | 0 mm | Confirmed — open_L2_WIWJunior_Opening deleted; WIW clear floor X1630..3475, Y4182..6505 butts bedroom floor at Y=4182 |
| Y=4182 wall extent X3550..5890 only; open landing X5890..8630 | 3625, 2265 | 5890 | 5890 | 0 mm | Confirmed — open_L2_FamilyHall_Stair_Opening deleted; stairwell and family hall floors touch at Y=4182 for X5890..8555 |
| Stair zone: X3550..8630 (5080) x Y4182..6705 (2523); stairs skipped (no treads/flights/landings/handrails) | 3550, 5080 | 8630 | 8630 | 0 mm | Confirmed — Stair zone modelled as flat room with floor, FCH 2850 ceiling and slab |
| Bath 2 clear width X12355..13730 (1375) inside 1650 grid bay; AC ledge NE beyond X13930 | 75, 1375, 200 | 1650 | 1650 | 0 mm | Confirmed |
| Bath 3 clear width X12355..13730 (1375) inside 1650 grid bay; AC ledge SE beyond X13930 | 75, 1375, 200 | 1650 | 1650 | 0 mm | Confirmed |
| Room count | 12 | 12 | 12 | 0 | Confirmed — balcony, junior-master-bath, wiw-junior, junior-master-bedroom, family-hall, stairwell, bedroom-2, bath-2, bedroom-3, bath-3, ac-ledge-ne, ac-ledge-se |
| Opening count | 12 | 12 | 12 | 0 | Confirmed — 2 openings deleted (WIWJunior_Opening, FamilyHall_Stair_Opening); 12 retained on corrected walls |
| FCH schedule | 2750, 2850 | 5600 | 5600 | 0 | Confirmed — bedrooms 2/3 + junior bedroom 2750 (cove); junior bath, WIW, family hall, stairwell, bath2, bath3 2850; exterior open zones have no plaster ceiling |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.4, 10, 12, 13, 14 (First floor furniture layout plan + moodboard p10 family area, p12 walk-in wardrobe, p13 bedroom wardrobe, p14 plaster ceiling; R2 corrected against designer drawings 2026-12-26); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; Level 1 to Level 2 = 3150); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 1 to Level 2 = 3150; Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## L3 — Second Floor (`second-floor`, `specs/l3-second-floor.json`)

- Revision: `R2 corrected against designer drawings 2026-12-26`.
- Floor scene world Z = 6550 mm; extents 14835 × 6705 mm; FFL local = 0.
- Levels: FFL 6550 mm; upper datum 9700 mm (Ceiling Height datum +9700 = roof/parapet top, not an occupied upper FFL); F2F 3150 mm; structural clear 3000 mm; FCH typical 2850 mm / cove-bulkhead 2750 mm.
- R2 corrections: `rc-flat-roof` is an open RC deck at FFL z=0 with a 200×500 parapet (z 0..500), **not** a roof slab at z=3000; `balcony` spans X0..4600, Y0..2705; `void` is X1630..3550, Y2705..3905 (width 1920); `ac-ledge-west` (0..1630 × 2705..3905) and `ac-ledge-central` (3550..4600 × 2705..3905) added; `stairs` is X3550..7430, Y4182..6705; `wiw-master` includes east wing X12280..13930, Y5105..6705 and **replaces the removed `ac-ledge-ne`**; `master-bedroom` is 4600..12280 × 0..4182; `master-bath` is 12280..13930 × 2255..5105; `ac-ledge-east` is 13930..14835 × 0..6705. Stair flight removed; no stair parts remain.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `rc-flat-roof` | RC Flat Roof (with Parapet) | exterior | 0..3550 × 3905..6705 | — | 0 | — | Corrected |
| `balcony` | Balcony | exterior | 0..4600 × 0..2705 | — | 0 | — | Corrected |
| `void` | Double-Height Void | void | 1630..3550 × 2705..3905 | — | 0 | — | Corrected |
| `ac-ledge-west` | AC Ledge (West) | exterior | 0..1630 × 2705..3905 | — | 0 | — | Corrected |
| `ac-ledge-central` | AC Ledge (Central) | exterior | 3550..4600 × 2705..3905 | — | 0 | — | Corrected |
| `stairs` | Stairwell (Second to First) | interior | 3550..7430 × 4182..6705 | — | 150 | 2850 | Corrected |
| `wiw-master` | Walk-in Wardrobe (Master) | interior | 7430..12280 × 4182..6705 | 12280..13930 × 5105..6705 | 150 | 2850 | Corrected |
| `master-bedroom` | Master Bedroom | interior | 4600..12280 × 0..4182 | — | 250 | 2750 | Corrected |
| `master-bath` | Master Bathroom | interior | 12280..13930 × 2255..5105 | — | 150 | 2850 | Corrected |
| `ac-ledge-se` | AC Ledge (South-East) | exterior | 12280..13930 × 0..2255 | — | 0 | — | Corrected |
| `ac-ledge-east` | AC Ledge (East Strip) | exterior | 13930..14835 × 0..6705 | — | 0 | — | Corrected |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L3_MasterBed_Slider_Balcony` | slider | `master-bedroom` | W | 250..2450 | 2200 × 2400 | 0 / 2400 | Corrected |
| `open_L3_MasterBed_Door` | door | `master-bedroom` | N | 6120..7010 | 890 × 2100 | 0 / 2100 | Corrected |
| `open_L3_WIWMaster_Opening` | opening | `wiw-master` | S | 10696..12280 | 1584 × 2400 | 0 / 2400 | Corrected |
| `open_L3_WIWMaster_Window_E` | window | `wiw-master` | E | 5500..6300 | 800 × 1200 | 1500 / 2700 | Corrected |
| `open_L3_MasterBath_Door` | door | `master-bath` | N | 12330..13130 | 800 × 2100 | 0 / 2100 | Corrected |
| `open_L3_MasterBath_Window_E` | window | `master-bath` | E | 3650..4250 | 600 × 1200 | 1500 / 2700 | Corrected |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L3_WIW_Master_Rack_N` | `wiw-master` | WIW wardrobe racks along north wall (incl. east wing) | 5600 × 550 × 2400 | [10855, 6230, 1200] | Corrected |
| `arch_L3_WIW_Master_Rack_W` | `wiw-master` | WIW wardrobe racks along west wall | 550 × 1688 × 2400 | [7780, 5106, 1200] | Corrected |
| `arch_L3_Master_TV_Partition` | `master-bedroom` | Dark wood TV / feature partition with cove lighting | 2000 × 200 × 2400 | [9800, 3980, 1200] | Corrected |
| `arch_L3_MasterBath_Vanity` | `master-bath` | Wall-hung vanity + vessel basin | 580 × 500 × 850 | [13430, 4775, 425] | Corrected |
| `arch_L3_MasterBath_MirrorCabinet` | `master-bath` | Mirror cabinet with open shelves | 580 × 150 × 850 | [13430, 4950, 1650] | Corrected |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Ottoman` | `wiw-master` | Central ottoman | 900 × 900 × 450 | [10000, 5100, 225] | 0° | Corrected |
| `furn_PLACEHOLDER_Bed_King` | `master-bedroom` | King bed with headboard (against south wall) | 1800 × 2000 × 600 | [8600, 1205, 300] | 0° | Corrected |
| `furn_PLACEHOLDER_BedsideTable_01` | `master-bedroom` | Bedside table | 450 × 450 × 500 | [7450, 430, 250] | 0° | Corrected |
| `furn_PLACEHOLDER_BedsideTable_02` | `master-bedroom` | Bedside table | 450 × 450 × 500 | [9750, 430, 250] | 0° | Corrected |
| `furn_PLACEHOLDER_StudyTable_Master` | `master-bedroom` | Long loose study table | 1100 × 600 × 750 | [11600, 505, 375] | 0° | Corrected |
| `furn_PLACEHOLDER_StudyChair_Master_01` | `master-bedroom` | Study chair | 450 × 450 × 800 | [11300, 1035, 400] | 180° | Corrected |
| `furn_PLACEHOLDER_StudyChair_Master_02` | `master-bedroom` | Study chair | 450 × 450 × 800 | [11900, 1035, 400] | 180° | Corrected |
| `furn_PLACEHOLDER_TV_Master` | `master-bedroom` | Television on feature partition | 1400 × 80 × 800 | [9800, 3820, 1250] | 0° | Corrected |
| `furn_PLACEHOLDER_WC_MasterBath` | `master-bath` | Wall-hung WC | 600 × 380 × 420 | [13420, 3950, 420] | 0° | Corrected |
| `furn_PLACEHOLDER_Shower_MasterBath` | `master-bath` | Glass shower enclosure | 900 × 800 × 2000 | [13150, 2760, 1000] | 0° | Corrected |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [4500, 5300, 2836] | FCH | Downlight in stair ceiling (FCH 2850) |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [6200, 5300, 2836] | FCH | Downlight in stair ceiling (FCH 2850) |
| `LIGHT_ANCHOR_WIWMaster_Downlight_01` | `wiw-master` | downlight | [9000, 5000, 2836] | FCH | Recessed downlight in WIW main |
| `LIGHT_ANCHOR_WIWMaster_Downlight_02` | `wiw-master` | downlight | [10400, 5000, 2836] | FCH | Recessed downlight in WIW main |
| `LIGHT_ANCHOR_WIWMaster_Downlight_03` | `wiw-master` | downlight | [13000, 5500, 2836] | FCH | Recessed downlight in WIW east wing (former NE AC ledge) |
| `LIGHT_ANCHOR_WIWMaster_Downlight_04` | `wiw-master` | downlight | [8700, 4600, 2836] | FCH | Recessed downlight in WIW main west side |
| `LIGHT_ANCHOR_WIWMaster_Strip_01` | `wiw-master` | led_strip | [10855, 5940, 2300] | millwork | Warm LED strip 5 mm in front of Rack_N south face Y5955 (p12) |
| `LIGHT_ANCHOR_WIWMaster_Strip_02` | `wiw-master` | led_strip | [8070, 5100, 2300] | millwork | Warm LED strip 5 mm in front of Rack_W east face X8055 (p12) |
| `LIGHT_ANCHOR_MasterBed_Downlight_01` | `master-bedroom` | downlight | [5300, 1300, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_02` | `master-bedroom` | downlight | [5300, 3200, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_03` | `master-bedroom` | downlight | [7300, 2400, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_04` | `master-bedroom` | downlight | [10200, 2400, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_05` | `master-bedroom` | downlight | [11200, 1300, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_06` | `master-bedroom` | downlight | [11200, 3100, 2736] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Cove_01` | `master-bedroom` | linear_cove | [8440, 215, 2635] | bulkhead | Perimeter cove / curtain pelmet at south wall, under south bulkhead (p14) |
| `LIGHT_ANCHOR_MasterBed_Cove_02` | `master-bedroom` | linear_cove | [9800, 3980, 2635] | bulkhead | Cove in 250 mm gap above TV partition, below north bulkhead (p11) |
| `LIGHT_ANCHOR_MasterBed_Track_01` | `master-bedroom` | track | [8500, 2500, 2736] | FCH | Black track with spotlights, running E-W (p14) |
| `LIGHT_ANCHOR_MasterBath_Downlight_01` | `master-bath` | downlight | [12900, 3300, 2836] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_MasterBath_Downlight_02` | `master-bath` | downlight | [13100, 4650, 2836] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_MasterBath_Exhaust_01` | `master-bath` | exhaust | [12950, 3700, 2841] | FCH | Ceiling exhaust |
| `LIGHT_ANCHOR_MasterBath_MirrorLED_01` | `master-bath` | wall_light | [13430, 4855, 2050] | wall | Mirror cabinet warm LED 5 mm in front of mirror south face Y4875 |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents | 3550, 3880, 4850, 1650, 905 | 14835 | 14835 | 0 mm | Confirmed |
| X bottom chain sums to extents | 1630, 1920, 1050, 7680, 2555 | 14835 | 14835 | 0 mm | Corrected |
| Y left chain sums to extents | 2800, 1200, 2705 | 6705 | 6705 | 0 mm | Corrected |
| Y right chain sums to extents | 1600, 2850, 2255 | 6705 | 6705 | 0 mm | Confirmed |
| Master bedroom north boundary Y4182 / stair depth | 2523, 4182 | 6705 | 6705 | 0 mm | Corrected — Y=4182 derived drawing wall line; stair zone 4182..6705 depth 2523; RC roof south edge Y3905 |
| WIW L-shape includes former NE AC ledge | 7430, 4850, 1650 | 13930 | 13930 | 0 mm | Corrected — WIW main X7430..12280 plus extra rect X12280..13930, Y5105..6705; ac-ledge-ne room deleted |
| Top printed overall 13930 vs bottom 14835 (east AC strip 905) | 13930, 905 | 14835 | 14835 | 0 mm | Assumed — 905 mm east AC-ledge strip omitted from printed top overall; adopted 14835 overall extents (ID-006) |
| Room coverage X 0..14835, Y 0..6705 | 0, 1630, 1920, 1050, 3550, 4600, 7430, 12280, 13930, 14835 | — | — | — | Corrected — 11 rooms cover extents: added ac-ledge-west and ac-ledge-central zones; void width 1920; WIW includes east wing; no ac-ledge-ne; stairs skipped with no flight geometry |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.5, 11, 12, 14 (Second floor furniture layout plan + moodboard p11 partition, p12 walk-in wardrobe, p14 plaster ceiling; R2 corrected against designer drawings 2026-12-26); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; Level 1 to Level 2 = 3150); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## Per-room key notes (R2)

Every room rectangle, height, opening, millwork centre, placeholder centre, and anchor position above is frozen in `specs/l*.json`. The notes below capture the modelling-relevant caveats per room, keyed by room ID.

### L1 — Ground Floor

| Room ID | Key note |
| --- | --- |
| `car-porch` | Open exterior, roofed, no plaster ceiling; 3250 is roof soffit. L-shape: main 0..5565 × 0..5505 plus north yard remainder 1615..5565 × 5505..6705 alongside service block. 575 between columns at SW. |
| `service-block` | TNB / Refuse block 0..1615 × 5505..6705 (1615 wide, partition at X=807); two exterior metal doors on Y=5505 at X100..750 and X900..1550 (650 × 2100); roofed, no plaster ceiling. Boundary wall continues Y=6705 X1615..3235. |
| `living-dining-entry` | Open-plan to kitchen across X=11040 below Y=4045 (no wall/threshold); entry door on W wall Y4300..5200; two west windows Y500..1350 and Y2100..2950; shoe cabinet in the 575 entry bay outside the west wall at [5900, 3565]; TV cabinet + entry partition; L-sofa, dining set; 250 cove-bulkhead ceiling FCH 3000. |
| `utility` | 6140..8000 × 5505..6705; door on south wall Y=5505 at X7100..7800; flat FCH 3100; one downlight. |
| `stairs` | Stairwell zone 8000..11040 × 5505..6705; stairs skipped by user — no flight/treads/landing/handrail/bulkhead; floor/ceiling/slab zone only; south edge Y=5505 open to living. |
| `kitchen` | L-shape 11040..15300 × 0..4045 plus east arm 15300..16690 × 0..3455; counters south/east, island at [13400, 1480] with 2 stools + 3 dome pendants; tall unit + fridge; east window; flat FCH 3100. |
| `bedroom-1` | L-shape 11040..14210 × 4045..6705 plus east alcove 14210..16690 × 5105..6705; door S Y=4045 X11250..12150; east alcove window; sofa bed + 2 armchairs + side table; flat FCH 3100. |
| `bath-1` | L-shape wet room 14210..16690 × 4045..5105 plus south vanity vestibule 15300..16690 × 3455..4045; south door from kitchen Y=3455 X15400..16100; north door from bedroom alcove Y=5105 X15350..16080; east high window; vanity + mirror cabinet on east wall of vestibule at [16265, 3780] / [16440, 3780]; WC [16250, 4690]; shower 880 × 850 at [14730, 4550]. |

### L2 — First Floor

| Room ID | Key note |
| --- | --- |
| `balcony` | West exterior balcony 0..1630 × 0..3905; no ceiling, no north parapet (bath south wall Y=3905 is north edge); accessed by junior master bedroom slider. |
| `junior-master-bath` | West column 0..1630 × 3905..6705; door on E wall X=1630 at Y4300..5050 from WIW; high W window Y5500..6200; south-wall vanity + mirror cabinet; shower NW, WC NE; flat FCH 2850. AC condenser platform omitted. |
| `wiw-junior` | 1630..3550 × 4182..6705; open full-width to junior master bedroom along Y=4182 X1630..3475 (no wall; 60 mm ceiling-step header); L racks north + east; LED strips; flat FCH 2850. |
| `junior-master-bedroom` | 1630..5730 × 0..4182; slider to balcony on W wall Y250..2050; entry door on E wall X5730 Y3100..4000; bed, study table + chair; 250 cove bulkhead FCH 2750. |
| `family-hall` | 5730..8630 × 0..4182; laundry counter + upper cabinet over stacked washer/dryer at south wall; fridge at NW; open landing to stairwell along Y=4182 X5890..8630 (no wall/threshold); flat FCH 2850. |
| `stairwell` | 3550..8630 × 4182..6705; stairs skipped — flat floor, FCH 2850 ceiling, slab and two downlights only; open to family hall along Y=4182 X5890..8555. |
| `bedroom-2` | L-shape main 8630..12280 × 3455..6705 plus alcove 12280..13930 × 5105..6705; door on W wall X8630 Y3500..4300; west wardrobe, bunk bed, study table + chair; E window Y5600..6400 to AC ledge NE; 250 cove FCH 2750. |
| `bath-2` | 12280..13930 × 3455..5105 (1650 wide; clear X12355..13730); door W X12280 Y4350..5050; high E window Y4200..4900; south-wall vanity + mirror, WC, shower; flat FCH 2850. |
| `bedroom-3` | L-shape main 8630..12280 × 0..3455 plus alcove 12280..13930 × 0..1805; door W X8630 Y2600..3400; west wardrobe, single bed, study table + chair; E window Y250..1050 to AC ledge SE; 250 cove FCH 2750. |
| `bath-3` | 12280..13930 × 1805..3455 (1650 wide; clear X12355..13730); door W X12280 Y2000..2750; high E window Y2150..2850; south-wall vanity + mirror, WC, shower; flat FCH 2850. |
| `ac-ledge-ne` | Exterior AC ledge north-east 13930..14760 × 5105..6705; louvered screens, no ceiling. |
| `ac-ledge-se` | Exterior AC ledge south-east 13930..14760 × 0..1805; louvered screens, no ceiling. |

### L3 — Second Floor

| Room ID | Key note |
| --- | --- |
| `rc-flat-roof` | Open RC flat roof deck at FFL z=0 (slab -150..0) with 200×500 perimeter parapet z=0..500 — **not** a roof slab at z=3000; no ceiling. |
| `balcony` | Open exterior balcony 0..4600 × 0..2705; no ceiling; rails on west X0 (extended to Y3905 along ac-ledge-west), south Y0 and north Y2705. |
| `void` | Double-height void 1630..3550 × 2705..3905 (1920 wide); no floor slab at this level, no ceiling; glass rails on west X1630, east X3550 and south Y2705; RC parapet at Y3905. |
| `ac-ledge-west` | Open exterior ledge west of void 0..1630 × 2705..3905; glass rail on west X0 and north Y3905; no ceiling. |
| `ac-ledge-central` | Open exterior AC ledge 3550..4600 × 2705..3905 (1050 × 1200) east of void and south of stair zone; concrete ledge floor to wall face Y4107; no ceiling. |
| `stairs` | Stairwell 3550..7430 × 4182..6705; stairs skipped — flat floor, FCH 2850 ceiling with perimeter bulkheads + 2 downlights, slab only; no flight/treads/landing/handrails. |
| `wiw-master` | L-shape main 7430..12280 × 4182..6705 plus east wing 12280..13930 × 5105..6705 (former NE AC ledge); opens to master bedroom at Y4182 X10696..12280 (1584 × 2400 with header); racks north (incl. east wing) + west; east window E wall Y5500..6300; central ottoman; flat FCH 2850. |
| `master-bedroom` | 4600..12280 × 0..4182; slider to balcony W X4600 Y250..2450; entry door N Y4182 X6120..7010; king bed, bedside tables, study table + 2 chairs, TV on feature partition at Y3980; 250 cove FCH 2750 with perimeter cove + TV partition cove + track; east wall solid. |
| `master-bath` | 12280..13930 × 2255..5105; door on N wall Y5105 X12330..13130 from WIW; high E window Y3650..4250; north-wall vanity + mirror cabinet 580 wide; WC, shower; flat FCH 2850; west wall solid. |
| `ac-ledge-se` | Exterior AC ledge south-east 12280..13930 × 0..2255; louvered screen, no ceiling; no east wall below bath south wall Y2255. |
| `ac-ledge-east` | Exterior AC ledge east strip 13930..14835 × 0..6705 (905 wide); louver wraps east strip only X13930..14775; no ceiling; included in 14835 extents. |

## Materials & palette

| Element / surface | Material / finish | Colour / tone | Source | Status |
| --- | --- | --- | --- | --- |
| Floor — living / dining / kitchen / family hall / baths | Large-format porcelain / anti-slip tile | Warm light grey to greige, matte | Moodboard pp.6–14 (Japandi modern) | Assumed |
| Floor — bedrooms / WIW | Engineered timber-look plank / oak | Warm oak | Moodboard pp.7, 12, 13 | Assumed |
| Floor — exterior porch / balcony / AC ledges / flat roof | Concrete / exterior tile / decking | Light grey | Plans pp.3–5 | Assumed |
| Walls — interiors | Skim coat plaster, matte paint | Warm off-white | Moodboard pp.6–14 | Assumed |
| Walls — baths | Large-format porcelain wall tile | Warm beige / greige | p9 bathroom | Assumed |
| Feature walls / partitions | Dark wood (walnut) cladding, fluted wood slats, reeded glass | Dark brown + clear glass | p11 partition, p7 TV cabinet | Assumed |
| Ceilings | Flat plaster, shadow-gap perimeter cove / curtain pelmet | White / warm white | p14 plaster ceiling | Assumed |
| Built-ins / millwork | Timber veneer, handleless flat doors, black metal frames | Warm oak / dark walnut / black | pp.6, 8, 12, 13 | Assumed |
| Light fittings | Recessed downlights, black track spots, dome pendants, warm LED strips (2700–3000 K) | Black / brass accents / warm white | pp.8, 9, 12, 14 | Assumed |

## Naming / object list

Object name patterns (mandatory for M1.2 models):

| Pattern | Use | Example |
| --- | --- | --- |
| `arch_<Floor>_<Room>_Wall_<N/E/S/W>` | Perimeter walls | `arch_L1_Living_Wall_W` |
| `arch_<Floor>_<Room>_Floor` / `_Slab_Soffit` / `_Ceiling_Plaster` | Floor slab, structural soffit, plaster ceiling plane | `arch_L1_Kitchen_Ceiling_Plaster` |
| `arch_<Floor>_<Room>_Soffit_<NN>` | Local drops / bulkheads / pelmets | `arch_L1_Living_Soffit_01` |
| `open_<Floor>_<Room>_<Name>` | Doors, windows, sliders, vents, openings | `open_L1_Entry_Door` |
| `furn_PLACEHOLDER_<Item>` | M2 replaceable furniture / appliance placeholders | `furn_PLACEHOLDER_Sofa_LShape` |
| `LIGHT_ANCHOR_<Room>_<Type>_<NN>` | Light anchor points | `LIGHT_ANCHOR_Kitchen_Pendant_01` |

Canonical object IDs extracted in R2:

| Floor | Rooms | Openings (`open_*`) | Millwork (`arch_*`) | Placeholders (`furn_*`) | Light anchors (`LIGHT_ANCHOR_*`) | Parts |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | 8 | 12 | 9 | 19 | 31 | 135 |
| L2 | 12 | 12 | 12 | 18 | 34 | 147 |
| L3 | 11 | 6 | 5 | 10 | 21 | 103 |

### R2 object IDs

- **L1 openings:** `open_L1_Entry_Door`, `open_L1_Living_Window_W_01`, `open_L1_Living_Window_W_02`, `open_L1_Utility_Door`, `open_L1_Kitchen_Window_E`, `open_L1_Bedroom1_Door`, `open_L1_Bedroom1_Window_E`, `open_L1_Bath1_Door_S`, `open_L1_Bath1_Door_N`, `open_L1_Bath1_Window_E`, `open_L1_TNB_Door`, `open_L1_Refuse_Door`
- **L1 millwork:** `arch_L1_Shoe_Cabinet`, `arch_L1_TV_Cabinet`, `arch_L1_Entry_Partition`, `arch_L1_Kitchen_Counter_South`, `arch_L1_Kitchen_Counter_East`, `arch_L1_Kitchen_Island`, `arch_L1_Kitchen_TallUnit`, `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`
- **L1 placeholders:** `furn_PLACEHOLDER_Sofa_LShape`, `furn_PLACEHOLDER_TV`, `furn_PLACEHOLDER_CoffeeTable`, `furn_PLACEHOLDER_DiningTable`, `furn_PLACEHOLDER_DiningChair_01`, `furn_PLACEHOLDER_DiningChair_02`, `furn_PLACEHOLDER_DiningChair_03`, `furn_PLACEHOLDER_DiningChair_04`, `furn_PLACEHOLDER_DiningChair_05`, `furn_PLACEHOLDER_DiningChair_06`, `furn_PLACEHOLDER_BarStool_01`, `furn_PLACEHOLDER_BarStool_02`, `furn_PLACEHOLDER_Fridge`, `furn_PLACEHOLDER_SofaBed`, `furn_PLACEHOLDER_Armchair_01`, `furn_PLACEHOLDER_Armchair_02`, `furn_PLACEHOLDER_SideTable_Bedroom1`, `furn_PLACEHOLDER_WC_Bath1`, `furn_PLACEHOLDER_Shower_Bath1`
- **L1 light anchors:** 31 IDs as listed in the L1 Light anchors table above.
- **L2 openings:** `open_L2_JuniorBath_Door`, `open_L2_JuniorBath_Window_W`, `open_L2_JuniorBed_Slider_Balcony`, `open_L2_JuniorBed_Door`, `open_L2_Bedroom2_Door`, `open_L2_Bedroom2_Window_E`, `open_L2_Bedroom3_Door`, `open_L2_Bedroom3_Window_E`, `open_L2_Bath2_Door`, `open_L2_Bath2_Window_E`, `open_L2_Bath3_Door`, `open_L2_Bath3_Window_E`
- **L2 millwork:** `arch_L2_JuniorBath_Vanity`, `arch_L2_JuniorBath_MirrorCabinet`, `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E`, `arch_L2_Laundry_Counter`, `arch_L2_Laundry_TallCabinet`, `arch_L2_Bedroom2_Wardrobe_W`, `arch_L2_Bedroom3_Wardrobe_W`, `arch_L2_Bath2_Vanity`, `arch_L2_Bath2_MirrorCabinet`, `arch_L2_Bath3_Vanity`, `arch_L2_Bath3_MirrorCabinet`
- **L2 placeholders:** `furn_PLACEHOLDER_WC_JuniorBath`, `furn_PLACEHOLDER_Shower_JuniorBath`, `furn_PLACEHOLDER_Bed_JuniorMaster`, `furn_PLACEHOLDER_StudyTable_Junior`, `furn_PLACEHOLDER_StudyChair_Junior`, `furn_PLACEHOLDER_Fridge_Laundry`, `furn_PLACEHOLDER_Washer`, `furn_PLACEHOLDER_Dryer`, `furn_PLACEHOLDER_BunkBed`, `furn_PLACEHOLDER_StudyTable_02`, `furn_PLACEHOLDER_StudyChair_02`, `furn_PLACEHOLDER_Bed_Bedroom3`, `furn_PLACEHOLDER_StudyTable_03`, `furn_PLACEHOLDER_StudyChair_03`, `furn_PLACEHOLDER_WC_Bath2`, `furn_PLACEHOLDER_Shower_Bath2`, `furn_PLACEHOLDER_WC_Bath3`, `furn_PLACEHOLDER_Shower_Bath3`
- **L2 light anchors:** 34 IDs as listed in the L2 Light anchors table above.
- **L3 openings:** `open_L3_MasterBed_Slider_Balcony`, `open_L3_MasterBed_Door`, `open_L3_WIWMaster_Opening`, `open_L3_WIWMaster_Window_E`, `open_L3_MasterBath_Door`, `open_L3_MasterBath_Window_E`
- **L3 millwork:** `arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W`, `arch_L3_Master_TV_Partition`, `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet`
- **L3 placeholders:** `furn_PLACEHOLDER_Ottoman`, `furn_PLACEHOLDER_Bed_King`, `furn_PLACEHOLDER_BedsideTable_01`, `furn_PLACEHOLDER_BedsideTable_02`, `furn_PLACEHOLDER_StudyTable_Master`, `furn_PLACEHOLDER_StudyChair_Master_01`, `furn_PLACEHOLDER_StudyChair_Master_02`, `furn_PLACEHOLDER_TV_Master`, `furn_PLACEHOLDER_WC_MasterBath`, `furn_PLACEHOLDER_Shower_MasterBath`
- **L3 light anchors:** 21 IDs as listed in the L3 Light anchors table above.

Removed in R2: `open_L1_Living_Kitchen_Opening`, `open_L1_Stair_Opening`; `ac-ledge-west` (L2 room), `open_L2_WIWJunior_Opening`, `open_L2_FamilyHall_Stair_Opening`; `ac-ledge-ne` (L3 room), `open_L3_WIWMaster_Slider`, `open_L3_WIWMaster_Window_N`. No stair flight, treads, landings, handrails or stair-related openings exist on any floor.

## Verification checklist for M1.2 modellers

- [ ] Room rectangles, L-shape extra rects, and FCH values match `specs/l*.json` exactly (R2 revision).
- [ ] Extents and closure checks match the JSON entries; unresolved deviations are left Open and not silently shifted.
- [ ] Every opening, millwork item, placeholder, and light anchor in the JSON exists in the floor scene or is explicitly logged as deferred.
- [ ] Strict `sculta eval --strict --critique` passes per room/floor with `WT=ok`, `NM=0`, `B=0`, and 0 `PART_INTERSECTION`.
- [ ] Scene GLB exported with `--scene` to `exports/blender/` and checked with `sculta inspect`; previews written to `exports/previews/`.
- [ ] Any deviation from `specs/l*.json` is added to `docs/ASSUMPTIONS.md` with an evidence reference.
