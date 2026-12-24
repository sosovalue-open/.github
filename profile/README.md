# SoSoValue for developers

**English** · [简体中文](https://github.com/sosovalue-open/.github/blob/main/profile/README.zh-CN.md)

Use the SoSoValue API to look up US stocks, check ETF holdings and follow crypto markets. Start with a [Python example](https://github.com/sosovalue-open/sosovalue-api-examples) or connect an AI client through [MCP](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.md).

[API documentation](https://sosovalue.com/developer/docs) · [Get an API key](https://sosovalue.com/developer/console/keys?utm_source=github&utm_medium=referral&utm_campaign=developer_github&utm_content=org_keys_en) · [Plan limits](https://sosovalue.com/developer/pricing)

## Choose a question

| What do you want to build? | Where to start |
| --- | --- |
| Compare AAPL and NVDA quotes in a watchlist | [Batch stock quotes](https://sosovalue.com/developer/docs/reference/v3-batch-quotes) · [Adjusted daily prices](https://sosovalue.com/developer/docs/reference/v3-candles) |
| Check which earnings reports were available on a given date | [Quarterly financial statements](https://sosovalue.com/developer/docs/reference/v3-financials) |
| Look up SPY holdings, weights and the observation date | [ETF holdings](https://sosovalue.com/developer/docs/reference/v3-holdings) |
| Compare US spot Bitcoin ETF flows with IBIT | [Market totals](https://sosovalue.com/developer/docs/reference/etf-summary-history) · [Individual fund history](https://sosovalue.com/developer/docs/reference/etf-history) |
| Track BTC and ETH prices alongside market news | [Run the local dashboard](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/README.md) |

[Compare request paths and response fields](https://github.com/sosovalue-open/.github/blob/main/README.md)

## Try it without an API key

Run the market monitor with Python 3.11 or newer. The demo uses fictional data and needs no additional packages.

```sh
git clone https://github.com/sosovalue-open/sosovalue-api-examples.git
cd sosovalue-api-examples
python3 market-monitor/app.py --demo
```

Open [the dashboard](http://127.0.0.1:8080/) on your machine. The last ETF flow is missing, so the dashboard shows a dash for the total. A missing report and a reported zero have different meanings.

## Review an integration

[SoSoValue Developer Skills](https://github.com/sosovalue-open/sosovalue-developer-skills) includes an [offline API review](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/sosovalue-api/SKILL.md) and a [market data quality check](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/market-data-quality/SKILL.md). Use fictional or redacted samples. Keep keys out of prompts, notebooks and issues.
