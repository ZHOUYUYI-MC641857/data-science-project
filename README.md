# Imbalance in the Tide

## Spatiotemporal Characteristics and Weather Effects of Shared Bicycle Morning-Peak Supply-Demand Tides in Xiamen

**Project status:** Completed analysis pipeline and portfolio-ready project  
**Course:** CISC7204 Data Science and Data Visualization  
**Author:** ZHOU YUYI (MC641857)

## Overview

Shared-bicycle systems can experience severe morning-peak supply-demand imbalance. Some parking zones accumulate too many bicycles, while others face shortages. This project measures the morning-peak tidal imbalance of shared bicycles in Xiamen, China, and identifies when and where redistribution is most needed.

The project includes a reproducible analysis pipeline and an interactive visualisation dashboard for exploring spatial, temporal, and weather-related patterns.

## Research Questions

1. During the 06:00–10:00 morning peak in Xiamen, which regions and time periods show the most severe shared-bicycle tidal imbalance?
2. How are temperature, humidity, wind speed, and pressure associated with the degree of tidal imbalance?

Precipitation was included in the original research plan, but its effect could not be estimated because the precipitation column in the released weather file is constant.

## Data Sources and Permissions

The project uses the following openly archived sources.

- [Zenodo dataset](https://zenodo.org/records/17415891)
- [Companion paper](https://www.nature.com/articles/s41597-025-06534-z)

The dataset covers five consecutive weekdays from 21 to 25 December 2020 during the 06:00–10:00 morning peak in Xiamen. It contains:

- 220,675 validated trip records from 53,630 unique bicycles
- 2,849,243 GPS trajectory points sampled at 30-second to 2-minute intervals
- 14,071 electronic-fence records with four-corner coordinates
- Hourly weather observations for temperature, humidity, wind speed, pressure, precipitation, and weather-condition code
- An OSM-derived bicycle-accessible road network supplied with the dataset

The raw order, trajectory, fence, and weather files are not redistributed in this repository. Download them from Zenodo and keep them outside the repository. The repository contains code, documentation, derived outputs, and a de-identified extract. No passwords, API keys, or user-level personal data are included.

Check the licence terms on Zenodo before using or redistributing the data. The companion paper is published under CC BY-NC-ND 4.0.

## Methods

### Data preparation

- Read the CSV-named Excel workbooks with <code>read_excel</code>.
- Check field types, missing values, duplicates, and data quality.
- Remove duplicate <code>FENCE_ID</code> values and create a data dictionary.

### Tidal-Imbalance Index

- Assign each unlock and lock event to the nearest electronic-fence centroid within 500 metres.
- Use projected metres and <code>cKDTree</code> for the nearest-fence search.
- Count inflow and outflow for each fence in 30-minute time slots.
- Calculate net inflow as <code>inflow - outflow</code>.
- Normalize net inflow by each fence's empirical capacity, defined as the maximum minus minimum concurrent parked bicycles observed during the study window.

### Weather Analysis and Prediction

The project uses fixed-effects regression with HC1 robust confidence intervals to estimate weather associations. Machine-learning models are also used to assess prediction performance. The accompanying dashboard presents the main spatial, temporal, and weather results.

## Key Findings

- The strongest accumulation and deficit patterns occur around 07:00–08:30.
- The heatmap shows accumulation clusters reaching approximately +0.06 on the capacity-normalised imbalance index.
- The main deficit cluster reaches approximately -0.05.
- The weather coefficient plot reports two-way fixed-effects estimates with HC1 robust confidence intervals for temperature, humidity, wind speed, pressure, and interaction terms.
- Precipitation could not be estimated because its released data column is constant.
- The prediction model has modest out-of-sample performance, so the results should be interpreted as exploratory evidence rather than an operational forecasting guarantee.

## Project Files

The portfolio-ready files are located in [assignment01/Proposal-GitHub/](assignment01/Proposal-GitHub/).

- Jupyter Notebook with the analysis pipeline
- [requirements.txt](assignment01/Proposal-GitHub/requirements.txt)
- [figures/](assignment01/Proposal-GitHub/figures/) with the two main visualisations
- <code>outputs.zip</code> with saved outputs and dashboard files
- [PEER_FEEDBACK.md](assignment01/Proposal-GitHub/PEER_FEEDBACK.md)

## Reproduction

1. Download the shared-bicycle data from [Zenodo](https://zenodo.org/records/17415891) and keep the raw files outside this repository.
2. Create a Python 3.10 or 3.11 environment.
3. Install the dependencies.

   ~~~bash
   python -m pip install -r assignment01/Proposal-GitHub/requirements.txt
   ~~~

4. Open [CISC7204_Xiamen_SharedBike_Tidal_Analysis.ipynb](assignment01/Proposal-GitHub/CISC7204_Xiamen_SharedBike_Tidal_Analysis.ipynb) in Jupyter.
5. Set the local input paths and run all cells.

## Limitations

The data cover only five weekdays, one city, and the 06:00–10:00 period. The results may not generalise to weekends, other seasons, other times of day, or other cities. The constant precipitation variable prevents estimation of its marginal effect. Additional dates and cities are needed to validate the findings.

## Project Links

- **Live portfolio:** [zhouyuyi-mc641857.github.io/data-science-portfolio](https://zhouyuyi-mc641857.github.io/data-science-portfolio/)
- **Project repository:** [github.com/ZHOUYUYI-MC641857/data-science-project](https://github.com/ZHOUYUYI-MC641857/data-science-project)
