# Spatial Data

R exercise code for working with spatial data: static and interactive maps, vector and raster data, and spatial statistics, written while studying geospatial analysis in R in April 2022.

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)

## About

A personal study collection. Each file is named after a course or lesson and holds the R code written for its exercises, saved step by step as it was refined. The files have no extensions but are plain R. The exercises use course-provided data (for example house sales, NYC street trees, parks and neighborhoods shapefiles, a tree canopy raster and US college locations), which is not included in this repository.

## Repository at a glance

| | |
|---|---|
| Created | April 13, 2022 |
| Last content update | April 28, 2022 |
| Commits (before this README) | 209 |
| Main language | R (files have no extensions) |
| License | MIT |
| Status | Archived learning project, no longer maintained |

## What's inside

| File | What it covers |
|---|---|
| `Introduction to Spatial Data` | Basemaps with `ggmap`, point, path and polygon layers, `sp` spatial objects, rasters, census tracts with `tigris`, and thematic maps with `tmap` and color scales |
| `Useful get_map() and ggmap() options` | Map types and sources for `get_map()`, `base_layer` and faceting in `ggmap()`, and `qmplot()` |
| `Spatial Analysis with sf and raster in R` | Reading shapefiles and rasters, `sf` data frames with `dplyr`, computing areas, and working with single- and multi-band rasters |
| `Spatial Statistics in R` | Point patterns with `spatstat` (Poisson, Thomas and Strauss processes, quadrat tests, nearest-neighbor distances), area data with `spdep` (neighbors and Moran's I), cartograms, standardized morbidity ratios with `epitools`, and GLM and `R2BayesX` models |
| `Interactive Maps with leaflet in R` | `leaflet` maps, provider tiles, setting the view, markers, circle markers with popups, and search controls from `leaflet.extras` |
| `LICENSE` | MIT license |

## Topics covered

- Static maps on basemaps with `ggmap` and `ggplot2`
- Vector data with `sp` and `sf`, raster data with `raster` and `rasterVis`
- Thematic mapping with `tmap`, `RColorBrewer`, `viridisLite` and `classInt`
- Spatial point pattern analysis and area-level spatial statistics
- Interactive web maps with `leaflet`

R packages seen in the code: `ggmap`, `ggplot2`, `sp`, `rgdal`, `rgeos`, `sf`, `raster`, `rasterVis`, `tigris`, `tmap`, `RColorBrewer`, `classInt`, `viridisLite`, `dplyr`, `spatstat`, `spdep`, `cartogram`, `epitools`, `R2BayesX`, `leaflet`, `leaflet.extras`, `htmltools`.

## Getting started

These are reference snippets rather than a runnable project. To try one, copy it into RStudio, install the packages it loads with `install.packages()`, and supply your own data in place of the course datasets. Note that `rgdal` and `rgeos` have since been retired from CRAN; `sf` and `terra` cover the same ground today. Recent versions of `ggmap` also need an API key (Google or Stadia Maps) to download basemaps.

## Commit history

All work happened over about two weeks in April 2022, written directly in the GitHub editor, hence the many small commits:

- **Apr 13-18:** `get_map()`/`ggmap()` options and the introduction to spatial data.
- **Apr 19-22:** Spatial analysis with `sf` and `raster`.
- **Apr 24-25:** Spatial statistics.
- **Apr 26-28:** Interactive maps with `leaflet`.

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
