# HR Attrition Dashboard (Tableau Public)

Interactive dashboard analyzing employee attrition across 1,470 records.

**Live dashboard:** https://public.tableau.com/views/HRAttritionAnalysis_17985869749660/HRAttritionDashboard

![Dashboard](dashboard1.png)

## Data
IBM HR Analytics Employee Attrition sample dataset (fictional data, via Kaggle).

## What I built
- Calculated field `AttritionFlag` (1 = left, 0 = stayed); its average gives the attrition rate
- Attrition rate by work-life balance rating (1 to 4)
- Attrition rate by job level and overtime (side-by-side bars)
- Overall attrition KPI and a department filter applied to all sheets

## Key findings (all departments)
- Overall attrition: 16%
- Lowest work-life balance rating (1): 31% attrition, more than double rating 3 (14%)
- Overtime: 31% attrition vs 10% without, and higher in every department (Sales: 38% vs 14%)
- Job level 1 with overtime: 53% attrition vs 16% without

## Limitations
- Human Resources has only 63 employees, and some job level groups have fewer than 35 people
- These are correlations, not proof that overtime causes attrition
  
## Recommendation
Review overtime workloads for job level 1 roles first, where the attrition gap is largest, and track whether attrition drops.
