# Airbnb NYC Listings Analysis (SQL + Excel)

An Excel dashboard of New York City Airbnb listings, with the data cleaned in SQL. Manhattan leads in listings and revenue, entire homes and apartments bring in most of the revenue, and 10 to 15 hosts own a large share of all listings.

![Dashboard preview](Dashboard/dashboard_screenshot.png)

## Key insights

- **Neighbourhoods:** Manhattan has the most listings and revenue. Staten Island and the Bronx have the fewest of both.
- **Room types:** entire homes and apartments account for most of the revenue, and hotel rooms the least.
- **Hosts:** listings are concentrated, with 10 to 15 hosts holding the bulk of them.

## What's in the dashboard

- Bar charts of the top 10 hosts by listings, revenue by neighbourhood group, average price by room type and neighbourhood group, average price by neighbourhood group, and average reviews per month by room type
- A room type slicer (entire home, hotel room, private room, shared room)
- Supporting pivot tables (hidden by default, and can be unhidden)

## Open it

[Download the Excel dashboard (.xlsx)](https://drive.google.com/uc?export=download&id=1Aty7fwDZFfmVbQrPipacP8jyXS0JEche). It opens on the dashboard sheet.

## Files

```
SQL/
  cleaning airbnb dataset.sql              Cleaning the raw listings
  airbnb analysis queries.sql              Analysis queries
  Exporting tables into excel queries.sql  Tables exported to Excel for the dashboard
Dashboard/
  dashboard_screenshot.png
```

## Data and tools

- **Data:** [New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) on Kaggle (neighbourhood group, room type, price, reviews per month, availability, revenue)
- **Tools:** SQL for cleaning and analysis, Excel for pivot tables and the dashboard
