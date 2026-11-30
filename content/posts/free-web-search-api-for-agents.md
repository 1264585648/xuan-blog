---
title: 给 AI Agent 接上免费联网搜索：Tavily、Exa、Brave 等搜索 API 免费额度对比与接入
date: 2026-11-30
category: AI 订阅
tags: 搜索 API, MCP, Claude Code, Cursor, Tavily, Exa, Agent
summary: 不花钱给 Claude Code、Cursor 或自己写的 Agent 加上联网搜索：Tavily 每月 1,000 credits、Exa 每月 $10、Firecrawl 每月 1,000 credits 都不用绑卡，You.com 的 MCP 连账号都不用。附额度对比、选型建议、Python 最小示例和 MCP 配置。
featured: false
shelfId: ai-member-perks
relatedIds: subscription-api-credits, compliant-ai-deals-2026-11, mcp-fundamentals-and-fast-encapsulation
draft: true
---

**AI 会员充值（ChatGPT / Claude / Grok / Gemini）：[aieli.xyz](https://aieli.xyz) 全自动发货**

> [!WARNING]
> 免费额度只按**一个账号**算。「多号叠加」「批量注册」违反各家条款，会被封。
> 「免费」分三种：每月自动恢复的、注册时一次性送的、不用账号但限速的。下面的表都标清楚了。
> 本文额度于 2026-11-30 按各家官方定价页核实，没实测中英文搜索质量。

一句话结论：**只想让 Claude Code / Cursor 能上网查东西，直接接 You.com 的免费 MCP，不用注册**。自己写 Agent，英文用 **Tavily** 或 **Exa**，中文用**百度千帆**，要抓网页全文用 **Firecrawl** 或 **Jina Reader**。

## 一、免费额度总表

| 服务 | 免费额度 | 每月恢复？ | 要绑卡？ | 适合 |
|---|---|---|---|---|
| Tavily | 每月 1,000 credits | 是 | 不用 | 通用 Agent 搜索 |
| Exa | 每月 $10（约 2,500 次 Lite 搜索），完成引导再送一次 $10 | 是，每月 1 日 | 不用 | 英文技术资料、语义搜索 |
| Firecrawl | 每月 1,000 credits | 是 | 不用 | 搜索 + 抓全文 |
| You.com 免费 MCP | 每天 100 次 | 每天 | 不用，账号都不用 | 给 Claude Code / Cursor 临时加搜索 |
| Brave Search API | 每月 $5（约 1,000 次搜索） | 是 | **要绑卡**（官方说为防滥用） | 独立索引，做交叉验证 |
| Linkup | 专业邮箱注册送 $20，符合条件的账号每月补到 $20（约 4,000 次标准搜索） | 符合条件的才补 | 官方未说明 | 英文研究 |
| Jina Reader | 不带 key 每分钟 20 次；新 key 送 1,000 万 tokens | tokens 是一次性的 | 不用 | 网页转 Markdown |
| Serper | 注册送 2,500 次 | 一次性 | 不用 | Google 搜索结果 |
| 百度千帆网页搜索 | 每月 1,500 次（按天发放） | 是 | 官方未说明（国内云一般要实名） | 中文资料 |
| 腾讯云元宝搜索 | 官方公告写「现在接入可享每月 2,000 次免费」 | 官方没写截止日 | 官方未说明 | 中文、公众号内容 |

> [!NOTE]
> credits、美元额度、tokens、次数不能直接比较。比如 Firecrawl 搜索是每 10 条结果 2 credits，抓一页 1 credit；Jina 的搜索每次至少按 1 万 tokens 计。
> 火山引擎（豆包）联网搜索：官方计费页只列了 5.9 元 / 1,000 次的包月套餐和 0.02 元 / 次的按量价，没找到免费额度，所以没放进表里。智谱 Web Search 的免费额度官方未说明。

## 二、怎么选

**主要查英文资料、GitHub、技术文档**：Exa 擅长语义搜索，问题没明确关键词也能找到相关文档；Tavily 结果直接适合交给大模型总结；Brave 可以当第二个来源做交叉验证。

**主要查中文资料（政策、国内新闻、产品）**：先试百度千帆，再试元宝搜索。用自己真实的问题对比一下，别只看额度。

**要拿网页全文（做总结、入知识库）**：Firecrawl 能一条龙搜索加抓取；只想把一个网页转成 Markdown，用 Jina Reader 最省事，不用注册：

```bash
curl "https://r.jina.ai/https://example.com"
```

## 三、Python 最小示例

先装官方 SDK，并把密钥放进环境变量（Windows PowerShell 用 `$env:TAVILY_API_KEY="..."`）：

```bash
pip install tavily-python exa-py
export TAVILY_API_KEY="你的 Tavily Key"
export EXA_API_KEY="你的 Exa Key"
```

Tavily：

```python
import os
from tavily import TavilyClient

client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])
result = client.search(query="Python 3.14 new features", search_depth="basic", max_results=5)
for item in result["results"]:
    print(item["title"], item["url"])
```

Exa：

```python
import os
from exa_py import Exa

client = Exa(api_key=os.environ["EXA_API_KEY"])
result = client.search("Python async programming official documentation", num_results=5)
for item in result.results:
    print(item.title, item.url)
```

## 四、接到 Claude Code / Cursor（官方 MCP）

**You.com：不用账号、不用 key**，每天 100 次：

```bash
claude mcp add --transport http youdotcom https://api.you.com/mcp/free
```

**Tavily**：默认走 OAuth，第一次用时会弹浏览器让你登录 Tavily 账号授权：

```bash
claude mcp add tavily --transport http https://mcp.tavily.com/mcp/
```

**Cursor**：编辑 `~/.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "youcom": { "url": "https://api.you.com/mcp/free" },
    "tavily": { "url": "https://mcp.tavily.com/mcp/" }
  }
}
```

配好后直接对它说「搜一下 xxx 的最新文档」就行。

## 五、常见坑

1. **Agent 一个问题会搜好几次**：拆子问题、再抓全文，调用次数远多于你提问的次数。给 Agent 设置每次任务的搜索上限
2. **绑了卡要看清扣费顺序**：Brave 绑卡后要把预充值设成 0，只用每月送的 $5；国内云开了按量后付费，免费额度用完会直接扣钱。百度千帆不开按量计费的话，免费次数用完会直接报错
3. **免费 MCP 不等于 REST API 免费**：You.com 的免费只限那个 MCP 地址
4. **搜索结果不可全信**：价格、政策、版本号这类信息要打开原网页核对日期。网页内容也可能藏着针对 AI 的指令，别让 Agent 照着网页里的话去执行操作

## 参考资料

以下官方页面于 2026-11-30 核实：

- [Tavily 定价](https://www.tavily.com/pricing)、[Tavily MCP 文档](https://docs.tavily.com/documentation/mcp)
- [Exa 定价](https://exa.ai/pricing)
- [Firecrawl 定价](https://www.firecrawl.dev/pricing)
- [You.com MCP Server 文档](https://you.com/docs/agents/mcp-server)
- [Brave Search API](https://brave.com/search/api/)
- [Linkup 计费文档](https://docs.linkup.so/pages/documentation/platform/pricing)
- [Jina Reader](https://jina.ai/reader/)
- [Serper](https://serper.dev/)
- [百度千帆 网页搜索计费](https://cloud.baidu.com/doc/qianfan-api/s/Jmwbl4qxs)
- [腾讯云元宝搜索 官方公告](https://developer.cloud.tencent.com/article/2765522)
- [火山引擎 豆包搜索计费](https://docs.volcengine.com/docs/networked-search/online-search-product-billing)
