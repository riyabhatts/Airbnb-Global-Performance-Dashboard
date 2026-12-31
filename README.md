# Global Airbnb Performance Dashboard

A Power BI dashboard analysing Airbnb listings, hosts, reviews, ratings and trust signals across 10 cities.

## Project summary (STAR)

**Situation:** Airbnb data covering 279,712 listings and over 5.3 million reviews across 10 cities was held in two raw CSV files, making it hard to compare markets, growth, guest satisfaction and host trust.

**Task:** Build an interactive Power BI dashboard showing how listings grew, which cities lead, how guests rate their stays, how often they review and how many hosts are verified.

**Action:**
- Loaded the CSV files and set data types in Power Query.
- Linked reviews to listings on `listing_id`.
- Wrote DAX measures for room-type counts, cumulative share, average ratings and host verification, plus calculated columns for review frequency and month.
- Designed three report pages: Overview, Ratings and Reviews.

**Result:**
- Paris, New York and Sydney hold about 48% of listings.
- Mexico City and Rio de Janeiro rate highest, while Hong Kong and Istanbul rate lowest.
- About 86% of reviewers wrote only one review.
- Over 99% of hosts have a verified identity, a profile photo or both.

## Dataset

| | |
|---|---|
| Listings | 279,712 |
| Hosts | 182,024 |
| Reviews | 5,373,143 |
| Reviewers | 4,450,005 |
| Review period | November 2008 to March 2021 |

**Cities:** Bangkok, Cape Town, Hong Kong, Istanbul, Mexico City, New York, Paris, Rio de Janeiro, Rome, Sydney

The source files are `Listings.csv` and `Reviews.csv`.

## Dashboard

[[Download the Power BI file](airbnb_dashboard.pbix)](https://github.com/riyabhatts/Airbnb-Global-Performance-Dashboard/releases/tag/v1.0)

### 1. Overview
Headline counts (cities, hosts, listings, property types, reviewers) and listings by room type over the years hosts joined.

![Overview](screenshots/overview.png)

### 2. Ratings
Market share by city, Superhost vs non-Superhost listings, average price by room type, and overall and detailed ratings.

![Ratings](screenshots/ratings.png)

### 3. Reviews
Review frequency, monthly seasonality and host trust signals (identity verification and profile photo).

![Reviews](screenshots/reviews.png)

## Highlights of this dashboard
- **Overall / Detailed toggle:** bookmarks on the Ratings page switch between the two rating views.
- **Focused review frequency chart:** a calculated column keeps 1 to 6 reviews and the extreme cases above 85, so both typical behaviour and outliers are visible.
- **Cumulative % lines:** they show how quickly the total builds up across cities and review counts.
- **Trust breakdown:** hosts are split into four groups by identity verification and profile photo.
- **Written insights:** text on the pages explains what the charts show, including a timeline of growth and the COVID-19 decline.

## Key insights
- Paris, New York and Sydney hold about 48% of listings.
- Paris has the most listings and reviews.
- Mexico City and Rio de Janeiro have the highest average overall ratings. Hong Kong and Istanbul have the lowest.
- Cleanliness and value are generally among the lowest detailed scores.
- About 86% of reviewers wrote only one review, and about 99% wrote three or fewer.
- About 67% of hosts have both a verified identity and a profile photo. Over 99% have at least one of the two.
- Counted by the year the host joined, listings peak in 2015.

## Glossary

| Term | Meaning |
|---|---|
| Listing | A property or room offered for booking |
| Host | The person or business offering a listing. One host can have several |
| Reviewer | A guest who wrote at least one review |
| Superhost | An Airbnb status for hosts who meet its performance standards |
| Entire place | The guest gets the whole property |
| Private room | The guest gets their own room and may share other areas |
| Shared room | The guest shares the sleeping space |
| Hotel room | A hotel room listed on Airbnb |
| Property type | A more specific description, such as apartment or house |
| Market share by city | Each city's share of all listings |
| Cumulative % | Running total as a percentage, adding one city or group at a time |
| Average price | Mean listed price. Prices appear to be in local currency |
| Overall rating | Average review score out of 100 |
| Accuracy | How well the listing matched its description (out of 10) |
| Cleanliness | How clean the place was (out of 10) |
| Check-in | How smooth arrival was (out of 10) |
| Communication | How well the host communicated (out of 10) |
| Location | How guests rated the area (out of 10) |
| Value | Value for money (out of 10) |
| Review frequency | How many reviews each reviewer has written |
| Seasonality | How review activity changes by month |
| Identity verified | The host's identity has been confirmed |
| Profile pic | The host has a profile photo |
| Trust signals | Identity verification and profile photo |

## Tools used
Power BI Desktop, Power Query (data loading and type conversion), DAX (measures and calculated columns).

## Data model
`Reviews` joins to `Listings` on `listing_id` (many-to-one). Power BI's automatic date tables support `date` and `host_since`.

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Install [Git LFS](https://git-lfs.com/), then clone this repository.
3. Open `airbnb_dashboard.pbix`.

To refresh the data, change the CSV file paths in Power Query to match your computer.

## Limitations
- Prices are not converted to a common currency, so comparisons across cities, or averages that mix cities, are not reliable.
- Years on the Overview page show when the host joined, not when each listing was created.
- 2021 is a partial year.
- The `Total Review` measure adds up review IDs instead of counting reviews, which affects the seasonality chart. The fix is `COUNTROWS(Reviews)`.

## Disclaimer
This is an independent analysis project and is not affiliated with Airbnb.

## Author
Riya Bhatt *Aspiring Data Analyst*
