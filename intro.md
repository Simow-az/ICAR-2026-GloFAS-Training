# GloFAS Tutorials

![Copernicus Emergency Management Service](img/header.PNG)

The **Global Flood Awareness System (GloFAS)** is the global component of the flood monitoring and
forecasting service of the [Copernicus Emergency Management Service (CEMS)](https://emergency.copernicus.eu/).
GloFAS provides river discharge historical simulations (reanalysis), medium-range, sub-seasonal and seasonal forecasts for the world's large river basins. Its river
discharge data are free and openly available from the
[CEMS Early Warning Data Store (EWDS)](https://ewds.climate.copernicus.eu).

This Jupyter Book contains hands-on tutorials showing how to access, analyse, visualise and
evaluate GloFAS data with Python. The tutorials use [earthkit](https://earthkit.readthedocs.io),
the ECMWF Python toolkit for accessing, processing and plotting weather, climate and
hydrological data.

## Tutorials

::::{grid} 1 1 2 3

:::{card} Accessing GloFAS data
:link: glofas-data-access.ipynb
Create an EWDS account and download GloFAS data through the web interface, the CDS API and earthkit.
:::

:::{card} Evaluating GloFAS against observations
:link: glofas-evaluation-observations.ipynb
Map a river gauge onto the GloFAS river network, compare simulated and observed discharge and
compute performance metrics and flood thresholds.
:::

:::{card} Historical discharge and climatology
:link: glofas-historical-climatology.ipynb
Build monthly climatologies, percentiles and anomalies from the GloFAS historical simulation.
:::

:::{card} Medium-range forecasts
:link: glofas-medium-range-forecast.ipynb
Interpret GloFAS medium-range forecasts against the GloFAS flood thresholds and daily reference
conditions from the historical simulation, and check the consistency of successive forecasts.
:::

:::{card} Ensemble forecasts
:link: glofas-ensemble-forecast.ipynb
Visualise the 51-member GloFAS ensemble, compute the probability of exceeding the GloFAS flood
thresholds and map the dominant flood signal as in the GloFAS flood summary.
:::

:::{card} Seasonal forecasts
:link: glofas-seasonal-forecast.ipynb
Compute monthly means of the GloFAS seasonal forecast, the probability of above- and below-normal
river discharge and the anomaly and uncertainty categories of the GloFAS seasonal outlook, ranked in 20
years of seasonal reforecasts as in the operational products, and map the forecast soil wetness index.
:::

::::

The tutorials use example locations in Morocco, but every notebook defines its region, location
and period in a single configuration cell, so you can apply the same workflow to any river
basin in the world.

:::{note}
These tutorials were first developed by ECMWF for the hands-on training at the 5th International
Conference on African Rivers (ICAR 2026) and have since been generalised for all GloFAS users.
For more information on GloFAS see the [GloFAS website](https://global-flood.emergency.copernicus.eu)
and the [CEMS-Flood documentation](https://confluence.ecmwf.int/display/CEMS).
:::

## Before you start

- Register for a free account on the [Early Warning Data Store](https://ewds.climate.copernicus.eu)
  and accept the licence of the GloFAS datasets you want to use. The first tutorial shows how.
- Install the Python environment (see [Installation](#installation) below), or run the notebooks
  online with Binder (**Launch → Binder** at the top of each tutorial; not supported by ECMWF).
- Some data requests can take a long time to be processed by the EWDS. In these cases the
  tutorials also offer a ready-made copy of the example data, so that you can continue straight
  away. For your own region, location or dates, the data must be downloaded from the EWDS.

(installation)=
### Installation

Download the tutorials, with git or as a ZIP file from the
[GitHub repository](https://github.com/ecmwf-training/glofas-tutorials):

```sh
git clone https://github.com/ecmwf-training/glofas-tutorials.git
cd glofas-tutorials
```

Then create the Python environment (Python 3.10 or later) with conda:

```sh
conda env create -f environment.yml
conda activate glofas-tutorials
jupyter lab
```

or with uv:

```sh
uv venv .venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
jupyter lab
```

Files downloaded or produced by the notebooks are written to a `downloads/` folder next to the
notebooks.

(time-stamps)=
## Time stamps of GloFAS data

GloFAS river discharge is an **average over a time window**: 24 hours for GloFAS (6 hours for
EFAS, the European Flood Awareness System). Following the convention of the operational CEMS-Flood
products, these tutorials always label a value with the **end of its averaging window** (the
*validity time*, `valid_time`). For example, the daily value at `2026-02-15 00:00` is the mean
discharge from 14 February 00 UTC to 15 February 00 UTC.

Keep this in mind in two situations:

- **Requesting historical data.** In the EWDS request of the historical simulation, the `year`,
  `month` and `day` keys select the **start** of the 24-hour window: requesting 1 January returns
  the value valid at 00 UTC on 2 January. The GRIB files store both the start and the end of the
  window; earthkit labels the data with the start (`forecast_reference_time`) by default, so the
  tutorials open them with `to_xarray(time_dims=["valid_time"])` to use the validity time.
- **Aggregating in time.** The discharge that flowed during January is the mean of the daily values
  valid from 2 January to 1 February, 00 UTC. Grouping the values by the calendar month of their valid
  time would instead include 1 January, which is the discharge of 31 December, and leave out
  1 February. The tutorials therefore aggregate with `time_shift={"days": -1}` in
  earthkit-transforms: before grouping, each value is moved back by one day to the start of its
  window, so it is counted in the month in which the water flowed. The data and their time labels are
  not changed. In xarray, the same result is given by
  `resample(valid_time="MS", closed="right", label="left")`.

:::{note}
The shift must not be longer than the time step of the data. For EFAS 6-hourly data, use
`time_shift={"hours": -6}`: a shift of one day would move the values valid at 06, 12 and 18 UTC on
the first day of a month into the previous month.
:::

For forecasts, the validity time is the forecast base time plus the lead time (`step`): the value
at lead time 24 hours is the mean discharge over the first 24 hours of the forecast.
