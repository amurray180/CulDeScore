# CulDeScore
As of now the limits of what counts within a res 8 h3 hexagon is 1500m of road along with 10 intersections nodes in the 'pilot' mode.

Intersections are consolidated at 10m 

CNN square is 500m x 500m

bins for scoring are: [-1.0, -0.5), [-0.5, -0.2), [-0.2, 0.2), [0.2, 0.5), [0.5, 1.0] (right=False, include_lowest=True)


# CulDeScore

**CulDeScore** is a spatial street-network pipeline that quantifies neighborhood layout on a symmetric $[-1, +1]$ scale—from strongly dendritic cul-de-sac pods ($-1$), through mixed/hybrid fabric ($0$), to permeable gridded blocks ($+1$)—using Census boundaries, OpenStreetMap extracts, H3 Resolution 8 hexagons, and paired $256 \times 256$ CNN tiles (`bw/` and `rgb_topo/`). It supports both a **5-metro pilot** (`MODE = "pilot"`) and **all 387 U.S. MSAs** (`MODE = "all_us"`), producing per-metro GeoPackages, master feature tables, inverse-probability weighted labeling samples, and tabular inputs for ordinal logit and CNN benchmarking.

## How It Works

1. **Urban query masks (`data/msa_masks/`)**: Clips 2026 UAC20 urbanized polygons to each MSA, buffers by $1{,}500\text{ m}$ in UTM, and exports reusable GeoJSON masks. Also filters out areas with not enough roads or intersections. So if an hexagon only contains forest, its removed. Or if a hexagon only contains a highway, its removed.
2. **Graph extraction & consolidation (`data/networks/`, `data/networks_cons/`)**: Uses `osmium` against Geofabrik `.osm.pbf` extracts (batched for national runs), filters to local/collector/surface arterial ways, drops `access=private` and `area=yes` edges, simplifies, and consolidates divided-arterial/median intersections (`tolerance = 10` m, `dead_ends = True`).
3. **H3 & routing metrics (`data/combined_v2/`)**: Aggregates global node topology, clipped edge length, residential share (`frac_residential`), 4-fold orientation order (`orient_order_r4`), boundary crossings per km, and NetworkX shape/circuity features onto H3 Res 8 cells (with aligned $1\text{ km} \times 1\text{ km}$ square crops).
4. **Scoring, stratification & CNN tiles (`data/cnn_tiles_v2/`)**: Computes legacy `v1` baselines (`culdescore_geo`, `culdescore_lin`) alongside recalibrated `culdescore_v2`, assigns symmetric sampling bins (`[-1, -0.5)`, `[-0.5, -0.2)`, `[-0.2, 0.2)`, `[0.2, 0.5)`, `[0.5, 1]`), renders paired road/topology PNGs, and exports `labeling_sample_{MODE}.csv`.

## Quick Start

### 1. Environment Setup (recommended)

Geospatial stacks easily hit `PROJ` or `NumPy`/`scikit-learn` ABI mismatches when `pip` wheels are mixed into Anaconda's base environment. Use a dedicated `conda-forge` environment via `micromamba` and register its Jupyter kernel:

```bash
brew install micromamba

micromamba create -y -r ~/micromamba -n culdescore -c conda-forge \
  python=3.12 geopandas osmnx "h3-py>=4.1" contextily matplotlib pillow \
  folium mapclassify scikit-learn ipykernel

micromamba run -r ~/micromamba -n culdescore \
  python -m ipykernel install --user --name culdescore --display-name "Python (culdescore)"

```

### 2. Data Inputs

* **Boundaries**: Place Census TIGER/Line files in `data/2026_CBSA/` and `data/2026_UAC/`.
* **OSM extracts**: For `MODE = "all_us"`, download the national PBF into `data/pbf/us-latest.osm.pbf` (for `MODE = "pilot"`, state PBFs in `data/pbf/` are supported as a fallback):
```bash
curl -fL --retry 3 -o data/pbf/us-latest.osm.pbf \
  https://download.geofabrik.de/north-america/us-latest.osm.pbf

```



### 3. Run the Pipeline

Open `CulDeScore_Pipeline.ipynb`, select **Python (culdescore)**, and verify `sys.executable` points to the `culdescore` interpreter before running:

* Run **Cell 1** (PROJ safeguard) first after every kernel restart.
* Set `MODE = "pilot"` in **Cell 2** to validate consolidation and scoring on the 5 pilot metros before flipping to `"all_us"`.
* **Cells 4–6** are resumable (`SKIP_EXISTING = True`); **Cell 7** generates choropleths, histograms, and $3 \times 3$ tile checks on keyless `Esri` basemaps.

## Outputs & Repository Notes

* `data/combined_v2/features/{cbsafp}_features.csv` — resumable per-metro tabular features.
* `data/combined_v2/{cbsafp}_combined.gpkg` — `h3_res8` and `cnn_1km_squares` layers.
* `data/combined_v2/all_{MODE}_h3_features.csv` — cross-metro master table.
* `data/combined_v2/labeling_sample_{MODE}.csv` — stratified sample with `bin_population`, `bin_sampled`, and `sample_weight`.
* Ignore large artifacts in `.gitignore`: `data/pbf/`, `data/networks/`, `data/networks_cons/`, `data/msa_masks/`, `data/cnn_tiles_v2/`, and `data/combined_v2/*.gpkg`.

---

## Scoring Formulas

Both **v1** and **v2** compute a weighted combination $s \in [0, 1]$ across three normalized street-network dimensions and map it onto $[-1, +1]$ via:

$$\text{CulDeScore} = 2s - 1$$

Cells passing `density_ok` receive a score; cells below that gate are left as `NaN`.

### Baseline v1 (`culdescore_geo` & `culdescore_lin`)

* **Inputs:**
* $c_0 = \operatorname{clip}(\text{cnr}, 0, 1)$ (intersection share of real nodes)
* $d_0 = \operatorname{clip}\!\left(\frac{\text{inv\_sinuosity} - 0.65}{1.0 - 0.65}, 0, 1\right)$ (chord-to-length directness above `SIN_MIN_INV`)
* $b_0 = \operatorname{clip}\!\left(\frac{\text{boundary\_crossings\_per\_km}}{6.0}, 0, 1\right)$ (perimeter exits relative to `B_REF_V1`)


* **Geometric mean (`culdescore_geo`):** $s_{\text{geo}} = c_0^{0.40}\, d_0^{0.25}\, b_0^{0.35}$ when all three are $> 0$, else $0$; then $2 s_{\text{geo}} - 1$.


* **Linear baseline (`culdescore_lin`):** $2(0.40\, c_0 + 0.25\, d_0 + 0.35\, b_0) - 1$.


* **Why it was replaced:** Cul-de-sac stems still attach at 3-way T-junctions (keeping `cnr` near $0.50$), short clipped curves stay near $1.0$ in `inv_sinuosity`, and any single zero collapses `culdescore_geo` straight to $-1.00$.



### Recalibrated v2 (`culdescore_v2`)

* **Inputs:**
* $c_{\text{deg}} = \operatorname{clip}\!\left(\frac{\text{mean\_real\_degree} - 1.5}{4.0 - 1.5}, 0, 1\right)$ (mean_real_degree average number streets meeting at a node (1, 3, 4, 4+)
* $d_{r4} = \operatorname{clip}(\text{orient\_order\_r4}, 0, 1)$ (How gridlike/squared off street are ranging between 0 & 1)
* $b_{v2} = \operatorname{clip}\!\left(\frac{\text{boundary\_crossings\_per\_km}}{8.0}, 0, 1\right)$ (how often streets cross the outer edge of the h3 hexagon)


* **Floored geometric mean:**

$$s_{v2} = \operatorname{clip}(c_{\text{deg}}, \varepsilon, 1)^{0.40}\; \operatorname{clip}(d_{r4}, \varepsilon, 1)^{0.25}\; \operatorname{clip}(b_{v2}, \varepsilon, 1)^{0.35}, \quad \varepsilon = 10^{-3}$$

* **Weights (`W_C = 0.40`, `W_D = 0.25`, `W_B = 0.35`) & floor (`EPS`):** Emphasize node structure and boundary permeability slightly more than orthogonal alignment, while `EPS` prevents single-axis zeros from tying all low-scoring pods at $-1.00$.

## Limitations 
As of now the limits of what counts within a res 8 h3 hexagon is 1500m of road along with 10 intersections nodes in the 'pilot' mode.

Intersections are consolidated at 10m 

CNN square is 500m x 500m

bins for scoring are: [-1.0, -0.5), [-0.5, -0.2), [-0.2, 0.2), [0.2, 0.5), [0.5, 1.0] (right=False, include_lowest=True)

## Data Dictionary & Pipeline Variables

### 1. Config & Threshold Constants

| Variable | Default (`pilot` / `all_us`) | Description |
| --- | --- | --- |
| `MODE` | `"all_us"` | Selects `"pilot"` (5 metros) or `"all_us"` (all 387 U.S. MSAs). |
| `DATA_DIR` / `CBSA_DIR` / `UAC_DIR` | `data/`, `2026_CBSA/`, `2026_UAC/` | Root and Census TIGER/Line boundary folders. |
| `MASK_DIR` / `PBF_DIR` / `TMP_DIR` | `data/msa_masks/`, `data/pbf/`, `data/pbf/tmp/` | Cached MSA urban masks, Geofabrik `.osm.pbf` inputs, and transient `osmium` files. |
| `RAW_NET_DIR` / `CONS_NET_DIR` | `data/networks/`, `data/networks_cons/` | Simplified OSMnx `.graphml` inputs and optional cached consolidated graphs. |
| `OUT_DIR` / `FEAT_DIR` / `TILE_IMG_DIR` | `data/combined_v2/`, `features/`, `data/cnn_tiles_v2/` | Output GeoPackages, per-metro CSVs, master tables, labeling samples, and PNG pairs. |
| `LEGACY_ATL_GPKG` | `data/atl_labeling_units.gpkg` | Optional prior Atlanta GeoPackage used to carry over existing hand labels (`12060`). |
| `BUFFER_M` | `1500` | Urbanized area buffer (meters) clipped to each MSA before building the query mask. |
| `EXTRACT_BATCH_SIZE` | `40` | Max polygons per `osmium extract -c` batch to stay below macOS file-descriptor limits. |
| `CLEANUP_TEMP` | `True` | Deletes per-metro/batch temporary PBF, XML, and batch JSON files after processing. |
| `SAVE_NETWORK_GPKG` | `True` (`pilot`) / `False` (`all_us`) | Saves `.gpkg` road layers alongside `.graphml` in pilot runs to conserve disk in national runs. |
| `SAVE_CONS_GRAPH` | `False` | Persists consolidated `.graphml` graphs to `CONS_NET_DIR` when `True`. |
| `CONSOLIDATE_INTERSECTIONS` | `True` | Merges nearby divided-arterial/median nodes on projected graphs before topology extraction. |
| `CONS_TOLERANCE_M` | `10` | Buffer radius (meters) used by `ox.consolidate_intersections` (~20 m diameter). |
| `HIGHWAY_FILTER` | `w/highway=...` | `osmium tags-filter` expression retaining local, collector, and surface arterial ways. |
| `PILOT_SPECS` | list of 5 dicts | Name patterns and Geofabrik state PBF fallbacks for the 5 pilot metros. |
| `H3_RES` | `8` | H3 hexagonal grid resolution (~0.74 km² nominal cell area). |
| `SQUARE_HALF_M` | `500` | Half-width (meters) of the square CNN crop centered on each hex (1 km × 1 km). |
| `MIN_ROAD_M` / `MIN_REAL_NODES` | `500.0` / `5` | Minimum road length (m) and real nodes for `density_ok`. |
| `URBAN_MIN_ROAD_M` / `URBAN_MIN_REAL_NODES` | `1500.0` / `10` | Minimum thresholds for `urban_ok`. |
| `RES_MIN_ROAD_M` / `RES_MIN_FRAC` | `2500.0` / `0.50` | Minimum road length (m) and residential share for `res_ok` (with `URBAN_MIN_REAL_NODES`). |
| `B_REF_V1` / `SIN_MIN_INV` | `6.0` / `0.65` | Legacy v1 perimeter crossing ceiling (crossings/km) and sinuosity floor. |
| `B_REF_V2` / `DEG_MIN` / `DEG_MAX` | `8.0` / `1.5` / `4.0` | v2 crossing ceiling (crossings/km) and `mean_real_degree` normalization bounds. |
| `W_C` / `W_D` / `W_B` / `EPS` | `0.40` / `0.25` / `0.35` / `1e-3` | Geometric-mean component weights and zero-collapse floor for `culdescore_v2`. |
| `BINS` / `BIN_LABELS` | 5 symmetric intervals | Fixed `culdescore_v2` bin edges (`[-1, -0.5)`, `[-0.5, -0.2)`, `[-0.2, 0.2)`, `[0.2, 0.5)`, `[0.5, 1]`) and labels. |
| `COMPUTE_EXTRA_FEATURES` | `True` | Toggles NetworkX routing/shape feature calculation on `density_ok` hexes. |
| `N_SAMPLE_NODES` / `CIRCUITY_CUTOFF_M` / `MIN_EUCL_M` | `12` / `3500.0` / `150.0` | Node sample cap, Dijkstra search radius (m), and minimum pair distance (m) for circuity. |
| `RENDER_IMAGES` / `RENDER_GATE` | `True` / `urban_ok` or `res_ok` | Controls paired PNG rendering and which boolean gate selects tiles. |
| `IMG_SIZE` / `STROKE_PX` / `NODE_R_PX` | `256` / `2` / `3` (or `2`) | Output PNG resolution (px), road stroke width, and dead-end/intersection dot radius. |
| `SKIP_EXISTING` | `True` | Resumes runs by skipping metros with existing outputs and already-rendered PNG pairs. |
| `SAMPLES_PER_BIN_PER_MSA` / `RANDOM_SEED` | `12` (`pilot`) / `1` (`all_us`), `42` | Per-metro, per-bin quota and RNG seed for `labeling_sample_{MODE}.csv`.

 |

### 2. Spatial Identifiers, Gates & Labeling Columns

| Column | Type | Description |
| --- | --- | --- |
| `cbsafp` | `str` | 5-digit Census CBSA/MSA FIPS code. |
| `msa_name` | `str` | MSA name from the mask/TIGER boundary file. |
| `hex_id` | `str` | H3 Resolution 8 cell index. |
| `geometry` | `Polygon` | Cell polygon in GeoPackages (`h3_res8` hexes or `cnn_1km_squares` crops; omitted in CSVs). |
| `cell_area_km2` | `float` | Projected hex area in km². |
| `perimeter_km` | `float` | Projected hex boundary length in km. |
| `density_ok` | `bool` | `road_length_m >= MIN_ROAD_M` and `n_real_nodes >= MIN_REAL_NODES`. |
| `urban_ok` | `bool` | `road_length_m >= URBAN_MIN_ROAD_M` and `n_real_nodes >= URBAN_MIN_REAL_NODES`. |
| `res_ok` | `bool` | `urban_ok` plus `road_length_m >= RES_MIN_ROAD_M` and `frac_residential >= RES_MIN_FRAC`. |
| `bw_png` / `rgb_topo_png` | `str` | File paths to paired `256 × 256` road-only (`bw`) and RGB topology (`rgb_topo`) tiles. |
| `label` | `float` | Hand-assigned class (`-1` dendritic, `0` hybrid, `1` gridded; `NaN` until labeled). |
| `confidence` | `float` | Optional rater confidence score for hand labels. |
| `notes` | `str` | Free-text rater notes (e.g., commercial plaza, edge clip, bridge). |

### 3. Node, Edge & Boundary Metrics

| Column | Type | Description |
| --- | --- | --- |
| `n_nodes_all` | `int` | Count of all graph nodes inside the hex (computed on the continuous graph before clipping). |
| `n_dead_ends` | `int` | Nodes with 1 unique neighbor (excluding self-loops, so cul-de-sac bulbs count as dead-ends). |
| `n_intersections` | `int` | Nodes with ≥ 3 unique neighbors (excluding self-loops). |
| `n_4way_plus` | `int` | Nodes with ≥ 4 unique neighbors. |
| `n_real_nodes` | `int` | `n_dead_ends + n_intersections` (excludes degree-2 shape vertices). |
| `sum_real_deg` | `int` | Sum of `deg_excl_self` across real nodes in the hex. |
| `road_length_m` | `float` | Total clipped street length (m) inside the hex. |
| `res_length_m` | `float` | Clipped length (m) of ways tagged `residential` or `living_street`. |
| `frac_residential` | `float` | `res_length_m / road_length_m` (`0.0` if `road_length_m == 0`). |
| `straight_length_m` | `float` | Sum of straight start-to-end chord lengths across clipped segments (m). |
| `inv_sinuosity` | `float` | `min(straight_length_m / road_length_m, 1.0)`. |
| `orient_order_r4` | `float` | Rotation-invariant 4-fold circular resultant length of segment bearings in `[0, 1]`. |
| `boundary_crossings` | `int` | Count of edge intersections along the hex perimeter. |
| `boundary_crossings_per_km` | `float` | `boundary_crossings / perimeter_km`. |
| `cnr` | `float` | Connected Node Ratio: `n_intersections / n_real_nodes` (`NaN` if 0 real nodes). |
| `prop_4way` | `float` | Share of intersections that are 4-way+: `n_4way_plus / n_intersections`. |
| `mean_real_degree` | `float` | `sum_real_deg / n_real_nodes`. |
| `intersection_density_km2` | `float` | `n_intersections / cell_area_km2`. |
| `dead_end_density_km2` | `float` | `n_dead_ends / cell_area_km2`. |
| `street_density_km_km2` | `float` | `(road_length_m / 1e3) / cell_area_km2`. |

### 4. Extra Routing & Shape Features (Ordinal Logit Inputs)

| Column | Type | Description |
| --- | --- | --- |
| `bearing_entropy_folded` | `float` | Normalized Shannon entropy (0–1) of length-weighted bearings folded modulo 90° around the dominant grid axis. |
| `curvature_rad_per_km` | `float` | Cumulative turning angle (radians) divided by clipped road length (km). |
| `edge_len_cv` | `float` | Coefficient of variation (`std / mean`) of incident edge lengths around local nodes. |
| `n_local_components` | `int` | Connected components in the subgraph of nodes inside the hex. |
| `network_circuity` | `float` | Median ratio of Dijkstra network distance to Euclidean distance across sampled node pairs. |
| `frac_connected_3500m` | `float` | Share of sampled node pairs reachable within `CIRCUITY_CUTOFF_M` (3,500 m). |

### 5. Scores, Bins & Sampling Weights

| Column | Type | Description |
| --- | --- | --- |
| `d_norm` | `float` | v1 normalized directness from `inv_sinuosity` over `[SIN_MIN_INV, 1.0]`. |
| `b_norm` | `float` | v1 normalized boundary crossings over `B_REF_V1`. |
| `culdescore_geo` | `float` | v1 geometric-mean score on `[-1, 1]` (zeroed if any v1 component is 0). |
| `culdescore_lin` | `float` | v1 weighted linear score on `[-1, 1]`. |
| `b_norm_v2` | `float` | v2 normalized boundary crossings over `B_REF_V2`. |
| `culdescore_v2` | `float` | v2 geometric-mean score on `[-1, 1]` using `mean_real_degree`, `orient_order_r4`, `b_norm_v2`, and `EPS`. |
| `score_bin` | `str` | Fixed `culdescore_v2` sampling bin from `BINS` / `BIN_LABELS` (empty string if unscored). |
| `bin_population` | `int` | Total eligible tiles in that `(cbsafp, score_bin)` stratum (in `labeling_sample_*.csv`). |
| `bin_sampled` | `int` | Number of tiles drawn from that stratum (in `labeling_sample_*.csv`). |
| `sample_weight` | `float` | Inverse-probability weight (`bin_population / bin_sampled`) for unbiased evaluation. |