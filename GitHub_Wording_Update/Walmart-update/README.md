# Walmart: Retail Performance & Working Capital Optimization

How can better demand forecasting improve retail inventory decisions, and what is that worth in cash?

This project analyzes two years of Walmart food sales from four California stores, tests two forecasting methods, and builds a financial model from Walmart's public results.

**Tools:** SQL (DuckDB, DBeaver), Power BI, Excel

**Run it yourself:** [Kaggle notebook](https://www.kaggle.com/code/minwookim040927/walmart-demand-and-safety-stock-in-sql) with the SQL and results

## Key findings

| Question | Finding |
|---|---|
| Where did growth come from? | Average daily sales rose 20% from March 2015 to March 2016. Store CA_2 made up about 79% of the increase. |
| Why did CA_2 grow? | Items it already sold made up about 74% of its increase. New items made up 26%. |
| Which items matter most? | In store CA_3, 40% of items produce 80% of sales. |
| Which forecast is better? | It depends on the item. Moving Average won for 6 of 10 items, but Seasonal Naive had the lower average error (9.2 vs 10.2 units per day). |
| Does the choice matter? | Using the better method for each item cut modeled safety stock from 527 to 449 units, about 15%. |
| What is inventory worth? | One fewer day of inventory equals about $1.47B in one-time cash for Walmart, based on fiscal 2026 cost of sales. |

## Dashboard

### Retail performance
![Retail performance dashboard](dashboard/01_retail_performance.png)

### Supply chain and demand
![Supply chain and demand dashboard](dashboard/02_supply_chain_demand.png)

## Recommendations

1. **Review stocking levels when a store's demand shifts.** CA_2 sales more than doubled within a year. Reorder points based on old averages would have been too low.
2. **Choose the forecast method by item, starting with A items.** No single method was best for every item.
3. **Test lower stock on C items first.** In CA_3, 382 items bring in only 5% of sales. A small pilot would show whether service levels hold.

The full story is in [the 12-slide presentation](presentation/Executive_Recommendations.pptx).

## Method

1. **Prepare data:** load three files, turn 1,941 daily columns into rows, and join dates and weekly prices.
2. **Analyze sales:** compare stores, months, departments, and new versus existing items.
3. **Forecast:** hold out the last 28 days, then compare a 28-day Moving Average with Seasonal Naive.
4. **Set inventory levels:** calculate safety stock and reorder points from forecast error.
5. **Estimate financial impact:** calculate five years of ratios and test scenarios in Excel.

## Limitations

- The M5 data covers 2011 to 2016. The financial model uses fiscal 2021 to 2026. The two are kept separate.
- The data has no inventory, cost, or lead time. The 7-day lead time, 95% service level, and 15% holding cost rate are assumptions.
- A day with zero sales may be a stockout, so sales can understate demand.
- The best method was chosen and measured on the same 28 days, so the 15% result is probably optimistic. It covers 10 items in one store and does not apply to Walmart as a whole.

See [data sources and assumptions](documentation/Data_Sources_and_Assumptions.md) for details.

## Repository

```
sql/               01 preparation, 02 sales analysis, 03 demand and inventory
financial_model/   Excel model with ratios and scenarios
dashboard/         Power BI screenshots
presentation/      12-slide presentation with speaker notes
documentation/     Sources and assumptions
```

## Reproduce it

1. Accept the rules and download the data from [Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data).
2. Put `calendar.csv`, `sell_prices.csv`, and `sales_train_evaluation.csv` in `~/Walmart-Retail-Analytics/data/`.
3. Run the SQL files in order in DuckDB.

The raw data is not included because the competition rules do not allow redistribution.

## About

Independent student project by Minwoo Kim, Schulich School of Business, York University. Not affiliated with or endorsed by Walmart. An AI assistant was used to help write and debug code and to draft documents.
