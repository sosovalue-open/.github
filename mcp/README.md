# SoSoValue MCP server

Connect a client that supports Streamable HTTP and OAuth to the server hosted by [SoSoValue Develop](https://sosovalue.com/developer). Use it for market research such as comparing US stock quotes, checking Bitcoin ETF flows or reading crypto news.

| Setting | Value |
| --- | --- |
| Server name in your client | `sosovalue` |
| Remote URL | `https://mcp.sosovalue.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth through the SoSoValue authorization page |
| Registry manifest | [server.json](server.json) |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sosovalue-open%2Fsosovalue/versions/latest) | `io.github.sosovalue-open/sosovalue` |

## Connect and test

1. Open the server settings in your MCP client and add the URL above.
2. Authorize on the SoSoValue page. If prompted, use your [SoSoValue API key](https://sosovalue.com/developer/console/keys) only on that page. Keep it out of chat and shared configuration files.
3. Refresh the tool list. Select the read-only market data tools needed for your task. Live requests use your account quota.
4. Try this prompt in a new conversation.

```text
Compare IBIT and US spot Bitcoin ETF daily net flows on the latest
trading date for which both flows are available. Report that date
and the two USD amounts. Preserve reported zeroes. If one flow
is missing, say so and identify the last date with both values.
Use only the retrieved data and cite each source. Respond in English.
```

The US market total already includes IBIT. For a worked example with no account or API calls, [compare the two series in Python](../guides/bitcoin-etf-flows.md).

[Market brief tutorial](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.md) · [API reference](https://sosovalue.com/developer/docs) · [Account limits](https://sosovalue.com/developer/pricing)
