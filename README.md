# data-science-project# Imbalance in the Tide: Spatiotemporal Characteristics and Weather Effects of Shared Bicycle Morning-Peak Supply-Demand Tides in Xiamen
**Project status:** Completed analysis pipeline and portfolio-ready project; dashboard and documentation are included  
**Course:** CISC7204 Data Science and Data Visualization  
**Author:** ZHOU YUYI (MC641857)

## Problem / Research Question

Shared bicycle systems often experience severe morning-peak supply-demand imbalance: some parking zones accumulate too many bicycles, while others face shortages. This project analyzes shared bicycle morning-peak “tidal imbalance” in Xiamen, China.
**Research questions:**
1. During morning peak hours (6:00–10:00 AM) in Xiamen, in which specific regions and time periods is shared bicycle tidal imbalance most severe?
2. What is the marginal effect of weather conditions (temperature, humidity, wind speed, pressure) on the degree of tidal imbalance? Precipitation was planned as a fourth variable, but could not be estimated from the released weather file (see Key Findings).The project builds a reproducible analysis pipeline and an interactive visualization dashboard that helps operations personnel identify where and when redistribution is most needed.

## Dataset Source and Usage Permissions

**Data source:** 
Zenodo record: https://zenodo.org/records/17415891    
DOI: 10.5281/zenodo.17415891 
Companion paper: https://www.nature.com/articles/s41597-025-06534-z
The dataset covers five consecutive weekdays from 21 to 25 December 2020 during morning peak hours (6:00–10:00 AM) in Xiamen. 
It includes: 220,675 validated trip records from 53,630 unique bicycles (441,350 unlock/lock events)- 2,849,243 GPS trajectory points sampled at 30-second to 2-minute intervals- 14,071 electronic fence (parking zone) records with four-corner coordinates; the fence file used in this run contains 10,522 rows, of which 10,517 have unique `FENCE_ID`
Hourly weather observations (temperature, humidity, wind speed, pressure, precipitation, weather-condition code)- An OSM-derived bicycle-accessible road network, supplied with the dataset but not used in the current pipeline
**Usage permissions:**- The dataset is openly archived on Zenodo; check the licence terms on the record before using or redistributing any data. The companion paper is published under CC BY-NC-ND 4.0. 
This repository does **not** redistribute the raw order, trajectory, fence or weather files; they must be downloaded from Zenodo. Raw data stays local and is not committed.
The repository stores code, documentation and derived outputs, including one de-identified extract (`outputs.zip`: a cleaned order table with anonymised `BICYCLE_ID`, a trajectory sample, fence-level statistics, figures and the dashboard HTML). No user-level identifiers are included.
No passwords, API keys or personal data are included in this repository.

## Methods and Tools

**Methods:** 
1. Data loading and data-quality assessment: the order, fence and trajectory files are shipped as `.csv`-named Excel workbooks and are read with `read_excel`; field checks, duplicate `FENCE_ID` removal, missing-value counts, and a data dictionary.
2. Tidal imbalance quantification: each unlock/lock event is assigned to the nearest fence centroid (≤500 m, projected metres + `cKDTree`); inflow (lock) and outflow (unlock) are counted per fence per 30minute slot; net inflow = inflow − outflow, and the imbalance index = net inflow / empirical capacity × 100%, where capacity is the maximum–minimum concurrent parked bicycles observed for that fence over the window.

## Submission Files

The portfolio-ready project files are in [`assignment01/Proposal-GitHub/`](assignment01/Proposal-GitHub/), including the Notebook, `requirements.txt`, two visible figures, `outputs.zip`, and `PEER_FEEDBACK.md`.

## Reproduction

1. Download the shared-bicycle data from [Zenodo](https://zenodo.org/records/17415891) and keep raw files outside this repository.
2. Create a Python 3.10 or 3.11 environment and run `python -m pip install -r assignment01/Proposal-GitHub/requirements.txt`.
3. Open `assignment01/Proposal-GitHub/CISC7204_Xiamen_SharedBike_Tidal_Analysis.ipynb` in Jupyter, set the input paths, and run all cells.

## Project Links

- **Live portfolio:** https://zhouyuyi-mc641857.github.io/data-science-portfolio/
- **Project repository:** https://github.com/ZHOUYUYI-MC641857/data-science-project
