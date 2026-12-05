# TR architecture

A map of the repository: what lives where, how the pieces fit, and what must not break. Paths are relative to the repository root. It names modules and routines rather than linking to lines; use them to search the code. It describes only things that change rarely; what is ported and built right now, rules for changes, known traps and to-dos are in [`AGENTS.md`](../AGENTS.md).

## Bird's-eye view

TR implements passive tracers: three-dimensional mixing-ratio fields that the model advects and mixes, to which TR adds configurable sources and sinks (age of air, radioactive decay chains, regional carbon monoxide and similar) and, optionally, settling, dry deposition, wet removal and convection. The tracer list and each tracer's behaviour come from resource files, not from code. In GEOS it is a child of Chemistry, added as `TR` when `ENABLE_TR:` is true (`GEOS_ChemGridComp.F90`, SetServices, in `GEOSchem_GridComp`); it has no children.

**The code in this repository is the MAPL2 component.**

## Codemap

- `TR_GridCompMod.F90` (module `TR_GridCompMod`, public `SetServices`): the whole component: `SetServices`, `Initialize_`, `Run_`, `Finalize_`, `TR_init_tracer_spec_` (reads one tracer's resource file into a `TR_TracerSpec`) and `TR_run_tracer_` (runs one tracer). `TR_run_tracer_` contains the helpers `impose_surface_constraints`, `set_regional_mask`, `set_bool_mask`, `TR_GMI_settle_and_depos`, `TR_GMI_wet_removal`, `TR_GOCART_wet_removal`, `TR_GOCART_convection`, `TR_GOCART_settling`, `TR_GOCART_drydep`.
- GMI-derived removal modules, adapted from the GMI chemistry component: `DryDepositionGmiMod.F90` (`TR_GMI_DryDeposition`), `WetRemovalGmiMod.F90` (`TR_GMI_WetRemoval`: in-cloud scavenging and below-cloud washout), `TR_GravSetMod.F90` (`TR_GMI_GravitationalSettling`).
- `TR_Registry.rc`: the tracers to run, table `TR_table::` (name, units, long name).
- `TR_GridComp.rc`: one key, `strict_tracer_timing:`.
- `TR_GridComp---<tracer>.rc`: one resource file per tracer (42 shipped): source, sink and removal settings.
- `TR_ExtData.yaml`, `TR_ExtData.rc`: ExtData specifications of the files that feed the source, sink-mask, region-mask and vegetation imports.
- `CMakeLists.txt`: library `TR` from the four `.F90` files; installs every `*.rc` and `*.yaml` into `etc`.

## How TR is put together

- **Tracers are registry rows.** Every row of `TR_table::` is a tracer with its own `TR_GridComp---<name>.rc`. SetServices reads the registry (`Runtime_RegistryCreate`) and loads each tracer's file to declare its imports, exports and internal field; `Initialize_` reads the same files again in `TR_init_tracer_spec_`.
- **One phase of each kind.** SetServices registers one Initialize, one Run and one Finalize (`MAPL_GridCompSetEntryPoint`). `Initialize_` fills the shared `TR_TracerKit` (grid bounds, latitudes, longitudes), builds each `TR_TracerSpec`, the bundle and the overpass masks. `Run_` acts only when TR's run alarm rings: it decodes vegetation and leaf area if a tracer needs them, runs `TR_run_tracer_` for each tracer in registry order, and fills `TR_DELZ`. `Finalize_` frees the per-tracer and kit arrays.
- **Two phases per tracer, in configured order.** `first_phase:` (`source` or `sink`) sets `run_order`. The source phase adds or replaces mass by `src_mode:` (`constant`, `file2d`, `file3d`, `model_field`, `maintain_mixing_ratio`, `periodic`, `decay_of_another_species`, `none`), limited by `src_horiz:`, `src_vert:` and optional surface constraints. The sink phase applies `snk_mode:` (`constant`, `efolding`, `halflife`, `chemical_loss`, `none`) and then the removal schemes the tracer enables.
- **Decay hand-off.** A decaying tracer stores what it lost in `tracer_decay`; a tracer with `src_mode: decay_of_another_species` takes the precursor named by `src_species:` from it, scaled by molecular weight.
- **Removal by per-tracer flags.** `GMI_dry_deposition:`, `GMI_wet_removal:` select the GMI-derived schemes; `GOCART_settling:`, `GOCART_dry_deposition:`, `GOCART_wet_removal:`, `GOCART_convection:` select the GOCART schemes from `Chem_Shared`; other `GMI_*` and `GOCART_*` keys hold their parameters.
- **Overpass diagnostics.** `Initialize_` builds 10 a.m. and 2 p.m. local-time masks (`OVP_init`, `OVP_mask`); after both phases each tracer is sampled into `OVP10_<tracer>` and `OVP14_<tracer>` (`OVP_apply_mask`).
- **Private state.** `TR_State` (stored as `TR_STATE` with `ESMF_UserCompSetInternalState`) holds the registry, the `TR_TracerKit`, an array of `TR_TracerSpec` (one per tracer) and the simple bundle `TR_PASSIVE_TRACERS` over the internal tracer fields.

## Contracts with the rest of GEOS

### Imports

- **Fixed set** (SetServices): meteorology (`T`, `Q`, `PLE`, `ZLE`, `DELP`, `AIRDENS`, `AIRDENS_DRYP`, `TROPP`, `DQDT`, `RH2`); precipitation and convection (`PFL_CN`, `PFL_LSAN`, `PFI_LSAN`, `CN_PRCP`, `NCN_PRCP`, `CNV_MFD`, `CNV_MFC`, `QLCN`, `QICN`); surface and boundary layer (`LWI`, `T2M`, `Z0H`, `SWNDSRF`, `USTAR`, `FRLAKE`, `FROCEAN`, `FRACI`, `FRLANDICE`, `TSOIL1`, `SNOWDP`, `ZPBL`, `PPBL`, `SH`, `AREA`); `CLDTT`; the GMI ozone fields `OX_TR`, `DD_OX`; and `TR_VEG_FRAC`, `TR_LAI_FRAC` (behind `lai_needed`, which is always true).
- **Per tracer, as configured:** `SRC_2D_<tracer>` / `SRC_3D_<tracer>` (`src_mode: file2d` / `file3d`), `SNK_HORIZ_MASK_<tracer>` (`snk_horiz: mask`), one region mask per distinct `regions_ExtData_entry:`, `stOX_loss` (`snk_mode: chemical_loss` with `loss_species: OX`).
- **Sources:** Chemistry connects `AIRDENS`, `AIRDENS_DRYP`, `DELP`, `CN_PRCP`, `NCN_PRCP` from `CHEMENV`, and, when GMI is enabled too, `OX` (as `OX_TR`), `stOX_loss`, `DD_OX` from `GMICHEM` (`GEOS_ChemGridComp.F90`, SetServices). *Inferred:* the rest come from components above Chemistry or from ExtData.

### Exports

- **The tracers**, internal fields added with `ADD2EXPORT=.TRUE.`.
- **`TR_DELZ`** (layer thickness from `ZLE`).
- **Per-tracer diagnostics:** `OVP10_`, `OVP14_`, `STtend_`, `STtendVsum_`, `DDtend_`, `WRtend_`, `WRtendVsum_`, `CVtend_`, `CLtend_`, `CLtendVsum_`; `EM_` for `file2d` / `file3d` sources, `PRtend_` for `decay_of_another_species`, `DKtend_` for `efolding` / `halflife` sinks. *Inferred:* no other component reads them by name; they are for History.

### Services

TR provides no service. In MAPL2 each tracer is `FRIENDLYTO` `DYNAMICS:TURBULENCE:MOIST:TR`, without `MOIST` when `GOCART_convection:` is true because TR then convects the tracer itself (SetServices). On the MAPL3 line these targets correspond to the services `TRADV` (advection, FV3), `TRDIFF` (turbulent diffusion, Turbulence) and `MTR` (convective transport, Moist), as described in the Chemistry architecture. The friendliness to `TR` itself is what puts the tracers into Chemistry's `CHEM_TRACERS` bundle (`GEOS_ChemGridComp.F90`, Initialize).

## Invariants

- The tracer list and every tracer's behaviour come only from resource files: no code path tests a tracer's name (the one such test, for `CO_NAM`, is commented out).
- Every row of `TR_table::` needs its `TR_GridComp---<name>.rc` in the run directory; SetServices and `TR_init_tracer_spec_` load it by name.
- The tracers are internal state with no `RESTART` option, so they are checkpointed; the fixed imports are `MAPL_RestartSkip`, except `CLDTT`.
- The GMI-derived modules use no module of the GMI component.

## Cross-cutting concerns

- **Configuration:**
  - Enabling: `ENABLE_TR:` in Chemistry's `GEOS_ChemGridComp.rc`.
  - Tracer list: `TR_table::` in `TR_Registry.rc`.
  - Per-tracer keys (`TR_GridComp---<tracer>.rc`): `first_phase:`, `src_*` (`src_mode:`, `src_value:`, `src_add:`, `src_horiz:`, `src_vert:`, `src_species:`, `src_field_name:`), `mw:`, `surface_constraint_count:`, `regions_ExtData_entry:`, `snk_*` (`snk_mode:`, `snk_value:`, `snk_period:`, `snk_horiz:`, `snk_vert:`, `snk_decays_to:`), `loss_species:`, `GMI_*`, `GOCART_*`.
  - Component keys: `strict_tracer_timing:` in `TR_GridComp.rc` (barriers around each tracer, for timing only); `TR_DT:` (read by `OVP_init` for the overpass masks).
  - Restart files: named by `@MODELATMTR_INTERNAL_RESTART_FILE`, `@MODELATMTR_IMPORT_RESTART_FILE` in `AGCM.rc.tmpl` (`GEOSgcm_App`).
- **Dependencies:** `CMakeLists.txt` links `MAPL GMAO_mpeu Chem_Shared GEOS_Shared esmf`. From Chemistry's `Shared/Chem_Shared`: `WetRemovalMod`, `ConvectionMod`, `Chem_SettlingMod`, `DryDepositionMod`, `VegLaiMod`, `GmiTimeControl_mod`, `SZA_from_MAPL_mod`, `Chem_UtilMod`, `GmiPrintError_mod` and the `gmi_*.h` headers; from `Shared/Chem_Base`: `Chem_Mod`, `Chem_ArrayMod`, `Runtime_RegistryMod`; from GMAO_Shared: `OVP` (`GEOS_Shared`), `m_inpak90`, `m_die` (`GMAO_mpeu`).
- **ExtData:** `TR_ExtData.yaml` and `TR_ExtData.rc` name the input files for the source, mask and vegetation imports.
- **Testing:** none in this repository.

## Where to go next

- [`AGENTS.md`](../AGENTS.md): rules, status on this line, to-dos, known traps, build and test.
- The Chemistry parent: `../docs/ARCHITECTURE.md` and `../AGENTS.md` in the fixture (in `GEOSchem_GridComp`).
