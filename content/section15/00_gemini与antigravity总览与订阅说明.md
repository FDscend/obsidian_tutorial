---
tags:
  - tutorial
  - gemini
  - antigravity
  - ai-studio
  - ai
  - subscription
---

# Gemini 与 Google Antigravity 总览与订阅说明

## 学习目标

- 理解 Google AI 开发生态的四个核心入口：**Gemini App**、**Google Antigravity**、**Google AI Studio** 与 **Gemini CLI** 的定位与分工。
- 了解 **Google Antigravity** 的核心能力、多形态入口以及 **Gemini 4** 模型家族（Hydrogen / Neon / Carbon 与 Orchestrator）。
- 掌握 Google 个人订阅（Google AI Plus / Pro / Ultra）、团队/企业方案（Workspace Team / PAYG / GCP PAYG / Gemini Enterprise）以及 Google AI Studio API 的计费模式。
- 理解 Google 生态最具特色的一点：==个人订阅下多个平台之间的额度相互独立，同一份套餐的实际可用额度往往远大于单一平台的字面限额==。
- 掌握"官方订阅 / AI Studio API Key（BYOK）/ GCP 按量 / 第三方网关"几种接入模式的选择方法。

## 前置条件

- 已安装 VS Code 或具备桌面软件安装能力（参考 [section1/02](../section1/02_vscode安装与配置.md)）。
- 已了解 AI 订阅与计费基础（参考 [section9/00](../section9/00_ai订阅与计费模式.md)）及 Google 账号注册与地区注意事项（参考 [section9/01](../section9/01_账号注册与2fa配置.md)）。
- 已了解 Agent 基础与接口三要素（参考 [section10/00](../section10/00_agent基础与接口知识.md)）。

## Google Gemini 生态全景：不只是聊天机器人

与 Anthropic（Claude + Claude Code）或 OpenAI（ChatGPT + Codex）相比，Google 围绕 Gemini 模型构建了一套**覆盖日常问答、Agent 编程、原型调试与云端 API 的多入口生态**。新手最容易混淆它们的边界，先用一张表分清：

| 入口                   | 访问形态                                                         | 核心定位                                                                | 典型场景                                                                        |
| :--------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **Gemini App**         | 网页（[gemini.google.com](https://gemini.google.com)）/ 移动 App | 面向日常的通用对话、深度研究、多模态创作与 Google Workspace 集成        | 资料检索、文档/PDF 总结、图像与视频生成、日常问答                               |
| **Google Antigravity** | 网页版（[antigravity.google.com](https://antigravity.google.com)）/ 桌面 App / 独立 IDE / IDE 扩展 / CLI（`agy`）/ Python SDK | **Google 官方的 AI-first Agent 开发平台**，覆盖本地与云端沙箱的多步骤工程与文档任务 | 代码库重构、多文件协作、终端调试、云端后台跑任务、远程操控本机、内置浏览器操作 |
| **Google AI Studio**   | 网页（[aistudio.google.com](https://aistudio.google.com)）       | 开发者实验场与 **Gemini Developer API** 管理后台                        | 超长上下文调试、Prompt 原型验证、申请与管理 `GEMINI_API_KEY`、查看 API 速率限额 |
| **Gemini CLI**         | 终端 CLI（`@google/gemini-cli`）                                 | 轻量开源命令行 Agent，支持 Google 账号直登或 API Key                    | 终端内的快速脚本生成、文件检索与日常命令行辅助                                  |

> [!tip] 这也是一篇"自我介绍"
> 如果你正在跟着本教程用 AI 协助维护笔记与代码库，**Google Antigravity** 就是 Google 为这类多步骤 Agent 工作流打造的"主力工作台"。它不是简单的侧边栏聊天插件，而是一整套原生围绕 **规划 → 调用工具 → 沙箱执行 → 浏览器验证 → 多 Agent 协作** 设计的开发平台。

### Google Antigravity 的核心能力

与传统代码补全工具不同，Google Antigravity 将 Agent 能力延伸到了整个本地与浏览器工作流：

- **多形态统一体验**：提供免安装的**网页版（`antigravity.google.com`，含云端托管 Remote Agents 与远程控机 Remote Control）**、独立并行桌面应用（**Antigravity App**）、独立编辑器（**Antigravity IDE**）、主流编辑器官方扩展（VS Code / JetBrains / Android Studio / Zed / Xcode 等）、轻量终端（**`agy` CLI**）以及可编程编排的 **Python SDK**。
- **原生自主工具链**：读写与精准编辑文件、在**终端沙箱（Terminal Sandbox）**中安全执行命令、联网检索、读取图文与音视频文档，并支持 **Artifacts（产物文档）** 与变更 diff 预览。
- **内置浏览器子代理**：可直接打开网页、点击交互、填写表单、检查前端页面渲染与截屏验证，省去手工反复切窗口测试的麻烦。
- **多 Agent 与后台自动化**：支持委派专用子代理（Subagents）、在后台运行定时/周期任务（Scheduled Tasks），并可通过 Python 工作流或并行编排处理大型任务。
- **开放自定义体系**：工作区下原生支持 `.agents/` 目录，整合 **Skills（技能）**、**Rules（规则）**、**Hooks（钩子）**、**Plugins（插件市场）** 与 **MCP（Model Context Protocol）**，与本教程前面学到的 Copilot / Claude Code 自定义思路一脉相承。

### Gemini 4 模型家族与 Orchestrator（2027-01-02 快照）

在 Antigravity 中选择模型时，你会看到以化学元素命名的 **Gemini 4** 系列模型及动态编排模式：

| 模型 / 模式           | 定位                                                                                                                                                    | 思考强度                                 | 适用套餐                                                                   |
| :-------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------- | :------------------------------------------------------------------------- |
| **Gemini 4 Hydrogen** | 轻量高速模型，响应极快、额度消耗低；适合日常编辑、终端操作与并行子任务                                                                                  | 支持 `Low` / `Medium` / `High` / `Extra` | **全部套餐**（Free / Plus / 试用版默认模型）                               |
| **Gemini 4 Neon**     | Antigravity 主力旗舰推理与编程模型，在代码质量、STEM 推理与单位任务成本间取得最佳平衡                                                                   | 支持 `Low` / `Medium` / `High` / `Extra` | 付费 **Google AI Pro / Ultra**、Team、PAYG、Enterprise                     |
| **Gemini 4 Carbon**   | 顶级前沿重型模型，面向超长跨度架构规划、复杂跨仓库迁移与极难工程问题                                                                                    | 支持多档深度思考                         | 付费 **Google AI Pro / Ultra**、Team、PAYG、Enterprise（Ultra 额度最充裕） |
| **Orchestrator**      | **动态双模型协作模式**：由旗舰规划模型（如 Neon / Carbon）分析任务并制定计划，交由高速执行模型（如 Hydrogen）落手改代码与跑测试，遇阻再交回规划模型修正 | 自动按阶段调度                           | 付费 **Google AI Pro / Ultra**、Team、PAYG、Enterprise                     |

> [!note] 为什么 Orchestrator 很省额度？
> 如果全程用重型旗舰模型去跑"改十个文件名 + 跑测试 + 修格式"这类机械步骤，额度会很快见底。**Orchestrator** 把"动脑规划"和"动手执行"自动拆给不同模型，既保住了架构判断质量，又显著拉长了单次 5 小时窗口的续航时间。

---

## 订阅方案与计费模式：Google AI / Antigravity / AI Studio

> 📅 数据快照：2027-01-02。以下为美国区官网美元参考价（不含税；不同国家/地区及移动应用商店价格可能不同），具体档位、存储空间、额度与可用地区可能随时调整，请以 [Antigravity Plans 文档](https://antigravity.google/docs/plans.md)、[Google One AI 方案页](https://one.google.com/about/google-ai-plans/) 及 [Gemini API 定价页](https://ai.google.dev/gemini-api/docs/pricing) 为准。

Google 的计费体系分为三大块：**个人订阅（Google One）**、**团队与企业方案（Google Workspace / Cloud）**、以及 **开发者按量 API（Google AI Studio / Vertex AI）**。

### 一、个人方案（Personal Google Account / Google One）

个人 `@gmail.com` 账号通过 **Google One** 订阅 Google AI 套餐，Antigravity、Gemini App 与 AI Studio 的对应权益会直接绑定在该账号上：

| 方案                      | 参考价格                         | Antigravity 额度刷新机制                       | 可用模型（Antigravity）                                      | 附加权益与超额机制                                                                                                                    |
| :------------------------ | :------------------------------- | :--------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| **Free**                  | \$0/月                           | 基础**每周**限额                               | Gemini 4 Hydrogen 等基础模型                                 | 15 GB 云存储；不支持 AI Credits 超额                                                                                                  |
| **Google AI Plus**        | 约 \$4.99/月                     | 基础**每周**限额（Gemini App 约 2x Free）      | Gemini 4 Hydrogen 等基础模型（Antigravity 仍为 Starter 级）  | 400 GB 云存储；不支持 Antigravity AI Credits 超额                                                                                     |
| **Google AI Pro**         | \$19.99/月（年付约 \$199.99/年） | **每 5 小时刷新** + 更高**每周**上限           | **Neon / Carbon / Hydrogen / Orchestrator** + 合作第三方模型 | 大容量 Google One 云存储；支持开启 **Google One AI Credits** 超额续用；附带 AI Studio / Google Cloud 月度开发额度（以当期权益页为准） |
| **Google AI Ultra (5x)**  | 约 \$99.99/月起                  | Pro 的 **5x** 额度（5 小时与每周上限同步放大） | 全部前沿 Gemini 模型 + Orchestrator + 合作第三方模型         | 大容量云存储（如 20 TB 起）、YouTube Premium 等全家桶权益 + 更高月度开发额度 + AI Credits 超额                                        |
| **Google AI Ultra (20x)** | 约 \$199.99/月起                 | Pro 的 **20x** 额度（面向全天候重度开发者）    | 同上，顶级速率与优先体验                                     | 同上，最高档个人配额与云端额度                                                                                                        |

> [!warning] 试用版 Pro 与正式付费 Pro 的区别
> 通过促销活动获得的**免费试用版 Google AI Pro**，在 Antigravity 中通常仍受限于较低额度与基础模型（例如无法使用 Gemini 4 Neon / Carbon），只有**正式付费的 Google AI Pro / Ultra** 才会完整解锁旗舰模型与第三方合作模型。

### 二、团队、企业与按量方案（Google Workspace / Google Cloud）

如果你使用的是公司或学校域名的 **Google Workspace** 账号，或者希望纯按量走云账单，Google 提供以下方案：

| 方案                                     | 参考价格                               | 适用对象                       | 计费与额度模型                                                                                                                | 第三方模型支持                                                           |
| :--------------------------------------- | :------------------------------------- | :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **Antigravity Starter Quota**            | \$0（未分配席位的 Workspace 账号默认） | 体验测试                       | 有限起步额度（受管理员开关控制）                                                                                              | 不包含                                                                   |
| **Team Standard**（Gemini for business） | 年付 \$20/席/月；月付 \$25/席/月       | 1–200 席中小团队               | 每席基准 Gemini 额度（约 1x Pro，**按席独立、非全员池化**），在 Gemini for business 产品与 Antigravity 间共享；可开 PAYG 超额 | 需管理员开启组织 PAYG AI Credits（按 API 单价另计）                      |
| **Team Premium**（Gemini for business）  | 年付 \$100/席/月；月付 \$125/席/月     | 重度团队（可与 Standard 混配） | 每席 **5x Team Standard** 基准额度（按席独立）；可开 PAYG 超额                                                                | 同上，需开启组织 PAYG                                                    |
| **Workspace Pay-As-You-Go (PAYG)**       | 无固定席位月费，纯按量                 | 1 席以上 Workspace 组织        | 无内置基准额度，全部用量按 API 单价从组织预付 AI Credits 扣除                                                                 | 非 Starter 版 Workspace 开启后可用（Business/Enterprise Starter 不可用） |
| **GCP Project Pay As You Go**            | 纯按 token 计费                        | 自有 Google Cloud 项目的开发者 | 绑定 GCP 项目与 Vertex AI API，无内置额度，遵循 GCP 服务条款、关闭遥测                                                        | 需在该 GCP 项目的 Model Garden 中启用                                    |
| **Gemini Enterprise**                    | 联系销售（约 \$30/席/月起，年付）      | 中大型企业                     | 席位许可 + **组织池化额度**（或 PAYG 版），含企业级数据合规、审计、SSO 与管理员细粒度控制                                     | 由企业管理员与账单策略统一管控                                           |

> [!important] 个人账号与 Google Workspace 账号的计费规则绝不能混为一谈
>
> - **Google Workspace（Team / Workspace PAYG）不适用个人版的 5 小时 / 每周重置规则**，也不会在界面显示倒计时进度条。
> - Workspace 账号**不能**去 `one.google.com/ai/credits` 购买个人 Google One AI Credits，CLI 的 `/credits` 购买链接也**仅适用于个人账号**。
> - Workspace 账号的权限、模型白名单、预付 AI Credits 与消费上限均由管理员在 **Gemini Admin Console**（`gemini.admin.google.com`）与 **Google Admin Console**（`admin.google.com`）统一管理。
> - 独立的 **Antigravity IDE** 目前仅支持个人 Google 账号；Workspace / 企业用户请使用 **Antigravity App**、**`agy` CLI** 或 **官方 IDE 扩展**。

### 三、Google AI Studio 与 Gemini Developer API 计费

Google AI Studio 是直接调用 Gemini API 的开发者入口，采用**免费档 + 按量付费档（Pay-as-you-go / 预付分档）** 两套机制：

| 维度         | Free Tier（免费档）                                                        | Paid Tier（付费档：Tier 1 / 2 / 3）                                                         |
| :----------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **费用**     | **\$0**（支持轻量及部分标准模型的免费调用）                                | 按百万 token（MTok）计费，输入、输出（含思考 token）分别计价                                |
| **速率限制** | 较严格的 RPM / TPM / RPD（每日限额于太平洋时间午夜重置）                   | 绑定账单即升级，随累计消费自动提升至 Tier 1 / 2 / 3，限额大幅放宽                           |
| **数据隐私** | ==输入与输出可能被 Google 用于改进产品==（**切勿提交敏感代码或隐私数据**） | **数据不用于训练或改进 Google 产品**                                                        |
| **高级特性** | 基础调用与 Playground 调试                                                 | 完整旗舰模型、**Context Caching（上下文缓存省费）**、**Batch API（异步批处理享 5 折优惠）** |

> [!tip] 限额归属对象
> Gemini API 的速率限制（RPM / TPM / RPD）是**按 Google Cloud 项目（Project）计算**的，而不是按单个 API Key 计算——在同一个项目里创建 5 个 Key，它们共享同一套速率上限。

---

## 核心特色：多平台额度不共享——同一份订阅，用出超额价值

这是 Google 生态与 Claude、ChatGPT 相比**最容易被忽略、但性价比极高**的机制。

先对比三家源厂的个人订阅额度逻辑：

- **Claude（section13）**：Claude 网页版、Desktop 与 Claude Code **共用同一套** 5 小时与每周限额。
- **ChatGPT / Codex（section14）**：Pro 与 Business（以及逐步推送中的 Plus）在 ChatGPT 与 Codex 之间**共享同一套**限额。
- **Google AI Pro / Ultra（个人订阅）**：你的订阅身份是账号级的"通行证"，但 ==Google 旗下几个主要产品入口各自维护独立的后端计量器（Quota Meter），额度并不互通扣减==！

```mermaid
flowchart TD
    S["同一份个人订阅<br/>Google AI Pro / Ultra"]
    S --> A["Gemini App<br/>网页 / 移动端<br/>独立 5h/周计算量限额"]
    S --> B["Google Antigravity<br/>App / IDE / 扩展 / agy CLI<br/>独立 5h/周 Agent 配额池"]
    S --> C["Google AI Studio<br/>Playground / Build<br/>独立每日限额 + 月度开发额度"]
    S --> D["Gemini CLI / Code Assist<br/>个人账号登录<br/>独立每日请求数上限（RPD）"]
```

### 各入口独立计量对照表（个人 Google AI Pro 为例）

| 入口                                               | 计量方式与刷新节奏                                                                                       | 与其他入口是否互相扣减？                                                          | 最佳分工建议                                                                 |
| :------------------------------------------------- | :------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| **Google Antigravity**（App / IDE / 扩展 / `agy`） | 内部按模型成本折算共享池；**5 小时 + 每周刷新**                                                          | 仅在 Antigravity 各客户端之间共享；**不扣减** Gemini App / AI Studio / Gemini CLI | 承接主力工程开发、多文件重构、终端测试、浏览器联调                           |
| **Gemini App**（`gemini.google.com`）              | 基于计算复杂度的动态限额；**5 小时 + 每周刷新**                                                          | **独立计量**，不消耗 Antigravity 额度                                             | 承接长文资料阅读、Deep Research 调研、方案讨论、图文/视频生成                |
| **Google AI Studio**（`aistudio.google.com`）      | 网页端 **每日额度**（太平洋时间午夜重置）+ Pro/Ultra 附赠月度 API 额度                                   | **独立计量**，不消耗 Antigravity 或 Gemini App 额度                               | 承接超长上下文一次性分析（整本 PDF/代码库）、Prompt 调优、免费/低价 API 试验 |
| **Gemini CLI**（个人账号登录）                     | 按**每日请求次数（RPD）**计量（参考快照：Free 约 1,000 次/天、Pro 约 1,500 次/天、Ultra 约 2,000 次/天） | **独立计量**，不消耗 Antigravity 额度                                             | 承接轻量命令行问答、日志分析、单次脚本生成                                   |

> [!example] 真实场景算一笔账
> 假设你只花 **\$19.99/月** 订阅了个人 **Google AI Pro**：
>
> 1. 上午用 **Antigravity** 跑大型仓库改造，即便把 Antigravity 的 5 小时窗口跑满，你也完全不必干等刷新；
> 2. 这时打开 **Gemini App** 继续做架构调研和文档润色，额度是满的；
> 3. 把一份几百页的规范 PDF 丢进 **Google AI Studio** 提取要点，走的是 AI Studio 独立的每日额度；
> 4. 在终端顺手跑几个日志排查命令，用 **Gemini CLI** 的 1,500 次/天额度，依然互不干扰。
>
> **结论**：只要学会按场景分流，==买同一份 Google AI Pro 套餐，实际能调动的总计算量远大于单一平台字面标称的限额==，再加上附带的 Google One 大容量云盘，综合性价比在源厂直营套餐中非常突出。

> [!warning] 两个边界别搞错
>
> 1. **Antigravity 内部是共享的**：你在 Antigravity App、Antigravity IDE 扩展和 `agy` CLI 里登录同一个个人账号，它们消耗的是**同一份 Antigravity 额度池**。
> 2. **Workspace 团队版口径不同**：Google Workspace 的 **Team Standard / Team Premium** 套餐属于企业共享配额体系，Gemini for business 产品与 Antigravity 共用该席位的基准配额，不能把个人版的"多入口独立计量"直接套用到 Workspace 团队账号上。

---

## Gemini / Antigravity 的接入模式怎么选

延续 [section13](../section13/00_claude_code总览与订阅说明.md) 与 [section14](../section14/00_codex总览与订阅说明.md) 的分类框架，Google 生态共有四种常见接入路径：

| 接入模式                      | 典型场景                                     | 需要什么                                         | 成本模型                                                                                  |
| :---------------------------- | :------------------------------------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------------- |
| **官方个人/团队订阅**         | 日常开发、开箱即用、多入口联动               | Google 账号直接登录（Free / Pro / Ultra / Team） | 固定月费，多入口各自有限额（个人版）                                                      |
| **AI Studio API Key（BYOK）** | 个人账号按量补位、自动化脚本、接第三方客户端 | AI Studio 生成的 `GEMINI_API_KEY`                | 免费档（有隐私与速率限制）或按 token 付费                                                 |
| **GCP Vertex AI（PAYG）**     | 团队合规开发、企业级数据保护、云账单统一结算 | GCP 项目 ID + 启用 Vertex AI API + IAM 权限      | 纯按 token 计费，无内置额度，遵循 GCP 条款                                                |
| **第三方网关**                | 受限网络直连、统一路由多厂商模型             | 网关 Base URL + Key + 匹配的模型名               | 网关定价，风险与稳定性自评（见 [section9/03](../section9/03_平台选购_官方聚合与中转.md)） |

> 三条总规则依然适用：
>
> 1. **先看"客户端协议"，再看"模型名"** —— Gemini 既有原生协议（`generativelanguage.googleapis.com`），也提供官方 OpenAI 兼容端点，配置客户端前务必确认走哪一套。
> 2. **Base URL 与 Endpoint 分开理解** —— 别把完整接口路径贴进 Base URL 字段。
> 3. **排错顺序固定** —— 网络连通性与地区 → 鉴权 → Endpoint → 请求体 Schema → 模型名。

---

## 如何查看当前订阅与额度状态

- **Antigravity App**：打开 **Settings → Models & Usage**，或在模型选择器中点击 **View Usage**（个人账号可见 5 小时/周限额及 AI Credits 开关；Workspace 账号可见团队配额或 Workspace AI Credits 摘要）。
- **Antigravity CLI（`agy`）**：在交互界面中输入 `/usage` 查看当前套餐与配额状态；个人账号还可输入 `/credits` 管理 Google One AI Credits。
- **Google AI Studio**：打开 [Rate Limit Dashboard](https://aistudio.google.com/rate-limit) 查看当前项目各模型的实时 RPM / TPM / RPD 消耗与付费档位。
- **Google One 订阅页**：访问 [one.google.com](https://one.google.com) 查看当前个人 AI 套餐档位、存储空间与账单周期。

## 参考来源（2027-01-02）

- [Google Antigravity 官方文档：Plans & Quotas](https://antigravity.google/docs/plans.md)
- [Google Antigravity 官方文档：Models & Thinking Levels](https://antigravity.google/docs/models.md)
- [Google Antigravity 官方文档：Google Workspace Accounts](https://antigravity.google/docs/workspace.md)
- [Google Antigravity 官方文档：Pay As You Go](https://antigravity.google/docs/pay-as-you-go.md)
- [Google Antigravity 官方更新日志：Changelog](https://antigravity.google/docs/changelog.md)
- [Google One：Google AI 订阅方案](https://one.google.com/about/google-ai-plans/)
- [Google AI for Developers：Gemini API 定价与速率限制](https://ai.google.dev/gemini-api/docs/pricing)

## 章节结构

| 文件 | 内容                                | 说明                                                                                 |
| :--- | :---------------------------------- | :----------------------------------------------------------------------------------- |
| 00   | 总览与订阅说明（本节）              | Gemini 生态全景、Antigravity 与 Gemini 4 模型、订阅与计费、多平台独立额度机制        |
| 01   | Antigravity 与 AI Studio 安装与配置 | 多形态入口选型、安装登录、BYOK、`.agents/` 自定义体系与 AI Studio 上手               |
| 02   | 网络代理与多接口接入                | System Proxy 自动识别（免手动配置）、Linux/CLI 代理补充、OpenAI 兼容端点与第三方网关 |

> Claude Code 见 [section13](../section13/)，OpenAI Codex 见 [section14](../section14/)。通用接口协议选择与排错矩阵见 [section10/01](../section10/01_接口模式选择与排错.md)。

## 练习任务

1. 对照本节的生态全景表，梳理你日常工作中哪些任务适合交给 **Antigravity**，哪些更适合分流给 **Gemini App**、**Google AI Studio** 或 **Gemini CLI**。
2. 结合自己的使用强度，判断当前更适合 Free、Google AI Pro（\$19.99/月）、Ultra 还是 AI Studio 按量付费，并写下理由。
3. 登录 [aistudio.google.com](https://aistudio.google.com)，找到 Rate Limit 面板，观察 Free Tier 下不同模型的 RPM 与 RPD 上限。

## 验收清单

- [ ] 能分清 Gemini App、Google Antigravity、Google AI Studio、Gemini CLI 四个入口的定位。
- [ ] 能说出 Gemini 4 Hydrogen / Neon / Carbon 与 Orchestrator 的分工差异。
- [ ] 能说清个人 Google AI Pro / Ultra 与 Google Workspace Team / PAYG 在计费与额度规则上的核心区别。
- [ ] 能解释为什么购买同一份个人 Google AI Pro 套餐时，多平台配合使用的实际额度大于单一平台字面限额。
- [ ] 能说明 Google AI Studio 免费档与付费档在数据隐私上的关键红线。
