---
tags:
  - changelog
  - appendix
---

# 更新日志

## 2027-01-02 (第 20 次)

### 新增

- **section15/**：新增 **Gemini 与 Google Antigravity** 独立章节（参考 section13 / section14 三篇结构），共 3 个文档：
  - **section15/00_gemini与antigravity总览与订阅说明.md**：Google Gemini 生态全景（Gemini App / Google Antigravity / Google AI Studio / Gemini CLI）、Antigravity 核心能力与 Gemini 4 模型家族（Hydrogen / Neon / Carbon / Orchestrator）、2027-01-02 个人订阅（Free / Google AI Plus / Pro / Ultra 5x & 20x）、团队与企业方案（Workspace Team Standard & Premium / Workspace PAYG / GCP Project PAYG / Gemini Enterprise）与 AI Studio Free / Paid Tier 计费对比，重点解析**个人订阅下多平台额度不共享**的实际超额价值与 Workspace 边界。
  - **section15/01_antigravity与ai_studio安装与配置.md**：Antigravity 六种形态选型（含网页版 `antigravity.google.com` 的 Remote Agents / Remote Control、桌面 App / 官方 IDE 扩展 / 独立 IDE / `agy` CLI / Python SDK）、安装与登录、个人账号 BYOK（自带 AI Studio API Key）、模型与思考深度搭配、沙箱安全权限、`.agents/` 自定义体系，以及 Google AI Studio Playground、Key 管理与免费档隐私红线。
  - **section15/02_antigravity网络代理与多接口接入.md**：结合官方更新日志核实 **System Proxy 自动识别**的起始版本（App `v2.39.0` / CLI `v1.5.25`–`v1.6.2`）、网页版免本地代理特性、Linux / VS Code 扩展代理补充、Google 地区可用性排坑，以及 Gemini 原生接口、官方 OpenAI 兼容端点、GCP Vertex AI 与第三方网关接入检查表。

### 变更

- 同步更新 `README.md`、`.github/workflows/sync-main-to-v5.yml`、section0 导读与学习路径、课程地图（`section5/01` 与 `教程课程地图.canvas`）、Bases 示例（`section6/01`）、Quartz 部署文档（`section8/03`、`section8/04`、`.doc/Quartz部署操作手册.md`）、`section9` / `section10` / `section13` / `section14` 交叉链接、附录术语表（`appendix/A`）、FAQ（`appendix/B`）与 `.doc/教程项目总规划.md`。

---

## 2027-01-01 (第 19 次)

### 变更

- 按 2027-01-01 官方页面与帮助中心快照，更新 Claude（Anthropic）与 ChatGPT / Codex（OpenAI）的订阅方案、价格、限额与额度说明。
- **section13/00_claude_code总览与订阅说明.md**：
  - 个人方案改为 **Free / Pro / Max / Ultra**：Max 5x 已简称 Max（\$100/月，5x Pro 用量）；Max 20x 已更名 Ultra（\$200/月，10x Pro 每周用量、验证账户无 5 小时限制）；Pro 为 \$20/月（年付 \$200，约 \$17/月）。
  - 修正 Team 方案：Team Standard \$25/席/月（年付 \$20）与 Team Premium \$125/席/月（年付 \$100）**均包含 Claude Code**，最少 2 席；用量与月度 API 额度同步更新（Standard \$20/席、Premium \$100/席，池化上限 \$500/月）。
  - 移除已失效的“Agent SDK 信用额度”说明，改为 **Claude Platform 月度 API 额度**（仅 Max / Ultra / Team，不适用于交互式 Claude Code）；补充 Enterprise 按年计费、席位费 + API 用量另计与席位起订量说明。
  - 内置“数据快照：2027-01-01”与官方参考来源。
- **section14/00_codex总览与订阅说明.md**：
  - 个人方案更新为 **Free / Go / Plus / Pro 100 / Pro 200 / Pro 500**：Pro 三档为 \$100 / \$200 / \$500 每月，均含 ChatGPT + Codex 共享周额度、无 5 小时限制，档位越高额度与 Ultrafast 模型范围越大，分别含 \$100 / \$200 / \$500 月度 API credits。
  - Business 更新为 **Standard / Premium** 两类席位：Standard \$25/席/月（年付 \$20）、Premium \$125/席/月（年付 \$100）；共享用量、工作区 credits、月度 API credits 与 Seat 级限额同步更新。
  - 补充 Enterprise / Edu 定制合同、credit-based / token-based 计费说明，以及 2027-01-01 官方参考来源。
- **section13/01**、**section14/01**、**appendix/B_常见问题FAQ.md**：同步套餐名称、订阅方案问答与 Codex 用量耗尽说明，移除过时的 Pro 5x / Pro 20x、Team Standard 不含 Claude Code、Agent SDK 信用额度等表述。
- **.doc/教程项目总规划.md**：记录本次数据更新。

---

## 2026-12-30 (第 18 次)

### 变更

- 章节拆分：原 `section13/`（Claude Code 与 Codex 多模型接入）拆分为 **section13（Claude Code）** 与 **section14（OpenAI Codex）** 两章。
- **section13/**（Claude Code）：`00_claude_code总览与订阅说明.md`、`01_claude_code在vscode中的安装与配置.md`、`02_claude_code网络代理与第三方网关接入.md`。
- **section14/**（OpenAI Codex）：`00_codex总览与订阅说明.md`、`01_codex在vscode中的安装与配置.md`、`02_codex网络代理与第三方网关接入.md`。原 `00` 与 `03` 中的 Codex 订阅、代理与 Provider 内容迁入本节。
- 同步更新 `README.md`、section0 导读 / 学习路径、课程地图（`section5/01` 与 `教程课程地图.canvas`）、Bases 示例、Quartz 部署教程与 `sync-main-to-v5.yml`、FAQ、总规划与全库交叉链接。
- 精简总览：删除 section13/00 与 section14/00 的“与其他 Agent 工具的定位”跨章节对比小节，并移除学习目标与前置条件中的对应提示。

---

## 2026-12-30 (第 17 次)

### 变更

- **section9/03_平台选购_官方聚合与中转.md**：按 2026-12-30 官方页面快照、仅聚焦 \$10 档更新 OpenCode Go 与 CommandCode GOAT 案例表——OpenCode Go 为 Go \$10/月，额度按模型给出（\$15–\$200/月，5 小时上限为月度额度的 20%、周上限 50%）；CommandCode GOAT 为 \$10/月 + processing fee、最高 \$100/月等价额度（最高 10 倍，5 小时最高 \$20、7 天最高 \$50），按模型分档 \$10–\$100。同步更新请求量估算、模型覆盖与高级模型门槛、支付方式、稳定性、Gift Go 礼品订阅与 API 客户端说明，并重写快照观察与警示。补充额度动态：CommandCode GOAT 部分高级模型额度下调（Gemini 3.8 Flash 由 \$47 降至 \$20，\$40 为限时至 12/31；GPT 模型由约 \$60 降至约 \$20），逐模型对比后 OpenCode Go \$10 档在核心开放模型上整体反超，并同步修正 GOAT 高级模型覆盖与稳定性口径。

---

## 2026-11-17 (第 16 次)

### 变更

- 修正 MCP 配置文件位置与格式：`.vscode/mcp.json`（本地 harness，顶层 `servers`，`type: stdio`）与仓库根 `.mcp.json`（Copilot harness，顶层 `mcpServers`，`type: local`）的差异，补充个人配置 `~/.copilot/mcp-config.json`。
- **section11/03_skill与mcp基础.md**：新增"MCP 配置放在哪个文件"对照表；配置方式扩为三种（扩展市场 / Agent Customizations 编辑器 / 手动编辑）；示例从 `{"mcp":{"servers":…}}` 改为原生 `mcpServers` 格式；修正失效包名——`@tavily/mcp` → `tavily-mcp`、`@modelcontextprotocol/server-git` → `uvx mcp-server-git`；补充 FAQ 与 MCP 配置参考链接。
- **section12/02_copilot案例_tavily_mcp搜索.md**：第 3 步改为按 harness 选择 `.mcp.json` 或 `.vscode/mcp.json` 的完整示例，并修正 Tavily 包名与环境变量用法。
- **section11/00**、**appendix/A_术语表.md**、**appendix/B_常见问题FAQ.md**：同步 MCP 配置位置表述，新增 `.mcp.json` / `mcp-config.json` / `.vscode/mcp.json` / Harness 词条与对应 FAQ。

---

## 2026-11-17 (第 15 次)

### 新增

- **section11/00_copilot基础与订阅说明.md**：新增"第 0 步：确认会话目标（Harness）"，包含 Chat 面板底部切换菜单截图（`section11/image/00_copilot基础与订阅说明/harness.png`）、五种选项说明、自定义文件支持矩阵、`Review Migrations` 提示解释、默认 harness 设置，以及对应 FAQ。

### 变更

- **section11/02**、**section11/03**、**section12/01**、**section12/02**：把"切到 Local 练习"的说法改为指向新的切换说明小节，并统一镜头位置描述为 Chat 面板底部。

---

## 2026-11-16 (第 14 次)

### 变更

- 补充 Prompt 文件的 harness 适用说明：`.prompt.md` 仅由 **Local** harness 加载，Copilot harness 不再读取；Local 将于 2027 年 2 月前移除，替代方案为 Agent Skill。
- **section11/02_copilot_instruction与prompt入门.md**：Prompt 部分新增警告块、对比表“适用 harness”行、FAQ 与迁移说明。
- **section12/01_copilot案例_prompt设计与复用.md**、**section12/02_copilot案例_tavily_mcp搜索.md**：案例开头与 Prompt 步骤补充 Local 限制，并给出改写为 Skill 的方法。
- **section11/03_skill与mcp基础.md**、**section12/03_copilot案例_skill制作与安装.md**、**section12/04_开源skill检索与接入.md**、**appendix/A_术语表.md**：同步修正“Prompt 文件在所有会话的 `/` 菜单中可见”的过时表述。

---

## 2026-10-13 (第 13 次)

### 新增

- **section9/**：新增"AI 订阅与账号准备"章节，共 4 个文档：
  - **section9/00_ai订阅与计费模式.md**：套餐订阅与 API 按量计费、token / 额度 / 限额 / 窗口 / 倍率术语、源厂 / 聚合 / 中转三层供应链、成本估算方法与消费策略。
  - **section9/01_账号注册与2fa配置.md**：账号体系总览、2FA 与 TOTP 原理、Microsoft Authenticator 配置、Google 账号注册（含 +86 手机号注意点）、ChatGPT / Claude 登录与 2FA 绑定。
  - **section9/02_支付渠道与订阅下单.md**：六条支付路径（海外信用卡 / App Store 礼品卡 / Google Play / 国内卡 + 商店 / PayPal 国区银联卡 / 第三方代充）、免税州地址、Session Token 风险与代充风险分层、下单检查清单。
  - **section9/03_平台选购_官方聚合与中转.md**：四类供给对比、聚合平台六维评估法、OpenCode Go 与 CommandCode GOAT 案例（2026-10 快照）、中转站低价来源与验证方法。

### 变更

- 章节重排：新增 section9（AI 订阅与账号准备），原 section9（Agent 基础）、section10（VS Code Copilot 基础）、section11（Copilot 实战案例）、section12（Claude Code 与 Codex）顺延为 **section10–section13**。
- 同步更新 `README.md`、section0 导读 / 学习路径、课程地图（`section5/01` 与 `教程课程地图.canvas`）、Bases 教程示例、Quartz 部署教程与 `sync-main-to-v5.yml`、FAQ（新增"AI 订阅与账号"一节）、术语表（新增"AI 服务与订阅相关"一节）、总规划与全库交叉链接。

---

## 2026-08-03 (第 12 次)

### 新增

- **section8/05_站点自定义_字体配置.md**：站点字体配置教程（以霞鹜文楷 LXGW WenKai 为例），覆盖字体配置链路解析、CDN 引入（`Head.tsx` 注入 + `custom.scss` 变量覆盖 + `quartz.config.yaml` 配置）、本地构建验证与发布流程，以及 `@import` 打包报错、`og-image` 网络依赖、字体子集按需加载等常见坑。

### 变更

- section8 导读表、总规划与 `02_配置与本地构建` 交叉链接同步补充字体配置指引。

---

## 2026-08-03 (第 11 次)

### 变更

- 将原 `section10/`（Copilot 知识 + 案例混合）拆分为两个章节：**section10（Copilot 知识基础，00–03）** 与 **section11（Copilot 实战案例，00–04）**。
- 原 `section11/`（Claude Code 与 Codex）顺延为 **section12/**。
- 同步更新 `README.md`、学习路径、FAQ、课程地图、同步工作流与各章节交叉链接。

---

## 2026-08-03 (第 10 次)

### 新增

- **section9/04_运行环境_powershell7安装.md**：PowerShell 7（pwsh）安装与配置，涵盖 Windows PowerShell 5.1 与 7 的区别、winget / MSI 安装、验证，以及把 VS Code 默认终端切换为 pwsh 的配置。

### 变更

- `section9` 运行环境补齐 PowerShell 7；`README.md`、学习路径、总规划与交叉链接同步补充。

---

## 2026-08-03 (第 9 次)

### 变更

- 章节重排：将原 `section10/`（Quartz 静态网站部署）调整到 `section8/`，紧随 Syncthing 之后。
- 新增 `section9/`（Agent 基础：接口知识 + 运行环境），涵盖接口三要素（Base URL / API Key / 模型名）与协议知识，以及 Python / Node.js / Git Bash / ripgrep 的安装配置。
- 原 `section8/`（Copilot 基础）与 `section9/`（Copilot 实战案例）合并为 `section10/`（VS Code Copilot），文件编号顺延为 00–08。
- `section11/04`（接口模式选择与排错）移至 `section9/01`，作为 Agent 公共接口知识；`section9` 运行环境文件顺延为 02/03。
- 同步更新 `README.md`、学习路径、FAQ、同步工作流与各章节交叉链接。

---

## 2026-08-02 (第 8 次)

### 新增

- **section11/**：新增"Claude Code 与 Codex 多模型接入"章节，共 5 个文档：
  - **section11/00\_多模型agent总览与订阅说明.md**：Claude Code 与 Codex 总览 + 官方订阅方案（Claude Free/Pro/Max 5x/Max 20x/Team/Enterprise；ChatGPT Free/Go/Plus/Pro 5x/Pro 20x/Business/Enterprise），含三种接入模式（订阅 / API Key / 第三方网关）选择。
  - **section11/01\_claude_code在vscode中的安装与配置.md**：Claude Code VS Code 扩展安装、三种鉴权方式、`settings.json` 代理配置。
  - **section11/02\_codex在vscode中的安装与配置.md**：Codex VS Code 扩展 / CLI 安装、`auth.json` + `config.toml` 配置、自定义 Provider。
  - **section11/03\_网络代理与第三方网关接入.md**：代理配置、网关三要素（Base URL / Key / 模型名）、接入检查表。
  - **section11/04\_接口模式选择与排错.md**：`chat/completions`、`responses`、`messages` 三类协议对比、选择算法、错误矩阵、分层排查。

### 变更

- 新增 section11 章节，将"AI 辅助"模块从 Copilot 扩展到多模型 Agent（Claude Code + Codex）。
- `section11/01` 补充 **Claude 通用设置**（`~/.claude/settings.json`、项目 `.claude/settings.json` / `.claude/settings.local.json`）及优先级说明，与 VS Code 设置形成"两层配置"；`section11/03` 代理配置同步补充通用设置方式；`section11/02` 补充 `~/.codex/` 通用设置层对照说明。
- `README.md` 课程目录与快速开始入口同步更新。
- `.github/workflows/sync-main-to-v5.yml` 同步目录列表加入 section11。

---

## 2026-07-03 (第 7 次)

### 新增

- **section5/02_obsidian_web_clipper使用.md**：Obsidian Web Clipper 教程，涵盖浏览器扩展安装（Chrome/Edge/Firefox/Safari）、Vault 连接、基本剪藏操作、高亮功能、自定义模板（含变量参考）、解释器（Interpreter）配置、管理与设置。

### 变更

- section5 新增 Web Clipper 教学内容，扩展 Obsidian 工具链：**Canvas → Web Clipper**。
- `README.md` 快速开始入口同步更新。

---

## 2026-07-03 (第 6 次)

### 新增

- **appendix/B\_常见问题FAQ.md**：全教程常见问题汇总，按主题分类（通用问题、环境安装、Markdown 语法、Git 协作、Canvas、Bases、Syncthing、Copilot、仓库与协作），涵盖从各章节收集的 60+ 问答。

### 变更

- 附录（A 术语表 + B FAQ + D 快捷键总结）已全部完成。
- `README.md` 附录状态更新为 ✅ 完成。

---

## 2026-07-03 (第 5 次)

### 新增

- **appendix/A\_术语表.md**：全教程术语表，按主题分类（Markdown、Git/GitHub、Obsidian、Syncthing、Copilot、项目协作），涵盖 60+ 术语的定义与说明。
- **appendix/D\_快捷键总结.md**：常用快捷键速查手册，涵盖 VS Code 通用、Git 操作、Obsidian、Canvas、Bases、Copilot、Markdown 语法速查、常用终端命令。

### 变更

- 首次建立附录术语表和快捷键总结。

---

## 2026-07-03 (第 4 次)

### 新增

- **section7/00_syncthing安装与概念.md**：Syncthing 基础教程，涵盖安装方法（Windows/macOS/Linux）、核心概念（设备 ID、文件夹共享、中继与发现）、Web UI 界面说明、单机初始配置与文件夹添加。
- **section7/01\_局域网同步仓库实战.md**：实战项目——两台设备配对、仓库文件夹共享、同步验证、版本控制配置、冲突处理与恢复、进阶配置（仅发送/接收模式、速率限制、.stignore）。
- **section7/02\_常见问题与排障.md**：常见问题排查清单，涵盖安装启动问题、网络连接问题、同步问题、配置权限问题，含日志诊断工具、故障排查流程图与获取帮助渠道。

### 变更

- 首次建立 section7 目录结构，完成 Syncthing 局域网同步模块。
- 里程碑 M2（Obsidian 进阶）达成：section5 + section6 + section7 全部完成。

---

## 2026-07-03 (第 3 次)

### 新增

- **section9/00*copilot案例*指令文件示例.md**：实战创建 `.github/copilot-instructions.md` 和文件级 `.instructions.md`（含 `applyTo` 模式匹配），以及验证与迭代指令文件的方法。
- **section9/01_copilot案例\_prompt设计与复用.md**：实战创建 `.github/prompts/` 下的 Prompt 文件（新建章节/翻译文档/生成更新日志/优化文档），含参数化技巧和指令文件引用。
- **section9/02_copilot案例\_tavily_mcp搜索.md**：实战安装 Tavily Search MCP（扩展市场和手动两种方式），搜索最新资讯，封装为可复用的 Prompt 文件。
- **section9/03_copilot案例\_skill制作与安装.md**：实战创建完整的 Skill 文件夹（SKILL.md + 模板 + 参考文档），含不同安装路径和渐进式加载机制。
- **section9/04\_开源skill检索与接入.md**：社区 Skill 检索方法（Awesome Copilot / GitHub 搜索 / MCP 目录）、评估标准、安装与自定义指南。

### 变更

- 首次建立 section9 目录结构，完成 Copilot 实战案例模块。
- 里程碑 M3（Copilot 体系）达成：section8 + section9 全部完成。

---

## 2026-07-03 (第 2 次)

### 新增

- **section8/00_copilot基础与订阅说明.md**：Copilot 基础教程，涵盖 Copilot 概念与核心能力、订阅方案对比、扩展安装与登录、三种交互方式（Chat 面板/内联对话/代码补全）、隐私与安全策略。
- **section8/01\_扩展接入自定义api.md**：自定义 API 接入教程，重点介绍 Continue 扩展的配置方法，涵盖 OpenAI、Anthropic、Azure、Ollama、DeepSeek 等多种提供商配置，含 API Key 安全管理和模型选择策略。
- **section8/02_copilot_instruction与prompt入门.md**：指令文件与 Prompt 设计教程，涵盖仓库级/工作区级/用户级三级指令文件机制、编写有效指令的核心原则、Prompt 基本结构与优化方法、本仓库的指令实践参考。
- **section8/03_skill与mcp基础.md**：Skill 与 MCP 基础教程，涵盖 Skill 的三种形态（指令文件/Agent/MCP 服务器）、MCP 协议概念与工作方式、常用 MCP 服务器配置（Tavily Search / Filesystem / Git）、Skill 与 MCP 的协作关系、社区资源指引。

### 变更

- 首次建立 section8 目录结构，完成 VS Code Copilot 基础模块。

---

## 2026-07-03

### 新增

- **section6/00_obsidian_bases基础.md**：Obsidian Bases 基础教程，涵盖核心概念、创建 Base、管理字段、四种视图类型（表格/卡片/列表/地图）、筛选与排序、公式与汇总、直接编辑 YAML 的高级用法。
- **section6/01*bases实战*教程目录数据库.md**：实战项目——以本教程章节为数据源，创建教程目录数据库 Base，含统一 Frontmatter 配置、多视图设置、公式计算（状态图标/难度星级）、汇总统计、按章节分组。

### 变更

- 首次建立 section6 目录结构，完成 Obsidian Bases 模块。

---

## 2026-07-02

### 新增

- **section1/00\_环境安装总览.md**：环境安装总览文档，含工具依赖关系、安装清单、渲染验收清单（Callout / Mermaid / 数学公式 / 自定义样式）。
- **section1/01_obsidian安装与配置.md**：Obsidian 安装、Vault 打开、配置复制、核心/社区插件配置指南。
- **section1/02_vscode安装与配置.md**：VS Code 安装、扩展安装、配置复制、Markdown 预览验证指南。
- **section1/03_git和github安装与登录.md**：Git 安装、GitHub 账号注册、用户配置、仓库克隆指南。

### 变更

- 首次建立 section1 目录结构，覆盖环境安装完整流程。

---

## 2026-07-02 (第 2 次)

### 新增

- **section0/00\_课程导读与协作规范.md**：课程全景、仓库结构、分支策略、提交信息格式、PR 流程、编写规范。
- **section0/01\_学习路径与先修要求.md**：目标学员画像、先修要求、四条学习路径（完整/写作/协作/AI）、章节依赖关系图、学习建议。

### 变更

- 首次建立 section0 目录结构，完成课程导读模块。

---

## 2026-07-02 (第 3 次)

### 新增

- **section2/00_markdown基础语法.md**：Markdown 基础语法教程，涵盖标题、段落、换行、粗体、斜体、引用、有序/无序列表、列表嵌套、代码、分隔线、链接、图片。
- **section2/01_markdown基础练习.md**：10 道由浅入深的练习题（含综合运用短文），覆盖基础语法全部知识点。

---

## 2026-07-02 (第 4 次)

### 新增

- **section3/00_markdown扩展与obsidian语法.md**：涵盖表格、围栏代码块、脚注、删除线、任务列表、Emoji、自动网址链接、Mermaid 图表、数学公式、Obsidian 高亮、Callout（含全部类型与可折叠变体）、WikiLink、链接嵌入、转义字符。
- **section3/01_mermaid公式脚注任务清单.md**：9 组专项练习题（含综合运用），聚焦表格对齐、Mermaid 流程图/时序图/甘特图、行内/块级公式、Callout 类型、WikiLink。

### 变更

- 首次建立 section3 目录结构，完成扩展语法与 Obsidian 语法模块。

---

## 2026-07-02 (第 5 次)

### 新增

- **section4/00_vscode可视化git工作流.md**：VS Code 图形界面 Git 工作流教程，涵盖克隆、暂存、提交、推送、拉取、查看历史，含核心概念 Mermaid 图与暂存区最佳实践。
- **section4/01\_分支与PR协作流程.md**：分支创建/切换/合并、PR 创建与 Code Review、合并方式选择（merge commit / squash / rebase），含分支工作流 Mermaid 图。
- **section4/02\_冲突处理演练.md**：冲突产生原因、冲突标记识别、VS Code 合并编辑器使用、三种接受方式、单人/双人演练场景设置、冲突预防策略。

### 变更

- 首次建立 section4 目录结构，完成 Git/GitHub 可视化协作模块。

---

## 2026-07-02 (第 6 次)

### 新增

- **section5/00_obsidian_canvas基础.md**：Canvas 画布教程，涵盖创建画布、界面介绍、添加卡片（文本/笔记/网页）、连接线（样式/颜色/箭头）、卡片分组与对齐、标签与嵌入、导出分享。
- **section5/01_canvas实战\_课程地图.md**：实战项目——以本教程章节结构为素材，设计课程地图 Canvas，含布局规划、卡片创建（状态色标）、依赖连线、里程碑分组、图例。同时生成了可直接在 Obsidian 中打开的 **`教程课程地图.canvas`** 示例文件。
- **section5/教程课程地图.canvas**：实际可用的 Canvas 课程地图文件，包含 11 个章节卡片、3 个里程碑分组、10 条依赖连线、图例卡片。

### 变更

- 首次建立 section5 目录结构，完成 Obsidian Canvas 模块。
