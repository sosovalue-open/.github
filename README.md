# SoSoValue API field guide

[Developer home](https://github.com/sosovalue-open) · [Python and MCP examples](https://github.com/sosovalue-open/sosovalue-api-examples) · [简体中文速查](#简体中文速查)

Compare request paths for US stocks, ETF holdings, Bitcoin ETF flows and crypto prices. All examples use GET and the base URL `https://openapi.sosovalue.com/openapi`. Send your private key in the `x-soso-api-key` header. See [authentication and quotas](https://sosovalue.com/developer/docs/guide).

## US stock quotes and financials

| Question | Path and parameters | What to read |
| --- | --- | --- |
| [What are the latest AAPL and NVDA quotes?](https://sosovalue.com/developer/docs/reference/v3-batch-quotes) | `/v3/quotes?refs=AAPL.US,NVDA.US` | Look up each symbol in `data.quotes`. Check warnings when a symbol is absent. |
| [How do I adjust daily closes for splits?](https://sosovalue.com/developer/docs/reference/v3-candles) | `/v3/instruments/AAPL.US/candles?interval=1d&adjust=back&adjust_scope=split&limit=5` | Order by `trade_date` and read `close`. This choice preserves cash dividend gaps. |
| [Which quarterly reports had been disclosed?](https://sosovalue.com/developer/docs/reference/v3-financials) | `/v3/parties/AAPL.US/financials?statement=income&period=quarterly&known_as_of=YYYY-MM-DD` | Replace the date with a covered research date. Compare `known_at` with `fiscal_date`. Later restatements can still affect values. |

Keep `last` separate from `overnight_price`. An earlier overnight quote can be retained. Show its `overnight_price_at` and `overnight_trade_date` together.

## Holdings, flows and prices

| Question | Request | What to read |
| --- | --- | --- |
| [Which stocks does SPY hold?](https://sosovalue.com/developer/docs/reference/v3-holdings) | `/v3/instruments/SPY.US/holdings?limit=5` | `held_symbol`, `weight`, `as_of`. A five-row sample cannot establish historical index membership. |
| [How much flowed into US spot Bitcoin ETFs?](https://sosovalue.com/developer/docs/reference/etf-summary-history) | `/v1/etfs/summary-history?symbol=BTC&country_code=US&limit=5` | `total_net_inflow` in USD across the market. Negative means net outflow. |
| [How much flowed into IBIT alone?](https://sosovalue.com/developer/docs/reference/etf-history) | `/v1/etfs/IBIT/history` | `net_inflow` in USD. The latest row may be null pending settlement. Keep a reported zero. |
| [How can I retrieve a crypto quote?](https://sosovalue.com/developer/docs/reference/currency-market-snapshot) | `/v1/currencies/{currency_id}/market-snapshot` | Resolve the asset in the [currency list](https://sosovalue.com/developer/docs/reference/currency-list) before replacing `{currency_id}`. |

When comparing a fund with its market, match trading dates first. If the latest IBIT flow is missing, choose a common date with both values available. Adding IBIT to a US market total that already includes it would count the fund twice.

## 简体中文速查

[中文开发者指南](profile/README.zh-CN.md) · [接入和限额](https://sosovalue.com/zh/developer/docs/guide) · [Python 与 MCP 示例](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/README.zh-CN.md)

- **美股行情**　[批量报价](https://sosovalue.com/zh/developer/docs/reference/v3-batch-quotes)按传入代码查找，隔夜价格带上对应时间和交易日期。[复权日线](https://sosovalue.com/zh/developer/docs/reference/v3-candles)选择 `adjust=back&adjust_scope=split` 时保留现金分红缺口。
- **财务报表**　[首次披露截止日](https://sosovalue.com/zh/developer/docs/reference/v3-financials)可以排除当时尚未披露的季度。要还原修订前的历史数值，还需要原始版本。
- **ETF 持仓**　[SPY 持仓](https://sosovalue.com/zh/developer/docs/reference/v3-holdings)要同时记录权重和观察日期，不能从当前样本推导历史指数成分。
- **资金流**　比较[比特币 ETF 市场净流入](https://sosovalue.com/zh/developer/docs/reference/etf-summary-history)与 [IBIT 单基金流量](https://sosovalue.com/zh/developer/docs/reference/etf-history)时，先对齐交易日期。待结算的缺失值不能填零。市场合计已包含的单只基金无需再加一次。
- **加密行情**　先查[币种列表](https://sosovalue.com/zh/developer/docs/reference/currency-list)，确认资产 ID 再获取[行情快照](https://sosovalue.com/zh/developer/docs/reference/currency-market-snapshot)。
