# SoSoValue API field guide

[SoSoValue Develop](https://sosovalue.com/developer) · [Python and MCP examples](https://github.com/sosovalue-open/sosovalue-api-examples) · [简体中文速查](#简体中文速查)

Compare request paths for US stocks, ETF holdings, Bitcoin ETF flows and crypto prices. All examples use GET and the base URL `https://openapi.sosovalue.com/openapi`. Send your API key in the `x-soso-api-key` header. See [authentication and quotas](https://sosovalue.com/developer/docs/guide).

## Connect through MCP

Add the hosted [SoSoValue MCP server](mcp/README.md) to an OAuth-capable client. Its [official registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sosovalue-open%2Fsosovalue/versions/latest) lists the Streamable HTTP endpoint. The [market brief tutorial](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.md) includes a prompt for comparing BTC and ETH and checking ETF flows.

## Run an example

| Question | Try it |
| --- | --- |
| How do I handle a missing quote in a watchlist? | [Run the Python examples offline](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md) or [import the Postman collection](https://github.com/sosovalue-open/.github/blob/main/postman/README.md) for live requests. |
| Which quarterly results could a stock backtest have used? | [Test a US earnings screen](guides/us-stock-earnings-backtest.md) or [run the notebook in Colab](https://colab.research.google.com/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb). Compare period ends, disclosure dates and revisions. |
| Do Backtesting.py and Backtrader load the same OHLCV data? | [Check both engines](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md#how-can-i-load-the-same-daily-prices-into-backtestingpy-and-backtrader) on the same finalized daily bars. |
| How do I compare IBIT with US Bitcoin ETF flows? | [Join market and fund data by trading date](guides/bitcoin-etf-flows.md) and preserve a reported zero. |
| Which market had the larger inflow relative to its size? | [Compare US and Hong Kong spot Bitcoin ETFs](guides/us-hk-bitcoin-etf-flows.md) using each market's own trading calendar. |

[Check IBIT settlement and minute bars with Agent Skills](guides/market-data-skills.md) · [Explore six examples on the Postman API Network](https://www.postman.com/sosovalue-open-919024/sosovalue-market-data-api/overview)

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

从 [Python 和 Postman 教程](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.zh-CN.md)开始，或直接运行[财报披露实验](https://colab.research.google.com/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb)。比较资金流时，先看[怎样按交易日对齐 IBIT 与市场数据](guides/bitcoin-etf-flows.md#中文指南)。

- **美股行情**　[批量报价](https://sosovalue.com/zh/developer/docs/reference/v3-batch-quotes)按传入代码查找，隔夜价格带上对应时间和交易日期。[复权日线](https://sosovalue.com/zh/developer/docs/reference/v3-candles)选择 `adjust=back&adjust_scope=split` 时保留现金分红缺口。
- **财务报表**　[首次披露截止日](https://sosovalue.com/zh/developer/docs/reference/v3-financials)可以排除当时尚未披露的季度。要还原修订前的历史数值，还需要原始版本。
- **ETF 持仓**　[SPY 持仓](https://sosovalue.com/zh/developer/docs/reference/v3-holdings)要同时记录权重和观察日期，不能从当前样本推导历史指数成分。
- **资金流**　比较[比特币 ETF 市场净流入](https://sosovalue.com/zh/developer/docs/reference/etf-summary-history)与 [IBIT 单基金流量](https://sosovalue.com/zh/developer/docs/reference/etf-history)时，先对齐交易日期。待结算的缺失值不能填零。市场合计已包含的单只基金无需再加一次。
- **加密行情**　先查[币种列表](https://sosovalue.com/zh/developer/docs/reference/currency-list)，确认资产 ID 再获取[行情快照](https://sosovalue.com/zh/developer/docs/reference/currency-market-snapshot)。
