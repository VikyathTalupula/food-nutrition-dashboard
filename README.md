# Food Nutrition & Quality Dashboard: India vs the World

An interactive **Power BI** dashboard that shows how healthy packaged foods are, built on the public
[Open Food Facts](https://world.openfoodfacts.org/data) database. It compares sugar, fat, salt and health grades
across food groups, brands and countries, with a special focus on **India versus the rest of the world**.

This was my **Capstone Project 1** (dashboarding).

## Why
Packaged food is a growing part of the Indian diet, but nutrition labels are hard to compare. Shoppers rarely know
which categories or brands are healthier. This dashboard makes that comparison easy.

## What's inside the report
| Page | What it answers |
|---|---|
| Overview | Headline numbers: total products, share graded Nutri-Score A/B, share ultra-processed |
| Categories | Which food groups carry the most sugar, salt and fat |
| India vs Others | Indian products side by side with the rest of the world |
| Brands | Top brands (20+ products) and how healthy their range is |
| Processing Level | Share of foods by NOVA group (minimally → ultra-processed) |
| Clean Brands | Brands ranked by share of additive-free products, plus common additives and labels |

Plus two tooltip pages (brand and food group) that pop up on hover.

**Interactivity:** filters for country, food group, grade and processing level; cross-filtering between charts;
drill-down from food group to sub-group; and dynamic "takeaway" text on each page written with DAX that updates
with the filters.

## Data model highlights (DAX)
- `% Healthy (A/B)` = share of products with Nutri-Score A or B
- `Ultra-Processed %` = share of products in NOVA group 4
- `Clean Share %` = share of products with zero additives
- Brand measures only show for brands with **20+ products**, so tiny brands don't distort rankings
- Dynamic takeaway measures, e.g. *"Highest average sugar: … at … g per 100 g."*

## Repo layout
```
SpiceRoute_FoodDashboard.pbip          <- open this in Power BI Desktop (final version)
SpiceRoute_FoodDashboard.Report/       <- report pages and visuals (PBIP format)
SpiceRoute_FoodDashboard.SemanticModel/<- data model, columns and DAX measures (TMDL)
docs/                                  <- project proposal, final report and presentation
earlier-version/                       <- first version of the dashboard (6 pages, default theme)
```

## How to open it
1. Install **Power BI Desktop** (with PBIP / developer mode enabled).
2. Download the Open Food Facts CSV export from <https://world.openfoodfacts.org/data>.
3. Open `SpiceRoute_FoodDashboard.pbip`, then update the `FilePath` parameter
   (Transform data → Manage parameters) to point at your downloaded CSV, and refresh.

The data file itself is not included because it is several GB.

## Tools
Power BI Desktop · Power Query · DAX · Open Food Facts (ODbL licence)

## Author
**T S S V Vikyath**
