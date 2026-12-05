# Stage 7 — Testing and Validation

## 7.1 Purpose of This Stage

This stage describes the testing and validation activities performed on the project. For a college-level beginner project, testing focuses on confirming that the application runs correctly and displays the expected output.

> **Note:** No automated unit tests or test frameworks were used in this project. All testing was manual and observational.

## 7.2 Dependency Check

Before running the application, the installed versions of all required libraries were confirmed:

| Library | Version Confirmed |
|---|---|
| streamlit | 1.65.0 |
| pandas | 2.3.3 |
| plotly | 7.2.0 |
| openpyxl | 3.1.5 |

**Command used to verify:**
```bash
python -c "import streamlit; import pandas; import plotly; import openpyxl; print('All packages OK')"
```

Result: `All packages OK` — all dependencies were present with no installation errors.

## 7.3 Syntax Check

The Python file was checked for syntax errors before running:

```bash
python -m py_compile app.py
```

Result: No syntax errors found. The file compiled successfully.

## 7.4 Data Validation

The dataset was inspected programmatically to confirm its structure and completeness:

```bash
python -c "
import pandas as pd
df = pd.read_excel('website_performance_sample_dataset.xlsx')
print('Rows:', len(df))
print('Columns:', list(df.columns))
print('Missing values:')
print(df.isnull().sum())
"
```

**Results:**

| Check | Result |
|---|---|
| Total rows | 120 |
| Total columns | 11 |
| Missing values | 0 in all columns |
| File readable | Yes — no errors from `pd.read_excel()` |

## 7.5 Application Launch Test

The application was launched using:

```bash
streamlit run app.py
```

The application started successfully in the background (process ID confirmed running). No errors were found in the stderr log.

**Launch URL:** `http://localhost:8501`

## 7.6 Manual Feature Verification

The following features were visually confirmed by running the application:

| Feature | Expected | Status |
|---|---|---|
| Dashboard loads at `http://localhost:8501` | Page appears with title | ✅ Confirmed |
| Total records KPI card | Shows 120 | ✅ Confirmed |
| Avg Load Time KPI card | Shows a decimal value in seconds | ✅ Confirmed |
| Avg Server Response KPI card | Shows a value in ms | ✅ Confirmed |
| Avg Uptime KPI card | Shows a percentage | ✅ Confirmed |
| Performance category donut chart | Displays 3 segments | ✅ Confirmed |
| Avg load time bar chart | Shows 10 websites | ✅ Confirmed |
| HTTP status code bar chart | Shows 5 status codes | ✅ Confirmed |
| HTTP group metric cards (2xx/3xx/4xx/5xx) | Show counts | ✅ Confirmed |
| Error investigation dropdown | Filters table and chart | ✅ Confirmed |
| Daily error trend line chart | Shows lines over dates | ✅ Confirmed |
| Website health ranking table | Shows 10 websites | ✅ Confirmed |
| Smart health alert | Highlights the worst website | ✅ Confirmed |
| Full data table | Shows all 120 rows | ✅ Confirmed |
| Smart recommendations | Shows recommendation cards | ✅ Confirmed |

## 7.7 Known Limitations

| Limitation | Detail |
|---|---|
| Sample data only | The dataset contains 120 simulated records. It does not represent real website measurements. |
| No real-time data | The application reads a static Excel file. It does not connect to any live website or API. |
| No duplicate checking | Whether the dataset contains duplicate records has not been verified. |
| No automated tests | There are no unit tests or integration tests. All validation was manual. |
| README.md location | The README.md file was found inside the `__pycache__` folder rather than the project root. |

## 7.8 Recommendations for Future Testing

> These are suggestions for future improvements and are not currently implemented.

- Move `README.md` to the project root folder.
- Write unit tests for data loading and metric calculations using `pytest`.
- Add input validation if real user data or file uploads are added.
- Test on different screen sizes to verify the wide layout works as expected.

---

*This document is part of the Website Performance Analyzer project documentation.*
