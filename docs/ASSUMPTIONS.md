# Assumptions & Open Questions

Working register for every dimension, level, and design decision that is not explicitly stated in the source material. Machine-readable values live in `specs/l1-ground-floor.json`, `specs/l2-first-floor.json`, `specs/l3-second-floor.json`; room summaries live in `docs/ROOM_SPECS.md`.

## Conventions

- **Units:** millimetres (mm).
- **Coordinates:** right-handed Z-up; X = east, Y = north, Z = up. Floor scene local origin `(0,0,0)` at the plan SW outer corner on finished floor level (FFL). World Z per floor is recorded in `specs/l*.json`.
- **Source hierarchy (highest confidence first):** elevation references / dimensioned plan chains > designer moodboard photos > scaled plan geometry inference.
- **Status legend:**

| Status | Meaning |
| --- | --- |
| `Open` | Not yet resolved; needs a source or a designer answer. |
| `Assumed` | Working value chosen from best available evidence; default allowed for blockout. |
| `Confirmed` | Verified against a source or signed off by the designer. |
| `Blocked` | Cannot proceed on the affected model until answered. |

## Source inputs

| File | Pages / use | SHA256 | Status |
| --- | --- | --- | --- |
| `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` | 15 pages. pp.3–5 furniture layout plans (ground, first, second); pp.6–14 design intent photos (p6 shoe cabinet, p7 TV cabinet, p8 kitchen, p9 bathroom 1, p10 family area, p11 partition, p12 walk-in wardrobe, p13 bedroom wardrobe, p14 plaster ceiling) | `0f4060d48699d99a59618b226a1f6e38d852d9c53650e01ab979c8bd74672e97` | Confirmed |
| `inputs/ceiling-height-reference-front.png` | Elevation level bands: Ground → Level 1 = 3400; Level 1 → Level 2 = 3150; FFL L2 = +3400 | `d3c2e8bf12b3a6fa6b4f2443d9dac2c80499162efc023536e3afce44bbcf3a69` | Confirmed |
| `inputs/ceiling-height-reference-rear.png` | Elevation level bands: Level 1 → Level 2 = 3150; Level 2 → Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700 | `3de61a9fc45739548074753e9a03f9a5bcc72aea2f1a9746ef6b620018c00559` | Confirmed |

## Global assumptions

| ID | Floor / room | Item | Value | Unit | Basis / source | Confidence | Impact if wrong | Status / owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GA-001 | All | Units, axes, local origin | mm; Z-up; X east, Y north; origin at plan SW outer corner on FFL; world Z = 0 / +3400 / +6550 | mm | Frozen conventions in M1.1 task brief; plan dimension chains in mm | High | Whole-floor placement / coordinate mismatch | Confirmed / Main |
| GA-002 | All | Assumed RC slab / roof thickness 150 mm → structural clear height | L1 3250; L2 3000; L3 3000 (F2F 3400 / 3150 / 3150 minus 150) | mm | Frozen ceiling rule; no structural section provided | Medium | All soffit/ceiling heights shift together | Assumed / Main (designer to confirm) |
| GA-003 | All interior | Plaster drop — typical flat ceiling with recessed downlights/drivers | 150 mm → FCH L1 3100; L2 2850; L3 2850 | mm | Frozen ceiling rule; p14 plaster ceiling photo shows flat plaster with downlights | Medium | Clear height of non-cove rooms | Assumed / Main (designer to confirm) |
| GA-004 | All interior | Plaster drop — cove / bulkhead / concealed AC zones | 250 mm → FCH L1 3000; L2 2750; L3 2750 | mm | Frozen ceiling rule; pp.11, 14 cove / pelmet intent | Medium | Clear height and soffit geometry in feature rooms | Assumed / Main (designer to confirm) |
| GA-005 | All | Wall thickness assumptions | Exterior wall 200; interior partition 150 | mm | No wall-type dimensions legible on plans; standard residential masonry/partition assumption | Medium | Wall faces inset from frozen room rects; object overlap/clearances | Assumed / Main (designer to confirm) |
| GA-006 | All | Elevation level bands | Ground → L1 = 3400; L1 → L2 = 3150; L2 → Ceiling Height = 3150; FFL L1 = 0, L2 = +3400, L3 = +6550, Ceiling Height = +9700 | mm | `inputs/ceiling-height-reference-front.png` and `-rear.png` | High | Vertical stacking of floors and stair risers | Confirmed / Main |
| GA-007 | Exterior / open zones | Ceiling treatment for car porch, service block, balconies, AC ledges, RC flat roof, void | Plaster drop 0; fch null; roofed car porch and service-block soffit reported as structural 3250; no plaster ceiling | mm | Frozen plan data; no ceiling finish on open / exterior zones | High | Exterior massing and roof height | Assumed / Main |
| GA-008 | L1 living-dining-entry | Shoe cabinet placement | Against inside face of west wall X=6140, Y 2950..4180, depth 450, H 2400; center [6365, 3565, 1200] | mm | Frozen plan data states "against west wall inside"; scaled plan drawing appears to show the box recessed within the 575 mm bay X 5565..6140 | Medium | Shoe cabinet position / entry foyer modelling | Assumed / Main (see OQ-005) |
| GA-009 | All | Room rectangle conventions | L-shaped rooms use `rect_mm` + `extra_rects_mm`; L1 living-dining-entry rect kept as frozen 6140..11040 × 0..5505 while stairs occupy X 8000..11040, Y 5050..6705; stair footprint overlap treated as boundary at Y=5050 east of X=8000 | — | Frozen room list gives overlapping living and stairs rectangles; plan shows stair flight descending into living zone | Medium | Living floor area and stair opening cut-out | Assumed / Main (see ID-013, OQ-001) |
| GA-010 | All | Millwork dimensions, centers, furniture placeholder dimensions | Realistic assumed dimensions in 50 mm increments, placed from scaled plans / moodboard photos; tolerance ±150 mm for blockout | mm | pp.6–14 design photos and pp.3–5 plans; no dimensioned millwork schedules | Medium | Millwork / furniture footprint and circulation clearances | Assumed / Main |
| GA-011 | All | Light anchor positions and counts | Grid-based assumed positions at room FCH (or noted z_ref: wall / counter / millwork); counts and types derived from moodboard pp.8, 9, 12, 14 | mm | pp.8, 9, 12, 14 lighting intent; no reflected ceiling plan or lighting layout drawing | Medium | M2 lighting placement and conduit/pendant drops | Assumed / Main (see OQ-015) |
| GA-012 | All | Door / window / slider sizes and sill-head heights | Interior doors 700–900 × 2100; entry door 900 × 2200; windows 600–1200 wide × 1200–1500 high, sill 900 (living/bedroom) or 1500 (bath high-level / WIW); sliders 1800–2200 × 2400 | mm | Scaled plan openings; standard residential sizes | Medium | Envelope openings and room daylighting | Assumed / Main (see OQ-014) |
| GA-013 | Exterior | Balcony / AC ledge / roof edge treatment | Balcony has glass/metal balustrade with timber top rail; AC ledges have louvered / slatted screens; flat roof has RC parapet with metal coping | — | Plans pp.3–5 show rail/louver/parapet lines; no elevations/sections for these elements | Medium | Exterior facade details | Assumed / Main (see OQ-011, OQ-017) |
| GA-014 | All | Materials and palette | Warm off-white skim coat walls; large-format porcelain/greige tile wet & common areas; warm oak plank bedrooms/WIW; dark walnut partitions + reeded/fluted glass; black frames; warm LED 2700–3000 K | — | Japandi modern moodboard pp.6–14 | Medium | Render material assignment only (geometry unaffected) | Assumed / Main (designer to specify brands) |
| GA-015 | L2 / L3 | Additional room splits from frozen notes | L2 `stairwell` (5730..8630, 4182..6705) added as separate room; L3 `void` (1630..4600, 2705..3905) added; L3 unassigned strip X 0..1630, Y 2705..3905 attached to `rc-flat-roof` as extra rect | mm | Frozen L2/L3 notes name stairwell and void but do not list them as rooms; coverage gap at L3 west of void | Medium | Floor area coverage and stair/void openings | Assumed / Main (see OQ-007, OQ-016) |
| GA-016 | L3 | Overall X extent | 14835 adopted (includes 905 mm east AC-ledge strip X 13930..14835); printed top overall 13930 ignored | mm | Frozen convention says use 14835; bottom chain 1630+2970+7680+2555 = 14835 | Medium | L3 east facade and AC strip | Assumed / Main (see OQ-006) |

## Inferred dimensions

| ID | Floor / room | Dimension / item | Stated value | Derived value | Unit | Derivation / scaling | Tolerance | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ID-001 | L1 | X top chain closure | 5565 + 575 + 4900 + 3170 + 2480 | 16690 = extents X 16690 | mm | Sum of frozen top chain | ±0 | Confirmed |
| ID-002 | L1 | X bottom chain closure | 5565 + 575 + 4900 + 3850 + 1800 | 16690 = extents X 16690 | mm | Sum of frozen bottom chain; 4900+3850+1800 = 4900+3170+2480 = 10550 | ±0 | Confirmed |
| ID-003 | L1 | Y left chain closure | 1200 + 1460 + 4045 | 6705 = extents Y 6705 | mm | Sum of frozen left chain | ±0 | Confirmed |
| ID-004 | L1 | Y right chain closure | 1600 + 1050 + 590 + 3455 | 6695 vs 6705 → −10 discrepancy | mm | Right chain sums 10 mm short of left chain/extents; absorbed at kitchen / bedroom-1 Y boundary; extents kept at 6705 | ±10 | Open |
| ID-005 | L2 | X / Y chain closures | X top 1630+1920+5080+3650+2480; X bottom 1630+4100+2900+3650+2480; Y left 2800+3905; Y right 1600+1650+1650+1805 | X = 14760; Y = 6705 (all exact) | mm | Sums of frozen chains | ±0 | Confirmed |
| ID-006 | L3 | X chain closure and printed overall conflict | Top 3550+3880+4850+1650+905; bottom 1630+2970+7680+2555; printed top overall 13930 | Top = bottom = 14835; printed 13930 differs by 905 (east AC strip) | mm | Sum of frozen chains; adopted 14835 per frozen convention and bottom chain | ±0 vs chain; ±905 vs printed overall | Assumed (OQ-006) |
| ID-007 | L3 | Y chain closures | Y left 2800+1200+2705; Y right 1600+2850+2255 | 6705 = extents Y 6705 (both exact) | mm | Sums of frozen chains | ±0 | Confirmed |
| ID-008 | L2 | Bath south wall vs WIW/bedroom north boundary | Bath/junior-bedroom boundary at Y=3905; WIW/bedroom boundary at Y=4182 | 277 mm band X 3550..5730 treated as wall / structural zone | mm | 4182 − 3905 = 277 | ±20 | Assumed |
| ID-009 | L2 | Bedroom-2 main strip Y0 vs bedroom-3/bath-3 Y1 | 3461 vs 3455 | 6 mm rounding gap treated as wall zone | mm | 3461 − 3455 = 6 | ±10 | Assumed |
| ID-010 | All | Room areas derived from frozen rects | Room rectangles in `specs/l*.json` | L1: car porch 30.64 m², service 3.12, living-dining-entry 26.97 (gross; less ~1.51 stair overlap), utility 2.23, stairs 5.03, kitchen 22.85, bedroom-1 12.40 (L), bath-1 2.63. L2: balcony 6.37, ac-west 4.56, junior bath 5.38, wiw-junior 5.50, junior bedroom 17.15, family hall 12.13, stairwell 7.32, bedroom-2 14.48 (L), bath-2 4.09, bedroom-3 15.59 (L), bath-3 4.09, ac-ne 1.33, ac-se 1.50. L3: rc-flat-roof 11.90 (L), balcony 12.44, void 3.56, stairs 10.86, wiw-master 13.58, master bedroom 29.99, master bath 4.70, ac-ne 2.64, ac-se 3.72, ac-east 6.07 | m² | W × D from frozen rects; L-shapes sum main + extra rects; no deductions for walls/columns | ±0.05 m² | Assumed |
| ID-011 | All | Opening positions along walls (door/window span) | Scaled from plan arcs/openings | Positions rounded to nearest 50 mm, listed in `openings[].span_mm` of `specs/l*.json` | mm | Plan scan pixel scaling against frozen grid chains; arcs read visually | ±100 mm | Assumed |
| ID-012 | All | Millwork, furniture placeholder and light anchor coordinates | Scaled / estimated from plans and moodboard photos | Rounded to nearest 50 mm; listed as `center_mm` / `position_mm` in `specs/l*.json` | mm | Plan scan pixel scaling and photo-based dimension estimates | ±150 mm | Assumed |
| ID-013 | L1 living-dining-entry / stairs | Overlap of living rectangle and stair footprint | Living rect 6140..11040 × 0..5505; stairs 8000..11040 × 5050..6705 | Overlap X 8000..11040, Y 5050..5505 (3040 × 455 mm ≈ 1.38 m²); default living/stair boundary at Y=5050 east of X=8000 | mm | Rectangle intersection of frozen room rects | ±100 mm | Assumed (OQ-001) |
| ID-014 | L1 living-dining-entry | Shoe cabinet plan vs frozen description | Frozen: inside west wall, Y 2950..4180, depth ~350–450; plan: box appears in 575 bay X 5565..6140 | Model center [6365, 3565, 1200], 450 deep × 1230 wide × 2400 high inside X=6140 | mm | Frozen convention prioritised; plan crop shows cabinet box immediately west of X=6140 line | ±100 mm | Assumed (OQ-005) |
| ID-015 | L3 rc-flat-roof / void | Unassigned strip west of void | Frozen void left edge assumed X=1630; no room covers X 0..1630, Y 2705..3905 | Added as `extra_rects_mm` of `rc-flat-roof`: 1630 × 1200 mm = 1.96 m² | mm | Coverage subtraction of frozen rects from L3 extents | ±100 mm | Assumed (OQ-007) |

**Closure checks run:** all X/Y chain closures and room coverage checks are recorded in each `specs/l*.json` `closure_checks[]` and summarised in `docs/ROOM_SPECS.md`. Open deviations: L1 Y right chain −10 mm (ID-004); L2 6 mm rounding gap (ID-009); L3 printed overall vs bottom chain 905 mm (ID-006, adopted 14835).

## Ceiling drops & soffits

| ID | Floor / room | Zone / area | Drop depth | Unit | Reason (HVAC / lighting / structure / bulkhead) | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CD-001 | L1 living-dining-entry | Whole room ceiling; cove / curtain pelmet along TV wall (south) and entry side | 250 | mm | Perimeter cove / pelmet with concealed LED; flat plaster elsewhere within same 250 drop | p14 plaster ceiling, p11 partition; GA-004 | Assumed |
| CD-002 | L1 stairs | Over stair flight | 250 | mm | Bulkhead / floor structure over flight | Plan p.3; GA-004 | Assumed |
| CD-003 | L1 kitchen | Main flat ceiling; 150 mm drop; under-cabinet LED strip at z≈900 | 150 | mm | Recessed downlights / drivers; 3 dome pendants over island | p8 kitchen, p14; GA-003 | Assumed |
| CD-004 | L1 utility / bedroom-1 / bath-1 | Flat ceiling in each room | 150 | mm | Recessed downlights; bath linear exhaust recessed in flat ceiling | pp.9, 14; GA-003 | Assumed |
| CD-005 | L2 junior-master-bedroom | Perimeter cove / curtain pelmet at balcony (west) wall | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-006 | L2 stairwell | Over stair flight | 250 | mm | Bulkhead over flight | Plan p.4; GA-004 | Assumed |
| CD-007 | L2 bedroom-2 | Cove / curtain pelmet at bed alcove north wall | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-008 | L2 bedroom-3 | Cove / curtain pelmet at north wall and alcove | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-009 | L2 family-hall / junior-master-bath / wiw-junior / bath-2 / bath-3 | Flat ceiling in each room | 150 | mm | Recessed downlights; exhaust in baths; LED strips at millwork | pp.9, 10, 12; GA-003 | Assumed |
| CD-010 | L3 master-bedroom | Perimeter cove / pelmet at balcony wall + cove at TV partition | 250 | mm | Cove lighting at feature partition (p11) and pelmet | pp.11, 14; GA-004 | Assumed |
| CD-011 | L3 stairs | Over stair flight | 250 | mm | Bulkhead over flight | Plan p.5; GA-004 | Assumed |
| CD-012 | L3 wiw-master / master-bath | Flat ceiling in each room; LED strips at rack height z≈2300 | 150 | mm | Recessed downlights; warm LED strips in millwork; bath exhaust | pp.9, 12; GA-003 | Assumed |
| CD-013 | L3 void / balcony / rc-flat-roof / AC ledges | Open zones | 0 | mm | No ceiling / no plaster | Frozen plan data; GA-007 | Confirmed |
| CD-014 | L2 balcony / AC ledges (west, NE, SE) | Open zones | 0 | mm | No ceiling / no plaster | Frozen plan data; GA-007 | Confirmed |
| CD-015 | L1 car-porch / service-block | Exterior covered zones | 0 plaster; structural roof soffit 3250 | mm | No plaster ceiling under roof; 3250 = structural clear height | Frozen plan data; GA-002, GA-007 | Assumed |

Notes: for model clear-height calculations use the room's `fch_mm` from `specs/l*.json`; soffits are `arch_*` geometry and must be included in each room's lowest-soffit check. Actual cove / pelmet / bulkhead footprint dimensions are not dimensioned on the supplied plans (see OQ-015).

## Open questions register

| ID | Question | Why it matters / blocks which room or model | Default used meanwhile | Owner | Due / status |
| --- | --- | --- | --- | --- | --- |
| OQ-001 | L1: confirm exact positions/door swing of utility and stair partitions and how the stair flight cuts the living hall rectangle at X 8000..11040, Y 5050..5505. | L1 living-dining-entry, utility, stairs wall layout and floor cut-out | Frozen rects: living Y1=5505, stairs Y0=5050; boundary Y=5050 east of X=8000; utility door at X 6950..7650 on Y=5505 | Designer via Main | Open |
| OQ-002 | L1: confirm Bedroom 1 door location — south wall Y=4045 near X 11250..12150 (modeled, plan arc) vs west wall X=11040 near Y 4700..5600. | L1 bedroom-1 / living-dining-entry wall opening | Door on S wall Y=4045, X 11250..12150, 900 × 2100 | Designer via Main | Open |
| OQ-003 | L1: confirm Bath-1 access — door assumed on south wall Y=4045 at X 15300..16050 from kitchen/dining zone; could access be from bedroom alcove (north wall Y=5105)? | L1 bath-1, kitchen, bedroom-1 wall openings and fixture layout | Door on S wall Y=4045, X 15300..16050, 750 × 2100 | Designer via Main | Open |
| OQ-004 | L1: resolve 10 mm closure discrepancy (right Y chain 6695 vs 6705) and exact Y boundary between kitchen and bedroom-1 (4045 assumed). | L1 kitchen / bedroom-1 / bath-1 | Extents 6705 kept; kitchen/bedroom-1 boundary Y=4045; discrepancy absorbed in bedroom east zone | Main / designer | Open |
| OQ-005 | L1: confirm shoe cabinet is inside the living west wall X=6140 (frozen) or recessed in the 575 mm bay X 5565..6140 as drawn on plan. | L1 living-dining-entry entry millwork / wall niche | Inside west wall: X 6140..6590, Y 2950..4180 | Designer via Main | Open |
| OQ-006 | L3: confirm overall X extent 14835 (including 905 mm east AC-ledge strip) vs printed top overall 13930. | L3 all rooms / east facade / AC ledge strip | 14835 adopted per frozen convention and bottom chain | Main / designer | Open |
| OQ-007 | L3: confirm void extent (left edge assumed X=1630; 1630..4600 × 2705..3905) and what occupies X 0..1630, Y 2705..3905; confirm guard/balustrade along void. | L3 void, rc-flat-roof, balcony, master-bedroom | Void 1630..4600 × 2705..3905; strip X 0..1630 × Y 2705..3905 treated as rc-flat-roof extra rect | Designer via Main | Open |
| OQ-008 | L2: confirm family hall → stairwell relationship — open landing (modeled 1900 mm opening at X 6530..8430 on Y=4182) vs wall/guard; confirm stair landing geometry. | L2 family-hall, stairwell guard/wall | 1900 opening, no door, header at 2750 | Designer via Main | Open |
| OQ-009 | L2: confirm bath-2 and bath-3 door positions/swings (assumed on X=12280 wall: bath-2 at Y 4300..5100, bath-3 at Y 1850..2600) and widths. | L2 bath-2 / bath-3 / bedrooms 2 & 3 walls and fixture layouts | As stated, widths 800 (bath-2) and 750 (bath-3), H 2100 | Designer via Main | Open |
| OQ-010 | L2: confirm WIW junior entry — modeled as 950 mm open doorway on Y=4182 at X 3650..4600, no door; confirm whether fluted glass sliding doors are intended. | L2 wiw-junior / junior-master-bedroom | Open doorway, no leaf | Designer via Main | Open |
| OQ-011 | L2/L3: confirm AC ledge access/louver details (louvered panels, maintenance doors, screen material and extent). | Exterior facility screens and facade openings on L1/L2/L3 | Louver screens described only; no access doors modeled | Designer via Main | Open |
| OQ-012 | L3: confirm master-bath entry (modeled door on X=12280 at Y 4300..5050) and WIW-master entry (modeled 1100 slider with fluted glass at Y=3905, X 11150..12250). | L3 master-bedroom, master-bath, wiw-master partitions | As stated; bath door 750 × 2100, WIW slider 1100 × 2400 | Designer via Main | Open |
| OQ-013 | L3: confirm master bedroom south wall Y=0 has no window (only balcony slider); if a window is required, provide span/sill. | L3 master-bedroom south facade | No window modeled on Y=0 | Designer via Main | Open |
| OQ-014 | All: confirm measured positions/sizes of every door, window and slider (currently scaled approximations ±100 mm). | All floor envelope openings | Assumed values in `specs/l*.json` | Designer / survey | Open |
| OQ-015 | All: provide reflected ceiling plan for cove/pelmet/bulkhead footprints, concealed AC zones, downlight and track layouts. | All interior ceilings and light anchors | Room-level drops (150/250) and grid-based anchors in `specs/l*.json` | Designer via Main | Open |
| OQ-016 | L2: confirm whether the stairwell (5730..8630, 4182..6705) is open to family hall or separated by a wall, and whether its ceiling/drop zones differ. | L2 family-hall / stairwell room split | Separate `stairwell` room with 250 drop; 1900 mm opening from family hall | Designer via Main | Open |
| OQ-017 | L3: confirm extent/level/parapet of L3 AC-ledges (NE 12280..13930 × 5105..6705; SE 12280..13930 × 0..2255; east strip 13930..14835 × 0..6705). | L3 exterior edges and slatted screen | As frozen rects, open zones, louvered screens | Designer via Main | Open |
| OQ-018 | L1: confirm service block (TNB/Refuse) roof enclosure and door locations (modeled two 800 × 2100 metal doors on Y=5505 at X 300..1100 and 1700..2500). | L1 service-block, car-porch | Roofed masonry enclosure with two service doors | Designer via Main | Open |
| OQ-020 | L2: confirm junior-master-bedroom access door — assumed on X=5730 wall at Y 3100..4000 (900 × 2100) from family hall; not shown as opening in M1.1 extraction. | L2 junior-master-bedroom / family-hall wall | Door on E wall X=5730, Y 3100..4000 | Designer via Main | Open |
| OQ-021 | L1 bath-1: clear interior 2205 × 910 mm cannot fit a 900 × 1000 shower plus 900 vanity + 380 WC at spec positions; shower trimmed to 880 × 850 and vanity/mirror moved east (405 mm clear depth in front of door). Confirm sanitary layout. | L1 bath-1 shower/WC/vanity and door clearance | Shower 880 × 850 west, vanity east, WC NE corner | Designer via Main | Open |
| OQ-022 | L3 master WIW: full 3650 rack on north wall cannot clear Rack_W in 2248 mm interior without sitting in front of north window X 11300..11700; confirm rack layout/window conflict. | L3 wiw-master north wall and window | Rack_N shifted east to `[9890, 6225]`, full spec dims, window partly behind rack | Designer via Main | Open |
| OQ-019 | All: confirm wall thicknesses (exterior 200 / interior 150 assumed) and structural column/beam locations not shown on furniture plans. | All room clear dimensions and wall geometry | GA-005 values | Designer / structural | Open |

Rules: one question per row; name the affected room/model in the "why" column; never silently guess — add an `Assumed` row above and link the default here.

## Resolution & sign-off log

| Date | ID(s) | Resolution / decision | Decided by | Evidence / source | Models affected |
| --- | --- | --- | --- | --- | --- |
| 2026-12-25 | GA-001, GA-006 | Frozen M1.1 conventions adopted: mm, Z-up, SW outer corner origin on FFL; level bands 3400 / 3150 / 3150 → FFL L2 +3400, L3 +6550, Ceiling Height +9700 | Main (task lead) | `inputs/ceiling-height-reference-front.png`, `-rear.png`; M1.1 brief | All |
| 2026-12-25 | ID-001–ID-003, ID-005, ID-007 | Plan dimension chains verified to close on X 16690 / 14760 / 14835 and Y 6705; remaining discrepancies logged as ID-004 (L1 −10 mm) and ID-006 (L3 printed 13930 vs 14835) | Main (task lead) | Frozen plan data extracted from `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.3–5 | L1, L2, L3 |
| 2026-12-25 | GA-002–GA-005, GA-008–GA-016, ID-008–ID-015, CD-001–CD-015 | Working blockout values established for ceiling drops, wall thicknesses, unassigned coverage strips, opening/millwork/placeholder/light positions; designer review requested via OQ-001–OQ-019 | SpecsAnalyst (M1.1) | pp.3–14 moodboard plans/photos; frozen task conventions | L1, L2, L3 |

When a question is resolved: update its status, move the confirmed value into `docs/ROOM_SPECS.md` and the relevant `specs/l*.json`, and record the decision here. Do not delete resolved rows.

## M1.3 blockout placement adjustments (post-spec)

Specs placed millwork/furniture against zone lines; shell walls sit 200 mm inward for exterior walls and 150 mm centred on interior boundaries. Blockout parts were shifted minimally to clear walls, door/opening thresholds, ceilings/bulkheads and each other. All strict checks pass with **0 `PART_INTERSECTION`**; every millwork, placeholder and light-anchor ID from `specs/l*.json` exists in the models. Dimensions/orientations are unchanged except the trimmed items below. Representative deviations (per-item shift values were reported by the blockout pass):

| ID | Spec value | As-built | Reason / status |
| --- | --- | --- | --- |
| `furn_PLACEHOLDER_Shower_Bath1` | 900 × 1000 × 2000 | 880 × 850 × 2000 at `[14730, 4550, 1000]` | Bath-1 clear interior is 2205 × 910 mm; fits west end clear of door opening X 15300..16050 |
| `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`, `LIGHT_ANCHOR_Bath1_MirrorLED_01` | centre X 14800 | centre X 15645 | Frees west end for shower; 25 mm to shower, 5 mm to WC; vanity spans door opening in plan with 405 mm clear depth (cramped, see OQ-021) |
| `arch_L2_WIWJunior_Rack_E` | 550 × 1850 × 2400 | 550 × **1698** × 2400 at `[5380, 5106, 1200]` | 2248 mm WIW clear depth minus Rack_N 550 leaves 1698 for east run; butts Rack_N, leaves 950 opening clear |
| `arch_L2_Laundry_TallCabinet`, `furn_PLACEHOLDER_Washer`, `furn_PLACEHOLDER_Dryer` | cabinet `[8215, 350]`; washer/dryer `[8215, 350]` | cabinet `[8130, 1160]`; washer/dryer stacked `[8130, 1840]` (z 0..850, 850..1700) | Counter (1950) + cabinet (830) exceeds 2750 interior width; cabinet pulled 810 mm north and appliances stand in front of it, no overlap |
| `arch_L3_WIW_Master_Rack_N` | `[9375, 6430, 1200]` | `[9890, 6225, 1200]` | Clears north wall face and butts Rack_W; rack now stands in front of WIW north window X 11300..11700 (see OQ-022) |
| `arch_L3_Master_TV_Partition`, `furn_PLACEHOLDER_Bed_King`, master study set | spec centres | shifted 80–235 mm off walls/partition; chairs clear of table | Shell wall faces and door/aisle clearance |
| Other millwork / placeholders | spec centres | shifted 5–845 mm into rooms, 5–50 mm gaps | Wall/threshold/other-object clearance; all dimensions kept |

Advisory lint warnings only (`EXTREME_ASPECT`/`THIN_WALL` on 12–40 mm glass railings, bulkhead bands, floor/ceiling panels and thin LED/cove markers); no blocking warnings and no non-watertight/manifold defects.
