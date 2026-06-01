# London Housing Data Analysis

A Python-based exploratory data analysis (EDA) of the London housing market from **1995 to 2020**, covering average house prices, houses sold, and crime statistics across all London boroughs and regions of England.

---

## Dataset Overview

| Feature | Detail |
|---|---|
| Source | Kaggle — London Housing Dataset |
| Format | CSV |
| Rows | 13,549 |
| Period | January 1995 – January 2020 |
| Granularity | Monthly, per area |

### Columns

| Column | Type | Description |
|---|---|---|
| `date` | datetime | Month-year of record |
| `area` | string | London borough or England region |
| `average_price` | int | Monthly average house price (£) |
| `code` | string | Area ONS code |
| `houses_sold` | float | Number of houses sold that month |
| `no_of_crimes` | float | Number of crimes recorded that month |

---

## Analysis Tasks Covered

### Data Quality
- **Null value audit** — 94 missing in `houses_sold`, 6,110 missing in `no_of_crimes`
- **Missing value heatmap** using Seaborn

### Feature Engineering
- Convert `date` column from string → `datetime64`
- Extract `year` and `month` as new columns
- Drop engineered columns after use

### Exploratory Questions Answered
| Question | Finding |
|---|---|
| Records where `no_of_crimes == 0` | 104 records (City of London, 2001–2010) |
| Max/Min/Mean average price per year (England) | Ranged from £53,096 (1995) to £250,410 (2019) |
| Min crimes per area | Westminster highest floor (3,504), City of London lowest (0) |
| Areas with `average_price < 100,000` | North East leads (112 records), City of London lowest (11 records) |

---

## Key Insights

- **Price growth**: England average price grew ~370% from 1995 (£53k) to 2019 (£250k)
- **Crime floor**: Westminster has the highest minimum crime count (3,504/month) among London boroughs
- **Affordable zones**: Northern England regions (North East, North West, Yorkshire) dominate sub-£100k records
- **Data gaps**: Crime data absent for regional aggregates (England, Inner/Outer London, etc.)
- **Zero-crime anomaly**: City of London recorded 0 crimes for 104 months — likely a reporting artifact

---

## Project Structure

```
London-House-DA/
├── Housing+Data.csv                  # Raw dataset (13,549 rows)
└── Project+5+-+Source+Code.ipynb     # Full analysis notebook
```

---

## Installation

```bash
git clone https://github.com/aminuambursa/London-House-DA.git
cd London-House-DA
pip install pandas numpy matplotlib seaborn jupyter
```

---

## Usage

```bash
jupyter notebook "Project+5+-+Source+Code.ipynb"
```

> Update the CSV path in cell 2 to point to `Housing+Data.csv` in your local directory.

---

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, manipulation, groupby analysis |
| `numpy` | Numerical operations |
| `matplotlib` | Plotting base |
| `seaborn` | Null-value heatmap visualization |

---

## Sample Output — Average Price Growth (England)

```
year
1995     53,322
2000     80,814
2005    163,570
2010    177,472
2015    211,174
2019    247,101
2020    247,355
```

---

## By Aminu Ambursa

Portfolio project — part of the **15 Python Data Science Real-World Hands-on Projects** series.

Connect: [GitHub](https://github.com/aminuambursa)
