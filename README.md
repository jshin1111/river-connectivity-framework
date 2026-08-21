# River Fragmentation and Connectivity: Analysis Code

Code accompanying Shin & Song, *Ecological Indicators*. Upper Colorado River Basin (HUC4 1401), 132,487-node directed graph.

## What each file produces

| File | Produces |
|---|---|
| `Figure_6.py` | **Figure 6** — temperature map (A), temperature histogram (B) |
| `Figure_7.py` | **Figure 7** — coldwater patch map (A), ranked patch sizes (B) |
| `Figure_8.py` | **Figure 8** — barrier map (A), RPI priority map (B) |
| `Figure_9_rev1.py` | **Figure 9** — BHI (A), HCI (B), CCP (C), cross-catchment barriers (D) |
| `Figure_10_rev1.py` | **Figure 10** — NHI map (A), NHI histogram (B), temperature–HCI scatter (C), catchment boxplot (D) |
| `Figure_11_rev1.py` | **Figure 11** — warming scenario maps (A1–A4), habitat loss (B), thermal shift (C), elevation bands (D), catchment vulnerability (E) |
| `Table_1.py` | **Table 1** — System Integrity (SI) value |
| `rpi_intervention_simulation.py` | **Table 3** — removal and retrofit ΔCE; also the CE barrier-class decomposition in Section 3.2 |
| `pri_threshold_sensitivity.py` | **Section 3.3** — RPI rank stability under ±2 °C temperature perturbation |
| `nhi_ccp_ablation.py` | **Section 3.6** — NHI three-component ablation (Spearman ρ across 265 catchments) |
| `SI_table_and_figure.py` | **Figure S1** and **Table S2** — proxy vs NorWeST temperature validation |

Console banners inside `Figure_6` to `Figure_11` print an older numbering scheme offset by five ("FIGURE 1" = manuscript Figure 6). Internal output filenames such as `Figure4_catchment_analysis.csv` and `Figure5_catchment_health.csv` correspond to manuscript Figures 9 and 10.

## Requirements

Python 3.9+. `numpy`, `pandas`, `networkx`, `scipy`, `matplotlib`, plus `geopandas` (`SI_table_and_figure.py`) and `tqdm` (`rpi_intervention_simulation.py`).

## Input data

Not redistributed. Place in `INPUT_DIR`:

- `full_hu4_1401_with_coords.csv` — derived from USGS NHDPlus High Resolution, HUC4 1401
- `NID_dams_hu4_1401.csv` — USACE National Inventory of Dams
- `S_USA.NorWeST_PredictedStreams.shp` — NorWeST predicted stream temperatures (column `S1_93_11`), validation only

Edit `INPUT_DIR` and `OUTPUT_DIR` at the top of each script. They are hardcoded to an HPC path.

## Running

`Figure_6` to `Figure_11` are self-contained and run in any order. Run `Figure_9_rev1` and `Figure_10_rev1` before `nhi_ccp_ablation.py`, which reads their CSV outputs. Random seed is 42 throughout.

## Conventions worth knowing

- **Natural slope barriers (gradient > 8%) are assigned passability zero**, not a graded value. Dams are assigned 0.5 / 0.3 / 0.1 by height class and attenuate multiplicatively. Passability is symmetric in both directions.
- **Sub-catchments are nested residual areas.** Outlets are confluences reaching 500 km²; each node is assigned to the smallest outlet downstream of it. Units under 50 nodes are dropped, leaving 265. The units do not each drain 500 km².
- **BHI is defined only on the 52,932 confluences** with in-degree ≥ 2 and at least two incoming reach temperatures. Components are normalised within that set, and the top-5% threshold is taken within it.
- **CE** uses 1,000 stream-order-stratified nodes (999,000 ordered pairs) with the dispersal kernel applied and no distance cut-off. The 50 km truncation applies to HCI and patch delineation only.
- **HCI** is sampled at 5,000 nodes, bounded at 50 km, and prunes paths below 0.01 cumulative passability. The basin mean substitutes at non-sampled nodes in NHI.
- **RPI** is the unscaled product `U × C × (1 − P) × Θ` in Table 3 and Figure 8(B). `pri_threshold_sensitivity.py` ranks on `RPI_norm`, with U min–max normalised, so rank correlations are comparable across perturbations. Both columns are written to its output CSV.
- **Figure 10(D)** plots the 15 highest- and 15 lowest-ranked sub-catchments of 265, labelled C1–C30. The 235 intermediate units are not shown.



## License

[MIT or CC BY 4.0]
