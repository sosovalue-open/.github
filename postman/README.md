# SoSoValue Market Data API

[SoSoValue Develop](https://sosovalue.com/developer) offers US equity, ETF and crypto market data through a single API.

Explore US stock quotes, financial statements, SPY holdings and Bitcoin ETF flows with six read-only requests and fictional examples.

[Open the collection in Postman](https://www.postman.com/sosovalue-open-919024/sosovalue-market-data-api/collection/61062737-c531bdb7-ef24-423d-a2bf-4c775a6d5585) · [Read the workspace guide](https://www.postman.com/sosovalue-open-919024/sosovalue-market-data-api/overview)

Expand any request to view a saved response without signing in. To send live requests, fork the collection into a private workspace or import the JSON file below.

## Import in Postman

Select **Import** in your private workspace, paste [the collection URL](https://raw.githubusercontent.com/sosovalue-open/.github/main/postman/SoSoValue.postman_collection.json), and review the six requests before importing. You can also [download the collection](SoSoValue.postman_collection.json) and import the file. No credentials are included.

## Start with the examples

Open **IBIT daily net flows and settlement** and select its saved example. The most recent amount is pending. The preceding day has a reported zero. Compare that date with **US spot Bitcoin ETF daily net flows** to see why the distinction matters. All saved figures are fictional and show selected fields only.

## Send one live request

1. Confirm that your workspace is private and open the imported collection.
2. [Create a SoSoValue API key](https://sosovalue.com/developer/console/keys?utm_source=postman&utm_medium=referral&utm_campaign=developer_postman&utm_content=workspace_keys_en). Set a local, unshared value for `SOSO_API_KEY` in a private Postman environment and select it.
3. Send **US stock quotes and overnight prices**. Review the tests, warnings and the map of requested symbols under `data.quotes`.

Each live request consumes quota. Keep your key, environment and live responses private.

## Explore the data

| Task | Inspect |
| --- | --- |
| Compare AAPL and NVDA | Exact ticker references and timestamps for overnight observations |
| Prepare AAPL daily closes | Trading dates and split adjustment |
| Research a quarterly disclosure | Fiscal period end and first disclosure date |
| Check SPY holdings | The weight and observation date of each holding |
| Compare IBIT and the US market | Daily USD net flows on a shared trading date |

[API documentation](https://sosovalue.com/developer/docs) · [Python examples](https://github.com/sosovalue-open/sosovalue-api-examples) · [Bitcoin ETF flow tutorial](https://github.com/sosovalue-open/.github/blob/main/guides/bitcoin-etf-flows.md) · [Access and usage](https://sosovalue.com/developer/pricing)
