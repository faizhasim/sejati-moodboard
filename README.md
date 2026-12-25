# Sejati Moodboard

Sculta 3D architectural blockout of the Sejati Moodboard spaces, handed off to Blender for Cycles lighting and furniture styling.

**Current status:** bootstrap scaffold ready. Milestone 1 (Sculta 3D architectural blockout) and Milestone 2 (Blender Cycles lighting and furniture swap) are pending. No design PDFs have been ingested and no dimensions have been extracted yet.

## Milestones

| Milestone | Scope | Output |
| --- | --- | --- |
| **M1 — Sculta 3D architectural blockout** | Read designer PDFs, record assumptions and room specs, model permanent architecture (`arch_*`) and openings (`open_*`) plus replaceable furniture placeholders (`furn_*`) in Sculta. | `models/<floor>/<room>/*.sculta`, `exports/blender/<floor>-<room>.glb`, `exports/previews/<floor>-<room>.png` |
| **M2 — Blender Cycles lighting and furniture swap** | Import M1 scene GLBs into Blender, set up Cycles lighting/cameras, swap `furn_*` placeholders for real assets, render final stills. | Blender scene, final renders (see `docs/BLENDER_HANDOFF.md`) |

## Repository layout

```text
sejati-moodboard/
├── inputs/                  # Supplied designer PDFs, floorplans, placement photos (read-only, Git LFS)
├── docs/
│   ├── ASSUMPTIONS.md       # Inferred dimensions, ceiling drops, open questions
│   ├── ROOM_SPECS.md        # Room schedules, dimension tables, per-room spec template
│   └── BLENDER_HANDOFF.md   # M1 -> M2 import, lighting, furniture-swap template
├── specs/                   # Machine-readable room specs: specs/<floor>-<room>.yaml|json
├── models/                  # Sculta scripts: models/<floor>/<room>/*.sculta
├── exports/
│   ├── previews/            # Rendered previews: exports/previews/<floor>-<room>.png
│   └── blender/             # Scene GLBs for Blender: exports/blender/<floor>-<room>.glb
├── mise.toml                # Pinned toolchain and tasks
├── .mcp.json                # Sculta MCP server configuration
├── .gitattributes           # Git LFS rules for inputs/** and exports/**
├── .gitignore               # Ignored temp renders and caches
└── README.md
```

## Pinned toolchain

| Tool | Version | Source / notes |
| --- | --- | --- |
| `git-lfs` | `3.8.1` | Per-repo LFS hooks via `git lfs install`; remote must support Git LFS. |
| `sculta` | `0.5.1` | Native binary via mise GitHub backend: `github:wrong-nebula/sculta`. Provides `sculta` and `sculta-mcp`. |
| Node.js | Not required | Native Sculta is the default path; no Node dependency for the scaffold. |

Official Sculta source: <https://github.com/wrong-nebula/sculta>

**Host note (this workstation):** git-lfs `3.8.1` is already installed at host level through Nix (`/Users/faizhasim/.nix-profile/bin/git-lfs`), and its global filter config uses absolute Nix store paths. Running global `git lfs install` warns and exits 2 because of those paths; do not force-reset the global config. Use per-repo `git lfs install --local` (performed by `mise run setup`), which writes local filter settings for this repository. On other hosts, run `git lfs install` (or `git lfs install --local`).

## Quickstart

For this checkout:

```bash
mise trust
mise install        # installs native sculta 0.5.1, sculta-mcp, and git-lfs 3.8.1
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

# Evaluate strict, export scene GLB, render preview
sculta eval --strict --critique \
  --out exports/blender/<floor>-<room>.glb \
  --render exports/previews/<floor>-<room>.png \
  --scene models/<floor>/<room>/<file>.sculta

# Inspect exported GLB dimensions / parts
sculta inspect exports/blender/<floor>-<room>.glb

# Vector preview
sculta draw --out exports/previews/<floor>-<room>.svg models/<floor>/<room>/<file>.sculta
```

**Strict mode is mandatory.** Never pass `--no-strict` to dodge an invariant failure. Exit code `3` means a strict invariant failed and the transaction rolled back: fix the model, do not bypass the check.

**`--scene` export behavior:** with `--scene`, all named parts of the scene are exported into the GLB; without it, only the last-modified part is exported. Always use `--scene` for room exports destined for Blender.

Before modeling a new room, run `sculta spec --topic scene` and `sculta spec --topic stdlib` (or `mise run sculta:spec` for the base spec) to confirm the available primitives and scene semantics for v0.5.1.

## MCP configuration

`.mcp.json` launches `sculta-mcp` through mise with the repo root pinned:

```text
mise -q -C /Users/faizhasim/dev/github/faizhasim/sejati-moodboard exec -- sculta-mcp --root /Users/faizhasim/dev/github/faizhasim/sejati-moodboard
```

It exposes four stdio tools: `eval`, `inspect`, `tx`, `export`. After changing `.mcp.json`, restart the MCP client so the new server process is picked up.

If the repo moves, update both absolute paths (the `-C` argument and `--root`) in `.mcp.json`.

**Alternate (non-default):** harnesses that do not launch mise may use the npm package:

```bash
npx -y -p sculta-3d@0.5.1 sculta-mcp --root /Users/faizhasim/dev/github/faizhasim/sejati-moodboard
```

Native Sculta via mise is the default; use npx only where mise cannot be launched.

## Conventions

- **Units:** millimetres. Every Sculta model script starts with `units("mm")` — Sculta's default is metres, so this declaration is mandatory for architectural models. All room/spec dimensions are in millimetres unless a column states otherwise.
- **Axes:** right-handed Z-up. X = width/east, Y = depth/north, Z = up. Room scripts use local origin `(0, 0, 0)` at finished floor level (FFL) with a documented reference corner; world/floor offsets live in `specs/` and `docs/ROOM_SPECS.md`.
- **Exports:** Sculta `.glb` export writes metres and converts Z-up to glTF Y-up; Blender's glTF importer converts back to Z-up. Verify scale and dimensions after every import. Export scene GLBs with `--scene` to `exports/blender/`; previews go to `exports/previews/`.
- **Naming:** `snake_case`. `arch_*` = permanent architecture (floors, walls, ceilings, soffits, columns, built-ins); `open_*` = doors, windows, openings; `furn_*` = Milestone 2 replaceable furniture placeholders.
- **Paths:** specs `specs/<floor>-<room>.yaml|json`; scripts `models/<floor>/<room>/*.sculta`; GLBs `exports/blender/<floor>-<room>.glb`; previews `exports/previews/<floor>-<room>.png`.
- **Inputs:** `inputs/` is read-only supplied source material. Never modify or overwrite designer PDFs, floorplans, or placement photos; write specs, models, previews, and exports to their designated directories.
- **LFS:** heavy binaries under `inputs/**` and `exports/**` are tracked with Git LFS (`.gitattributes`). Never commit temp renders or build caches.

## Workflow

1. Read design PDFs in `inputs/` and record every assumption or unknown in `docs/ASSUMPTIONS.md`.
2. Fill room dimensions and openings in `docs/ROOM_SPECS.md` and the matching `specs/<floor>-<room>.yaml|json`.
3. Model the room in Sculta (`units("mm")`, `arch_*`/`open_*`/`furn_*` naming).
4. Run strict eval with `--critique`, `--scene` GLB export, and preview render.
5. Verify dimensions with `sculta inspect` and the room checklist.
6. Export GLB to `exports/blender/` and preview to `exports/previews/`.
7. Complete the M1 checklist and manifest in `docs/BLENDER_HANDOFF.md` before Milestone 2 begins.

## Documentation

- [`docs/ASSUMPTIONS.md`](docs/ASSUMPTIONS.md) — assumed dimensions, ceiling drops, open questions, sign-off log.
- [`docs/ROOM_SPECS.md`](docs/ROOM_SPECS.md) — schedules and per-room specification template.
- [`docs/BLENDER_HANDOFF.md`](docs/BLENDER_HANDOFF.md) — Milestone 2 import, Cycles lighting, camera and furniture-swap template.
