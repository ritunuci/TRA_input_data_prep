# TRA input data processing

Builds the **road networks**, **period travel times** and **trip-request (demand) files** for microtransit
studies in **Lemon Grove**, **Downtown San Diego** and **UTC / UCSD** (University City and the UC San Diego
campus, added 2026-12-22). The outputs feed:

- [FleetPy](https://github.com/TUM-VT/FleetPy), the fleet simulation;
- the Multimodal Transportation System Model
  ([`ritunuci/Multimodal_Transportation_System_Model`](https://github.com/ritunuci/Multimodal_Transportation_System_Model), MTSM), which runs FleetPy.

The inputs are SANDAG **ABM3** (ActivitySim) model outputs, which use the **MGRA Series 15** zone system.

The repository holds **code only**. No raw data or output file is committed, because the repo is public. To
run the pipeline, put your own copies of the raw files in the folders listed below.

---

## 1. Pipeline at a glance

```
 MGRA13 study area (old polygons)   mgra15.shp
             │                          │
             └────────┬─────────────────┘
                      ▼
 [1] build_mgra15_study_areas.py     → data_new/<area>/<prefix>_MGRA15.csv / .shp   (study-area zones)
                      │
 EMMEOutputs.gdb (Bike_Net_2022_Build, Bike_Node_2022_Build; TNED_HwyNet, TNED_HwyNodes for freeways)
                      ▼
 [2] build_bikenet_networks.py       → outputs_MGRA15/<area>/network/<prefix>_raw_edges.csv, _raw_nodes.csv,
                      │                 _mgra_access.csv, _roads.shp
                      ▼
 [3] build_fleetpy_network_mapping.py → network/pre_nodes.csv, pre_edges.csv, nodes.csv, edges.csv,
                      │                  <prefix>_edge_kind.csv, _node_kind.csv
                      │                  mapping/Nodes_MGRA_mapping.csv, MGRA_Nodes_mapping.csv
 EMMEOutputs.gdb (TNED_HwyNet) + hwyload_{EA,AM,MD,PM,EV}.csv
                      ▼
 [4] build_period_travel_times.py    → network/<prefix>_link_period_tt.csv, _roads_period_tt.shp
                      │                 fleetpy_network/ (base/ + 6 period folders + network_dynamics.csv)
 final_trips.csv, final_households.csv, final_persons.csv, mgra15.shp
                      ▼
 [5] build_abm3_demand_files.py      → demand/<area>_trips_nodes_study_area_with_beta.csv (+ debug, trace, dropped)
                      ▼
 [5b] build_abm3_demand_samples.py   → demand/<area>_10pct_..., _20pct_..., _25pct_... (nested samples of the full file)

 EMMEOutputs.gdb (trrt, TransitRoute, trstop, TNED_HwyNodes, TNED_RailNodes) + network/ from step 3
                      ▼
 [6] build_frt_network.py            → frt/frt_stops.csv, frt_edges.csv, frt_routes.csv, frt_stops.shp, frt_links.shp
                      │
 network/ (steps 3, 4) + frt/ (step 6), through build_super_network.py
                      ▼
 [7] build_period_super_networks.py  → super_network/ (MTSM super-networks and car networks, one set per period)
```

Each step reads the outputs of the step before it, so run them in this order. Step 6 needs only steps 1–3; step 7
needs steps 3, 4 and 6. Every script:

- builds **all three areas** by default (`--areas lemon_grove downtown_sd utc_ucsd`);
- **refuses to overwrite** existing outputs unless you pass `--overwrite`;
- stops with an `ERROR:` message when an input check fails.

Steps 2–7 accept `--out-root` (default `outputs_MGRA15/`).

---

## 2. Environment

The scripts were run with **Python 3.14.7** and these packages:

| Package | Version |
|---|---|
| numpy | 2.5.2 |
| **pandas** | **3.0.5** |
| geopandas | 1.1.4 |
| pyogrio | 0.13.0 (GDAL 3.12.4) |
| shapely | 2.1.2 |
| pyproj | 3.7.2 |

Earlier pandas 2.x versions should work, but they have not been tested. scipy is **not** needed.

```
pip install numpy pandas geopandas pyogrio shapely pyproj
```

**Run every script from the repository root.** `build_fleetpy_network_mapping.py` imports
`process_network.py` from the same folder.

### Windows pitfall: numpy crashing with exit code 127 / `0xc06d007f`

On a machine where another program puts its own Intel OpenMP/TBB DLLs on the system `PATH`
(`libiomp5md.dll`, `tbb12.dll`; here it was EMME 25 / Bentley OpenPaths), numpy's MKL loads those DLLs instead of the
environment's. The process then dies **silently** at the first BLAS/LAPACK call.

The fix is to put the conda environment's DLL folders first on `PATH`, which is what `conda activate` does:

```bash
# Git Bash
E=/path/to/conda/envs/<env>; W="$(cygpath -u "$E")"
export PATH="$W:$W/Library/mingw-w64/bin:$W/Library/usr/bin:$W/Library/bin:$W/Scripts:$W/bin:$PATH"
"$E/python.exe" build_bikenet_networks.py
```
```powershell
# PowerShell
$E="C:\path\to\conda\envs\<env>"; $env:PATH="$E;$E\Library\mingw-w64\bin;$E\Library\usr\bin;$E\Library\bin;$E\Scripts;$E\bin;$env:PATH"
& "$E\python.exe" build_bikenet_networks.py
```

---

## 3. Raw inputs

All paths are relative to the repository root. `data_new/` and `data_current_script/` are git-ignored, so
create them and copy your files in.

| File | Source | Used by | Fields the code relies on |
|---|---|---|---|
| `data_new/mgra15/mgra15.shp` | SANDAG ABM3 input, MGRA Series 15 polygons, **EPSG:2230 (US ft)** | 1, 5 | `MGRA` (unique, 1..24,321), `TAZ`, `City` |
| `data_new/lemon_grove/QGiS_new/MGRA13.shp` | MGRA13 polygons of the old Lemon Grove study area | 1 | `MGRA` |
| `data_current_script/Ritun/Lemon Grove/Lemon_grove_MGRA.csv` | old Lemon Grove MGRA13 list (239 IDs) | 1 | `MGRA` |
| `data_new/Downtown_SD/DT_SD_mgra.shp` | MGRA13 polygons of the old Downtown study area | 1 | `MGRA` |
| `data_new/Downtown_SD/Downtown_SD_MGRA.csv` | old Downtown MGRA13 list (364 IDs) | 1 | `MGRA` |
| `data_new/network/EMMEOutputs.gdb`, layer `Bike_Net_2022_Build` | SANDAG ABM3 network export (bike network built from Roads_All) | 2 | `A`, `B`, `ROADSEGID`, `RD20FULL` (street name), `Func_Class`, `SPEED` (mph), `AB_Lanes`, `BA_Lanes`, `Distance`, geometry (EPSG:2230) |
| same gdb, layer `Bike_Node_2022_Build` | same | 2 | `NodeLev_ID`, `XCOORD`, `YCOORD`, `MGRA` (set only on MGRA centroid nodes) |
| same gdb, layer `TNED_HwyNet` | ABM3 highway network | 2 (freeways), 4 | `HWYCOV0_ID`, `NM` (name), `FC`, `LENGTH` (**miles**), `WAY`, `SPD`, `AN`, `BN`, `BALN*` (BA lanes per period), `HOV`, `TOLL*`, geometry (digitised AN→BN) |
| same gdb, layer `TNED_HwyNodes` | same | 2, 6 | `HNODE`, `X_COORD`, `Y_COORD` |
| same gdb, layer `TNED_RailNodes` | ABM3 rail network nodes (rail stations) | 6 | `HNODE`, `X_COORD`, `Y_COORD` |
| same gdb, layer `trrt` | ABM3 transit route variants (the run's `input/trrt.csv`, scenario year 2022) | 6 | `Route_ID`, `Route_Name` (= route × 1,000 + direction × 100 + configuration), `Mode`, `*_Headway` (min), `EarlyAM_Hours`, `Evening_Hours`, `Fare` ($) |
| same gdb, layer `TransitRoute` | route lines of the same variants | 6 | `RouteID` (= `Route_Name`), `Route`, `Direction` (1/2), `Operator`, `Start`, `Stop`, `SHAPE_Length` (ft), geometry |
| same gdb, layer `trstop` | stops of each variant, in order | 6 | `Stop_ID` (order), `Route_ID`, `Node` (TNED node), `Milepost` (**miles** from the first stop), `StopName` |
| `hwyload_EA.csv`, `hwyload_AM.csv`, `hwyload_MD.csv`, `hwyload_PM.csv`, `hwyload_EV.csv` | ABM3 run `report/` folder: assigned (loaded) link times per period (streets and freeways) | 4 (`--hwyload-dir`) | `ID1` (= `HWYCOV0_ID`), `AB_Time`, `BA_Time` (**minutes**) |
| `data_new/demand_data/final_trips.csv` | ABM3 resident model output (12 GB, 12.8 M rows) | 5 | `trip_id`, `person_id`, `household_id`, `origin`, `destination` (MGRA15), `depart` (half-hour period 1–48), `trip_period`, `trip_mode`, `purpose` |
| `data_new/demand_data/final_households.csv` | ABM3 output | 5 | `household_id`, `income`, `num_workers`, `auto_ownership` |
| `data_new/demand_data/final_persons.csv` | ABM3 output | 5 | `person_id`, `transit_pass_ownership` (0/1) |

Notes on the inputs:

- **The `--hwyload-dir` default is a local path on the original machine.** Always pass your own folder. Use the
  `report/` folder of the same ABM3 run that produced the trips, if you have it.
- **Only resident trips are used.** ABM3's crossborder, visitor and airport models write separate trip files, and
  this pipeline does not read them.
- **Read the 12 GB trip file in chunks.** Step 5 reads only the columns above, 2 M rows at a time. A full pass
  takes about 2–5 minutes.
- **Step 1 is only needed to carry an old MGRA13 study area over to MGRA15.** If you already have an MGRA15 zone
  list, see section 8.

---

## 4. The steps

### Step 1: study areas in MGRA15 (`build_mgra15_study_areas.py`)

**Why:** ABM3 uses MGRA15 zone IDs. The old study areas were MGRA13 lists, and MGRA13 IDs point to **different
places** in MGRA15, so they can't be reused as they are.

**Method:**

- study area = the union of the area's MGRA13 polygons;
- for each MGRA15 polygon, `share_in` = area inside the study area ÷ polygon area;
- keep zones with `share_in ≥ --min-share` (default 0.5).

The script checks that the MGRA13 polygon IDs equal the MGRA13 list.

**Options:** `--areas`, `--min-share`, `--exclude <MGRA15 ...>`, `--mgra15-shp`, `--overwrite`.

**Outputs:** `data_new/<area dir>/<prefix>_MGRA15.csv` (`MGRA, TAZ, City, share_in`) and `<prefix>_MGRA15.shp`
(EPSG:2230), where the prefix is `Lemon_grove` or `Downtown_SD`. The `share_in` column is required by step 5.

The current outputs were built with:
```
python build_mgra15_study_areas.py
python build_mgra15_study_areas.py --areas downtown_sd --exclude 8745 --overwrite
```
MGRA15 8745 is part of San Diego International Airport. It has 0 households and its jobs are almost all
transportation/warehousing. It enters through an MGRA13 zone that lies 99% inside it, so it is excluded by hand.
**If you rerun without `--exclude 8745`, it comes back.**

Result: Lemon Grove 225 zones (the smallest share_in is 0.778), Downtown 387 zones.

**UTC / UCSD does not use step 1.** It was picked from a county-wide screen of transit use in ABM3: the area with
the most transit trips (`WALK_LOC` + `WALK_PRM`) that start and end inside it. Its 158 whole MGRA15 zones (5.10 sq mi)
were written straight to `data_new/UTC_UCSD/UTC_UCSD_MGRA15.csv` and `.shp` with `share_in` = 1.0.

### Step 2: road networks (`build_bikenet_networks.py`)

**Source:** `Bike_Net_2022_Build` for the streets. Bike_Net is built from SANDAG's Roads_All street centrelines,
the same source as the older MGRA13-era networks, but it matches MGRA15. (Do **not** combine MGRA13-era Roads_All
extracts with MGRA15 zones.) Bike_Net has no freeways or ramps; those are added from TNED (see "Freeways and ramps"
below).

**Link rules:**

| Rule | Detail |
|---|---|
| Extent | links that intersect the union of the area's MGRA15 polygons; then only the **largest connected component** is kept |
| Kept | `Func_Class` 3–7 with `AB_Lanes + BA_Lanes > 0` (bike-only links have no lanes) |
| Dropped | Func_Class 10 (TAZ/MGRA connectors), Func_Class 0/−1 (paths, walkways, ped bridges, platform links), `PERSHING BIKEWAY` |
| Exceptions | FC 0/−1 links named `02ND AV`…`06TH AV`, `W GRAPE ST`, `W HAWTHORN ST` (`RESCUED_STREETS`; short miscoded pieces of real Downtown streets) are kept as normal streets. An area can have its own list instead (`rescued_streets` in its `AREAS` entry): UTC / UCSD keeps 8 campus road pieces named `S SCHOLARS DR`, `N SCHOLARS DR`, `LYMAN LN`, `REVELLE COLLEGE DR`, `06TH LN`, `PRIVATE RD`. FC 0/−1 links named `ALLEY` are kept as alleys |
| Pickup (demand) links | streets with Func_Class 4–7 (major arterials, collectors, locals), including `PRIVATE RD`. Func_Class 3 (prime arterial) is routing only |
| Alleys / driveways | names containing `ALLEY` or ending in `DY`: **routing only**, never pickup links. A node where an alley meets a street is still a pickup node through the street |
| One-way | **ignored for streets**: every street link is driven both ways, as in the earlier pipeline. Bike_Net's one-way coding is incomplete. Freeways and ramps are one-way (below) |
| Speed | Bike_Net `SPEED` (mph); step 3 applies a 10 mph floor |
| Cleaning | self-loops dropped; of two links that join the same two nodes, the faster one is kept, because FleetPy cannot hold parallel edges |

**Freeways and ramps** (from `TNED_HwyNet`; added after the streets, which they don't change; `--no-freeways`
builds the streets-only network without the new columns):

| Rule | Detail |
|---|---|
| Links | TNED FC 1 (freeway), 8 (freeway-to-freeway connector), 9 (ramp) touching the area's MGRA15 union. HOV, toll and reversible lanes are included (there are none near these areas) |
| Direction | as in TNED: one edge (`ONEWAY = 1`) unless the link has BA lanes |
| Joining the streets | only at **ramp ends**: TNED nodes of these links that also end a TNED street (FC 2–7). Never where lines cross (over/underpasses) |
| Ramp end → our node | our nearest street node within **100 ft** whose street name agrees (same name rule as step 4) |
| Mid-block ramp | if there is no such node but one of our links with an agreeing name passes within **30 ft**, that link is **split** at the ramp point (new street node, not a pickup node); otherwise the ramp end is not joined |
| Extent | only freeway links in the **strongly connected** part that holds the streets: you can get on and off inside the area. Freeway beyond the area's last off-ramp or before its first on-ramp is dropped |
| Cleaning | a freeway link whose ends join the same node is dropped; of two links between the same two nodes (e.g. two branches of one ramp) the faster is kept |
| IDs | freeway node = 300,000,000 + TNED node; split node = 310,000,000 + TNED node of the ramp end; freeway link `ROADSEGID` = 900,000,000 + `HWYCOV0_ID`; split piece = 800,000,000 + 10 × parent `ROADSEGID` + piece number. All above the Bike_Net IDs, so the FleetPy IDs of street nodes don't change |
| Speed | TNED `SPD`; `LENGTH` converted from miles to ft |

Streets, pickup nodes, the zone mapping and the demand files come out exactly as without freeways.

**Node → zone:**

- A node belongs to the MGRA15 polygon it lies in (point in polygon). A node on a zone boundary goes to the lowest
  MGRA ID.
- Every zone also gets an **access node**: the street node that its Bike_Net `MGRA Connector` link (Func_Class 10)
  attaches to.
- If that node is not in the final network, the nearest network node is used instead. In practice this moves it
  up to about 1,200 ft.
- If the zone has no pickup node inside and its access node is not a pickup node either, the zone uses the pickup
  node nearest **along the street links** instead (`ACCESS_DIST_FT` adds that path).
  - This happens only in UTC / UCSD: 4 zones whose connector ends on a private driveway, and 1 on an FC 3
    street. The nodes move 181–1,013 ft.
  - A straight-line choice could land across a fence or a canyon, so the rule follows the streets.
- The script stops if a zone has no MGRA Connector.

**Outputs** (`outputs_MGRA15/<area>/network/`):

- `<prefix>_raw_edges.csv`: one row per link, in the Roads_All-like layout that
  `create_network_from_raw_edges` reads (`FNODE, TNODE, FRXCOORD, FRYCOORD, TOXCOORD, TOYCOORD, L_TRACT, R_TRACT,
  ROADSEGID, LENGTH (ft), SPEED (mph), RD20FULL`), plus `Func_Class, LINK_KIND, IS_DEMAND` and, with freeways,
  `ONEWAY, PARENT_SEGID, TNED_ID`. `LINK_KIND` is `street`, `alley`, `driveway`, `freeway`, `fwy_connector` or
  `ramp`. Freeway rows have `Func_Class` = TNED FC (1/8/9) and `RD20FULL` = TNED `NM`. `PARENT_SEGID` is the
  Bike_Net `ROADSEGID` of a split piece's whole link (= `ROADSEGID` for other streets, 0 for freeway links);
- `<prefix>_roads.shp`: the same links, for QGIS (`PARENT_SEGID` is shortened to `PARENT_SEG`);
- `<prefix>_raw_nodes.csv`: `NODE, X, Y, IS_DEMAND, MGRA, ON_BOUNDARY`, and with freeways `NODE_KIND`
  (`street`, `freeway`, `split`);
- `<prefix>_mgra_access.csv`: `MGRA, CONNECTOR_NODE, ACCESS_NODE, ACCESS_DIST_FT, N_PICKUP_NODES`.

### Step 3: FleetPy network and zone → node mapping (`build_fleetpy_network_mapping.py`)

This step uses the helpers in `process_network.py`:

- **`create_network_from_raw_edges`** writes `pre_nodes.csv`/`pre_edges.csv`:
  - two directed edges per link, one for a link with `ONEWAY = 1` (files without the column: always two);
  - distance converted from ft to m;
  - `travel_time` = distance ÷ max(SPEED, 10 mph), i.e. free flow;
  - pickup nodes = the end nodes of `IS_DEMAND == 1` links (the function falls back to the old `SPEED == 20` rule
    when the column is missing, and prints which rule it used);
  - FleetPy node IDs 0..N−1 in ascending order of Bike_Net node ID.
- The function marks a random 0.35% of nodes as stop-only. **The script resets every node to
  `is_stop_only = False`**, because FleetPy can't route through stop-only nodes. It also removes the pickup flag
  from split nodes (they lie on pickup streets but are not pickup nodes).
- **`write_node_edge_from_pre_node_edge`** writes `nodes.csv`/`edges.csv` with FleetPy IDs.

The mapping (`mapping/Nodes_MGRA_mapping.csv`) has the columns `node, MGRA, raw_node, source`, with FleetPy IDs,
sorted by MGRA and node:

- **`inside`** rows: the zone's own pickup nodes;
- **`access`** rows: for a zone with no pickup node inside, its access node from step 2. That node may lie in
  another zone, so a node can appear in two rows.

`mapping/MGRA_Nodes_mapping.csv` has `MGRA, nodes` (a list of node IDs).

For MTSM, which must not walk on freeways or put stops on freeway nodes, the step also writes (FleetPy IDs):

- `network/<prefix>_edge_kind.csv`: `from_node, to_node, ROADSEGID, link_kind` per edge of `edges.csv`;
  `street`/`alley`/`driveway` are walkable, `freeway`/`fwy_connector`/`ramp` are car only;
- `network/<prefix>_node_kind.csv`: `node, raw_node, kind` (`street` or `freeway`), `split` (1 for a split node,
  which is a street node).

**Checks** (the script stops on failure):

- node IDs are 0..N−1;
- edges = 2 × two-way links + 1 × one-way links, with no duplicates;
- one connected network, and **strongly connected** (every node can reach and be reached from every other);
- no stop-only nodes;
- the pipeline's pickup nodes equal the raw `IS_DEMAND` nodes;
- every zone has at least one node;
- every mapped node is a pickup node.

### Step 4: period travel times (`build_period_travel_times.py`)

Bike_Net has a single posted `SPEED`. TNED's own `ABTM*` time fields are free flow and the same in every period,
so they hold no period information either. The only period information is in ABM3's **assigned** link times
(`hwyload_<period>.csv`), which are attached to TNED links. This step transfers them onto the Bike_Net links.

**ABM3 periods:**

| Period | Time of day |
|---|---|
| EA | 3:00–6:00 |
| AM | 6:00–9:00 |
| MD | 9:00–15:30 |
| PM | 15:30–19:00 |
| EV | 19:00–3:00 |

**Method:**

1. **TNED streets:** TNED links with FC 2–7 near the area. FC 10 are connectors. Freeways and ramps (FC 1/8/9)
   are not matched: they are TNED links themselves (point 6).
2. **Pace per period and direction:** time × 60 ÷ (LENGTH × 5,280), in s/ft.
   - One-way links have `BA_Time` 0; the AB pace is used for both directions.
   - Times above 1,000 min mean a link is closed in that period; they are treated as missing.
3. **Matching:** each Bike_Net link is sampled every 10 ft. A sample point matches a TNED street if it lies
   within **30 ft**, the two lines are roughly parallel (|cos| ≥ 0.8), and the street names don't clearly differ.
   - Names are compared after removing direction words, suffixes and leading zeros. `UNKNOWN`, `DRIVEWAY`,
     `PRIVATE` and `ALLEY` never count as a mismatch.
   - A link is **matched** when at least 80% of its points match.
   - Direction: Bike_Net A→B takes TNED AB when the two run the same way, and BA otherwise.
   - Link time = mean pace over the matched points × link length.
4. **Unmatched links (additive rule):** free-flow time + the class delay per foot × link length.
   - Class delay = for the matched links of the same area and Func_Class (FC 0 counted as 7), both directions
     pooled: sum of (period time − TNED's own free-flow time, LENGTH ÷ SPD) ÷ sum of link lengths. This is the
     length-weighted mean delay per foot.
   - So unmatched links keep Bike_Net's posted speed and get ABM3's intersection delay and congestion, in seconds.
   - Why a length-weighted mean and not a median: TNED puts its delay at the downstream end of each link, so
     per-link values are very skewed and the median understates the class's delay.
   - The script also has the earlier rule (`--unmatched-rule ratio`: free flow × the class's period time ÷ free
     flow ratio, which carries TNED's speeds) and `--class-stat median`. Defaults are set per area in `AREAS`.
5. **Closed periods:** a period in which a matched link is closed gets that link's slowest other period time.
   (Near these two areas only two HOV links are ever closed, and no Bike_Net link matches them.)
6. **Freeways, connectors and ramps:** `AB_Time`/`BA_Time` straight from hwyload for their own TNED link
   (`source` = `tned_freeway`). A closed period would get 1,000,000 s (none occur). Ramp times include ABM3's
   large fixed ramp delays (probably ramp meters; up to about 2 min on one link).
7. **Split street links:** matched and timed as the whole Bike_Net link; each piece gets the whole link's times
   × its share of the length. So street times are exactly as without freeways.

**Outputs:**

- `network/<prefix>_link_period_tt.csv`: one row per directed edge, in `edges.csv` order. Columns: FleetPy and
  Bike_Net node IDs, `ROADSEGID`, name, `Func_Class`, distance, `tt_free, tt_EA, tt_AM, tt_MD, tt_PM, tt_EV` (s),
  `source` (`tned`, `class_delay` or `tned_freeway`; `class_ratio` with `--unmatched-rule ratio`),
  `match_share` (empty for freeway edges), `tned_ids`.
- `network/<prefix>_roads_period_tt.shp`: AB/BA period times per link, with `LINK_KIND`, for QGIS (`BA_*` empty
  on one-way links).
- `fleetpy_network/`: a ready FleetPy network folder for the **microtransit vehicles**. It has **no freeway,
  freeway-connector or ramp edges** (user, 2026-11-23: those are for cars only). All nodes are kept, so the node
  numbers are those of `nodes.csv`; the freeway nodes have no edge. `--fleetpy-freeways` keeps every edge (the
  version before 2026-11-23).

```
fleetpy_network/
  base/nodes.csv                      (copy of nodes.csv)
  base/edges.csv                      (edges.csv without the freeway edges; travel_time = free flow)
  base/crs.info                       EPSG:2230
  0/edges_td_att.csv                  EV  (0:00–3:00 is still ABM3's EV period)
  10800/edges_td_att.csv              EA  (3:00)
  21600/edges_td_att.csv              AM  (6:00)
  32400/edges_td_att.csv              MD  (9:00)
  55800/edges_td_att.csv              PM  (15:30)
  68400/edges_td_att.csv              EV  (19:00)
  network_dynamics.csv                simulation_time,travel_time_folder (one row per folder)
```

- `fleetpy_initial_vehicle_distribution/imbalanced.csv`: FleetPy's initial vehicle distribution
  (`node_index,probability`; scenario parameter `op_init_veh_distribution,imbalanced.csv`). Five start nodes,
  probability 0.2 each, spread over the area (user, 2026-11-23): the pickup nodes inside the zones are grouped into
  5 clusters (k-means on their coordinates, seed 42), and each start node is the pickup node nearest a cluster
  centre. Lemon Grove 694, 225, 863, 498, 189; Downtown 480, 206, 591, 292, 52; UTC / UCSD 350, 248, 483, 153, 71. FleetPy puts each vehicle on one of
  them at random. None is a freeway node (checked), so no vehicle starts where it cannot move.

`edges_td_att.csv` has the columns `from_node, to_node, edge_tt` (s). `base/edges.csv` keeps free flow, because
MTSM reads it as the free-flow time.

### Step 5: demand files (`build_abm3_demand_files.py`)

1. **Trips:** all ABM3 resident trips with both origin and destination in the area's `<prefix>_MGRA15.csv`. All
   purposes and modes are kept, including walk, bike and school bus.
2. **Household join:**
   - trips from households with **income 0** are dropped. Exception: UTC / UCSD keeps those from **group quarters**
     (`unittype` 1, mostly UCSD dorm students; `keep_gq_income0` in `AREAS`). Their `income` stays 0, and the cost
     beta uses the $5,000 floor;
   - `income` = household income ÷ max(`num_workers`, 1);
   - `auto_available` = `auto_ownership ≥ 1`;
   - `num_autos` = `auto_ownership`.
3. **Person join:** `transit_pass` = `transit_pass_ownership`. The script stops if it is not 0/1.
4. **Random draws:** trips are sorted by `trip_id`, and each area gets its own `numpy.random.default_rng(42)`.
   The draws are made in a fixed order:
   1. **`rq_time`** = 10,800 + (depart − 1) × 1,800 + a random 0–1,799 s. Period 1 starts at 3:00, and periods
      43–48 (after midnight) run past 86,400 s rather than wrapping.
   2. **Nodes:**
      - `start` = a random node of the origin zone;
      - `end` = a random node of the destination zone **other than `start`**;
      - if the destination's only node is the start node, `start` is redrawn from the origin's other nodes;
      - the trip is **dropped** only when both zones have just that one node. FleetPy drops requests whose start
        equals their end anyway.
   3. **Betas:** normal draws, clipped at a floor:

      | Beta | Mean | SD | Floor |
      |---|---|---|---|
      | `bt_c_0` | 0 | 0 | 0 |
      | `bt_c_ivt` | 0.2 | 0.047 | 0.01 |
      | `bt_c_gas` | 0.5 × mean_income ÷ max(income, **5,000**) | 0.377 | 0.05 |
      | `bt_t_0` | 0.242 | 0.04 | 0 |
      | `bt_t_wk` | 0.3 | 0.14 | 0.01 |
      | `bt_m_wt`, `bt_f_wt` | 0.15 | 0.022 | 0.01 |
      | `bt_m_ivt` | 0.15 | 0.022 | 0.01 |
      | `bt_f_ivt` | 0.15 | 0.029 | 0.01 |
      | `bt_f_trfer` | 0.5 | 0.022 | 0.01 |

      - `bt_t_fr` = the same draw as `bt_c_gas`.
      - `mean_income` = the mean per-worker income of the trips written.
      - The **$5,000 floor** (`INCOME_FLOOR`) applies only inside the cost-beta formula; the `income` column keeps
        the real value.
   4. **Downtown and UTC / UCSD:** `parking_dur_min` = max(0, −23.6235 + lognormal(μ = ln 95.4435, σ = 0.53411)) minutes.
      This is the same distribution as `scipy.stats.lognorm(s=0.5341, loc=-23.62, scale=95.44)`.
   5. **Debug sample:** 1% of the rows, drawn without replacement.
5. **Order and IDs:** rows are sorted by numeric `rq_time`, then `trip_id`, and `request_id` is set to 0..N−1.

**Outputs** (`outputs_MGRA15/<area>/demand/`):

| File | Content |
|---|---|
| `<area>_trips_nodes_study_area_with_beta.csv` | 21 columns: `rq_time, start, end, request_id, bt_c_0, bt_c_ivt, bt_c_gas, bt_t_0, bt_t_wk, bt_m_wt, bt_f_wt, bt_m_ivt, bt_f_ivt, bt_f_trfer, bt_t_fr, income, transit_pass, auto_available, num_autos, purpose, trip_mode`. Downtown and UTC / UCSD add a 22nd, `parking_dur_min` |
| `<area>_debug_trips_nodes_study_area_with_beta.csv` | the 1% sample, keeping the full file's `request_id`s |
| `<area>_trips_trace.csv` | `request_id → trip_id, household_id, person_id, origin, destination, depart, trip_mode, purpose` |
| `<area>_dropped_trips.csv` | the dropped trips, with `reason` = `income_0` or `no_distinct_end_node` |

**Checks** (the script stops on failure): no request has start = end; every node belongs to its trip's zone
mapping; no NaN; `rq_time` is sorted; `transit_pass` is 0/1.

#### Step 5b: 10%, 20% and 25% samples (`build_abm3_demand_samples.py`, added 2026-11-27, about 15 s)

Reads only the step-5 full and debug files; nothing upstream is rerun or rewritten.

- **Method**, as for the debug sample: exact size round(n × fraction), drawn without replacement with
  `rng.choice` from its own `np.random.default_rng(42)` per area.
- **Nested:** debug (1%) ⊂ 10% ⊂ 20% ⊂ 25%. The 10% sample is the existing debug rows plus random other rows; the 25%
  sample is the 10% rows plus random other rows. The debug file is read, never changed.
- **20% sample (added 2026-12-17):** the 10% rows plus random other rows of the 25% sample. It is drawn after the other
  two, so adding it did not change the 10% and 25% files.
- Rows are copied **byte for byte** from the full file: same columns, values, `request_id`s (not renumbered) and
  `rq_time` order. The trace file serves every sample.
- **No scaling:** a 25% sample is a quarter of the demand.
- FleetPy and MTSM load `<area>_trips_nodes_study_area_with_beta.csv`, so **rename a sample** to that name (or name
  it in the config) when you use it.
- Options: `--areas`, `--fractions` (default `0.1 0.25`), `--between` (default `0.2`; drawn from inside
  the `--fractions` samples, whereas adding 0.2 to `--fractions` would redraw the 25% sample), `--seed`, `--out-root`, `--overwrite` (refuses to
  overwrite otherwise).
- Checks (stops on failure): full-file `request_id` = 0..N−1 in row order; debug rows equal their full-file rows;
  sizes exact; samples nested; every sample line equals its full-file line; `rq_time` sorted.

| File | LG rows | DT rows |
|---|---|---|
| `<area>_10pct_trips_nodes_study_area_with_beta.csv` | 4,270 | 18,475 |
| `<area>_20pct_trips_nodes_study_area_with_beta.csv` | 8,540 | 36,950 |
| `<area>_25pct_trips_nodes_study_area_with_beta.csv` | 10,674 | 46,188 |

(LG 25%: 42,698 × 0.25 = 10,674.5, rounded half to even.) Period and mode shares, mean `bt_c_gas` and mean income
of the samples are within about 1 percentage point / 1.5% of the full file.

### Step 6: FRT network (`build_frt_network.py`)

Writes the fixed-route transit (FRT) inputs of MTSM's `build_super_network.py` from the ABM3 transit network in
`EMMEOutputs.gdb` (`trrt`, `TransitRoute`, `trstop`; the same tables as the ABM3 run's `input/`). SANDAG's
"Transit Routes 2025" layer (`data_new/gtfs_transit_net/`) is not used: it has no stops.

1. **Route variants:** every variant in the gdb except the area's `exclude` list in `AREAS`, so that each route and
   direction has one variant. Downtown drops `510119/510219`, `20114/20214`, `120112/120212` (other configurations
   of 510, 20, 120) and the peak-only 110, 280, 290. Lemon Grove drops none. UTC / UCSD drops the peak-only 60
   (`60108/60208`) and 985 (`985102`). The script stops if two variants of
   a route and direction both get links.
2. **Stops in the area:** a stop counts if its TNED node lies within **50 ft** of the area's MGRA15 union
   (`TOLERANCE_FT`), so stops on boundary streets count.
3. **Links:** one per pair of consecutive stops of a variant (`Stop_ID` order, which is also `Milepost` order)
   with both stops in the area. A variant that leaves the area and comes back gets no link across the gap.
   - `distance` = milepost difference × 1,609.344 m (the distance along the route);
   - `travel_time` = distance ÷ **30 mph**, for bus and rail alike (`SPEED_MPH`);
   - `route` = the route number, shared by both directions;
   - if a loop gives the same (from, to) pair twice, the shorter link is kept (none in the current build).
4. **Stop nodes:** one per TNED node × route × direction:
   `stop_id` = (route × 10 + direction) × 100,000 + TNED node. A loop that revisits a stop reuses its stop node.
5. **Join to the road network:** each stop is joined to the nearest **street** node of `nodes.csv`
   (`<prefix>_node_kind.csv` kind street; split nodes allowed, never a freeway node; a tie goes to the smaller
   node). `pos_x/pos_y` = that street node's coordinates, so MTSM's nearest-walk-node join picks exactly that node.
   All stops are kept; joins over 300 ft are listed.

**Outputs** (`outputs_MGRA15/<area>/frt/`):

| File | Content |
|---|---|
| `frt_stops.csv` | `stop_id, pos_x, pos_y` (read by MTSM), then `route, direction, route_variant, tned_node, stop_name, mode, street_node, join_dist_ft, tned_x, tned_y, dist_outside_ft`. Only stops with a link |
| `frt_edges.csv` | `from_stop, to_stop, distance, travel_time, route` (read by MTSM), then `direction, route_variant, mode, from_tned_node, to_tned_node, from_milepost, to_milepost` |
| `frt_routes.csv` | one row per kept variant: `route, direction, route_variant, mode, mode_name, operator, start, end, n_stops, n_links, length_m` (inside the area), `route_length_mi` (whole variant), ABM3 headways `headway_ea … headway_ev` (min), `hours_ea, hours_ev`, `fare` ($). Reference only |
| `frt_stops.shp`, `frt_links.shp` | QGIS: stops at their TNED location; links as the piece of the route line between their mileposts (`geom_src` route, or straight if the line can't be cut) |

**Checks** (the script stops on failure): mileposts strictly increase along every variant; every stop node has
TNED coordinates; the excluded variants exist; one variant per route and direction; every edge stop is in the
stop file; no duplicate (from, to); distance > 0; `stop_id` unique and < 2³¹; every stop joined to a street node.

### Step 7: MTSM super-networks per period (`build_period_super_networks.py`)

Builds MTSM's super-networks with `build_super_network.py` (the copy of MTSM's builder, extended with
`--local-edges`; see section 9). One set per ABM3 period: EA 3:00–6:00, AM 6:00–9:00, MD 9:00–15:30,
PM 15:30–19:00, EV 19:00–3:00.

**How a super-network is built** (`build_super_network.py`): three layers on one numbering.

| Layer | Nodes | Links |
|---|---|---|
| walk | road nodes 0..N−1 (`nodes.csv`) | type 0 walk, every local edge, time = distance ÷ walk speed |
| FRT | stops N..N+S−1 (stops with an FRT link, in `stop_id` order) | type 1 FRT (`frt_edges.csv`); type 2 board (half the headway) / alight (0 s) at the stop's walk node |
| microtransit | a copy of the road nodes, offset + i | type 4 every local edge, time = car time × 1.4; type 5 board (180 s) / alight (0 s) at virtual stops |

The car network (`auto_edges`, type 7) is every road edge at car time.

**Rules (user, 2026-11-23):**

- **Freeways, freeway connectors and ramps are car only.** Walking and microtransit use only the street, alley and
  driveway edges (the "local" edges, `link_kind` in `<prefix>_edge_kind.csv`). The car network keeps every edge.
  Freeway nodes keep their numbers in every layer but get no walk, microtransit or boarding link.
- **Virtual stops** (microtransit boarding) are drawn from **all street nodes** (Lemon Grove 1,047, Downtown 730):
  each node with probability share ÷ 100, seed 42, in node order. With one seed, every period and headway gets the
  same stops, and a smaller share is a subset of a larger one. The old construction also drew from all road nodes.
- **FRT stops** are joined to their street node (step 6 gives each stop that node's coordinates), at 0 m.
- **Per period** only the car times change: type 4 = the period's car time (`tt_<P>` of
  `<prefix>_link_period_tt.csv`) × 1.4, type 7 = the period's car time. Walk, FRT and waiting links are the same in
  every period.
- **Grid:** `micro` headways 10/15/20/30/60 × shares 50/75/100, `non_micro` the 5 headways, `micro_only` the 3
  shares, plus `auto_edges`: 24 files per period, 120 per area.
- **Settings:** walk speed 1.6 m/s; microtransit time factor 1.4; microtransit waiting time 180 s (a starting
  value, which MTSM replaces with FleetPy's waiting times).

**Outputs** (`outputs_MGRA15/<area>/super_network/`; MTSM's file names with the period appended, as proposed to
MTSM):

| File | Content |
|---|---|
| `initial_super_network_micro_hw_<h>_virstop_<s>_<P>.csv` | walk + FRT + microtransit (link types 0, 1, 2, 4, 5) |
| `initial_super_network_non_micro_hw_<h>_<P>.csv` | walk + FRT (0, 1, 2) |
| `initial_super_network_micro_only_virstop_<s>_<P>.csv` | walk + microtransit (0, 4, 5); node numbers as in `micro` |
| `auto_edges_<P>.csv` | the car network (7) |
| `super_network_info.csv` | `setting,value`: `num_walk_nodes`, `microtransit_node_offset` and the other node ranges for MTSM's `mtsm_constant_configurations.csv`, counts and settings |
| `inputs/local_edges.csv`, `inputs/road_edges_<P>.csv`, `inputs/virtual_stops_<s>.csv` | the builder's inputs: local edges, road edges with the period's car time, virtual stops per share |

All network files have `from_node,to_node,distance,travel_time,link_type,route` (m, s; `route` −1 except FRT).

**Checks** (the script stops on failure): local edges two-way, their nodes = the street nodes; per file no
duplicate (from, to); walk links = the local edges, microtransit links = the local edges; car network = every edge;
virtual stops are street nodes, smaller shares inside larger ones; every FRT stop at its node (0 m); walk, FRT and
waiting links identical in every period.

---

## 5. Output layout

```
outputs_MGRA15/
  lemon_grove/   (prefix Lemon_grove)
  downtown_sd/   (prefix Downtown_SD)
    network/      <prefix>_raw_edges.csv, _raw_nodes.csv, _mgra_access.csv, _roads.shp      (step 2)
                  pre_nodes.csv, pre_edges.csv, nodes.csv, edges.csv,
                  <prefix>_edge_kind.csv, _node_kind.csv                                    (step 3)
                  <prefix>_link_period_tt.csv, _roads_period_tt.shp                         (step 4)
    mapping/      Nodes_MGRA_mapping.csv, MGRA_Nodes_mapping.csv                            (step 3)
    fleetpy_network/  base/, 0/, 10800/, 21600/, 32400/, 55800/, 68400/, network_dynamics.csv (step 4)
    fleetpy_initial_vehicle_distribution/  imbalanced.csv                                   (step 4)
    demand/       <area>_trips_nodes_study_area_with_beta.csv, _debug_..., _trips_trace.csv,
                  _dropped_trips.csv                                                        (step 5)
                  <area>_10pct_..., _20pct_..., _25pct_trips_nodes_study_area_with_beta.csv (step 5b)
    frt/          frt_stops.csv, frt_edges.csv, frt_routes.csv, frt_stops.shp, frt_links.shp (step 6)
    super_network/  initial_super_network_*_<P>.csv, auto_edges_<P>.csv, super_network_info.csv,
                  inputs/                                                                   (step 7)
```

All coordinates are **EPSG:2230** (NAD83 / California zone 6, US ft). Node IDs in every FleetPy-facing file are
FleetPy IDs (0..N−1); the `raw_*` columns hold Bike_Net node IDs.

Also in the local `outputs_MGRA15/`, but not written by the scripts:

- `lemon_grove/backup_option_i_ratio/` and `downtown_sd/backup_ratio_median/`: the period-time outputs of the
  first build (unmatched links by class ratio, median). `build_period_travel_times.py --unmatched-rule ratio
  --class-stat median` reproduces them (on a `--no-freeways` network).
- `<area>/backup_streets_only/`: `network/`, `mapping/`, `demand/` and `fleetpy_network/` as they were before
  freeways were added (2026-11-20). `build_bikenet_networks.py --no-freeways` and steps 3–5 reproduce the CSVs
  byte for byte (the `.dbf` header date differs; the period shapefile now also has `LINK_KIND`).
- `<area>/backup_fleetpy_with_freeways/`: `fleetpy_network/` with the freeway edges, and the step-4 period files,
  as they were before 2026-11-23. `build_period_travel_times.py --fleetpy-freeways` reproduces them.
- `<area>/network/<prefix>_TNED_streets.gpkg`: QGIS comparison layers. They hold the TNED links touching the area,
  without connectors, freeways and ramps, with `in_ours` (share of length within 30 ft of our network) and `covered`
  (`in_ours` ≥ 0.8).

### Units

Travel times are in **seconds** and distances in **meters** in every file FleetPy or MTSM reads. Only the
Bike_Net-style link files keep feet and mph.

| File | Column | Unit |
|---|---|---|
| `super_network/*.csv` (network files) | `distance` / `travel_time` | meters / seconds |
| `network/edges.csv`, `fleetpy_network/base/edges.csv` | `distance` | meters (= `LENGTH` ft ÷ 3.28084) |
| | `travel_time` (free flow) | seconds (= distance ÷ max(SPEED, 10 mph)) |
| `fleetpy_network/<t>/edges_td_att.csv` | `edge_tt` (period time) | seconds |
| `network/<prefix>_link_period_tt.csv` | `distance` | meters |
| | `tt_free`, `tt_EA` … `tt_EV` | seconds |
| `network/<prefix>_roads_period_tt.shp` | `tt_free`, `AB_*`, `BA_*` | seconds |
| | `LENGTH` | feet |
| `network/<prefix>_raw_edges.csv`, `<prefix>_roads.shp` | `LENGTH` | feet (freeway rows: TNED miles × 5,280) |
| | `SPEED` | mph |
| `nodes.csv`, `pre_nodes.csv`, `<prefix>_raw_nodes.csv` | coordinates | feet (EPSG:2230) |
| `<prefix>_mgra_access.csv` | `ACCESS_DIST_FT` | feet |
| demand files | `rq_time` | seconds after midnight (3:00 = 10,800; trips after midnight run past 86,400) |
| | `parking_dur_min` (Downtown, UTC / UCSD) | minutes |
| | `income` | dollars per year, per worker |
| `frt/frt_edges.csv` | `distance` / `travel_time` | meters / seconds |
| | `from_milepost`, `to_milepost` | miles |
| `frt/frt_stops.csv` | `pos_x`, `pos_y`, `tned_x`, `tned_y`; `join_dist_ft`, `dist_outside_ft` | feet (EPSG:2230) |
| `frt/frt_routes.csv` | `length_m` / `route_length_mi` / `headway_*` / `fare` | meters / miles / minutes / dollars |

The ABM3 inputs use other units: `hwyload_*.csv` `AB_Time`/`BA_Time` are in minutes, TNED `LENGTH` is in miles
and `SPD` in mph, and `final_trips.csv` `depart` is a half-hour period (1–48).

### Reference numbers (build of 2026-11-19; period times and freeways 2026-11-20; UTC / UCSD 2026-12-22), to check a rebuild against

| | Lemon Grove | Downtown SD | UTC / UCSD |
|---|---|---|---|
| MGRA15 zones | 225 | 387 | 158 |
| street links / nodes (`--no-freeways`: directed edges) | 1,285 / 1,045 (2,570) | 1,071 / 724 (2,142) | 840 / 706 (1,680) |
| freeway links kept (miles): freeway / connector / ramp | 27 (5.74): 11 / 1 / 15 | 100 (14.90): 31 / 8 / 61 | 19 (3.16): 5 / 0 / 14 |
| ramp ends joined at a node / by a split / not joined | 5 / 2 / 1 (of 13; the rest lead to dropped freeway) | 24 / 6 / 1 (of 39) | 3 / 7 / 1 (of 17) |
| with freeways: links / nodes / directed edges | 1,314 / 1,067 / 2,601 | 1,177 / 800 / 2,255 | 859 / 725 / 1,699 |
| pickup nodes | 1,032 | 709 | 581 |
| zones with a pickup node inside / using the access node | 201 / 24 | 294 / 93 | 123 / 35 (5 of them moved along the streets) |
| links matched to TNED (share of length) | 455 (34.7%) | 769 (73.2%) | 264 (41.3%) |
| sum of edge times ÷ free flow, EA / AM / MD / PM / EV (streets only) | 1.26 / 1.36 / 1.27 / 1.35 / 1.26 | 1.94 / 2.15 / 2.02 / 2.16 / 1.95 | 1.34 / 1.44 / 1.37 / 1.46 / 1.34 |
| the same with freeways | 1.26 / 1.37 / 1.28 / 1.37 / 1.26 | 1.90 / 2.13 / 1.98 / 2.14 / 1.91 | 1.34 / 1.46 / 1.37 / 1.47 / 1.34 |
| freeway edges alone, AM | 2.46 | 1.62 | 3.59 |
| ABM3 trips with both ends in the area | 43,737 | 208,327 | 154,219 |
| dropped: income 0 / no distinct node | 512 / 527 | 6,911 / 16,665 | 1,912 / 10,697 (13,785 group-quarters income-0 trips kept) |
| **requests written** / debug | **42,698** / 427 | **184,751** / 1,848 | **141,610** / 1,416 |
| 10% / 20% / 25% samples (nested) | 4,270 / 8,540 / 10,674 | 18,475 / 36,950 / 46,188 | 14,161 / 28,322 / 35,402 |
| mean per-worker income | 64,785.7 | 81,410.0 | 70,053.5 (income-0 group quarters included) |
| FRT (2026-11-23): routes | 7: 4, 520, 851, 856, 916, 917, 936 | 21: 2, 3, 4, 5, 7, 11, 12, 20, 83, 120, 215, 225, 235, 510, 520, 530, 901, 923, 929, 992, 994 | 13: 30, 31, 41, 101, 105, 201, 202, 204, 237, 478, 479, 510, 921 |
| FRT variants / stop nodes / links | 12 / 122 / 110 | 41 / 354 / 326 | 21 / 192 / 177 |
| FRT TNED stop nodes (on boundary, ≤ 50 ft out) / street nodes joined | 45 (7) / 45 | 112 (9) / 109 | 54 (7) / 53 |
| FRT link length (sum of directed links) | 28.46 mi | 58.07 mi | 55.33 mi |
| FRT join distance median / p90 / max | 0 / 146 / 303 ft | 0 / 127 / 635 ft | 18 / 261 / 544 ft |
| super-network: `num_walk_nodes` / `microtransit_node_offset` | 1,067 / 1,189 | 800 / 1,154 | 725 / 917 |
| road edges: local (walk, microtransit) / car only | 2,574 / 27 | 2,154 / 101 | 1,680 / 19 |
| virtual stops at 50 / 75 / 100 % (seed 42) | 507 / 781 / 1,047 | 362 / 548 / 730 | 353 / 536 / 713 |
| request ends at a virtual stop, 50 / 75 / 100 % | 51.7 / 75.1 / 100 % | 46.2 / 71.5 / 100 % | 50.9 / 77.0 / 100 % |
| links per type, `micro_hw_10_virstop_75` (0 / 1 / 2 / 4 / 5) | 2,574 / 110 / 244 / 2,574 / 1,562 | 2,154 / 326 / 708 / 2,154 / 1,096 | 1,680 / 177 / 384 / 1,680 / 1,072 |

With the same inputs and seed, a rebuild reproduces these numbers and files exactly.

---

## 6. Using the outputs in FleetPy / MTSM

- **Network:** point FleetPy's `network_name` at a copy of `fleetpy_network/`, renamed as you like, under
  `data/networks/`.
- **Period travel times:** set `nw_dynamic_f,network_dynamics.csv` in the scenario config.
  - FleetPy's `NetworkBasic` reads that file and loads `<folder>/edges_td_att.csv` when
    `update_network(sim_time)` is called with **exactly** a listed time.
  - Before the first listed time it uses `base/edges.csv`. With `start_time 0` and a time step that divides 10,800
    and 1,800 (e.g. 60 s), every folder is picked up. A run that starts at e.g. 5:00 uses free flow until 6:00.
  - Without `nw_dynamic_f`, FleetPy scans the network folder for integer-named subfolders itself.
- **pandas ≥ 2:** upstream FleetPy (commit `7019960`, as vendored in MTSM) calls `Series.iteritems()` in
  `src/routing/NetworkBasic.py` `load_tt_file`. pandas 2 removed it, so change it to `.items()`, or loading the
  first period folder crashes.
- **MTSM's runner:** `fleetpy_runner.stage_inputs` copies only the `base/` files (`LG_STAGED_INPUTS`). Add the
  period folders and `network_dynamics.csv` to that list.
- **Initial vehicle positions:** copy `fleetpy_initial_vehicle_distribution/imbalanced.csv` to FleetPy's
  `data/fleetctrl/initial_vehicle_distribution/<network name>/` (MTSM: `fleetpy_runner.LG_STAGED_INPUTS`) and keep
  `op_init_veh_distribution,imbalanced.csv`. Without such a file FleetPy spreads the vehicles uniformly over **all**
  nodes, including the freeway nodes, which have no edge in `fleetpy_network/`; a vehicle placed there never moves.
  MTSM's current `imbalanced.csv` (nodes 256, 400, 600, 650, 700) is FleetPy's example file and names nodes of the
  old Lemon Grove network.
- **MTSM super-networks:** step 7 writes them, one set per period, with walking and microtransit off the freeways.
  MTSM still loads one network for every period (one `auto_edges.csv`, initial networks keyed by variant, headway
  and share only) and has 4 periods (AM to 10:00, MD to 15:00, PM to 20:00, EV) instead of ABM3's 5. Using the
  period networks needs MTSM changes (an MTSM open item, written 2026-11-23). The `--local-edges` option of
  `build_super_network.py` settles MTSM I-33 once the builder is copied back into MTSM.
  - Set `num_walk_nodes` and `microtransit_node_offset` in MTSM's constant configuration from
    `super_network_info.csv`.
  - `route` is the route number for both directions; MTSM's line cost counts a route as a line run both ways.
  - MTSM (008c6ac) charges the FRT fare and computes line length, cost and ridership output only for Lemon Grove;
    a Downtown run fails. It updates the microtransit waiting links (whole-region branch) only for Lemon Grove,
    reading `pre_nodes.csv` from the Lemon Grove folder; our `pre_nodes.csv` already has `census_tract` = 0 for
    every node, which is all the whole-region branch needs. MTSM tracks this as I-34.
- **Demand file in MTSM:**
  - MTSM reads the demand file with `read_request`, which picks columns by name and ignores the extra ones.
  - It then writes FleetPy's own request file with only `rq_time, start, end, request_id`.
  - `parking_dur_min`, `transit_15min_acc` and `transit_pass` are optional in MTSM since its commit 7d7008c.
    Older MTSM versions require all three, and this pipeline does not write `transit_15min_acc`.
- **Demand file read directly by FleetPy:**
  - every extra column becomes a request attribute (`TravelerModels.py`, `setattr`). Don't add a column named
    `mode`;
  - FleetPy's loader uses `iterrows()`, so test once that the text columns (`purpose`, `trip_mode`) cause no
    trouble.

---

## 7. Pitfalls

**Zones and time**

- **MGRA13 vs MGRA15.** The IDs overlap numerically but mean different places. A study-area list in the wrong
  zone system still "works" and silently selects scattered trips (an MGRA13 Lemon Grove list picks 9,599
  meaningless trips from ABM3). Step 5 stops if the zone list has no `share_in` column or holds IDs not in
  `mgra15.shp`.
- **`depart` is a half-hour period (1–48) starting at 3:00, not an hour.** Older code that does
  `depart * 3600` gives wrong times on ABM3 data.

**Income and cost betas**

- **Income 0 and tiny incomes.** 3.4% of ABM3 households have income 0; their trips are dropped, except
  group-quarters trips in UTC / UCSD. There, dropping them would remove 13,785 trips of UCSD dorm students, 37% of
  the area's transit trips. Some per-worker
  incomes are a few dollars; without the $5,000 floor, `bt_c_gas` reaches the thousands.

**Nodes and zones**

- **Same-zone trips in zones with a single node are dropped.** Downtown has many small zones with one node, so it
  loses 8.3% of its trips, mostly within-block walks. Lemon Grove loses 1.2%. `_dropped_trips.csv` lists them.

**Network**

- **One-way streets are not modelled.** Every street link is driven both ways; only freeways and ramps are
  one-way.
- **Only part of the freeways is in the network.** Freeway is kept only between an on-ramp and an off-ramp inside
  the area (Lemon Grove 5.7 of 17.9 mi touching the area: SR-94 between its Lemon Grove interchanges and a short
  piece of SR-125 SB; Downtown 14.9 of 25.7 mi, mostly I-5). Trips can't use interchanges just outside the area,
  because those streets aren't in the network either. In the demand files, freeways shorten the mean AM trip by
  0.1% (Lemon Grove) and 1.7% (Downtown); 0.3% / 3.2% of trips use them in AM.
- **Disconnected pieces are dropped.** A few street pieces inside the area connect to the network only through
  streets outside it, and the largest-component rule removes them: Lemon Grove 29 nodes, Downtown 16.

**Period travel times**

- **Matched and unmatched links run at different speed bases.** Matched links carry ABM3's speeds: TNED often
  has 25–30 mph where Bike_Net has 20. Unmatched links keep Bike_Net's posted speed plus ABM3's delay. In Lemon
  Grove, where 65% of the length is unmatched, unmatched local streets therefore run at about 13 mph in AM
  against about 18 mph on matched ones. Arterials and collectors line up closely. Over the whole network, AM
  times are about 1.36 × free flow in Lemon Grove and 2.15 × in Downtown, including intersection delay.
- **An earlier rule made unmatched streets too fast.** Scaling free flow by the class ratio (the first build)
  carried TNED's higher speeds onto unmatched local streets, so they came out *faster* than their posted speed
  (Lemon Grove 0.84 × free flow), and shortest paths moved onto them. The additive rule avoids this.
- **The two directions of a link can differ a lot.** TNED puts its delay at the downstream end of each link, and
  the script spreads it over the link's length.

**FRT network**

- **Stops are moved onto a street node.** MTSM boards and alights at the stop's nearest walk node with no walk in
  between, and step 6 writes that street node's coordinates as the stop position. Most stops sit on a node
  (median 0 ft); a few are moved up to 303 ft (Lemon Grove) / 635 ft (Downtown, County Admin Bldg on N Harbor Dr).
- **Run times are not ABM3's.** Every link runs at 30 mph over the distance along the route, rail included; the
  ABM3 headways and fares are only copied to `frt_routes.csv`.
- **The route line counts, not the straight line.** On a few Downtown links the route goes around a block, so the
  link is up to 3.7 × the straight distance between its stops.
- **Route lines end at the last stop inside the area.** Where a route runs on from its last inside stop to a stop
  outside, that piece has no link, even inside the area. In Lemon Grove the largest is the trolley (520) between
  Massachusetts Av station and the area's southwest edge (0.96 mi; the next station, Encanto/62nd St, is 0.8 mi
  outside). No trip inside the area is affected: there is no stop on these pieces. The gdb route lines therefore
  reach further in QGIS than `frt_links.shp`.

**Running the scripts**

- **Every script overwrites only with `--overwrite`.** Steps 3–5 depend on the previous step's outputs, so after
  rebuilding one step, rebuild everything after it.
- **Randomness:** steps 3 and 5 are seeded (42). Changing an input, the order of the draws, or the trip filter
  changes every later draw.
- **Numbers on Windows:** see the DLL issue in section 2.

---

## 8. Adapting to your own data or another area

1. **New ABM3 run, same areas:** replace the files in `data_new/demand_data/`, the gdb, and the hwyload folder
   (`--hwyload-dir`). Then rerun steps 2–5 with `--overwrite`.
2. **New area:**
   - Add an entry to `AREAS` in each script: a name, a file prefix, the zone list / polygon paths, and whether
     to draw parking (step 5).
   - Then either:
     - provide `data_new/<dir>/<prefix>_MGRA15.csv` (`MGRA, TAZ, City, share_in`) and `<prefix>_MGRA15.shp`
       yourself (any `share_in` works, e.g. 1.0), and skip step 1; or
     - give step 1 the old MGRA13 polygons and list.
   - In step 6, set the area's `exclude` list so that each route and direction keeps one variant (the script
     stops and names the variants if not).
   - Check `RESCUED_STREETS` and `DROP_NAMES` in step 2. They were written for Lemon Grove and Downtown, so look
     at the FC 0/−1 links of your area in QGIS first; give the area its own `rescued_streets` if needed (as UTC /
     UCSD does).
   - Check the income-0 trips (step 5): many in group quarters means a campus or a base. Consider
     `keep_gq_income0`.
3. **Another zone system or network source:** steps 2–5 assume Bike_Net/TNED field names and EPSG:2230. Check the
   field names in section 3 against your data first.

---

## 9. Code layout

```
build_mgra15_study_areas.py        step 1
build_bikenet_networks.py          step 2
build_fleetpy_network_mapping.py   step 3
build_period_travel_times.py       step 4
build_abm3_demand_files.py         step 5
build_abm3_demand_samples.py       step 5b: nested 10% / 20% / 25% samples of the step-5 full file
build_frt_network.py               step 6
build_period_super_networks.py     step 7
process_network.py                 network helpers used by step 3 (create_network_from_raw_edges,
                                   write_node_edge_from_pre_node_edge; IS_DEMAND and ONEWAY columns are
                                   optional); other functions there are legacy and contain hard-coded local paths
generate_demand_files.py           legacy MGRA13/ABM2-era demand pipeline (select_trips,
                                   map_mgra_to_nodes, TRPartA_demand_files, synthesize_requests_with_trend_time,
                                   ...). Not used by the steps above; kept for reference and older studies
rebuild_mgra_road_overlays.py      legacy: rebuilds the MGRA13 QGIS overlay CSVs used by generate_demand_files.py
build_super_network.py             MTSM's pre_process/build_super_network.py (from MTSM 008c6ac) with one addition,
                                   --local-edges (2026-11-23, MTSM I-33): the road edges walkers and microtransit
                                   may use; the others (freeways, ramps) are car only. Without the option it writes
                                   the same files as MTSM's version (checked byte for byte). Builds one
                                   super-network (walk, FRT, microtransit) and the car network; used by step 7.
                                   To be copied back into MTSM
CLAUDE.md                          detailed working notes: every decision, check and count behind the pipeline
```

`CLAUDE.md` records the reasoning behind each rule (why a threshold, which alternatives were rejected, and the
counts at each stage), the known issues in the legacy code, and where each raw file came from.
