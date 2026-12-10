# Hospital Admissions Dashboard — Your First Power BI Project

Built for Allie — for a healthcare data analyst job, in 1-hour nap-time sessions.
All data is synthetic and made up. No real patients. Safe to practice with and to put in a portfolio.

## What's in this folder

- `patients.csv` — 300 patients: PatientID, Age, Gender, State, InsuranceType, PrimaryCondition
- `admissions.csv` — 800 admissions in 2025: AdmissionID, PatientID, AdmissionDate, DischargeDate, Department, Diagnosis, ICD10Code, LengthOfStayDays, Readmitted30Days, TotalCostUSD, SatisfactionScore (1-5)
- `departments.csv` — 8 departments: Department, Beds, StaffCount

## Your goal

Build a 1-page dashboard that answers, at a glance:
How many patients came in, how long did they stay, how many came back within 30 days, and how much did it cost?

## Session 1 — Install and load the data (about 30 min)

1. Install Power BI Desktop free from the Microsoft Store on your Windows laptop. Search "Power BI Desktop", click Install.
2. Open Power BI Desktop > Get Data > Text/CSV
3. Load `patients.csv`, then `admissions.csv`, then `departments.csv` — one at a time. Click Load each time.
4. In Power Query, check these types are right:
   - AdmissionDate and DischargeDate = Date
   - LengthOfStayDays, TotalCostUSD, SatisfactionScore = Whole Number / Decimal
   - Age = Whole Number
5. Save as `Hospital-Admissions-Dashboard.pbix`

Tip: If a date loads as text, click the column header icon in Power Query and change it to Date.

## Session 2 — Connect the tables

Go to Model view (the diagram icon on the left).

Make these relationships, both 1-to-many:
- Patients[PatientID] → Admissions[PatientID]
- Departments[Department] → Admissions[Department]

If Power BI already made them automatically, just check the arrows go the right way.

## Session 3 — DAX measures (copy and paste these)

Go to Home > New measure, and paste one at a time. Create them in the Admissions table.

```
Total Admissions = COUNTROWS(Admissions)

Avg Length of Stay = AVERAGE(Admissions[LengthOfStayDays])

Readmission Rate = DIVIDE(
    CALCULATE(COUNTROWS(Admissions), Admissions[Readmitted30Days] = "Yes"),
    [Total Admissions]
)

Total Cost = SUM(Admissions[TotalCostUSD])

Avg Cost per Admission = DIVIDE([Total Cost], [Total Admissions])

Avg Satisfaction = AVERAGE(Admissions[SatisfactionScore])
```

Format Readmission Rate as a percentage: select the measure, then % in the ribbon.

## Session 4 — Build the dashboard (1 page)

Add these visuals:

Top row — KPI cards:
- Total Admissions
- Avg Length of Stay
- Readmission Rate
- Total Cost
- Avg Satisfaction

Middle:
- Bar chart: Total Admissions by Department
- Line chart: Total Admissions by Month (use AdmissionDate, drill to Month)
- Bar chart: Readmission Rate by Diagnosis

Bottom:
- Donut chart: Total Admissions by InsuranceType (from Patients)
- Table: Department, Total Admissions, Avg Length of Stay, Readmission Rate, Total Cost

Add slicers on the side: Department, Gender, InsuranceType, AdmissionDate year/month.

Add a title: "Hospital Admissions Dashboard — 2025" and a short note: "Synthetic data for practice — 800 admissions, 300 patients."

Save, then File > Export to PDF for your portfolio, or take a screenshot.

## Practice questions — check your dashboard

Try to answer these from your visuals, then check below:

1. Which department had the most admissions?
2. Which diagnosis had the highest 30-day readmission rate?
3. What was the average length of stay?
4. Which month was busiest?
5. What was the total cost for all admissions?

### Answer key (from this dataset)

1. Internal Medicine — 181 admissions
2. COPD Exacerbation — 25.0%, followed by Heart Failure at 21.3%
3. 4.48 days
4. July 2025 — 77 admissions
5. $10,888,738.95, average $13,610.92 per admission. Overall readmission rate 14.9%, average satisfaction 3.5 out of 5.

## Healthcare analyst skills this shows

- Cleaning dates, costs, and coded fields (ICD-10) in Power Query
- Joining patients to admissions — the same pattern as real hospital data
- DAX for the metrics hospitals actually track: length of stay, readmissions, cost per case
- Building a dashboard a manager can read in 10 seconds

## Learning notes — ICD-10

ICD-10 stands for International Classification of Diseases, 10th Revision. It's the standard code hospitals use for a diagnosis, instead of writing it out in words. That way every hospital, insurer, and analyst means the same thing.

In this project, that's the `ICD10Code` column in `admissions.csv`:
- J18.9 = Pneumonia
- I50.9 = Heart Failure
- E11.9 = Type 2 Diabetes

As a healthcare data analyst, you'll group by these codes a lot — like readmission rate by ICD-10, or cost by diagnosis. Keep this handy for Week 2-3 when you build visuals and DAX measures.

## Next project ideas

- Add a second page: Readmissions deep-dive by age group and diagnosis
- Add a date table and do year-over-year, if you add 2024 data
- Practice the same dashboard in SQL first: write the aggregations in SQL, then compare to your DAX results

Good luck — you already have the SQL base, Power BI is the visual layer on top of it.
