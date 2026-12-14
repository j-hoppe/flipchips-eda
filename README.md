<!-- (C) 2026 Joerg Hoppe, written with AI assistance (GitHub Copilot, Claude Fable 5).
     License: see LICENSE in the flipchips-eda root (CC BY 4.0). Created 2026-11-01. -->

# database/ — the flipchips database

**The DEC flipchip module database**: one leaf per module,
`<series>/<module>[/<revision>]` below this directory, e.g. `M/M113/M113B`.
Multiple applications and resource scanners read from and write into the
leafs. Vocabulary, tree layout, revision rule, toc.csv spec:
[doc.md](doc.md) (single source of truth). The repo around this
directory (`..`) holds the helpers and own work — see [../README.md](../README.md).

- [populate.md](populate.md) — agent prompt: scan the external sources, fill the leafs
- `A/ B/ G/ H/ K/ M/ R/ S/ W/ X/ Y/` — series dirs, one per series letter, below each one dir per module type

## Public repository

This directory is the public Git repository
[j-hoppe/flipchips-eda](https://github.com/j-hoppe/flipchips-eda), split
2026-12-14 out of the private working repo `j-hoppe/flipchips` (which now
ignores `database/`). It lives as a *nested* repo inside that private working
tree, so relative links to `../` (tools, catalog, inventory,
`../../flipchiptester/…`) point into the private tree and do not resolve on
GitHub; they are kept because they work on the maintainer's disk. Tracked
here is own work only (allowlist [.gitignore](.gitignore)): per-leaf
`toc.csv`, module `*.yaml`, generated `model/`, `*.fctest` and
`*.coverage.txt`, and the KiCad schematic projects. Third-party material
referenced in the `toc.csv` files (DEC prints, photos, `*.TST` vectors,
Eagle projects) is **not** distributed here — [populate.md](populate.md)
lists the sources.

**License**: [CC BY 4.0](LICENSE) for the content of this repository,
Copyright (C) 2026 Joerg Hoppe, written with AI assistance (GitHub Copilot).
Provenance: the KiCad schematics are machine conversions (flipchiptester
`eagle2kicad`) of Vince Slyngstad's Eagle projects at so-much-stuff.com,
which in turn redraw the DEC prints; Verilog models and `*.fctest` vectors
are generated from those schematics and verified on real modules.

## Rules (details in [doc.md](doc.md))

- Every directory carries a `toc.csv`. Every tool that modifies content MUST
  update the toc entry in the same step.
- Type-level resources (docs, photos, vectors) live in `<series>/<module>/`;
  ALL CAD sources and models live in revision leafs — `<module><LETTER>/`
  (etch revision) or `<module>norev/` (etch revision unknown); Slyngstad
  "X" rebuild variants stay cache-only (revision rule 2026-11-16,
  decision 013).
- A module leaf is created when its first resource is scanned — no empty leafs.
- Python tools access the tree only through `../tools/flipchips_db.py`
  (`DATABASE`, `series_dir()`, `leaf()`, `register_leaf()`).

## Consumers

- Verilog model generation from Eagle/KiCad netlists + 74xx component DB
  (`flipchiptester/module_models/tools`), writing `model/` into the leafs.
- Module test generation from Verilog models, writing `*.fctest` into the leafs.
- Flipchip tester (RPi 4 `flipchiptestgen`): `~/flipchips` = symlink onto the DB
  copy synced by flipchiptester's `tester/rpi/flipchiptestgen/bootstrap/fct_sync.py` (same layout,
  text artifacts only — details in [doc.md](doc.md) § Consumers).
