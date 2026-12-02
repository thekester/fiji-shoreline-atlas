# Data dictionary

## Site catalogue

The release is a snapshot of the atlas results index. The map can show newer results as processing continues. [Live processing status](https://fiji.tavenel.tech/#progress-heading)

| Column | Meaning |
|---|---|
| `batch` | Processing batch. `naviti` identifies the original Naviti processing sites. `reviewed` identifies validated inventory sectors in the Fiji processing batch. |
| `site_id`, `name`, `island` | Atlas site identifier, beach name where recorded, and island |
| `first_observation_utc`, `last_observation_utc` | Earliest and latest corrected observation across the site's transects, in UTC |
| `transects_with_series`, `transects_with_trend` | Number of transects with corrected observations and number with an estimated trend |
| `archive_path`, `atlas_url` | Directory in the ZIP archive and link to that site in the live atlas |

## Files for each site

`series.csv` contains one row per satellite acquisition and a column per transect. The `dates` column gives timestamps with a UTC offset. Values are tide-corrected shoreline positions in metres along the transect, relative to its origin. Blank cells indicate a missing corrected observation. The atlas chart displays offsets from the mean of each transect's available positions.

`summary.csv` contains one row per generated transect.

| Column | Meaning |
|---|---|
| `site_id`, `transect_id` | Identifiers for the site and transect |
| `trend_m_per_year`, `trend_p_value` | Linear fit slope in metres per year and its nominal p-value |
| `beach_slope_tan_beta` | Estimated beach-face slope, expressed as the tangent of the slope angle |
| `slope_lower`, `slope_upper` | Lower and upper bounds returned by the slope estimator |
| `n_observations` | Number of usable corrected observations |
| `first_observation`, `last_observation` | First and last corrected observation for the transect |
| `geometry_flag`, `qc_status` | Geometry review flag and provisional quality status |

`transects.geojson` contains lines in WGS 84 longitude and latitude. Each feature's `id` matches the CSV transect ID. A line is included when that transect has at least one corrected observation. Properties include observation count, slope, trend and the `review_required` geometry flag.

## Methods and interpretation

CoastSat extracts shorelines from Landsat and Sentinel-2 imagery. Shoreline positions are measured along transects. Tidal correction uses the predicted FES2022 water level divided by the estimated beach-face slope. For a land-to-sea transect, a negative fitted trend indicates landward movement. A positive trend indicates seaward movement. [CoastSat](https://github.com/kvos/CoastSat) · [Slope method](https://doi.org/10.1029/2020GL088365)

The FES2022 Tide product was funded by CNES, produced by LEGOS, NOVELTIS and CLS and made freely available by AVISO. [AVISO citation guidance](https://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes/release-fes22.html)

CNES, 2024. *FES2022 (Finite Element Solution) Tidal model* (Version 2024) [Data set]. CNES. [DOI 10.24400/527896/A01-2024.004](https://doi.org/10.24400/527896/A01-2024.004)

The linear trend requires at least 30 corrected observations spanning at least three years. Check the observation period, geometry flag and individual positions when interpreting a trend. The map draws flagged transects with dashed lines.

The initial Naviti processing batch uses its own site geometries. Where a site has since been divided into smaller sectors in the reviewed inventory, the published series refers to the original processing site.

`snapshot.json` records the snapshot time, counts, source URLs and SHA-256 checksums for the per-site files. The reviewed polygon inventory is available separately. Its source credits include OpenStreetMap contributors under the Open Database License, Digital Earth Pacific and Sentinel-2. [Reviewed inventory](https://fiji.tavenel.tech/data/fiji/fiji-reviewed-sandy-bands.geojson) · [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/)
