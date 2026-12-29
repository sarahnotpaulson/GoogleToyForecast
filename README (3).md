# Does Google search interest improve a toy sales forecast?

**For the search term "toys", no.** On 46 months of US sales, adding Google Trends data did not improve on a simple forecast built from past sales alone.

**[See the interactive dashboard on Tableau Public](https://public.tableau.com/views/Toystoresales/Dashboard1)**

[![Dashboard with three charts: growth by store type, actual and forecast toy store sales, and toy store sales by month of the year](dashboard.png)](https://public.tableau.com/views/Toystoresales/Dashboard1)

## Results

Each month from January 2023 to October 2026 was forecast from data on earlier months, except where the table says otherwise.

| Forecast | Average miss (MAPE) |
|---|---|
| Same month last year | 8.95% |
| Regression on last month and the same month last year | 8.50% |
| **Same month last year x recent growth (baseline)** | **3.93%** |
| Baseline + last month's searches | 3.97% |
| Baseline + the same month's searches* | 3.97% |

\* Uses searches from the month being predicted, so it is an estimate made before Census publishes that month's sales, not a true advance forecast.

The 0.04-point gap between the baseline and the search versions is too small to separate from chance (95% range for the gain from last month's searches: -0.19 to +0.09 points).

**The choice of baseline decides the story.** Search data would have looked like a large improvement next to the 8.95% forecast. Next to a baseline that accounts for recent growth, it added nothing.

Other findings from the SQL metrics:
- Hobby, toy and game store sales grew 20.9% in the 12 months to October 2026, more than any main store type.
- November and December bring in about 26% of a typical year's toy store sales.

## How it works

| Step | File | What it does |
|---|---|---|
| 1. Load | `etl.py` | Turns the Census workbook into a SQLite table; stops on duplicates, gaps or impossible values |
| 2. Metrics | `kpis.sql`, `export_kpis.py` | Growth, 12-month totals and seasonality in SQL, exported as CSV files for Tableau |
| 3. Baselines | `baseline.py` | Compares three forecasts that use past sales only |
| 4. Signal test | `signal_test.py` | Adds search interest and measures the gain, with an uncertainty range |

## Run it

Written with Python 3.13. Run these in order, from this folder:

    pip install -r requirements.txt
    python etl.py mrtssales92-present.xlsx retail.db
    python -m pytest -q
    python baseline.py retail.db 45112 2023-01-01
    python signal_test.py retail.db trends_toys.csv 45112 2023-01-01
    python export_kpis.py retail.db kpis.sql tableau

45112 is the industry code for hobby, toy and game stores.

## Choices that protect the result
- **Split by time, never randomly.** A test confirms that changing future sales leaves earlier forecasts unchanged.
- **Unadjusted sales.** Seasonally adjusted figures are calculated using later months, which would leak the future into the test.
- **No double counting.** Toy stores (45112) sit inside a larger group (451), so the main comparison uses 3-digit codes only. Those add up to the Census retail total, apart from rounding.
- **One search term, reported as it came out.** Trying many terms until one worked would risk a lucky match.

## Limits
- This tests one search term and one store type. It does not show that Google Trends never helps.
- "Toys" is a noisy measure. Searches spiked in March 2018, when Toys R Us announced it was closing, and stayed lower afterwards. Leaving March 2018 to August 2019 out of fitting did not help (4.27% with last month's searches, 4.09% with the same month's).
- Sales are in current dollars, so price rises can look like higher demand.
- October 2026 is preliminary, and Census revises past months. A forecaster working at the time would have seen earlier versions, and would have had the latest month's sales only after a delay.

## Data
- **Sales:** US Census Bureau, [Monthly Retail Trade Survey](https://www.census.gov/retail/mrts/www/mrtssales92-present.xlsx), January 1992 to October 2026, downloaded December 29, 2026. Public domain.
- **Searches:** [Google Trends](https://trends.google.com/trends/), term "toys", United States, monthly from January 2004, exported December 29, 2026. Values are relative (0 to 100), not search counts.

Columns in the `sales` table:

| Column | Meaning |
|---|---|
| `month` | First day of the month (YYYY-MM-01) |
| `naics` | Industry code; blank for totals |
| `category` | Kind of business, as Census names it |
| `sales_musd` | Sales in millions of current US dollars, not seasonally adjusted; empty if Census suppressed it |

---
Code written with help from Claude, an AI assistant.
