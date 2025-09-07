# COVID-19 Data Analysis Project

This project analyzes the global COVID-19 pandemic data and correlates it with the World Happiness Report dataset.  
It includes data cleaning, aggregation, exploratory data analysis, visualizations, and correlation analysis.

## 📂 Files Used
- **covid19_Confirmed_dataset.csv** → Daily cumulative confirmed COVID-19 cases (country-wise, time-series)
- **covid19_deaths_dataset.csv** → Daily cumulative COVID-19 deaths (country-wise, time-series)
- **worldwide_happiness_report.csv** → Global happiness index dataset (country-level, includes happiness score and related factors)
- **COVID-19 DATA ANALYSIS PROJECT.pdf** → Project description/report
- **covid19_analysis_notebook.ipynb** → Jupyter Notebook with the complete analysis pipeline
- **covid19_analysis_output/** → Output folder containing cleaned CSVs and a one-page HTML summary

## 🚀 How to Run

1. Clone or download this project folder.
2. Ensure you have Python 3.8+ installed.
3. Install required libraries (preferably inside a virtual environment):

```bash
pip install pandas numpy matplotlib seaborn plotly geopandas folium countryconverter openpyxl nbformat
```

4. Open the notebook:

```bash
jupyter notebook covid19_analysis_notebook.ipynb
```

5. Run cells sequentially to:
   - Load & clean COVID-19 datasets
   - Aggregate data to country-level
   - Generate visualizations (bar plots, time-series, interactive charts)
   - Merge with Happiness dataset
   - Perform correlation analysis

6. Outputs (CSV + HTML summary) will be saved inside `covid19_analysis_output/`.

## 📊 Analysis Performed

- **COVID Data Cleaning**: Converted wide time-series format into long format, aggregated at country level.
- **Daily & Cumulative Trends**: Calculated new cases, deaths, cumulative totals.
- **Top Countries Analysis**: Identified countries with highest confirmed cases & deaths.
- **Visualization**: Bar plots, line charts, interactive time-series plots (Plotly).
- **Happiness Report Integration**: Merged happiness index with COVID outcomes.
- **Correlation Study**: Checked relationships between Happiness Score and COVID metrics (cases, deaths, CFR, peaks).

## 🗂️ Output Files
- `confirmed_country_daily.csv` → Cleaned confirmed cases (country-level)
- `deaths_country_daily.csv` → Cleaned deaths (country-level)
- `covid_country_daily_combined.csv` → Combined confirmed & deaths (with daily new cases)
- `covid_happiness_merged.csv` → Merged COVID & Happiness dataset
- `summary.html` → One-page summary report

## ⚠️ Notes
- Country names may differ between datasets. A mapping dictionary is included in the notebook to fix mismatches (e.g., "US" → "United States").
- Depending on your version of the Happiness dataset, the happiness score column may be named differently (e.g., *Happiness Score*, *Ladder score*, *Life Ladder*). Update the column renaming in the notebook if needed.

## ✨ Author
Project prepared for COVID-19 data analysis with integration of Happiness Report data.

