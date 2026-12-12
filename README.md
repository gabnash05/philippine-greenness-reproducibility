# Reproduce the vegetation greenness paper

This directory accompanies *Clustering Vegetation Greenness Trajectories After Sharp Declines: A Sentinel-2 Study of 12 Philippine Sites*. The analysis uses the January–April 2019–2026 archive. The paper reports K = 2 as its main descriptive fit and uses K = 3 and K = 4 for comparison. Only the 19,839 episodes with usable observations at both follow-ups enter the clustering.

## Run the analysis

Download and extract [paper-analysis.zip](paper-analysis.zip) and open a terminal in the extracted directory. It includes the frozen Sentinel-2 archive and its provenance record, the analysis code, the exact dependency versions, the reporting configuration, and the tests. The run reads the frozen archive locally, so reproducing the results requires no Google Earth Engine account.

From the extracted directory, run these commands with Python 3.13.

```sh
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. Then run:

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s tests
python src/run_pipeline.py --all
```

The pipeline verifies the archive checksum before reading the grids. It writes regenerated tables and plots to `outputs/`, with an index, run manifest, and figure guide under `outputs/6-reporting/`.

## Check the reported results

The [run manifest](results/manifest.json) records the archive checksum, package versions, feature order, thresholds, seeds, and site holdouts. These files let readers check the results before running the analysis.

| Paper result | Saved evidence |
| --- | --- |
| Data coverage, eligible pairs, and episode totals | [Coverage by site and year](results/coverage.csv), [pair and drop counts](results/timing.csv), [follow-up availability](results/follow-up.csv), [run totals](results/manifest.json) |
| Paired one- and two-year shortfalls and their association with initial loss | [Paired shortfalls](results/paired-shortfalls.csv), [Spearman correlations](results/spearman.csv) |
| K selection, profile summaries, and stability | [K diagnostics](results/diagnostics.csv), [profile counts and centers](results/trajectory-profile-comparison.csv), [within-profile spread](results/spread.csv), [sampled silhouette by profile](results/silhouette-by-profile.csv), [seed agreement](results/seed-agreement.csv), [holdout shifts](results/holdout-shifts.csv), [holdout assignment distances](results/holdout-distances.csv) |
| K = 2 profile counts and shares | [By site](results/selected-profile-site-mix.csv), [by start year](results/selected-profile-year-counts.csv), [by site and start year](results/selected-profile-year-site-counts.csv) |

In the raw diagnostic and holdout tables, cluster IDs start at 0. Add 1 to obtain the paper's group number. Holdout assignment distances use each fold's standardized feature space. Center shifts use NDVI units.

The [2019 land-cover summary](results/land-cover-context.csv) supports the study-site descriptions. It counts mapped 10 m pixels in each 10 km square and records the source export for each square. These reference maps came from the [10m Annual Land Use Land Cover dataset](https://registry.opendata.aws/io-lulc/) by Impact Observatory, Microsoft, and Esri, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The trajectory fit uses the three NDVI differences listed in the manifest.

## Figures

[Figures as embedded in the final paper](figures/) are PNG exports numbered 01–15. The pipeline regenerates the data-driven results in Figs. 8–15. The [figure map](figures/README.md) identifies the corresponding output files. The archive contains the fixed grids used for the composites in Figs. 3–4. Fig. 2 uses a Natural Earth basemap, as cited in the paper.
