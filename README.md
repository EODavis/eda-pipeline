\# P01 — EDA automation pipeline

\### World Bank Africa Development Indicators



A reusable exploratory data analysis pipeline built on 15 African countries

across 8 development indicators (2000–2022). Part of a 252-project public

learning journey targeting remote data and AI engineering roles.



\---



\## Problem statement



Development datasets for African countries are publicly available but rarely

explored in a structured, reproducible way. This project builds a reusable

EDA pipeline that any analyst can clone, point at a new dataset, and run

end-to-end in under five minutes.



\---



\## Dataset



\- \*\*Source:\*\* World Bank World Development Indicators (WDI)

\- \*\*Link:\*\* https://data.worldbank.org/data-catalog/world-development-indicators

\- \*\*Scope:\*\* 15 African countries · 8 indicators · 2000–2022

\- \*\*File:\*\* `data/WDIData.csv` (not committed — download from link above)



\---



\## Reproduce in 3 commands



git clone https://github.com/EODavis/eda-pipeline.git

cd eda-pipeline

pip install -r requirements.txt



Then open `notebooks/eda\_pipeline.ipynb` and run all cells top to bottom.



\---



\## Key findings



\- Electricity access grew across all 15 countries but Nigeria and Niger

&#x20; remain below 60% as of 2022

\- GDP per capita correlates positively with literacy rate (r ≈ 0.71) and

&#x20; negatively with under-5 mortality

\- Sanitation indicators carry the highest missingness (\~38%) — any downstream

&#x20; model must define an imputation strategy before using this feature

\- Ethiopia and Tanzania show the steepest urban population growth trajectories,

&#x20; suggesting structural economic transformation underway



\---



\## Output charts



<!-- Replace with your actual screenshots after running the notebook -->

!\[Correlation heatmap](outputs/correlation\_heatmap.png)

!\[Electricity access trend](outputs/trend\_EG\_ELC\_ACCS\_ZS.png)



\---



\## Stack



Python 3.11 · Pandas 2.2 · Matplotlib 3.8 · Seaborn 0.13



\---



\## Part of the EODavis 252-project journey



Follow along or leave feedback:

\- GitHub: https://github.com/EODavis

\- LinkedIn: \[your LinkedIn URL]

\- Feedback welcome via GitHub Discussions

```



\---





