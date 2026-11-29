---
title: 你的 AI 会员里藏着 API 额度：Claude、ChatGPT、Gemini 每月送的钱怎么领
date: 2026-11-29
category: AI 订阅
tags: AI 订阅, API 额度, Claude, ChatGPT, Gemini, Google AI Pro
summary: Claude Max/Ultra/Team、ChatGPT Pro/Business、Google AI Pro/Ultra 每月都附带 API 额度，最少 $10、最多 $500，但要自己手动去关联领取，不领就作废。三家的金额、条件、领取路径、能用在哪和过期规则一次讲清。
featured: false
shelfId: ai-member-perks
relatedIds: chatgpt-business-first-month-free, coursera-google-career-certificate-ai-pro
draft: true
---

**AI 会员充值（ChatGPT / Claude / Grok / Gemini）：[aieli.xyz](https://aieli.xyz) 全自动发货**

> [!WARNING]
> **这些额度不会自动到账**，要你自己去设置里把会员和一个 API 组织关联起来。不关联就领不到，Claude 和 ChatGPT 的还是当月作废。
> **Claude Pro、ChatGPT Plus、Google AI Plus 都没有**，别为了这个去升级套餐。
> 本文信息于 2026-11-29 按 Anthropic、OpenAI、Google 官方页面逐条核实。

一句话说清：如果你在付费用 **Claude Max / Ultra / Team**、**ChatGPT Pro / Business** 或 **Google AI Pro / Ultra**，每个月都有一笔 **API 额度**可以领，拿来调模型、写脚本、跑 Agent，不用另外充值。

这笔钱不能抵会员费，也不加聊天次数。下面按三家分别讲。

## 一、先看总表

| 平台 | 套餐 | 每月额度 | 没有额度的套餐 |
|---|---|---|---|
| Claude | Max | $100 | Free、Pro、Enterprise |
| Claude | Ultra（原 Max 20x） | $200 | |
| Claude | Team | Standard 席位 $20/个，Premium 席位 $100/个，合计封顶 $500 | |
| ChatGPT | Pro 100 / Pro 200 / Pro 500 | $100 / $200 / $500 | Free、Go、Plus、Enterprise、Edu、免费试用 |
| ChatGPT | Business | 付费 Standard 席位 $20/个，Premium 席位 $100/个，月付封顶 $500，年付封顶 $6,000/年 | |
| Google | Google AI Pro | $10 | Google AI Plus |
| Google | Google AI Ultra 5x / 20x | $40 / $100 | |

三家的关键区别：

| | Claude | ChatGPT | Google |
|---|---|---|---|
| 额度放在哪 | Claude Console 组织 | OpenAI API 组织 | Google Cloud 结算账号 |
| 订阅满几天才能领 | 7 天 | 7 天（付费满 7 天） | 官方未说明 |
| 要不要绑卡 | 不用 | 不用 | 用 Gemini API 要先预付至少 $5 |
| 没用完怎么办 | 当期作废 | 当期作废 | 每笔一年后过期 |
| 最大的坑 | 交互式 Claude Code 不能用 | Codex 的 API key 用量不能用 | 预付余额归零后额度也停用 |

## 二、Claude：Max、Ultra、Team

2026 年 10 月 7 日上线。

### 条件

- 订阅是 Max、Ultra 或 Team，状态正常，**在可领取的套餐上满 7 天**
- Max / Ultra 由订阅者本人领；Team 必须是 **Primary Owner 或 Owner**
- 在接收额度的 Console 组织里，你要有 Owner、Admin 或 Billing 角色
- **Console 那边不用绑卡**
- 在手机上订阅的，也要到网页版 claude.ai 上领
- 免费试用算不算：官方未说明

### 步骤

1. 电脑浏览器打开 [claude.ai](https://claude.ai)
2. Max / Ultra：**Settings → Billing**；Team：**Organization settings → Billing**
3. 找到 **API credits**，点 **Link organization**
4. 选一个已有的 Claude Console 组织，或者新建一个
5. 阅读《Supplemental Credit Terms》，再点一次 **Link organization**
6. 到 Claude Console 的 Billing 页面，在 Promotional credits 里能看到金额和到期日

> [!NOTE]
> **一个套餐只能关联一个 Console 组织**，一个组织也只能接收一个套餐的额度。关联后自己改不了，要找官方客服。选组织前想清楚。

### 能用在哪

能用：

- Claude API（Messages、Message Batches）
- Console 里的 Playground
- Claude Managed Agents
- Claude Agent SDK，包括用**关联组织的 API key** 跑的 `claude -p`

不能用：

- **交互式 Claude Code**（终端、IDE、桌面端、网页端）
- Claude、Claude Code、Claude Cowork 的额外用量（Extra usage）
- Amazon Bedrock、Google Cloud Vertex AI、Microsoft Foundry 上的 Claude
- 通过第三方应用关联计费的用量

同样是 `claude -p`：用关联组织的 API key 跑，扣的是这笔额度；用会员账号登录跑，扣的是会员本身的用量。

### 过期规则

- 每个账单周期发一次，年付也是按月发
- **没用完当期作废，不滚存**
- 取消订阅、降级或退款后，不再发新的；已经发的能用到原定到期日
- Team 的额度进组织的公共池，所有拿着该组织 API key 的人共用。Owner 可以在 Console 里给工作区设花费上限

## 三、ChatGPT：Pro 和 Business

2026 年 10 月 28 日上线。

### 条件

- **Pro 100 / Pro 200 / Pro 500**，或者有付费 Standard / Premium 席位的 **Business** 工作区
- **付费订阅满 7 天**才能领，**免费试用不算**。所以用 Business 首月免费开的工作区，第一个月拿不到这笔额度
- ChatGPT 和 API 平台要用**同一个邮箱**
- Pro：你是订阅者本人，同时是接收额度的 API 组织的 Owner
- Business：你必须**同时是工作区 Owner 和 API 组织 Owner**，普通管理员不行
- 不用另外给 API 绑卡

### 步骤

两个入口任选一个：

**在 ChatGPT 里领**

1. Pro：**Settings → Billing**；Business：工作区的账单设置或 Admin Console
2. 找到 **API credits** 权益，选要关联的 API 组织
3. **确认前先看清显示的金额**：第一次领会按本期剩余天数折算，可能不到整月金额
4. 确认关联

**在 API 平台里领**

1. 用同一个邮箱登录 [platform.openai.com](https://platform.openai.com)，选你是 Owner 的组织
2. 打开 **Billing**，找到 API credits 权益
3. 选对应的 Pro 订阅或 Business 工作区，确认

关联后，之后每期续费会自动发，不用每月再领。

### 能用在哪

能用：Responses、Chat Completions、Agents、Decisions、GPT-Live 和 Realtime、Images，以及内置工具（含相应的用量和存储费用）。

不能用：

- **通过 API key 使用 Codex**
- 不增加 ChatGPT 或登录状态下 Codex 的用量上限
- 不能抵会员费

### 过期规则

- 月付：**当期结束作废，不滚存**
- Business 年付一次性付清的：全年额度一次发，年度结束作废
- 取消订阅：已发的能用到本期结束，之后不再发
- 降级到不符合条件的套餐：本期结束时自动解除关联

> [!WARNING]
> **千万别手动解除关联**：一解除，没用完的额度**立刻收回**，而且这一期内两个账号都不能重新关联。
> 申请了全额退款的，那一期对应的未用额度也会被收回。

另外，官方写明这个权益按批次和国家/地区开放。条件都满足但看不到入口，可能是还没轮到你。

## 四、Google：Google AI Pro 和 Ultra

Google 的额度是 Google Cloud 抵扣金，通过 **Google Developer Program（谷歌开发者计划）**发到你的 Google Cloud 结算账号上。2026 年 11 月 13 日起，也可以直接在 Google AI Studio 里领。

### 条件

- 订阅 Google AI Pro 或 Ultra，且是**主订阅人**。家庭组成员不能用
- 有一个 Google Developer Program 开发者资料（免费）。在 AI Studio 里领取时会自动帮你建
- 有一个 Google Cloud 结算账号，你对它有兑换促销抵扣金的权限
- **额度只从你建好开发者资料那天开始算，之前的月份不补发**。所以越早建越好
- 订阅满几天、免费试用算不算：官方未说明

### 步骤（二选一）

**方法 A：在 AI Studio 里领（最省事）**

1. 用会员账号登录 [aistudio.google.com](https://aistudio.google.com)
2. 左侧导航栏会提示有未领取的额度，点开 **Claim Google Cloud Credits** 弹窗
3. 按提示创建开发者资料、新建或选择结算账号，点 **Redeem and Continue**
4. 领取时会自动给你配好付费层的 API key，可以选择以后每月自动领
5. 在 [aistudio.google.com/billing](https://aistudio.google.com/billing) 查看余额和花费

**方法 B：在开发者计划的权益页领**

1. 打开 [me.developers.google.com/benefits](https://me.developers.google.com/benefits)
2. 在 Google Cloud 额度卡片上选择结算账号
3. 建议勾选 **Always use this billing account**，以后每月自动发到这个账号
4. 如果看到的是兑换码而不是下拉框，到 [console.cloud.google.com/billing/redeem](https://console.cloud.google.com/billing/redeem) 输入兑换码

> [!WARNING]
> **用 Gemini API 要先预付至少 $5**，并且保持有余额。预付余额归零后，即使抵扣金还有，也会停止扣抵扣金，要先补钱。
> 额度一旦用到某个结算账号上，就**不能再转到别的账号**。

### 能用在哪

能用：Google Cloud 和 Google Maps Platform 的产品，包括 Gemini API、Google AI Studio、Firebase、Gemini Enterprise Agent Platform、Google Maps API。不在 Google 促销抵扣金排除清单里的服务（比如 Cloud Run）一般也能用。

不能用：会员续费、Google One 存储费，以及 Google 官方排除清单里的服务。

### 过期规则

- 每月按**你第一次领取的日期**发放。比如 1 月 15 日第一次领，下一笔就是 2 月 15 日，和 Google One 的扣费日无关
- **每笔额度一年后过期**，这是三家里唯一能攒着用的
- 美元发放，兑换成结算账号的本地货币时按当天汇率换算，金额可能每月略有不同
- 取消会员后已发额度怎么处理：官方未说明

## 五、领完之后怎么用

两个上手例子：

1. **写个文章总结脚本**：在 Claude Console 或 OpenAI 平台建一个 API key（必须建在你关联的那个组织里），用几十行 Python 把网页正文发给模型，输出摘要和要点。跑完去控制台看赠送余额有没有变，确认扣的是赠送额度。
2. **给 Agent 一个专用钱包**：Claude Agent SDK、`claude -p` 这类自动化任务，用关联组织的 API key 跑，就不会挤占你自己的会员用量。

> [!TIP]
> 想控制成本，就在 API 控制台给组织或项目设**花费上限**。赠送额度用完后，如果组织里还有你自己充的钱或开了自动充值，会继续扣你的钱。

最后提醒：这些都是官方权益，**按条款只能自己用**，不能转卖、不能共享账号。对中国大陆用户来说，能不能付款、账号在哪个地区、API 是否支持你所在地区，都会影响能不能领到。以账号里实际显示的为准。

## 参考资料

以下官方页面于 2026-11-29 核实：

- Anthropic：[Monthly API credits for Max, Ultra, and Team plans](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans)
- Anthropic：[Use the Claude Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- OpenAI：[API credits benefit for eligible ChatGPT subscriptions](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions)
- OpenAI：[API credits for ChatGPT subscribers（开发者文档）](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)
- Google：[Google Developer Program Benefits FAQ](https://developers.google.com/profile/help/benefits)
- Google：[Google Developer Program FAQ](https://developers.google.com/profile/help/faq)
- Google：[Claim your Google Cloud Credits in Google AI Studio（官方博客，2026-11-13）](https://blog.google/innovation-and-ai/technology/developers-tools/google-cloud-credits-gdp-ai-studio/)
