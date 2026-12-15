# Fiji Shoreline Atlas

Fiji Shoreline Atlas presents satellite-derived shoreline change along selected sandy beaches in Fiji and Wallis and Futuna. It is an independent research project by Théophile Avenel. [Explore the atlas](https://fiji.tavenel.tech/)

## Study coverage

![Map of 809 reviewed beach sectors in Fiji, with a Rotuma inset and transect bearings by region](figures/fiji-coverage.png)

The figure shows the Fiji coverage of the v1.0 dataset. The download below is the v0.7.0 release.

## Download the data

The **13 December 2026** snapshot covers **686 site packages** and **12,722 transects** with FES2022 tide-corrected observations. Fiji accounts for 676 packages and 12,348 transects, including the original Naviti batch. Wallis and Futuna accounts for 10 packages and 374 transects. Observations span 6 December 1990 to 11 December 2026 (UTC).

| Resource | Contents |
|---|---|
| [Data release v0.7.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.7.0) | Corrected time series, transect geometries, summaries and checksums |
| [Previous release v0.1.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.1.0) | Initial Naviti snapshot |
| [Previous release v0.2.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.2.0) | 2 December data snapshot |
| [Previous release v0.3.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.3.0) | 4 December data snapshot |
| [Previous release v0.4.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.4.0) | 5 December data snapshot |
| [Previous release v0.5.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.5.0) | 9 December data snapshot |
| [Previous release v0.6.0](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.6.0) | 10 December data snapshot |
| [Site catalogue](data/sites.csv) | Site IDs, observation dates, transect counts and links to the atlas |
| [Reviewed beach outlines](https://fiji.tavenel.tech/data/fiji/fiji-reviewed-sandy-bands.geojson) | 809 reviewed beach sectors in Fiji and 10 in Wallis and Futuna |

Find a site in the catalogue, then open its `archive_path` inside the ZIP. Each site directory contains `series.csv`, `summary.csv` and `transects.geojson`. [Data dictionary](DATA.md) · [White Sandy Beach example](https://fiji.tavenel.tech/?vue=fes2022&site=naviti%2Ffji-osm-263581819)

The release includes the sectors processed by the snapshot date and the original Naviti sites. Use `batch` and `site_id` together to identify a result and check for overlap between the batches before counting beaches.

The positions and trends are provisional satellite estimates. Check observation coverage and transect geometry before using them in an analysis.

## Citation and credits

Avenel, T. (2026). *Fiji Shoreline Atlas, tide-corrected shoreline time series* (v0.7.0) [Data set]. [Versioned release](https://github.com/thekester/fiji-shoreline-atlas/releases/tag/v0.7.0)

Shorelines are extracted with CoastSat by Kilian Vos and colleagues and corrected for tidal effects using FES2022. [CoastSat paper](https://doi.org/10.1016/j.envsoft.2019.104528) · [Official CoastSat portal](https://coastsat.space/)

The FES2022 Tide product was funded by CNES, produced by LEGOS, NOVELTIS and CLS and made freely available by AVISO. [AVISO citation guidance](https://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes/release-fes22.html)

CNES, 2024. *FES2022 (Finite Element Solution) Tidal model* (Version 2024) [Data set]. CNES. [DOI 10.24400/527896/A01-2024.004](https://doi.org/10.24400/527896/A01-2024.004)

The site mapping draws on OpenStreetMap contributors. The reviewed inventory lists its additional imagery sources in its metadata. [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)
