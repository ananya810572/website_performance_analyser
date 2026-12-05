# Stage 4 — Dataset Preparation

## 4.1 Purpose of This Stage

This stage describes the dataset used in the project — its source, structure, contents, and how it is loaded into the application.

## 4.2 Dataset File

| Property | Detail |
|---|---|
| **File name** | `website_performance_sample_dataset.xlsx` |
| **File format** | Microsoft Excel (.xlsx) |
| **Total records** | 120 rows |
| **Total columns** | 11 columns |
| **Date range** | 2026-10-01 to 2026-10-31 |
| **Nature of data** | Sample / simulated academic dataset |

## 4.3 Column Descriptions

| Column Name | Data Type | Description |
|---|---|---|
| `record_id` | Text | Unique ID for each record (e.g. WP001, WP002) |
| `timestamp` | Date/Time | Date and time when the measurement was taken |
| `website_url` | Text | URL of the website that was measured |
| `load_time_seconds` | Decimal | Time taken to load the page, measured in seconds |
| `server_response_time_ms` | Decimal | Time taken by the server to respond, in milliseconds |
| `uptime_percent` | Decimal | Percentage of time the website was available and reachable |
| `http_status_code` | Integer | HTTP response code returned by the website |
| `page_size_mb` | Decimal | Total size of the page in megabytes |
| `requests_count` | Integer | Number of HTTP requests made during page load |
| `performance_score` | Integer | Overall performance score on a scale of 0 to 100 |
| `performance_category` | Text | Label assigned based on performance score |

## 4.4 Websites Tracked

The dataset contains records for the following 10 websites:

| Website URL |
|---|
| https://example.com |
| https://shop-demo.com |
| https://news-demo.com |
| https://university-demo.edu |
| https://blog-demo.net |
| https://travel-demo.com |
| https://health-demo.org |
| https://portfolio-demo.dev |
| https://service-demo.com |
| https://learning-demo.edu |

Each website has multiple records measured at different times across the month.

## 4.5 HTTP Status Codes in the Dataset

The dataset contains five distinct HTTP status codes:

| HTTP Code | Meaning | Type |
|---|---|---|
| 200 | OK — Request successful | Success (2xx) |
| 301 | Moved Permanently — Redirect | Redirect (3xx) |
| 404 | Not Found — Page missing | Client Error (4xx) |
| 500 | Internal Server Error | Server Error (5xx) |
| 503 | Service Unavailable | Server Error (5xx) |

## 4.6 Performance Categories

Records are labelled with one of three performance categories:

| Category | Meaning |
|---|---|
| **Good** | Website is performing well |
| **Needs Improvement** | Website has some performance issues |
| **Poor** | Website is performing badly |

## 4.7 Data Quality

| Check | Result |
|---|---|
| Missing values | None — all 11 columns are fully populated |
| Duplicate records | Not checked — *To be confirmed* |
| Data cleaning required | None required; data is used as-is |

## 4.8 How the Dataset Is Loaded in the Application

```python
import pandas as pd

@st.cache_data
def load_data():
    df = pd.read_excel("website_performance_sample_dataset.xlsx")
    return df

df = load_data()
```

- `pd.read_excel()` reads the `.xlsx` file using the `openpyxl` engine (installed as a dependency).
- `@st.cache_data` ensures the file is only read once per session, improving performance.

---

*This document is part of the Website Performance Analyzer project documentation.*
