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
| category | Domain / environment the asset belongs to | `flora`, `aqua`, `rock`, `decor` |
| type     | Kind of object inside the category | `bush`, `minitree`, `tree`, `reed`, `box`, `cart`, `stone` |
| size     | Relative size **within the type** | `small`, `medium`, `large` |
| file     | `<type><n>.schem`, sequential from 1 | `bush1.schem`, `reed2.schem` |

Categories:

- `flora` — land plants (bushes, trees).
- `aqua` — everything water: water plants (reeds) and water bodies
  (rivers, lakes). Water is an environment, so it is a category of its
  own, not a subfolder of `flora`.
- `rock` — stones, boulders, cliffs.
- `decor` — man-made decorations: boxes, carts, furniture, lamps.

Current tree:

```
aqua/
  reed/
    small/    reed1..reed3
    medium/   reed1
decor/
  box/
    small/    box1..box3
    medium/   box1..box3
    large/    box1
  cart/
    small/    cart1..cart5
    large/    cart1..cart6
flora/
  bush/
    small/    bush1..bush4
    medium/   bush1..bush3
  minitree/
    small/    minitree1..minitree4
    medium/   minitree1..minitree2
  tree/                    (reserved for real, large trees)
rock/
  stone/
    small/    stone1..stone7
```

## Growth forms (flora)

Three distinct forms, each with its own `small` / `medium` / `large` scale:

- `bush` — shrub, no trunk, just leaves (5–8 blocks tall).
- `minitree` — small tree between bush and tree: fence trunk, small canopy
  (10–20 blocks tall). Formerly `tree/` before real trees existed.
- `tree` — real, large tree with a log trunk. Not in the repo yet; create
  `flora/tree/<size>/` when the first real tree appears.

Size is relative to the type: a `medium` bush is not the same absolute size
as a `medium` tree.

## Naming rules

- All lowercase, no separators, no typos (`little`, not `littl`; `tree`, not `tee`).
- English words only — no transliterated names (`reed`, not `kamishi`).
- Size scale is `small` / `medium` / `large`. Create a size folder only when
  the first asset of that size appears.
- File names repeat the type (`flora/bush/small/bush1.schem`) so a file is
  recognisable without its folder. Numbering restarts in every folder.
- No `pack`, `big`, `norm`, `little`, version numbers, or other prefixes in
  names — the folder already says it.

## Where new assets go

- Bushes: `flora/bush/<size>/`.
- Small trees (between bush and tree): `flora/minitree/<size>/`.
- Real, large trees: `flora/tree/<size>/` (create `flora/tree/` when the
  first real tree appears).
- Other land plants (grass, flowers): `flora/<type>/<size>/`.
- Water plants (reeds, lily pads, kelp): `aqua/<type>/<size>/`
  (today: `aqua/reed/<size>/`).
- Water bodies (rivers, lakes, ponds): `aqua/<type>/<size>/` — create the
  type folder when the first water body appears.
- Stones, boulders, cliffs: `rock/<type>/<size>/`
  (today: `rock/stone/small/`).
- Man-made decorations: `decor/<type>/<size>/`
  (today: `decor/box/<size>/`, `decor/cart/<size>/`).

## manifest.json

Registry of every `.schem` in the repo: `path`, `url` (raw GitHub URL on
`main`), and `hash` (MD5 of the file). When adding, moving, or renaming a
schematic, update the entry and bump `version` (`YYYY-MM-DD-N`).
