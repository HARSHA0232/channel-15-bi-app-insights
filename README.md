# App Insights Unlocked — Google Play Store Analytics

Power BI project analysing the Google Play Store dataset from Kaggle
([lava18/google-play-store-apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps)).
The goal was to understand what makes an app successful: ratings, installs,
price, size, category, updates and review sentiment.

## Dashboard

Open `dashboard/Channel_15_BI_App_Insights_Unlocked.pbix` in Power BI Desktop.
Data is embedded, so it opens without any setup. It has 5 pages:

1. **Executive Overview** — KPI cards, installs by category, free vs paid, rating bands, slicers
2. **Category and Genre** — genres with 1M+ install apps, average size by category, category summary
3. **Pricing and Size** — average rating by price band and size band, free vs paid reviews
4. **Engagement and Updates** — rating by installs band, updates by year, top 20 apps by reviews
5. **Review Sentiment** — sentiment split, positive % by rating band, praise/complaint themes

To refresh from the CSVs, update the file path in
Transform data → Data source settings to point to the `data/` folder
on your system.

## Screenshots

![Executive Overview](screenshots/01_executive_overview.jpg)
![Category and Genre](screenshots/02_category_and_genre.jpg)
![Pricing and Size](screenshots/03_pricing_and_size.jpg)
![Engagement and Updates](screenshots/04_engagement_and_updates.jpg)
![Review Sentiment](screenshots/05_review_sentiment.jpg)

## Data cleaning

Raw file had 10,841 rows. After cleaning: **9,659 unique apps**.

- Removed 1 corrupt row where a missing field had shifted all values
  (Category = "1.9", Rating = 19)
- Removed exact duplicates, then duplicate app listings keeping the row with
  the most reviews
- `Installs` "10,000+" → 10000 (this is a lower bound, not the exact count)
- `Price` "$4.99" → 4.99, `Size` "19M" → 19 MB, "Varies with device" → blank
- Missing ratings (1,463 apps) kept blank so they don't pull averages down
- Added bins for installs, size, price and rating, plus primary genre

## Key findings

- Average rating is **4.17** (median 4.3); 76.7% of rated apps are 4.0+
- **92.2% of apps are free**; free apps get far more reviews than paid apps
- Installs and rating are almost unrelated (correlation ≈ 0.04) — popular
  does not mean loved
- Higher price does not mean higher rating; the cheapest paid band rates best
- Rating dips for mid-size apps (1K–100K installs) and rises again at scale
- Review sentiment: 64.1% positive. Main complaints are crashes, ads and
  paywalls; users praise apps that are simple and easy to use

## Files

| Path | What it is |
|---|---|
| `dashboard/` | Power BI report (.pbix), data embedded |
| `data/apps_cleaned.csv` | Cleaned app data (9,659 rows) |
| `data/reviews_cleaned.csv` | Review sentiment data (37,432 rows) |
| `dax/measures.txt` | DAX measures used in the report |
| `docs/` | Case study, solution guide answering all 25 project questions, summary tables, charts |
| `screenshots/` | Dashboard page screenshots |

## Limitations

- Dataset is a snapshot from August 2018, so it does not reflect today's store
- Installs are bucketed lower bounds, so totals are minimums
- Each app has only one "Last Updated" date, so update frequency between
  releases cannot be calculated from this data
