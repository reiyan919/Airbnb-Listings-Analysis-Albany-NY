# Airbnb Listings Analysis — Albany, NY

An interactive Tableau dashboard analyzing Airbnb listing prices, availability, and geographic distribution in Albany, NY — built from raw data through to a finished, published dashboard.

**[View the live dashboard on Tableau Public →](#)** *([add your published link here](https://public.tableau.com/views/AirbnbListingsAnalysisAlbanyNY/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))*


---

## Project Overview

Airbnb hosts and platform analysts both care about the same question: **where are listings concentrated, what drives their price, and how available are they throughout the year?**

Using Inside Airbnb's public dataset for Albany, NY, I cleaned and explored the data in Python, validated five findings with real numbers, then built a Tableau dashboard — including a geospatial map, a new skill added specifically for this project.

## Key Findings

| Question | Finding |
|---|---|
| Room type vs. listing count | Entire home/apt makes up the majority of listings (297) vs. Private room (134) and a single Shared room listing |
| Does room type affect price? | Yes. Entire home/apt averages ~$195 vs. ~$91 for Private room — roughly double |
| Which neighbourhood has the most listings? | Sixth Ward has by far the most listings (106), but its average price (~$170) is mid-range — high supply doesn't mean high price |
| Does availability vary by neighbourhood/room type? | Yes. Entire home/apt is available ~265 days/year vs. ~223 for Private room. Eleventh Ward has both the highest availability (334 days) and the lowest average price (~$97) — a sign of lower demand, not a booked-out business |
| Does price relate to number of reviews? | Very weak relationship (Pearson r = 0.062, Spearman r = 0.288) — price has little effect on how many reviews a listing accumulates |

**Takeaway:** Entire home/apt listings dominate this market in both volume and price. Listing count and price are not linked — a neighbourhood can have the most listings without being the most expensive. High availability often signals low demand rather than host activity.

## Process

1. **Data understanding** — loaded and cleaned 484 listings/19 fields, dropped two 100%-empty columns, handled nulls appropriately (zero-filled review counts for unreviewed listings, dropped rows missing price), noted and handled a right-skewed price distribution
2. **Exploratory analysis (Python)** — tested five questions with grouped statistics and correlation coefficients (Pearson and Spearman) before touching Tableau
3. **Dashboard build (Tableau)** — KPI cards, a room-type price/count comparison, a neighbourhood panel, an availability breakdown by room type, and a geospatial map colored by price
4. **Results write-up** — summarized findings in a PDF insights report

## Tools Used

- **Python** (pandas, matplotlib, seaborn, numpy) — data cleaning, exploratory analysis, correlation testing
- **Tableau** — interactive dashboard with geospatial mapping
- **Jupyter Notebook** — analysis workflow

## Files in This Repo

- `Airbnb.ipynb` — full Python data cleaning and EDA notebook
- `Airbnb_Albany_Insights.pdf` — Stage 1–2 findings summary
- `listings.csv` — source data (Inside Airbnb, Albany)
- `[dashboard link]` — Tableau Public dashboard

## Dataset

[Inside Airbnb — Albany, NY listings](https://insideairbnb.com/get-the-data/) (summary `listings.csv`)

---
