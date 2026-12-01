# Eniac: Do the discounts pay off?

**Fewer discounts, more revenue.** A Python/pandas analysis of 44,774 orders, presented to Eniac's board on 1 Dec 2026.

## The business question

Eniac is an online retailer of Apple products and accessories. It discounts almost everything, all the time. Management wants to know whether that strategy brings in more revenue or just gives money away.

![Bigger discounts didn't bring more money. Big events and growth did.](images/discounts_vs_revenue.png)

*Each circle is one month: higher means more revenue, bigger means more items sold. The biggest months (Black Friday, Christmas) ran normal discounts. Comparing the same month a year apart, smaller discounts earned more.*

## The answer

Discounts are not what drives Eniac's sales. **Big events and business growth are.**

- **Discounting is the default, not a campaign.** 95.8% of product sales were below list price, on average 21.6% off.
- **Big events sell at normal prices.** Black Friday 2017 was the biggest day of the year (€708K) with a normal discount (21.9%). Only its 10 best-sellers were cheaper than usual.
- **Smaller discounts sold just as much.** January 2018 had a smaller discount than January 2017 (21.7% vs 25.7%), sold the same number of items (7,288 vs 7,176), and earned **57% more revenue**.
- **Growth, not discounts.** February 2018 had almost the same discount as February 2017, and still earned **72% more**.
- **Last-minute discounts didn't help.** In the last days before Christmas the discount almost doubled (16.5% to 29.1%), but sales per day stayed the same (187 vs 181).

**Recommendation:** keep targeted deals during big events, and cut the always-on discounts. Eniac gave away about €2.5M in discounts in 14 months. Cutting that by just 10% means about €250K more revenue, if sales stay the same. First step: lower discounts in a few categories for 2 months, and compare their sales with the rest.

📊 Full presentation: [PDF](presentation/Eniac_Findings.pdf) · [PowerPoint](presentation/Eniac_Findings.pptx)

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
| [04 · Discount analysis](notebooks/04_discount_analysis.ipynb) | Discount depth and reach, seasons and events, product categories, revenue over time |

## Data quality: what had to be fixed

From 226,909 raw orders to 44,774 that could be trusted:

| Step | Orders left |
|---|---|
| All orders | 226,909 |
| Completed orders only | 46,605 |
| Orders that have products | 46,560 |
| Every product and price is known | 44,865 |
| Order total matches its products (within €20) | 44,774 |

The main issues:

- **Broken prices:** 36,169 orderline prices (12%) had a thousands separator that turned €1,137.99 into `1.137.99`. All were high-value sales, so leaving them out would have biased the results. They were fixed, not dropped.
- **Duplicates:** 8,746 duplicate product rows removed (45% of the catalogue).
- **Unfixable prices:** products with corrupted or missing list prices were removed, because no discount can be calculated without a list price. This cost 3.3% of revenue.
- **Orphan orders:** 45 orders marked "Completed" had no products at all, which looks like a pipeline error. They were removed.
- **Shipping hidden in totals:** 93% of the gaps between order totals and product totals are exactly €0, €3.99, €4.99 or €6.99, which matches shipping fees. 91 orders more than €20 off were removed.
- **Anomalies flagged, not hidden:** a cluster of 94%-off power bank sales on 15 to 17 February 2018 (a clearance of old stock) overlaps with orders where customers appear to have paid double. This is worth checking with the data team.

## Two ways to measure a discount

- **21.6%** is the average discount per sale. It answers: *how big is a typical discount?*
- **14.4%** is the discount in euros (total discount / total list value). It answers: *how much money is given away?* It's lower because the deepest % cuts sit on cheap accessories.

## Limitations

- **List price is a snapshot.** The catalogue shows one price per product, taken at the end of the data. Part of the "discount" may be normal shop pricing.
- **Patterns, not proof.** About 14 months of data. The 2-month test would confirm the effect.
- **Revenue, not profit.** There are no purchase costs, so the effect on profit can't be measured.
- **Product mix.** 14% of products couldn't be put into a category.

## Tools

Python (pandas, NumPy, matplotlib, seaborn), Jupyter notebooks in VS Code.

To run it yourself: put the four CSV files in `data/`, run `pip install -r requirements.txt`, and run the notebooks in order.

## Author

**Samer Odeh**, management consultant and data analyst, Berlin · [LinkedIn](https://www.linkedin.com/in/samer-odehh/)
