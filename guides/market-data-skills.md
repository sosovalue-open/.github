# Check Bitcoin ETF flows and OHLCV data with SoSoValue Developer Skills

Review a [SoSoValue Develop](https://sosovalue.com/developer) API parser and inspect a stock price feed. Both walkthroughs use fictional data and English prompts. You can run the Python checks locally without an account or an API key.

| Task | Skill | What to expect |
| --- | --- | --- |
| [Distinguish a pending IBIT flow from a reported zero](#does-a-missing-ibit-flow-mean-zero) | `sosovalue-api` | A read-only review of a supplied response and parser |
| [Find conflicting records, an invalid price and a missing minute](#are-these-minute-bars-ready-for-a-backtest) | `market-data-quality` | An English issue report with timestamps and record numbers |

## Set up a test project

From an empty project folder with Node.js, npm and Git, use the [Skills CLI](https://github.com/vercel-labs/skills) to preview the catalog. The source instructions are in Chinese. The prompts below ask for English replies.

```sh
npx skills@1.12.1 add sosovalue-open/sosovalue-developer-skills --list
```

Review the source for [sosovalue-api](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/sosovalue-api/SKILL.md) and [market-data-quality](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/market-data-quality/SKILL.md), then install them for Codex in this project. The installation requires internet access. To opt out of CLI telemetry, set `DISABLE_TELEMETRY=1` in your shell before running the commands.

```sh
npx skills@1.12.1 add sosovalue-open/sosovalue-developer-skills --project --agent codex --skill sosovalue-api market-data-quality --copy
npx skills@1.12.1 list --project
```

## Does a missing IBIT flow mean zero?

Open the project in Codex. Paste this prompt to review the parser without contacting a live service.

```text
$sosovalue-api Review this fictional IBIT daily-flow parser offline.
Reply in English. Use only the data and contract below.
Do not run code, contact a service, or edit files.

Contract: GET /openapi/v1/etfs/IBIT/history
Each date is a trading day. A null net_inflow is pending.
A numeric zero is a reported daily flow of zero USD.

Sample rows:
[{"date":"2026-05-05","net_inflow":null},
 {"date":"2026-05-04","net_inflow":0}]

Python expression: amount = row["net_inflow"] or 0

Which observation changes meaning? Suggest one fix and two assertions.
```

**What a good answer should catch.** The expression labels May 5 as a reported zero. Preserve `None` and display it as pending. The tests should check that May 5 remains pending and May 4 stays at zero USD. See the [fund history reference](https://sosovalue.com/developer/docs/reference/etf-history) for the settlement rule.

You can verify the fix yourself in Python. The direct field lookup also makes a missing field visible as a schema error.

```python
def format_flow(row):
    amount = row["net_inflow"]
    return "pending" if amount is None else f"{amount} USD"

assert format_flow({"net_inflow": None}) == "pending"
assert format_flow({"net_inflow": 0}) == "0 USD"
```

The same distinction matters when you [compare US and Hong Kong Bitcoin ETF flows](us-hk-bitcoin-etf-flows.md). A missing report can also affect the next session's calculation.

## Are these minute bars ready for a backtest?

Save the following fictional series as `candles.csv` in the project root. Times mark the start of each one-minute interval in UTC. Each row describes the same instrument and venue.

```csv
open_time,open,high,low,close,volume
2026-05-04T13:30:00Z,100,102,99,101,42
2026-05-04T13:30:00Z,100,102,99,101,47
2026-05-04T13:32:00Z,101,103,100,104,31
```

Run the bundled checker with Python 3. It uses the standard library.

```sh
python3 .agents/skills/market-data-quality/scripts/audit_candles.py candles.csv --interval 60
```

Expected output

```text
record=3 time=2026-05-04T13:30:00Z issue=conflict
record=4 time=2026-05-04T13:32:00Z issue=ohlc
record=4 time=2026-05-04T13:32:00Z issue=gap missing=1
issues=3
```

Exit code `1` is expected for this fixture. The two 13:30 rows disagree on volume. The 13:32 close of 104 exceeds the high of 103. The gap is at 13:31, between the two observed timestamps. Check the source's revision policy and whether it emits bars for minutes with no trades before choosing how to handle those rows.

To get a written explanation, paste this prompt followed by the CSV above.

```text
$market-data-quality Review this single UTC minute series in English.
Identify the conflicting values, invalid prices and unobserved minute.
Separate facts from possible explanations. Leave all rows unchanged.
```

Only share fictional or redacted samples with an agent. For a daily data example, see [how Backtesting.py and Backtrader handle the same finalized bars](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.md#how-can-i-load-the-same-daily-prices-into-backtestingpy-and-backtrader).
