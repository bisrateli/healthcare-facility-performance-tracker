# healthcare-facility-performance-tracker
Section	Details
Project Title	Healthcare Facility Performance Tracker (WHO African Region, 2020–2023)
Objective	Track and benchmark primary-care service coverage, outpatient utilization, and health workforce capacity across African WHO member states to identify underperforming units and guide resource allocation.
Data Source	World Health Organization (WHO) Global Health Observatory (GHO) Open Data Portal (who.int/data/gho). Indicators used: UHC_INDEX_REPORTED (UHC Service Coverage Index, SDG 3.8.1), WHS4_100 (DTP3 Immunization Coverage %, used as outpatient primary-care utilization proxy), and HWF_0001 (Medical Doctors per 10,000 population).
Workbook Structure	"README: Documentation, methodology, known limitations, and reflections.

Raw_UHC: Untouched WHO UHC Service Coverage export.

Raw_DTP3: Untouched WHO DTP3 immunization export.

Raw_Workforce: Untouched WHO Medical Doctors density export.

Cleaning_Log: Full audit trail of filtering, proxy selection, and missing-value handling.

Master_Tracker: Cleaned 2020–2023 country-year dataset with normalized scores, composite index, YoY change, and status flags.

Dashboard: Executive KPI cards, trend/comparison charts, and summary findings."
Composite Index Formula	Performance_Index = (0.40 × UHC_Index) + (0.35 × Outpatient_DTP3) + (0.25 × Workforce_Score_100). When Workforce_Score_100 is missing for a given year, weights adjust proportionally to (0.533 × UHC_Index) + (0.467 × Outpatient_DTP3) so countries are not penalized for reporting lags.
Performance Tiers	High Performing: Score ≥ 70 | Moderate: Score 50–69.9 | Needs Intervention: Score < 50
	
	
	
	
Limitation Category	What It Means for This Tracker
Country-Level Data Instead of Clinics	The WHO data is reported by country rather than by individual hospitals or local clinics. I'm treating each country as a high-level reporting unit to practice building a tracker, which means differences between big cities and rural areas inside a country aren't shown here.
Using DTP3 as an Outpatient Proxy	When I looked for general outpatient visit numbers for 2020–2023 on WHO GHO, I couldn't find a general all-cause outpatient indicator after 2014. I used DTP3 immunization coverage (%) instead because babies need three separate clinic visits to finish it, making it a practical stand-in for routine primary-care visits.
Some Missing Doctor Numbers	Not every country has a doctor-per-10,000 number for every single year from 2020 to 2023. I left those cells blank rather than typing 0, because a blank just means unreported data—not zero doctors.
	
	
Reflection Question	My Answer
1. What was the biggest data quality issue you ran into, and how did you deal with it?	At first, I got stuck trying to pull data directly into Google Sheets with formulas that expanded across hundreds of columns or failed to parse, and the raw WHO files also had lots of extra columns and missing doctor numbers for certain years. Once I got the raw data into the sheet, I kept the raw tabs untouched, used QUERY and AVERAGEIFS to pull only 2020–2023 data for Africa, used DTP3 as my outpatient stand-in, and left missing doctor cells blank so they wouldn't drag scores down unfairly.
2. How did you build your Performance Index, and why did you pick those weights?	I put UHC coverage at 40% and the DTP3 outpatient proxy at 35% because together they show whether people are actually getting essential care, while medical doctors per 10,000 got 25% (after scaling it from 0 to 100) to reflect staffing capacity. It's a simple starting point for a junior project, and it makes it easy to see whether a low score comes from weak coverage, low outpatient visits, or low doctor density.
3. How did you try to make the sheet easy for a non-technical reader to follow?	I kept all the formula heavy lifting inside Master_Tracker and used the Dashboard for top-level cards, status labels (High Performing, Moderate, Needs Intervention), and charts. Someone looking at the dashboard shouldn't have to read formulas just to see which countries need attention or how things shifted after 2020.
4. If you had 3 sentences to share your findings with a health programme lead, what would you say?	(Fill in the bracketed names once you check your 2023 results): "Between 2020 and 2023 across the WHO African Region, average scores show gradual recovery alongside wide gaps between countries that are tracking well and those marked Needs Intervention. Looking at 2023, [Country 1], [Country 2], and [Country 3] sit near the bottom, pointing to gaps in either routine primary-care reach or reported physician availability. Focusing early support and closer follow-up on those lower-scoring units would be a practical place to start."
	
## Executive Dashboard
![Dashboard Overview](dashboard_overview.png)
![Dashboard Findings](dashboard_findings.png)

## Live Interactive Google Sheet
[Open Healthcare Facility Performance Tracker in Google Sheets]([https://docs.google.com/spreadsheets/d/1CbSUfjwVocORt8Lb0bBbEtcEIteCMfN9FQRXKXxpJx8/edit?usp=sharing])
