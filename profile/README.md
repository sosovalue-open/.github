# SoSoValue for developers

**English** · [简体中文](https://github.com/sosovalue-open/.github/blob/main/profile/README.zh-CN.md) · [SoSoValue Develop](https://sosovalue.com/developer) · [API docs](https://sosovalue.com/developer/docs) · [Get an API key](https://sosovalue.com/developer/console/keys?utm_source=github&utm_medium=referral&utm_campaign=developer_github&utm_content=org_keys_en) · [Plan limits](https://sosovalue.com/developer/pricing)

Explore US stock prices, ETF holdings, Bitcoin ETF flows and crypto markets with the SoSoValue API.

## Official projects

| Repository | Start here |
| --- | --- |
| [**SoSoValue API Examples**](https://github.com/sosovalue-open/sosovalue-api-examples) | [Python quick start](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md) · [Try six examples in Postman](https://www.postman.com/sosovalue-open-919024/sosovalue-market-data-api/collection/61062737-c531bdb7-ef24-423d-a2bf-4c775a6d5585) |
| [**SoSoValue MCP Server**](https://github.com/sosovalue-open/.github/blob/main/mcp/README.md) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sosovalue-open%2Fsosovalue/versions/latest) · [Generate a market report](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.md) |
| [**SoSoValue Developer Skills**](https://github.com/sosovalue-open/sosovalue-developer-skills) | [English setup and examples](https://github.com/sosovalue-open/.github/blob/main/guides/market-data-skills.md) · [Check IBIT settlement](https://github.com/sosovalue-open/.github/blob/main/guides/market-data-skills.md#does-a-missing-ibit-flow-mean-zero) · [Review minute bars](https://github.com/sosovalue-open/.github/blob/main/guides/market-data-skills.md#are-these-minute-bars-ready-for-a-backtest) |

## Try it without an API key

Compare two US stocks and inspect IBIT flows with Python 3.11 or newer. The examples use fictional data and the standard library.

```sh
git clone https://github.com/sosovalue-open/sosovalue-api-examples.git
cd sosovalue-api-examples
python3 stocks-and-etfs/market.py quotes
python3 stocks-and-etfs/market.py ibit
```

The watchlist keeps `NVDA.US` visible when its quote is missing. The IBIT example distinguishes a pending report from a reported flow of zero dollars.

**Could a backtest have seen those earnings?** [Try the Python example](https://github.com/sosovalue-open/.github/blob/main/guides/us-stock-earnings-backtest.md), [preview the results in nbviewer](https://nbviewer.org/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb) or [run the notebook in Colab](https://colab.research.google.com/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb). See why the same four market opens can produce four matches, one match or none.

## Find the right data

| Question | Example and reference |
| --- | --- |
| How do I compare AAPL and NVDA? | [Batch quotes](https://sosovalue.com/developer/docs/reference/v3-batch-quotes) · [Split-adjusted daily prices](https://sosovalue.com/developer/docs/reference/v3-candles) |
| How do I prepare daily bars for a backtest? | [Backtesting.py and Backtrader inputs](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md#how-can-i-load-the-same-daily-prices-into-backtestingpy-and-backtrader) · [Quarterly disclosure dates](https://sosovalue.com/developer/docs/reference/v3-financials) |
| Which stocks does SPY hold? | [ETF holdings, weights and observation dates](https://sosovalue.com/developer/docs/reference/v3-holdings) |
| How do IBIT flows compare with the US market? | [Match fund and market flows by trading day](https://github.com/sosovalue-open/.github/blob/main/guides/bitcoin-etf-flows.md) · [Market totals](https://sosovalue.com/developer/docs/reference/etf-summary-history) · [Fund history](https://sosovalue.com/developer/docs/reference/etf-history) |
| How do I compare US and Hong Kong Bitcoin ETF flows? | [Account for holidays and differences in fund assets](https://github.com/sosovalue-open/.github/blob/main/guides/us-hk-bitcoin-etf-flows.md) with a short Python example. |
| How can I follow BTC, ETH and news? | [Run the local dashboard](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/README.md) with `python3 market-monitor/app.py --demo`, then [open it locally](http://127.0.0.1:8080/). |

[Compare API paths and response fields](https://github.com/sosovalue-open/.github/blob/main/README.md) · [Make your first live request](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md#try-one-live-request)

Keep API keys out of prompts, notebooks and issues. Use fictional or redacted responses for reviews.
