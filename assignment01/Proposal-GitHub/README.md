# data-science-project

# Imbalance in the Tide: Spatiotemporal Characteristics and Weather Effects of Shared Bicycle Morning-Peak Supply-Demand Tides in Xiamen

**Project status:** Completed analysis pipeline and portfolio-ready project; dashboard and documentation are included  
**Course:** CISC7204 Data Science and Data Visualization  
**Author:** ZHOU YUYI (MC641857)

## Problem / Research Question

Shared bicycle systems often experience severe morning-peak supply-demand imbalance: some parking zones accumulate too many bicycles, while others face shortages. This project analyzes shared bicycle morning-peak “tidal imbalance” in Xiamen, China.

**Research questions:**

1. During morning peak hours (6:00–10:00 AM) in Xiamen, in which specific regions and time periods is shared bicycle tidal imbalance most severe?
2. What is the marginal effect of weather conditions (temperature, humidity, wind speed, pressure) on the degree of tidal imbalance? Precipitation was planned as a fourth variable, but could not be estimated from the released weather file (see Key Findings).

The project builds a reproducible analysis pipeline and an interactive visualization dashboard that helps operations personnel identify where and when redistribution is most needed.

## Dataset Source and Usage Permissions

**Data source:**

- Zenodo record: https://zenodo.org/records/17415891  
  DOI: 10.5281/zenodo.17415891
- Companion paper: https://www.nature.com/articles/s41597-025-06534-z

The dataset covers five consecutive weekdays from 21 to 25 December 2020 during morning peak hours (6:00–10:00 AM) in Xiamen. It includes:

- 220,675 validated trip records from 53,630 unique bicycles (441,350 unlock/lock events)
- 2,849,243 GPS trajectory points sampled at 30-second to 2-minute intervals
- 14,071 electronic fence (parking zone) records with four-corner coordinates; the fence file used in this run contains 10,522 rows, of which 10,517 have unique `FENCE_ID`
- Hourly weather observations (temperature, humidity, wind speed, pressure, precipitation, weather-condition code)
- An OSM-derived bicycle-accessible road network, supplied with the dataset but not used in the current pipeline

**Usage permissions:**

- The dataset is openly archived on Zenodo; check the licence terms on the record before using or redistributing any data. The companion paper is published under CC BY-NC-ND 4.0.
- This repository does **not** redistribute the raw order, trajectory, fence or weather files; they must be downloaded from Zenodo. Raw data stays local and is not committed.
- The repository stores code, documentation and derived outputs, including one de-identified extract (`outputs.zip`: a cleaned order table with anonymised `BICYCLE_ID`, a trajectory sample, fence-level statistics, figures and the dashboard HTML). No user-level identifiers are included.
- No passwords, API keys or personal data are included in this repository.

## Methods and Tools

**Methods:**

1. Data loading and data-quality assessment: the order, fence and trajectory files are shipped as `.csv`-named Excel workbooks and are read with `read_excel`; field checks, duplicate `FENCE_ID` removal, missing-value counts, and a data dictionary.
2. Tidal imbalance quantification: each unlock/lock event is assigned to the nearest fence centroid (≤500 m, projected metres + `cKDTree`); inflow (lock) and outflow (unlock) are counted per fence per 30-minute slot; net inflow = inflow − outflow, and the imbalance index = net inflow / empirical capacity × 100%, where capacity is the maximum–minimum concurrent parked bicycles observed for that fence over the window.
3. Spatiotemporal clustering: KMeans (k = 4, chosen against silhouette scores for k = 2–8) on each active fence’s eight-slot imbalance profile; DBSCAN (700 m, haversine) to group contiguous spatial regions.
4. Hotspot identification: ranking fences by worst cumulative morning deficit and accumulation, producing top-20 lists.
5. Weather-effect modelling: two-way fixed-effects regression (fence and date, within estimator) with HC1 robust standard errors, giving coefficients and 95% confidence intervals, plus temperature × early-peak and temperature × cluster interactions; Random Forest (XGBoost when installed) with day-wise `GroupKFold` for prediction and feature importance.
6. Redistribution simulation: pre-positioning bicycles before 6:00 at each deficit fence equal to its maximum cumulative shortfall, compared with a no-redistribution baseline across fleet sizes K = 10–100, measured in bike·30 min unmet demand.
7. Interactive visualization: a Folium dashboard for date and time-slot selection, with fences coloured by imbalance index and click-through details; static heatmaps and a coefficient plot in Matplotlib/Seaborn.

**Tools:**

- Python, Jupyter Notebook
- Pandas, NumPy, SciPy (`cKDTree`)
- scikit-learn (KMeans, DBSCAN, RandomForest, GroupKFold)
- Statsmodels (fixed-effects regression, HC1)
- Matplotlib, Seaborn, Plotly
- Folium (interactive map)
- openpyxl (reading the Excel-formatted raw files)
- XGBoost (optional)

## Key Findings and One Limitation

**Key findings (from the current pipeline run):**

- The pipeline processes 220,675 trips (441,350 unlock/lock events), 2,849,243 trajectory points and 10,517 fences; 4,355 fences are active (≥20 events over the five days, 90.4% of all events) and split into four tidal patterns — three accumulation patterns and one deficit pattern (“first-out-then-in”, 1,718 fences).
- Imbalance is worst around 7:00–8:30. Accumulation clusters reach +0.06 capacity-% while the deficit cluster falls to −0.05, and the two directions are mirror images of each other (Figure 1).
- Weather marginal effects are small but mostly significant (p < 0.05): temperature +0.0037, humidity −0.0006, wind speed −0.0005, pressure +0.0061 per unit; the 6:00–7:30 early-peak term is −0.044 and the temperature × early-peak interaction +0.003. Precipitation cannot be estimated: the `PRCP` column is constant 0 in the released weather file.
- Predictive performance is modest: Random Forest R² ≈ 0.08 (RMSE 0.083, MAE 0.049) under day-wise 5-fold `GroupKFold`; the strongest features are temperature × cluster, lagged imbalance and fence capacity.
- Pre-positioning is effective in simulation: unmet demand drops by about 93% in every scenario (K = 10: 693 → 50 bike·30 min), and the top-20 fences improve by 92–95%.

> Note: these figures come from a single run on the 21–25 December 2020 window; the final report may refine the plots and interpretation.

**One limitation:**

The dataset covers only five consecutive weekdays (21–25 December 2020) during 6:00–10:00 AM in one city. Findings therefore may not generalize to weekends, other seasons, other times of day or other cities, and demand is inferred from unlock/lock events rather than observed unmet demand.

## Visualizations

Figures are generated by the notebook into `outputs/figs/` inside `assignment01/Proposal-GitHub/outputs.zip`; the two reproduced here are committed under `assignment01/Proposal-GitHub/figures/`.

1. **Figure 1: Spatiotemporal heatmap of morning-peak tidal imbalance.**  
   Four tidal-pattern clusters (rows) × eight 30-minute slots (columns), 5-day mean of the capacity-normalized imbalance index. Red indicates accumulation; blue indicates deficit.

   ![Figure 1: Spatiotemporal heatmap of tidal imbalance](figures/fig1a_heatmap_cluster_slot.png)

2. **Figure 2: Marginal effects of weather variables on tidal imbalance.**  
   Forest plot of the two-way fixed-effects coefficients with 95% confidence intervals (HC1 robust standard errors) for temperature, humidity, wind speed and pressure, together with the early-peak and cluster interactions.

   ![Figure 2: Weather marginal effects](figures/fig2_forest_weather.png)

Additional figures in `outputs.zip`: `fig1b` (day × slot heatmap), `fig1c` (cluster profiles and spatial distribution), `fig2a`/`fig2b` (correlation and feature importance), `fig3` (predicted vs actual), `fig4a`/`fig4b` (dispatch curves and efficiency), plus the interactive Folium dashboard (`outputs/dashboard_2020-12-21_0800.html`).

## Repository Structure

```text
data-science-project/
├── README.md
├── CISC7204-Assgn01-MC641857-PreliminaryProjectProposal.docx
├── CISC7204_Xiamen_SharedBike_Tidal_Analysis.ipynb
├── Imbalance in the Tide_...Xiamen.ipynb
├── figures/
│   ├── fig1a_heatmap_cluster_slot.png
│   └── fig2_forest_weather.png
├── outputs.zip
├── requirements.txt
└── PEER_FEEDBACK.md

Raw data (order / trajectory / electronic fence / weather) is not committed;
download it from Zenodo and keep it outside the repository.
```


## Reproduction

1. Download the shared-bicycle dataset from [Zenodo](https://zenodo.org/records/17415891) and keep the raw files outside this repository.
2. Create a Python 3.10 or 3.11 environment and install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Open `CISC7204_Xiamen_SharedBike_Tidal_Analysis.ipynb` in Jupyter and run the cells from top to bottom. Set the input paths in the first configuration cell to the downloaded raw files.
4. The saved `outputs.zip` contains the tables, figures and dashboard produced by the current run.

## Project Links

- **Live portfolio:** https://zhouyuyi-mc641857.github.io/data-science-portfolio/
- **Project repository:** https://github.com/ZHOUYUYI-MC641857/data-science-project

## Portfolio Findings and Limitation

The strongest imbalance occurs around 07:00–08:30. Accumulation clusters reach about +0.06 capacity-normalized index, while the deficit cluster reaches about −0.05. The fixed-effects model estimates small weather effects, and the redistribution simulation reduces unmet demand by about 93% across the tested fleet sizes.

The data cover five weekdays from 21–25 December 2020, only the 06:00–10:00 period, and one city. Results may not generalize to weekends, other seasons, other time periods or other cities.

## Peer Feedback

A peer reviewer noted that the repository link and reproduction path were difficult to identify and that the main figures were hidden inside `outputs.zip`. I responded by adding direct project links, a reproducibility section, and two readable figures under `figures/`. These changes are recorded in the commit message `Add reproducibility links and portfolio figures`.
