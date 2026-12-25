# Compare US and Hong Kong spot Bitcoin ETF flows in Python

Which market attracted more money relative to its size? With [SoSoValue Develop](https://sosovalue.com/developer), divide each market’s daily net inflow by its net assets at the end of the previous **local trading session**. Multiply by 10,000 to express the result in basis points (bp). Only then match the two markets by date.

## How a holiday can reverse the ranking

In this fictional example, the US market closes for July 4 while Hong Kong trades. All amounts are in millions of dollars.

| Market | July 3 assets | July 4 assets | July 7 net inflow | July 7 flow relative to assets |
| --- | ---: | ---: | ---: | ---: |
| US | 1,000 | Closed | 3.80 | 38 bp |
| Hong Kong | 100 | 90 | 0.36 | 40 bp |

Hong Kong leads by 2 bp. If you keep only shared dates before calculating the ratios, you lose July 4. Hong Kong’s denominator jumps from 90 to 100, and its apparent flow drops to 36 bp. That puts the US ahead by mistake.

## Try it offline

Run this in Python 3.9 or later. No API key or packages are required. The two calendars are independent of the reports, so a missing row on an expected trading day stays visible.

```python
def flow_bps(rows, sessions):
    reports = {}
    for row in rows:
        day = row["date"]
        if day in reports:
            raise ValueError(f"Duplicate report for {day}")
        reports[day] = row

    result = {}
    days = sorted(sessions)
    for prior, day in zip(days, days[1:]):
        assets = reports.get(prior, {}).get("total_net_assets")
        flow = reports.get(day, {}).get("total_net_inflow")
        result[day] = (
            10_000 * flow / assets
            if flow is not None and assets is not None and assets > 0
            else None
        )
    return result

def row(day, flow, assets):
    return {"date": day, "total_net_inflow": flow, "total_net_assets": assets}

thu, fri, mon, tue, wed = [f"2025-07-{d:02d}" for d in (3, 4, 7, 8, 9)]
us = flow_bps(
    [row(wed, 1.02, 1030), row(tue, 0, 1020), row(mon, 3.80, 1010), row(thu, 1, 1000)],
    [thu, mon, tue, wed],
)
hk = flow_bps(
    [row(thu, 1, 100), row(fri, -2, 90), row(mon, 0.36, 92), row(wed, 0.1, 95)],
    [thu, fri, mon, tue, wed],
)

def show(value):
    return "unavailable" if value is None else f"{value:.1f} bp"

for day in sorted(us.keys() & hk.keys()):
    print(day, "US", show(us[day]), "| HK", show(hk[day]))
```

```text
2025-07-07 US 38.0 bp | HK 40.0 bp
2025-07-08 US 0.0 bp | HK unavailable
2025-07-09 US 10.0 bp | HK unavailable
```

The US reported zero on Tuesday. Hong Kong’s Tuesday report is missing, so we lack Tuesday’s flow and the asset figure needed for Wednesday. Try adding `row(tue, None, 100)` to the Hong Kong reports. Wednesday becomes 10 bp even though Tuesday’s flow remains unknown.

## Use the API

Make two [authenticated](https://sosovalue.com/developer/docs/guide) GET requests to [ETF aggregated history](https://sosovalue.com/developer/docs/reference/etf-summary-history) at `https://openapi.sosovalue.com/openapi/v1/etfs/summary-history`. Set `symbol=BTC` on both and use `country_code=US` and `country_code=HK` separately.

Check the response codes and coverage warnings. Pass each response’s `data` array and its market’s trading calendar as ISO dates to `flow_bps`. Include one extra session before the comparison window in both the calendar and the request. For a backtest, also check when each report became available. Matching local dates can span different release times.
