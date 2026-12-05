# TR: guide for agents

**Describes:** the MAPL3 line, branch `release/MAPL-v3`; verified against `TR` @ `2ff6225` (2026-12-04).
**Placement:** `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSchem_GridComp/@TR` in the GEOSgcm fixture (`components.yaml`); other fixtures may place it elsewhere. Paths below are relative to this repository.

> **TR, the passive-tracer child of Chemistry, is not ported and not built on this line.** The Chemistry `CMakeLists.txt` calls `esma_add_subdirectories(Shared GOCART GEOSpchem_GridComp ACHEM)`; `TR` appears there only in commented-out lines (the full subdirectory list and the `DEPENDENCIES` of the commented-out library block). The code here is MAPL2 code kept for the port (Codemap in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)). `Chem_Shared`, which TR uses, is not built (commented out in Chemistry's `Shared/CMakeLists.txt`), and neither is `Chem_Mod` in `Chem_Base`. The Chemistry parent that adds TR when `ENABLE_TR:` is true (`GEOS_ChemGridComp.F90`) is not compiled on this line either.

## Rules for agents

- Read [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (what TR is and how it is put together: files, entry points, state, per-tracer configuration) before changing imports, exports, the tracer list or configuration. Update it when the structure, a contract or an invariant changes; it describes only what changes rarely, so keep status and to-dos out of it.
- Note bugs and oddities; do not fix them unless asked. Record a bug or an open question as a GitHub issue, not in a document; a document may link to the issue.
- When porting code to MAPL3, follow "Porting to MAPL3" in the `GEOSgcm_GridComp` `AGENTS.md` (`../../../../AGENTS.md` in the fixture). A component under port keeps `mapl3-porting-notes.md` beside its code.
- Adding a tracer needs a row in `TR_Registry.rc` (table `TR_table::`), a `TR_GridComp---<name>.rc`, and ExtData entries for `file2d` / `file3d` sources (`SRC_2D_<name>` / `SRC_3D_<name>`), `mask` sinks (`SNK_HORIZ_MASK_<name>`) and the region masks named by `regions_ExtData_entry:`.
- Keep this file current: update it when status, a rule or a trap changes, and update its "verified against" commit.
- Cite files and routines, never line numbers. Label unchecked statements *Inferred:* or *Unverified:*.
- Error handling in code you write or touch uses the MAPL3 macros (`@MAPL/include/MAPL_ErrLog.h`): `_RC` on calls, `_STAT` on `allocate`, `_ASSERT(cond, msg)` with a message, and `_RETURN(_SUCCESS)` at every successful exit. Convert `RC=STATUS`/`VERIFY_`/`ASSERT_`/`RETURN_` in any routine you change. `_RC` expands to two statements, so it cannot end a one-line `if`; use a block `if`. Do not add decorative `!----` separator lines.

## Status and to-dos

- Not ported; nothing in this repository is built or tested on this line.
- **TODO (port): services instead of friendlies.** Each tracer is an internal field with `FRIENDLYTO = 'DYNAMICS:TURBULENCE[:MOIST]:<comp>'` (`SetServices`; `MOIST` is left out when the tracer's `GOCART_convection:` is true). The port should subscribe the tracers to `TRADV`, `TRDIFF` and, unless `GOCART_convection:` is true, `MTR`, as PCHEM (`GEOS_PChemGridComp.F90`) and ACHEM (`ACHEM_GridCompMod.F90`) do. The friendliness to `TR` itself, which the Chemistry parent uses to fill `CHEM_TRACERS` (`GEOS_ChemGridComp.F90`, Initialize), is left to the Chemistry parent port.
- **TODO (port): replace the `Chem_Shared` routines TR uses**, since `Chem_Shared` is not built: `WetRemovalGOCART`, `convection`/`set_vud`, `Chem_Settling2`, `DryDepositionGOCART`, `Decode_Land_Types`/`Decode_XLAI`, `GetSecondsFromJanuary1`, `compute_SZA`, and `Chem_UtilMod` (`TR_GridCompMod.F90`, `USE` lines); `GmiPrintError` (`DryDepositionGmiMod.F90`, `WetRemovalGmiMod.F90`); and the `gmi_*.h` headers included by all four `.F90` files.

## Known traps

These describe the MAPL2 code as it is, which a port has to keep or replace.

- **Removal schemes are chosen per tracer** by flags in its `.rc` (listed in `docs/ARCHITECTURE.md`), not by component options; GMI and GOCART schemes can both be on for one tracer (`TR_run_tracer_`).
- **Removal exports are declared for every tracer** (`STtend_`, `DDtend_`, `WRtend_`, `CVtend_`, `CLtend_` and their `Vsum` forms): the `IF` guards in `SetServices` are commented out. So `lai_needed` is always true and `TR_VEG_FRAC` and `TR_LAI_FRAC` are always imported, though `Run_` decodes them only when some tracer has `GMI_dry_deposition:`.
- **Units come only from the registry `units` string** (`TR_init_tracer_spec_`): `kg kg-1` or `kg/kg` is mass mixing ratio, `mol mol-1` or `mol/mol` is volume mixing ratio, `hours`, `days` or `years` is `TIME_UNITS` (age of air), anything else is `OTHER_UNITS`.
- **`Run_` does nothing unless the run alarm rings,** so sources and sinks apply only at TR's own time step.
- **A `decay_of_another_species` tracer must come after its precursor (`src_species:`) in registry order,** because `Run_` runs tracers in registry order and the dependent tracer reads the precursor's `tracer_decay`; a missing precursor or a unit mismatch stops the run, but the order is not checked.
- **Only `TR_table::` is run.** `TR_Registry.rc` also has a longer table `pre_configured::` that no code in this repository reads.
- **Change `TR_ExtData.yaml` and `TR_ExtData.rc` together.** Both are installed, and the comments in the per-tracer files refer to `TR_ExtData.rc`. The `.rc` has no `SNK_HORIZ_MASK_mca` entry, which the `.yaml` has (`TR_GridComp---mca.rc` uses `snk_horiz: mask`).
- **`OX_TR` and `DD_OX` are imported unconditionally,** but Chemistry connects them (with `stOX_loss`) from GMI only when `ENABLE_GMICHEM:` is true (`GEOS_ChemGridComp.F90`, SetServices); otherwise ExtData must fill them. Both ExtData files map `OX_TR`, `DD_OX` and `stOX_loss` to `/dev/null`.

## Build and test

- Not built on this line. `CMakeLists.txt` defines library `TR` from the four `.F90` files with dependencies `MAPL GMAO_mpeu Chem_Shared GEOS_Shared esmf`, and installs every `*.rc` and `*.yaml` into `etc`. There are no tests in this repository.
- Pull requests for this line target `release/MAPL-v3`, not `develop` (the MAPL2 line). They need a `CHANGELOG.md` entry unless a skip label is set (`.github/workflows/changelog-enforcer.yml`) and a 0-diff label, and must not carry a blocking label (`.github/workflows/enforce-labels.yml`); YAML files are linted (`.github/workflows/validate_yaml_files.yml`, `.yamllint.yml`). Code owners: `@GEOS-ESM/tr-team`, plus `@GEOS-ESM/cmake-team` for `CMakeLists.txt` (`.github/CODEOWNERS`).
- CI: CircleCI (`.circleci/config.yml`, orb `geos-esm/circleci-tools@5`) builds the GEOSgcm fixture on `release/MAPL-v3` with gfortran and ifx (`fixture_branch: release/MAPL-v3`, `mepodevelop: false`) and runs `ctest -L REGRESSION`. GitHub Actions (`.github/workflows/workflow.yml`) runs the `GEOS-ESM/CI-workflows` GEOSgcm build tests (ifort, gfortran-15, Debug) and a Spack build on the same fixture branch. Since TR is not built on this line, these check that the fixture still builds with this TR checkout, not TR itself.
