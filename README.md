# Carlos Martinez

Data Analyst and Analytics Engineer in Rio de Janeiro, with 4+ years across finance, marketing and revenue operations.
My background is in Electrical Engineering, so energy is where I go deepest.

I build data projects from the public source to the answer, and I write down what the data cannot support.

[Portfolio site](https://carlosmartinez93.github.io) · [LinkedIn](https://www.linkedin.com/in/carlos-henrique-calvo-martinez-044ab9124/)

## Featured projects

### [Fuel Weather ELT](https://github.com/carlosMartinez93/Fuel_Weather_ELT)

**Question:** does rainfall in sugarcane regions help explain ethanol and gasoline prices in Brazil?

**Answer:** not in this data. I tested 90 combinations of state, product and time lag, and none stayed significant after seasonal adjustment and correction for multiple tests.

**What runs today:** a daily ELT on GitHub Actions and a public fuel price dashboard fed by the same pipeline.

`Python` `BigQuery` `dbt` `GitHub Actions` · [Live dashboard](https://carlosmartinez93.github.io/Fuel_Weather_ELT/dashboard/) · [dbt docs](https://carlosmartinez93.github.io/Fuel_Weather_ELT/)

### [ONS Energy Pipeline](https://github.com/carlosMartinez93/ons-energy-pipeline)

**Question:** how does the generation mix relate to the marginal cost of electricity in each region of Brazil's grid?

**Answer:** in 2024, marginal cost in the Southeast went from about R$ 7/MWh in January to June to R$ 516/MWh in October, after months of weak river inflow. The 05h to 13h hours and Sundays were cheaper in every year from 2021 to 2025.

**What it delivers:** tested dbt models that bring hourly generation and half-hourly cost data to a single grain.

**Worth a look:** the 768 missing cost rows, traced to four full days with no published data. A dbt test now fails if a new gap appears.

`Python` `BigQuery` `dbt` `GitHub Actions`

### [Brazilian Energy Matrix](https://github.com/carlosMartinez93/brazil-energy-matrix)

**Question:** how has Brazil's electricity mix changed since 2016?

**Answer:** wind generation grew from 30.7 TWh in 2016 to 115.4 TWh in 2025. Hydro is still the largest source, with 57.7% of generation in 2025.

**Worth a look:** the solar series jumps in May 2023, so the dashboard refuses to compare years across that break.

`Python` `Plotly Dash` `SQL` `pytest` · built on the ONS Energy Pipeline above

## Tools

- **Modeling and SQL:** dbt, BigQuery, DuckDB
- **Python:** pandas, Plotly Dash, Streamlit
- **BI:** Power BI (DAX, star schema)
- **Automation:** GitHub Actions
