<!-- (C) 2026 Joerg Hoppe, written with AI assistance (GitHub Copilot, Claude Fable 5).
     License: see LICENSE in the flipchips-eda root (CC BY 4.0). Created 2026-11-01. -->

# flipchips database — structure and rules

Single source of truth for the database layout. [../README.md](../README.md)
(repo) and [README.md](README.md) (database) only link here.

## Purpose

File-tree database of DEC flipchip module resources. Multiple
applications/resource scanners operate on the tree: they get their input from
the module leafs and write their results there.

Supersedes `flipchiptester/module_models/`: its content will be regenerated
here by the same algorithms; `module_models/` becomes obsolete. The
flipchiptester project then uses this database.

## Vocabulary

- **flipchips** — this repository / workspace root (`d:\retrocmp\dec\flipchips`):
  the database plus its helpers and own work.
- **the flipchips database**, short **the DB** — the module data proper:
  `database/` (decided 2026-11-01; before, the series dirs sat at the repo
  root). Module resources consumed by the tester export and model generator
  are below `database/`; the separate catalog is an overview.
- **module leaf** (or *DB leaf*) — `database/<series>/<module>[/<revision>]`
  (path token renamed 2026-11-12 from `<group>` — *series* is the glossary
  term for the letter family; layout unchanged).
- **module catalog** — overview of module properties, resources,
  availability and usage in `catalog/`, separate from the DB; specification in
  [../catalog/doc.md](../catalog/doc.md).
- Everything else at the root is **not** the DB: `catalog/`, `tools/`, `cache/` (helpers,
  regenerable), `schematic-jh/`, `inventory/` (own work, primary, not
  regenerable), docs.

## Tree layout

```
<root>                          d:\retrocmp\dec\flipchips  (the "flipchips" repo)
├── README.md                   repo forwarder
├── database/                   THE DATABASE: one leaf per module
│   ├── README.md, doc.md,      database index; this spec (layout + rules of the
│   │   populate.md             whole repo); agent prompt for filling the leafs
│   └── <series>/               one letter: A, B, G, H, K, M, R, S, W, X, Y, ...
│       └── <module>/           e.g. M113 — the TYPE (umbrella); CAD-free
│           ├── (type-level resources)  docs/photos/vectors valid for the
│           │                   type, or whose revision is not determinable
│           ├── <revision>/     e.g. M113B — one etch revision; ALL CAD
│           │                   sources + generated models live in these
│           └── <module>norev/  pseudo-revision: CAD whose etch revision is
│                               unknown (e.g. so-much-stuff working drawings)
├── cache/                      downloaded + preprocessed sources (reproducible)
├── catalog/                    module catalog (overview, not the DB)
├── tools/                      helper scripts (flipchips_db.py = the only place
│                               that knows the layout; populate_*.py)
├── schematic-jh/               own hand-edited KiCad module redraws (J. Hoppe), one
│                               project per module/rev (m113c, m228a, …) + Eagle
│                               originals in *.eagle/; moved 2026-11-01 from
│                               flipchiptester/mirrors/jh — primary, not regenerable
└── inventory/                  physical inventory originals + normalized snapshots
    └── flipchipshop/           local source material: v. Damman photo set
                                (fotos.clipped) + Access DB flipchips.mdb; moved
                                2026-11-01 from <root>/flipchipshop
```

The catalog's normalized inventory interface is owned by
[catalog/doc.md](../catalog/doc.md#32-inventories); it does not prescribe
the formats of original specimen lists.

### Revision rule

(Reworked 2026-11-16, decision
[013](../../flipchiptester/organization/decisions/013-db-revision-leaf-structure.md);
before, rev-less CAD sat in the module leaf.)

- Revision letters are **etch revisions** (what is etched into the board's
  copper). **"No revision" is NOT "revision A"**: for many modules no A is
  documented (M113's known etches are B, C, D), and an unlettered source
  usually means the etch revision could not be determined.
- The **module leaf** holds only **type-level resources**: datasheets, DEC
  schematic scans, manual pages, photos without determinable revision,
  rev-less `*.tst`/`*.fctest`, and the type summary `<module>.yaml`. It
  never contains `eagle/`, `kicad/` or `model/`.
- **All CAD sources and generated models** live in **revision leafs**
  `<module><LETTER>/` (uppercase etch letter, e.g. `M113B/`).
- CAD of **unknown etch revision** goes to the **pseudo-revision leaf
  `<module>norev/`** (lowercase suffix — cannot collide with a real etch
  letter). Models generated from it follow the leafname rule
  (`M113norev/model/M113norev.v`).
- Slyngstad **"X" variants** (modern rebuilds with currently available
  parts, not DEC revisions) are **never populated** — cache-only.

### Module creation rule

A module leaf is created if and only if at least one resource was scanned for
it. Never pre-create empty leafs.

## Leaf content

Expected resource types in a module (or revision) directory:

| Resource                    | Convention                               |
|-----------------------------|------------------------------------------|
| PCB photos                  | `flipchipshop-*`, name carries front/back code |
| DEC schematic scans         | `dec-schematic-*.pdf`                    |
| DEC manual pages            | `manual-*.pdf`                           |
| Eagle schematics            | `eagle/` subdir of a **revision leaf** (mirrored per revision, incl. any upstream `.v` files) |
| KiCad schematics            | `kicad/` subdir of a **revision leaf**   |
| Verilog model               | `model/<leafname>.v` in a **revision leaf** |
| Model manifest (YAML)       | `model/<leafname>.yaml`, next to its `.v` — the revision's **naming authority** (flipchiptester decision 017, 2026-11-18): `fingers:`, `nets:` (every net → pads, finger, label, tied/oc/pullup), `parts:`, `source_sha256` of the schematic; schema in flipchiptester `module_models/doc.md` § Manifest schema. Type summary `<module>.yaml` directly in the module leaf |
| Spice model (later)         | `model/<leafname>.cir`                   |
| Stearns tester vectors      | `*.tst`                                  |
| FCTEST tester files         | `*.fctest` — format 3 (JSON, flipchiptester `module_tests/format/format3.md`; the line-oriented v1 only until the tool migration, workflow.md I15). Derived from a **run** of the module's test program; prerequisites = model `.v`, manifest `.yaml` and the root `kicad/*.kicad_sch` |
| Coverage report             | `<leafname>.coverage.txt` beside the `.fctest`, same prerequisites |

All paths in the table are relative to the containing leaf. `<leafname>` is
the name of that leaf directory: generated Verilog/Spice models live in a
`model/` subdir of a **revision leaf** (revision rule: never the module
leaf), named after it — `database/M/M113/M113B/model/M113B.v`, or for an
unknown etch revision `database/M/M113/M113norev/model/M113norev.v`.
The YAML manifests are written by the Verilog generator: one next to each
generated `.v` (derived, same prerequisites as the `.v`), plus the type
summary `<module>.yaml` directly in the module leaf (derived, prerequisites =
the revision manifests/schematics it summarizes; moved 2026-11-16 from
`model/<module>.yaml` — the module leaf has no `model/` dir anymore).
Upstream-authored `.v` files inside a mirrored `eagle/` project are primary
source material and stay there — they are not our generated models.

## toc.csv — table of contents (AI/tool harness)

Every directory in the tree contains a `toc.csv`. Semicolon-separated, header:

```
file_or_subdir;timestamp;kind;source;prerequisites
```

- `file_or_subdir` — name of the entry in this directory (no paths)
- `timestamp` — ISO 8601 (`YYYY-MM-DDTHH:MM:SS`), when the entry was
  downloaded/copied/generated here
- `kind` — `primary` or `derived` (see below)
- `source` — primary: URL or local path of the original; derived: the
  operator (tool/script name or AI prompt) that generated the entry
- `prerequisites` — derived entries only: comma-separated list of the input
  files, as paths relative to the repo root with `/` separators (so they
  start with `database/…`); empty for primary entries

**Every tool (or agent) that adds, replaces, or removes content MUST update the
toc.csv entry in the same step.** `toc.csv` itself is never listed. A directory
without a correct toc.csv is considered corrupt. Exception: inside `cache/`
only directories that directly contain files need a toc.csv (see below).
Subdirectory entries take the `kind` of the content they were created for
(revision dir filed by a populate tool → `primary`; `model/` created for
generated models → `derived`), with the creating tool/operator as `source`.

**Every Python program accessing the database MUST use the central library
[../tools/flipchips_db.py](../tools/flipchips_db.py)** (`DATABASE`, `series_dir()`,
`leaf()`, `register_leaf()`/`register_series()`, toc.csv read/update and
source-priority checks) instead of hand-rolling path or toc handling — the
library is the only place that knows the `database/<series>/<module>` layout;
this is what keeps the discipline above mechanically consistent (enforced
2026-11-01: all populate scripts and the flipchiptester tools go through it).

### Primary vs. derived

- **Primary** — original external material: internet downloads (schematic
  scans, manual pages) or local source material (inventory/flipchipshop photos). It
  cannot be regenerated, only re-fetched/re-copied. Internet bulk downloads
  are cached under `cache/` (see below); local primary material is not cached.
- **Derived** — generated from recorded inputs by an operator (Python tool
  or AI prompt), e.g. Verilog models from Eagle/KiCad schematics and
  `*.fctest` from Verilog models. The entry records the generating operator,
  time and prerequisite paths for provenance; it does not by itself schedule
  a rebuild. Generated files stay in place until their operator updates them.

`toc.csv` timestamps describe when an entry was downloaded, copied or
updated. They are useful provenance, but are **not a general staleness or
rebuild trigger**. Likewise, `prerequisites` records inputs; it is not an
automatic dependency scheduler. Each operator defines how it detects changed
inputs. For cached downloads, the populate tools separately check remote
source timestamps before deciding whether to fetch again (see `cache/`).

**Model chain — content hashes are authoritative** (flipchiptester
requirement R-INVALIDATE, decision 017): a change to a filed KiCad schematic
invalidates every artifact derived from it for that revision. The model
operator compares the schematic SHA-256 and baked component fingerprints
with the manifest; derived artifacts record the manifest hash they were
built from. Tools refuse stale combinations, and regenerate or re-verify
according to their own rules. A `.fctest`'s `validated` claim does not survive
a schematic change. The "never deleted eagerly" rule stands for normal
operation; the one-time wipe of all `*.yaml`/`*.fctest`/coverage files at the
start of the 2026-11-18 migration (flipchiptester workflow.md I14 step 0,
JH) is the documented exception — those files are regenerated by the emitter.

### Writing derived data

Workflow for any session/tool that generates derived resources (Verilog
models, fctest files, ...):

1. **Check inputs using the operator's documented rule** before regenerating.
   There is no generic timestamp-based staleness rule. Module-model
   invalidation uses content hashes as described above.
2. **Naming/placement**: use the leaf-content table above for file names;
   apply the revision rule for placement.
3. **toc.csv entry**: `kind=derived`; `source` = the operator (script name or
   AI prompt identifier); `prerequisites` = ALL input files, comma-separated,
   repo-root-relative with `/` separators, for provenance.
4. **Never touch primary entries**; derived generation only adds or replaces
   derived entries.

## cache/

Used by [populate.md](populate.md):

- Downloads are stored under their **full original URL**:
  `cache/<host>/<url-path>`, e.g.
  `cache/www.bitsavers.org/pdf/dec/modules/mSeries/M113.pdf` — NOT a
  job-specific subpath like `cache/bitsavers-m/M113.pdf`. Host verbatim
  (incl. `www.`), scheme dropped. This lets different jobs reuse the cache.
- On later populate runs only timestamps are verified against the URLs — no
  reload unless necessary.
- Results of expensive preprocessing (OCR of manual pages, clipping, ...) go
  to `cache/derived/<source-id>/`.
- Relaxed toc.csv rule inside `cache/`: only directories that directly
  contain files carry a toc.csv; intermediate URL-path dirs don't.
- Cache-only material (unmappable files, intermediate formats) never goes
  into module leafs.
- `cache/` is fully reproducible from the sources and needs no backup.

## Consumers

- **Verilog generation** — needs Eagle or KiCad schematics of a module;
  algorithms construct the Verilog from netlists plus a 74xx component
  database; also emits the YAML model manifests (per revision + module-leaf
  type summary).
- **Test generation** — module tests are generated from the Verilog models.
- **Flipchip tester (RPi 4 `flipchiptestgen`, since 2026-11-10)** — `~/flipchips` on the
  tester is a symlink onto the DB copy synced by flipchiptester's
  `tester/rpi/flipchiptestgen/bootstrap/fct_sync.py` (its decision 006, 2026-11-09; same layout below
  it, i.e. `~/flipchips/M/M113/…`): all series, text artifacts only
  (`*.v`, `*.yaml`, `*.tst`, `*.fctest`, `*.md`, `*.csv`, and — decided
  2026-11-18 (decision 017 § 4), implemented with I17 — `kicad/*.kicad_sch`
  so the tester can check the schematic hash directly; no `eagle/`,
  no images).
