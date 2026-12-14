<!-- (C) 2026 Joerg Hoppe, written with AI assistance (GitHub Copilot, Claude Fable 5).
     License: see LICENSE in the flipchips-eda root (CC BY 4.0). Created 2026-11-01. -->

# populate — scan sources, fill the database

Agent prompt. Scans the sources below for DEC flipchip module resources and files
them into the module tree. Structure rules and toc.csv spec: [doc.md](doc.md).

## General procedure

1. For each URL source: acquire material into `cache/<host>/<url-path>`
   (see cache protocol below). Local sources (e.g. `inventory/flipchipshop/`) are used
   in place, without caching.
2. Identify the module (and revision, if determinable) each resource belongs to.
3. Copy/convert the resource into the module leaf `database/<series>/<module>/`
   (type-level docs/photos/vectors) or the revision leaf
   `database/<series>/<module>/<module><LETTER>/` resp. `…/<module>norev/`
   (ALL CAD sources and models; doc.md revision rule, decision 013).
   Use `flipchips_db.leaf()` / `register_leaf()` / `register_series()` — never
   build the path by hand.
4. Create the module leaf if it does not exist yet (module creation rule).
5. Update `toc.csv` in every touched directory (mandatory, same step).

## Cache protocol

- URL sources: download once into `cache/<host>/<url-path>` (full original
  URL, host verbatim, scheme dropped — see [doc.md](doc.md)). On later runs
  verify timestamps of the cache against the URLs; do not reload if not
  necessary.
- Expensive preprocessing (OCR of manual pages, image clipping, ...): results
  are held in `cache/derived/<source-id>/` so they are not redone.

## Sources

| source-id      | enabled | URL / path | update prompt |
|----------------|---------|------------|---------------|
| bitsavers      | true  | <http://www.bitsavers.org/pdf/dec/modules/> | One scanned PDF of DEC schematics per module. Subdirs `aSeries`, `bSeries`, `gSeries`, `kSeries`, `mSeries`, `rSeries`, `sSeries`, `wSeries` (aSeries and kSeries currently empty on bitsavers). Download, split/assign pages per module, file as `dec-schematic-*.pdf`. Tool: [tools/populate_bitsavers.py](../tools/populate_bitsavers.py). |
| flipchipshop-photos | true | `inventory/flipchipshop/fotos.clipped` (local; was `flipchipshop/` until 2026-11-01) | Front and back photos from the personal collection set "VD". Assign per module, file as `flipchipshop-.*`, filename includes back/front code. Tool: [tools/populate_flipchipshop_photos.py](../tools/populate_flipchipshop_photos.py). |
| so-much-stuff-eagle | true | <https://so-much-stuff.com/pdp8/trunk/Eagle/projects/DEC/> (e.g. `Mxxx/M002/M002X.pdf`) | Eagle projects from so-much-stuff. Download subdirs Axxx, Bxxx, Gxxx, Hxxx, Kxxx, Mxxx, Rxxx, Sxxx, Wxxx, Xxxx, Yxxx — not M11x (generic CPLD-based M-module board project, no tests). File per **revision** (doc.md revision rule, 2026-11-16): design files `<module><LETTER>.*` into `<module><LETTER>/eagle/`; unlettered working-project files (`<module>.*`, `DESCRIPTION`, `eagle.epf`, other unparseable stems) into `<module>norev/eagle/`; `<module>X.*` ("modernized" rebuild variants) are **not filed** — cache-only. Extract photos and `*-ds.pdf` datasheets into the module/revision leaf as `so-much-stuff-<filename>`. Tool: [tools/populate_so_much_stuff.py](../tools/populate_so_much_stuff.py). |
| gwiley-datasheets | true | <https://github.com/G-Wiley/Flip_Chip_test_procedures_and_vectors> | Test data sheet PDFs by G. Wiley (repo root, e.g. `G020 Test Data Sheet v00.pdf`). Only process `.pdf` files; save as `gwiley-<filename>` into the module leaf (no revision in the names). Tool: [tools/populate_gwiley.py](../tools/populate_gwiley.py). |
| ricm-tests | true | <https://github.com/ricomputermuseum/Warrens_Flipchip_Tester/tree/main/tests> | Refined `*.TST` for the Stearns tester as distributed by Vince, updated by RICM by adding module revision letters (Vince: `M101.TST`, RICM: `M101A.TST`). Only process files with the `.tst` extension (any case); everything else (`.new` drafts, 74xx/self-tests, notes, images) stays cache-only. Multi-revision names (`M651A&B`, `M207DE`, `A,B`, `A.B` or alike) are duplicated into one single-revision file per revision (renamed accordingly, e.g. `M651A.TST`). File under the original filename (no prefix) into the revision subdir; names without a revision letter go to the module leaf. Tool: [tools/populate_ricm_tests.py](../tools/populate_ricm_tests.py). |
| gwiley-tests | true | <https://github.com/G-Wiley/Flip_Chip_test_procedures_and_vectors> | Test procedures and `*.TST` vectors by G. Wiley (repo root, no subdir). Only process `.tst` files (any case); test-data-sheet PDFs and markdown stay cache-only. File under the original filename; a single letter A–H directly after the module number is a revision → revision subdir (`M160A.TST`). Version/function suffixes are not revisions — those files go to the module leaf (`G020v2`, `G228Sv2`, `M452_P2R`, `M700FL`, `M700R`, `M700TM`). Tool: [tools/populate_gwiley.py](../tools/populate_gwiley.py). |
| so-much-stuff-tests | true | <https://so-much-stuff.com/pdp8/trunk/pdp8/warren/RasPi/TESTS/> | Vince's original `*.TST` vectors for the Stearns tester, mostly without revision letters (lowest priority: ricm-tests/gwiley-tests supersede same-named files). Only process `.tst` files (any case); drafts/notes/images stay cache-only. Same filing rules as ricm-tests: original filename, revision letters after the module number → revision subdir, no revision → module leaf. Tool: [tools/populate_so_much_stuff_tests.py](../tools/populate_so_much_stuff_tests.py). |

### Source priority

The table order defines priority = source quality, top is best. If a
lower-priority (later) source delivers a file whose target name already
exists in that directory from a higher-priority source, it is **not filed**
— the existing file stays (ownership decided by the toc.csv `source` field).
A higher-priority source may replace a same-named file of a lower-priority
one. The cache is unaffected: every source mirrors completely. Enforced
centrally by `flipchips_db.may_file()`; every populate tool must use it and
its `SOURCE_PRIORITY` list must match this table.

More sources: insert rows at the position matching their quality; each needs
a source-id (pure job identifier, used in `cache/derived/` and tool names),
the enabled flag (false = do not process, e.g. superseded by another source),
the URL/path, and an update prompt describing how to file the material.
