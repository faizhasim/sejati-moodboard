# Milestone 2 Blender Handoff

Workflow bridge from **M1 (Sculta 3D architectural blockout)** to **M2 (Blender Cycles lighting and furniture swap)**. All values below are `TBD` placeholders to be filled as rooms pass M1 verification.

## Pre-handoff M1 checklist

Before starting Milestone 2 for a room:

- [ ] Room spec complete in `docs/ROOM_SPECS.md` and `specs/<floor>-<room>.yaml|json`; no unexplained `TBD`.
- [ ] Assumptions resolved or logged in `docs/ASSUMPTIONS.md`; no `Blocked` rows for this room.
- [ ] `sculta eval --strict --critique` passes (exit 0; never `--no-strict`); critique shows `WT=ok NM=0 B=0`.
- [ ] Scene GLB exported with `--scene` to `exports/blender/<floor>-<room>.glb`; dimensions verified with `sculta inspect`.
- [ ] Preview rendered to `exports/previews/<floor>-<room>.png`.
- [ ] Manifest row below filled (parts count, bounds, units, timestamps).

## Export manifest

| Floor | Room | Sculta script | GLB | Scene unit | Parts count | Bounds (X × Y × Z) | Preview | Exported at | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `models/<floor>/<room>/*.sculta` | `exports/blender/<floor>-<room>.glb` | `TBD` | `TBD` | `TBD` | `exports/previews/<floor>-<room>.png` | `TBD` | `TBD` |

## Import, axes & units

- Sculta scripts declare `units("mm")`; Sculta `.glb` export writes metres and converts Z-up to glTF Y-up; Blender's glTF importer converts back to Z-up. Verify import scale and overall dimensions against the manifest bounds after every import — do not assume.
- Keep object naming intact: `arch_*` permanent architecture, `open_*` doors/windows/openings, `furn_*` replaceable placeholders.
- Isolate `furn_*` objects into a swap collection per room so placeholders can be hidden/replaced without touching architecture.
- Sculta preview materials are for blockout readability only; do not rely on them for the final look. Author Cycles materials in Blender.

## Blender setup checklist

- [ ] Record Blender version: `TBD`.
- [ ] Scene units: Metric; unit scale and length unit recorded (`TBD`).
- [ ] Collections per floor and per room; `furn_swap_<room>` collections created.
- [ ] Orphan data purged after imports (unused materials/meshes).
- [ ] Object naming verified (`arch_*`, `open_*`, `furn_*`); no duplicate `.001` suffixes on tracked objects.
- [ ] Cycles engine/device configured; record: version `TBD`, device `TBD` (CPU/GPU), samples `TBD`, denoise `TBD` (on/off + denoiser), color management: view transform `TBD`, look `TBD`, exposure `TBD`.
- [ ] World settings recorded: HDRI/sky source `TBD`, strength `TBD`, colour `TBD`.

### World & light list

| Type (sun/area/portal/world) | Name | Location (x, y, z) | Temperature (K) / Power (W) | Purpose | Status |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

### Camera list

| Camera name | Room / view | Lens (mm) / Ortho scale | Height (mm) | Target (x, y, z) | Status |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

### Furniture swap list

| Placeholder (`furn_*`) | Replacement asset | Source / license | Dimensions W × D × H (mm) | Notes | Status |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

### Render output presets

| Preset | Resolution | Samples | Denoise | Format | Output path | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Preview | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |
| Final | `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

## M2 acceptance checklist

- [ ] All rooms imported at verified scale/dimensions; naming preserved.
- [ ] `furn_*` placeholders swapped; swap collections documented above with source/license.
- [ ] Final Cycles lighting and world match the lighting list; camera list implemented.
- [ ] Materials authored in Blender (no reliance on Sculta blockout preview materials).
- [ ] Each camera rendered at the final preset; renders reviewed against design PDFs.
- [ ] Scene and final renders saved; any binary artifacts outside the existing LFS patterns are added to `.gitattributes` first.

## Open issues & sign-off

| ID | Issue | Room / asset | Impact | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` | `TBD` | `Open` |

| Date | Milestone | Signed off by | Notes |
| --- | --- | --- | --- |
| `TBD` | `TBD` | `TBD` | `TBD` |
