# Stage 3 — Technology Selection

## 3.1 Purpose of This Stage

This stage explains why each technology and library was chosen for the project. Each choice is based on simplicity, beginner-friendliness, and suitability for a college data analytics project.

## 3.2 Programming Language — Python

**Why Python?**

- Python is the most widely used language for data analytics and data science.
- It has a large collection of libraries for data handling, visualisation, and web applications.
- The syntax is readable and beginner-friendly.
- It is free and open-source.

## 3.3 Web Framework — Streamlit

**Why Streamlit?**

- Streamlit lets you build interactive web dashboards using only Python — no HTML, CSS, or JavaScript needed.
- It is specifically designed for data science and analytics projects.
- A working dashboard can be built in a small number of lines of code.
- It supports interactive widgets (dropdowns, charts, tables) out of the box.
- Running the app is as simple as: `streamlit run app.py`

**Key Streamlit features used in this project:**

| Feature | Used For |
|---|---|
| `st.set_page_config()` | Set page title, icon, and wide layout |
| `st.title()`, `st.subheader()` | Section headings |
| `st.metric()` | KPI cards (total records, avg load time, etc.) |
| `st.columns()` | Side-by-side layout for charts and metrics |
| `st.plotly_chart()` | Render Plotly charts inside the dashboard |
| `st.dataframe()` | Interactive, scrollable data table |
| `st.selectbox()` | Dropdown to filter HTTP error codes |
| `st.expander()` | Collapsible recommendation cards |
| `st.warning()`, `st.info()`, `st.success()` | Colour-coded alert messages |
| `@st.cache_data` | Cache the Excel file so it loads only once |

## 3.4 Data Processing — Pandas

**Why Pandas?**

- Pandas is the standard Python library for working with tabular data.
- It can read Excel files directly using `pd.read_excel()`.
- It provides easy methods for calculating averages, grouping data, filtering rows, and counting values.
- It is beginner-friendly with well-documented functions.

**Key Pandas operations used in this project:**

| Operation | Purpose |
|---|---|
| `pd.read_excel()` | Load the dataset from the `.xlsx` file |
| `.mean()` | Calculate average load time, response time, uptime, and score |
| `.value_counts()` | Count occurrences of each performance category and HTTP status code |
| `.groupby()` | Group records by website URL |
| `.agg()` | Calculate multiple statistics per group at once |
| `.between()` | Filter rows where HTTP status code falls in a range |
| `pd.to_datetime()` | Convert timestamp column to date for trend analysis |

## 3.5 Data Visualisation — Plotly Express

**Why Plotly?**

- Plotly creates interactive charts — users can hover over data points to see exact values.
- Plotly Express (`plotly.express`) provides simple, one-line chart functions.
- It integrates directly with Streamlit using `st.plotly_chart()`.
- Charts look professional with minimal configuration.

**Chart types used in this project:**

| Chart | Plotly Function | Used For |
|---|---|---|
| Donut Pie Chart | `px.pie()` | Performance category distribution |
| Horizontal Bar Chart | `px.bar()` | Average load time per website |
| Vertical Bar Chart | `px.bar()` | HTTP status code distribution |
| Vertical Bar Chart | `px.bar()` | Errors by website |
| Line Chart | `px.line()` | Daily HTTP error trend over time |

## 3.6 Dataset Format — Excel (.xlsx)

**Why Excel?**

- Excel is a familiar and widely used format for storing tabular data.
- Pandas reads `.xlsx` files directly using `pd.read_excel()` with the `openpyxl` engine.
- It is easy to view and edit manually without any special tools.

## 3.7 Summary

| Technology | Role |
|---|---|
| Python | Programming language |
| Streamlit | Interactive web dashboard |
| Pandas | Data loading and processing |
| Plotly Express | Interactive charts |
| openpyxl | Excel file reading support |

---

*This document is part of the Website Performance Analyzer project documentation.*
