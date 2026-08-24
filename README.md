# CMS Inpatient Insights — Healthcare Analytics Dashboard

A Power BI dashboard analyzing CMS inpatient hospital data — covering provider performance, Medicare payments, DRG categories, and geographic trends across U.S. hospitals.

## 📊 Overview

This project visualizes Medicare inpatient claims data to surface insights around hospital utilization, payment patterns, and drug-related discharge analysis. It's built entirely in **Microsoft Power BI** and organized into four interactive report pages.

## 🖥️ Dashboard Pages

1. **Executive Overview** — High-level KPIs including total providers, discharges, DRGs, and average Medicare payment, plus discharges by DRG category and top hospitals by discharge volume.
2. **Hospital Performance** — Average discharges per provider, top hospitals by estimated Medicare payment, Medicare payment ratio by provider, and hospital distribution by state.
3. **Drug Analysis** — Drug/DRG-related discharge and payment trends (see dashboard for details).
4. **Financial & Geographic Analysis** — State-wise Medicare payments, RUCA (Rural-Urban Commuting Area) category analysis, and submitted charge vs. Medicare payment comparisons by state and DRG category.

## 🔑 Key Metrics Tracked

- Total Providers, Total Discharges, Total DRGs
- Average Medicare Payment per Provider/Discharge
- Estimated Submitted Charge vs. Estimated Charge Gap
- Medicare Payment Ratio
- Top 10 Hospitals by Payment, Discharges, and State
- DRG Category Breakdown (Cardiovascular, Digestive, Musculoskeletal, Neurological, Oncology, Renal, Respiratory)

## 🗂️ Data Source

Data sourced from **[CMS (Centers for Medicare & Medicaid Services) — Data.CMS.gov](https://data.cms.gov/)**, specifically Medicare inpatient hospital provider and DRG-level payment datasets.

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, and dashboard design
- **Data.CMS.gov** — public CMS inpatient claims dataset

## 📁 Repository Contents

| File | Description |
|------|--------------|
| `*.pbix` | Power BI project file containing the full report |
| `README.md` | Project documentation (this file) |

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop** (free download from Microsoft).
3. Use the slicers (State, DRG Category, Provider Name) at the top of each page to filter the data interactively.
4. Navigate between report pages using the left-hand menu (Executive Overview, Hospital Performance, Drug Analysis, Financial & Geographic Analysis).

## 📌 Notes

- All figures are derived from publicly available CMS data and are intended for analytical/educational purposes.
- Screenshots of each dashboard page can be added to a `/screenshots` folder for quick preview on GitHub.

## 📄 License

This project is open for educational and portfolio use. Data belongs to CMS.gov and is publicly available under their data usage terms.
