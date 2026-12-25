# Room Specifications

Source of truth for room dimensions, openings, millwork, furniture placeholders, and light anchors. **The frozen, machine-readable contract lives in `specs/l1-ground-floor.json`, `specs/l2-first-floor.json`, and `specs/l3-second-floor.json`.** This document summarises those files; if anything here conflicts with `specs/l*.json`, the JSON files win. Every assumed value is logged in `docs/ASSUMPTIONS.md`.

## Conventions

- **Units:** millimetres (mm).
- **Axes:** right-handed Z-up. X = east, Y = north, Z = up. Floor scene local origin `(0,0,0)` at the plan SW outer corner on finished floor level (FFL).
- **FFL datum:** `world_z_mm` is the floor's FFL elevation within the building datum: L1 = 0, L2 = +3400, L3 = +6550; Ceiling Height datum = +9700.
- **Inputs:** `inputs/` is read-only supplied material. Never modify files there.
- **Status legend:** `Open` (unresolved / discrepancy logged) / `Assumed` (working value, logged in ASSUMPTIONS) / `Confirmed` (matches frozen source data or verified from source) / `Blocked` (cannot model until answered).
- **Ceiling rule:** assumed RC slab/roof 150 mm; structural slab-to-slab = L1 3250, L2 3000, L3 3000. Plaster drop = 150 mm typical flat (recessed downlights/drivers) and 250 mm at cove / bulkhead / concealed AC zones. FCH = structural height − drop: L1 3100 typical / 3000 cove; L2 2850 / 2750; L3 2850 / 2750.
- **Exterior / open zones:** plaster drop 0; `fch_mm` is null (no ceiling) except the roofed car porch and service block where 3250 is the structural roof soffit.
- **Areas of responsibility:** architecture objects use `arch_<Floor>_<Room>_<Element>`; openings use `open_<Floor>_<Room>_<Name>`; M2 furniture placeholders use `furn_PLACEHOLDER_<Item>`; light anchors use `LIGHT_ANCHOR_<Room>_<Type>_<NN>`.

## File & naming map

| Floor | Spec file | Floor scene model target | Scene GLB | Preview |
| --- | --- | --- | --- | --- |
| L1 Ground Floor | `specs/l1-ground-floor.json` | `models/l1/` | `exports/blender/l1-ground-floor.glb` | `exports/previews/l1-ground-floor.png` |
| L2 First Floor | `specs/l2-first-floor.json` | `models/l2/` | `exports/blender/l2-first-floor.glb` | `exports/previews/l2-first-floor.png` |
| L3 Second Floor | `specs/l3-second-floor.json` | `models/l3/` | `exports/blender/l3-second-floor.glb` | `exports/previews/l3-second-floor.png` |

Naming rules: `snake_case` IDs; `arch_*` permanent architecture (floors, walls, ceilings, soffits, columns, built-ins); `open_*` doors/windows/openings; `furn_*` M2 replaceable furniture placeholders; `LIGHT_ANCHOR_*` light positions.

## Building summary schedule

| Item | Value | Unit | Note / source | Status |
| --- | --- | --- | --- | --- |
| Floors | 3 modelled levels: L1 Ground, L2 First, L3 Second | — | L1/L2/L3 floor scenes; L3 roof/ceiling-height datum +9700 | Confirmed |
| Rooms per floor | L1: 8 / L2: 13 / L3: 10 | count | Sum 31 room programmes; L2 `stairwell` and L3 `void` added from frozen stair/void data | Confirmed |
| FFL elevations | L1 0; L2 +3400; L3 +6550; Ceiling Height +9700 | mm | Elevation references `inputs/ceiling-height-reference-front.png` and `-rear.png` | Confirmed |
| Floor-to-floor height | L1→L2 3400; L2→L3 3150; L3→Ceiling Height 3150 | mm | Elevation references | Confirmed |
| Assumed slab / roof thickness | 150 | mm | `GA-002`; structural clear = F2F − 150 | Assumed |
| Structural clear height | L1 3250; L2 3000; L3 3000 | mm | `GA-002` | Assumed |
| Plaster drop — typical / cove-bulkhead | 150 / 250 | mm | `GA-003`, `GA-004`; CD table in ASSUMPTIONS | Assumed |
| Clear height FCH — typical / cove-bulkhead | L1 3100 / 3000; L2 2850 / 2750; L3 2850 / 2750 | mm | `GA-003`, `GA-004` | Assumed |
| Overall extents | L1 16690 × 6705; L2 14760 × 6705; L3 14835 × 6705 | mm | Frozen plan chains; L1 right chain sums 6695 (−10 mm, `ID-004`); L3 top printed 13930 vs bottom 14835 (−905 mm, `ID-006`) | Assumed / Open |
| Wall thickness assumptions | Exterior 200; interior 150 | mm | `GA-005` | Assumed |
| Source PDF | `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` (15 pages) | — | Plans on PDF pp.3–5; moodboard pp.6–14; SHA256 in ASSUMPTIONS | Confirmed |
| Source elevation references | `inputs/ceiling-height-reference-front.png`, `inputs/ceiling-height-reference-rear.png` | — | Level bands; SHA256 in ASSUMPTIONS | Confirmed |
| Overall status | M1.1 specs extracted; assumed values logged | — | Ready for M1.2 blockout modelling | Assumed |

## L1 — Ground Floor (`ground-floor`, `specs/l1-ground-floor.json`)

- Floor scene world Z = 0 mm; extents 16690 × 6705 mm; FFL local = 0.
- Levels: FFL 0 mm; upper FFL 3400 mm; F2F 3400 mm; structural clear 3250 mm; FCH typical 3100 mm / cove-bulkhead 3000 mm.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `car-porch` | Car Porch | exterior | 0..5565 × 0..5505 | — | 0 | 3250 | Confirmed |
| `service-block` | Service Block (TNB / Refuse) | exterior | 0..2600 × 5505..6705 | — | 0 | 3250 | Assumed |
| `living-dining-entry` | Living / Dining / Entry | interior | 6140..11040 × 0..5505 | — | 250 | 3000 | Assumed |
| `utility` | Utility | interior | 6140..8000 × 5505..6705 | — | 150 | 3100 | Assumed |
| `stairs` | Stairwell (Ground to First) | interior | 8000..11040 × 5050..6705 | — | 250 | 3000 | Assumed |
| `kitchen` | Kitchen | interior | 11040..16690 × 0..4045 | — | 150 | 3100 | Assumed |
| `bedroom-1` | Bedroom 1 (Sofa Bed / Guest / Family Room) | interior | 11040..14210 × 4045..6705 | 14210..16690 × 5105..6705 | 150 | 3100 | Assumed |
| `bath-1` | Bathroom 1 | interior | 14210..16690 × 4045..5105 | — | 150 | 3100 | Assumed |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L1_Entry_Door` | door | `living-dining-entry` | W | 4200..5100 | 900 × 2200 | 0 / 2200 | Assumed |
| `open_L1_Living_Window_W` | window | `living-dining-entry` | W | 1050..2700 | 1650 × 1500 | 900 / 2400 | Assumed |
| `open_L1_Living_Kitchen_Opening` | opening | `living-dining-entry` | E | 0..4045 | 4045 × 3000 | 0 / 3000 | Confirmed |
| `open_L1_Utility_Door` | door | `utility` | S | 6950..7650 | 700 × 2100 | 0 / 2100 | Assumed |
| `open_L1_Stair_Opening` | opening | `stairs` | S | 8300..9800 | 1500 × 2400 | 0 / 2400 | Assumed |
| `open_L1_Kitchen_Window_E` | window | `kitchen` | E | 1000..2000 | 1000 × 1200 | 1100 / 2300 | Assumed |
| `open_L1_Bedroom1_Door` | door | `bedroom-1` | S | 11250..12150 | 900 × 2100 | 0 / 2100 | Assumed |
| `open_L1_Bedroom1_Window_E` | window | `bedroom-1` | E | 5250..6450 | 1200 × 1500 | 900 / 2400 | Assumed |
| `open_L1_Bath1_Door` | door | `bath-1` | S | 15300..16050 | 750 × 2100 | 0 / 2100 | Assumed |
| `open_L1_Bath1_Window_E` | window | `bath-1` | E | 4400..5000 | 600 × 900 | 1500 / 2400 | Assumed |
| `open_L1_TNB_Door` | door | `service-block` | S | 300..1100 | 800 × 2100 | 0 / 2100 | Assumed |
| `open_L1_Refuse_Door` | door | `service-block` | S | 1700..2500 | 800 × 2100 | 0 / 2100 | Assumed |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L1_Shoe_Cabinet` | `living-dining-entry` | Shoe cabinet (tall + bench/nook) | 450 × 1230 × 2400 | [6365, 3565, 1200] | Assumed |
| `arch_L1_TV_Cabinet` | `living-dining-entry` | TV cabinet (low console) + feature wall panel | 3000 × 450 × 2400 | [8500, 225, 1200] | Assumed |
| `arch_L1_Entry_Partition` | `living-dining-entry` | Entry partition screen (reeded glass + wood sliding panel) | 900 × 100 × 2400 | [7100, 4150, 1200] | Assumed |
| `arch_L1_Kitchen_Counter_South` | `kitchen` | Base counter run along south wall (with cooktop) | 4040 × 650 × 900 | [14670, 325, 450] | Assumed |
| `arch_L1_Kitchen_Counter_East` | `kitchen` | Base counter run along east wall | 650 × 1600 × 900 | [16365, 1400, 450] | Assumed |
| `arch_L1_Kitchen_Island` | `kitchen` | Kitchen peninsula / island with breakfast bar | 810 × 1250 × 900 | [13100, 1560, 450] | Assumed |
| `arch_L1_Kitchen_TallUnit` | `kitchen` | Tall unit / pantry cabinet along north edge of kitchen | 800 × 590 × 2400 | [14650, 3755, 1200] | Assumed |
| `arch_L1_Bath1_Vanity` | `bath-1` | Wall-hung vanity + vessel basin | 900 × 500 × 850 | [14800, 4855, 425] | Assumed |
| `arch_L1_Bath1_MirrorCabinet` | `bath-1` | Mirror cabinet with open shelves | 900 × 150 × 800 | [14800, 5030, 1650] | Assumed |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Sofa_LShape` | `living-dining-entry` | L-shape sofa | 2800 × 1800 × 750 | [8400, 1750, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_TV` | `living-dining-entry` | Television (65-75 inch) | 1400 × 80 × 800 | [8500, 130, 1250] | 0° | Assumed |
| `furn_PLACEHOLDER_CoffeeTable` | `living-dining-entry` | Coffee table | 1100 × 600 × 400 | [8600, 600, 200] | 0° | Assumed |
| `furn_PLACEHOLDER_DiningTable` | `living-dining-entry` | Dining table (6 seat) | 1000 × 1800 × 750 | [11400, 1700, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_DiningChair_01` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [10780, 1200, 450] | 90° | Assumed |
| `furn_PLACEHOLDER_DiningChair_02` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [10780, 2200, 450] | 90° | Assumed |
| `furn_PLACEHOLDER_DiningChair_03` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [12020, 1200, 450] | 270° | Assumed |
| `furn_PLACEHOLDER_DiningChair_04` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [12020, 2200, 450] | 270° | Assumed |
| `furn_PLACEHOLDER_DiningChair_05` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [11400, 650, 450] | 180° | Assumed |
| `furn_PLACEHOLDER_DiningChair_06` | `living-dining-entry` | Dining chair | 450 × 450 × 900 | [11400, 2750, 450] | 0° | Assumed |
| `furn_PLACEHOLDER_BarStool_01` | `kitchen` | Bar stool | 380 × 380 × 700 | [12480, 1300, 350] | 90° | Assumed |
| `furn_PLACEHOLDER_BarStool_02` | `kitchen` | Bar stool | 380 × 380 × 700 | [12480, 1850, 350] | 90° | Assumed |
| `furn_PLACEHOLDER_Fridge` | `kitchen` | Refrigerator | 850 × 590 × 1800 | [13750, 3755, 900] | 0° | Assumed |
| `furn_PLACEHOLDER_SofaBed` | `bedroom-1` | Sofa bed | 2000 × 900 × 850 | [13150, 6210, 425] | 0° | Assumed |
| `furn_PLACEHOLDER_Armchair_01` | `bedroom-1` | Lounge armchair | 750 × 750 × 750 | [11800, 4800, 375] | -20° | Assumed |
| `furn_PLACEHOLDER_Armchair_02` | `bedroom-1` | Lounge armchair | 750 × 750 × 750 | [12600, 5500, 375] | 15° | Assumed |
| `furn_PLACEHOLDER_SideTable_Bedroom1` | `bedroom-1` | Side table | 450 × 450 × 500 | [11400, 5450, 250] | 0° | Assumed |
| `furn_PLACEHOLDER_WC_Bath1` | `bath-1` | Wall-hung WC | 380 × 650 × 420 | [15500, 4780, 420] | 0° | Assumed |
| `furn_PLACEHOLDER_Shower_Bath1` | `bath-1` | Glass shower enclosure | 900 × 1000 × 2000 | [16240, 4545, 1000] | 0° | Assumed |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Living_Downlight_01` | `living-dining-entry` | downlight | [7300, 1300, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Downlight_02` | `living-dining-entry` | downlight | [7300, 3200, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Downlight_03` | `living-dining-entry` | downlight | [8600, 1300, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Downlight_04` | `living-dining-entry` | downlight | [8600, 3200, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Downlight_05` | `living-dining-entry` | downlight | [9900, 1300, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Downlight_06` | `living-dining-entry` | downlight | [9900, 3200, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Living_Cove_01` | `living-dining-entry` | linear_cove | [8500, 150, 3000] | FCH | Perimeter cove / curtain pelmet at TV wall (p14) |
| `LIGHT_ANCHOR_Living_Track_01` | `living-dining-entry` | track | [8600, 2600, 3000] | FCH | Black track with spotlights, running E-W (p14) |
| `LIGHT_ANCHOR_Dining_Downlight_01` | `living-dining-entry` | downlight | [11200, 1200, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Dining_Downlight_02` | `living-dining-entry` | downlight | [11200, 2200, 3000] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Entry_Downlight_01` | `living-dining-entry` | downlight | [6600, 4600, 3000] | FCH | Entry foyer downlight |
| `LIGHT_ANCHOR_Utility_Downlight_01` | `utility` | downlight | [7070, 6105, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [8700, 5850, 3000] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [9900, 5850, 3000] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_Kitchen_Downlight_01` | `kitchen` | downlight | [12200, 1000, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Kitchen_Downlight_02` | `kitchen` | downlight | [12200, 3000, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Kitchen_Downlight_03` | `kitchen` | downlight | [14200, 1200, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Kitchen_Downlight_04` | `kitchen` | downlight | [14200, 2700, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Kitchen_Pendant_01` | `kitchen` | pendant | [13100, 1150, 3100] | FCH | Dome pendant over island; drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Pendant_02` | `kitchen` | pendant | [13100, 1560, 3100] | FCH | Dome pendant over island; drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Pendant_03` | `kitchen` | pendant | [13100, 1970, 3100] | FCH | Dome pendant over island; drops ~700 mm to shade at z~2400 |
| `LIGHT_ANCHOR_Kitchen_Strip_01` | `kitchen` | led_strip | [14200, 320, 900] | counter | Under-cabinet LED strip along south counter run |
| `LIGHT_ANCHOR_Kitchen_Strip_02` | `kitchen` | led_strip | [16340, 1400, 900] | counter | Under-cabinet LED strip along east counter run |
| `LIGHT_ANCHOR_Bedroom1_Downlight_01` | `bedroom-1` | downlight | [11800, 4500, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Bedroom1_Downlight_02` | `bedroom-1` | downlight | [13000, 4800, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Bedroom1_Downlight_03` | `bedroom-1` | downlight | [13150, 6100, 3100] | FCH | Recessed LED downlight |
| `LIGHT_ANCHOR_Bedroom1_Downlight_04` | `bedroom-1` | downlight | [15200, 5950, 3100] | FCH | Recessed LED downlight in east alcove |
| `LIGHT_ANCHOR_Bath1_Downlight_01` | `bath-1` | downlight | [14800, 4550, 3100] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath1_Downlight_02` | `bath-1` | downlight | [16000, 4550, 3100] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath1_Exhaust_01` | `bath-1` | exhaust | [15750, 4575, 3100] | FCH | Linear ceiling exhaust over shower zone (p9) |
| `LIGHT_ANCHOR_Bath1_MirrorLED_01` | `bath-1` | wall_light | [14800, 5040, 2050] | wall | Mirror cabinet warm LED backlight (p9) |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents | 5565, 575, 4900, 3170, 2480 | 16690 | 16690 | 0 mm | Confirmed |
| X bottom chain sums to extents | 5565, 575, 4900, 3850, 1800 | 16690 | 16690 | 0 mm | Confirmed |
| Y left chain sums to extents | 1200, 1460, 4045 | 6705 | 6705 | 0 mm | Confirmed |
| Y right chain sums to extents | 1600, 1050, 590, 3455 | 6695 | 6705 | -10 mm | Open — 10 mm closure discrepancy in plan right chain; absorbed in kitchen/bedroom-1 Y boundary (ID-004) |
| Room coverage extents 16690 × 6705 | 16690, 6705 | — | — | — | Assumed — Interior rooms cover building footprint; 575 bay X 5565..6140 and top strip X 2600..6140 Y 5505..6705 are wall/porch recess zones not rooms; stair footprint overlaps living 500 mm (ID-013) |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.3, 4, 6, 7, 8, 9, 11, 14 (Ground floor furniture layout plan + moodboard p6 shoe cabinet, p7 TV cabinet, p8 kitchen, p9 bathroom 1, p11 partition, p14 plaster ceiling); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; FFL L2 = +3400); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 1 to Level 2 = 3150; Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## L2 — First Floor (`first-floor`, `specs/l2-first-floor.json`)

- Floor scene world Z = 3400 mm; extents 14760 × 6705 mm; FFL local = 0.
- Levels: FFL 3400 mm; upper FFL 6550 mm; F2F 3150 mm; structural clear 3000 mm; FCH typical 2850 mm / cove-bulkhead 2750 mm.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `balcony` | Balcony | exterior | 0..1630 × 0..3905 | — | 0 | — | Confirmed |
| `ac-ledge-west` | AC Ledge (West) | exterior | 0..1630 × 3905..6705 | — | 0 | — | Confirmed |
| `junior-master-bath` | Junior Master Bathroom | interior | 1630..3550 × 3905..6705 | — | 150 | 2850 | Assumed |
| `wiw-junior` | Walk-in Wardrobe (Junior Master) | interior | 3550..5730 × 4182..6705 | — | 150 | 2850 | Assumed |
| `junior-master-bedroom` | Junior Master Bedroom | interior | 1630..5730 × 0..4182 | — | 250 | 2750 | Assumed |
| `family-hall` | Family Hall / Laundry | interior | 5730..8630 × 0..4182 | — | 150 | 2850 | Assumed |
| `stairwell` | Stairwell (First to Second) | interior | 5730..8630 × 4182..6705 | — | 250 | 2750 | Assumed |
| `bedroom-2` | Bedroom 2 | interior | 8630..12280 × 3461..5105 | 8630..13930 × 5105..6705 | 250 | 2750 | Assumed |
| `bath-2` | Bathroom 2 | interior | 12280..14760 × 3455..5105 | — | 150 | 2850 | Assumed |
| `bedroom-3` | Bedroom 3 | interior | 8630..12280 × 0..3455 | 12280..13930 × 0..1805 | 250 | 2750 | Assumed |
| `bath-3` | Bathroom 3 | interior | 12280..14760 × 1805..3455 | — | 150 | 2850 | Assumed |
| `ac-ledge-ne` | AC Ledge (North-East) | exterior | 13930..14760 × 5105..6705 | — | 0 | — | Confirmed |
| `ac-ledge-se` | AC Ledge (South-East) | exterior | 13930..14760 × 0..1805 | — | 0 | — | Confirmed |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L2_JuniorBath_Door` | door | `junior-master-bath` | S | 2500..3250 | 750 × 2100 | 0 / 2100 | Assumed |
| `open_L2_JuniorBath_Window_W` | window | `junior-master-bath` | W | 5500..6200 | 700 × 1200 | 1500 / 2700 | Assumed |
| `open_L2_WIWJunior_Opening` | opening | `wiw-junior` | S | 3650..4600 | 950 × 2400 | 0 / 2400 | Assumed |
| `open_L2_JuniorBed_Slider_Balcony` | slider | `junior-master-bedroom` | W | 250..2050 | 1800 × 2400 | 0 / 2400 | Assumed |
| `open_L2_JuniorBed_Door` | door | `junior-master-bedroom` | E | 3100..4000 | 900 × 2100 | 0 / 2100 | Assumed |
| `open_L2_FamilyHall_Stair_Opening` | opening | `family-hall` | N | 6530..8430 | 1900 × 2750 | 0 / 2750 | Assumed |
| `open_L2_Bedroom2_Door` | door | `bedroom-2` | W | 3500..4300 | 800 × 2100 | 0 / 2100 | Assumed |
| `open_L2_Bedroom2_Window_E` | window | `bedroom-2` | E | 5600..6400 | 800 × 1500 | 900 / 2400 | Assumed |
| `open_L2_Bedroom3_Door` | door | `bedroom-3` | W | 2100..3000 | 900 × 2100 | 0 / 2100 | Assumed |
| `open_L2_Bedroom3_Window_E` | window | `bedroom-3` | E | 250..1050 | 800 × 1500 | 900 / 2400 | Assumed |
| `open_L2_Bath2_Door` | door | `bath-2` | W | 4300..5100 | 800 × 2100 | 0 / 2100 | Assumed |
| `open_L2_Bath2_Window_E` | window | `bath-2` | E | 4200..4900 | 700 × 1200 | 1500 / 2700 | Assumed |
| `open_L2_Bath3_Door` | door | `bath-3` | W | 1850..2600 | 750 × 2100 | 0 / 2100 | Assumed |
| `open_L2_Bath3_Window_E` | window | `bath-3` | E | 2100..2800 | 700 × 1200 | 1500 / 2700 | Assumed |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L2_JuniorBath_Vanity` | `junior-master-bath` | Wall-hung vanity + vessel basin | 550 × 1200 × 850 | [3275, 5000, 425] | Assumed |
| `arch_L2_JuniorBath_MirrorCabinet` | `junior-master-bath` | Mirror cabinet | 150 × 1200 × 800 | [3465, 5000, 1700] | Assumed |
| `arch_L2_WIWJunior_Rack_N` | `wiw-junior` | WIW wardrobe racks along north wall | 1980 × 550 × 2400 | [4640, 6430, 1200] | Assumed |
| `arch_L2_WIWJunior_Rack_E` | `wiw-junior` | WIW wardrobe racks along east wall | 550 × 1850 × 2400 | [5455, 5225, 1200] | Assumed |
| `arch_L2_Laundry_Counter` | `family-hall` | Laundry cabinet run with sink | 1950 × 600 × 900 | [6925, 300, 450] | Assumed |
| `arch_L2_Laundry_TallCabinet` | `family-hall` | Tall cabinet housing washer/dryer stack | 830 × 700 × 2400 | [8215, 350, 1200] | Assumed |
| `arch_L2_Bedroom2_Wardrobe_W` | `bedroom-2` | Full-height built-in wardrobe along west wall | 550 × 2200 × 2400 | [9055, 5550, 1200] | Assumed |
| `arch_L2_Bedroom3_Wardrobe_W` | `bedroom-3` | Full-height built-in wardrobe along west wall | 550 × 1900 × 2400 | [9055, 1100, 1200] | Assumed |
| `arch_L2_Bath2_Vanity` | `bath-2` | Wall-hung vanity + basin | 1200 × 550 × 850 | [12975, 3730, 425] | Assumed |
| `arch_L2_Bath2_MirrorCabinet` | `bath-2` | Mirror cabinet + open shelf | 1200 × 150 × 800 | [12975, 3530, 1650] | Assumed |
| `arch_L2_Bath3_Vanity` | `bath-3` | Wall-hung vanity + basin | 1200 × 550 × 850 | [13400, 2080, 425] | Assumed |
| `arch_L2_Bath3_MirrorCabinet` | `bath-3` | Mirror cabinet + open shelf | 1200 × 150 × 800 | [13400, 1880, 1650] | Assumed |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_WC_JuniorBath` | `junior-master-bath` | Wall-hung WC | 550 × 380 × 420 | [1905, 4600, 420] | 0° | Assumed |
| `furn_PLACEHOLDER_Shower_JuniorBath` | `junior-master-bath` | Glass shower enclosure | 900 × 900 × 2000 | [2080, 6255, 1000] | 0° | Assumed |
| `furn_PLACEHOLDER_Bed_JuniorMaster` | `junior-master-bedroom` | Queen bed | 1800 × 2000 × 600 | [2600, 3130, 300] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyTable_Junior` | `junior-master-bedroom` | Study table | 600 × 1200 × 750 | [5350, 900, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyChair_Junior` | `junior-master-bedroom` | Study chair | 500 × 500 × 850 | [4900, 900, 425] | 90° | Assumed |
| `furn_PLACEHOLDER_Fridge_Laundry` | `family-hall` | Refrigerator (family area) | 800 × 700 × 1800 | [6300, 3830, 900] | 0° | Assumed |
| `furn_PLACEHOLDER_Washer` | `family-hall` | Washing machine (stacked) | 600 × 650 × 850 | [8215, 350, 450] | 0° | Assumed |
| `furn_PLACEHOLDER_Dryer` | `family-hall` | Dryer (stacked above washer) | 600 × 650 × 850 | [8215, 350, 1325] | 0° | Assumed |
| `furn_PLACEHOLDER_BunkBed` | `bedroom-2` | Bunk bed | 2000 × 900 × 1800 | [10400, 6255, 900] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyTable_02` | `bedroom-2` | Loose study table | 700 × 900 × 750 | [13400, 5900, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyChair_02` | `bedroom-2` | Study chair | 500 × 500 × 850 | [12800, 5900, 425] | 90° | Assumed |
| `furn_PLACEHOLDER_Bed_Bedroom3` | `bedroom-3` | Single bed | 1000 × 2000 × 600 | [10800, 1750, 300] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyTable_03` | `bedroom-3` | Loose study table | 700 × 1200 × 750 | [13450, 900, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyChair_03` | `bedroom-3` | Study chair | 500 × 500 × 850 | [12900, 900, 425] | 90° | Assumed |
| `furn_PLACEHOLDER_WC_Bath2` | `bath-2` | Wall-hung WC | 600 × 380 × 420 | [14460, 4600, 420] | 0° | Assumed |
| `furn_PLACEHOLDER_Shower_Bath2` | `bath-2` | Glass shower enclosure | 1000 × 900 × 2000 | [14260, 3905, 1000] | 0° | Assumed |
| `furn_PLACEHOLDER_WC_Bath3` | `bath-3` | Wall-hung WC | 600 × 380 × 420 | [14460, 2350, 420] | 0° | Assumed |
| `furn_PLACEHOLDER_Shower_Bath3` | `bath-3` | Glass shower enclosure | 960 × 900 × 2000 | [14280, 3005, 1000] | 0° | Assumed |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_JuniorBath_Downlight_01` | `junior-master-bath` | downlight | [2400, 4500, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_JuniorBath_Downlight_02` | `junior-master-bath` | downlight | [2400, 6000, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_JuniorBath_Exhaust_01` | `junior-master-bath` | exhaust | [2200, 6255, 2850] | FCH | Ceiling exhaust over shower zone |
| `LIGHT_ANCHOR_JuniorBath_MirrorLED_01` | `junior-master-bath` | wall_light | [3470, 5000, 2100] | wall | Mirror cabinet warm LED |
| `LIGHT_ANCHOR_WIWJunior_Downlight_01` | `wiw-junior` | downlight | [4600, 5200, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_WIWJunior_Strip_01` | `wiw-junior` | led_strip | [4640, 6300, 2300] | millwork | Warm LED strip along north wardrobe rack (p12) |
| `LIGHT_ANCHOR_WIWJunior_Strip_02` | `wiw-junior` | led_strip | [5455, 5225, 2300] | millwork | Warm LED strip along east wardrobe rack (p12) |
| `LIGHT_ANCHOR_JuniorBed_Downlight_01` | `junior-master-bedroom` | downlight | [2500, 1500, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_02` | `junior-master-bedroom` | downlight | [3600, 1500, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_03` | `junior-master-bedroom` | downlight | [2500, 3200, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Downlight_04` | `junior-master-bedroom` | downlight | [4500, 2600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_JuniorBed_Cove_01` | `junior-master-bedroom` | linear_cove | [3680, 120, 2750] | FCH | Perimeter cove / curtain pelmet at balcony wall (p14) |
| `LIGHT_ANCHOR_FamilyHall_Downlight_01` | `family-hall` | downlight | [6600, 2500, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_FamilyHall_Downlight_02` | `family-hall` | downlight | [7600, 2300, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_FamilyHall_Strip_01` | `family-hall` | led_strip | [6925, 380, 1500] | millwork | Under-cabinet LED strip along laundry run |
| `LIGHT_ANCHOR_Stairwell_Downlight_01` | `stairwell` | downlight | [6400, 5400, 2750] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_Stairwell_Downlight_02` | `stairwell` | downlight | [7600, 5400, 2750] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_Bedroom2_Downlight_01` | `bedroom-2` | downlight | [9500, 4600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_02` | `bedroom-2` | downlight | [11100, 4600, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_03` | `bedroom-2` | downlight | [10000, 5900, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Downlight_04` | `bedroom-2` | downlight | [12000, 5900, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom2_Cove_01` | `bedroom-2` | linear_cove | [11250, 6630, 2750] | FCH | Cove / curtain pelmet at bed alcove north wall (p14) |
| `LIGHT_ANCHOR_Bath2_Downlight_01` | `bath-2` | downlight | [12700, 4700, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath2_Downlight_02` | `bath-2` | downlight | [13000, 3800, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath2_Exhaust_01` | `bath-2` | exhaust | [13600, 4200, 2850] | FCH | Ceiling exhaust |
| `LIGHT_ANCHOR_Bath2_MirrorLED_01` | `bath-2` | wall_light | [12975, 3500, 2050] | wall | Mirror cabinet LED |
| `LIGHT_ANCHOR_Bedroom3_Downlight_01` | `bedroom-3` | downlight | [9800, 1700, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom3_Downlight_02` | `bedroom-3` | downlight | [11500, 1700, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_Bedroom3_Downlight_03` | `bedroom-3` | downlight | [13200, 900, 2750] | FCH | Recessed downlight in alcove |
| `LIGHT_ANCHOR_Bedroom3_Cove_01` | `bedroom-3` | linear_cove | [10800, 3380, 2750] | FCH | Cove / curtain pelmet at north wall (p14) |
| `LIGHT_ANCHOR_Bath3_Downlight_01` | `bath-3` | downlight | [12800, 2900, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath3_Downlight_02` | `bath-3` | downlight | [13400, 2900, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_Bath3_Exhaust_01` | `bath-3` | exhaust | [14000, 3000, 2850] | FCH | Ceiling exhaust |
| `LIGHT_ANCHOR_Bath3_MirrorLED_01` | `bath-3` | wall_light | [13400, 1880, 2050] | wall | Mirror cabinet LED |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents | 1630, 1920, 5080, 3650, 2480 | 14760 | 14760 | 0 mm | Confirmed |
| X bottom chain sums to extents | 1630, 4100, 2900, 3650, 2480 | 14760 | 14760 | 0 mm | Confirmed |
| Y left chain sums to extents | 2800, 3905 | 6705 | 6705 | 0 mm | Confirmed |
| Y right chain sums to extents | 1600, 1650, 1650, 1805 | 6705 | 6705 | 0 mm | Confirmed |
| Bath south wall (Y=3905) vs WIW/bedroom north boundary (Y=4182) | 3905, 277, 4182 | 4182 | 4182 | 0 mm | Assumed — 277 mm band X 3550..5730 between Y=3905 and Y=4182 treated as wall/structural zone, not a room (ID-008) |
| Bedroom 2 main Y0 (3461) vs bath-3/bedroom-3 Y1 (3455) | 3455, 6, 3461 | 3461 | 3461 | 6 mm | Assumed — 6 mm rounding gap between bedroom-2 main strip and bedroom-3/bath-3 band; treated as wall zone |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.4, 10, 12, 13, 14 (First floor furniture layout plan + moodboard p10 family area, p12 walk-in wardrobe, p13 bedroom wardrobe, p14 plaster ceiling); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; Level 1 to Level 2 = 3150); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 1 to Level 2 = 3150; Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## L3 — Second Floor (`second-floor`, `specs/l3-second-floor.json`)

- Floor scene world Z = 6550 mm; extents 14835 × 6705 mm; FFL local = 0.
- Levels: FFL 6550 mm; upper FFL 9700 mm; F2F 3150 mm; structural clear 3000 mm; FCH typical 2850 mm / cove-bulkhead 2750 mm.

### Room schedule

| Room ID | Room name | Zone | Rect x0..x1 × y0..y1 (mm) | Extra rect (L-shape) | Plaster drop | FCH | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `rc-flat-roof` | RC Flat Roof (with Parapet) | exterior | 0..3550 × 3905..6705 | 0..1630 × 2705..3905 | 0 | — | Assumed |
| `balcony` | Balcony | exterior | 0..4600 × 0..2705 | — | 0 | — | Confirmed |
| `void` | Double-Height Void | void | 1630..4600 × 2705..3905 | — | 0 | — | Assumed |
| `stairs` | Stairwell (Second to First) | interior | 3550..7430 × 3905..6705 | — | 250 | 2750 | Assumed |
| `wiw-master` | Walk-in Wardrobe (Master) | interior | 7430..12280 × 3905..6705 | — | 150 | 2850 | Assumed |
| `master-bedroom` | Master Bedroom | interior | 4600..12280 × 0..3905 | — | 250 | 2750 | Assumed |
| `master-bath` | Master Bathroom | interior | 12280..13930 × 2255..5105 | — | 150 | 2850 | Assumed |
| `ac-ledge-ne` | AC Ledge (North-East) | exterior | 12280..13930 × 5105..6705 | — | 0 | — | Confirmed |
| `ac-ledge-se` | AC Ledge (South-East) | exterior | 12280..13930 × 0..2255 | — | 0 | — | Confirmed |
| `ac-ledge-east` | AC Ledge (East Strip) | exterior | 13930..14835 × 0..6705 | — | 0 | — | Assumed |

### Openings

| ID | Kind | Room | Wall | Span along wall (mm) | W × H (mm) | Sill / Head | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `open_L3_MasterBed_Slider_Balcony` | slider | `master-bedroom` | W | 250..2450 | 2200 × 2400 | 0 / 2400 | Assumed |
| `open_L3_MasterBed_Door` | door | `master-bedroom` | N | 6500..7400 | 900 × 2100 | 0 / 2100 | Assumed |
| `open_L3_WIWMaster_Slider` | slider | `wiw-master` | S | 11150..12250 | 1100 × 2400 | 0 / 2400 | Assumed |
| `open_L3_WIWMaster_Window_N` | window | `wiw-master` | N | 11300..12100 | 800 × 1200 | 1500 / 2700 | Assumed |
| `open_L3_MasterBath_Door` | door | `master-bath` | W | 4300..5050 | 750 × 2100 | 0 / 2100 | Assumed |
| `open_L3_MasterBath_Window_E` | window | `master-bath` | E | 3650..4250 | 600 × 1200 | 1500 / 2700 | Assumed |

### Fixed built-ins / millwork

| Object (`arch_*`) | Room | Description | W × D × H (mm) | Center (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `arch_L3_WIW_Master_Rack_N` | `wiw-master` | WIW wardrobe racks along north wall | 3650 × 550 × 2400 | [9375, 6430, 1200] | Assumed |
| `arch_L3_WIW_Master_Rack_W` | `wiw-master` | WIW wardrobe racks along west wall | 550 × 2100 × 2400 | [7705, 5100, 1200] | Assumed |
| `arch_L3_Master_TV_Partition` | `master-bedroom` | Dark wood TV / feature partition with cove lighting | 2000 × 200 × 2400 | [9800, 3805, 1200] | Assumed |
| `arch_L3_MasterBath_Vanity` | `master-bath` | Wall-hung vanity + vessel basin | 1200 × 550 × 850 | [13290, 4830, 425] | Assumed |
| `arch_L3_MasterBath_MirrorCabinet` | `master-bath` | Mirror cabinet with open shelves | 1200 × 150 × 850 | [13290, 5030, 1650] | Assumed |

### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Room | Item | W × D × H (mm) | Center (x, y, z) | Rot Z | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_PLACEHOLDER_Ottoman` | `wiw-master` | Central ottoman | 900 × 900 × 450 | [9600, 5000, 225] | 0° | Assumed |
| `furn_PLACEHOLDER_Bed_King` | `master-bedroom` | King bed with headboard (against south wall) | 1800 × 2000 × 600 | [8600, 1000, 300] | 0° | Assumed |
| `furn_PLACEHOLDER_BedsideTable_01` | `master-bedroom` | Bedside table | 450 × 450 × 500 | [7450, 350, 250] | 0° | Assumed |
| `furn_PLACEHOLDER_BedsideTable_02` | `master-bedroom` | Bedside table | 450 × 450 × 500 | [9750, 350, 250] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyTable_Master` | `master-bedroom` | Long loose study table | 1100 × 600 × 750 | [11600, 350, 375] | 0° | Assumed |
| `furn_PLACEHOLDER_StudyChair_Master_01` | `master-bedroom` | Study chair | 450 × 450 × 800 | [11300, 800, 400] | 180° | Assumed |
| `furn_PLACEHOLDER_StudyChair_Master_02` | `master-bedroom` | Study chair | 450 × 450 × 800 | [11900, 800, 400] | 180° | Assumed |
| `furn_PLACEHOLDER_TV_Master` | `master-bedroom` | Television on feature partition | 1400 × 80 × 800 | [9800, 3660, 1250] | 0° | Assumed |
| `furn_PLACEHOLDER_WC_MasterBath` | `master-bath` | Wall-hung WC | 600 × 380 × 420 | [13630, 3850, 420] | 0° | Assumed |
| `furn_PLACEHOLDER_Shower_MasterBath` | `master-bath` | Glass shower enclosure | 730 × 800 × 2000 | [13565, 2655, 1000] | 0° | Assumed |

### Light anchors

| Anchor | Room | Type | Position (x, y, z) | z_ref | Note |
| --- | --- | --- | --- | --- | --- |
| `LIGHT_ANCHOR_Stairs_Downlight_01` | `stairs` | downlight | [4500, 5300, 2750] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_Stairs_Downlight_02` | `stairs` | downlight | [6200, 5300, 2750] | FCH | Downlight in stair bulkhead |
| `LIGHT_ANCHOR_WIWMaster_Downlight_01` | `wiw-master` | downlight | [9000, 5100, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_WIWMaster_Downlight_02` | `wiw-master` | downlight | [10100, 5100, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_WIWMaster_Downlight_03` | `wiw-master` | downlight | [11000, 4600, 2850] | FCH | Recessed downlight near entry |
| `LIGHT_ANCHOR_WIWMaster_Downlight_04` | `wiw-master` | downlight | [8700, 4500, 2850] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_WIWMaster_Strip_01` | `wiw-master` | led_strip | [9375, 6250, 2300] | millwork | Warm LED strip along north wardrobe rack (p12) |
| `LIGHT_ANCHOR_WIWMaster_Strip_02` | `wiw-master` | led_strip | [7705, 5100, 2300] | millwork | Warm LED strip along west wardrobe rack (p12) |
| `LIGHT_ANCHOR_MasterBed_Downlight_01` | `master-bedroom` | downlight | [5300, 1300, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_02` | `master-bedroom` | downlight | [5300, 3200, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_03` | `master-bedroom` | downlight | [7300, 2400, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_04` | `master-bedroom` | downlight | [10200, 2400, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_05` | `master-bedroom` | downlight | [11200, 1300, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Downlight_06` | `master-bedroom` | downlight | [11200, 3100, 2750] | FCH | Recessed downlight |
| `LIGHT_ANCHOR_MasterBed_Cove_01` | `master-bedroom` | linear_cove | [8440, 150, 2750] | FCH | Perimeter cove / curtain pelmet at balcony wall (p14) |
| `LIGHT_ANCHOR_MasterBed_Cove_02` | `master-bedroom` | linear_cove | [9800, 3700, 2750] | FCH | Cove at TV partition (p11) |
| `LIGHT_ANCHOR_MasterBed_Track_01` | `master-bedroom` | track | [8500, 2500, 2750] | FCH | Black track with spotlights, running E-W (p14) |
| `LIGHT_ANCHOR_MasterBath_Downlight_01` | `master-bath` | downlight | [12900, 3300, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_MasterBath_Downlight_02` | `master-bath` | downlight | [13100, 4650, 2850] | FCH | Moisture-rated recessed downlight |
| `LIGHT_ANCHOR_MasterBath_Exhaust_01` | `master-bath` | exhaust | [12950, 3700, 2850] | FCH | Ceiling exhaust |
| `LIGHT_ANCHOR_MasterBath_MirrorLED_01` | `master-bath` | wall_light | [13290, 5030, 2050] | wall | Mirror cabinet warm LED |

### Closure checks

| Check | Values (mm) | Sum | Expected | Deviation | Status / note |
| --- | --- | --- | --- | --- | --- |
| X top chain sums to extents | 3550, 3880, 4850, 1650, 905 | 14835 | 14835 | 0 mm | Confirmed |
| X bottom chain sums to extents | 1630, 2970, 7680, 2555 | 14835 | 14835 | 0 mm | Confirmed |
| Y left chain sums to extents | 2800, 1200, 2705 | 6705 | 6705 | 0 mm | Confirmed |
| Y right chain sums to extents | 1600, 2850, 2255 | 6705 | 6705 | 0 mm | Confirmed |
| Top printed overall 13930 vs bottom 14835 (east AC strip 905) | 13930, 905, 14835 | 14835 | 14835 | 0 mm | Assumed — 905 mm east AC-ledge strip omitted from printed top overall; adopted 14835 overall extents (ID-006) |
| Room coverage X 0..14835, Y 0..6705 | 0, 1630, 2705, 3905 | — | — | — | Assumed — Region X 0..1630, Y 2705..3905 unassigned in frozen room list; included as extra rect on rc-flat-roof (ID-015) |

Sources: `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.5, 11, 12, 14 (Second floor furniture layout plan + moodboard p11 partition, p12 walk-in wardrobe, p14 plaster ceiling); `inputs/ceiling-height-reference-front.png` pp.1 (Elevation level bands: Ground to Level 1 = 3400; Level 1 to Level 2 = 3150); `inputs/ceiling-height-reference-rear.png` pp.1 (Elevation level bands: Level 2 to Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700).

## Per-room key notes (assumed placements)

Every room rectangle, height, opening, millwork centre, placeholder centre, and anchor position above is frozen in `specs/l*.json`. The notes below capture the modelling-relevant caveats per room, keyed by room ID.

### L1 — Ground Floor

| Room ID | Key note |
| --- | --- |
| `car-porch` | Open exterior, roofed, no plaster ceiling; 3250 is roof soffit. Car porch is under the same roof as service block (assumed). |
| `service-block` | Exterior masonry enclosure split TNB / Refuse; two assumed metal service doors on Y=5505 wall from car porch; roofed assumption logged. |
| `living-dining-entry` | Open-plan with kitchen across X=11040 for Y 0..4045 (no wall). Entry door, west window to car porch, shoe cabinet, TV feature, freestanding entry partition (p11), L-sofa, dining set, cove at TV wall, track spotlights. Stair footprint overlaps living at X 8000..11040, Y 5050..5505 — use Y=5050 as boundary east of X=8000. |
| `utility` | Small utility off entry hall; door on south wall Y=5505; flat ceiling with one downlight; no millwork specified beyond room shell. |
| `stairs` | Simplified straight flight UP to L2 inside 3040 × 1655 stairwell; opening to living on Y=5050; bulkhead drop 250. |
| `kitchen` | L counters south + east (cooktop on south, window over east counter), peninsula/island with 2 stools and 3 dome pendants, fridge + tall unit in 590 mm band Y 3465..4045, under-cabinet LED strips. Open to dining. |
| `bedroom-1` | L-shaped: main X 11040..14210, Y 4045..6705 plus east alcove X 14210..16690, Y 5105..6705. Sofa-bed + 2 armchairs in west zone; sofa bed against north wall; door on Y=4045 wall; east alcove window; bath-1 carved out. |
| `bath-1` | Guest/kitchen-side bath 2480 × 1060; door on south wall Y=4045; high east window; wall-hung vanity + mirror cabinet on north wall, WC, shower at east side; linear exhaust and mirror LED. |

### L2 — First Floor

| Room ID | Key note |
| --- | --- |
| `balcony` | Open exterior balcony, no ceiling, railing/balustrade only; accessed by junior master bedroom slider. |
| `ac-ledge-west` | Exterior AC ledge; louver screen assumed; no floor finish beyond exterior concrete. |
| `junior-master-bath` | Door on Y=3905 from junior master bedroom; high west window to AC ledge; east-wall vanity + mirror cabinet, WC and 900×900 shower at NW corner (assumed layout). |
| `wiw-junior` | Open to junior master bedroom via 950 opening on Y=4182; L racks along north and east walls with LED strips. |
| `junior-master-bedroom` | Slider to balcony on west wall; bed in west part with headboard to north wall; loose study table + chair against east wall; 250 drop cove at balcony wall. |
| `family-hall` | Laundry cabinet counter + sink on south wall, tall cabinet with stacked washer/dryer at SE, fridge at NW by stair; open landing to stairwell on Y=4182; no door to stair. |
| `stairwell` | Stair zone split from family hall at Y=4182 per frozen note; connects L2 landing to L3; bulkhead drop 250. |
| `bedroom-2` | L-shaped: main X 8630..12280, Y 3461..5105 plus alcove X 8630..13930, Y 5105..6705. Door from family hall/landing on X=8630; west-wall wardrobe + bunk bed in alcove + loose study table at east end; window on alcove east wall to AC ledge NE. |
| `bath-2` | Door on X=12280 near north end; high east window to AC ledge; south-wall vanity + mirror, WC at east wall, shower at SE corner (assumed layout). |
| `bedroom-3` | L-shaped: main X 8630..12280, Y 0..3455 plus alcove X 12280..13930, Y 0..1805. Door from family hall on X=8630; west-wall wardrobe; single bed; loose study table + chair in alcove; east window to AC ledge SE. |
| `bath-3` | Door on X=12280 near Y 1850..2600; high east window; south-wall vanity + mirror, WC at east wall, shower NE corner (assumed layout). |
| `ac-ledge-ne` | Exterior AC ledge (L2, north-east); louvered screen, no ceiling. |
| `ac-ledge-se` | Exterior AC ledge (L2, south-east); louvered screen, no ceiling. |

### L3 — Second Floor

| Room ID | Key note |
| --- | --- |
| `rc-flat-roof` | Exterior RC flat roof with parapet. Extra rect X 0..1630, Y 2705..3905 assumed part of roof/ledge west of void (not assigned in frozen room list). |
| `balcony` | Open exterior balcony, no ceiling, railing/balustrade only; accessed by junior master bedroom slider. |
| `void` | Double-height void 2970 × 1200; no floor slab, no ceiling; guard/balustrade required on exposed edges. Left edge X=1630 assumed per frozen data. |
| `stairs` | Simplified straight flight UP to L2 inside 3040 × 1655 stairwell; opening to living on Y=5050; bulkhead drop 250. |
| `wiw-master` | Accessed from master bedroom via 1100 slider/fluted glass doors at east end of Y=3905; L racks north + west with warm LED; central ottoman; high north window assumed. |
| `master-bedroom` | Slider to balcony on west wall X=4600; entry door from stair landing on Y=3905 at X 6500..7400; king bed head to south wall, loose study table + 2 chairs at SE, dark wood TV partition on north wall (p11); cove at balcony wall and TV partition, track spotlights. |
| `master-bath` | Door on X=12280 near north end; high east window at Y 3650..4250; north-wall vanity + mirror cabinet, WC at east, shower SE corner; exhaust + mirror LED (assumed layout). |
| `ac-ledge-ne` | Exterior AC ledge L3 north-east; louvered screen, no ceiling. |
| `ac-ledge-se` | Exterior AC ledge L3 south-east; louvered screen, no ceiling. |
| `ac-ledge-east` | Exterior 905 mm east AC-ledge strip running full depth; slatted/louvered screen assumed; included in 14835 extents; no ceiling. |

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
| `open_<Floor>_<Room>_<Name>` | Doors, windows, sliders, vents, openings | `open_L1_Living_Entry_Door` |
| `furn_PLACEHOLDER_<Item>` | M2 replaceable furniture / appliance placeholders | `furn_PLACEHOLDER_Sofa_LShape` |
| `LIGHT_ANCHOR_<Room>_<Type>_<NN>` | Light anchor points | `LIGHT_ANCHOR_Kitchen_Pendant_01` |

Canonical object IDs extracted in M1.1:

| Floor | Rooms | Openings (`open_*`) | Millwork (`arch_*`) | Placeholders (`furn_*`) | Light anchors (`LIGHT_ANCHOR_*`) |
| --- | --- | --- | --- | --- | --- |
| L1 | 8 | 12 | 9 | 19 | 31 |
| L2 | 13 | 13 | 12 | 18 | 34 |
| L3 | 10 | 6 | 5 | 10 | 21 |

### L1 object IDs

- **Openings:** `open_L1_Entry_Door`, `open_L1_Living_Window_W`, `open_L1_Living_Kitchen_Opening`, `open_L1_Utility_Door`, `open_L1_Stair_Opening`, `open_L1_Kitchen_Window_E`, `open_L1_Bedroom1_Door`, `open_L1_Bedroom1_Window_E`, `open_L1_Bath1_Door`, `open_L1_Bath1_Window_E`, `open_L1_TNB_Door`, `open_L1_Refuse_Door`
- **Millwork:** `arch_L1_Shoe_Cabinet`, `arch_L1_TV_Cabinet`, `arch_L1_Entry_Partition`, `arch_L1_Kitchen_Counter_South`, `arch_L1_Kitchen_Counter_East`, `arch_L1_Kitchen_Island`, `arch_L1_Kitchen_TallUnit`, `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`
- **Placeholders:** `furn_PLACEHOLDER_Sofa_LShape`, `furn_PLACEHOLDER_TV`, `furn_PLACEHOLDER_CoffeeTable`, `furn_PLACEHOLDER_DiningTable`, `furn_PLACEHOLDER_DiningChair_01`, `furn_PLACEHOLDER_DiningChair_02`, `furn_PLACEHOLDER_DiningChair_03`, `furn_PLACEHOLDER_DiningChair_04`, `furn_PLACEHOLDER_DiningChair_05`, `furn_PLACEHOLDER_DiningChair_06`, `furn_PLACEHOLDER_BarStool_01`, `furn_PLACEHOLDER_BarStool_02`, `furn_PLACEHOLDER_Fridge`, `furn_PLACEHOLDER_SofaBed`, `furn_PLACEHOLDER_Armchair_01`, `furn_PLACEHOLDER_Armchair_02`, `furn_PLACEHOLDER_SideTable_Bedroom1`, `furn_PLACEHOLDER_WC_Bath1`, `furn_PLACEHOLDER_Shower_Bath1`
- **Light anchors:** `LIGHT_ANCHOR_Living_Downlight_01`, `LIGHT_ANCHOR_Living_Downlight_02`, `LIGHT_ANCHOR_Living_Downlight_03`, `LIGHT_ANCHOR_Living_Downlight_04`, `LIGHT_ANCHOR_Living_Downlight_05`, `LIGHT_ANCHOR_Living_Downlight_06`, `LIGHT_ANCHOR_Living_Cove_01`, `LIGHT_ANCHOR_Living_Track_01`, `LIGHT_ANCHOR_Dining_Downlight_01`, `LIGHT_ANCHOR_Dining_Downlight_02`, `LIGHT_ANCHOR_Entry_Downlight_01`, `LIGHT_ANCHOR_Utility_Downlight_01`, `LIGHT_ANCHOR_Stairs_Downlight_01`, `LIGHT_ANCHOR_Stairs_Downlight_02`, `LIGHT_ANCHOR_Kitchen_Downlight_01`, `LIGHT_ANCHOR_Kitchen_Downlight_02`, `LIGHT_ANCHOR_Kitchen_Downlight_03`, `LIGHT_ANCHOR_Kitchen_Downlight_04`, `LIGHT_ANCHOR_Kitchen_Pendant_01`, `LIGHT_ANCHOR_Kitchen_Pendant_02`, `LIGHT_ANCHOR_Kitchen_Pendant_03`, `LIGHT_ANCHOR_Kitchen_Strip_01`, `LIGHT_ANCHOR_Kitchen_Strip_02`, `LIGHT_ANCHOR_Bedroom1_Downlight_01`, `LIGHT_ANCHOR_Bedroom1_Downlight_02`, `LIGHT_ANCHOR_Bedroom1_Downlight_03`, `LIGHT_ANCHOR_Bedroom1_Downlight_04`, `LIGHT_ANCHOR_Bath1_Downlight_01`, `LIGHT_ANCHOR_Bath1_Downlight_02`, `LIGHT_ANCHOR_Bath1_Exhaust_01`, `LIGHT_ANCHOR_Bath1_MirrorLED_01`

### L2 object IDs

- **Openings:** `open_L2_JuniorBath_Door`, `open_L2_JuniorBath_Window_W`, `open_L2_WIWJunior_Opening`, `open_L2_JuniorBed_Slider_Balcony`, `open_L2_JuniorBed_Door`, `open_L2_FamilyHall_Stair_Opening`, `open_L2_Bedroom2_Door`, `open_L2_Bedroom2_Window_E`, `open_L2_Bedroom3_Door`, `open_L2_Bedroom3_Window_E`, `open_L2_Bath2_Door`, `open_L2_Bath2_Window_E`, `open_L2_Bath3_Door`, `open_L2_Bath3_Window_E`
- **Millwork:** `arch_L2_JuniorBath_Vanity`, `arch_L2_JuniorBath_MirrorCabinet`, `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E`, `arch_L2_Laundry_Counter`, `arch_L2_Laundry_TallCabinet`, `arch_L2_Bedroom2_Wardrobe_W`, `arch_L2_Bedroom3_Wardrobe_W`, `arch_L2_Bath2_Vanity`, `arch_L2_Bath2_MirrorCabinet`, `arch_L2_Bath3_Vanity`, `arch_L2_Bath3_MirrorCabinet`
- **Placeholders:** `furn_PLACEHOLDER_WC_JuniorBath`, `furn_PLACEHOLDER_Shower_JuniorBath`, `furn_PLACEHOLDER_Bed_JuniorMaster`, `furn_PLACEHOLDER_StudyTable_Junior`, `furn_PLACEHOLDER_StudyChair_Junior`, `furn_PLACEHOLDER_Fridge_Laundry`, `furn_PLACEHOLDER_Washer`, `furn_PLACEHOLDER_Dryer`, `furn_PLACEHOLDER_BunkBed`, `furn_PLACEHOLDER_StudyTable_02`, `furn_PLACEHOLDER_StudyChair_02`, `furn_PLACEHOLDER_Bed_Bedroom3`, `furn_PLACEHOLDER_StudyTable_03`, `furn_PLACEHOLDER_StudyChair_03`, `furn_PLACEHOLDER_WC_Bath2`, `furn_PLACEHOLDER_Shower_Bath2`, `furn_PLACEHOLDER_WC_Bath3`, `furn_PLACEHOLDER_Shower_Bath3`
- **Light anchors:** `LIGHT_ANCHOR_JuniorBath_Downlight_01`, `LIGHT_ANCHOR_JuniorBath_Downlight_02`, `LIGHT_ANCHOR_JuniorBath_Exhaust_01`, `LIGHT_ANCHOR_JuniorBath_MirrorLED_01`, `LIGHT_ANCHOR_WIWJunior_Downlight_01`, `LIGHT_ANCHOR_WIWJunior_Strip_01`, `LIGHT_ANCHOR_WIWJunior_Strip_02`, `LIGHT_ANCHOR_JuniorBed_Downlight_01`, `LIGHT_ANCHOR_JuniorBed_Downlight_02`, `LIGHT_ANCHOR_JuniorBed_Downlight_03`, `LIGHT_ANCHOR_JuniorBed_Downlight_04`, `LIGHT_ANCHOR_JuniorBed_Cove_01`, `LIGHT_ANCHOR_FamilyHall_Downlight_01`, `LIGHT_ANCHOR_FamilyHall_Downlight_02`, `LIGHT_ANCHOR_FamilyHall_Strip_01`, `LIGHT_ANCHOR_Stairwell_Downlight_01`, `LIGHT_ANCHOR_Stairwell_Downlight_02`, `LIGHT_ANCHOR_Bedroom2_Downlight_01`, `LIGHT_ANCHOR_Bedroom2_Downlight_02`, `LIGHT_ANCHOR_Bedroom2_Downlight_03`, `LIGHT_ANCHOR_Bedroom2_Downlight_04`, `LIGHT_ANCHOR_Bedroom2_Cove_01`, `LIGHT_ANCHOR_Bath2_Downlight_01`, `LIGHT_ANCHOR_Bath2_Downlight_02`, `LIGHT_ANCHOR_Bath2_Exhaust_01`, `LIGHT_ANCHOR_Bath2_MirrorLED_01`, `LIGHT_ANCHOR_Bedroom3_Downlight_01`, `LIGHT_ANCHOR_Bedroom3_Downlight_02`, `LIGHT_ANCHOR_Bedroom3_Downlight_03`, `LIGHT_ANCHOR_Bedroom3_Cove_01`, `LIGHT_ANCHOR_Bath3_Downlight_01`, `LIGHT_ANCHOR_Bath3_Downlight_02`, `LIGHT_ANCHOR_Bath3_Exhaust_01`, `LIGHT_ANCHOR_Bath3_MirrorLED_01`

### L3 object IDs

- **Openings:** `open_L3_MasterBed_Slider_Balcony`, `open_L3_MasterBed_Door`, `open_L3_WIWMaster_Slider`, `open_L3_WIWMaster_Window_N`, `open_L3_MasterBath_Door`, `open_L3_MasterBath_Window_E`
- **Millwork:** `arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W`, `arch_L3_Master_TV_Partition`, `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet`
- **Placeholders:** `furn_PLACEHOLDER_Ottoman`, `furn_PLACEHOLDER_Bed_King`, `furn_PLACEHOLDER_BedsideTable_01`, `furn_PLACEHOLDER_BedsideTable_02`, `furn_PLACEHOLDER_StudyTable_Master`, `furn_PLACEHOLDER_StudyChair_Master_01`, `furn_PLACEHOLDER_StudyChair_Master_02`, `furn_PLACEHOLDER_TV_Master`, `furn_PLACEHOLDER_WC_MasterBath`, `furn_PLACEHOLDER_Shower_MasterBath`
- **Light anchors:** `LIGHT_ANCHOR_Stairs_Downlight_01`, `LIGHT_ANCHOR_Stairs_Downlight_02`, `LIGHT_ANCHOR_WIWMaster_Downlight_01`, `LIGHT_ANCHOR_WIWMaster_Downlight_02`, `LIGHT_ANCHOR_WIWMaster_Downlight_03`, `LIGHT_ANCHOR_WIWMaster_Downlight_04`, `LIGHT_ANCHOR_WIWMaster_Strip_01`, `LIGHT_ANCHOR_WIWMaster_Strip_02`, `LIGHT_ANCHOR_MasterBed_Downlight_01`, `LIGHT_ANCHOR_MasterBed_Downlight_02`, `LIGHT_ANCHOR_MasterBed_Downlight_03`, `LIGHT_ANCHOR_MasterBed_Downlight_04`, `LIGHT_ANCHOR_MasterBed_Downlight_05`, `LIGHT_ANCHOR_MasterBed_Downlight_06`, `LIGHT_ANCHOR_MasterBed_Cove_01`, `LIGHT_ANCHOR_MasterBed_Cove_02`, `LIGHT_ANCHOR_MasterBed_Track_01`, `LIGHT_ANCHOR_MasterBath_Downlight_01`, `LIGHT_ANCHOR_MasterBath_Downlight_02`, `LIGHT_ANCHOR_MasterBath_Exhaust_01`, `LIGHT_ANCHOR_MasterBath_MirrorLED_01`

## Verification checklist for M1.2 modellers

- [ ] Room rectangles, L-shape extra rects, and FCH values match `specs/l*.json` exactly.
- [ ] Extents and closure checks match the JSON entries; unresolved deviations are left Open and not silently shifted.
- [ ] Every opening, millwork item, placeholder, and light anchor in the JSON exists in the floor scene or is explicitly logged as deferred.
- [ ] Strict `sculta eval --strict --critique` passes per room/floor with `WT=ok`, `NM=0`, `B=0`.
- [ ] Scene GLB exported with `--scene` to `exports/blender/` and checked with `sculta inspect`; previews written to `exports/previews/`.
- [ ] Any deviation from `specs/l*.json` is added to `docs/ASSUMPTIONS.md` with an evidence reference.

