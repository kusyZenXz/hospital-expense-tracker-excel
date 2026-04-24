# Hospital Expense Tracker — Monthly Medicine Costs by Department

Excel dashboard tracking hospital procurement expenses across 9 departments from January to May 2025. Built as part of my transition from clinical work (Perfusion Technology) into data analytics.

---

## Why I built this

In an OT environment, you see a lot of consumable waste — IV lines opened and discarded, drugs drawn but not used, equipment that breaks down mid-procedure because maintenance was skipped. Most of that has a cost that nobody's tracking closely. This project is my attempt to model what that tracking could look like in a structured, visual way.

The dataset is realistic (not perfect) — some months have cost spikes, some departments consistently overshoot budget, and not every row has a note explaining why. That's intentional. Real data looks like that.

---

## File structure

```
Hospital_Expense_Tracker.xlsx
├── Dashboard              ← KPI summary + key findings + dept spend table
├── Raw Data               ← 50 rows, conditional formatting on variance column
├── Pivot — Dept × Month   ← SUMIFS-based pivot, color scale formatting
├── Pivot — Category × Month ← Spend breakdown by expense type
└── Charts                 ← 4 charts: stacked bar, line trends, category bar
```

---

## Dataset overview

- **Period:** January 2025 – May 2025  
- **Departments:** ICU, OT/Surgery, Cardiology, Pharmacy, Neurology, Orthopedics, Pediatrics, Emergency, Radiology, General Medicine  
- **Expense categories:** Medicines, Consumables, Equipment Maintenance, Lab Reagents, Staff Overtime  
- **Vendors:** Cipla, Sun Pharma, Abbott India, Lupin, Dr Reddy's, Beckman Coulter, GE Healthcare, Roche, B.Braun, J&J, and others  
- **Values in INR (Rs)**

---

## What the dashboard shows

**5 KPI cards** at the top — total records, total spend, total budget, number of over-budget line items, and distinct department count. All live formulas, no hardcoded values.

**Key Findings section** with 5 observations written from the data (see below).

**Quick Spend Summary table** — per-department spend across all 5 months with percentage share, color-scaled.

---

## Insights I found

**1. Medicines are ~60% of total hospital spend**  
Across all 5 months and 9 departments, medicines consistently dominated every other category. Pharmacy alone crossed Rs 80,000/month in every single month. This isn't surprising in a hospital context, but seeing it in numbers makes the case for formulary discipline and bulk contract renegotiation — especially with Cipla and Lupin who appear in multiple departments.

**2. February was the most expensive month**  
ICU vasopressor usage went up ~12% from January, explicitly flagged in the notes. Cardiology was also running high — likely a seasonal pattern (winter, respiratory and cardiac events both peak). February's total was noticeably higher than the surrounding months before settling down in April.

**3. March had two unplanned equipment events that blew the maintenance budget**  
The ICU needed an unscheduled monitor overhaul (Rs 42,000) and the CT scanner needed a belt replacement (Rs 31,000) in the same month. Neither was in budget. This is the kind of thing that looks like a one-off until you check the previous year and realise it happens every Q1. Annual maintenance contracts would likely be cheaper than reactive repairs.

**4. ICU + Pharmacy together = roughly 40% of total 5-month spend**  
These two are the cost centres. ICU is expected — it's resource-intensive by design. Pharmacy is more controllable. The Jan–Feb over-runs in Pharmacy came from Lupin antibiotic bulk orders and Cipla vasopressors. There's room to tighten this with better demand forecasting.

**5. April and May showed genuine stabilisation**  
Post flu-season, ICU drug usage dropped, Pediatrics normalised (RSV season wound down), and OT maintained steady elective surgical load without the emergency overtime from February. If this trend holds, the second half of 2025 should come in closer to budget.

---

## Conditional formatting logic

| Column | Condition | Colour |
|--------|-----------|--------|
| Over/Under Budget | Positive = over budget | Red fill |
| Over/Under Budget | Zero or negative = on/under budget | Green fill |
| Pivot tables | Higher spend cells | Darker blue (color scale) |
| Dashboard % column | Higher % share | Darker blue (color scale) |

---

## Tools used

- Microsoft Excel (openpyxl for file generation)
- SUMIFS, COUNTIF, AVERAGEIF, IFERROR formulas
- Conditional formatting (CellIsRule + ColorScaleRule)
- BarChart, LineChart (stacked and grouped)
- Pivot-style summary tables with live cross-sheet references

---

## Skills demonstrated

`Excel` · `Pivot Tables` · `Conditional Formatting` · `SUMIFS / COUNTIF` · `Data Cleaning` · `Healthcare Procurement Analytics` · `Dashboard Design` · `openpyxl (Python)` · `Cross-sheet Formulas`

---

## About

I'm a Perfusion Technologist (B.Sc.) currently building skills in data analytics. My background is in cardiac surgery OT environments — so healthcare datasets aren't abstract to me, I've lived the operational side of them. These projects are how I'm connecting that clinical context to data work.

LinkedIn: [www.linkedin.com/in/kusum-dixit-2a1398246] · GitHub: [https://github.com/kusyZenXz/hospital-expense-tracker-excel/tree/main]
