# FitnessHub Subscription Analytics

An interactive Tableau report analyzing customer subscription behavior at FitnessHub. It is built from Fitness_Subscriptions_Dataset.xlsx (customers and transactions, about 65K transactions joined on Customer_ID).

Workbook: Subscription Analytics.twbx

# Report Pages
Page	Question answered
Customer Cohort	When do customers cancel?
Revenue Forecast	What revenue should we expect over the next 12 months?
CAC vs. LTV	How long until each cohort pays back its acquisition cost?
Executive Summary	What are the key findings and recommendations?
1. Customer Cohort Analysis: when do customers cancel?

# Customer cohort retention matrix

Customers typically cancel at month 3. The pattern is nearly identical across every monthly cohort from January 2024 to December 2025.

Months since signup	Share of cohort still active
Month 1	~85%
Month 2	~78%
Month 3	~50%
Month 12	~36%
Month 24	~29%
The cliff happens between months 2 and 3, where roughly 1 in 3 remaining customers leave at once. This is consistent with a three-month introductory commitment or promotion ending.
After month 3, churn flattens to a slow, steady decline of 1 to 3 customers per month per cohort.
Newer cohorts are much larger (about 156 customers in Jan 2024 vs. 769 in Dec 2025), but retention rates have not improved. Growth is coming from acquisition volume, not better retention.

Recommendation: Focus retention efforts on the first 90 days (onboarding, coaching touchpoints, a month 2 check-in offer), since that is where half the customer base is lost.

# 2. Revenue Forecast: next 12 months

12-month revenue forecast

Forecast settings
Setting	Value
Tool	Tableau built-in forecast
Forecast length	12 months (Feb 2026 to Jan 2027)
Seasonality	Automatic (Tableau selects the seasonal pattern from the data)
Prediction interval	95% confidence
Time axis	Start Of Month calculated field
Forecast values

Values are taken from the Tableau tooltips. Lower and Upper are the bounds of the 95% prediction interval.

Month	Forecast	Lower	Upper
Feb 2026	~$235K	~$195K	~$276K
Mar 2026	TODO	TODO	TODO
Apr 2026	TODO	TODO	TODO
May 2026	TODO	TODO	TODO
Jun 2026	TODO	TODO	TODO
Jul 2026	TODO	TODO	TODO
Aug 2026	TODO	TODO	TODO
Sep 2026	TODO	TODO	TODO
Oct 2026	TODO	TODO	TODO
Nov 2026	TODO	TODO	TODO
Dec 2026	TODO	TODO	TODO
Jan 2027	~$321K	~$243K	~$399K
12-month total	~$3.33M	TODO	TODO

## Takeaways

Expected revenue is about $3.33M over the next 12 months. Monthly revenue is projected to rise steadily from about $235K (Feb 2026) to about $321K (Jan 2027).
The 95% confidence band widens over time, so later months carry much more uncertainty.
Seasonality: There is limited evidence of seasonality. The forecast is a smooth upward trend with no repeating pattern. The history does show revenue peaking in December and dipping in January in both years (Dec 2024 $93K to Jan 2025 $81K; Dec 2025 $276K to Jan 2026 $194K), which could point to a holiday/New Year effect. Two cycles on a fast-growing base is not enough to confirm it.
Data caveat: The most recent month (Jan 2026, $194K) may be a partial month, which would pull the trend line down. Confirm the data's end date.

# 3. CAC vs. LTV: break-even

Cumulative LTV vs. total CAC by cohort

Cumulative LTV is compared against Total CAC for the 2024 and 2025 cohorts.

Cohort	Break-even
2024	After 3 months
2025	After 6 months

# Tools & Method
Tableau, with a relationship between customers and transactions on Customer_ID
Forecast: Start Of Month calculated field used as the time axis
Cohort matrix: customers grouped by signup month, with active customers counted by months since first subscription and a diverging color scale
CAC vs. LTV: running sum of revenue vs. Total CAC, filterable by cohort year
Data model

Data model: customers and transactions relationship

Repository Structure
text
.
├── README.md
├── Subscription Analytics.twbx
└── data/
    ├── Fitness_Subscriptions_Dataset.xlsx
    └── Screenshots/
        ├── cac-vs-ltv.png
        ├── cohort-analysis.png
        ├── data_model.png
        └── revenue-forecast.png
