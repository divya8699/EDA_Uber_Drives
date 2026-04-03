# 🚗 Uber Driver Trips EDA — 2016

A pure exploratory data analysis (EDA) notebook on a personal Uber driver trip log from 2016. The pipeline cleans and enriches 1,156 raw trip records with engineered features — month, day of week, day vs. night classification, and mileage buckets — then visualizes trip patterns across categories, locations, purposes, time-of-day, and distance bands.

---

## 📁 Dataset Requirements

This notebook requires **one CSV file** in the same directory as the notebook:

| File | Rows | Columns | Description |
|------|------|---------|-------------|
| `My Uber Drives - 2016.csv` | 1,156 | 7 | Personal Uber driver trip records for calendar year 2016 |

> **Source:** [Kaggle — My Uber Drives](https://www.kaggle.com/zusmani/uberdrives)  
> Download and place the CSV in the same directory as the notebook. Note the filename includes spaces — ensure the name matches exactly.

### Raw Dataset Schema (7 columns)

| Column | Type | Description |
|---|---|---|
| `START_DATE*` | string | Trip start datetime (e.g., `1/1/2016 21:11`) |
| `END_DATE*` | string | Trip end datetime |
| `CATEGORY*` | string | Trip category: `Business` or `Personal` |
| `START*` | string | Starting location (city/area name) |
| `STOP*` | string | Ending location (city/area name) |
| `MILES*` | float | Trip distance in miles |
| `PURPOSE*` | string | Trip purpose (e.g., Meeting, Customer Visit, Errand/Supplies) — 503 nulls |

### Data Quality Summary (raw)

| Issue | Count |
|---|---|
| Null values in `PURPOSE*` | 503 (~43%) |
| Null values in other columns | 1 each (`END_DATE`, `CATEGORY`, `START`, `STOP`) |
| Duplicate rows | 1 |
| Zero-duration trips with non-zero miles (impossible records) | 4 |

---

## 🛠️ Dependencies

Install all required packages via pip:

```bash
pip install numpy pandas matplotlib seaborn
```

| Library | Version (recommended) | Purpose |
|---|---|---|
| `numpy` | ≥ 1.21 | Numerical operations |
| `pandas` | ≥ 1.3 | Data loading, cleaning, datetime parsing, feature engineering |
| `matplotlib` | ≥ 3.4 | Figure rendering and tick formatting |
| `seaborn` | ≥ 0.11 | Countplots, barplots, categorical charts |

**Python version:** 3.7+

> ⚠️ All `sns.barplot()` and `sns.countplot()` calls use positional arguments deprecated in Seaborn ≥ 0.12. These will raise `FutureWarning` on newer versions and will break in Seaborn 0.13+. See the fix in the Notes section.

---

## ▶️ How to Execute

### Option 1 — Jupyter Notebook (recommended)

```bash
pip install notebook
jupyter notebook Uber_Drivers_EDA.ipynb
```

Run all cells via **Cell → Run All**, or step through with **Shift + Enter**.

### Option 2 — JupyterLab

```bash
pip install jupyterlab
jupyter lab Uber_Drivers_EDA.ipynb
```

### Option 3 — VS Code

Open the `.ipynb` file in VS Code with the **Jupyter extension** installed and click **Run All**.

---

## 🔄 Pipeline Overview

```
Load CSV → Inspect Nulls & Duplicates → Drop Duplicate & Bad Rows →
Rename Columns → Parse Datetimes → Extract Month →
Engineer Day/Night Flag → Extract Day of Week →
Bin Miles into Ranges → Visualize (8 plots)
```

1. **Load** `My Uber Drives - 2016.csv`
2. **Inspect** shape, column names, null counts
3. **Remove** 1 duplicate row (`drop_duplicates`)
4. **Drop** 4 impossible rows — trips with zero duration but non-zero mileage (hard-coded indices: 751, 761, 798, 807)
5. **Rename** all columns to clean names (strip `*` suffix): `START_DATE`, `END_DATE`, `CATEGORY`, `START`, `STOP`, `MILES`, `PURPOSE`
6. **Parse** `START_DATE` and `END_DATE` as `datetime64` with `errors='coerce'`
7. **Extract** `MONTH` from `START_DATE`; map integer months to abbreviated string labels (Jan–Dec)
8. **Engineer** `DAY/NIGHT` — trips starting after 18:00 = `NIGHT RIDE`, before = `DAY RIDE`
9. **Extract** `DAY` — weekday integer from `START_DATE.dt.weekday`; map to Mon–Sun labels
10. **Bin miles** — manually bucket `MILES` into: 0–10, 10–20, 20–30, 30–40, 40–50, Above 50
11. **Visualize** 8 charts covering category distribution, top start/stop locations, monthly trip counts, mileage buckets, day vs. night split, day-of-week counts, and category-by-day breakdown

---

## 📊 EDA Findings

### Final Dataset Shape
**1,151 rows × 9 columns** (after removing 1 duplicate + 4 invalid rows; 3 new columns added: `MONTH`, `DAY/NIGHT`, `DAY`)

### Chart-by-Chart Insights

**1. Trip Category Distribution**
The dataset is heavily dominated by `Business` trips — `Personal` trips account for a very small fraction of total records.

**2. Top 10 Start Locations**
Fort Pierce appears as the dominant origin city, consistent with the driver's home base, followed by several other Florida cities.

**3. Top 10 Stop Locations**
Stop distribution is similar to start locations — most trips are local (same-city), with a handful of longer inter-city trips showing up in the top 10.

**4. Monthly Trip Counts**
Trip volume varies across months, reflecting seasonal patterns in business activity throughout 2016. One `NaN` month value appears due to the null `START_DATE` record left after `errors='coerce'` parsing.

**5. Mileage Bucket Distribution**
The vast majority of trips fall in the **0–10 miles** bracket, confirming that most rides are short, local business trips. Trips over 50 miles are rare but exist (e.g., the 63.7-mile Fort Pierce → West Palm Beach trip visible in the data head).

**6. Day vs. Night Rides**
The cutoff is 18:00 (6 PM). **Day rides dominate**, consistent with business-purpose travel during standard working hours.

**7. Day-of-Week Trip Counts**
Trip frequency is highest on weekdays (Mon–Fri) and drops on weekends, aligning with the business-heavy trip category.

**8. Category × Day of Week**
Business trips are concentrated on weekdays with near-zero weekend activity. Personal trips, while rare overall, are more evenly distributed across the week.

---

## ⚠️ Issues & Notes

### Seaborn Deprecated Positional Arguments (All Barplot/Countplot Cells)

All `sns.barplot()` calls pass `x` and `y` as positional arguments — deprecated since Seaborn 0.12 and will error in 0.13+:

```python
# Current (deprecated):
sns.barplot(month_count.index, month_count)

# Fixed:
sns.barplot(x=month_count.index, y=month_count)

# Same fix applies to all barplot calls in cells 15, 16, 21, 24, 28, 31
# and the countplot call in cell 13:
sns.countplot(df['CATEGORY'])          # deprecated
sns.countplot(x=df['CATEGORY'])        # fixed
```

### Hard-Coded Row Drop (Cell 8)

The four impossible-trip rows are dropped by hard-coded index positions:

```python
df.drop(df.index[[751, 761, 798, 807]], inplace=True)
```

This is fragile — if the DataFrame order ever changes (e.g., sorting or filtering applied earlier), these indices will refer to different rows. A more robust approach:

```python
# Drop rows where trip duration is zero but miles > 0
df['DURATION'] = (df['END_DATE'] - df['START_DATE']).dt.total_seconds()
df = df[~((df['DURATION'] == 0) & (df['MILES'] > 0))]
```

### `PURPOSE` Has 43% Nulls — Not Imputed or Analyzed

503 of 1,151 rows have no trip purpose recorded. The column is carried through but never visualized or imputed. A `value_counts(dropna=False)` plot of `PURPOSE` would be a natural and informative addition to this EDA.

### Day Label Typos in Cell 30

The day-of-week mapping dictionary contains two typos:

```python
# Current:
4: 'Fir',    # should be 'Fri'
3: 'Thus',   # should be 'Thurs'
```

These appear as axis labels on the day-of-week bar charts.

### `check_time()` Function Defined but Never Called (Cell 27)

A `check_time()` function is defined but the actual `DAY/NIGHT` column is computed correctly via the `lambda` on the same cell. The function is dead code and can be removed.

---

## 📂 File Structure

```
project/
│
├── Uber_Drivers_EDA.ipynb             # Main notebook
├── My Uber Drives - 2016.csv          # Trip log dataset
└── README.md
```

---

## 📌 Notes

- This is a **pure EDA notebook** — no predictive model is built. Natural extensions include: predicting trip purpose from location pairs, clustering frequent routes, or time-series analysis of trip frequency by month.
- The mileage binning in cells 22–24 uses a manual dictionary loop — `pd.cut(df['MILES'], bins=[0, 10, 20, 30, 40, 50, float('inf')], labels=[...])` would accomplish the same in one line.
- The `DAY/NIGHT` cutoff of 18:00 is hardcoded. Depending on context, a dawn-to-dusk definition or a 3-way split (morning/afternoon/evening) might yield more nuanced insights.
