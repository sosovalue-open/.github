# SoSoValue 开发者指南

[English](https://github.com/sosovalue-open) · **简体中文** · [开放平台首页](https://sosovalue.com/developer) · [接口文档](https://sosovalue.com/zh/developer/docs) · [获取 API Key](https://sosovalue.com/zh/developer/console/keys?utm_source=github&utm_medium=referral&utm_campaign=developer_github&utm_content=org_keys_zh) · [套餐与用量](https://sosovalue.com/zh/developer/pricing)

用 SoSoValue API 查询美股行情、ETF 持仓、比特币 ETF 资金流和加密市场数据。

## 官方项目

| 仓库 | 从这里开始 |
| --- | --- |
| [**SoSoValue API 示例库**](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/README.zh-CN.md) | [Python 快速上手](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.zh-CN.md) · [在 Postman 查看六个示例](https://www.postman.com/sosovalue-open-919024/sosovalue-market-data-api/collection/61062737-c531bdb7-ef24-423d-a2bf-4c775a6d5585) · [用 MCP 生成市场简报](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.zh-CN.md) |
| [**SoSoValue 开发者技能库**](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/README.zh-CN.md) | [离线审查 API 接入](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/sosovalue-api/SKILL.md) · [检查 K 线数据质量](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/market-data-quality/SKILL.md) |

[MCP 官方目录](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sosovalue-open%2Fsosovalue/versions/latest) · [连接远程服务](https://github.com/sosovalue-open/.github/blob/main/mcp/README.md) · [用英文提示词检查行情质量](https://github.com/sosovalue-open/.github/blob/main/guides/market-data-skills.md)

## 不用密钥，先跑一次

用 Python 3.11 或更高版本比较两只美股的报价，再查看 IBIT 资金流。示例使用虚构数据，只依赖标准库。

```sh
git clone https://github.com/sosovalue-open/sosovalue-api-examples.git
cd sosovalue-api-examples
python3 stocks-and-etfs/market.py quotes
python3 stocks-and-etfs/market.py ibit
```

自选股列表会保留报价缺失的 `NVDA.US`。IBIT 示例中，`pending` 表示仍待结算，`0 USD` 表示已公布的净流入为零。

**想直接在浏览器里试？** [在 Colab 打开财报实验](https://colab.research.google.com/github/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb)，或[在 GitHub 阅读英文运行结果](https://github.com/sosovalue-open/.github/blob/main/notebooks/us-stock-financials-lookahead.ipynb)。同一份季报，分别按季度末和首次披露日筛选，会怎样影响回测结果？

## 按问题查找数据

| 问题 | 示例与文档 |
| --- | --- |
| 怎样一次查询 AAPL 和 NVDA？ | [批量行情](https://sosovalue.com/zh/developer/docs/reference/v3-batch-quotes) · [按股数变化复权的日线](https://sosovalue.com/zh/developer/docs/reference/v3-candles) |
| 怎样为回测准备数据？ | [把日线导入 Backtesting.py 和 Backtrader](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.zh-CN.md#如何把同一组美股日线导入-backtestingpy-与-backtrader) · [季报首次披露日](https://sosovalue.com/zh/developer/docs/reference/v3-financials) |
| SPY 持有哪些股票？ | [ETF 持仓、权重和观察日期](https://sosovalue.com/zh/developer/docs/reference/v3-holdings) |
| 怎样比较 IBIT 与美国现货比特币 ETF 市场的资金流？ | [用 Python 按交易日对齐资金流](https://github.com/sosovalue-open/.github/blob/main/guides/bitcoin-etf-flows.md#中文指南) · [市场合计](https://sosovalue.com/zh/developer/docs/reference/etf-summary-history) · [单只基金历史](https://sosovalue.com/zh/developer/docs/reference/etf-history) |
| 怎样同时看 BTC、ETH 行情和新闻？ | 在示例仓库运行 [`python3 market-monitor/app.py --demo`](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/README.zh-CN.md)，再[打开本地面板](http://127.0.0.1:8080/)。 |

[对照请求路径和返回字段](https://github.com/sosovalue-open/.github/blob/main/README.md#简体中文速查) · [用个人密钥发起请求](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/stocks-and-etfs/README.zh-CN.md#使用个人密钥)

审查代码时只提供虚构或脱敏样例。不要把密钥放进提示词、笔记本或公开讨论。
