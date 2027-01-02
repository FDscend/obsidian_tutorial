---
tags:
  - tutorial
  - gemini
  - antigravity
  - ai-studio
  - installation
  - configuration
---

# Google Antigravity 与 AI Studio 安装与配置

## 学习目标

- 分清 Google Antigravity 的六种产品形态（含网页版），并根据自己的习惯选出主力入口。
- 掌握 Antigravity App、VS Code 官方扩展与终端 CLI（`agy`）的安装与登录流程。
- 掌握个人账号的 **BYOK（自带 Gemini API Key）** 配置，做到订阅额度与按量 API 灵活切换。
- 熟悉 Antigravity 的模型选择、思考强度、安全权限、斜杠命令以及 `.agents/` 自定义目录（Skills / Rules / MCP / Plugins）。
- 掌握 Google AI Studio 的基础使用流程：Playground 调试、申请 `GEMINI_API_KEY` 与查看速率限额。

## 前置条件

- 已阅读 [00_gemini与antigravity总览与订阅说明](00_gemini与antigravity总览与订阅说明.md)，了解各套餐与模型定位。
- 已准备好一个可正常访问 Google 服务的 Google 账号（账号注册与地区要求参考 [section9/01](../section9/01_账号注册与2fa配置.md)）。
- 如打算使用 VS Code 扩展或 CLI，已安装 VS Code（版本 ≥ 1.90）或终端环境（参考 [section1/02](../section1/02_vscode安装与配置.md) 与 [section10](../section10/)）。

## 先选对入口：Antigravity 的六种形态

与只在单一终端或编辑器里运行的工具不同，Google Antigravity 提供了覆盖**云端网页 + 本地桌面 + 编辑器 + 终端 + SDK** 的六种形态。**新手不需要全装**，按场景选 1–2 个即可：

| 产品形态 | 特点与定位 | 适用账号 | 推荐人群 |
| :--- | :--- | :--- | :--- |
| **Antigravity 网页版（`antigravity.google.com`）** | 浏览器直开免安装，提供两种模式：① **Remote Agents**（在 Google 云端隔离沙箱后台运行，关掉电脑也能继续跑，支持 GitHub / Google Drive / 上传文件）；② **Remote Control**（扫码/配对远程操控本机开着的 App 或 CLI） | 个人（`v2.43.0` 起全部个人套餐均可用 Remote Agents）/ 企业与 Workspace（需管理员开启） | **零安装快速体验 / 外出远程看进度 / 后台跑长任务**的用户 |
| **Antigravity App（桌面端）** | 独立并行桌面应用：左侧多项目/会话/定时任务/插件管理 + 中央对话画布 + 右侧辅助面板（子代理、Artifacts、变更文件、终端）；支持与网页版 Remote Agents 双向同步插件 | 个人 / Workspace / GCP / Enterprise | **本地主力推荐**：想把 Agent 当"并行工作台"、同时盯多个任务与文档的学员 |
| **官方 IDE 扩展** | 嵌入现有编辑器（VS Code / JetBrains / Android Studio / Zed / Xcode / Eclipse 等）的侧边栏 Agent、内联 diff 与规划模式 | 个人 / Workspace / GCP / Enterprise | **习惯留在 VS Code 的学员**：与本教程原有 VS Code 工作流无缝融合 |
| **Antigravity IDE** | 基于 VS Code 构建的独立 AI-first 编辑器，内置 Antigravity Tab（Supercomplete / Tab to Jump / Tab to Import）与内联指令（`Ctrl+I`） | **仅限个人 Google 账号** | 想要全套 Tab 预测补全 + 编辑器内深度集成的个人开发者 |
| **Antigravity CLI（`agy`）** | 轻量终端 TUI，支持斜杠命令、子代理、Remote Control 守护进程与管道脚本 | 个人 / Workspace / GCP / Enterprise | 习惯纯终端、SSH 远程开发或脚本化调用的用户 |
| **Python SDK** | `pip install google-antigravity`，在 Python 代码中异步创建与编排 Agent | API Key / 开发者集成 | 需要在自动化流水线或测试框架里编程调用 Agent 的进阶用户 |

> [!tip] 怎么搭配最顺手？
> - **零配置尝鲜**：直接浏览器打开 [antigravity.google.com](https://antigravity.google.com) 用网页版 Remote Agents 跑一个 GitHub 仓库或文档任务，连客户端都不用装。
> - **本地日常主力**：**Antigravity App（跑大型多步骤任务 + 查看产物与浏览器预览）+ VS Code / Obsidian（精修文本与预览渲染）**，出门时用网页版 **Remote Control** 随时续接本机会话；或者直接在 **VS Code 里装官方 Antigravity 扩展**，单窗口搞定全部流程。

---

## 第 1 步：安装 Google Antigravity

### 方式 A：直接使用网页版（免安装）

1. 在浏览器访问 [antigravity.google.com](https://antigravity.google.com) 并登录你的 Google 账号。
2. 选择 **Remote Agents**（云端沙箱）：关联 GitHub 仓库、Google Drive 或直接上传文件，即可在云端运行 Agent；自 **Antigravity App `v2.43.0`（2026-12-22）**起，Remote Agents 已面向全部个人套餐（含 Free / Plus / Pro 试用 / Pro / Ultra）开放，并与桌面 App 支持插件双向同步。
3. 如需操控自己电脑上的本地仓库，先在本地安装桌面 App 或 CLI，再通过网页版的 **Remote Control** 配对接入即可。

### 方式 B：安装 Antigravity 桌面 App（本地主力推荐）

1. 访问官网 [antigravity.google](https://antigravity.google) 下载对应系统（Windows / macOS / Linux）的 **Antigravity App** 安装包。
2. 按向导完成安装并启动。
3. 启动后左侧栏可添加你的工作区文件夹（例如克隆到本地的 `obsidian_tutorial` 仓库）。

> 💡 Windows 与 macOS 上 **`v2.39.0`（2026-12-08）及之后版本**的 Antigravity App 会**自动识别操作系统代理（System Proxy）**，一般无需手动配置代理环境变量（详见 [02_antigravity网络代理与多接口接入](02_antigravity网络代理与多接口接入.md)）。

### 方式 C：在 VS Code 中安装官方扩展

1. 打开 VS Code（确认版本 ≥ 1.90），按 `Ctrl+Shift+X`（macOS 为 `Cmd+Shift+X`）打开扩展面板。
2. 搜索 **Google Antigravity**（确认发行方为 **Google**）。
3. 点击 **安装**。
4. 安装完成后，左侧活动栏会出现 Antigravity 图标；首次启动时扩展会自动拉起本地辅助后端服务。

### 方式 D：使用终端 CLI（`agy`）

按 [antigravity.google](https://antigravity.google) 的 CLI 安装指引完成安装后，在终端直接运行：

```bash
agy
```

常用终端操作：

- 查看帮助与参数：`agy --help`
- 在交互界面内查看全部斜杠命令：`/help`
- 退出交互会话：`/exit`、`/quit` 或连按两次 `Ctrl+D`

---

## 第 2 步：登录与选择鉴权方式

Antigravity 支持三种主要鉴权路径，按你的账号类型选择：

| 鉴权方式 | 适用场景 | 操作入口 |
| :--- | :--- | :--- |
| **Continue with Google（统一登录）** | 个人 Google 账号（Free / Plus / Pro / Ultra）或 Google Workspace 账号 | 首次启动点击 **Continue with Google**，在浏览器完成授权；若账号下有多个方案，在 **Select plan** 页面选择 |
| **Enterprise SSO / GCP 项目** | 企业 Workforce Identity Federation 或自有 GCP 项目（Vertex AI 按量 / Gemini Enterprise） | 登录页选择 **Use enterprise SSO**，或在 **Other plan options** 中选择 **Gemini Enterprise** / **Gemini platform API**，填入 GCP 项目 ID 并选择多区域（Global / US / Europe） |
| **BYOK（个人 Gemini API Key）** | 仅限**个人 Google 账号**：希望本地对话走 AI Studio API 按量计费，不消耗套餐配额（桌面 App 自 `v2.39.0` 起支持） | 在 App 的 **Settings → Models → API Keys** 填入 Key（存入系统凭据库，重启应用生效），或在 CLI 中配置 `modelProvider: "gemini"` 与 `GEMINI_API_KEY` |

> [!warning] Workspace 账号不支持 BYOK
> 个人 Gemini API Key（BYOK）仅对个人 Google 账号开放；Google Workspace、Team 与 Gemini Enterprise 账号由组织统一管理模型与计费。

### Antigravity CLI 配置文件位置

与 Claude 的 `~/.claude/settings.json`、Codex 的 `~/.codex/config.toml` 类似，`agy` CLI 的全局配置保存在：

- **macOS / Linux**：`~/.gemini/antigravity-cli/settings.json`
- **Windows**：`%USERPROFILE%\.gemini\antigravity-cli\settings.json`

个人账号如需通过 CLI 使用 BYOK，可结合环境变量 `GEMINI_API_KEY` 与该配置中的 `modelProvider` 切换（字段详情以 [CLI Reference](https://antigravity.google/docs/cli/reference.md) 为准）。

---

## 第 3 步：模型选择、思考强度与安全权限

登录完成后，先花 2 分钟把**模型**和**权限**调顺手，能避免后续频繁被打断或误消耗额度：

### 1. 模型与思考强度搭配建议

| 任务类型 | 推荐模型 | 思考强度 | 原因 |
| :--- | :--- | :--- | :--- |
| 简单格式修正、批量改名、单文件小改动 | **Gemini 4 Hydrogen** | `Low` / `Medium` | 响应快、几乎不占旗舰额度 |
| 日常代码编写、写教程章节、定位 Bug | **Gemini 4 Neon** 或 **Orchestrator** | `Medium` / `High` | 推理质量高且单位任务成本更优 |
| 跨模块架构设计、棘手疑难排查 | **Gemini 4 Neon / Carbon** | `High` / `Extra` | 充分展开多步推演，减少返工 |

### 2. 安全权限与沙箱策略（App 设置）

在 Antigravity App 的 **Settings** 中，权限分为**全局设置（Global）**与**项目级覆盖（Project-Level，优先级更高）**：

- **Tool Execution Policy（终端命令审批策略）**：
  - `proceed-in-sandbox`：默认安全推荐，命令在受限沙箱中自动执行（无外网、限工作区读写），只有越界操作才弹窗请求批准；
  - `request-review`：每条命令都先经你确认再执行，适合新手或敏感仓库；
  - `strict` / `always-proceed`：分别对应最严格审查与全自动放行。
- **Non-Workspace File Access / Internet Access Policy**：可按需设为 `allow` / `ask` / `deny`，并配置命令白名单/黑名单与浏览器域名白名单。

---

## 第 4 步：Antigravity 特色工作流与 `.agents/` 自定义体系

如果你已经学过 [section11](../section11/) 和 [section12](../section12/) 的 Copilot 自定义机制，上手 Antigravity 会非常轻松——它们的核心思想高度一致，而且 Antigravity 把多模态与自动化能力整合得更深：

### 1. 对话画布高频用法

| 操作 | 触发方式 | 用途 |
| :--- | :--- | :--- |
| **斜杠命令** | 输入 `/` | 触发内置工作流，例如 `/plan`（先规划再动手）、`/compact`（压缩上下文）、`/schedule`（定时或周期任务）、`/browser`（浏览器交互）、`/goal`（长任务深度推进）、`/usage`（查额度） |
| **`@` 上下文引用** | 输入 `@` | 直接挂载指定文件、文件夹、历史对话、终端会话、规则或 MCP 工具 |
| **媒体拖拽** | 拖入或粘贴图片/文件 | 直接把界面截图、报错图、PDF 或设计稿发给 Agent 分析 |
| **辅助面板** | 右侧 Auxiliary Pane | 实时查看 **Artifacts（计划/报告文档）**、**Files Changed（代码变更 diff）**、**Subagents（并行子代理）** 与 **Terminals（后台任务）** |

### 2. 工作区自定义目录 `.agents/`

Antigravity 会自动发现并加载工作区根目录下的 `.agents/` 配置（这也是本教程仓库里已经存在的目录）：

```text
<项目根目录>/
└── .agents/
    └── skills/
        ├── obsidian-callout/
        │   └── SKILL.md       # 教 Agent 规范使用 Obsidian Callout 语法
        └── defuddle/
            └── SKILL.md       # 教 Agent 用 Defuddle 提取干净网页 Markdown
```

除此之外，在 Antigravity App 左侧的 **Plugins** 面板中，还可以一键浏览和安装官方/合作插件（如 GitHub、Obsidian、Notion、Figma、Chrome DevTools 等），或统一管理 **Skills & Rules**、**Custom Agents** 与 **MCP Servers**。

> [!note] 规则文件也能共用
> 像本仓库根目录的 `AGENTS.md`（定义 Markdown 高亮语法、美元符号转义、Git 提交规范等），Antigravity 同样会自动识别并严格遵守——换言之，==一套写好的工作区规则和 Skills，可以在 Copilot、Claude Code、Codex 与 Antigravity 之间大面积复用==。

---

## 第 5 步：Google AI Studio 快速上手

即使你平时主要用 Antigravity 写代码，也强烈建议同时熟悉 **Google AI Studio**（[aistudio.google.com](https://aistudio.google.com)）——它既是免费的"超长上下文实验室"，也是申请 `GEMINI_API_KEY` 的官方控制台。

### 1. 在 Playground 做原型与超长文档分析

1. 打开 [aistudio.google.com](https://aistudio.google.com)，用 Google 账号登录。
2. 在左侧选择 **Chat / Playground**，右侧面板可以精细调节：
   - **Model**：选择最新 Gemini 模型（含 Flash / Pro 系列）。
   - **System Instructions**：填写系统提示词（适合验证 Prompt 模板）。
   - **Temperature / Thinking Budget**：控制发散度与思考预算。
   - **Tools**：按需开启 Google Search 联网搜索、Code Execution 或结构化 JSON 输出。
3. 直接拖入整本 PDF、长视频或成批笔记文件，利用 Gemini 的超长上下文窗口做一次性归纳。

### 2. 创建并管理 `GEMINI_API_KEY`

1. 点击左侧栏 **Get API key**（或 **API Keys**）。
2. 点击 **Create API key**，将其绑定到一个 Google Cloud 项目（首次使用可自动新建）。
3. 复制生成的密钥（通常以 `AIza...` 开头），妥善保存到密码管理器或本地 `.env`（**绝不提交到 Git 仓库**）。
4. 如需取消隐私限制、解除低速率瓶颈或使用旗舰付费模型，在 Key 管理页点击 **Set up billing** 绑定结算账号，即可升级到 **Paid Tier**。
5. 访问 [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit) 随时查看当前项目的 RPM / TPM / RPD 上限与实时消耗。

> [!danger] 牢记免费档的隐私边界
> 在未绑定付费账单的 **Free Tier** 下，你在 AI Studio 网页或通过免费 API Key 发送的内容**可能被 Google 用于改进产品**。涉及公司私有源码、未公开论文、个人隐私或密钥的内容，请务必：
> - 改用 **Paid Tier**（绑定结算后内容不用于模型训练），或
> - 使用 **Google Workspace / GCP Vertex AI** 企业条款环境。

---

## 第 6 步：验证安装

1. 在 Antigravity App（或 VS Code 的 Google Antigravity 扩展）中打开本教程仓库。
2. 输入一句测试指令：
   ```text
   请阅读 README.md 和 AGENTS.md，用三句话总结这个仓库的定位与写作规范。
   ```
3. 观察 Agent 是否能自动调用文件读取工具并准确汇总仓库规范（包括 `==高亮==` 和 `\$` 转义规则）。
4. 打开 **Settings → Models & Usage**（或 CLI 输入 `/usage`），确认账号方案与额度状态正常显示。

## 常见问题

**Q：我有 Google Workspace 公司邮箱，为什么在独立 Antigravity IDE 里无法登录？**
A：独立的 Antigravity IDE 目前仅支持个人 Google 账号。Workspace、Team 与 Gemini Enterprise 用户请改用 **Antigravity App**、**`agy` CLI** 或 **VS Code 官方扩展**；若提示未开通权限，需联系域名管理员在 `gemini.admin.google.com` 开启 Antigravity 服务。

**Q：已经在 Antigravity App 里配好了 BYOK（API Key），为什么额度还是在扣套餐？**
A：先确认 **Settings → Models → API Keys** 中的个人 Key 已启用且当前会话选择了由该 Key 路由的模型（注意 BYOK 仅支持个人账号的本地会话）；若已启用，调用会直接计入 Google AI Studio API 账单而不再消耗订阅配额。

**Q：免费版 Google AI Pro 试用账号为什么选不了 Gemini 4 Neon？**
A：标准免费/促销试用期的 Pro 账号在 Antigravity 中属于 Starter 级模型权限（默认提供 Hydrogen）；升级为正式付费 Google AI Pro / Ultra 后即可解锁 Neon、Carbon、Orchestrator 与第三方合作模型。

**Q：`.agents/skills/` 和 `.github/skills/` 有什么区别？**
A：`.github/skills/` 主要是 GitHub Copilot 的约定路径，而 `.agents/skills/` 是 Antigravity 原生自动扫描的工作区自定义目录；两者的 `SKILL.md` 编写思路高度相通，在团队多工具协作时可以按需同步或做说明文档映射。

## 练习任务

1. 选择一种你最顺手的入口（Antigravity App 或 VS Code 官方扩展），完成安装、登录并打开本教程仓库。
2. 在对话中使用 `@` 引用 `README.md`，尝试用 `/plan` 规划一个小修改（先不落地执行），体验规划模式与辅助面板。
3. 登录 [aistudio.google.com](https://aistudio.google.com)，创建一个测试用 `GEMINI_API_KEY`（用完可删除或妥善保管），并查看 Rate Limit Dashboard 中免费档的限额数值。
4. 检查本仓库 `.agents/skills/` 目录下的现有技能文件，了解它们是如何约束 Agent 行为的。

## 验收清单

- [ ] 能说出 Antigravity 六种形态（含网页版 Remote Agents / Remote Control）的区别，并完成至少一种入口的登录体验。
- [ ] 能根据任务复杂度合理选择 Hydrogen / Neon / Carbon / Orchestrator 与思考强度。
- [ ] 理解全局权限与项目级权限的覆盖关系，知道沙箱执行的安全意义。
- [ ] 能在 Google AI Studio 中使用 Playground 并正确管理 `GEMINI_API_KEY`。
- [ ] 清楚 Free Tier 与 Paid Tier 的数据隐私差异。
