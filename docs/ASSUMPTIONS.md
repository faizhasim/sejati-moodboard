# Assumptions & Open Questions

Working register for every dimension, level, and design decision that is not explicitly stated in the source material. Machine-readable values live in `specs/l1-ground-floor.json`, `specs/l2-first-floor.json`, `specs/l3-second-floor.json`; room summaries live in `docs/ROOM_SPECS.md`.

## R2 revision & decision log — 2026-12-26

The prior M1.1/M1.3 plans were **rejected** because the room allocation and wall layout did not match the designer drawings (`inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` pp.3–5: L1 ground, L2 first, L3 second floor layouts, re-inspected at high resolution). The three specs, models, GLBs and previews were rebuilt from the drawings as revision **`R2 corrected against designer drawings 2026-12-26`**. Confirmed R2 decisions:

| Ref | Decision | Affected floors / rooms | Evidence |
| --- | --- | --- | --- |
| R2-a | Old plan layout rejected; corrected allocations rebuilt from the designer drawings and dimension chains | L1, L2, L3 (all rooms) | Designer drawings pp.3–5; review plan crops |
| R2-b | **Stairs skipped by user**; all stair flights, treads, landings, handrails and stair bulkheads deleted. Stair rooms remain floor/ceiling/slab zones only (`stairs` L1 8000..11040 × 5505..6705; `stairwell` L2 3550..8630 × 4182..6705; `stairs` L3 3550..7430 × 4182..6705) | L1, L2, L3 | User instruction 2026-12-26 |
| R2-c | L3 `rc-flat-roof` is an **open RC deck at FFL z=0** (slab -150..0, parapet 200×500 z 0..500), **not** a roof slab at z=3000 | L3 `rc-flat-roof` | Designer drawing p.5 |
| R2-d | L3 `wiw-master` includes the east wing X12280..13930, Y5105..6705 (former NE AC ledge); `ac-ledge-ne` removed; `void` width 1920; `ac-ledge-west` and `ac-ledge-central` added | L3 | Designer drawing p.5 |
| R2-e | L2 west column corrected: `balcony` 0..1630 × 0..3905 and `junior-master-bath` 0..1630 × 3905..6705 (west-side inversion); WIW junior X1630..3550 open to bedroom; `ac-ledge-west` removed; baths 2/3 are 1650 wide (X12280..13930) with AC ledges NE/SE east of X13930 | L2 | Designer drawing p.4 |
| R2-f | L1 `service-block` 0..1615 × 5505..6705; `bath-1` L-shape wet room + 590-deep south vanity vestibule with south door from kitchen and north door from bedroom alcove; kitchen L-shape east arm 15300..16690 × 0..3455; no wall/threshold at X=11040 below Y=4045 | L1 | Designer drawing p.3 |
| R2-g | Shoe cabinet moved into the 575 entry bay outside living west wall [5900, 3565]; island at [13400, 1480]; WC/vanity/mirror in bath-1 vestibule; openings and removed IDs per spec (`open_L1_Living_Kitchen_Opening`, `open_L1_Stair_Opening`, `ac-ledge-west`, `open_L2_WIWJunior_Opening`, `open_L2_FamilyHall_Stair_Opening`, `ac-ledge-ne`, `open_L3_WIWMaster_Slider`, `open_L3_WIWMaster_Window_N`) | L1, L2, L3 | Specs `revision`/`removed_ids`, closure checks |
| R2-h | Wall thickness (exterior 200 / interior 150), cove/bulkhead footprints, opening measured positions and stair/guard details remain assumed/open where drawings do not dimension them | All | `GA-005`, `OQ-014`, `OQ-015`, `OQ-019`, `OQ-024` |
| R2-i | **R2.1 (2026-12-26): L3 master bedroom has no TV.** Removed `furn_PLACEHOLDER_TV_Master`; renamed/repositioned `arch_L3_Master_TV_Partition` → `arch_L3_Master_Partition` as the drawing's N-S divider at X8850, Y200..2600, rendered transparent glass (alpha 0.12) so it does not obstruct views (no TV); moved king bed to west zone [6750,1205], bedside tables [5550,430]/[7900,430], long study table 3200×600 at [10600,505] and chairs [9800,1035]/[11450,1035]; partition-top LED marker at [8850,1400,2412] | L3 `master-bedroom` | User note 2026-12-26 + designer drawing p.5 / moodboard p.11 |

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
| `Corrected` | R2 value rebuilt from the designer drawings. |
| `Deviated` | As-built model value adjusted from a reference or trimmed to fit. |
| `Blocked` | Cannot proceed on the affected model until answered. |

## Source inputs

| File | Pages / use | SHA256 | Status |
| --- | --- | --- | --- |
| `inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf` | 15 pages. pp.3–5 furniture layout plans (ground, first, second); pp.6–14 design intent photos (p6 shoe cabinet, p7 TV cabinet, p8 kitchen, p9 bathroom 1, p10 family area, p11 partition, p12 walk-in wardrobe, p13 bedroom wardrobe, p14 plaster ceiling); R2 corrected against the designer drawing plans pp.3–5 | `0f4060d48699d99a59618b226a1f6e38d852d9c53650e01ab979c8bd74672e97` | Confirmed |
| `inputs/ceiling-height-reference-front.png` | Elevation level bands: Ground → Level 1 = 3400; Level 1 → Level 2 = 3150; FFL L2 = +3400 | `d3c2e8bf12b3a6fa6b4f2443d9dac2c80499162efc023536e3afce44bbcf3a69` | Confirmed |
| `inputs/ceiling-height-reference-rear.png` | Elevation level bands: Level 1 → Level 2 = 3150; Level 2 → Ceiling Height = 3150; FFL L3 = +6550; Ceiling Height = +9700 | `3de61a9fc45739548074753e9a03f9a5bcc72aea2f1a9746ef6b620018c00559` | Confirmed |

## Global assumptions

| ID | Floor / room | Item | Value | Unit | Basis / source | Confidence | Impact if wrong | Status / owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GA-001 | All | Units, axes, local origin | mm; Z-up; X east, Y north; origin at plan SW outer corner on FFL; world Z = 0 / +3400 / +6550 | mm | Frozen conventions in M1.1 task brief; plan dimension chains in mm | High | Whole-floor placement / coordinate mismatch | Confirmed / Main |
| GA-002 | All | Assumed RC slab / roof thickness 150 mm → structural clear height | L1 3250; L2 3000; L3 3000 (F2F 3400 / 3150 / 3150 minus 150) | mm | Frozen ceiling rule; no structural section provided | Medium | All soffit/ceiling heights shift together | Assumed / Main (designer to confirm) |
| GA-003 | All interior | Plaster drop — typical flat ceiling with recessed downlights/drivers | 150 mm → FCH L1 3100; L2 2850; L3 2850 | mm | Frozen ceiling rule; p14 plaster ceiling photo shows flat plaster with downlights | Medium | Clear height of non-cove rooms | Assumed / Main (designer to confirm) |
| GA-004 | All interior | Plaster drop — cove / bulkhead / concealed AC zones | 250 mm → FCH L1 3000; L2 2750; L3 2750 | mm | Frozen ceiling rule; pp.11, 14 cove / pelmet intent | Medium | Clear height and soffit geometry in feature rooms | Assumed / Main (designer to confirm) |
| GA-005 | All | Wall thickness assumptions | Exterior wall 200; interior partition 150 | mm | No wall-type dimensions legible on plans; standard residential masonry/partition assumption | Medium | Wall faces inset from room rects; object overlap/clearances | Assumed / Main (designer to confirm; `OQ-019`) |
| GA-006 | All | Elevation level bands | Ground → L1 = 3400; L1 → L2 = 3150; L2 → Ceiling Height = 3150; FFL L1 = 0, L2 = +3400, L3 = +6550, Ceiling Height = +9700 | mm | `inputs/ceiling-height-reference-front.png` and `-rear.png` | High | Vertical stacking of floors and stair risers | Confirmed / Main |
| GA-007 | Exterior / open zones | Ceiling treatment for car porch, service block, balconies, AC ledges (L2 NE/SE; L3 west/central/SE/east), RC flat roof deck, void | Plaster drop 0; fch null; roofed car porch and service-block soffit reported as structural 3250; no plaster ceiling | mm | Frozen plan data; no ceiling finish on open / exterior zones | High | Exterior massing and roof height | Assumed / Main |
| GA-008 | L1 living-dining-entry | Shoe cabinet placement | In the 575 entry bay outside the living west wall; center [5900, 3565, 1200], 450 × 1230 × 2400, spans X5675..6125, Y2950..4180, back 15 mm off X=6140 face | mm | R2 designer drawing p.3 | High | Entry foyer canopy / millwork position | Confirmed (`OQ-005` resolved R2) |
| GA-009 | L1 living-dining-entry / stairs | Room rectangle conventions | Living `6140..11040 × 0..5505`; stairs `8000..11040 × 5505..6705`; open along Y=5505; no stair flight; living opens to kitchen along X=11040 below Y=4045 with no wall/threshold | — | R2 corrected rooms; stairs skipped by user | High | Living/kitchen junction and stair zone | Confirmed / Main |
| GA-010 | All | Millwork dimensions, centers, furniture placeholder dimensions | Realistic assumed dimensions in 50 mm increments, placed from scaled plans / moodboard photos; tolerance ±150 mm for blockout; R2 models match spec centres and dims (trimmed items logged) | mm | pp.6–14 design photos and pp.3–5 plans; no dimensioned millwork schedules | Medium | Millwork / furniture footprint and circulation clearances | Assumed / Main |
| GA-011 | All | Light anchor positions and counts | Grid-based assumed positions at room FCH (or noted z_ref: wall / counter / millwork / bulkhead); counts and types derived from moodboard pp.8, 9, 12, 14 | mm | pp.8, 9, 12, 14 lighting intent; no reflected ceiling plan or lighting layout drawing | Medium | M2 lighting placement and conduit/pendant drops | Assumed / Main (`OQ-015`) |
| GA-012 | All | Door / window / slider sizes and sill-head heights | Interior doors 650–900 × 2100; entry door 900 × 2200; L1 windows 850 × 1500 (living) / 600–1200 wide elsewhere; L2–L3 windows 600–1000 wide × 900–1500 high, sill 900 (living/bedroom) or 1500 (bath high-level); sliders 1800–2200 × 2400; L3 WIW opening 1584 × 2400 with header | mm | R2 drawing openings; standard residential sizes | Medium | Envelope openings and room daylighting | Assumed / Main (`OQ-014`) |
| GA-013 | Exterior | Balcony / AC ledge / roof edge treatment | Balcony glass/metal balustrades with top rail; AC ledges have louvered/slatted screens; L3 RC flat roof deck at FFL has 200×500 RC parapet; L3 void glass rails on west/east/south edges | — | Plans pp.3–5; no exterior elevations/sections | Medium | Exterior facade details | Assumed / Main (`OQ-011`, `OQ-017`) |
| GA-014 | All | Materials and palette | Warm off-white skim coat walls; large-format porcelain/greige tile wet & common areas; warm oak plank bedrooms/WIW; dark walnut partitions + reeded/fluted glass; black frames; warm LED 2700–3000 K | — | Japandi modern moodboard pp.6–14 | Medium | Render material assignment only (geometry unaffected) | Assumed / Main (designer to specify brands) |
| GA-015 | L2 / L3 | Additional room splits / allocations from drawings | L2 `stairwell` 3550..8630 × 4182..6705 added; L3 `void` 1630..3550 × 2705..3905, `ac-ledge-west` 0..1630 × 2705..3905 and `ac-ledge-central` 3550..4600 × 2705..3905 added; L3 `wiw-master` includes east wing 12280..13930 × 5105..6705 replacing `ac-ledge-ne` | mm | R2 designer drawings pp.4–5; closure checks | High | Floor area coverage and void/ledge geometry | Confirmed / Corrected |
| GA-016 | L3 | Overall X extent | 14835 adopted (includes 905 mm east AC-ledge strip X13930..14835); printed top overall 13930 ignored | mm | Frozen convention; R2 bottom chain 1630+1920+1050+7680+2555 = 14835 | Medium | L3 east facade and AC strip | Assumed / Main (`OQ-006`) |
| GA-017 | All | Stairs omitted | No stair flights, treads, landings, handrails or stair bulkheads modelled on any floor; stair rooms are floor/ceiling/slab zones only | — | User decision 2026-12-26 | High | Stair zones read as flat rooms; no stair openings/guards modelled | Confirmed / user |
| GA-018 | L3 rc-flat-roof | RC flat roof level/treatment | Open roof deck at FFL z=0 with slab at z -150..0 and 200×500 perimeter parapet at z 0..500; not a roof slab at z=3000 | mm | R2 designer drawing p.5; GLB `arch_L3_RCFlatRoof_Slab` bbox -150..0, parapets 0..500 | High | L3 roof level and ceiling-height massing | Confirmed / Corrected (`OQ-023` finish confirm) |
| GA-019 | L2 | West-side room allocation | Balcony X0..1630 × Y0..3905; junior-master-bath X0..1630 × Y3905..6705; WIW junior X1630..3550 × Y4182..6705 open to bedroom; stairwell X3550..8630 × Y4182..6705; ac-ledge-west removed | mm | R2 designer drawing p.4; spec `removed_ids` | High | L2 west rooms, stair zone and AC ledge | Confirmed / Corrected |
| GA-020 | L1 | Service block and bath-1 allocation | Service block X0..1615 × Y5505..6705 (partition at X=807); bath-1 L-shape wet room 14210..16690 × 4045..5105 plus vestibule 15300..16690 × 3455..4045; kitchen east arm 15300..16690 × 0..3455 | mm | R2 designer drawing p.3 | High | L1 service/bath/kitchen wall layout | Confirmed / Corrected |

## Inferred dimensions

| ID | Floor / room | Dimension / item | Stated value | Derived value | Unit | Derivation / scaling | Tolerance | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ID-001 | L1 | X top chain closure | 5565 + 575 + 4900 + 3170 + 2480 | 16690 = extents X 16690 | mm | Sum of R2 top chain | ±0 | Confirmed |
| ID-002 | L1 | X bottom chain closure | 5565 + 575 + 4900 + 4260 + 1390 | 16690 = extents X 16690 | mm | Sum of R2 bottom chain; 4260 = kitchen main, 1390 = kitchen east arm | ±0 | Confirmed |
| ID-003 | L1 | Y left chain closure | 1200 + 1460 + 4045 | 6705 = extents Y 6705 | mm | Sum of R2 left chain | ±0 | Confirmed |
| ID-004 | L1 | Y right chain closure | 1600 + 1060 + 590 + 3455 | 6705 = extents Y 6705 | mm | R2 right chain closes; old −10 mm discrepancy removed | ±0 | Resolved R2 / Confirmed |
| ID-005 | L2 | X / Y chain closures | X top 1630+1920+5080+3650+1650+830; X bottom 1630+4100+2900+3650+1650+830; Y left 3905+2800; Y right 1600+1650+1650+1805 | X = 14760; Y = 6705 (all exact) | mm | Sums of R2 chains | ±0 | Confirmed |
| ID-006 | L3 | X chain closure and printed overall conflict | Top 3550+3880+4850+1650+905; bottom 1630+1920+1050+7680+2555; printed top overall 13930 | Top = bottom = 14835; printed 13930 differs by 905 (east AC strip) | mm | Sum of R2 chains; adopted 14835 per frozen convention and bottom chain | ±0 vs chain; ±905 vs printed overall | Assumed (`OQ-006`) |
| ID-007 | L3 | Y chain closures | Y left 2800+1200+2705; Y right 1600+2850+2255 | 6705 = extents Y 6705 (both exact) | mm | Sums of R2 chains | ±0 | Confirmed |
| ID-008 | L2 | WIW / bedroom boundary and west column | WIW X1630..3550 × Y4182..6705 open full-width to bedroom along Y=4182; bath X0..1630 × Y3905..6705 | No 277 mm band; open boundary at Y=4182 X1630..3475; bath south wall Y=3905 | — | R2 room rects and closure checks | ±20 | Resolved R2 / Confirmed |
| ID-009 | L2 | Bedroom-2 main Y0 vs bedroom-3/bath-3 Y1 | Bedroom-2 Y0 = 3455; bedroom-3/bath-3 Y1 = 3455 | 0 mm gap | mm | R2 rects share boundary Y=3455 | ±0 | Resolved R2 / Confirmed |
| ID-010 | All | Room areas derived from R2 rects | Room rectangles in `specs/l*.json` | L1: car-porch 35.38 m² (L), service-block 1.94, living-dining-entry 26.97, utility 2.23, stairs 3.65, kitchen 22.03 (L), bedroom-1 12.40 (L), bath-1 3.45 (L). L2: balcony 6.37, junior-master-bath 4.56, wiw-junior 4.84, junior-master-bedroom 17.15, family-hall 12.13, stairwell 12.82, bedroom-2 14.50 (L), bath-2 2.72, bedroom-3 15.59 (L), bath-3 2.72, ac-ledge-ne 1.33, ac-ledge-se 1.50. L3: rc-flat-roof 9.94, balcony 12.44, void 2.30, ac-ledge-west 1.96, ac-ledge-central 1.26, stairs 9.79, wiw-master 14.88 (L), master-bedroom 32.12, master-bath 4.70, ac-ledge-se 3.72, ac-ledge-east 6.07 | m² | W × D from R2 rects; L-shapes sum main + extra rects; no deductions for walls/columns | ±0.05 m² | Assumed |
| ID-011 | All | Opening positions along walls (door/window span) | Scaled from R2 plans / drawing chains | Positions listed in `openings[].span_mm` of `specs/l*.json` | mm | Drawing dimension chains and scaled plan arcs | ±100 mm | Assumed (`OQ-014`) |
| ID-012 | All | Millwork, furniture placeholder and light anchor coordinates | Scaled / estimated from plans and moodboard photos; R2 models match spec | Rounded to nearest 5–50 mm; listed as `center_mm` / `position_mm` in `specs/l*.json` | mm | Plan scaling and photo-based dimension estimates | ±150 mm | Assumed |
| ID-013 | L1 living-dining-entry / stairs | Living/stairs relationship | Living rect 6140..11040 × 0..5505; stairs 8000..11040 × 5505..6705; no opening | 0 mm overlap; open boundary at Y=5505; stairs skipped | mm | R2 rects | ±50 mm | Resolved R2 / Confirmed |
| ID-014 | L1 living-dining-entry | Shoe cabinet placement | In 575 entry bay outside living west wall; spans X5675..6125, Y2950..4180; center [5900, 3565, 1200] | 450 deep × 1230 wide × 2400 high, back 15 mm off X=6140 face | mm | R2 designer drawing p.3 | ±50 mm | Resolved R2 / Confirmed |
| ID-015 | L3 | West and central strips around void | West 0..1630 × 2705..3905 and central 3550..4600 × 2705..3905 were previously unassigned | `ac-ledge-west` 1.96 m² and `ac-ledge-central` 1.26 m² added as rooms; rc-flat-roof extra rect removed | mm | R2 room coverage closure check | ±50 mm | Resolved R2 / Confirmed |
| ID-016 | L3 rc-flat-roof | Roof deck level and slab | Deck top at FFL z=0; slab z -150..0; parapet z 0..500 | GLB `arch_L3_RCFlatRoof_Slab` bbox Z -150..0; parapets 0..500 | mm | R2 designer drawing p.5; `sculta inspect` | ±20 | Confirmed / Corrected |
| ID-017 | L3 wiw-master | East wing absorbed from NE AC ledge | WIW main 7430..12280 × 4182..6705 plus extra rect 12280..13930 × 5105..6705 | East wing 1650 × 1600 adds 2.64 m²; `ac-ledge-ne` removed | mm | R2 designer drawing p.5; closure check | ±20 | Confirmed / Corrected |
| ID-018 | L2 / L3 | Stairwell depth and master-bedroom north boundary | L2 stairwell 3550..8630 × 4182..6705 depth 2523; L3 stair zone 3550..7430 × 4182..6705; L3 master-bedroom north boundary Y=4182 | Y=4182 derived from drawing wall line; RC roof south edge Y=3905 | mm | R2 designer drawings pp.4–5; closure checks | ±20 | Confirmed / Corrected |

**Closure checks run:** all X/Y chain closures and room coverage checks are recorded in each `specs/l*.json` `closure_checks[]` and summarised in `docs/ROOM_SPECS.md`. L1 and L2 chains now close exactly; L3 printed overall vs bottom chain differs by 905 mm (ID-006, adopted 14835, `OQ-006`).

## Ceiling drops & soffits

| ID | Floor / room | Zone / area | Drop depth | Unit | Reason (HVAC / lighting / structure / bulkhead) | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CD-001 | L1 living-dining-entry | Whole room ceiling; 300 wide × 100 high perimeter cove bulkheads along living perimeter | 250 | mm | Perimeter cove / pelmet with concealed LED; flat plaster elsewhere within same 250 drop | p14 plaster ceiling, p11 partition; GA-004 | Assumed |
| CD-002 | L1 stairs | Simple stair zone X8000..11040 × Y5505..6705 | 150 | mm | Flat plaster ceiling FCH 3100 with downlights; no stair flight/bulkhead (stairs skipped) | Plan p.3; R2 user instruction; GA-003 | Confirmed / Corrected |
| CD-003 | L1 kitchen | Main flat ceiling; 150 mm drop; under-cabinet LED strip at z≈911 | 150 | mm | Recessed downlights / drivers; 3 dome pendants over island | p8 kitchen, p14; GA-003 | Assumed |
| CD-004 | L1 utility / bedroom-1 / bath-1 | Flat ceiling in each room (bath-1 follows L footprint incl. vestibule) | 150 | mm | Recessed downlights; bath exhaust recessed in flat ceiling | pp.9, 14; GA-003 | Assumed |
| CD-005 | L2 junior-master-bedroom | Perimeter cove bulkhead 300 wide × 100 high (z 2650..2750), marker at south bulkhead | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-006 | L2 stairwell | Stair zone X3550..8630 × Y4182..6705 | 150 | mm | Flat plaster ceiling FCH 2850 with two downlights; no stair flight/handrail/bulkhead (stairs skipped) | Plan p.4; R2 user instruction; GA-003 | Confirmed / Corrected |
| CD-007 | L2 bedroom-2 | Cove / curtain pelmet at bed alcove north wall | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-008 | L2 bedroom-3 | Cove / curtain pelmet at north wall and alcove | 250 | mm | Cove / pelmet lighting | p14; GA-004 | Assumed |
| CD-009 | L2 family-hall / junior-master-bath / wiw-junior / bath-2 / bath-3 | Flat ceiling in each room (WIW open to bedroom with 60 mm ceiling-step header) | 150 | mm | Recessed downlights; exhaust in baths; LED strips at millwork | pp.9, 10, 12; GA-003 | Assumed |
| CD-010 | L3 master-bedroom | Perimeter cove / pelmet at south wall + concealed top LED above freestanding master partition (no TV) | 250 | mm | Cove lighting at feature partition (p11) and pelmet (p14) | pp.11, 14; GA-004 | Assumed |
| CD-011 | L3 stairs | Stair zone X3550..7430 × Y4182..6705 | 150 | mm | Flat plaster ceiling FCH 2850 with perimeter bulkheads and two downlights; no stair flight (stairs skipped) | Plan p.5; R2 user instruction; GA-003 | Confirmed / Corrected |
| CD-012 | L3 wiw-master / master-bath | Flat ceiling in each room; LED strips at rack height z≈2300; WIW includes east wing | 150 | mm | Recessed downlights; warm LED strips in millwork; bath exhaust | pp.9, 12; GA-003 | Assumed |
| CD-013 | L3 void / balcony / rc-flat-roof / ac-ledge-west / ac-ledge-central / ac-ledge-se / ac-ledge-east | Open zones | 0 | mm | No ceiling / no plaster; rc-flat-roof is open deck at FFL z=0 with parapet 0..500 | R2 plan data; GA-007, GA-018 | Confirmed |
| CD-014 | L2 balcony / ac-ledge-ne / ac-ledge-se | Open zones | 0 | mm | No ceiling / no plaster; ac-ledge-west removed (bath/balcony) | R2 plan data; GA-007 | Confirmed |
| CD-015 | L1 car-porch / service-block | Exterior covered zones | 0 plaster; structural roof soffit 3250 | mm | No plaster ceiling under roof; 3250 = structural clear height | Frozen plan data; GA-002, GA-007 | Assumed |

Notes: for model clear-height calculations use the room's `fch_mm` from `specs/l*.json`; soffits are `arch_*` geometry and must be included in each room's lowest-soffit check. Actual cove / pelmet / bulkhead footprint dimensions are not dimensioned on the supplied plans (see OQ-015).

## Open questions register

| ID | Question | Why it matters / blocks which room or model | Default used meanwhile | Owner | Due / status |
| --- | --- | --- | --- | --- | --- |
| OQ-001 | L1: confirm utility/stair partitions and stair zone layout. | L1 living-dining-entry, utility, stairs wall layout | **Resolved R2** — utility 6140..8000, stairs 8000..11040 × 5505..6705; south edge Y=5505 open to living; no stair flight (user skipped stairs) | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-002 | L1: confirm Bedroom 1 door location. | L1 bedroom-1 / kitchen wall opening | **Resolved R2** — door on S wall Y=4045, X11250..12150, 900 × 2100 | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-003 | L1: confirm Bath-1 access and vestibule layout. | L1 bath-1, kitchen, bedroom-1 wall openings and fixture layout | **Resolved R2** — L-shape wet room + vestibule; south door S Y=3455 X15400..16100 (700 × 2100) from kitchen; north door N Y=5105 X15350..16080 (730 × 2100) from bedroom alcove; east window | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-004 | L1: resolve 10 mm Y right-chain closure discrepancy. | L1 east rooms dimension | **Resolved R2** — right chain 1600+1060+590+3455 = 6705, closes exactly | Main / designer | Resolved R2 (2026-12-26) |
| OQ-005 | L1: confirm shoe cabinet position inside west wall vs 575 bay. | L1 living-dining-entry entry millwork | **Resolved R2** — in 575 entry bay outside living west wall, center [5900, 3565, 1200], spans X5675..6125, Y2950..4180 | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-006 | L3: confirm overall X extent 14835 (including 905 mm east AC-ledge strip) vs printed top overall 13930. | L3 all rooms / east facade / AC ledge strip | 14835 adopted per frozen convention and bottom chain | Main / designer | Open |
| OQ-007 | L3: confirm void extent and guard/balustrade along void. | L3 void, rc-flat-roof, balcony, master-bedroom | **Resolved R2 geometry** — void 1630..3550 × 2705..3905 (width 1920); ac-ledge-west 0..1630 × 2705..3905; ac-ledge-central 3550..4600 × 2705..3905; glass rails modelled on void edges | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-008 | L2: confirm family hall → stairwell relationship (open landing vs wall/guard). | L2 family-hall, stairwell guard/wall | **Resolved R2** — open landing X5890..8630 along Y=4182, no wall/door/opening; stairwell flat FCH 2850; stairs skipped | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-009 | L2: confirm bath-2 and bath-3 door positions/swings and widths. | L2 bath-2 / bath-3 / bedrooms 2 & 3 walls and fixture layouts | **Resolved R2** — bath-2 door W X=12280 Y4350..5050, 700 × 2100; bath-3 door W X=12280 Y2000..2750, 750 × 2100 | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-010 | L2: confirm WIW junior entry — full-width opening vs fluted glass sliding doors. | L2 wiw-junior / junior-master-bedroom | Full-width open boundary Y=4182 X1630..3475 (no wall/leaf); 60 mm ceiling-step header | Designer via Main | Open (finish/doors confirm) |
| OQ-011 | L2/L3: confirm AC ledge access/louver details (louvered panels, maintenance doors, screen material and extent) across L2 NE/SE and L3 west/central/SE/east. | Exterior facility screens and facade openings on L2/L3 | Louver screens described only; no access doors modelled | Designer via Main | Open |
| OQ-012 | L3: confirm master-bath entry and WIW-master entry. | L3 master-bedroom, master-bath, wiw-master partitions | **Resolved R2** — master-bath door on N wall Y=5105 X12330..13130, 800 × 2100 from WIW; WIW opening S Y=4182 X10696..12280, 1584 × 2400 with header (no slider) | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-013 | L3: confirm master bedroom south wall Y=0 has no window (only balcony slider on west wall X=4600). | L3 master-bedroom south facade | No window modelled on Y=0; slider W Y250..2450 | Designer via Main | Open |
| OQ-014 | All: confirm measured positions/sizes of every door, window and slider (R2 drawing values with ±100 mm tolerance). | All floor envelope openings | Values in `specs/l*.json` | Designer / survey | Open |
| OQ-015 | All: provide reflected ceiling plan for cove/pelmet/bulkhead footprints, concealed AC zones, downlight and track layouts. | All interior ceilings and light anchors | Room-level drops (150/250) and anchor schedule in `specs/l*.json` | Designer via Main | Open |
| OQ-016 | L2: confirm whether the stairwell (3550..8630, 4182..6705) is open to family hall or separated, and ceiling/drop zones. | L2 family-hall / stairwell room split | **Resolved R2** — open landing X5890..8555, flat FCH 2850, no stair flight/handrail | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-017 | L3: confirm extents/levels/parapet/louvers of L3 AC ledges (west 0..1630 × 2705..3905; central 3550..4600 × 2705..3905; SE 12280..13930 × 0..2255; east strip 13930..14835 × 0..6705); NE removed/absorbed into WIW. | L3 exterior edges and slatted screens | As R2 rects, open zones, louvered screens; no ceiling | Designer via Main | Open (levels/louvers confirm) |
| OQ-018 | L1: confirm service block (0..1615 × 5505..6705) roof enclosure, partition at X=807 and door locations/sizes (X100..750 and X900..1550, 650 × 2100 on Y=5505). | L1 service-block, car-porch | Roofed masonry enclosure (0..1615) with partition at X=807 and two service doors | Designer via Main | Open (door swings/sizes confirm) |
| OQ-019 | All: confirm wall thicknesses (exterior 200 / interior 150 assumed) and structural column/beam locations not shown on furniture plans. | All room clear dimensions and wall geometry | GA-005 values | Designer / structural | Open |
| OQ-020 | L2: confirm junior-master-bedroom access door on X=5730 wall. | L2 junior-master-bedroom / family-hall wall | **Resolved R2** — door on E wall X=5730 at Y3100..4000, 900 × 2100 from family hall | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-021 | L1 bath-1: confirm fixture layout and door swings in corrected L-shape — shower 880 × 850 at [14730, 4550, 1000], WC at [16250, 4690, 420], wall-hung vanity + mirror cabinet on east wall of south vestibule at [16265, 3780] / [16440, 3780], doors S Y=3455 and N Y=5105. | L1 bath-1 shower/WC/vanity and door clearance | As-built R2 values above | Designer via Main | Open (fixture sizes/swings confirm) |
| OQ-022 | L3 master WIW: confirm rack and window arrangement in expanded L-shape (Rack_N 5600 wide incl. east wing at [10855, 6230]; Rack_W 550 × 1688 at [7780, 5106]; east window E wall Y5500..6300). | L3 wiw-master racks/window/bench | R2 as-built; Rack_N ends 75 mm short of inner east wall X13730; old north-window conflict removed | Designer via Main | Resolved R2 (2026-12-26) |
| OQ-023 | L3 rc-flat-roof: confirm deck finish/waterproofing and 200×500 parapet detail at FFL z=0 (slab -150..0). | L3 roof deck finish and parapet cladding | Open deck with RC parapet per drawing | Designer via Main | Open (finish confirm) |
| OQ-024 | L1/L2/L3: stair design, floor openings and guard/handrail details are deferred because stairs were skipped by the user. | Stair zones on all floors (currently solid floor/ceiling/slab zones with no flight) | No stair flight/treads/landings/handrails/bulkheads modelled | Designer via Main | Open (deferred) |

Rules: one question per row; name the affected room/model in the "why" column; never silently guess — add an `Assumed` row above and link the default here.

## Resolution & sign-off log

| Date | ID(s) | Resolution / decision | Decided by | Evidence / source | Models affected |
| --- | --- | --- | --- | --- | --- |
| 2026-12-25 | GA-001, GA-006 | Frozen M1.1 conventions adopted: mm, Z-up, SW outer corner origin on FFL; level bands 3400 / 3150 / 3150 → FFL L2 +3400, L3 +6550, Ceiling Height +9700 | Main (task lead) | `inputs/ceiling-height-reference-front.png`, `-rear.png`; M1.1 brief | All |
| 2026-12-25 | ID-001–ID-003, ID-005, ID-007 | Plan dimension chains verified to close on X 16690 / 14760 / 14835 and Y 6705; discrepancies later superseded by R2 | Main (task lead) | Frozen plan data extracted from PDF pp.3–5 | L1, L2, L3 |
| 2026-12-25 | GA-002–GA-005, GA-008–GA-016, ID-008–ID-015, CD-001–CD-015 | Initial working blockout values established; designer review requested via OQ-001–OQ-019 | SpecsAnalyst (M1.1) | pp.3–14 moodboard plans/photos; frozen task conventions | L1, L2, L3 (superseded by R2) |
| 2026-12-26 | R2-a..R2-h, GA-007..GA-020, ID-004, ID-008, ID-009, ID-013..ID-018, CD-002, CD-005, CD-006, CD-010, CD-011, CD-013, CD-014, OQ-001..005, OQ-007..009, OQ-012, OQ-016, OQ-020, OQ-022 | **R2 correction**: old M1 plans rejected; specs/models rebuilt from designer drawings pp.3–5. Stairs skipped and removed; L3 RC flat roof is a deck at FFL; L3 WIW includes east wing and NE AC ledge removed; L2 west allocation inverted; L2 baths 1650 wide; L1 service block 1615 wide and bath-1 L-shape vestibule; shoe cabinet moved to 575 bay. Remaining open items: OQ-006, OQ-010, OQ-011, OQ-013–015, OQ-017–019, OQ-021, OQ-023, OQ-024 | Main (task lead) with user approval | Designer drawings pp.3–5 (`inputs/EN FAIZ CYBERJAYA MOODBOARD.pdf`); R2 specs and GLB `sculta inspect` | L1, L2, L3 |

When a question is resolved: update its status, move the confirmed value into `docs/ROOM_SPECS.md` and the relevant `specs/l*.json`, and record the decision here. Do not delete resolved rows.

## R2 as-built deviations & blockout notes

R2 models were rebuilt from the corrected specs; **R2.1** removes the L3 TV and matches the master partition/furniture to the drawing. Strict eval passes for all three floors (L1 135 parts, L2 147 parts, L3 100 parts; 0 failures, 0 `PART_INTERSECTION`, watertight `WT=ok`, `NM=0`). Every opening, millwork, placeholder and light-anchor ID from `specs/l*.json` exists in the matching model/GLB. Specs record the final as-built dimensions and centres; there are no remaining hidden M1.3 shifts. Items explicitly trimmed/adjusted to fit corrected rooms:

| ID / item | R2 spec / as-built value | Reason / status |
| --- | --- | --- |
| `furn_PLACEHOLDER_Shower_Bath1` | 880 × 850 × 2000 at [14730, 4550, 1000] | Fits corrected wet room west end clear of the two bath doors; trimmed from 900 × 1000 (`OQ-021`) |
| `arch_L1_Bath1_Vanity`, `arch_L1_Bath1_MirrorCabinet`, `LIGHT_ANCHOR_Bath1_MirrorLED_01` | Vanity 450 × 500 × 850 at [16265, 3780, 425]; mirror 100 × 500 × 800 at [16440, 3780, 1650]; LED [16365, 3780, 2095] | Moved to east wall of south vanity vestibule (15300..16690 × 3455..4045) |
| `arch_L2_Laundry_TallCabinet` | Upper cabinet 560 × 700 × 700 at [8245, 580, 2050] (z 1700..2400) | Changed from full-height tall cabinet to upper cabinet stacked above washer/dryer (560 × 650 × 850 each, z 0..850 / 850..1700) at [8245, 580] |
| `arch_L2_Bath2_Vanity`, `arch_L2_Bath2_MirrorCabinet`, `arch_L2_Bath3_Vanity`, `arch_L2_Bath3_MirrorCabinet` | 550 × 800 × 850 at [13455, 3970, 425] / [13455, 2290, 425]; mirrors 550 × 150 × 800 at [13455, 3610, 1650] / [13455, 1960, 1650] | Fit 1650-wide baths 2/3 (clear X12355..13730) |
| L2 bath 2/3 & junior-bath fixtures | Junior bath shower 800 × 900; bath-2 shower 800 × 780; bath-3 shower 750 × 670; WC/fixture dims per spec | Fitted to corrected bath footprints (spec statuses `Deviated`) |
| `arch_L2_WIWJunior_Rack_N`, `arch_L2_WIWJunior_Rack_E` | Rack_N 1770 × 550 at [2590, 6230]; Rack_E 550 × 1750 at [3200, 5080] | Fit WIW X1630..3550 × Y4182..6705 |
| `arch_L3_WIW_Master_Rack_N`, `arch_L3_WIW_Master_Rack_W` | Rack_N 5600 × 550 at [10855, 6230] (X8055..13655 incl. east wing); Rack_W 550 × 1688 at [7780, 5106] | Fit L-shaped WIW including east wing; Rack_N ends 75 mm short of inner east wall X13730 (`OQ-022`) |
| `arch_L3_MasterBath_Vanity`, `arch_L3_MasterBath_MirrorCabinet` | 580 × 500 × 850 at [13430, 4775, 425]; mirror 580 × 150 × 850 at [13430, 4950, 1650] | 580 wide on master-bath north wall, clear of N-wall door at X12330..13130 (`OQ-021`) |
| `furn_PLACEHOLDER_Shower_MasterBath` | 900 × 800 × 2000 at [13150, 2760, 1000] | Resized to corrected master-bath footprint (X12355..13730, Y2330..5030) |
| **R2.1 L3 master layout** | Transparent glass divider marker (alpha 0.12; no TV) 150 × 2400 × 2400 at [8850, 1400, 1200]; bed [6750,1205]; bedside [5550,430]/[7900,430]; study table 3200 × 600 at [10600,505]; chairs [9800,1035]/[11450,1035]; removed `furn_PLACEHOLDER_TV_Master`; partition-top LED [8850,1400,2412] | Matched to drawing p.5 partition line X≈8850, Y0..2600 and furniture layout; **no TV in master bedroom**; divider made transparent per user request so it does not obstruct views (M2 can swap to reeded glass/wood) |
| Other millwork / placeholders / anchors | Match spec centres and dimensions | R2 model and spec are aligned; no further adjustments |

Advisory lint warnings only (`EXTREME_ASPECT`/`THIN_WALL` on thin glass rails, LED/cove markers, ceiling/floor panels); no blocking warnings, no non-watertight or non-manifold defects.
