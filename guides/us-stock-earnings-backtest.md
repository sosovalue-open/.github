# How to check a US stock backtest for earnings look-ahead bias

A stock passes a revenue screen on four mornings, one morning or none, depending on how you date its earnings. This [SoSoValue Develop](https://sosovalue.com/developer) example isolates two common causes, early use of a quarterly report and a later revision to its figures. You can run the example offline with Python 3.

## What could you have known at the open?

Imagine screening for quarterly revenue of at least 110 units. A fictional company last reported 100. Its next quarter ends on March 31. It reports 120 on May 1 and corrects that figure to 108 on June 10.

Suppose you know the disclosure date but have no timestamp. For a decision at the US market open, allow the new value starting with the next trading session. This conservative rule excludes some announcements made before the open. If you have reliable release times, compare them with your decision time in the same time zone.

## Run the same screen three ways

```python
from datetime import date

sessions = [date(2025, m, d) for m, d in [(4, 1), (4, 30), (5, 1), (5, 2)]]
quarter_end = date(2025, 3, 31)
first_report = date(2025, 5, 1)

def screen(available_on, amount, threshold=110):
    values = [amount if available_on < day else 100 for day in sessions]
    return values, sum(value >= threshold for value in values)

print(screen(quarter_end, 120))
print(screen(first_report, 120))
print(screen(first_report, 108))
```

| Date and amount used | Apr 1 | Apr 30 | May 1 | May 2 | Matches |
| --- | ---: | ---: | ---: | ---: | ---: |
| Quarter end, original amount | 120 | 120 | 120 | 120 | 4 |
| First disclosure, original amount | 100 | 100 | 100 | 120 | 1 |
| First disclosure, revised amount | 100 | 100 | 100 | 108 | 0 |

**May 2 is the only match under this rule.** The first row uses revenue too early and adds three matches. The last row uses the right date but overwrites the original 120 with a correction published in June. That removes the one match you could have observed in May.

## Apply the cutoff to financial statements

The [financial statements endpoint](https://sosovalue.com/developer/docs/reference/v3-financials) accepts an inclusive `known_as_of` date. For the May 2 open under this rule, use the previous calendar day. The symbol below illustrates request syntax only. The fictional revenue figures have no connection to Apple.

```http
GET /openapi/v3/parties/AAPL.US/financials?statement=income&period=quarterly&known_as_of=2025-05-01
```

For live requests, use a date within your plan's coverage. Compare `known_at` with the cutoff and `fiscal_date` with the quarter you meant to select. The filter excludes periods first disclosed after the cutoff. Values for earlier periods can still reflect later corrections.

Three checks help catch the difference in a backtest.

1. Move the disclosure date forward by one session. The new figure should disappear from the May 2 screen.
2. Add a revision dated after the last screen. Replaying a versioned archive should leave all four decisions unchanged.
3. Remove the original filing. Mark the historical value as unverifiable if you cannot recover the version available at the time.

[Read the worked notebook](../notebooks/us-stock-financials-lookahead.ipynb) or [run its seven checks in Colab](https://colab.research.google.com/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb). Try changing the threshold to 121. All three screens now agree even though two still use information that was unavailable at the open.
