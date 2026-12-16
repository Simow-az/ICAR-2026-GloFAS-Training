# GloFAS versions used in the tutorials

The tutorials are written for the period after the release of GloFAS v5 (10 December 2026). Where an
example still depends on GloFAS v4 data, the code is marked with a `GLOFAS-V5-UPDATE` comment. Search
for this marker when updating the tutorials.

| Tutorial | Data | Version used | Why | What to update |
|---|---|---|---|---|
| Accessing GloFAS data | control forecast issued 2026-12-13, Iberian Peninsula and SW France | v5 (`version_5_0`) | – | – |
| Evaluating GloFAS against observations | historical simulation | v5 (`version_5_0`) | – | – |
| Evaluating GloFAS against observations | river network (earthkit-hydro) | v4 (identical to the v5 river network and LDD) | v5 network not yet in earthkit-hydro | `ekh.river_network.load("glofas", "5")` when available |
| Evaluating GloFAS against observations | flood thresholds (Confluence) | v5 (`flood_threshold_glofas_v5_rl_*.nc`, published December 2026) | – | – |
| Historical discharge and climatology | historical simulation | v5 (`version_5_0`) | – | – |
| Historical discharge and climatology | river network (earthkit-hydro) | v4 | as above | as above |
| Medium-range forecasts | forecasts Jan–Apr 2026, historical reference | v4 (`version_4_0`) | forecasts of 2026 produced by GloFAS v4; reference must be the same version | new example with v5 forecasts and `GLOFAS_VERSION = "version_5_0"` |
| Ensemble forecasts | forecasts Jan–Feb 2026, historical reference, flood thresholds | v4 | as above | as above, plus the v5 thresholds (`flood_threshold_glofas_v5_rl_*.nc`); the v4 files are no longer listed on the Auxiliary Data page but still download from the same address (checked 2026-12-15) |
| Seasonal forecasts | seasonal forecast issued 2026-01, historical reference, seasonal reforecasts 2004-2023 | v4 | as above | as above |

Notes

- New EWDS forms since the v5 release (10 December 2026), checked 2026-12-14; all notebook requests
  were updated to them:
  - `cems-glofas-forecast`: `system_version` is `version_4_0`, `version_4_0_legacy` or `version_5_0` (no more `operational`);
    each forecast exists only for the version that produced it (`version_4_0`: v4 forecasts up to
    8 December 2026; `version_4_0_legacy`: v4 forecasts from 9 December 2026, produced for 10 months after
    the v5 release). Since 14 December 2026 a request may ask for one version only. New key
    `forcing` (`ecmwf_ifs`, or `ecmwf_aifs` with product type `aifs_single_forecast`, v5 only);
    `variable` is `average_river_discharge_in_the_last_24_hours` with `timespan: time_mean`; no
    `hydrological_model`; lead times only up to 360 h (15 days). Days 16–30 of the v4 forecasts are no
    longer on the EWDS. The tutorials therefore use 15 lead days.
  - `cems-glofas-subseasonal` (new EWDS dataset): sub-seasonal ensemble, 51 members, up to 46 days
    (days 1–15 from the medium-range ensemble); the sub-seasonal lead times were previously part of the
    medium-range product. Not used in the tutorials.
  - `cems-glofas-seasonal`: `system_version` `version_4_0` or `version_5_0`; `timespan` `time_mean` for
    discharge, `instantaneous` for the soil wetness index; no `hydrological_model`.
  - `cems-glofas-seasonal-reforecast`: deprecated since 10 December 2026 (API requests are refused); the
    seasonal reforecasts are now requested from `cems-glofas-seasonal` with the same keys as the forecasts
    and an earlier `year` (`hyear`/`hmonth` become `year`/`month`). For v4, January starts are available
    for 1981-2023 (checked 2026-12-15).
  - `cems-glofas-historical`: unchanged keys (`hydrological_model: lisflood` is still required);
    in all GloFAS forms the request value for the format labelled GRIB2 is now `data_format: grib`.
- GloFAS v5 and v4 historical simulations differ considerably in Morocco (mean 1990-1998, v5/v4): Oum
  Er-Rbia 0.1-0.25 along the main stem and 0.07 at the outlet, Sebou 0.2-0.45, Bou Regreg ~0.35,
  Loukkos 0.5-0.9, Moulouya 0.5-1.0. v5 includes transmission losses, which can be overestimated where
  the parameters are regionalised: on the lower Oum Er-Rbia the v5 discharge decreases steadily
  downstream (17.6 m3/s above Al Massira to 5.5 m3/s at the outlet). The Historical tutorial therefore
  uses the Sebou (v5 gains downstream as expected) instead of the Oum Er-Rbia. At station 6954 (the only
  observations available) v5 underestimates more than v4 (bias ratio 0.72 vs 0.84, KGE 0.63 vs 0.72,
  1990-1998).
- The GloFAS v5 historical simulation starts in 1980 (v4: 1979), as offered by the EWDS for
  `version_5_0`. The tutorials use 1980 as the first year of v5.
- EWDS data gap (checked 2026-12-07): the GloFAS v4 consolidated historical simulation on the EWDS has no
  field for the day starting 2024-12-31 (window ending 2025-01-01); the same day of 2023 is present. A
  request spanning that date (e.g. a seasonal forecast issued in December 2024) returns
  one day less; the notebooks handle this (missing dates show as gaps).
