# Credit Card Fraud Analytics Dashboard

An interactive fraud analysis of **555,719 card transactions**, built in **Power BI** (3-page report with DAX measures) and as a standalone **HTML dashboard** (Chart.js).

**Live dashboard:** open `index.html`, or visit the GitHub Pages link for this repo (see *Run it* below).

![Demo](assets/demo.gif)

![Dashboard overview](assets/dashboard-overview.png)

## Key findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | **Fraud is rare but concentrated.** | 2,145 fraud cases out of 555,719 transactions (0.39%), worth about **$1.13M**. Average fraud transaction: **$528** vs **$67.61** for legitimate ones (7.8x higher). |
| 2 | **Night-time is the risk window.** | **84%** of fraud (1,807 cases) happens between 22:00 and 03:59, a window with only 23% of all transactions. Fraud rate there is **1.39%** vs **0.08%** for the rest of the day (about 17x). |
| 3 | **22:00-23:59 is the sharpest spike.** | 1,088 cases (51% of all fraud) in just two hours, against 10-36 cases per hour from 04:00 to 21:59. |
| 4 | **Amount is the strongest single predictor.** | Transactions of $500+ have a fraud rate of about **17%**. Under $200 it is 0.03-0.16%. By volume, 62% of fraud cases sit in the $200-$1,000 band (1,335 cases). |
| 5 | **Online and card-not-present categories lead.** | `shopping_net` (506), `grocery_pos` (485) and `misc_net` (267) are the top three categories by fraud count. `shopping_net` has the highest rate (1.21%). |
| 6 | **Geography and timing.** | New York (175), Pennsylvania (114) and Texas (113) lead by state. Sunday is the peak day (374 cases). Fraud is slightly higher for female cardholders (1,164 vs 981 cases). |
| 7 | **Monthly trend.** | Fraud rate peaks in October 2020 (0.55%) and falls to 0.18% in December. |

**Practical takeaway:** a rule-based monitoring strategy that weights *transaction time* and *amount band* heavily isolates most of the risk, for example step-up verification for card-not-present transactions of $500+ made late at night.

All figures were checked against the raw CSV with pandas.

## What's in the repo

```
index.html                   Standalone interactive HTML dashboard (Chart.js)
dax/measures.dax             All DAX calculated columns and measures used in Power BI
data/                        Full dataset (split gzip, see below) + a 5,000-row sample
assets/                      Screenshots and demo GIF
```

## Power BI report

A 3-page report built on the full dataset:

- **Overview:** KPI cards, fraud by category, amount bucket, state and hour, fraud rate trend, legitimate vs fraud split, and slicers (state, month, category, gender).
- **Deep-Dive Analysis:** fraud by state, merchant table and gender.
- **Time Trends:** day of week, monthly fraud rate and hour of day.
- Page navigator for tab-style navigation between pages.

### DAX highlights

```dax
Fraud Cases = CALCULATE ( COUNTROWS ( fraudTransactions ), fraudTransactions[is_fraud] = 1 )
Fraud Rate % = DIVIDE ( [Fraud Cases], [Total Transactions] ) * 100
Hour of Day = HOUR ( TIMEVALUE ( RIGHT ( fraudTransactions[trans_date_trans_time], 8 ) ) )
```

The full set (7 measures, 7 calculated columns) is in [`dax/measures.dax`](dax/measures.dax).

## Dataset

`fraudTest.csv`: 555,719 rows, 23 columns, 1 Jun 2020 to 31 Dec 2020. This is the public **simulated** credit card transaction dataset (generated with the Sparkov data generator, published on Kaggle as *Credit Card Transactions Fraud Detection Dataset*). It contains **no real customer data**: names, addresses and card numbers are synthetic.

The file is 150 MB, which exceeds GitHub's file limits, so it is stored as a gzip split into three parts under `data/`. To rebuild it:

```bash
cd data
cat fraudTest.csv.gz.part* | gunzip > fraudTest.csv
```

For a quick look, use `data/fraudTest_sample_5000_rows.csv` (the first 5,000 rows).

## Run it

- **Locally:** download the repo and open `index.html` in a browser (it loads Chart.js from a CDN, so you need an internet connection).
- **On GitHub Pages:** *Settings -> Pages -> Deploy from a branch -> main / (root)*.

## Tools

Power BI Service, DAX, Chart.js, HTML/CSS/JavaScript, Python (pandas) for verification.

## Notes and limitations

- The data is simulated, so findings illustrate analysis technique rather than real-world fraud rates.
- The `Under $10 / $10-$50 / ...` amount buckets in Power BI differ slightly from the five coarser ranges shown in the HTML dashboard.
- Planned next step: dynamic field parameters (Power BI Desktop) so a single chart can switch between dimensions.

---

Built by **Jeffery Overo**.
