# US electricity prices by state, monthly, 2001 to today

Monthly average retail electricity price, revenue, sales and number of customers for
all 50 states and the District of Columbia, by sector, from January 2001. One CSV file,
straight from the U.S. Energy Information Administration (EIA), refreshed automatically.

Maintained by [KilowattHQ](https://kilowatthq.com), which publishes the same figures as
[state-by-state electricity rate pages](https://kilowatthq.com/electricity-rates).

<!-- status:start -->
- **Data through:** 2026-08
- **Last changed:** 2026-11-04
<!-- status:end -->

## The file

[`data/electricity-prices-by-state-monthly.csv`](data/electricity-prices-by-state-monthly.csv),
about 62,800 rows and 3.3 MB. One row per state, sector and month, sorted by state,
then sector, then month.

| Column | Meaning | Units |
|---|---|---|
| `state` | State name | |
| `state_code` | Two-letter postal code (`DC` for the District of Columbia) | |
| `sector` | `RES` residential, `COM` commercial, `IND` industrial, `ALL` all sectors | |
| `period` | Month, `YYYY-MM` | |
| `price_cents_per_kwh` | Average retail price | cents per kWh |
| `revenue_million_usd` | Revenue from sales to customers | million US dollars |
| `sales_million_kwh` | Electricity sold to customers | million kWh |
| `customers` | Number of customers | count |

## Where it comes from

EIA's API v2, dataset
[`electricity/retail-sales`](https://www.eia.gov/opendata/browser/electricity/retail-sales)
("Electricity Sales to Ultimate Customers", from Forms EIA-826, EIA-861 and EIA-861M).
The values are EIA's own, unchanged. Nothing is estimated, filled in or adjusted.

KilowattHQ reads the API every day. This repository copies the result once a month.
How the site uses the figures is described on its
[methodology page](https://kilowatthq.com/methodology).

## Things worth knowing before you use it

- **The price includes delivery.** EIA's average price is revenue divided by sales, and
  the revenue includes delivery service. It is an all-in average per kWh. Sales taxes
  that are not utility revenue are not in it.
- **`ALL` is more than the three sectors added together.** It also includes sectors
  not listed separately here, such as transportation.
- **`customers` is blank before January 2008** in this file.
- **Five months have a blank `sales` value** because EIA published price and revenue
  without sales for them: Colorado residential 2026-05 and New Mexico residential
  2026-03 to 2026-06. Since price is revenue divided by sales, the missing value can be
  worked out as `revenue_million_usd * 100 / price_cents_per_kwh`.
- **Recent months get revised.** EIA publishes about two months behind and revises
  recent months as utilities file corrected data. The latest few months may change.
- **These are averages for a whole state.** What one household pays depends on its
  utility, its plan and how much it uses.

## Updates

A GitHub Action downloads the file from
[kilowatthq.com/data/all-states.csv](https://kilowatthq.com/data/all-states.csv) on
the 2nd of every month and commits it only if something changed, including revisions
to earlier months. The "Last changed" date above is the date of the most recent change.

Single-state files are on the site too: `https://kilowatthq.com/data/<state>.csv`,
for example [texas.csv](https://kilowatthq.com/data/texas.csv).

## Licence and credit

EIA data is in the public domain. This repository is released under
[CC0 1.0](LICENSE), so you can use it for anything without asking.

If you publish something based on it, a credit is appreciated:
**"Source: U.S. Energy Information Administration, via KilowattHQ"**, with a link to
<https://kilowatthq.com>.

## Contact

Corrections and questions: [kilowatthq.com/contact](https://kilowatthq.com/contact).
