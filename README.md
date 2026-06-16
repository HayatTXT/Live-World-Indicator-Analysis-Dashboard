<<<<<<< HEAD
# 🌍 World Indicator Analysis Dashboard

An interactive Power BI dashboard that fetches live data from the **World Bank API** to analyze global indicators across economics, health, environment, technology, trade, labour markets, and poverty — covering **2016 to present** across all countries.

---

## 📊 Dashboard Preview

### Main Dashboard
![Main Dashboard](screenshots/dashboard_main.png)

### Health Analysis
![Health Analysis](screenshots/dashboard_health.png)

---

## 📁 Project Structure

```
├── Data_Fetch_API_script.ipynb   # Jupyter notebook — data fetch & EDA
├── data_fetch_script.py          # Python script used inside Power BI
├── World_Indicator_Analysis.pbix # Power BI dashboard file
└── README.md
```

---

## 🔌 Data Source

All data fetched live from the **World Bank Open Data API**:
```
https://api.worldbank.org/v2/
```

No CSV files. No manual downloads. Data refreshes on demand via Power BI's Python script integration.

---

## 📦 Indicator Categories & World Bank Codes

| Category | Indicators |
|---|---|
| **Economic** | GDP growth (NY.GDP.MKTP.KD.ZG), GDP per capita (NY.GDP.PCAP.CD) |
| **Labour Market** | Unemployment total (SL.UEM.TOTL.ZS), Youth unemployment (SL.UEM.1524.ZS), Labour force total (SL.TLF.TOTL.IN) |
| **Trade & Globalization** | Exports (NE.EXP.GNFS.CD), Imports (NE.IMP.GNFS.CD) |
| **Poverty & Inequality** | Poverty headcount (SI.POV.NAHC), Gini index (SI.POV.GINI) |
| **Environmental** | Renewable energy % (EG.FEC.RNEW.ZS), Forest area % (AG.LND.FRST.ZS) |
| **Health** | Life expectancy, Infant mortality, Immunization rates, Health expenditure % GDP, Maternal mortality, Tuberculosis incidence, HIV incidence, and more (13 indicators) |
| **Technology** | Internet users % (IT.NET.USER.ZS), Mobile subscriptions (IT.CEL.SETS.P2) |

---

## 📊 Dashboard Pages & Visuals

### Page 1 — Overview
- KPI cards: Avg Health Expenditure, GDP per Capita, GDP Growth Rate, Trade Value, Forest Area %
- Scatter plot: Effect of Internet on Youth Unemployment
- Line chart: Various Indicators by Year (multi-indicator trends)
- Bar chart: Avg Health Spending by Region
- Scatter plot: Effect of Internet on Immunization by Year
- Tables: Top 10 & Bottom 10 Countries in Poverty Reduction

### Page 2 — Health Deep Dive
- Correlation heatmap: Relationship between various Health Indicators
- Scatter plot: Health Expenditure vs Life Expectancy (with trend line)

---

## 🗄️ Power BI Data Model

| Table | Type | Description |
|---|---|---|
| `economic` | Source | GDP indicators per country per year |
| `environmental` | Source | Renewable energy & forest data |
| `health` | Source | 13 health indicators |
| `labour_market` | Source | Employment & workforce data |
| `poverty_inequality` | Source | Poverty & Gini data |
| `technology` | Source | Internet & mobile usage |
| `trade_globalization` | Source | Exports & imports |
| `dim_table` | Dimension | Unique country_ids — connects all tables in star schema |
| `table_line_chart` | Computed | environmental + technology + labour_market + economic (appended) |
| `scatter_plot` | Computed | health + technology + economic + labour_market (appended) |

---

## ⚙️ Setup & Requirements

### Python Requirements
```
requests
pandas
numpy
```

Install:
```bash
pip install requests pandas numpy
```

### Power BI Requirements
- Power BI Desktop (latest)
- Python 3.8+ installed on machine
- Python path configured: **File → Options → Python scripting**

### Refresh Data
1. Open `.pbix` in Power BI Desktop
2. Click **Home → Refresh**
3. Power BI runs Python script → fetches fresh World Bank data → updates all visuals

> ⚠️ For scheduled refresh via Power BI Service, an on-premises gateway with Python installed is required.

---

## 🚀 How to Run

1. Clone the repo
```bash
git clone https://github.com/yourusername/world-indicator-analysis.git
cd world-indicator-analysis
```

2. Install dependencies
```bash
pip install requests pandas numpy
```

3. Open `World_Indicator_Analysis.pbix` in Power BI Desktop

4. Hit **Refresh** — live data loads from World Bank API

---

## 📝 Data Notes

- Data filtered for years **2016 onwards**
- Country metadata (region, income level, lending type) merged from World Bank countries endpoint
- Aggregated country groups (e.g. "World", "Sub-Saharan Africa") excluded from analysis
- `country_id` = ISO 2-letter country code used as key across all tables
=======
# Live-World-Indicator-Analysis-Dashboard
An interactive Power BI dashboard that fetches live data from the World Bank API to analyze global indicators across economics, health, environment, technology, trade, labour markets, and poverty — covering 2016 to present across all countries.
>>>>>>> 94dbdc3369356d950ba447474d196de9bbc4533b
