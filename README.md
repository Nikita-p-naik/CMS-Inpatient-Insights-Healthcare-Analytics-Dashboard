# Healthcare Provider & Medicare Performance Analytics

A four-page **Power BI** dashboard analysing US Medicare inpatient hospital data from CMS: 2,906 hospitals, 540 DRG (Diagnosis Related Group) services and 4.95M discharges. It uses a star-schema data model and DAX measures that weight averages by discharge volume.

<img width="1000" height="562" alt="proj_6" src="https://github.com/user-attachments/assets/f9da98b8-a410-44bb-81e0-770c9e6f0775" />
<img width="1131" height="792" alt="Screenshot 2026-12-04 143859" src="https://github.com/user-attachments/assets/3bcf3cd4-48b3-47d4-b4c6-ac5d6c4f9f99" />
<img width="1133" height="786" alt="Screenshot 2026-12-04 143920" src="https://github.com/user-attachments/assets/53beb18a-e7d8-49bb-b432-afca443b3569" />
<img width="1147" height="784" alt="Screenshot 2026-12-04 143933" src="https://github.com/user-attachments/assets/6d10f0e9-a944-46fc-968a-59fc1e611a1d" />

## Business questions

1. How much do hospitals charge compared with what Medicare actually pays?
2. Which hospitals, services (DRGs) and states carry the most discharges and Medicare spend?
3. Which services are the most expensive per discharge?
4. How does activity differ across states and urban/rural areas?

## Key findings

- **Medicare pays about 16% of billed charges:** hospitals submitted $457.6B in charges across 4.95M discharges, and Medicare paid an estimated $75.1B (16.4%).
- **Sepsis is the biggest service:** "Septicaemia or severe sepsis without MV >96 hours with MCC" has 577K discharges (11.7% of the total) and $8.96B in Medicare payments, the highest of any DRG.
- **Cost per discharge is very different from volume:** CAR T-cell therapy has the highest Medicare payment per discharge (about $435K), but a small number of cases.
- **Spend is concentrated geographically:** California, New York and Florida together account for 28.9% of estimated Medicare payments.
- **Urban hospitals dominate:** 88.9% of discharges are in metropolitan core areas; rural areas account for 0.3%.
- **Cardiovascular is the largest named category** at 17.1% of discharges; 47.3% of discharges fall in "Other" (see data notes).

## Dashboard pages

| Page | What it shows |
|---|---|
| Executive Overview | Total discharges, providers, DRGs and average Medicare payment; top 10 hospitals; discharges and hospitals by DRG category |
| Hospital Performance | Average discharges per provider, highest-volume hospital, top 10 hospitals by Medicare payment, discharges vs payment, hospitals per state |
| DRG & Medical Service Analysis | Highest-volume and highest-payment DRG, top 10 DRGs by Medicare payment, charge vs payment by DRG category |
| Medicare Payment & Geographic Analysis | Estimated charges, charge gap, payment-to-charge ratio, payment per discharge, state-wise payments and ratios, RUCA (urban/rural) breakdown |

Slicers: state, DRG category, hospital name.

## Data model

Star schema built in Power Query:

| Table | Role |
|---|---|
| `Fact_Hospital_DRG` | One row per hospital and DRG: discharges, average submitted charge, average total payment, average Medicare payment, payment gap, discharge band |
| `Dim_Provider` | Hospital name, address, state, ZIP, RUCA code and description |
| `Dim_DRG` | DRG code, description, category |
| `DRG_Category_map` | Maps DRG descriptions to categories; also holds the DAX measures |

Relationships: `Fact` to `Dim_Provider` on provider CCN, `Fact` to `Dim_DRG` on DRG code, `Dim_DRG` to `DRG_Category_map` on DRG description.

## Key DAX measures

- **Estimated Medicare Payment** = sum of (average Medicare payment × discharges)
- **Estimated Submitted Charges** = sum of (average submitted charge × discharges)
- **Medicare Payment-to-Charge Ratio** = Estimated Medicare Payment / Estimated Submitted Charges
- **Medicare Payment per Discharge** and weighted **Avg Medicare Payment / Avg Total Payment / Avg Submitted Charge**
- **Highest-Volume Provider**, **Highest Discharge DRG**, **Highest Payment DRG** (TOPN)

## Tools and techniques

| Stage | Tool | What was done |
|---|---|---|
| Clean and shape | Power Query | Renamed fields, split one CSV into fact and dimension tables, removed duplicates, added payment gap and discharge-band columns |
| Categorise | Power Query | Joined a DRG-to-category mapping table |
| Model | Power BI | Star schema with one-to-many relationships |
| Measure | DAX | Weighted averages, estimated totals, ratio and TOPN measures |

## Dataset

- **Medicare Inpatient Hospitals by Provider and Service**, CMS (data.cms.gov): https://data.cms.gov/provider-summary-by-type-of-service/medicare-inpatient-hospitals/medicare-inpatient-hospitals-by-provider-and-service
- Data year: 2024 (file `MUP_INP_RY26_P03_V10_DY24_PrvSvc`, CMS release year 2026)
- 145,879 hospital-DRG records, 2,906 hospitals, 540 DRGs, 51 states and districts. All amounts are in US dollars.

**Data notes**

- This is **US** Medicare data (not NHS data).
- Charges and payments are averages per hospital and DRG, so totals are *estimated* as average × discharges, and averages are weighted by discharges.
- The smallest record has 11 discharges, so smaller records appear to be suppressed in the source and coverage is not complete.
- DRG categories come from a custom mapping; 372 of 540 DRG codes (47% of discharges) fall in "Other", which is excluded from the category charts.
- Average total payment includes payments from Medicare and other payers, so it is higher than the average Medicare payment.
- 61 hospital names appear more than once for different hospitals (for example "Community Hospital").

## Repository contents

| File | Description |
|---|---|
| `healthcare_medicare_dashboard.pbix` | Power BI dashboard file |
| `dashboard_screenshot.png` | Dashboard preview |
| `README.md` | Project overview |

## How to open

1. Download the CMS dataset (CSV) and the DRG category mapping CSV.
2. Open the `.pbix` in Power BI Desktop and, in Power Query, point each source to your CSV path.
3. Refresh the data.

## Author

**Nikita Naik** · [LinkedIn](https://www.linkedin.com/in/nikita-naik-bab62a1b9/) · [GitHub](https://github.com/Nikita-p-naik)
