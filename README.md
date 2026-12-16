# GloFAS Tutorials

Hands-on Jupyter notebook tutorials on the **Global Flood Awareness System (GloFAS)** of the
[Copernicus Emergency Management Service (CEMS)](https://emergency.copernicus.eu/).

The tutorials show how to access, analyse, visualise and evaluate GloFAS river discharge data
with Python, using [earthkit](https://earthkit.readthedocs.io) and data from the
[CEMS Early Warning Data Store (EWDS)](https://ewds.climate.copernicus.eu).
They are published as a Jupyter Book: https://ecmwf-training.github.io/glofas-tutorials/

## Tutorials

| Notebook | You will learn to |
|----------|-------------------|
| [Accessing GloFAS data](glofas-data-access.ipynb) | Register on the EWDS and download GloFAS data via the web interface, the CDS API and earthkit |
| [Evaluating GloFAS against observations](glofas-evaluation-observations.ipynb) | Map a river gauge onto the GloFAS network, compare simulated and observed discharge, compute performance metrics and flood thresholds |
| [Historical discharge and climatology](glofas-historical-climatology.ipynb) | Build monthly climatologies, percentiles and anomalies from the GloFAS historical simulation |
| [Medium-range forecasts](glofas-medium-range-forecast.ipynb) | Interpret GloFAS medium-range forecasts against the GloFAS flood thresholds and daily reference conditions, and check the consistency of successive forecasts |
| [Ensemble forecasts](glofas-ensemble-forecast.ipynb) | Visualise the 51-member ensemble, compute the probability of exceeding the GloFAS flood thresholds and map the dominant flood signal as in the GloFAS flood summary |
| [Seasonal forecasts](glofas-seasonal-forecast.ipynb) | Compute monthly means of the seasonal forecast, the probability of above- and below-normal conditions and the categories of the GloFAS seasonal outlook, and map the forecast soil wetness index |

New to GloFAS? Start with *Accessing GloFAS data* and continue in order.

## Requirements

- A free [EWDS account](https://ewds.climate.copernicus.eu), with the licence of the GloFAS
  datasets accepted, and your API token saved in `~/.cdsapirc` (see the first tutorial).
- Python 3.10 or later with the packages listed in [`requirements.txt`](requirements.txt).

Some EWDS requests take a long time to be processed. In these cases the notebooks also offer a
ready-made copy of the example data, so you can choose between running the request yourself
or continuing straight away. For your own region, location or dates, the data must be downloaded
from the EWDS.

## Run the notebooks

Online, without installation: open a notebook in the published book and click
**Launch → Binder** (not supported by ECMWF).

Locally, with conda:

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
notebooks, which is ignored by git.

## For contributors

This repository follows the ECMWF
[`jupyterbook-submodule-template`](https://github.com/ecmwf-training/jupyterbook-submodule-template).
External contributions are welcome as pull requests from forked repositories, as described in the
[codex guidelines](https://github.com/ecmwf/codex/blob/main/Guidelines/External-Contributions.md).
New notebooks should follow the layout of the template notebook of the
`jupyterbook-submodule-template` repository and be added to the table of
contents (`toc`) in [`myst.yml`](myst.yml).

### Build the Jupyter Book locally

```sh
# conda
conda create -y -n jupyter-build -c conda-forge python=3.12
conda activate jupyter-build
make conda-env-update

# or uv
uv venv .venv --python 3.12 && source .venv/bin/activate
make uv-env-update

# build and serve the book
make jupyter-book
```

### Quality assurance

```sh
make qa
```

runs the same static checks as the **Notebook QA** GitHub action (linting, formatting, notebook
metadata, licence and changelog). The action does not execute the notebooks, because their EWDS
requests take too long for CI (see `.github/notebook-qa.yml`): run them locally before a release, at
least with `RUN_REQUESTS = False`. Note that `make qa` fixes and reformats the notebooks in place:
review the changes with `git diff` afterwards.

### GitHub actions

- **Jupyter Book Deploy** builds the book and, on the `main` branch, deploys it to GitHub Pages.
- **Notebook QA** runs the quality assurance checks on the notebooks changed in a push or pull request.

Core components (`.github/`, `Makefile`, `setup.cfg`) can be synced from the template with
`make template-update`; review the changes with `git diff HEAD` before committing, and keep
`disabled_checks: - execute` in `.github/notebook-qa.yml`, which the update overwrites.

## Licence

Apache License 2.0, see [LICENSE](LICENSE).

## Credits

Developed by ECMWF for the Copernicus Emergency Management Service. The material was first
prepared for the hands-on training at the 5th International Conference on African Rivers
(ICAR 2026), Rabat, Morocco.
