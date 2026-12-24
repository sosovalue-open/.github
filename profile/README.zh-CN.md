# SoSoValue 开发者指南

[English](https://github.com/sosovalue-open) · **简体中文**

用 SoSoValue API 查询美股、ETF 持仓和加密市场数据。可以从 [Python 示例](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/README.zh-CN.md)开始，也可以[通过 MCP 连接 AI 客户端](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/MCP-REPORT.zh-CN.md)。

[接口文档](https://sosovalue.com/zh/developer/docs) · [获取 API Key](https://sosovalue.com/zh/developer/console/keys?utm_source=github&utm_medium=referral&utm_campaign=developer_github&utm_content=org_keys_zh) · [套餐与用量](https://sosovalue.com/zh/developer/pricing)

## 按问题查找接口

| 想解决的问题 | 从哪里开始 |
| --- | --- |
| 怎样一次查询 AAPL 和 NVDA 报价，或比较复权收盘价？ | [批量行情](https://sosovalue.com/zh/developer/docs/reference/v3-batch-quotes) · [历史日线](https://sosovalue.com/zh/developer/docs/reference/v3-candles) |
| 回测当天能看到哪份美股季报？ | [财务报表与首次披露日](https://sosovalue.com/zh/developer/docs/reference/v3-financials) |
| SPY 持有哪些股票，权重对应哪一天？ | [ETF 持仓](https://sosovalue.com/zh/developer/docs/reference/v3-holdings) |
| 美国现货比特币 ETF 的净流入和 IBIT 有什么区别？ | [市场合计](https://sosovalue.com/zh/developer/docs/reference/etf-summary-history) · [单只基金历史](https://sosovalue.com/zh/developer/docs/reference/etf-history) |
| 怎样同时看 BTC、ETH 行情和相关新闻？ | [本地监控面板](https://github.com/sosovalue-open/sosovalue-api-examples/blob/main/market-monitor/README.zh-CN.md) |

[对照请求路径和返回字段](https://github.com/sosovalue-open/.github/blob/main/README.md#简体中文速查)

## 不用密钥，先跑一次

安装 Python 3.11 或更高版本后，运行下列命令。演示使用虚构数据，只依赖 Python 标准库。

```sh
git clone https://github.com/sosovalue-open/sosovalue-api-examples.git
cd sosovalue-api-examples
python3 market-monitor/app.py --demo
```

在本机打开[监控面板](http://127.0.0.1:8080/)。最后一个交易日的 ETF 资金流还没有数值，因此区间合计也显示为横线。已公布的零值则应保留为零。

## 检查接入代码

[SoSoValue 开发者技能库](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/README.zh-CN.md)提供[离线接口审查](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/sosovalue-api/SKILL.md)和[行情质量检查](https://github.com/sosovalue-open/sosovalue-developer-skills/blob/main/skills/market-data-quality/SKILL.md)。只提供脱敏或虚构样例。不要把密钥放进提示词、笔记本或公开讨论。
