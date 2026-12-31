# schematics

`.schem` assets used by patterns. Paths are part of the API: pattern code
references schematics by their full path, so renaming a file or folder is a
breaking change — update `manifest.json` and every pattern that uses it.

## Layout

```
<category>/<type>/<size>/<name><n>.schem
```

| Level    | Meaning | Examples |
|----------|---------|----------|
| category | Domain: what the asset is | `flora`, `rock`, `water` |
| type     | Kind of object inside the category | `bush`, `tree`, `stone` |
| size     | Relative size **within the type** | `small`, `medium`, `large` |
| file     | `<type><n>.schem`, sequential from 1 | `bush1.schem`, `tree2.schem` |

Current tree:

```
flora/
  bush/
    small/    bush1..bush4   (was bushpack/)
    medium/   bush1..bush3   (was bushpackbig/)
  tree/
    small/    tree1..tree4   (was littletee3/)
    medium/   tree1..tree2   (was littletree2big/)
rock/
  small/      stone1..stone7 (was littlestone/ + littlestone/normstone/)
```

## Naming rules

- All lowercase, no separators, no typos (`little`, not `littl`; `tree`, not `tee`).
- Size scale is `small` / `medium` / `large`. It is relative to the type:
  a `medium` bush is not the same absolute size as a `medium` tree.
  Create the `large` folder only when the first large asset appears.
- File names repeat the type (`flora/bush/small/bush1.schem`) so a file is
  recognisable without its folder. Numbering restarts in every folder.
- No `pack`, `big`, `norm`, version numbers, or other prefixes in names —
  the folder already says it.

## Where new assets go

- Land plants (bushes, trees, grass, flowers): `flora/<type>/<size>/`.
- Water plants (reeds, lily pads, kelp, algae): `flora/aquatic/<size>/`
  (create `flora/aquatic/` when the first water plant appears).
- Rivers, lakes, ponds and other water bodies: `water/` (create it when the
  first water body appears). Water bodies are terrain, not flora, so they
  do not live under `flora/`.
- Stones, boulders, cliffs: `rock/<type>/<size>/`
  (today: `rock/stone/small/`).

## manifest.json

Registry of every `.schem` in the repo: `path`, `url` (raw GitHub URL on
`main`), and `hash` (MD5 of the file). When adding, moving, or renaming a
schematic, update the entry and bump `version` (`YYYY-MM-DD-N`).
