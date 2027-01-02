---
tags:
  - tutorial
  - vscode
  - codex
  - openai
  - ai
  - subscription
---

# OpenAI Codex 总览与订阅说明

## 学习目标

- 了解 OpenAI Codex 是什么，以及它在 VS Code 中的核心能力。
- 掌握 Codex（OpenAI/ChatGPT）的官方订阅方案与价格。
- 掌握"订阅套餐 / API Key / 第三方网关"三种接入模式的区别与选择方法。
- 了解本节各章节的学习路径与前置依赖。

## 前置条件

- 已安装 VS Code（参考 [section1/02](../section1/02_vscode安装与配置.md)）。
- 已了解 Agent 基础（参考 [section10/00](../section10/00_agent基础与接口知识.md)）。
- 已了解 Copilot 基础（参考 [section11/00](../section11/00_copilot基础与订阅说明.md)）。
- 具备基本的文件操作与 Markdown 编辑能力。

## Codex 是什么

OpenAI Codex 是 OpenAI 推出的 **Agent 化编程工具**，覆盖 CLI、IDE 扩展、Codex Cloud（云端后台运行）与网页端：

- 自主规划并执行多步骤编码任务
- 在沙箱中运行代码与命令
- 支持并行多 Agent、后台长任务
- IDE 扩展深度集成 VS Code 编辑器

> Codex **没有独立订阅**，用量包含在 ChatGPT 套餐中（见下方订阅章节）。

## 订阅方案：Codex（OpenAI）

> 📅 数据快照：2027-01-01。以下为官网美元价格（网页订阅、不含税；地区与移动商店可能显示不同货币或价格），价格与档位可能调整，请以 [官方定价页](https://chatgpt.com/pricing) 与 [Codex 定价页](https://chatgpt.com/codex/pricing) 为准。

Codex **没有独立的订阅套餐**，其用量包含在所有 ChatGPT 套餐中。升级 ChatGPT 档位即解锁更多 ChatGPT 与 Codex 共享用量：

### 个人方案

| 方案      | 价格                  | 适用对象   | 主要特性                                                                                                                                                       |
| :-------- | :-------------------- | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Free**  | \$0/月                | 试用       | Instant 文本对话不限量（受合理使用约束）；**Codex 仅有限试用**（桌面端）；上传、图像、语音、深度研究、记忆均有限 |
| **Go**    | \$8/月                | 轻量使用   | 更多消息、上传、图像、语音与更长记忆；**可能含广告**；Codex 仍为有限试用                                                                                       |
| **Plus**  | \$20/月               | 个人开发者 | ChatGPT + Codex 共享 **5 小时 + 每周限额**（共享额度正逐步向 Plus 推送）；Codex 覆盖桌面端 / Web / CLI / IDE 扩展 / iOS；可用 credits 延长用量                     |
| **Pro 100** | \$100/月（仅月付）  | 重度用户   | ChatGPT + Codex 共享 **每周额度、无 5 小时限制**；三档中周额度最低；每月含 **\$100 API credits**                                                                 |
| **Pro 200** | \$200/月（仅月付）  | 重度用户   | 共享每周额度、无 5 小时限制；周额度高于 Pro 100；含 **GPT-6.2 Sol Work** 的 Ultrafast；每月含 **\$200 API credits**                                              |
| **Pro 500** | \$500/月（仅月付）  | 极限用户   | 共享每周额度、无 5 小时限制；三档中周额度最高；Ultrafast 另含最多 3 个额外模型；每月含 **\$500 API credits**                                                     |

> 💡 **Pro 三档怎么选**：三档均无 5 小时限制，区别在每周额度与 Ultrafast 可用模型范围；`Pro 100` 是入门档，`Pro 200` 提升周额度，`Pro 500` 面向最高强度使用。档位均仅支持月付。

### 团队 / 企业方案

| 方案                    | 价格                                      | 适用对象 | 说明                                                                                                                                                                                                                                                                    |
| :---------------------- | :---------------------------------------- | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Business Standard**   | \$25/席/月；年付 \$20/席/月               | 团队     | 1 个付费席位即可开通；ChatGPT 与 Codex 共享 **5 小时 + 每周限额**；超限后可用工作区 credits；每付费席位每月含 **\$20 API credits**（全员池化，上限 \$500/月）                                                                                                           |
| **Business Premium**    | \$125/席/月；年付 \$100/席/月             | 团队重度 | 更高的每周额度，**无 5 小时限制**；超限后可用工作区 credits；每付费席位每月含 **\$100 API credits**（全员池化，上限 \$500/月）；Standard / Premium 席位可混合分配                                                                                                                                          |
| **Enterprise / Edu**    | 联系销售（定制价格）                      | 大型组织 | 企业级安全、合规与管理能力（SCIM、EKM、数据驻留、专属支持等）；支持 credit-based 或 token-based（USD）计费，共享企业额度 / 积分池；具体以合同为准                                                                                                                             |

### Codex 订阅要点（2027-01-01 核对）

- **Pro 现为三档**：官方已使用 **Pro 100（\$100/月）、Pro 200（\$200/月）、Pro 500（\$500/月）** 的命名，原 **Pro 5x / Pro 20x** 不再是当前档位名称；Pro 仅支持月付，不提供年付。三档共享 ChatGPT + Codex 周额度、均无 5 小时限制，差异主要是周额度大小与 Ultrafast 的可用模型范围。
- **Business 分 Standard 与 Premium 两类席位**：Standard 月付 \$25 / 年付 \$20 每席；Premium 月付 \$125 / 年付 \$100 每席。Standard 有 5 小时 + 每周共享限额；Premium 只有更高的每周限额、无 5 小时限制。两类席位都可开通工作区 credits 以延长用量，并可混合使用。
- **月度 API credits 与 ChatGPT / Codex 登录用量相互独立**：Pro 100/200/500 每月分别含 \$100/\$200/\$500；Business 每付费 Standard 席 \$20、Premium 席 \$100（池化，上限 \$500/月）。这些 credits 只能用于 OpenAI API 平台，**不能**提升 ChatGPT / Codex 的登录用量，也**不覆盖**通过 API Key 调用 Codex 的用量。
- **Enterprise / Edu** 采用定制合同定价，支持 credit-based 或 token-based（USD）计费，成员共享企业积分 / 额度池，配备企业级安全与管理能力；具体价格、额度与合同条款联系销售确认。
- 所有价格均为官网美元参考价（不含税，平台可能调整）；不同地区、App Store / Google Play 等渠道可能显示不同货币或价格。

> 💡 **选择建议**：只用 Codex 做少量尝试可从 **Free / Go** 体验，但 Codex 用量有限，认真用于编码建议 **Plus**（\$20/月）起步；每天高频使用 Codex 选 **Pro 100**（\$100/月），需要更多周额度再升 **Pro 200 / Pro 500**；团队按成员用量混合购买 **Business Standard / Premium** 席位；大型组织联系销售选 **Enterprise / Edu**；纯自动化 / API 场景按量使用 API Key 更划算。

### 参考来源（2027-01-01）

- [ChatGPT 官方定价页](https://chatgpt.com/pricing) 与 [Codex 定价页](https://chatgpt.com/codex/pricing)
- [ChatGPT Learn：Pricing（Codex 与 ChatGPT 共享用量、各模型估算）](https://learn.chatgpt.com/docs/pricing)
- [OpenAI Help Center：About ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
- [OpenAI Help Center：Managing billing and seats in ChatGPT Business](https://help.openai.com/en/articles/8792536-managing-billing-and-seats-in-chatgpt-business)
- [OpenAI Help Center：ChatGPT rate card for Plus, Pro, and Business](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)
- [OpenAI Developers：API credits for ChatGPT subscribers](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)
- [OpenAI Business 定价页](https://openai.com/business/pricing/)

## Codex 的三种接入模式怎么选

| 接入模式       | 典型场景             | 需要什么                           | 成本模型                |
| :------------- | :------------------- | :--------------------------------- | :---------------------- |
| **官方订阅**   | 日常使用、开箱即用   | ChatGPT 账号登录                   | 固定月费，有限额        |
| **API Key**    | 按量计费、自动化     | OpenAI 平台 API Key                | 按 token 计费，无硬上限 |
| **第三方网关** | 国内直连、多模型切换 | 网关 Base URL + Key + 匹配的模型名 | 网关定价，通常更便宜    |

> 三条总规则：
>
> 1. **先看"客户端协议"，再看"模型名"** —— 不是模型决定接口，而是客户端使用的协议决定接口。
> 2. **Base URL 与 Endpoint 分开理解** —— 大多数配置项要求填 Base URL（通常到 `/v1` 或域名根），不是完整接口路径。
> 3. **排错顺序固定** —— 网络连通性 → 鉴权 → Endpoint → 请求体 Schema → 模型名。

## 如何查看当前订阅状态

### Codex

- 在 Codex CLI 或 VS Code 扩展中查看当前登录账号与套餐。
- 网页端登录 [chatgpt.com](https://chatgpt.com) → 设置 → 订阅查看档位。
- 在扩展中执行登录 / 鉴权命令可随时切换账号。

## 章节结构

| 文件 | 内容                         | 说明                                                    |
| :--- | :--------------------------- | :------------------------------------------------------ |
| 00   | 本节导读与订阅说明           | 总览、Codex 订阅方案、接入模式选择                      |
| 01   | Codex 在 VS Code 中的安装与配置 | VS Code 扩展、CLI、auth.json、config.toml               |
| 02   | Codex 网络代理与第三方网关接入 | Codex 代理配置、自定义 Provider、网关接入               |

> Claude Code 见 [section13](../section13/)，Gemini 与 Google Antigravity 见 [section15](../section15/)。接口模式选择与排错（三类协议对比、错误矩阵、排查顺序）见 [section10/01](../section10/01_接口模式选择与排错.md)。

## 练习任务

1. 阅读本节的订阅对比表，结合自身使用强度选择 ChatGPT / Codex 的套餐档位。
2. 思考：如果你在国内网络环境，订阅套餐与第三方网关哪种更适合？为什么？
3. 画出你自己的"接入模式决策流程图"（订阅 / API / 网关）。

## 验收清单

- [ ] 能说清 Codex 为何"没有独立订阅"，以及 Pro 100 / Pro 200 / Pro 500 的含义与差异。
- [ ] 能说清 Free / Go / Plus / Pro / Business 等 ChatGPT 档位在 Codex 用量上的差异。
- [ ] 能区分"官方订阅 / API Key / 第三方网关"三种模式及各自成本模型。
- [ ] 能说出三条总规则（协议优先、Base URL 层级、排错顺序）。
