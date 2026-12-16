# Ready-made data files

With `RUN_REQUESTS = False` the tutorials read ready-made copies of the data from `PREPARED_DATA_URL`.
Each file has the same content and structure as the result of the EWDS requests in the notebook, so the rest of the notebook
runs unchanged in both modes.

## Hosting

- The files are in the folder `tutorials_glofas/` of the ICAR2026 ecBox site
  (`https://sites.ecmwf.int/ecbox/ICAR2026/`), together with `SHA256SUMS`.
  The ecBox site itself is private.
- The notebooks read them through a **session URL** created by the site owner for that folder:
  `https://sites.ecmwf.int/ecbox/ICAR2026/s/session/<session id>/tutorials_glofas/`. It is read-only
  (uploads are refused) and limited to `tutorials_glofas/` (the rest of the site is refused), and it
  works without a login, so it can be used in public notebooks.
- The session URL is valid until **December 2027**. Before it expires, ask the site owner for a new
  session URL and replace `PREPARED_DATA_URL` in all six notebooks. The link also stops working if the
  site or the folder is deleted, if the site passes its retention date, or if the site's master token is
  rotated.
- ecBox is meant for ad-hoc file sharing, not as a permanent archive: move the files to a long-term
  location when one is available.
- The maintainers keep a master copy of the files. To replace a file, upload it to the same name in
  `tutorials_glofas/`, update `SHA256SUMS`, and check all files (with `PREPARED_DATA_URL` set in the shell to the value in the notebooks, ending with `/`):

  ```bash
  curl -s -O "${PREPARED_DATA_URL}SHA256SUMS"
  for f in $(awk '{print $2}' SHA256SUMS); do curl -s -f -O "${PREPARED_DATA_URL}$f"; done
  sha256sum -c SHA256SUMS
  ```

The files were produced from EWDS downloads or, where noted, from the data prepared for the ICAR 2026
training ("ecBox copy" in the table).

| File | Tutorial | Size | Content | Source | Status |
|---|---|---|---|---|---|
| `glofas-forecast_control_2026-12-13_iberia.grib` | Accessing GloFAS data | 1.4 MB | GloFAS v5 control forecast issued 2026-12-13, 15 lead days, Iberian Peninsula and south-western France (GRIB2, `avg_dis`) | EWDS `cems-glofas-forecast` (`version_5_0`) | final |
| `glofas-historical_station-6954_1990-2003.nc` | Evaluation | 0.7 MB | GloFAS v5 historical simulation around station 6954, 1990-2003 | EWDS `cems-glofas-historical` (`version_5_0`) | final |
| `glofas-v5-thresholds_station-6954.nc` | Evaluation | 47 kB | GloFAS v5 flood thresholds (1.5, 2, 5, 10, 20, 50, 100, 200 and 500 years) around station 6954 | Confluence (GloFAS auxiliary data, `flood_threshold_glofas_v5_rl_*.nc`) | final |
| `glofas-historical_morocco_daily.nc` | Historical | 207 MB | GloFAS v5 daily historical simulation, Morocco, 1980-01-02 to 2026-09-01 (valid_time = end of window) | EWDS `cems-glofas-historical` (`version_5_0`) | final; could be cropped to the Sebou basin to reduce size |
| `glofas-forecast-control_loukkos_2026-01-01_2026-04-30.nc` | Medium-range | 1.4 MB | control forecasts, one per day, 15 lead days (`avg_dis`) | ecBox copy (identical to EWDS), cut to 15 lead days | final |
| `glofas-historical-v4_loukkos_1991-2020_2026.nc` | Medium-range | 5.5 MB | v4 historical simulation, 1991-2020 and 2026 | ecBox copy (1991-2020), EWDS (2026) | final |
| `glofas-forecast-ensemble_loukkos_2026-01-10_2026-02-10.nc` | Ensemble | 20 MB | control + 50 perturbed members, 15 lead days (`avg_dis`) | ecBox copy, cut to 15 lead days | final |
| `glofas-v4-thresholds_loukkos.nc` | Ensemble | 24 kB | GloFAS v4 flood thresholds (2, 5, 20 years), for the v4 forecasts of the example | Confluence (`flood_threshold_glofas_v4_rl_*.nc`) | final |
| `glofas-seasonal_2026-01_sebou-loukkos_discharge.grib` | Seasonal | 63 MB | seasonal forecast issued 2026-01-01, 51 members, 123 lead days (`avg_dis`) | EWDS `cems-glofas-seasonal` | final |
| `glofas-seasonal_2026-01_sebou-loukkos_swi.grib` | Seasonal | 63 MB | soil wetness index of the same forecast | EWDS `cems-glofas-seasonal` | final |
| `glofas-historical-v4-monthly_sebou-loukkos_1991-2020.nc` | Seasonal | 3 MB | monthly means of the v4 historical simulation, 1991-2020 | ecBox copy | final |
| `glofas-historical-v4_sebou-loukkos_2026-01_2026-05.nc` | Seasonal | 0.6 MB | daily v4 historical simulation, 2026-01-02 to 2026-06-01 | EWDS `cems-glofas-historical` | final |
| `glofas-seasonal-reforecast-v4-monthly_sebou-loukkos_2004-2023-01.nc` | Seasonal | 22 MB | monthly means (January to April, by `lead_month`) of the v4 seasonal reforecasts started on 1 January 2004-2023, 25 members up to 2016 and 51 from 2017 (missing members are NaN) | EWDS `cems-glofas-seasonal` (`year` 2004-2023), reduced with the notebook's steps | final |

The ecBox files are EWDS downloads in NetCDF format, which keeps longitudes from 0 to 360 (GRIB files are
decoded by earthkit with longitudes from -180 to 180). The ready-made files derived from them were converted
with the same `standard_grid()` function as in the notebooks (longitudes from -180 to 180, coordinates
rounded to 0.001 degrees). Their times are as delivered by the EWDS: `valid_time` is the end of the
24-hour window.

Since the new EWDS forms of December 2026, the forecast and seasonal discharge is delivered as `avg_dis`
(previously `dis24`), and the medium-range forecasts have lead times up to 15 days (360 hours). The
medium-range ready-made files were cut to the first 15 lead days and their variable renamed to `avg_dis`;
the values are unchanged. The seasonal discharge file was downloaded again with the new form: its values are
identical to the earlier `dis24` file.

The evaluation tutorial now derives its EWDS request area from the station (5 x 5 cells, longitudes
-5.525 to -5.325). The two ready-made files of that tutorial were cut with the earlier, larger box (5 x 6 cells,
down to -5.575): they contain the same values on the common cells, and the selected cell is the same, so the
results are identical. Regenerate them with the new box only if the files must match the request exactly.

The observations of station 6954 used in the evaluation tutorial are stored in the repository
(`data/`), not with the ready-made files.

Before publishing, check that every file is reachable at `PREPARED_DATA_URL` (last checked on
16 December 2026: all 13 files download without a login and match `SHA256SUMS`), and run all notebooks
with `RUN_REQUESTS = False`.
