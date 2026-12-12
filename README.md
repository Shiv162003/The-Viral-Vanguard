<h1 align="center">The Viral Vanguard</h1>

<p align="center">
  Spotting COVID-19 outbreaks early by reading the virus in Pune's wastewater.
</p>

<p align="center">
  <a href="https://theviralvanguard.streamlit.app/"><img src="https://img.shields.io/badge/Live%20app-Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Live app"></a>
  <img src="https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Maps-folium-77B829" alt="folium">
</p>

---

## The idea

People shed the virus before they feel sick, and it ends up in sewage. Testing wastewater at fixed points across a city shows where the virus is rising, often before clinics see a jump in cases.

This project follows sewage samples from sites across Pune and Pimpri-Chinchwad. Each sample has RT-PCR Ct values for three SARS-CoV-2 genes (N, E and RdRp) and a positive or negative result. A lower Ct value means more virus in the sample.

<p align="center">
  <img src="docs/images/monthly_positivity.png" alt="Monthly wastewater samples and positivity rate" width="780">
</p>

**In the data:** 1,728 tested samples from October 2021 to February 2023, of which 453 were positive. Positivity rose above 50% in early 2022 and again in mid 2022, and fell close to zero by the end of 2022.

## What the notebooks do

| Step | Notebook | What it does |
|---|---|---|
| EDA | [Why Pune](EDA%20(1)%20why%20Pune%20is%20a%20good%20place%20to%20perfor%20the%20experiments.ipynb) | Compares COVID-19 cases, recoveries and deaths across Maharashtra's districts to show why Pune is a good place to study |
| EDA | [Cases by area](EDA(plotting%20the%20number%20of%20cases%20in%20every%20area).ipynb) | Positive samples by location and over time |
| Prep | [Data preprocessing](1-data%20preprocessing.ipynb) | Checks missing values and drops columns not needed |
| DP 1 | [Split by region](DP(1)%20separating%20the%20data%20into%20different%20region%20csvs.ipynb) | Splits the samples into one CSV per area |
| DP 2 | [Ct trends](DP(2)-experimenting%20with%20the%20data%20trying%20to%20extract%20data%20using%20linear%20regression%20model.ipynb) | Fits a linear trend to each gene's Ct values over time |
| DP 3 | [Models per area](DP(3)%20applying%20all%20the%20model%20possible%20on%20the%20data.ipynb) | Ct trend slopes per area, plus random forest and decision tree models that predict the PCR result from the three Ct values |
| DP 4 | [Map and distances](DP(4)-mapping%20all%20the%20places%20on%20a%20map%20with%20the%20number%20of%20cases%20and%20calculating%20the%20distance%20between%20them.ipynb) | Puts the 17 areas on a map with their positive counts and measures how far apart they are |

<table>
<tr>
<td align="center"><img src="docs/images/positives_by_site.png" alt="Positive samples by location" width="420"><br><sub>Positive samples at each sampling point</sub></td>
<td align="center"><img src="docs/images/ct_correlation.png" alt="Correlation between Ct values and PCR result" width="330"><br><sub>How the three Ct values relate to the PCR result</sub></td>
</tr>
</table>

## Repo layout

```
files/              cleaned sample data, one CSV per area, plus merged files
Creating individual data/   working notebooks used to build the per-area CSVs
research papers/    papers on wastewater-based epidemiology used for background
try/                chart experiments
```

## Run it

```bash
git clone https://github.com/Shiv162003/the-viral-vanguard.git
cd the-viral-vanguard
pip install pandas numpy matplotlib seaborn plotly scikit-learn folium jupyter
jupyter notebook
```

The notebooks read CSVs by file name, so open them with the `files/` folder as the working directory, or copy the CSV you need next to the notebook.

## Background reading

The `research papers` folder holds the studies this work builds on, including wastewater surveillance in Ahmedabad and Bangalore and methods for wastewater-based epidemiology of SARS-CoV-2.
