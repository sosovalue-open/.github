# Bitcoin ETF flows in Python: IBIT and the US market

[Developer home](https://github.com/sosovalue-open) · [API field guide](../README.md) · [中文指南](#中文指南)

**Which trading day can I report?** Pick the latest date for which both the US spot Bitcoin ETF market and IBIT have a published daily net flow. A missing amount can mean settlement is pending. A reported zero is a valid observation. The market total already includes IBIT.

## Choose the two series

Use GET with the base URL `https://openapi.sosovalue.com/openapi` and the [authentication header](https://sosovalue.com/developer/docs/guide). Both daily flows are in USD.

| Series | Request path | Field in each row |
| --- | --- | --- |
| [US spot Bitcoin ETF market](https://sosovalue.com/developer/docs/reference/etf-summary-history) | `/v1/etfs/summary-history?symbol=BTC&country_code=US&limit=5` | `total_net_inflow` |
| [IBIT](https://sosovalue.com/developer/docs/reference/etf-history) | `/v1/etfs/IBIT/history` | `net_inflow` |

For holdings such as the stocks in SPY, use [ETF holdings](https://sosovalue.com/developer/docs/reference/v3-holdings). A daily ETF flow measures money moving into or out of a fund. It does not tell you which securities the fund owns.

## Run the comparison

Paste the following into a Python 3.11+ notebook cell or save it as `compare.py` and run `python3 compare.py`. All figures are fictional. The inputs have different row orders to show why the trading date matters.

```python
from datetime import date

def published(rows, field):
    by_day = {}
    for row in rows:
        day = date.fromisoformat(row["date"])
        if day in by_day:
            raise ValueError(f"Duplicate trading date: {day}")
        by_day[day] = row[field]
    return {day: value for day, value in by_day.items() if value is not None}

def compare(market_rows, fund_rows):
    market = published(market_rows, "total_net_inflow")
    fund = published(fund_rows, "net_inflow")
    day = max(market.keys() & fund.keys(), default=None)
    if day is None:
        return "No common published date in this window"
    return f"{day} | US market {market[day]} USD | IBIT {fund[day]} USD"

market_rows = [
    {"date": "2025-05-06", "total_net_inflow": -250},
    {"date": "2025-05-05", "total_net_inflow": 120},
]
fund_rows = [
    {"date": "2025-05-05", "net_inflow": 0},
    {"date": "2025-05-06", "net_inflow": None},
]
print(compare(market_rows, fund_rows))
fund_rows[1]["net_inflow"] = -40
print(compare(market_rows, fund_rows))
```

The first line shows the comparison while IBIT is pending. The second shows what changes after settlement.

```text
2025-05-05 | US market 120 USD | IBIT 0 USD
2025-05-06 | US market -250 USD | IBIT -40 USD
```

In the May 6 example, IBIT accounts for USD 40 of the market's USD 250 net outflow. Adding the two amounts would overstate the outflow. If the two windows do not overlap, show the missing comparison and check the requested dates.

## Use the official examples

From the root of [SoSoValue API Examples](https://github.com/sosovalue-open/sosovalue-api-examples), run these two offline commands to see the original fields separately. The repository uses its own fictional amounts.

```sh
python3 stocks-and-etfs/market.py flows
python3 stocks-and-etfs/market.py ibit
```

For live data, follow the [key setup instructions](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md#try-one-live-request) and use the [Postman collection](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/SoSoValue.postman_collection.json) or [Python client](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/market.py). After checking the response code and coverage warnings, pass the two decoded `data` arrays to `compare`, market first. Each endpoint consumes a request. Keep the key and live responses private.

## 中文指南

**IBIT 资金流和美国现货比特币 ETF 市场净流入怎样对齐？** 用交易日期 `date` 匹配两张表，选择两边都公布了日净流入的最近一天。美国市场合计已包含 IBIT。

| 要查的数据 | 接口与字段 |
| --- | --- |
| [美国现货比特币 ETF 市场合计](https://sosovalue.com/zh/developer/docs/reference/etf-summary-history) | `symbol=BTC`、`country_code=US`，读取 `total_net_inflow` |
| [IBIT 单只基金](https://sosovalue.com/zh/developer/docs/reference/etf-history) | `/v1/etfs/IBIT/history`，读取 `net_inflow` |

运行[上面的 Python 示例](#run-the-comparison)，先看 5 月 5 日已公布的零值。5 月 6 日的 IBIT 数值仍为空，不能直接填零。等 IBIT 公布净流出 40 美元后，比较日期才推进到 5 月 6 日。当天市场净流出 250 美元，其中已经包含 IBIT 的 40 美元。全部数字均为虚构样例。

如要换成自己的数据，请按[中文操作指南](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.zh-CN.md#使用个人密钥)配置密钥。检查两次请求的响应码、警告与日期范围，再将两个响应中的 `data` 数组按市场、基金的顺序传入 `compare`。没有共同日期时，保留缺失提示。

[美股财报披露实验](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/us-stock-financials-lookahead.ipynb) · [返回中文开发者指南](../profile/README.zh-CN.md)
