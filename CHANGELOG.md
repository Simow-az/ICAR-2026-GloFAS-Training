# Changelog

## Unreleased

- Generalised the ICAR 2026 workshop material into GloFAS tutorials for all users.
- Restructured the repository following the ECMWF Jupyter Book submodule template
  (notebooks at the root with descriptive names, `img/`, `intro.md`, `requirements.txt`,
  Notebook QA workflow and `Makefile`).
- Rewrote all six tutorials with earthkit (data, transforms, hydro, plots), one settings cell per
  notebook, the real EWDS requests, and a ready-made copy of the data for slow requests
  (`RUN_REQUESTS = False`).
- Added a section on the time stamps of GloFAS data to the introduction: values are labelled with the
  end of their averaging window, and aggregations use `time_shift` in earthkit-transforms.
- Evaluation tutorial: station mapping by upstream area, KGE and its components, Joint Divergence
  Kling-Gupta Efficiency (JDKGE, used for GloFAS v5), NSE, return levels
  compared with the GloFAS flood thresholds, and a check of the time stamps of the observations.
- Historical tutorial: GloFAS v5 historical simulation, monthly climatology, percentiles, anomalies and
  annual maxima, catchment of the Sebou with earthkit-hydro.
- Medium-range, ensemble and seasonal forecast tutorials: daily reference percentiles, forecast
  consistency diagrams, probabilities of exceeding the GloFAS flood thresholds, monthly seasonal
  outlooks and the soil wetness index.
- Maintainer notes in `developer/` (GloFAS versions used, ready-made data files).
- Review of all tutorials (text, code and science): earthkit cache switched on in every notebook,
  downloads cached under names that include the settings (station, area, version, issue date),
  checks that the selected grid cell is the intended one, symmetric colour scales, statements in the
  text checked against the outputs, dataset citations completed (access date, attribution).
- Ready-made data hosted on ECMWF ecBox (`tutorials_glofas/`), read through a read-only session URL
  valid until December 2027.
- Updated for the new EWDS download forms of December 2026: one `system_version` per request
  (`version_5_0`, `version_4_0`, `version_4_0_legacy`), `forcing` for the forecasts, no
  `hydrological_model` for the forecast datasets, `data_format: grib`, and the new variable name
  `avg_dis` (previously `dis24`). The medium-range tutorials use the 15 days of the
  `cems-glofas-forecast` dataset; the sub-seasonal forecasts (`cems-glofas-subseasonal`) are mentioned
  but not covered. The data-access example is now a GloFAS v5 control forecast issued on
  13 December 2026 over the Iberian Peninsula and south-western France.
- Evaluation tutorial: uses the GloFAS v5 flood thresholds (published in December 2026), the same
  version as the evaluated historical simulation; the ensemble tutorial keeps the GloFAS v4 thresholds
  of its v4 forecasts. Source of the station observations stated.
- Operational methods: the medium-range tutorial compares the control forecast with the GloFAS flood
  thresholds (2, 5, 20 years); the ensemble tutorial maps the dominant flood signal as in the GloFAS flood
  summary (probabilities of at least 30, 50, 75%); the seasonal tutorial classifies the forecast with the
  method of the GloFAS seasonal outlook (mean rank of the members: categories 10/25/75/90; spread of the
  ranks: uncertainty 10/20) and its climatology of 20 years of seasonal reforecasts (2004–2023, 25 members per year), now part
  of the `cems-glofas-seasonal` dataset (the `cems-glofas-seasonal-reforecast` dataset is deprecated).

## ICAR 2026 workshop material (2026)

- Initial material prepared for the hands-on training at the 5th International Conference on
  African Rivers (ICAR 2026), Rabat, Morocco.
