# Bank-Credit-vs-Economic-Growth-Across-Indian-States-2015-2026---pandas

Do Indian states get bank credit in line with the size of their economy? And does more credit lead to growth, or does growth pull in more credit?

This project answers both using public RBI data and pandas. It started as practice for data manipulation and joining in pandas, applied to a real question.

## Questions

1. **Who lends more than it collects?** Which states have a credit-deposit (CD) ratio above or below 100, and how much does it matter whether credit is counted where it is approved or where it is used?
2. **Is credit in line with the economy?** Does a state's share of India's credit match its share of India's GSDP?
3. **Which comes first?** Does a rise in credit lead to a rise in output the next year, or the other way round?

## Key terms (plain language)

| Term | Meaning |
|---|---|
| **Credit** | Money banks have lent in a state |
| **Deposits** | Money people and businesses in the state keep in banks |
| **CD ratio** | Credit ÷ deposits × 100. Above 100 means the state's banks lend more than they collect there; below 100 means they lend less |
| **Sanction basis** | A loan is counted in the state where the bank office approved it |
| **Utilisation basis** | A loan is counted in the state where the money is actually used |
| **GSDP** | Gross State Domestic Product: the value of what a state produces in a year |
| **Current prices** | Values in that year's rupees |
| **Constant prices** | Values with price rises removed, in one base year's rupees |

Sanction and utilisation differ because loans are often approved at a head office in one state and spent in another. Nationally the two always match, because every loan is approved somewhere in India and used somewhere in India.

## Data

All data is from the Reserve Bank of India, *Handbook of Statistics on Indian States*. See [`docs/data_sources.md`](docs/data_sources.md) for the exact tables.

| File in `Data/` | Contents |
|---|---|
| `cd_ratio_sanction_2015.csv` | State-wise CD ratio, place of sanction |
| `cd_ratio_utilization_2015.csv` | State-wise CD ratio, place of utilisation |
| `state-credit.csv` | State-wise credit of scheduled commercial banks (₹ crore) |
| `gsdp - current price.csv` | GSDP at current prices (₹ crore) |
| `gsdp - constant price.csv` | GSDP at constant prices (₹ crore) |

## Method (short)

Full detail in [`docs/methodology.md`](docs/methodology.md).

1. **High and low lending states.** A state is "high" if its CD ratio is above 100 in every year 2015–2026, and "low" if below 100 in every year. Run on both the sanction and utilisation tables. The two low groups are merged, and the sanction minus utilisation gap is calculated for each year. An anti-join (merge with indicator) finds states present in one low group but not the other.
2. **Credit vs economy size.** Each state's credit and GSDP (current prices, same year) are divided by the all-state totals to get shares. The ratio of credit share to GSDP share is 1 when a state gets exactly its economic weight in credit. The credit table was checked against the CD ratio tables and counts credit by place of utilisation.
3. **Lead-lag.** Credit is only published in current rupees, so it is converted to constant prices using a state price index (current GSDP ÷ constant GSDP). Year-on-year growth is then calculated for credit and GSDP, and each year's growth in one is plotted against the next year's growth in the other, in both directions.

## Findings

- **Most states lend less than they collect.** 30 states and UTs have a utilisation CD ratio below 100 in every year. Only **Andhra Pradesh and Tamil Nadu** are above 100 in every year on both bases.
- **Maharashtra is the one state that is low by utilisation but not by sanction.** Its utilisation ratio stays between about 78 and 94, while its sanction ratio goes above 100 in at least one year. Loans approved in Maharashtra are used elsewhere.
- **In low-credit states, more credit is used than approved.** 27 of 29 states have utilisation above sanction in every year. The biggest gaps are Dadra & Nagar Haveli (about 10 points), Gujarat (about 8), Haryana (about 8), Karnataka and Rajasthan (about 4.5 each).
- **Credit is concentrated but spreading out.** Maharashtra, Delhi and Tamil Nadu together held about 51% of India's credit in 2015 and about 43% in 2026. Maharashtra fell from 28.7% to 24.1% and Delhi from 13.2% to 9.3%, while Uttar Pradesh, Gujarat, Karnataka and Telangana gained share.
- **Some places get far more credit than their economy.** In 2025, credit share ÷ GSDP share was about 2.7 for Delhi, 2.5 for Chandigarh and 1.8 for Maharashtra. Because credit here is by utilisation, this is credit used in those places, not credit approved there.
- **Many low-ratio states moved up.** Bihar went from 0.38 to 0.56, Jharkhand from 0.34 to 0.53, Manipur from 0.19 to 0.48 and Andhra Pradesh from 0.68 to 0.95. Sikkim stayed lowest, at about 0.24 in 2025.
- **No clear lead-lag pattern.** Pairing about 300 state-year observations, neither "credit growth first, GSDP growth next year" nor the reverse shows a clear slope. At the yearly level, this data does not show that credit leads growth, or that growth leads credit.

<img width="1193" height="945" alt="Screenshot 2026-12-14 023217" src="https://github.com/user-attachments/assets/43b95819-ec6f-47f1-83e4-fd63f8812bd8" />
<img width="1104" height="828" alt="Screenshot 2026-12-14 023053" src="https://github.com/user-attachments/assets/e2c0e8df-23ca-4cec-a245-142cd1be07e1" />
<img width="1094" height="831" alt="Screenshot 2026-12-14 023007" src="https://github.com/user-attachments/assets/0e39a6e0-b94e-4b26-aaaf-5ed2bf65af43" />
<img width="1193" height="840" alt="Screenshot 2026-12-14 022753" src="https://github.com/user-attachments/assets/714d756c-5202-4e29-a817-b56dc1eed22b" />



## Limitations

- Yearly data cannot order events inside one year. A scatter plot shows no clear link, but no statistical test was run, so the lead-lag result is only visual.
- The price index comes from each state's GSDP and measures prices of what the state produces, not loan prices. It is an approximation.
- Credit is an amount outstanding at end-March, while GSDP is the output of a financial year, so each credit year is matched with the GSDP year that ends in the same March.
- 2026 GSDP is incomplete: several states have no value yet, so shares for 2026 are not reliable. The credit-to-GSDP ratio stops at 2025.
- Ladakh and Daman & Diu have gaps because of the state and UT changes in 2019–2020. Dadra & Nagar Haveli includes Daman & Diu from 2020.
- The "all years" rule for high and low groups is strict. A state that crosses 100 in even one year belongs to neither group.
- 2021 (COVID) is not treated separately.
- Region and All-India rows from the RBI tables appear in some intermediate tables and should be removed before counting states.

  
## Repository structure

```
.
├── README.md
├── requirements.txt
├── credit_growth_analysis.ipynb
├── Data/
│   ├── cd_ratio_sanction_2015.csv
│   ├── cd_ratio_utilization_2015.csv
│   ├── state-credit.csv
│   ├── gsdp - current price.csv
│   └── gsdp - constant price.csv
└── docs/
    ├── data_sources.md
    └── methodology.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook credit_growth_analysis.ipynb
```

Run from the repository root so the `Data/` paths resolve. Then use Kernel → Restart & Run All.

## Skills practised

Cleaning messy PDF-derived tables, merging and joining on state names, anti-joins using `indicator=True`, building columns in loops, reshaping year columns, growth rates with `pct_change`, and heatmaps and scatter plots with seaborn and matplotlib.

## Data credit

Data: Reserve Bank of India, *Handbook of Statistics on Indian States*. This project is for learning and is not affiliated with the RBI.
