# Paisabazaar Credit Score Dashboard (Tableau Public)

An interactive 4-page Tableau dashboard that explains what separates **Poor**, **Standard** and **Good** credit scores, built on the dataset from my earlier Python EDA project.

## Links
- **Tableau Public dashboard:** https://public.tableau.com/app/profile/anasuya.shivamath/viz/PaisabazaarCreditScoreAnalysisDashboard/Overview
- **Presentation video:** <PASTE YOUTUBE / DRIVE LINK HERE>

## Objective
How can Tableau be used to identify which customer behaviours and financial characteristics drive Poor, Standard and Good credit scores, so risk monitoring and product targeting can be prioritised?

## Dataset
- **Source:** Paisabazaar Credit Score Classification dataset (100,000 rows = 12,500 customers x 8 months).
- **Target:** `Credit_Score` (Standard 53%, Poor 29%, Good 18%).
- **Files in `data/`:**
  - `Paisabazaar_Dashboard_Ready.zip` - full dashboard-ready dataset (unzip to get the CSV).
  - `Paisabazaar_Dashboard_Ready_sample_1000_rows.csv` - first 1,000 rows for quick preview.
- **Privacy:** `Name`, `SSN` and `ID` were removed from the shared dataset. In the Tableau workbook, `Name` and `SSN` are hidden and workbook download is turned off.
- **Added fields:** `Age_Band`, `Income_Band`, `Delay_Band`, `Loan_Band`, `Debt_to_Income_Pct`, `Credit_History_Years`, `Is_Poor`, `Is_Good`, `Possible_Underage_Flag`. Tableau calculated fields (Age Band, Income Band, Delay Band, Card Band, Pct of Cards, label fields) are built inside the workbook.
- **Data notes:** 5,868 rows have `Age` under 18 (flagged, not removed). A customer's age changes between months, so one customer can appear in more than one age band. Charts count customer-months unless a KPI says "unique customers".

## Dashboard pages
| Page | Story | Key finding |
|---|---|---|
| 1. Overview | How risky is the portfolio? | 29% of records are Poor; Poor customers pay about 20% interest vs 7.7% for Good; the Good share rises from about 16% to about 19% after month 3 |
| 2. Financial Profile | Is it who customers are? | Income helps (Poor share 41% under 20K, 13% at 100K+) but not steadily and ranges overlap; occupation barely changes the score mix |
| 3. Repayment Behaviour | What do customers do? | Poor share rises from about 10% (0-5 days late) to 61% (30+ days late); customers who pay only the minimum are 40% Poor vs 13% for those who do not |
| 4. Credit Utilization | How is credit structured? | Utilization is about 32% for every score; 0-2 cards is 77% Good, 8+ cards is 63% Poor; Bad credit mix carries about 4-5x the debt of Good mix |

**Interactivity:** navigation buttons on every page, Age Band filter (Pages 1 and 3), Occupation filter (Pages 2 and 4), Credit Score filter (Page 4).

## Screenshots
![Overview](screenshots/1_overview.png)
![Financial Profile](screenshots/2_financial_profile.png)
![Repayment Behaviour](screenshots/3_repayment_behaviour.png)
![Credit Utilization](screenshots/4_credit_utilization.png)

## Business recommendations
1. **Monitor early:** flag customers 15+ days late.
2. **Screen on structure:** review applications with 8 or more cards or a Bad credit mix, not utilization alone.
3. **Support the Poor segment:** credit-builder products and repayment reminders.
4. **Target the Good segment:** premium products for customers with fewer cards and a Good mix.

## Repository structure
```
README.md
data/          dashboard-ready dataset (zipped) + 1,000-row sample (no names or SSNs)
notebook/      Python EDA notebook
screenshots/   dashboard pages
```

## Tools
Tableau Public, Python (pandas) for EDA.
