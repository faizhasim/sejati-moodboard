# Room Specifications

Source of truth for room dimensions, openings, and Sculta modeling targets. **No dimensions are extracted yet** — all values below are `TBD` placeholders to be filled from `inputs/` and cross-referenced with `docs/ASSUMPTIONS.md`.

## Conventions

- **Units:** millimetres (mm) unless a column says otherwise.
- **Axes:** right-handed Z-up. X = width/east, Y = depth/north, Z = up.
- **Origin / FFL:** room scripts use local origin `(0, 0, 0)` at finished floor level (FFL) and a documented reference corner (state which corner, e.g. south-west interior corner). World/floor offsets live in `specs/` and this document, not inside room scripts.
- **Inputs:** `inputs/` is read-only supplied source material; never modify or overwrite files there. Write derived specs, models, previews, and exports to their designated directories.
- **Status legend:** `Open` (not yet resolved) / `Assumed` (working value, logged in ASSUMPTIONS) / `Confirmed` (verified against source or sign-off) / `Blocked` (cannot model until answered).

## File & naming map

| Room ID | Spec file | Sculta model | Scene GLB | Preview |
| --- | --- | --- | --- | --- |
| `<floor>-<room>` | `specs/<floor>-<room>.yaml\|json` | `models/<floor>/<room>/*.sculta` | `exports/blender/<floor>-<room>.glb` | `exports/previews/<floor>-<room>.png` |

Naming rules: `snake_case`; `arch_*` permanent architecture (floors, walls, ceilings, soffits, columns, built-ins); `open_*` doors/windows/openings; `furn_*` Milestone 2 replaceable furniture placeholders.

## Building summary schedule

| Item | Value | Unit | Note / source | Status |
| --- | --- | --- | --- | --- |
| Floors | `TBD` | — | `TBD` | `Open` |
| Rooms per floor | `TBD` | — | `TBD` | `Open` |
| FFL elevations | `TBD` | mm | relative datum `TBD` | `Open` |
| Floor-to-floor height | `TBD` | mm | `TBD` | `Open` |
| Clear height (typical) | `TBD` | mm | FFL to lowest soffit | `Open` |
| Overall extents X / Y | `TBD` / `TBD` | mm | `TBD` | `Open` |
| Source PDFs | `TBD` | — | file names under `inputs/` | `Open` |
| Overall status | `Open` | — | — | `Open` |

## Room schedule

| Room ID | Room name | Floor | Spec | Model | GLB | Preview | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

---

## Per-room template

Copy this section for each room and replace `TBD` values.

### `<room-id>` — `<room name>`

#### Identity & source

| Field | Value |
| --- | --- |
| Room ID | `TBD` |
| Floor / name | `TBD` |
| Spec file | `specs/<floor>-<room>.yaml\|json` |
| Sculta script(s) | `models/<floor>/<room>/*.sculta` |
| Source drawing(s) / PDF page | `TBD` |
| Revision / date | `TBD` |
| Reference corner & local origin | `TBD` (e.g. SW interior corner at FFL) |
| World/floor offset (x, y, z) | `TBD` |
| Status | `Open` |

#### Dimensions

| Dimension | Value | Unit | Stated / derived | Status | Source / note |
| --- | --- | --- | --- | --- | --- |
| FFL elevation | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Clear ceiling height | `TBD` | mm | `TBD` | `Open` | FFL to lowest soffit |
| Lowest soffit / drop depth | `TBD` | mm | `TBD` | `Open` | see ASSUMPTIONS ceiling table |
| Wall thickness — N | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Wall thickness — E | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Wall thickness — S | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Wall thickness — W | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Interior extent X | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Interior extent Y | `TBD` | mm | `TBD` | `Open` | `TBD` |
| Area (derived from X × Y) | `TBD` | mm² | derived | `Open` | `TBD` |
| Notes | `TBD` | — | — | — | `TBD` |

Closure check: interior segment sums must match X/Y extents; record deviations in `docs/ASSUMPTIONS.md`.

#### Openings

| ID | Type (door/window/opening) | Wall | Width | Height | Sill | Head | Offset from ref | Unit | Source | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | N/E/S/W | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | mm | `TBD` | `Open` |

#### Fixed built-ins

| Object name (`arch_*`) | Description | Width × Depth × Height | Position / wall | Source | Status |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

#### Furniture placeholders (Milestone 2 swap)

| Placeholder (`furn_*`) | Item | Dimensions W × D × H | Unit | Position / rotation | Notes | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `furn_<item>` | `TBD` | `TBD` | mm | `TBD` | Replaceable in M2 | `Open` |

#### Materials & palette

| Element / surface | Material / finish | Colour / tone | Source | Status |
| --- | --- | --- | --- | --- |
| Floor | `TBD` | `TBD` | `TBD` | `Open` |
| Walls | `TBD` | `TBD` | `TBD` | `Open` |
| Ceiling / soffit | `TBD` | `TBD` | `TBD` | `Open` |
| Built-ins | `TBD` | `TBD` | `TBD` | `Open` |

#### Naming / object list

| Object name | Category | Notes |
| --- | --- | --- |
| `TBD` | `arch_*` / `open_*` / `furn_*` | `TBD` |

#### Verification checklist

- [ ] Every `TBD` in this section is resolved or linked to an `ASSUMPTIONS.md` row.
- [ ] `sculta eval --strict --critique` passes (exit 0); no `--no-strict`.
- [ ] Strict evaluation output reports `WT=ok`, `NM=0`, `B=0`; `--critique` reports no blocking warnings.
- [ ] Dimensional assertions match the table (interior X × Y, clear height, opening sizes).
- [ ] Section checks confirm soffit drop and wall/opening positions.
- [ ] Preview exported to `exports/previews/<floor>-<room>.png`.
- [ ] Scene GLB exported with `--scene` to `exports/blender/<floor>-<room>.glb` and dimensions verified with `sculta inspect`.
- [ ] Assumptions logged in `docs/ASSUMPTIONS.md`; manifest row added in `docs/BLENDER_HANDOFF.md`.

---

## Sculta skeleton (template only — all values `TBD`)

The snippet below is deliberately comments only: it shows the required `units("mm")` declaration and the intended statement layout. Replace each `<...>` placeholder with values from `specs/<floor>-<room>.yaml`; do not evaluate the template as-is. Use `#` for comments (`//` is floor division in Sculta-Pipe, not a comment).

```sculta
# models/<floor>/<room>/<room>.sculta
# Template only: replace every <...> placeholder from specs/<floor>-<room>.yaml.
units("mm")

# Local origin (0,0,0) at FFL; reference corner: <reference-corner>
# Permanent architecture (arch_*), all dimensions in mm:
#   arch_floor     = box(<width_mm>, <depth_mm>, <floor_thickness_mm>) | ...
#   arch_wall_n    = box(<width_mm>, <wall_thickness_mm>, <clear_height_mm>) | ...
#   arch_wall_e    = box(<wall_thickness_mm>, <depth_mm>, <clear_height_mm>) | ...
#   arch_wall_s    = box(<width_mm>, <wall_thickness_mm>, <clear_height_mm>) | ...
#   arch_wall_w    = box(<wall_thickness_mm>, <depth_mm>, <clear_height_mm>) | ...
#   arch_ceiling   = box(<width_mm>, <depth_mm>, <slab_thickness_mm>) | ...
#   arch_soffit_01 = box(<width_mm>, <depth_mm>, <drop_mm>) | ...
# Openings (open_*):
#   open_door_01   = box(<opening_width_mm>, <opening_depth_mm>, <opening_height_mm>) | ...
# Milestone 2 furniture placeholders (furn_*):
#   furn_<item>    = box(<width_mm>, <depth_mm>, <height_mm>) | ...
```

Export note: evaluate with `--strict --critique --scene` so every named part is written to the GLB; without `--scene` only the last-modified part exports.

```bash
sculta eval --strict --critique \
  --out exports/blender/<floor>-<room>.glb \
  --render exports/previews/<floor>-<room>.png \
  --scene models/<floor>/<room>/<room>.sculta
sculta inspect exports/blender/<floor>-<room>.glb
```
