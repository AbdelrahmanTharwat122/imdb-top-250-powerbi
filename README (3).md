# IMDb Top 250 Movies, Power BI

A Power BI report on the IMDb Top 250: how the films spread across the decades, and how the ratings behave inside one decade once you select it.

**The whole list, nothing selected.** All 250 films, average rating 8.31, range 8.00 to 9.30.

![IMDb Top 250, all 250 films](imdb-all-250.png)

**The 1980s selected.** Clicking the 1980s bar filters the page to that decade: 27 films, average rating 8.28, range 8.10 to 8.70. Same page, different filter context, which is the point of the report.

![IMDb Top 250, 1980s selected](imdb-1980s.png)

## What is in this repo

- `IMDb Top 250 Movies...pbix`: the report and the data model (open with Power BI Desktop)
- `IMDb Top 250 Movies...mp4`: a short walkthrough of the report for anyone who does not have Power BI Desktop
- `imdb-all-250.png` and `imdb-1980s.png`: the two states above

## The data

One table with `Rank`, `Title`, `Year`, `Rating` and `Decade`, covering all 250 films.

## Measures

| Measure | What it reports |
| --- | --- |
| Movies | Count of films in the current filter context |
| AVG Rating | Average rating across those films |
| MIN Rating | Lowest rating in the set |
| MAX Rating | Highest rating in the set |

All four respond to the selection on the chart, which is what makes the page useful: click a decade and the cards describe that decade.

## The report page

- Four cards: Movies, AVG Rating, MIN Rating, MAX Rating
- Column chart: films per decade, 1920s to 2020s, with the selected decade highlighted
- Table: rank, title, year, decade and rating, sorted by rank

## What the numbers say

- The 250 films run from the 1920s to the 2020s, with an average rating of 8.31
- The 2000s is the most represented decade with 48 films, then the 2010s (44) and the 1990s (41)
- The 1980s holds 27 films, averaging 8.28 in a tight 8.10 to 8.70 range, so the decade is consistent rather than carried by one or two films
- The 2020s is the thinnest decade so far, with 10 films and an average of 8.46

## What I would add next

- A rating-versus-year scatter, to show whether older films really score higher
- Votes and gross as extra fields, to separate critical standing from popularity
- A date table, so the decade grouping comes from the model instead of a column

## How to open it

Download the `.pbix` and open it in Power BI Desktop, or watch the `.mp4` for the walkthrough.
