# FitnessHub Subscription Analytics

An interactive Tableau report analyzing customer subscription behavior at FitnessHub. It is built from [`Fitness_Subscriptions_Dataset.xlsx`](data/Fitness_Subscriptions_Dataset.xlsx) (customers and transactions, about 65K transactions joined on `Customer_ID`).

**Workbook:** [`Subscription Analytics.twbx`](Subscription%20Analytics.twbx)

## Report Pages

| Page | Question answered |
|---|---|
| Customer Cohort | When do customers cancel? |
| Revenue Forecast | What revenue should we expect over the next 12 months? |
| CAC vs. LTV | How long until each cohort pays back its acquisition cost? |
| Executive Summary | What are the key findings and recommendations? |

---

## 1. Customer Cohort Analysis: when do customers cancel?

![Customer cohort retention matrix](screenshots/cohort_analysis.png)

Customers typically cancel at month 3. The pattern is nearly identical across every monthly cohort from January 2024 to December 2025.

| Months since signup | Share of cohort still active |
|---|---|
| Month 1 | ~85% |
| Month 2 | ~78% |
| Month 3 | ~50% |
| Month 12 | ~36% |
| Month 24 | ~29% |

- The cliff happens between months 2 and 3, where roughly 1 in 3 remaining customers leave at once. This is consistent with a three-month introductory commitment or promotion ending.
- After month 3, churn flattens to a slow, steady decline of 1 to 3 customers per month per cohort.
- Newer cohorts are much larger (about 156 customers in Jan 2024 vs. 769 in Dec 2025), but retention rates have not improved. Growth is coming from acquisition volume, not better retention.

**Recommendation:** Focus retention efforts on the first 90 days (onboarding, coaching touchpoints, a month 2 check-in offer), since that is where half the customer base is lost.

---

## 2. Revenue Forecast: next 12 months

![12-month revenue forecast](screenshots/revenue_forecast.png)

### Forecast settings

| Setting | Value |
|---|---|
| Tool | Tableau built-in forecast |
| Forecast length | 12 months (Feb 2026 to Jan 2027) |
| Seasonality | **Automatic** (`auto-season`: Tableau selects the seasonal pattern from the data) |
| Prediction interval | 95% confidence |
| Ignore last periods | 0 (Jan 2026 is included in the model) |
| Time axis | `Start Of Month` calculated field |

### Forecast values

Forecast values are the point labels shown on the Tableau chart. Lower and Upper are the bounds of the 95% prediction interval, read from the forecast band and rounded to the nearest $1K.

| Month | Forecast | Lower | Upper |
|---|---|---|---|
| Feb 2026 | $235,088 | ~$195K | ~$276K |
| Mar 2026 | $242,863 | ~$198K | ~$289K |
| Apr 2026 | $250,639 | ~$201K | ~$301K |
| May 2026 | $258,414 | ~$205K | ~$313K |
| Jun 2026 | $266,189 | ~$209K | ~$324K |
| Jul 2026 | $273,964 | ~$214K | ~$335K |
| Aug 2026 | $281,740 | ~$218K | ~$346K |
| Sep 2026 | $289,515 | ~$223K | ~$357K |
| Oct 2026 | $297,290 | ~$227K | ~$368K |
| Nov 2026 | $305,065 | ~$232K | ~$379K |
| Dec 2026 | $312,841 | ~$237K | ~$389K |
| Jan 2027 | $320,616 | ~$243K | ~$399K |
| **12-month total** | **$3,334,224** | **~$2.60M** | **~$4.08M** |

The total's Lower and Upper are the sums of the monthly bounds, so they give a wide, conservative range for the year.

### Takeaways

- Expected revenue is about **$3.33M** over the next 12 months. Monthly revenue is projected to rise steadily from $235,088 (Feb 2026) to $320,616 (Jan 2027).
- The 95% confidence band widens over time, so later months carry much more uncertainty.
- **Seasonality:** There is limited evidence of seasonality. The forecast is a smooth upward trend with no repeating pattern. The history does show revenue peaking in December and dipping in January in both years (Dec 2024 $93K to Jan 2025 $81K; Dec 2025 $276K to Jan 2026 $194K), which could point to a holiday/New Year effect. Two cycles on a fast-growing base is not enough to confirm it.
- **Data caveat:** The most recent month (Jan 2026, $194K) may be a partial month, which would pull the trend line down. Confirm the data's end date.

---

## 3. CAC vs. LTV: break-even

The dashboard compares the running sum of revenue (cumulative LTV) against Total CAC (the gray line). Use the `YEAR(Cohort Month)` filter to switch between all cohorts, 2024 and 2025.

### All cohorts

![Cumulative LTV vs. Total CAC, all cohorts](screenshots/cac_vs_ltv.png)

### 2024 cohort

![Cumulative LTV vs. Total CAC, 2024 cohort](screenshots/2024_cac_vs_ltv.png)

### 2025 cohort

![Cumulative LTV vs. Total CAC, 2025 cohort](screenshots/2025_cac_vs_ltv.png)

### Break-even summary

| Cohort | Total CAC (approx.) | Month cumulative revenue first exceeds CAC | Cumulative revenue that month |
|---|---|---|---|
| 2024 | ~$501K | June (month 6) | $512,911 |
| 2025 | ~$1.16M | November (month 11) | $1,162,506 |
| All cohorts | ~$1.66M | October (month 10) | $1,897,355 |

Total CAC is read from the position of the gray line on each chart, so it is approximate. The cumulative revenue figures are the point labels on the charts.

## Tools & Method

- **Tableau**, with a relationship between customers and transactions on `Customer_ID`
- **Forecast:** `Start Of Month` calculated field used as the time axis
- **Cohort matrix:** customers grouped by signup month, with active customers counted by months since first subscription and a diverging color scale
- **CAC vs. LTV:** running sum of revenue vs. Total CAC, filterable by cohort year

### Data model

![Data model: customers and transactions relationship](screenshots/data_model.png)

## Repository Structure

```text
fitness-subscription-analytics/
│
├── README.md
├── Subscription Analytics.twbx
│
├── data/
│   └── Fitness_Subscriptions_Dataset.xlsx
│
└── screenshots/
    ├── cohort_analysis.png
    ├── revenue_forecast.png
    ├── cac_vs_ltv.png
    ├── 2024_cac_vs_ltv.png
    ├── 2025_cac_vs_ltv.png
    └── data_model.png
```
