# TR MAPL3 porting notes

Status: plan only. Nothing has been done. The steps below wait for approval.

## Derived from

These notes follow the steps, decisions and lessons of the earlier ports:

- Moist: `GEOSmoist_GridComp/mapl3-porting-notes.md`, `mapl3-friendlies-to-services.md`, `mapl3-alloc-exports.md`.
- Turbulence: `GEOSturbulence_GridComp/mapl3-porting-notes.md`.
- Radiation and its children: `@GEOSradiation_GridComp/mapl3-porting-notes.md` and the Solar, IRRAD and SatSim notes.
- GOCART2G children: the SU2G, CA2G and NI2G notes in `@GOCART/ESMF/GOCART2G_GridComp/*/`.
- ACHEM: `@GEOSchem_GridComp/@ACHEM/mapl3-porting-notes.md`.
- PCHEM: `@GEOSchem_GridComp/GEOSpchem_GridComp/mapl3-porting-notes.md`, `mapl3-friendlies-to-services.md`.

All paths are relative to `GEOSphysics_GridComp` unless stated.

## Reference files

- `TR_GridCompMod.F90`: the whole component.
- `DryDepositionGmiMod.F90`, `WetRemovalGmiMod.F90`, `TR_GravSetMod.F90`: removal code copied from GMI.
- `TR_Registry.rc` (`TR_table::`), `TR_GridComp.rc`, `TR_GridComp---<tracer>.rc` (41 files), `TR_ExtData.yaml`, `CMakeLists.txt`.
- `AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/decisions.md`.
- Outside TR:
  - `../Shared/Chem_Shared/` (not built on this line).
  - `../@GOCART/Process_Library/GOCART2G_Process.F90`.
  - `Shared/@GMAO_Shared/GEOS_Shared/OVP.F90` (fixture-relative `src/`).
  - `../GEOS_ChemGridComp.F90` (the parent, not built).

## Repository state

- `GEOS-ESM/TR`, branch `release/MAPL-v3` @ `451cb94`. It is not built: `TR` is commented out in `../CMakeLists.txt`.
- `origin/develop` has two code commits that `release/MAPL-v3` lacks: `d863a82` "Added "mask" as an option for horizontal sink" and `170f8f4` "Update CI", both merged by PR #23. Together they touch `TR_GridCompMod.F90` (the `snk_horiz: mask` option, which aborts with "TRACER snk MASKS not implemented yet" on `release/MAPL-v3`), `TR_GridComp---mca.rc` (new), `TR_ExtData.yaml` and `CHANGELOG.md`.
- `release/MAPL-v3` has only docs commits that `develop` lacks (`30d37c5`, `6f92a8b`, `cbfa030`).

## Code overview (MAPL2)

| Routine | Role |
|---|---|
| `SetServices` | Reads `TR_Registry.rc` (`Runtime_RegistryCreate`) and each `TR_GridComp---<name>.rc`. Adds the fixed imports and, for each tracer, an internal (`FRIENDLYTO`) plus imports and exports whose names depend on the tracer and its modes. |
| `Initialize_` | Gets the grid, `LONS`/`LATS` and the level count, loads `TR_GridComp.rc`, calls `TR_init_tracer_spec_` per tracer, and calls `OVP_init` and the overpass masks. |
| `Run_` | Returns unless `RunAlarm` rings. Computes `TR_DELZ` from `ZLE`, then calls `TR_run_tracer_` per tracer in `run_order`. |
| `Finalize_` | Deallocates the per-tracer arrays. |
| `extract_` | Gets the private state, time (`MAPL_PackTime`), `cdt` and the alarm. |
| `TR_init_tracer_spec_` | Reads the per-tracer `.rc` (about 100 `ESMF_ConfigGetAttribute`), sets the masks and the regions, and builds the `SimpleBundle`. |
| `TR_run_tracer_` | Source and sink phases, surface constraints, then the optional GOCART and GMI removal and the tendency exports. |
| `impose_surface_constraints` | `MAPL_StateEval` of a user expression into a field. |
| `set_regional_mask`, `set_bool_mask`, `mask_on_longitude_` | Masks. `set_bool_mask` reads an import by name with `ESMF_StateGet`. |
| `TR_GMI_settle_and_depos`, `TR_GMI_wet_removal` | GMI removal (local modules). |
| `TR_GOCART_wet_removal`, `TR_GOCART_convection`, `TR_GOCART_settling`, `TR_GOCART_drydep` | GOCART removal through Chem_Shared. |

## Starting point (survey)

| Item | Count or note |
|---|---|
| `MAPL_GetPointer` | 110 |
| `ESMF_ConfigGetAttribute` | 108 |
| `ESMF_ConfigLoadFile` | 5 (`TR_GridComp.rc` and the per-tracer files) |
| `MAPL_Add*Spec` | fixed imports plus spec loops with run-time names |
| Edge imports | `PLE`, `ZLE`, `PFL_CN`, `PFL_LSAN`, `PFI_LSAN`, `CNV_MFC` (all used `0:km`) |
| `associated(` | 36 |
| Other MAPL2 calls | `MAPL_Get(LONS, LATS, RunAlarm)`, `MAPL_PackTime` ×2, `MAPL_SimpleBundleCreate/Print/GetIndex/Destroy`, `MAPL_CommsAllReduceSum` ×2, `MAPL_StateEval`, `MAPL_UNDEF`, a commented-out `MAPL_MaxMin` |
| Chem_Shared | `ConvectionMod` (`convection`, `set_vud`), `WetRemovalMod` (`WetRemovalGOCART`), `DryDepositionMod` (`DryDepositionGOCART`), `Chem_SettlingMod` (`Chem_Settling2`), `Chem_UtilMod` (`Chem_UtilExtractIntegers`), `VegLaiMod`, `SZA_from_MAPL_mod` (`compute_SZA`), `GmiTimeControl_mod` |
| GEOS_Shared | `OVP` (`OVP_init`, the masks) |
| Chem_Base | `Runtime_RegistryMod` (built on this line) |

Tracer configurations (41 rc files):

| Mode | Values (count) |
|---|---|
| `src_mode` | `constant` 7, `decay_of_another_species` 2, `file2d` 24, `file3d` 4, `maintain_mixing_ratio` 3, `model_field` 1 |
| `snk_mode` | `chemical_loss` 1, `constant` 3, `efolding` 32, `halflife` 4, `none` 2 |

- The shipped registry runs `aoa`, `e90`, `Rn222` and `CH3I`. None of them uses GOCART or GMI removal.
- GOCART removal (`GOCART_*: TRUE`) is used only by `Pb210`, `Pb210s`, `Be7`, `Be7s`, `Be10` and `Be10s`.
- No rc file turns on GMI dry deposition or GMI wet removal (both default `.FALSE.`).

## TR-specific MAPL3 issues

1. **Specs with run-time names.** The per-tracer internal, import and export names come from the registry and the per-tracer files, so `mapl_acg` cannot generate them. Put the fixed imports and the `TR_DELZ` export in `TR_StateSpecs.rc` (`COND` for the GMICHEM imports that only some modes need, as PCHEM did). Add the per-tracer specs with hand-written `MAPL_GridCompAddSpec` calls inside the existing loops.
2. **Configuration files.** MAPL2 reads `TR_Registry.rc`, `TR_GridComp.rc` and every `TR_GridComp---<name>.rc` with `ESMF_Config`. MAPL3 gives no component `ESMF_Config`, but `ESMF_ConfigCreate`/`ESMF_ConfigLoadFile` on a named file is plain ESMF. ACHEM moved to YAML read by `MAPL_GridCompGetResource`. See decision D2.
3. **Chem_Shared is not built.** Every Chem_Shared module that TR uses depends on `Chem_Mod`, except `VegLaiMod` (MAPL only), `SZA_from_MAPL_mod` and `GmiTimeControl_mod` (needs `GmiPrintError_mod`). See decision D3.
4. **Friendlies.** Each tracer is friendly to `DYNAMICS:TURBULENCE[:MOIST]:TR`. As in Moist and PCHEM, each tracer becomes a member of the `TRADV` (advected) and `TRDIFF` (turbulently diffused) services and, unless `GOCART_convection` is on, of `MTR` (Moist convective transport).
   - The self-friendliness (`:TR`) exists so that Chemistry's `CHEM_TRACERS` bundle (`MAPL_GridCompGetFriendlies` in `GEOS_ChemGridComp.F90`) collects the tracers.
   - It has no MAPL3 equivalent, and a component cannot subscribe to itself.
   - `CHEM_TRACERS` belongs to the Chemistry parent port.
5. **Run alarm, `cdt` and OVP.**
   - MAPL3 calls the user Run only when the component alarm rings (`run_user.F90`), so the `RunAlarm` check and clear goes.
   - `cdt` comes from `MAPL_ClockGet(dt=)` (Moist precedent).
   - `OVP_init` (GEOS_Shared) still calls `ESMF_GridCompGet(GC, CONFIG=CF)` and reads `RUN_DT:` and `TR_DT:`. That does not work in MAPL3.
   - TR is the only caller in `Components`, so `OVP.F90` needs a GMAO_Shared change.
6. **Edge fields.** MAPL3 edge fields are `1:km+1`. Every `0:km` use needs a remap through a `contiguous` pointer, as in Moist:
   - `Run_`: `TR_DELZ` from `ZLE`, with an `ASSERT_` on `lbound(zle,3)==0`.
   - `TR_run_tracer_`: `dZ` and `p`.
   - `TR_GMI_settle_and_depos`: `ZLE`.
   - `TR_GMI_wet_removal`: `ZLE`, `PLE`, `PFL_CN` and `PFL_LSAN`.
   - `TR_GOCART_wet_removal`: `PLE`, `PFL_LSAN` and `PFI_LSAN`.
   - `TR_GOCART_convection`: `PLE` and `CNV_MFC`, reversed with `km:0:-1`.
   - `TR_GOCART_settling` and `TR_GOCART_drydep`: `ZLE` (`hghte`).
7. **`MAPL_UNDEF`.**
   - `WHERE(tropp /= MAPL_UNDEF)` in `TR_run_tracer_` tests an import, so it becomes `MAPL2_UNDEF`, as in SU2G and Moist.
   - `impose_surface_constraints` fills `MAPL_UNDEF`, calls `MAPL_StateEval`, then tests `/= MAPL_UNDEF`. That is consistent only if `StateEval` leaves undefined points alone. Check this in step 6.
8. **SimpleBundle.** `MAPL_SimpleBundleCreate` exists in MAPL3 (`base/SimpleBundleMod.F90`, `SimpleBundleCreateFromState`). *Unverified:* that it works at run time on a MAPL3 state.
9. **Grid and coordinates.** `MAPL_Get(LONS, LATS)` and the level count from `MAPL_GridGet` become `MAPL_GridCompGet(grid=, num_levels=)` and `mapl_GridGetCoordinates` (`OVP.F90` already uses `MAPL_GridCompGet(grid=)` and `mapl_GridGetCoordinates`).
10. **Private state.** `ESMF_UserComp{Set,Get}InternalState` becomes `_SET_NAMED_PRIVATE_STATE`/`_GET_NAMED_PRIVATE_STATE` (PCHEM, Moist).
11. **Timers.** Drop `MAPL_TimerAdd`. `MAPL_TimerOn/Off` becomes `MAPL_GridCompTimerStart/Stop`.
12. **Unrequested exports.** MAPL3 allocates only the exports that are connected or requested. Check that all 36 `associated(` guards cover every write (MAPL2 `ALLOC` groups A/B/C, Moist precedent). The regression requests all exports (SU2G).
13. **GMICHEM imports.** `OX_TR`, `DD_OX` and `stOX_loss` come from GMICHEM, which is not ported. In the standalone case they come from a data component. They are not used by the shipped tracers.
14. **`set_bool_mask`** reads an import named in the rc file with `ESMF_StateGet`. In MAPL3 the import must also be declared, so TR must collect the named fields in SetServices.
15. **Ungridded imports.** `TR_VEG_FRAC` and `TR_LAI_FRAC` have an ungridded dimension of 72. Declare it in the `UNGRIDDED` column of the StateSpecs file (as `Solar_StateSpecs.rc` does).
16. **`compute_SZA`.** TR calls `compute_SZA(GC=gc, CLOCK=, ...)`. That variant uses `MAPL_GetObjectFromGC` and `MAPL_Get(ORBIT=)`, which are MAPL2 only. Switch to the `compute_sza_main(LONS, LATS, ORBIT, CLOCK, ...)` variant with an orbit from `MAPL_SunOrbitCreate` (PCHEM precedent).
17. **`MAPL_PackTime`** in `extract_` (two calls) does not exist in MAPL3 (no match in `@MAPL`). Replace it with `ESMF_TimeGet` (`yy, mm, dd, h, m, s`) and pack `nymd`/`nhms` by hand.
18. **`MAPL_CommsAllReduceSum` and `MAPL_StateEval`.**
    - Both exist in MAPL3: `MAPL_CommsAllReduceSum` in `infrastructure/esmf/API.F90`, and `mapl_StateEval` in `superstructure/state/API.F90` (`StateArithmeticParser.F90`).
    - *Unverified:* the argument lists match the MAPL2 calls, and `use MAPL` exports both.

## Steps

Each step is one subagent and one report.

### 0. Branch, sources and MAPL2 baseline

- **Branch.** Make `feature/<user>/mapl3_port` off `release/MAPL-v3` and merge `origin/develop` into it (D1). That brings in the `snk_horiz: mask` option and `TR_GridComp---mca.rc`.
- **Capture.** Run the MAPL2 capture with `COMPONENT_TO_RECORD: TR` at C12L181, starting 21:00 and capturing 21:20, as in SU2G.
  - Use two registries (D7): the shipped one (`aoa`, `e90`, `Rn222`, `CH3I`) and one GOCART-removal set (`Rn222` + `Pb210` for the decay chain, plus `Be7`).
  - Request all exports.
  - Stage the data in `~/regression-data`.

### 1. Formatting, comment cleanup and macro pass

Three commits, each with no other change, so each can be reverted or skipped in blame:

- **Formatting.** Run `codee format --verbose --config ~/config/codee-format` on `TR_GridCompMod.F90` (Moist, SU2G).
- **Comment cleanup.** Remove the decorative separator lines (`!====`, `!----`, `!!!!`; about 197 lines match `! [-=*#~]{5,}`), change `! !` prefixes to `!`, tighten the ProTeX blocks (`!BOP`/`!EOP`, about 23 markers) and drop stray markers. Comments and blank lines only (Moist).
- **Macros.** Apply `__RC__` to `_RC` (375 uses), `__STAT__` to `_STAT` (57 uses) and `VERIFY_`/`ASSERT_` to `_VERIFY`/`_ASSERT` (PCHEM).
  - Fold `..., STAT=STATUS)` + `VERIFY_(STATUS)` into `_STAT` (one, `DEALLOCATE(MASK_10AM, MASK_2PM, ...)` in `Finalize_`).
  - Fold a positional `STATUS` argument + `VERIFY_(STATUS)` into `_RC` where the dummy is named `rc` (`Runtime_RegistryCreate`, `ESMF_UserCompSetInternalState`, `ESMF_UserCompGetInternalState`). *Unverified:* the dummy names. The only `RC=STATUS)` + `VERIFY_(STATUS)` pair is commented out.

### 2. Dependencies (D3)

- **Build** a library of the Chem_Shared pieces TR needs, or replace them, as D3 decides.
- **Compare** each replacement line by line (`diff -w`) with the routine it replaces, as ACHEM did for `DryDeposition`:
  - `WetRemovalGOCART` with `WetRemovalGOCART2G`.
  - `Chem_Settling2` with `Chem_Settling2Gorig`.
  - `DryDepositionGOCART` with `DryDeposition`, using the `chem_*` constants in `GACL_ConstantsMod`.
- **Port** `convection`/`set_vud`: they have no GOCART2G version.

### 3. State specs

- Write `TR_StateSpecs.rc` with the fixed imports and the `TR_DELZ` export. Use `COND` for the mode-dependent imports, ungridded dimensions for the `[72]` imports, and blank `RESTART`. Hook it into `mapl_acg`.
- Rewrite the per-tracer loops as `MAPL_GridCompAddSpec` calls: internal, imports (`SRC_2D_<t>`, `SRC_3D_<t>`, masks, `set_bool_mask` fields) and exports (tendencies, column, `OVP10_`/`OVP14_`).

### 4. SetServices and services

- Use the MAPL3 SetServices entry points.
- Read the config as D2 decides.
- Subscribe to `TRADV`, `TRDIFF` and, per tracer, `MTR`, using the `MAPL_STATEITEM_SERVICE` pattern from Moist and PCHEM. Unconnected subscriptions are accepted.
- Note in the code that the `CHEM_TRACERS` self-friendliness is left to the Chemistry port.

### 5. Initialize and OVP

- Grid, coordinates, levels and private state (issues 9, 10).
- `TR_init_tracer_spec_` reading per D2, then `SimpleBundle` (issue 8), orbit for SZA (issue 16).
- Separate GMAO_Shared pull request for `OVP_init` (D5).

### 6. Run, `extract_` and the tracer routines

- **Alarm and time.** Remove the alarm check. Take `cdt` from the clock and replace `MAPL_PackTime` (issues 5, 17).
- **Edge remaps** (issue 6).
- **`MAPL2_UNDEF`** for `tropp`, and the `StateEval` check (issue 7).
- **Export guards** (issue 12), timers (issue 11) and the replacement calls from step 2.

### 7. Finalize

Clean up the private state, the SimpleBundles and the orbit.

### 8. Build

- In TR's `CMakeLists.txt`: `TYPE SHARED`, `mapl_acg`, and the D3 dependencies instead of `Chem_Shared`.
- Export an external `TR_SetServices` (ACHEM).
- Re-enable `TR` in `../CMakeLists.txt`.
- Run the `nm -u` check for missing symbols (PCHEM).

### 9. Configuration files

Convert the configs per D2. Update `TR_ExtData.yaml` only if the imports' names change.

### 10. Standalone regression

- Add `tr-sa` (and `tr-gocart-sa` if D7 keeps two cases) in `@GEOSchem_GridComp/regression/`, laid out like `pchem-sa`:
  - Files: `cap_*.yaml`, `root.yaml`, `history.yaml` requesting all exports, data components for the imports, and `cmpchk.py`.
  - Run with `OMP_NUM_THREADS=1`.
- Add the cases to `cases.txt`.

### 11. Audit against MAPL2

Read-only. Check every spec, config key, default, edge remap and removal call against MAPL2 (`develop`).

### 12. Docs

Update TR's `AGENTS.md`, `docs/ARCHITECTURE.md` and `CHANGELOG.md`, and these notes.

### 13. Wiring (blocked)

Adding TR to Chemistry, building `CHEM_TRACERS` and setting `ENABLE_TR` all wait for the Chemistry parent port.

## Open decisions

- **D1. Baseline source.** Merge `origin/develop` into `release/MAPL-v3` before porting, so the port includes `snk_horiz: mask` (recommended). The alternative is to port the MAPL3 branch as it is and merge later.
- **D2. Configuration.**
  - (a) Keep the `.rc` files and read them with `ESMF_ConfigCreate`/`ESMF_ConfigLoadFile` on named files. This is the smallest change and keeps 41 tracer files usable. *Unverified:* the run-directory path behaves the same.
  - (b) YAML in the component config, read by `MAPL_GridCompGetResource`, as ACHEM and GOCART did. That means 108 reads and the tables (`regions`, constraints, the registry) to convert, plus a converter for the 41 files.
  - Recommendation: (a) first, then (b) as a follow-up.
- **D3. Chem_Shared routines.**
  - (a) Build a minimal Chem_Shared library on this line. That pulls in `Chem_Mod` and its MAPL2 dependencies.
  - (b) Use `GOCART2G_Process` where an equivalent exists (`WetRemovalGOCART2G`, `Chem_Settling2Gorig`, `DryDeposition`), and copy `convection`/`set_vud`, `Chem_UtilExtractIntegers`, `VegLaiMod`, `SZA_from_MAPL_mod` (main variant) and `GetSecondsFromJanuary1` into TR or a small shared library.
  - Recommendation: (b), following ACHEM decision 1, keeping `Chem_ConstMod` constants for bit-for-bit results.
- **D4. Services.** Use `TRADV`/`TRDIFF`/`MTR` per Moist and PCHEM, and leave `CHEM_TRACERS` to Chemistry (recommended).
- **D5. OVP.** Either change `OVP_init` in GMAO_Shared to take the run and component time steps as arguments (recommended; TR is the only caller), or read them with `MAPL_GridCompGetResource` inside OVP.
- **D6. SZA.** Use `compute_sza_main` with a TR-owned orbit (recommended), or port the GC variant.
- **D7. Regression coverage.**
  - The shipped registry covers the `constant`, `maintain_mixing_ratio` and `file2d` sources and the `constant` and `efolding` sinks. It exercises no removal.
  - Recommended: add a second case with `Rn222`/`Pb210`/`Be7` for decay and GOCART removal.
  - GMI removal and `file3d`/`model_field`/`chemical_loss` stay untested, as no shipped config uses them.

## Lessons carried over

- Edge fields: remap every one through a `contiguous` pointer. Do not trust `lbound` asserts written for MAPL2 (Moist).
- Use `MAPL2_UNDEF` for imported fields compared with the MAPL2 undefined value (SU2G, Moist).
- Members of a service bundle lost their short names until a later MAPL change (Turbulence step 9e). Check names when reading service fields.
- Exports are only allocated when requested. History can request them without writing them (Moist). Watch alarm-dependent exports (the Moist `REFL10CM_MAX` caveat).
- Keep codee formatting in separate commits. Mask formatting-only diffs when reviewing (SU2G).
- Run the `nm -u` check after the build. Some MAPL3 modules (`mapl_Interp_mod`, `mapl_TimeInterpolation_mod`) need an explicit `use` (PCHEM).

## Issues to file / not checked

- No MAPL2 bug confirmed yet. File any found during steps 2, 6 or 11 in `GEOS-ESM/TR` and do not fix them in the port.
- *Unverified:* the run-time behaviour of `SimpleBundleCreateFromState`, the argument lists of `MAPL_CommsAllReduceSum` and `mapl_StateEval`, whether `use MAPL` exports them, and what `StateEval` writes at undefined points.
- *Unverified:* whether `WetRemovalGOCART2G`, `Chem_Settling2Gorig` and `DryDeposition` match the Chem_Shared routines exactly (step 2).
