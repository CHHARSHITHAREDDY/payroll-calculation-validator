# payroll-calculation-validator

## Overview
Rebuilt a company's payroll calculation logic from scratch in Python and compared
the output against the system's recorded values to identify discrepancies, quantify
financial impact, and recommend corrective actions.

This project simulates a real audit scenario where an analyst independently
recalculates expected payroll values and flags records where the system output
does not match.

**Tools:** Python, pandas, numpy, matplotlib, seaborn  
**Dataset:** Synthetic — 1,000 employees generated to simulate realistic payroll
data with real-world error patterns

> Real payroll data is confidential by nature. A synthetic dataset was generated
> to simulate realistic payroll scenarios including deliberate discrepancies that
> mirror common audit findings such as overtime miscalculation and incorrect tax
> bracket application.

---

## Business Rules Applied

| Component | Correct Logic |
|-----------|--------------|
| Regular pay | Hours up to 40 × hourly rate |
| Overtime pay | Hours above 40 × hourly rate × **1.5x** |
| Tax | Gross pay × employee's assigned bracket (10%, 20%, or 30%) |
| Net pay | Gross pay − tax − PF deduction |

---

## Errors Found in System

| Error Type | Employees Affected |
|------------|-------------------|
| Overtime miscalculation | 215 |
| Wrong tax bracket | 331 |
| Both errors combined | 215 |
| **Total flagged** | **331 (33.1%)** |

---

## Key Findings

### Finding 1 — Overtime multiplier wrong
The system applied a **1.2x multiplier** for overtime hours instead of the
correct **1.5x**. This affected 215 employees — all of whom were underpaid
for their overtime hours worked.

### Finding 2 — Finance department taxed incorrectly
All Finance department employees were taxed at a **flat 20% rate** regardless
of their actual assigned tax bracket. Employees in the 10% bracket were
overtaxed; employees in the 30% bracket were undertaxed.

### Finding 3 — Financial impact
- Average net pay variance per affected employee: **$43.02**
- Total payroll discrepancy across 1,000 employees: **$14,240.15**

---

## Recommendations

| # | Recommendation | Impact |
|---|---------------|--------|
| 1 | Fix overtime multiplier from 1.2x to 1.5x and recalculate all affected records | Corrects underpayment for 215 employees |
| 2 | Remove hardcoded 20% tax rate for Finance — apply bracket-based logic for all departments | Corrects over/undertaxation for all Finance staff |
| 3 | Implement monthly automated variance checks comparing system output against independently calculated values | Prevents calculation drift going forward |

---

## Validation Approach
```
Raw inputs (hours, rate, bracket, deductions)
        ↓
Correct model — built from scratch in Python
        ↓
Compare against system output column by column
        ↓
Flag discrepancies → categorise error type → quantify variance
        ↓
Variance report exported for audit review
```

---

## Project Structure
```
├── payroll_validator.ipynb      # Full validation notebook
├── payroll_variance_report.csv  # Flagged records with expected vs actual values
├── error_distribution.png       # Error type breakdown
├── errors_by_dept.png           # Errors by department
├── variance_distribution.png    # Net pay variance distribution
└── README.md
```

---

## How to Run
```python
# All code runs in Google Colab or Jupyter Notebook
# No external dataset download needed — data is generated in Step 1
# Run all cells in order from top to bottom
```
