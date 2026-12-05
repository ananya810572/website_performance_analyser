# Stage 6 — Data Visualization

## 6.1 Purpose of This Stage

This stage documents every chart and visual element used in the dashboard. For each visualisation, it explains what data is shown, which Plotly chart type is used, and what insight it provides.

## 6.2 Summary of All Visualisations

| # | Visualisation | Chart Type | Data Source Column(s) |
|---|---|---|---|
| 1 | Performance Category Distribution | Donut Pie Chart | `performance_category` |
| 2 | Average Load Time by Website | Horizontal Bar Chart | `website_url`, `load_time_seconds` |
| 3 | HTTP Status Code Distribution | Vertical Bar Chart | `http_status_code` |
| 4 | Errors by Website | Vertical Bar Chart | `website_url`, `http_status_code` |
| 5 | Daily HTTP Error Trend | Line Chart | `timestamp`, `http_status_code` |

## 6.3 Chart Details

---

### Chart 1 — Performance Category Distribution

| Property | Detail |
|---|---|
| **Chart type** | Donut Pie Chart (`px.pie` with `hole=0.4`) |
| **Data** | Count of records per performance category |
| **Categories** | Good, Needs Improvement, Poor |
| **Colours** | Green (#2ecc71) = Good · Orange (#f39c12) = Needs Improvement · Red (#e74c3c) = Poor |
| **Insight** | Shows what proportion of all measurements are in each performance category |
| **Location** | Left side of the first chart row |

**How it is built:**
```python
category_counts = df["performance_category"].value_counts().reset_index()
fig_pie = px.pie(category_counts, names="Category", values="Count", hole=0.4)
```

---

### Chart 2 — Average Load Time by Website

| Property | Detail |
|---|---|
| **Chart type** | Horizontal Bar Chart (`px.bar` with `orientation="h"`) |
| **Data** | Average `load_time_seconds` grouped by `website_url` |
| **Sort order** | Sorted by load time — slowest at the top |
| **Colour scale** | RdYlGn_r (Red = slow, Green = fast) |
| **Insight** | Quickly identifies which websites have the highest average load time |
| **Location** | Right side of the first chart row |

**How it is built:**
```python
avg_load_per_site = df.groupby("website_url")["load_time_seconds"].mean().reset_index()
fig_bar = px.bar(avg_load_per_site, x="load_time_seconds", y="website_url", orientation="h")
```

---

### Chart 3 — HTTP Status Code Distribution

| Property | Detail |
|---|---|
| **Chart type** | Vertical Bar Chart (`px.bar`) |
| **Data** | Count of records per unique HTTP status code |
| **X axis** | HTTP status code (200, 301, 404, 500, 503) |
| **Y axis** | Number of records |
| **Labels** | Count shown above each bar |
| **Colour scale** | Blues |
| **Insight** | Shows how many records returned each type of HTTP status code |
| **Location** | Full-width section below the first chart row |

**How it is built:**
```python
status_counts = df["http_status_code"].astype(int).value_counts().reset_index()
fig_status = px.bar(status_counts, x="HTTP Status Code", y="Count", text="Count")
```

---

### Chart 4 — Errors by Website

| Property | Detail |
|---|---|
| **Chart type** | Vertical Bar Chart (`px.bar`) |
| **Data** | Count of records with HTTP status ≥ 400, grouped by website |
| **Colour scale** | Reds |
| **Filter** | Responds to the "Error Investigation Center" dropdown |
| **Insight** | Identifies which websites have the most HTTP errors |
| **Location** | Inside the HTTP Status Code Intelligence section |

**How it is built:**
```python
error_sites = error_data.groupby("website_url").size().reset_index(name="Error Count")
fig_errors = px.bar(error_sites, x="website_url", y="Error Count", color_continuous_scale="Reds")
```

---

### Chart 5 — Daily HTTP Error Trend

| Property | Detail |
|---|---|
| **Chart type** | Line Chart with markers (`px.line` with `markers=True`) |
| **Data** | Count of error records (HTTP ≥ 400) per day, broken down by status code |
| **X axis** | Date extracted from `timestamp` |
| **Y axis** | Error count per day |
| **Lines** | One line per HTTP status code (404, 500, 503) |
| **Insight** | Shows whether errors are increasing, decreasing, or happening on specific dates |
| **Location** | Error Trend Analysis section |

**How it is built:**
```python
trend_data["date"] = pd.to_datetime(trend_data["timestamp"]).dt.date
daily_errors = trend_data.groupby(["date", "Status Code"]).size().reset_index(name="Error Count")
fig_trend = px.line(daily_errors, x="date", y="Error Count", color="Status Code", markers=True)
```

---

## 6.4 Non-Chart Visualisations

In addition to charts, the application uses several other visual elements:

| Element | Streamlit Component | Purpose |
|---|---|---|
| KPI Cards (4) | `st.metric()` | Show total records, avg load time, avg server response, avg uptime |
| HTTP Group Cards (4) | `st.metric()` | Show counts for 2xx, 3xx, 4xx, 5xx status groups |
| Data Table (filtered errors) | `st.dataframe()` | Show error records filtered by selected status code |
| Health Ranking Table | `st.dataframe()` | Show per-website health statistics |
| Full Dataset Table | `st.dataframe()` | Show all 120 records with 9 key columns |
| Warning Alert | `st.warning()` | Highlight the highest-risk website automatically |
| Recommendation Cards | `st.expander()` | Expandable cards for each detected performance issue |

---

*This document is part of the Website Performance Analyzer project documentation.*
