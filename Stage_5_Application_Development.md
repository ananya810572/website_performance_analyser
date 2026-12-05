# Stage 5 — Application Development

## 5.1 Purpose of This Stage

This stage explains how the application (`app.py`) is structured and how each part of the code works. It is written to help beginners understand the code step by step.

## 5.2 Application File

| Property | Detail |
|---|---|
| **File name** | `app.py` |
| **Framework** | Streamlit |
| **Language** | Python |
| **Lines of code** | Approximately 417 lines |

## 5.3 Application Structure Overview

The application is divided into the following sections in order:

| Order | Section | Description |
|---|---|---|
| 1 | Page Configuration | Set page title, icon, and layout |
| 2 | Data Loading | Load Excel file using Pandas |
| 3 | Dashboard Title | Display main heading and subtitle |
| 4 | Key Performance Metrics | 4 KPI metric cards |
| 5 | Performance Category Chart | Donut pie chart |
| 6 | Load Time Comparison Chart | Horizontal bar chart |
| 7 | HTTP Status Code Distribution | Vertical bar chart |
| 8 | HTTP Status Code Intelligence | Status group counts + error investigation |
| 9 | Error Trend Analysis | Line chart of daily errors over time |
| 10 | Website Health Ranking | Summary table per website |
| 11 | Smart Website Health Alert | Automated alert for highest-risk site |
| 12 | Performance Data Table | Full dataset in an interactive table |
| 13 | Smart Performance Recommendations | Rule-based suggestions |

## 5.4 Section-by-Section Code Explanation

### Page Configuration

```python
st.set_page_config(
    page_title="WebPulse | Performance Analytics",
    page_icon="🌐",
    layout="wide",
    initial_sidebar_state="expanded"
)
```

This sets the browser tab title to "WebPulse | Performance Analytics", adds a globe icon, and uses a wide layout so charts have more horizontal space.

---

### Data Loading with Caching

```python
@st.cache_data
def load_data():
    df = pd.read_excel("website_performance_sample_dataset.xlsx")
    return df

df = load_data()
```

The `@st.cache_data` decorator tells Streamlit to load the file only once per session. Without it, the file would reload every time the user interacts with the dashboard, which is unnecessary.

---

### Key Performance Metrics (4 KPI Cards)

```python
col1, col2, col3, col4 = st.columns(4)
```

Streamlit's `st.columns()` splits the screen into 4 equal columns. Each column holds one `st.metric()` card:

| Card | Column Used | Calculation |
|---|---|---|
| Total Records | `col1` | `len(df)` |
| Avg Load Time | `col2` | `df["load_time_seconds"].mean()` |
| Avg Server Response | `col3` | `df["server_response_time_ms"].mean()` |
| Avg Uptime | `col4` | `df["uptime_percent"].mean()` |

---

### Performance Category Donut Chart

```python
category_counts = df["performance_category"].value_counts().reset_index()
fig_pie = px.pie(..., hole=0.4)
```

`value_counts()` counts how many records fall into each category (Good, Needs Improvement, Poor). `px.pie()` with `hole=0.4` creates a donut-style chart. Custom colours are applied: green for Good, orange for Needs Improvement, red for Poor.

---

### Average Load Time Horizontal Bar Chart

```python
avg_load_per_site = df.groupby("website_url")["load_time_seconds"].mean().reset_index()
fig_bar = px.bar(..., orientation="h", color_continuous_scale="RdYlGn_r")
```

`groupby()` groups records by website URL and calculates the average load time for each. The horizontal bar chart uses a Red-Yellow-Green colour scale (reversed) so slower sites appear red and faster sites appear green.

---

### HTTP Status Code Distribution Chart

```python
status_counts = df["http_status_code"].astype(int).value_counts().reset_index()
fig_status = px.bar(..., text="Count")
```

Counts how many records have each HTTP status code and displays them as a vertical bar chart with count labels shown above each bar.

---

### HTTP Status Code Intelligence Section

```python
success_count = df[df["http_status_code"].between(200, 299)].shape[0]
redirect_count = df[df["http_status_code"].between(300, 399)].shape[0]
client_error_count = df[df["http_status_code"].between(400, 499)].shape[0]
server_error_count = df[df["http_status_code"].between(500, 599)].shape[0]
```

Groups status codes into four standard categories and shows each as a separate metric card.

---

### Error Investigation Center

```python
selected_status = st.selectbox("Select an HTTP status code", ["All Error Codes", 404, 500, 503])
error_data = df[df["http_status_code"] >= 400].copy()
```

A dropdown allows the user to filter errors by specific status code. The filtered table and an error-count-by-website bar chart update accordingly.

---

### Error Trend Analysis (Line Chart)

```python
trend_data["date"] = pd.to_datetime(trend_data["timestamp"]).dt.date
daily_errors = trend_data.groupby(["date", "Status Code"]).size().reset_index(name="Error Count")
fig_trend = px.line(..., markers=True)
```

Extracts the date from the timestamp, counts errors per day per status code, and plots the result as a multi-line chart so trends over time are visible.

---

### Website Health Ranking Table

```python
health = df.groupby("website_url").agg(
    Total_Records=("record_id", "count"),
    Error_Count=("http_status_code", lambda x: (x >= 400).sum()),
    Avg_Performance_Score=("performance_score", "mean"),
    Avg_Response_Time=("server_response_time_ms", "mean")
).reset_index()
```

Aggregates multiple statistics per website into a single ranked table. Websites are sorted by error count (highest first), then by lower performance score.

---

### Smart Website Health Alert

```python
worst_site = health.iloc[0]
if worst_site["Error_Count"] > 0:
    st.warning(f"Investigation priority: {worst_site['website_url']}")
```

After sorting the health table, the first row is the highest-risk website. If it has any errors, an automated warning is displayed with its key metrics and a suggested action.

---

### Performance Data Table

```python
display_cols = ["record_id", "timestamp", "website_url", ...]
st.dataframe(df[display_cols], use_container_width=True, hide_index=True)
```

Displays the full dataset as a scrollable, sortable, interactive table using Streamlit's built-in `st.dataframe()`.

---

### Smart Performance Recommendations

The application checks five conditions automatically and generates recommendations if any threshold is exceeded:

| Condition | Threshold | Recommendation |
|---|---|---|
| Average load time | > 3 seconds | Optimize images, reduce scripts, improve caching |
| Average server response | > 500 ms | Investigate server performance and database queries |
| Average uptime | < 99% | Check server stability and downtime issues |
| HTTP error records | > 0 errors | Check broken URLs (404) and server errors (500/503) |
| Average performance score | < 70 | Review loading speed, server response, and resources |

If no thresholds are exceeded, a success message is displayed instead.

## 5.5 Imports Used

```python
import streamlit as st    # Dashboard framework
import pandas as pd       # Data loading and processing
import plotly.express as px  # Interactive charts
```

---

*This document is part of the Website Performance Analyzer project documentation.*
