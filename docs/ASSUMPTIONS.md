# Assumptions & Open Questions

Working register for every dimension, level, and design decision that is not explicitly stated in the source material. **No dimensions have been extracted yet** — every value below is `TBD` placeholder scaffolding to be filled from `inputs/`.

## Conventions

- **Units:** millimetres (mm) unless a column says otherwise.
- **Coordinates:** right-handed Z-up; X = width/east, Y = depth/north, Z = up. Local origin `(0, 0, 0)` at finished floor level (FFL) with a documented reference corner per room. World/floor offsets live in `specs/`.
- **Source hierarchy (highest confidence first):** designer PDFs > floorplans > placement photos > inference. If a value comes from inference, say so in the basis column and log the basis.
- **Status legend:**

| Status | Meaning |
| --- | --- |
| `Open` | Not yet resolved; needs a source or a designer answer. |
| `Assumed` | Working value chosen from best available evidence; default allowed for blockout. |
| `Confirmed` | Verified against a source or signed off by the designer. |
| `Blocked` | Cannot proceed on the affected model until answered. |

## Global assumptions

| ID | Floor / room | Item | Value | Unit | Basis / source | Confidence | Impact if wrong | Status / owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GA-001 | `TBD` | `TBD` | `TBD` | mm | `TBD` | `TBD` | `TBD` | `Open` / `TBD` |

## Inferred dimensions

Record any derived measurement (scaled from PDF, closure check, missing measurement inferred from a photo) and the closure arithmetic behind it.

| ID | Floor / room | Dimension / item | Stated value | Derived value | Unit | Derivation / scaling | Tolerance | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ID-001 | `TBD` | `TBD` | `TBD` | `TBD` | mm | `TBD` (e.g. closure check: sum of wall segments = overall extent) | `TBD` (e.g. ±10 mm) | `Open` |

**Closure checks to run once dimensions exist:**

- Perimeter closure: sum of interior wall segments along X and along Y must equal overall extent minus wall thicknesses.
- Floor-to-floor = clear height + slab/floor build-up; cross-check against section drawings.
- Opening widths + pier widths must close to wall length.
- If PDF scaling is used, record the scale reference and dimensions in mm to at least 10 mm precision.

## Ceiling drops & soffits

| ID | Floor / room | Zone / area | Drop depth | Unit | Reason (HVAC / lighting / structure / bulkhead) | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CD-001 | `TBD` | `TBD` | `TBD` | mm | `TBD` | `TBD` | `Open` |

Notes: `TBD` for the lowest soffit height in each room's spec; soffits are `arch_*` geometry and must be included in the clear-height calculation.

## Open questions register

| ID | Question | Why it matters / blocks which room or model | Default used meanwhile | Owner | Due / status |
| --- | --- | --- | --- | --- | --- |
| OQ-001 | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

Rules: keep one question per row; name the affected room/model in the "why" column; never silently guess — add an `Assumed` row above and link the default here.

## Resolution & sign-off log

| Date | ID(s) | Resolution / decision | Decided by | Evidence / source | Models affected |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` |

When a question is resolved: update its status, move the confirmed value into `docs/ROOM_SPECS.md` and `specs/`, and record the decision here. Do not delete resolved rows.
