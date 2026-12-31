# Market Data Fact-Checker: demo

Sample repo for [RyMB-007/market-data-fact-checker](https://github.com/RyMB-007/market-data-fact-checker).

`data/prices.csv` holds one year of daily prices for four made-up stocks. Every pull
request that changes a dataset is checked by `.github/workflows/market-data.yml`.

See the open pull request for an example: a "vendor refresh" that contains a flash crash,
an unadjusted 2-for-1 split, a missing dividend adjustment, a seven-day outage, a swapped
high and low, and a month of dates in another format. The check blocks it.
