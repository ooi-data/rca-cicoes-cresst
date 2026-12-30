# Changelog

Changes to the RCA-CRESST data products, newest first, in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
format. A release needs at least one `Highlights` entry under `Unreleased`; entries that change a method or rule
cite its number in [docs/spec.md](docs/spec.md) (e.g. R14). `release-cresst` moves `Unreleased` under the version.

## [Unreleased]

### Highlights

## [v2026.12.0] - 2026-12-30

### Highlights

- Deployment corrections come from calibrationPipeline 1.5.0: 53 periods flagged corrected, with no interpolation
  between cruises (v2026.11.0 corrected 84 periods and interpolated). Sensor-fault periods it flags are now masked
  at `deploymentcorrected` (R24).
- Annotations harvested 2026-12-28. The 1442 ledger decisions were made by rule (298), LLM (989), in-session
  review (141) or a person (14); 108 carry human sign-off (`reviewed_by=human`) (R18).
- Known issue: the Axial Base shallow-profiler streams miss whole days on fixed clock boundaries (about 40–50 days a
  year for the fluorometer, 15–20 for the CTD) since 2015. The raw files are complete; the loss is in OOI's ingest.

### Added

- `deploymentcorrected` masks the periods the calibrationPipeline release flags as sensor faults (conductivity
  drop, nitrate drift, sensor failed until recovery), with salinity inheritance; each masked variable lists them in
  `calibration_masks` (R24).
- `<product>/recommended.zarr` and `.nc` in each release: a copy of the product's recommended level, so the best
  data have the same file name for every product (R38).

### Changed

- Deployment corrections come from `segments.csv` of the calibrationPipeline release (1.5.0), pinned by version
  and SHA-256: values change only in periods it flags corrected, so
  withheld calibrations and periods outside a calibration's validity keep OOI's values. Replaces the pinned
  commit of `outputs/deployments.json`, the status-3 cut-off and the interpolation between cruises (R24).
- Profiler products also carry the `advanced` level, so every product has `ooi` to `advanced`. Their pH is as at
  `hitl` (R17). `deploymentcorrected` stays shallow-profiler only until the corrections cover other products (R39).
- Ledger `status` values are `proposed` and `applied` (was `approved`): `applied` means the builds use the row.
  Human sign-off is recorded only by `reviewed_by=human` (R18).

## [v2026.11.0] - 2026-11-18

### Highlights

- Test release: the full build at every QC level, and the first with calibrationPipeline corrections. HITL ledger
  decisions are approved but not yet all reviewed by a person; `v2026.11.1` will be the reviewed release.
  Levels per product: profilers `ooi`, `qartod`, `hitl`, plus `deploymentcorrected` for the shallow profilers;
  fixed products `ooi` to `advanced`.
- Products are published as versioned releases under `cresst-easy-one-rca/releases/`, each with a manifest,
  release notes and a build report (R26–R37).
- QC levels replace the `_qf49_HITL` and `_phadv` suffixes: `ooi`, `qartod`, `hitl`, `advanced`,
  `deploymentcorrected` (section 6). A release can carry any subset of levels.
- Profiler CTD data are loop-edited and averaged in 1 dbar bins, as Argo and Sea-Bird processing do,
  instead of interpolated between the nearest samples (R5). So are the deep profilers' oxygen,
  chlorophyll and CDOM. pH, pCO₂ and nitrate are still interpolated (R6).

### Added

- `recommended` in `manifest.json` and the release notes: one level per product to use, the highest in the
  release (R38).
- `hitl_masks` attribute on every variable at `hitl` and above, listing the annotations that masked it (R25).
- `annotations.csv`, `ledger.csv` and `adjustments.csv` in each release (R31).
- `release`, `spec_version` and `git_commit` attributes on every file (R29).
- `deploymentcorrected` level: per-deployment corrections from cruise samples (R24).
  Covers salinity, oxygen and nitrate, 2015–2025; a deployment spanning two cruises is interpolated between them.
  Density is shifted for corrected salinity (TEOS-10).
- Deep-profiler chlorophyll, `flntu_x_mmp_cds_fluorometric_chlorophyll_a` (section 4). Ledger decision 5882 now
  names it, masking Axial deep chlorophyll from 2024-08-30 to 2025-08-07 (negative values).
- 2014 data (R2): fixed series from August–October 2014, and profiles where a 2014 profile index exists
  (`axial_base_deep` 134 casts, `axial_base` 47, `oregon_offshore` 1).

### Changed

- Oregon Shelf pH `source_note`: both stitched sensors are total scale (OOI `PHWATER_L2`), so the scale and
  seam caveats are dropped (R14).
- Releases are numbered `vYYYY.MM.N`, from `v2026.11.0` (R34).
- The release prefix is `cresst-easy-one-rca/`, matching Easy OneArgo. It was `cresst-one-easy-rca/`.
- Advanced pH flags are the `advanced` level, applied to every fixed product whose pH stream has flags, and not to
  profiler products (R17).
- `qartod` (formerly `basic`) no longer applies `config/adjustments.csv`; adjustments start at `hitl` (section 6).
- The salinity inheritance list is read from the OOI preload database (R20); the masks it produces are unchanged.
- Sites and instruments are read from `config/sites.csv` (section 3).
- Casts crossing midnight on 31 December are whole, not cut at the year boundary (R3).
- `oregon_shelf_seafloor` pH at `hitl` and above masks the 47 HITL fail/suspect windows on the archived
  `PHSEND103` sensor (2014–2025, about half its record) (R14).

## [v2026.10] - 2026-10-23

### Highlights

- The 2026-10-23 build, migrated into the versioned layout: `_qf49_HITL` files are `hitl`, `_qf49_HITL_phadv`
  files are `advanced`. Specification 0.1.
