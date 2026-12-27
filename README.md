# Canadian Grocery: Reading Past the Profit Headlines

Loblaw's net income rose 24% in its latest fiscal year. Metro's fell 13% and Empire's fell 72%. How much of that is one-time, and how healthy is each business underneath?

This project compares five years of financials for the three companies, adjusts for one-time events, and builds a three-year scenario model.

**Tools:** Excel, PowerPoint

## Key findings

| Company | Headline | What distorted it | Underneath |
|---|---|---|---|
| Loblaw | Net income up 24% | Ending of acquisition amortization, and a 53rd week | Operating margin up 0.3 points, not 0.9. Still the strongest of the three. |
| Metro | Net income down 13% | Labour conflict, about $132M by the company's estimate | Operating margin flat at 6.7% |
| Empire | Net income down 72% | Online grocery charge, $549M after tax | Net margin 2.3%, against 2.2% the year before |

![Adjusted view of the three companies](images/01_adjusted_view.png)

### Loblaw's margin gain is mostly accounting
![Loblaw operating margin before and after adjusting](images/02_loblaw_margin.png)

### Metro has the most upside, but about half is recovery
![Three-year scenarios](images/03_scenarios.png)

The full story is in [the 12-slide presentation](presentation/Canadian_Grocery_Analysis.pptx).

## Method

1. **Collect:** five fiscal years of income statement, balance sheet and cash flow figures per company.
2. **Check:** compare the latest two years of key figures with company reports.
3. **Compare:** calculate growth, margins, days of inventory, free cash flow margin and return on invested capital.
4. **Adjust:** separate one-time items and changes in accounting from the underlying business.
5. **Forecast:** estimate operating income in three years under downside, base and upside cases.

## Limitations

- Fiscal years end at different times, so the companies are not compared over the same months.
- Operating income is a standardized figure from a data provider. It differs from what each company reports.
- The cost of Metro's labour conflict is the company's own estimate.
- Loblaw's figures before fiscal 2024 include PC Financial, so its longer trend is not fully comparable.
- Growth and margin figures are assumptions. The scenarios are not predictions.

See [sources and assumptions](documentation/Sources_and_Assumptions.md) for details.

## Repository

```
financial_model/   Excel model: Data, Ratios, Adjusted, Forecast, Notes
presentation/      12-slide presentation with speaker notes
images/            Slides shown in this README
documentation/     Sources and assumptions
```

## About

Independent student project by Minwoo Kim, Schulich School of Business, York University. Not affiliated with the companies, and not investment advice. An AI assistant was used to help collect data, check figures and draft documents.
