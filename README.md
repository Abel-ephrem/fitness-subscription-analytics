# fitness-subscription-analytics
FitnessHub Subscription Analytics

An interactive Tableau report analyzing customer subscription behavior at FitnessHub, built from Fitness_Subscriptions_Dataset.xlsx (customers and transactions, ~65K transactions joined on Customer_ID).

Workbook: Subscription_Analytics_.twbx

Report Pages
Page	Question answered
Customer Cohort	When do customers cancel?
Revenue Forecast	What revenue should we expect over the next 12 months?
CAC vs. LTV	How long until each cohort pays back its acquisition cost?
Executive Summary
1. Customer Cohort Analysis: when do customers cancel?

Customers typically cancel at month 3. The pattern is nearly identical across every monthly cohort from January 2024 to December 2025:

Months since signup	Share of cohort still active
Month 1	~85%
Month 2	~78%
Month 3	~50%
Month 12	~36%
Month 24	~29%
The cliff happens between months 2 and 3, where roughly 1 in 3 remaining customers leave at once. This is consistent with a three-month introductory commitment or promotion ending.
After month 3, churn flattens to a slow, steady decline of 1–3 customers per month per cohort.
Newer cohorts are much larger (about 156 customers in Jan 2024 vs. 769 in Dec 2025), but retention rates have not improved, so growth is coming from acquisition volume, not better retention.

Recommendation: Focus retention efforts on the first 90 days (onboarding, coaching touchpoints, a month 2 check-in offer) since that is where half the customer base is lost.

2. Revenue Forecast: next 12 months

Using Tableau's built-in forecast (12 months, seasonality 12, 95% confidence interval):

Expected revenue: about $3.33M over the next 12 months (Feb 2026 – Jan 2027).
Monthly revenue is projected to rise steadily from about $235K (Feb 2026) to about $321K (Jan 2027).
The 95% confidence band widens over time, from roughly $195K–$276K in the first forecast month to $243K–$399K by the last, so later months carry much more uncertainty.

Seasonality: There is limited evidence of seasonality. The forecast is a smooth upward trend with no repeating pattern. The history does show revenue peaking in December and dipping in January in both years (Dec 2024 $93K → Jan 2025 $81K; Dec 2025 $276K → Jan 2026 $194K), which could point to a holiday/New Year effect, but two cycles on a fast-growing base is not enough to confirm it.

Note: The most recent month (Jan 2026, $194K) may be a partial month, which would pull the trend line down. Worth confirming the data's end date.

3. CAC vs. LTV: break-even

Cumulative LTV is compared against Total CAC for the 2024 and 2025 cohorts.

2024 cohort: breaks even after 7 months
2025 cohort: breaks even after 7 months


Tools & Method
Tableau; relationship between customers and transactions on Customer_ID
Start Of Month calculated field used as the time axis for the forecast
Cohort matrix: customers grouped by signup month, active customers counted by months since first subscription, with a diverging color scale
CAC vs. LTV: running sum of revenue vs. Total CAC, filterable by cohort year
