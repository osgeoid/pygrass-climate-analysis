# Climate analysis with PyGRASS

A tutorial series by [OSGeo Indonesia](https://osgeo.id/) on climate analysis with [GRASS](https://grass.osgeo.org/) 8.5
driven from Python, mostly through its pygrass library. The study case is daily
[AgERA5](https://cds.climate.copernicus.eu/datasets/sis-agrometeorological-indicators?tab=overview) weather for Nusa
Tenggara Timur (NTT), Indonesia.

**Read it at [osgeo.id/pygrass-climate-analysis](https://osgeo.id/pygrass-climate-analysis/)**, in English or Bahasa Indonesia.

| | Chapter | Bab |
|---|---|---|
| 1 | [Setup and data planning](en/01-setup-and-data-planning.ipynb) | [Persiapan dan perencanaan data](id/01-setup-and-data-planning.ipynb) |
| 2 | [GRASS for climate data](en/02-grass-for-climate.ipynb) | [GRASS untuk data iklim](id/02-grass-for-climate.ipynb) |
| 3 | [Importing the record and checking it](en/03-import-and-qc.ipynb) | [Mengimpor rekaman data dan memeriksanya](id/03-import-and-qc.ipynb) |
| 4 | [Reference evapotranspiration in GRASS](en/04-reference-et.ipynb) | [Evapotranspirasi acuan di GRASS](id/04-reference-et.ipynb) |
| 5 | [The Evaporative Demand Drought Index](en/05-eddi.ipynb) | [Evaporative Demand Drought Index](id/05-eddi.ipynb) |
| 6 | [Analysis and communication](en/06-analysis-and-communication.ipynb) | [Analisis dan komunikasi](id/06-analysis-and-communication.ipynb) |
| 7 | [When the rains start](en/07-rainy-season-onset.ipynb) | [Kapan hujan dimulai](id/07-rainy-season-onset.ipynb) |

## Who it is for

Readers at home with Python and with climate or GIS data, but new to GRASS. Each chapter builds on the ones before it.

## Running the chapters

1. Create the environment: `conda env create -f environment.yml` (GRASS 8.5 from conda-forge). Chapter 1, section 2,
   covers Windows, where the series was written and tested, and Linux and macOS.
2. Edit the `paths` section of [`config.yml`](config.yml). Downloads, the GRASS database and outputs must go to local
   folders outside any cloud-synced folder; set `agera5_archive` to `null` unless you have a local AgERA5 archive.
3. For downloads from the Copernicus Climate Data Store you need a free account and a `.cdsapirc` file (Chapter 1,
   section 5).
4. Open the notebooks in `en/` or `id/` with the `climate` kernel and run them in order. They import the small helper
   package in `src/pgca/` (starting GRASS, staging AgERA5, ET0, EDDI, rainy-season onset, previews); each chapter
   finds it by itself.

The notebooks are stored with the outputs of the author's run; running them replaces those outputs with yours.

## Where the numbers come from

Every number in the chapters comes from a cell output in the same chapter or from a row of the sources page
([English](en/sources.qmd), [Bahasa Indonesia](id/sources.qmd)), which says how it was measured or where it was read.

## Repository layout

| Path | What it holds |
|---|---|
| `en/`, `id/` | the chapters as executed notebooks, the landing pages and the sources pages, in English and Bahasa Indonesia |
| `src/pgca/` | the helper package the chapters import |
| `config.yml`, `environment.yml` | settings read by every chapter, and the conda environment |
| `_quarto.yml`, `index.qmd`, `assets/` | the website, in the structure and style of [osgeo.id](https://osgeo.id/) |
| `.github/` | the workflow that builds and publishes the website |

The website is built by GitHub Actions with [Quarto](https://quarto.org/) alone: the notebooks already hold their
outputs, so publishing needs neither GRASS nor the data.

## Maintainer and licence

Maintained by Benny Istanto for OSGeo Indonesia. Questions and corrections:
[issues](https://github.com/osgeoid/pygrass-climate-analysis/issues).

Licensed under the [Mozilla Public License 2.0](LICENSE). AgERA5 data are from the Copernicus Climate Change Service
(CC-BY licence; see Chapter 1, section 4).
