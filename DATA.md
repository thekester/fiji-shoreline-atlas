# Data dictionary

## Beach inventory

The reviewed beach inventory contains 819 visually reviewed sectors in WGS 84 longitude and latitude. It includes 809 sectors in Fiji and 10 in Wallis and Futuna. Long bands were divided into sectors with the same combined footprint, yielding 819 Polygon or MultiPolygon features from 803 reviewed bands. [Reviewed beach inventory](https://fiji.tavenel.tech/data/fiji/fiji-reviewed-sandy-bands.geojson)

| Property | Meaning |
|---|---|
| `site_id` | Identifier of the mapped sector |
| `name`, `island` | Beach or island names where available |
| `review_status`, `review_method`, `geometry_source` | Status and provenance of the mapped outline |
| `area_m2`, `bounding_diagonal_m` | Polygon area in square metres and bounding-box diagonal in metres |
| `check_site_extent` | Flag for reviewing a sector's extent |

Use the polygons to locate beach sectors. Shoreline positions are measured along the transect lines in each site package. The inventory includes sectors with processing still in progress.

## Site catalogue

The release is a snapshot of the atlas results index. The map can show newer results as processing continues. [Live processing status](https://fiji.tavenel.tech/#progress-heading)

| Column | Meaning |
|---|---|
| `batch` | Processing batch. `naviti` identifies the original Naviti processing sites. `reviewed` identifies visually reviewed inventory sectors in Fiji and Wallis and Futuna. |
| `site_id`, `name`, `island` | Atlas site identifier, beach name where recorded, and island |
| `first_observation_utc`, `last_observation_utc` | Earliest and latest corrected observation across the site's transects, in UTC |
| `transects_with_series`, `transects_with_trend` | Number of transects with corrected observations and number with an estimated trend |
| `archive_path`, `atlas_url` | Directory in the ZIP archive and link to that site in the live atlas |

Use `batch` and `site_id` together to identify a site package. For `reviewed` rows, join the catalogue to the inventory on `site_id`. The original `naviti` sites use the geometry of the initial processing batch. Some IDs are shared across batches and some Naviti sites overlap sectors in the reviewed inventory. Account for overlap before pooling observations or counting beaches across the two batches.

## Files for each site

`series.csv` contains one row per satellite acquisition and a column per transect. The `dates` column gives timestamps with a UTC offset. Values are tide-corrected shoreline positions in metres along the transect, relative to its origin. Blank cells indicate a missing corrected observation. A scene can have blank values on every transect. The atlas chart displays offsets from the mean of each transect's available positions.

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

`transects.geojson` contains lines in WGS 84 longitude and latitude. Each feature's top-level `id` matches `transect_id` in the summary and the column name in the series. Join within the site package. A line is included when that transect has at least one corrected observation. Its properties are `observations` (count), `slope` (tan β), `trend` (m/year) and `review_required` (geometry flag).

`snapshot.json` records the snapshot time, counts, source URLs and SHA-256 checksums for the per-site files. The release also provides a checksum for the ZIP.

## Methods and interpretation

CoastSat extracts shorelines from Landsat 5, 7, 8 and 9 and Sentinel-2 imagery accessed through Google Earth Engine. The Fiji workflow restricts extracted shorelines to a 30 m buffer around each mapped beach and generates transects at 25 m spacing along a selected reference shoreline. [CoastSat](https://github.com/kvos/CoastSat)

Tidal correction adds the modelled FES2022b water level at the acquisition time divided by the estimated beach-face slope (tan β) to each raw position. The tidal prediction uses one location per site and the slope is estimated for each transect from the time series. [Slope method](https://doi.org/10.1029/2020GL088365)

The FES2022 Tide product was funded by CNES, produced by LEGOS, NOVELTIS and CLS and made freely available by AVISO. [AVISO citation guidance](https://www.aviso.altimetry.fr/en/data/products/auxiliary-products/global-tide-fes/release-fes22.html)

CNES, 2024. *FES2022 (Finite Element Solution) Tidal model* (Version 2024) [Data set]. CNES. [DOI 10.24400/527896/A01-2024.004](https://doi.org/10.24400/527896/A01-2024.004)

The ordinary least-squares trend requires at least 30 corrected observations spanning at least three years. A negative trend on a land-to-sea transect indicates landward movement. A positive trend indicates seaward movement. Check the orientation, observation period and individual positions when interpreting a trend. The map draws flagged transects with dashed lines. `geometry_flag=False` means the automatic geometry check raised no warning. The `qc_status` field still calls for visual review. The reported p-values are nominal values from the linear fit.

## Zenodo deposit

The simplest deposit pairs a frozen copy of the beach inventory with a versioned archive of the transects and time series.

| File | Contents |
|---|---|
| `README.md` | Dataset overview, coverage dates, how to join the files, methods, citation and the license for each part |
| `fiji-reviewed-sandy-bands.geojson` | Reviewed beach inventory for Fiji and Wallis and Futuna |
| `fiji-shoreline-atlas-v1.0.zip` | Site catalogue, snapshot manifest and per-site transects, corrected series and summaries |

The GitHub release packs the transects inside their site directories. Raw positions and modelled tide levels are retained as processing outputs. They can accompany the corrected series in a deposit when users need to audit the correction. The current release archive contains the corrected series.

Record source credits and license terms for the beach outlines and the processing outputs separately before depositing. The inventory metadata credits OpenStreetMap contributors (ODbL), Digital Earth Pacific and Sentinel-2. Zenodo can record multiple licenses when files have different terms. [OpenStreetMap attribution and license](https://www.openstreetmap.org/copyright) · [Zenodo license guidance](https://help.zenodo.org/docs/deposit/describe-records/licenses/)

The Pacific Rim and US East Coast datasets provide examples of distributing geometry alongside site time series. The CoastSeg deposit illustrates a separate, regional transect inventory. [Pacific Rim](https://zenodo.org/records/18368941) · [US East Coast](https://zenodo.org/records/18435286) · [CoastSeg](https://zenodo.org/records/11390980)
