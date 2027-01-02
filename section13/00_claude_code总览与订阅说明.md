---
tags:
  - tutorial
  - vscode
  - claude
  - ai
  - subscription
---

# Claude Code 总览与订阅说明

## 学习目标

- 了解 Claude Code 是什么，以及它在 VS Code 中的核心能力。
- 掌握 Claude（Anthropic）的官方订阅方案与价格。
- 掌握"订阅套餐 / API Key / 第三方网关"三种接入模式的区别与选择方法。
- 了解本节各章节的学习路径与前置依赖。

## 前置条件

- 已安装 VS Code（参考 [section1/02](../section1/02_vscode安装与配置.md)）。
- 已了解 Agent 基础（参考 [section10/00](../section10/00_agent基础与接口知识.md)）。
- 已了解 Copilot 基础（参考 [section11/00](../section11/00_copilot基础与订阅说明.md)）。
- 具备基本的文件操作与 Markdown 编辑能力。

## Claude Code 是什么

Claude Code 是 Anthropic 推出的 **Agent 化编程工具**，是目前最主流的 Agent 化编程工具之一。与传统"逐行补全 + 对话问答"不同，它可以在终端或 IDE 中**自主完成多步骤任务**：读取代码、搜索文件、执行命令、修改文件、运行测试、提交 PR 等。

> 本教程聚焦 **VS Code 环境**：Claude Code 有官方 VS Code 扩展，也支持终端 CLI 工作流。

### 核心能力

- 阅读与搜索代码库
- 修改多个文件、执行重构
- 运行终端命令与测试
- 自动修复错误并迭代
- 通过 MCP 接入外部工具（数据库、浏览器等）

## 订阅方案：Claude（Anthropic）

> 📅 数据快照：2027-01-01。以下为官网美元价格（网页订阅、不含税；移动端与地区价格可能不同），价格与档位可能调整，请以 [官方定价页](https://claude.com/pricing) 为准。

### 个人方案

| 方案      | 价格                                   | 适用对象         | 主要特性                                                                                                                                                 |
| :-------- | :------------------------------------- | :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Free**  | \$0/月                                 | 所有用户         | Claude.ai 基础使用；**不含 Claude Code**                                                                                                                 |
| **Pro**   | \$20/月（年付 \$200 一次性支付，约 \$17/月） | 个人开发者 / 日常使用 | **包含 Claude Code**；每 5 小时会话限额 + 每周限额；Fable 需用 usage credits；**无月度 API 额度**                                                      |
| **Max**   | \$100/月（仅月付）                     | 重度用户         | Pro 全部能力 + **5x Pro 用量**（每 5 小时和每周）；Fable 包含，最多可用至每周额度的 50%；每月 **\$100 Claude Platform API 额度**；优先体验新功能        |
| **Ultra** | \$200/月（仅月付；原 Max 20x）         | 极限用户         | Max 全部能力 + **10x Pro 每周用量**；验证账户**无 5 小时限制**（未验证有临时限制）；Fable 包含，最多可用至每周额度的 50%；每月 **\$200 API 额度**；优先体验新功能 |

### 团队 / 企业方案

| 方案              | 价格                                      | 适用对象 | 说明                                                                                                                                                                                                                               |
| :---------------- | :---------------------------------------- | :------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Team Standard** | \$25/席/月；年付 \$20/席/月               | 小团队   | 2 席起、最多 150 席；每 5 小时会话额度为 **1.25x Pro**，另有每周限额；**包含 Claude Code**；每月 \$20/席 API 额度（全员池化，上限 \$500/月）                                                                                    |
| **Team Premium**  | \$125/席/月；年付 \$100/席/月             | 团队     | 同上；每 5 小时会话额度为 **6.25x Pro**，另有每周限额；**包含 Claude Code**；每月 \$100/席 API 额度（全员池化，上限 \$500/月）                                                                                                  |
| **Enterprise**    | 联系销售（可自购，或由销售协助）           | 大型组织 | 统一 Enterprise 席位，按年计费；席位费只含访问，Claude / Claude Code / Cowork 用量另按 API 标准价计费；无席位级用量上限；自购 20 席起，销售协助 50 席起；含审计日志、SCIM、EKM、合规 API 等企业能力 |

> 💡 **常见误区**：**Team Standard 同样包含 Claude Code**，并非只有 Premium 才有。需要给团队成员用 Claude Code 时，预算优先可选 Standard，重度成员再分配 Premium 席位。
>
> ⚠️ Team 的价格、用量和适用地区可能调整；Team 套餐支持购买 usage credits 在触顶后继续使用，Enterprise 的用量则按 API 标准价单独计费。

### Claude 订阅要点（2027-01-01 核对）

- **Max 5x / Max 20x 已更名**：自 2026-10-30 起，原 **Max 5x** 简称为 **Max**（\$100/月），原 **Max 20x** 更名为 **Ultra**（\$200/月，价格不变）；现有 Max 20x 订阅自动迁移为 Ultra。当前个人档位为 **Free / Pro / Max / Ultra**。
- **Max 与 Ultra 的用量口径不同**：Max 为 Pro 的 **5x**（每 5 小时和每周均有额度）；Ultra 为 Pro 的 **10x 每周额度**，且验证账户无 5 小时限制（未验证前仍有临时限制）。
- **月度 API 额度 ≠ Agent SDK 信用额度**：Max（\$100/月）、Ultra（\$200/月）与 Team（Standard \$20/席、Premium \$100/席，池化上限 \$500/月）可在 Claude Console 领取月度 API 额度，适用于 Claude Platform 的 Claude API、Managed Agents、Claude Agent SDK 等；**不适用于**交互式 Claude Code，也不能抵扣 Claude / Claude Code 的额外用量。Pro、Free、Enterprise 不在此额度范围内。
- **Pro 的用量与追加**：Pro 有 5 小时会话限额和每周限额，触顶后可购买 usage credits 继续使用；Pro 没有月度 API 额度。
- **用量跨端共享**：Claude 应用、Claude Code、Claude Desktop 等共用同一套套餐限额；部分 Team 套餐还有团队级共享日/周上限。

> 💡 **选择建议**：轻度尝试 / 日常用 **Pro**（\$20/月，年付约 \$17/月）；每天长时间跑 Claude Code 选 **Max**（\$100/月）；长任务、并行任务或经常撞周限额选 **Ultra**（\$200/月）；团队按席位选 **Team Standard / Premium**（都包含 Claude Code）；大型组织按实际消耗选 **Enterprise**；纯 API 开发场景按量付费更划算。

### 参考来源（2027-01-01）

- [Claude 官方定价页](https://claude.com/pricing)
- [Claude Help Center：What is the Ultra plan?](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan)
- [Claude Help Center：What is the Team plan?](https://support.claude.com/en/articles/9266767-what-is-the-claude-team-plan)
- [Claude Help Center：Monthly API credits for Max, Ultra, and Team plans](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans)
- [Claude Help Center：What is the Enterprise plan?](https://support.claude.com/en/articles/9797531-what-is-the-enterprise-plan)

## Claude Code 的三种接入模式怎么选

| 接入模式       | 典型场景             | 需要什么                           | 成本模型                |
| :------------- | :------------------- | :--------------------------------- | :---------------------- |
| **官方订阅**   | 日常使用、开箱即用   | Claude 账号登录                    | 固定月费，有限额        |
| **API Key**    | 按量计费、自动化     | Anthropic 平台 API Key             | 按 token 计费，无硬上限 |
| **第三方网关** | 国内直连、多模型切换 | 网关 Base URL + Key + 匹配的模型名 | 网关定价，通常更便宜    |

> 三条总规则：
>
> 1. **先看"客户端协议"，再看"模型名"** —— 不是模型决定接口，而是客户端使用的协议决定接口。
> 2. **Base URL 与 Endpoint 分开理解** —— 大多数配置项要求填 Base URL（通常到 `/v1` 或域名根），不是完整接口路径。
> 3. **排错顺序固定** —— 网络连通性 → 鉴权 → Endpoint → 请求体 Schema → 模型名。

## 如何查看当前订阅状态

### Claude

- 在 Claude Code 内输入 `/status` 或 `/usage` 查看当前会话额度与用量。
- 网页端登录 [claude.ai](https://claude.ai) → 账户设置查看订阅档位。

## 章节结构

| 文件 | 内容                         | 说明                                                           |
| :--- | :--------------------------- | :------------------------------------------------------------- |
| 00   | 本节导读与订阅说明           | 总览、Claude 订阅方案、接入模式选择                            |
| 01   | Claude Code 安装与配置       | VS Code 扩展、两层配置（VS Code / `~/.claude/`）、三种鉴权方式 |
| 02   | Claude Code 网络代理与网关   | Claude 侧代理配置、第三方网关接入                              |

> OpenAI Codex 见 [section14](../section14/)，Gemini 与 Google Antigravity 见 [section15](../section15/)。接口模式选择与排错（三类协议对比、错误矩阵、排查顺序）见 [section10/01](../section10/01_接口模式选择与排错.md)。

## 练习任务

1. 阅读本节的订阅对比表，结合自身使用强度选择 Claude 的套餐档位。
2. 思考：如果你在国内网络环境，订阅套餐与第三方网关哪种更适合？为什么？
3. 画出你自己的"接入模式决策流程图"（订阅 / API / 网关）。

## 验收清单

- [ ] 能说清 Claude Pro、Max、Ultra 的区别与价格。
- [ ] 能说清 Team Standard 与 Team Premium 的价格、用量与 API 额度差异（两者都包含 Claude Code）。
- [ ] 能区分"官方订阅 / API Key / 第三方网关"三种模式及各自成本模型。
- [ ] 能说出三条总规则（协议优先、Base URL 层级、排错顺序）。
