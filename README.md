# Eniac: Do the discounts pay off?

> 🚧 **Status: in progress.** Data cleaning and validation are complete, and the core discount analysis is done. Final recommendations will be presented on 1 Dec 2026.

## The business question

Eniac is an online retailer of Apple products and accessories. It discounts almost everything, all the time. Management wants to know whether that strategy brings in more revenue or just gives away margin.

![Deep discounts don't sell more, they just sell cheaper](images/discount_vs_revenue.png)

*Each bubble is one month. The biggest months ran normal discounts, while the deepest-discount months brought in the least per unit sold. January 2018 sold the same volume as January 2017 with 4 points less discount, and earned €85 more per unit.*

## The data

Sales data from January 2017 to March 2018, from a case study in the WBS Coding School Data Analytics bootcamp. Four tables:

| Table | Content | Rows after cleaning |
|---|---|---|
| orders | one row per order, with total paid and status | 44,774 |
| orderlines | one row per product in an order, with the price paid | 58,946 |
| products | catalogue with list prices | 9,992 |
| brands | brand codes and names | |

The raw data isn't included in this repository.

## Approach

| Notebook | What it does |
|---|---|
| [01 · Initial exploration](notebooks/01_initial_exploration.ipynb) | First look at all four tables: types, missing values, obvious problems |
| [02 · Cleaning](notebooks/02_cleaning.ipynb) | Fixes broken prices and types, removes duplicates. Every decision documented with row counts |
| [03 · Data quality](notebooks/03_data_quality.ipynb) | Cross-checks the tables against each other and removes records that would distort the analysis |
| [04 · Discount analysis](notebooks/04_discount_analysis.ipynb) | Measures discount depth and reach, and compares it with revenue over time |

## Data quality: what had to be fixed

The raw data wasn't usable as-is. The main issues:

- **Broken prices:** 36,169 orderline prices (12%) had a thousands separator that turned €1,137.99 into `1.137.99`. All were high-value sales, so leaving them out would have biased the results. They were fixed, not dropped.
- **Duplicates:** 8,746 exact duplicate product rows removed.
- **Unfixable prices:** 587 products (5.5%) had corrupted or missing list prices. They were removed, because no discount can be calculated without a list price. This cost 2.8% of sales lines and 3.3% of revenue.
- **Orphan orders:** 45 orders marked "Completed" had no products at all, which looks like a pipeline error. They were removed.
- **Anomalies flagged, not hidden:** a cluster of 94%-off power bank sales on 15–17 February 2018 overlaps with orders where customers appear to have paid double. This is worth checking with the data team.

## Findings so far

- **Discounting is the default, not a campaign.** 96% of sales lines were sold below list price, and 97.7% of products were discounted at least once.
- **The real discount is smaller than it looks.** The simple average discount is about 21%. Weighted by product value, Eniac gives away **14.4%** of list value, because the deepest discounts sit on cheap accessories.
- **Deeper discounts don't bring bigger sales.** The months with the deepest discounts (January and July 2017, about 25.5%) had the lowest revenue per unit sold. The two biggest months, November and December 2017, ran normal discount levels.
- **Less discount, same volume.** January 2018 sold as many units as January 2017 (7,288 vs. 7,176) with about 4 points less discount, and earned €85 more per unit.
- **Black Friday is about demand, not depth.** November 2017 brought in €2.85M, and 24 November alone €708K. Yet Black Friday week was only about 4 percentage points deeper than the rest of November.

## Next steps

- Discount depth by product category and brand
- Whether discounted customers come back for repeat purchases
- Final recommendations for Eniac's discount strategy

## Tools

Python (pandas, matplotlib, seaborn), Jupyter notebooks in VS Code.

To run it yourself: put the four CSV files in `data/`, run `pip install -r requirements.txt`, and run the notebooks in order.
