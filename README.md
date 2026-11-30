# Payroll Variance and Exception Analysis

**Professional Data Analytics Portfolio — Project 002**  
**Author:** Sherrelle Tanner, MBA

Python | Pandas | NumPy | Matplotlib | Jupyter Notebook | Kaggle

## Project overview

An end-to-end simulated biweekly payroll audit demonstrating how payroll operations and data analytics can identify discrepancies, quantify financial exposure, strengthen internal controls and support management decisions. The analysis covers 2,500 synthetic employees across 43 U.S. states and five departments, comparing November 13 and November 27, 2026.

## Management dashboard

![Payroll management dashboard](payroll_management_dashboard.png)

## Key results

| Metric | Result |
|---|---:|
| Employees | 2,500 |
| Preliminary payment records | 2,508 |
| Prior gross payroll | USD 8,667,437.17 |
| Preliminary gross payroll | USD 8,915,133.12 |
| Corrected gross payroll | USD 8,856,216.88 |
| Net gross payroll reduction | USD 58,916.24 |
| Net payroll reduction | USD 49,303.95 |
| Potential regular pay shortage identified | USD 26,705.60 |
| Preliminary employee variance flags (unique employees) | 716 |
| Employees with audit control flags | 71 |
| Audit control flags resolved | 79 of 79 |
| Data integrity checks passed | 9 of 9 |
| Final gross-to-net reconciliation difference | USD 0.00 |

## Methodology

1. Generate reproducible synthetic employee and payroll registers using fixed random seeds.
2. Compare prior and preliminary payroll at company, department and employee levels.
3. Apply eight exception controls: duplicate payment IDs, excessive overtime, missing regular hours, unapproved bonuses, terminated employee payments, missing withholding, negative net pay and reconciliation errors.
4. Assess potential financial exposure and simulate investigation outcomes and corrections while preserving the original register.
5. Rerun audit controls and data integrity checks; reconcile gross-to-net totals.
6. Review remaining earnings variances and create a management dashboard.

## Management decision

Corrected gross payroll remains USD 188,779.71 (2.18%) above the prior period. Three earnings categories exceed the simulated 10% review threshold:

| Category | Remaining increase (USD) | Change |
|---|---:|---:|
| Overtime | 123,404.91 | 53.42% |
| Bonuses | 66,750.00 | 113.14% |
| Retroactive pay | 18,100.00 | 153.39% |

**Final status: Pending management review.** Remaining material variances and outstanding employee-level review items require supporting evidence before approval. Clearing the defined controls is not equivalent to completing a production payroll audit.

## Recommendations

- Automate pre-payroll exception reporting and duplicate prevention.
- Validate timekeeping, overtime and bonus authorizations.
- Reconcile employee-level and company-wide gross-to-net totals before release.
- Establish recurring departmental variance reporting and cross-functional review.
- Explore AI-assisted anomaly detection with human oversight and appropriate data governance.

## Reproduce the analysis

Open `payroll-variance-and-exception-analysis.ipynb` in Jupyter or Kaggle and run the cells in order. No external dataset is required. Dependencies: Python, pandas, numpy, matplotlib and a Jupyter environment. The original notebook exports its dashboard to `/kaggle/working/payroll_management_dashboard.png`; outside Kaggle, change that path to a writable local filename. The analysis was independently rerun with pandas 2.2.3, NumPy 2.3.5 and Matplotlib 3.10.8 using a local export path.

## Limitations and data privacy

All employee records and payroll transactions are synthetic. Tax rates, deductions, overtime thresholds and correction decisions are simplified simulation assumptions, not legal or production payroll rules. The financial adjustments are simulated, not actual employer savings. Potential exposure categories should not be added together as total savings. The initial employee variance report is not a documented post-correction employee-by-employee approval review.

## Skills demonstrated

Payroll systems analysis, multi-state payroll analytics, Python programming, data validation, variance analysis, exception detection, financial reconciliation, internal controls, dashboard development and management reporting.
