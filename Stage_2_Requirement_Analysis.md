# Stage 2 — Requirement Analysis

## 2.1 Purpose of This Stage

Before writing any code, it is important to clearly define what the project must do. This stage lists the functional requirements (what the application must display) and non-functional requirements (how it should behave).

## 2.2 Functional Requirements

These are the features the dashboard must provide:

| # | Requirement | Implemented? |
|---|---|---|
| 1 | Display total number of performance records | ✅ Yes |
| 2 | Display average website loading time | ✅ Yes |
| 3 | Display average server response time | ✅ Yes |
| 4 | Display average website uptime | ✅ Yes |
| 5 | Show performance category distribution (Good / Needs Improvement / Poor) | ✅ Yes |
| 6 | Show average load time comparison per website | ✅ Yes |
| 7 | Show HTTP status code distribution chart | ✅ Yes |
| 8 | Show HTTP status code group counts (2xx, 3xx, 4xx, 5xx) | ✅ Yes |
| 9 | Allow filtering errors by HTTP status code | ✅ Yes |
| 10 | Show daily HTTP error trend over time | ✅ Yes |
| 11 | Rank websites by health (error count + performance score) | ✅ Yes |
| 12 | Display smart website health alert for the highest-risk site | ✅ Yes |
| 13 | Display full performance data in an interactive table | ✅ Yes |
| 14 | Generate rule-based performance recommendations | ✅ Yes |

## 2.3 Non-Functional Requirements

| Requirement | Description |
|---|---|
| **Beginner-friendly code** | Code should be simple, readable, and well-commented. |
| **Fast loading** | The dataset is small (120 rows), so performance should not be an issue. |
| **Wide layout** | Use Streamlit's wide layout for a better dashboard appearance. |
| **Caching** | Use `@st.cache_data` to avoid reloading the Excel file on every interaction. |
| **No login required** | The dashboard is publicly accessible locally with no authentication. |

## 2.4 Data Requirements

The project requires an Excel file with the following columns:

| Column Name | Description |
|---|---|
| `record_id` | Unique identifier for each record |
| `timestamp` | Date and time of the performance measurement |
| `website_url` | URL of the website being measured |
| `load_time_seconds` | Time taken to load the page, in seconds |
| `server_response_time_ms` | Time for the server to respond, in milliseconds |
| `uptime_percent` | Percentage of time the website was available |
| `http_status_code` | HTTP response code (e.g. 200, 301, 404, 500, 503) |
| `page_size_mb` | Size of the page in megabytes |
| `requests_count` | Number of HTTP requests made during page load |
| `performance_score` | Overall performance score (0–100) |
| `performance_category` | Category label: Good, Needs Improvement, or Poor |

## 2.5 Tools and Libraries Required

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Build the interactive web dashboard |
| Pandas | Load and process the Excel data |
| Plotly Express | Create interactive charts |
| openpyxl | Allow Pandas to read `.xlsx` files |

---

*This document is part of the Website Performance Analyzer project documentation.*
