# Sejati Moodboard

Sculta 3D architectural blockout of the Sejati Moodboard spaces, handed off to Blender for Cycles lighting and furniture styling.

**Current status:** **Milestone 1 (Sculta 3D architectural blockout) complete — R2/R2.1/R2.2/R2.3 corrected 2026-12-26.** The prior M1 plan layout was rejected because it did not match the designer drawings; all three floors were rebuilt from the drawings as revision `R2 corrected against designer drawings 2026-12-26` (R2.1: removed the L3 TV; matched the master partition and furniture to the drawing; R2.2: omitted L1 Bedroom-1 prayer mats; R2.3: matched first-floor bedroom beds/study table to plan p.4). Stairs are skipped by user decision (stair rooms are floor/ceiling zones only — no stair flights, treads, handrails or landings). The three whole-floor scenes (`l1-ground-floor`, `l2-first-floor`, `l3-second-floor`) are modelled, strictly verified, exported and previewed: **31 rooms** (L1 8, L2 12, L3 11), **44 furniture placeholders**, **86 light anchors** and **380 parts** (L1 133, L2 147, L3 100). Each floor has a machine-readable spec (`specs/l*.json`), Sculta model, scene GLB (`exports/blender/<floor>.glb`) and three PNG previews (`exports/previews/`: primary iso, clean architectural plan section, eye). QA and the Blender handoff are written in [`docs/BLENDER_HANDOFF.md`](docs/BLENDER_HANDOFF.md) (manifest, replacement map, light-anchor schedule). **Milestone 2 (Blender Cycles lighting and furniture swap) is pending**; designer confirmations remain open in [`docs/ASSUMPTIONS.md`](docs/ASSUMPTIONS.md).

## Milestones

| Milestone | Scope | Output |
| --- | --- | --- |
| **M1 — Sculta 3D architectural blockout** | Read designer PDFs, record assumptions and room specs, model permanent architecture (`arch_*`) and openings (`open_*`) plus replaceable furniture placeholders (`furn_*`) in Sculta. Stairs omitted per user decision; R2 rebuilt from designer drawings. | `models/<floor>/<floor>/<floor>.sculta`, `exports/blender/<floor>-<floor>.glb`, `exports/previews/<floor>-<floor>*.png` (`l1-ground-floor`, `l2-first-floor`, `l3-second-floor`) |
| **M2 — Blender Cycles lighting and furniture swap** | Import M1 scene GLBs into Blender, set up Cycles lighting/cameras, swap `furn_*` placeholders for real assets, render final stills. | Blender scene, final renders (see `docs/BLENDER_HANDOFF.md`) |

## Repository layout

```text
sejati-moodboard/
├── inputs/                  # Supplied designer PDFs, floorplans, placement photos (read-only, Git LFS)
├── docs/
│   ├── ASSUMPTIONS.md       # Inferred dimensions, ceiling drops, open questions
│   ├── ROOM_SPECS.md        # Room schedules, dimension tables, per-room spec template
│   └── BLENDER_HANDOFF.md   # M1 -> M2 import, lighting, furniture-swap handoff
├── specs/                   # Machine-readable floor specs: specs/l1-ground-floor.json, l2-first-floor.json, l3-second-floor.json
├── models/                  # Sculta floor scripts: models/<floor>/<floor>/<floor>.sculta
├── exports/
│   ├── previews/            # Floor previews: exports/previews/<floor>.png (+ -plan.png, -eye.png)
│   └── blender/             # Floor scene GLBs: exports/blender/<floor>.glb
├── mise.toml                # mise toolchain (latest) and tasks
├── mise.lock                # Locked tool versions, URLs, and checksums
├── renovate.json            # Renovate config extending config:best-practices
├── .mcp.json                # Sculta MCP server configuration
├── .gitattributes           # Git LFS rules for inputs/** and exports/**
├── .gitignore               # Ignored temp renders and caches
└── README.md
```

## Toolchain

| Tool | Version | Source / notes |
| --- | --- | --- |
| `git-lfs` | `latest` | Managed by mise; per-repo LFS hooks via `git lfs install --local`; remote must support Git LFS. |
| `sculta` | `latest` | Native binary via mise GitHub backend: `github:wrong-nebula/sculta`. Provides `sculta` and `sculta-mcp`. |
| Node.js | Not required | Native Sculta is the default path; no Node dependency for the scaffold. |

Official Sculta source: <https://github.com/wrong-nebula/sculta>

`mise.toml` tracks `latest` for its tools, and `mise.lock` pins the resolved versions, URLs, and checksums across supported platforms. Run `mise lock --bump` to refresh the lockfile manually. `renovate.json` extends Renovate's `config:best-practices` preset (recommended config plus digest pinning, config migration, abandonment checks, npm release-age protection, and weekly lockfile maintenance); Renovate's mise manager updates fuzzy `latest` selectors through `mise.lock`, and other pinned dependencies added later stay managed.

**Nix host note:** If git-lfs comes from Nix and the global Git config uses absolute Nix store filter paths, global `git lfs install` warns and exits 2; do not force-reset the global config. Use per-repo `git lfs install --local` (performed by `mise run setup`), which writes local filter settings for this repository. On other hosts, run `git lfs install` (or `git lfs install --local`).

## Quickstart

For this checkout:

```bash
mise trust
mise install        # installs native sculta, sculta-mcp, and git-lfs
mise run setup      # git lfs install --local + full check (or run the two steps below)
# git lfs install --local && mise run check
```

For a fresh clone:

```bash
git clone <repo-url> sejati-moodboard
cd sejati-moodboard
mise trust
mise install
git lfs install --local
git lfs pull         # fetch LFS-tracked PDFs and exports
mise run check
```

The remote MUST support Git LFS; without it, `inputs/**` and `exports/**` arrive as pointer files. Use `git lfs pull` after cloning on any host, including this one if assets were fetched before LFS was enabled.

## mise tasks

| Task | What it does |
| --- | --- |
| `mise run setup` | Enables per-repo Git LFS hooks (`git lfs install --local`) and runs the full check (`lfs:check` + `sculta:check`). |
| `mise run lfs:check` | Verifies Git LFS is installed and filters/patterns are active for the repo. |
| `mise run sculta:check` | Strict CLI check (`sculta --version` / strict smoke) and MCP smoke test. |
| `mise run sculta:spec` | Prints the base Sculta specification (`sculta spec`). Use `sculta spec --topic scene` or `--topic stdlib` for topic references. |
| `mise run check` | Runs `lfs:check` and `sculta:check`. |

## Sculta CLI usage

```bash
# Reference for the language, stdlib, and scene/export model
sculta spec
sculta spec --topic scene
sculta spec --topic stdlib

# Evaluate strict, export scene GLB, render preview (example: L1 ground floor)
sculta eval --strict --critique \
  --out exports/blender/l1-ground-floor.glb \
  --render exports/previews/l1-ground-floor.png \
  --scene models/l1/ground-floor/ground-floor.sculta

# Clean architectural plan section preview (1500 x 1500)
sculta render --scene --view top --mode section --size 1500 \
  --out exports/previews/l1-ground-floor-plan.png \
  models/l1/ground-floor/ground-floor.sculta

# Inspect exported GLB dimensions / parts
sculta inspect exports/blender/l1-ground-floor.glb

# Vector preview
sculta draw --out exports/previews/l1-ground-floor.svg models/l1/ground-floor/ground-floor.sculta
```

**Strict mode is mandatory.** Never pass `--no-strict` to dodge an invariant failure. Exit code `3` means a strict invariant failed and the transaction rolled back: fix the model, do not bypass the check.

**`--scene` export behavior:** with `--scene`, all named parts of the scene are exported into the GLB; without it, only the last-modified part is exported. Always use `--scene` for room exports destined for Blender.

Before modeling a new room, run `sculta spec --topic scene` and `sculta spec --topic stdlib` (or `mise run sculta:spec` for the base spec) to confirm the available primitives and scene semantics for the installed Sculta release.

## MCP configuration

`.mcp.json` launches `sculta-mcp` through mise from the project root:

```text
mise -q exec -- sculta-mcp
```

`mise.toml` sets `SCULTA_MCP_ROOT = "{{ config_root }}"`, confining Sculta file access to the repository root without any machine-specific path. MCP clients should launch `.mcp.json` with the repository as the working directory; if a client cannot do that, invoke `mise -C <repo> exec -- sculta-mcp` or set `SCULTA_MCP_ROOT` explicitly.

It exposes four stdio tools: `eval`, `inspect`, `tx`, `export`. After changing `.mcp.json`, restart the MCP client so the new server process is picked up.

**Alternate (non-default):** harnesses that do not launch mise may use the npm package from the repository root:

```bash
npx -y -p sculta-3d sculta-mcp --root "$PWD"
```

Native Sculta via mise is the default; use npx only where mise cannot be launched.

## Conventions

- **Units:** millimetres. Every Sculta model script starts with `units("mm")` — Sculta's default is metres, so this declaration is mandatory for architectural models. All room/spec dimensions are in millimetres unless a column states otherwise.
- **Axes:** right-handed Z-up. X = width/east, Y = depth/north, Z = up. Room scripts use local origin `(0, 0, 0)` at finished floor level (FFL) with a documented reference corner; world/floor offsets live in `specs/` and `docs/ROOM_SPECS.md`.
- **Exports:** Sculta `.glb` export writes metres and converts Z-up to glTF Y-up; Blender's glTF importer converts back to Z-up. Verify scale and dimensions after every import. Export scene GLBs with `--scene` to `exports/blender/`; previews go to `exports/previews/`.
- **Naming:** `snake_case`. `arch_*` = permanent architecture (floors, walls, ceilings, soffits, columns, built-ins); `open_*` = doors, windows, openings; `furn_*` = Milestone 2 replaceable furniture placeholders.
- **Paths:** specs are one JSON file per floor `specs/l1-ground-floor.json`, `specs/l2-first-floor.json`, `specs/l3-second-floor.json`; scripts `models/l1/ground-floor/ground-floor.sculta`, `models/l2/first-floor/first-floor.sculta`, `models/l3/second-floor/second-floor.sculta`; GLBs `exports/blender/l1-ground-floor.glb`, `exports/blender/l2-first-floor.glb`, `exports/blender/l3-second-floor.glb`; previews `exports/previews/<floor>.png` plus `<floor>-plan.png` and `<floor>-eye.png` (clean plan previews omit tall joinery/furniture above the section cut).
- **Inputs:** `inputs/` is read-only supplied source material. Never modify or overwrite designer PDFs, floorplans, or placement photos; write specs, models, previews, and exports to their designated directories.
- **LFS:** heavy binaries under `inputs/**` and `exports/**` are tracked with Git LFS (`.gitattributes`). Never commit temp renders or build caches.

## Workflow

1. Read design PDFs in `inputs/` and record every assumption or unknown in `docs/ASSUMPTIONS.md`.
2. Fill room dimensions and openings in `docs/ROOM_SPECS.md` and the matching floor spec `specs/l*.json` (currently revision R2 corrected against designer drawings 2026-12-26).
3. Model the floor in Sculta (`units("mm")`, `arch_*`/`open_*`/`furn_*` naming).
4. Run strict eval with `--critique`, `--scene` GLB export, and preview render.
5. Verify dimensions with `sculta inspect` and the room checklist.
6. Export GLB to `exports/blender/` and preview to `exports/previews/`.
7. Complete the M1 checklist and manifest in `docs/BLENDER_HANDOFF.md` before Milestone 2 begins.

## Documentation

- [`docs/ASSUMPTIONS.md`](docs/ASSUMPTIONS.md) — assumed dimensions, ceiling drops, open questions, sign-off log.
- [`docs/ROOM_SPECS.md`](docs/ROOM_SPECS.md) — schedules and per-room specification template.
- [`docs/BLENDER_HANDOFF.md`](docs/BLENDER_HANDOFF.md) — Milestone 2 handoff: export manifest, replacement map, light-anchor schedule, cameras and Cycles setup.
