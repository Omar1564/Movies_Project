# Movies: Data Preprocessing & Analysis

End-to-end cleaning and analysis of a raw movie dataset (7,668 films, 1980–2020), from the untouched Kaggle export to a documented, model-ready dataset and a Power BI dashboard.

**Question:** what actually drives a movie's earnings and its audience rating?

![Movies dashboard](dashboard/Dashboard.jpeg)


## Dataset

- Source: Kaggle movies dataset (`data/raw/movies.csv`), read-only
- 7,668 rows x 15 columns, one row per movie
- Columns: name, rating, genre, year, released, score, votes, director, writer, star, country, budget, gross, company, runtime

## What was wrong with it

| Problem | Evidence |
|---|---|
| Missing values | budget 2,171 missing (28.3%), gross 189, rating 77, plus 8 columns with 1–17 each. 2,473 missing cells total |
| Inconsistent categories | rating mixes "Not Rated" and "Unrated" (same meaning), a legacy "Approved", and TV-PG / TV-14 in a movie file |
| Extreme values | runtime up to 366 min, gross up to ~2.8bn |
| Year conflicts | 1,324 of 7,666 movies (17.3%) have a `year` that differs from the year in `released` |
| Missing release month | 5 movies whose `released` holds only a year and a country |
| High-variety text | name 7,512 distinct, writer 4,535, director 2,949, star 2,814, company 2,385 |
| Duplicates | none: 0 exact, 0 by name + year |

## Pipeline

1. **Audit** — shape, dtypes, nulls, duplicates, category values
2. **Categories** — `rating` mapped to 4 groups (All ages / Teens / Adults / Unrated); labels outside the map fall into Unrated rather than being invented
3. **Missing values** — bias check first: films with a missing budget have a median of 8,500 votes vs 52,000 for the rest, so budget gaps are not random and the rows were deleted rather than filled. `runtime` filled with the median (2 values), text fields filled with "Unknown"
4. **Outliers** — IQR inspected and kept. Every flagged value was a real blockbuster or a real micro-budget film, so removal and capping are compared in the report and neither was applied
5. **Feature engineering** — `release_month`, `profit = gross - budget`, `country_group` (top 5 + Other)
6. **Feature selection** — 8 columns dropped (name, rating, released, director, writer, star, company, country)
7. **Encoding** — one-hot on genre, rating_group, country_group, release_month
8. **Scaling** — StandardScaler on score, votes, budget, gross, runtime, profit
9. **EDA and insights** — 4 charts plus a written finding for each
10. **Save** — model-ready CSV plus a dashboard copy in original units

**7,668 rows x 15 columns -> 5,434 rows x 44 columns. 2,473 missing cells -> 0. 0 duplicates.**

Row accounting: 7,668 - 2,171 (missing budget) - 61 (missing gross, score, votes) - 2 (release month unknown) = 5,434.

## Key findings

- **Biography is the highest-rated genre** (7.08 across 312 films), Horror the lowest (5.83 across 254).
- **Budget and gross correlate strongly (r = 0.74)** but the spread is wide: a big budget raises expected earnings without guaranteeing them.
- **Votes track gross (r = 0.61) far more than score does (r = 0.22).** Audience size matters more to revenue than critical quality.
- **June has the highest median profit** (40.6M), then July (31.1M) and December (30.0M); September and October are weakest (~4M). May's high mean (118.4M) comes from a handful of franchise releases, not from the month.
- **Budget and score barely correlate (r = 0.07).** Expensive films are not better rated.

Correlation shows association, not cause. `profit` is excluded from the correlation matrix because it is derived from gross and budget.

## Dashboard

Power BI, one page, filterable by year, country, director, writer, star and rating group.

- 5,430 films, average score 6.39, estimated return on budget 186.62%, estimated profit $364.58bn, total gross $559.93bn
- Top 10 films by profit, profit by genre, gross by year, top-rated films

Open `dashboard/Movie_Sector_Model.pbip` in Power BI Desktop.

## Repository layout

```
data/raw/            original file, never edited
data/processed/      movies_processed.csv (model-ready, scaled)
                     dashboard_data.csv (original units, for Power BI)
notebooks/           analysis.ipynb, runs top to bottom
reports/             client_brief.pdf, client_proposal.pdf, complete_work_report.pdf
dashboard/           Power BI project (.pbip) and a dashboard screenshot
```

## Tools

Python (pandas, NumPy, Matplotlib, seaborn), Jupyter, Power BI (Power Query, DAX).

## Notes

- `movies_processed.csv` is scaled, so values are centred around 0. Use `dashboard_data.csv` for anything a human reads.
- Charts use `df` after cleaning, so they reflect the 5,434 cleaned rows.

