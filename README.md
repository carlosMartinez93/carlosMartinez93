# Carlos Martinez

Senior Data Analyst in Rio de Janeiro, with 4+ years across finance, marketing and revenue operations.
My background is in Electrical Engineering, so energy is where I go deepest.

I build data projects from the public source to the answer, and I write down what the data cannot support.

[Portfolio site](https://carlosmartinez93.github.io) · [LinkedIn](https://www.linkedin.com/in/carlos-henrique-calvo-martinez-044ab9124/)

[Microsoft Certified: Power BI Data Analyst Associate (PL-300)](https://learn.microsoft.com/api/credentials/share/pt-br/carlos-martinez-5313/20A8B70ACBFC3A51?sharingId=7F013E0968607883)

Executive MBA (FGV, electric power sector), postgraduate specialization in Business Intelligence (PUC-Rio) and a degree in Electrical Engineering.

## Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square) ![DAX](https://img.shields.io/badge/DAX-5C2D91?style=flat-square)

**Data warehouse and modeling**<br>
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlebigquery&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-333333?style=flat-square&logo=duckdb&logoColor=white)

**Analysis and visualization**<br>
![Power BI](https://img.shields.io/badge/Power_BI-B8860B?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Plotly Dash](https://img.shields.io/badge/Plotly_Dash-3F4F75?style=flat-square&logo=plotly&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Automation and quality**<br>
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured projects

### [Fuel Weather ELT](https://github.com/carlosMartinez93/fuel-weather-elt)

**Question:** does rainfall in sugarcane regions help explain ethanol and gasoline prices in Brazil?

**Answer:** not in this data. I tested 90 combinations of state, product and time lag, and none stayed significant after seasonal adjustment and correction for multiple tests.

**What runs today:** a daily ELT on GitHub Actions and a public fuel price dashboard fed by the same pipeline.

`Python` `BigQuery` `dbt` `GitHub Actions` · [Live dashboard](https://carlosmartinez93.github.io/fuel-weather-elt/dashboard/) · [dbt docs](https://carlosmartinez93.github.io/fuel-weather-elt/)

### [ONS Energy Pipeline](https://github.com/carlosMartinez93/ons-energy-pipeline)

**Question:** how does the generation mix relate to the marginal cost of electricity in each region of Brazil's grid?

**Answer:** in 2024, marginal cost in the Southeast went from about R$ 7/MWh in January to June to R$ 516/MWh in October, after months of weak river inflow. The 05h to 13h hours and Sundays were cheaper in every year from 2021 to 2025.

**What it delivers:** tested dbt models that bring hourly generation and half-hourly cost data to a single grain.

**Worth a look:** the 768 missing cost rows, traced to four full days with no published data. A dbt test now fails if a new gap appears.

`Python` `BigQuery` `dbt` `GitHub Actions` `Power BI` · [Report screenshots](https://github.com/carlosMartinez93/ons-energy-pipeline#power-bi-report)

### [Brazilian Energy Matrix](https://github.com/carlosMartinez93/brazil-energy-matrix)

**Question:** how has Brazil's electricity mix changed since 2016?

**Answer:** wind generation grew from 30.7 TWh in 2016 to 115.4 TWh in 2025. Hydro is still the largest source, with 57.7% of generation in 2025.

**Worth a look:** the solar series jumps in May 2023, so the dashboard refuses to compare years across that break.

`Python` `Plotly Dash` `SQL` `pytest` · [Live dashboard](https://brazil-energy-matrix.onrender.com) (free server, first load can take about 1 minute) · built on the ONS Energy Pipeline above

### [NYC Yellow Taxi Analytics](https://github.com/carlosMartinez93/nyc-taxi-analytics)

**Question:** where, when and through which channel does a cab earn the most?

**Answer:** yellow taxi trips grew 7.4% in 2024, and app-booked trips explain 99% of the increase. Airports earn less per mile than Manhattan but more per occupied hour.

`Python` `DuckDB` `SQL` · 114 million trips, 2022 to 2024


### [Solar Retention and Referral Study](https://github.com/carlosMartinez93/solar-retention-referral-study)

*Applied study with public telecom data and simulated referrals.*

**Question:** who is likely to cancel a solar subscription, and is a higher referral reward worth it?

**Answer:** the 20% highest-risk customers hold 48% of cancellations. The higher reward should be piloted, not scaled, because the simulated test was underpowered.

`Python` `scikit-learn` `statsmodels` · churn propensity, A/B testing, cohorts
