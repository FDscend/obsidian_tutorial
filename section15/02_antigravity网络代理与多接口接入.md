---
tags:
  - tutorial
  - gemini
  - antigravity
  - ai-studio
  - proxy
  - gateway
  - api
---

# Antigravity 网络代理与多接口接入

## 学习目标

- 理解 **Google Antigravity 的系统代理自动识别（System Proxy）** 机制，以及为什么它在 Windows / macOS 上比传统 CLI 工具更省心。
- 掌握 Linux 环境、终端 CLI（`agy`）、VS Code 扩展与企业防火墙场景下的代理补充配置方法。
- 理解 Google 服务特有的**"地区可用性"**问题，学会区分"代理不通"与"出口地区不支持"。
- 掌握 Gemini 的多接口接入方式：AI Studio 原生协议、**官方 OpenAI 兼容端点**、GCP Vertex AI 与第三方网关。

## 前置条件

- 已完成 [00_gemini与antigravity总览与订阅说明](00_gemini与antigravity总览与订阅说明.md) 与 [01_antigravity与ai_studio安装与配置](01_antigravity与ai_studio安装与配置.md)。
- 熟悉分层代理架构与排错基本概念（参考 [section10/01](../section10/01_接口模式选择与排错.md)）。

## 为什么 Antigravity 的代理配置更省心：自动识别 System Proxy

在前面的 [section13/02](../section13/02_claude_code网络代理与第三方网关接入.md)（Claude Code）和 [section14/02](../section14/02_codex网络代理与第三方网关接入.md)（Codex）里，你可能记得一个常见痛点：即使电脑已经开了系统代理，终端或扩展里的 Agent 进程仍然连不上，必须手动往 `~/.claude/settings.json` 或 `~/.codex/.env` 里手写 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`。

**Google Antigravity 在 2026 年 12 月的系列更新中补齐了 Windows 与 macOS 的原生系统代理（System Proxy）自动识别与回退机制**：

- ==只要你的系统代理已经正常开启，升级到修复版本后的 Antigravity App 与 `agy` CLI 在 Windows / macOS 上通常**无需任何额外配置**，打开即可自动走系统代理完成登录与对话==。
- 不必专门去翻配置文件填端口，也不会因为切换代理软件端口（例如从 `7890` 换成 `1081`）而反复修改环境变量；同时仍继续尊重你显式设置的 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`、`NO_PROXY` 以及本地回环地址绕过。

### 官方更新日志核实：从哪个版本开始支持 System Proxy？

根据 [Google Antigravity 官方 Changelog](https://antigravity.google/docs/changelog.md) 记录，桌面端与 CLI 的系统代理自动识别并非一开始就有，而是在 **2026 年 12 月初**集中落地并完善的：

| 组件 | 起始 / 关键版本 | 发布日期 | 官方更新日志要点 |
| :--- | :--- | :--- | :--- |
| **Antigravity App（桌面端）** | **`v2.39.0`** | 2026-12-08 | **正式修复**：解决 Windows 与 macOS 上未设代理环境变量时，登录与后端请求忽略 OS 系统代理并超时的问题（*"Fixed an issue where sign-in and backend requests on Windows and macOS ignored OS system proxy settings and timed out unless proxy environment variables were set."*） |
| **Antigravity CLI（`agy`）** | **`v1.5.25`** | 2026-12-05 | **首次支持**：修复 Windows 与 macOS 上已开系统代理但未设 `HTTP_PROXY`/`HTTPS_PROXY` 时 OAuth 登录与 API 请求超时的问题，改为自动回退读取 OS 系统代理，同时继续尊重显式变量、`NO_PROXY` 与本地回环绕过 |
| **Antigravity CLI（`agy`）** | **`v1.5.28`** | 2026-12-10 | **补齐边界**：修复忽略 `ALL_PROXY`/`all_proxy` 及单设某一个变量时意外禁用系统代理回退的缺陷，将 OS 代理回退统一应用到 CLI 默认 HTTP 传输层，并修复 macOS/Windows 代理格式解析边界 |
| **Antigravity CLI（`agy`）** | **`v1.6.2`** | 2026-12-22 | **查漏补缺**：修复 `/theme import` 从 GitHub URL 导入主题时忽略操作系统代理与 `ALL_PROXY` 的遗漏 |

> [!tip] 如何自检当前版本是否已包含该修复？
> - **Antigravity App**：在应用设置 / 关于页面确认版本号 **≥ `v2.39.0`**。
> - **Antigravity CLI**：终端执行 `agy --version`，确认版本号 **≥ `v1.5.25`**（建议直接更新到 **`v1.6.2+`** 以避开 `ALL_PROXY` 和主题导入等边界问题）。
> - 如果你之前看过早期社区教程要求装第三方 DLL 补丁或强制开 TUN 模式，升到上述版本后通常已不再需要。

### 各平台与入口的代理行为对照

虽然桌面端与新版 CLI 已经很省心，但不同操作系统和运行形态仍有差异，用一张表一次看清：

| 入口 / 平台 | 默认代理行为 | 何时需要手动配置？ |
| :--- | :--- | :--- |
| **Antigravity 网页版（`antigravity.google.com`）** | **直接复用浏览器代理**（且 Remote Agents 本身运行在 Google 云端沙箱） | 只要浏览器能正常访问支持地区的 Google 服务即可，无需配置任何本地客户端代理 |
| **Antigravity App（Windows / macOS，`v2.39.0+`）** | **原生自动识别 OS System Proxy** | 基本免配；仅当未开启系统代理、代理分流规则漏配、使用需账号密码认证的企业代理或版本低于 `v2.39.0` 时需检查 |
| **Antigravity App（Linux）** | 依赖标准进程环境变量 | **需要手动配置**：在启动应用前的终端会话中导出 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` |
| **Antigravity CLI（`agy`，`v1.5.25+`）** | **Windows / macOS 自动回退 OS System Proxy**，同时优先尊重显式环境变量；Linux 依赖环境变量 | Windows / macOS 升至 `v1.5.28+` 后基本免配；Linux 或特殊终端环境下显式导出代理变量 |
| **VS Code 官方扩展** | 协同读取 VS Code 的 `Http: Proxy` / `Http: No Proxy` 与继承的环境变量 | VS Code 自身未走代理时，在设置中搜索 `http.proxy` 填写并重启 |

### 推荐的网络分层架构

```mermaid
flowchart LR
  A["Antigravity / AI Studio / 客户端"] --> B["OS System Proxy 或 进程环境变量<br/>HTTP / SOCKS5 Proxy"]
  B --> C["支持的出口地区节点<br/>如 US / JP / SG"]
  C --> D["Google 服务端点<br/>Antigravity / Gemini API / Vertex AI"]
```

---

## 需要手动配置代理时的标准写法

当你在 **Linux**、**纯终端（`agy` / `gemini` CLI / Python SDK）** 或**未开启系统代理开关**的环境下使用时，仍可通过标准环境变量为当前进程指定代理：

### Windows（PowerShell）

```powershell
$env:HTTP_PROXY="http://127.0.0.1:7890"
$env:HTTPS_PROXY="http://127.0.0.1:7890"
$env:NO_PROXY="localhost,127.0.0.1"
agy
```

### macOS / Linux（bash / zsh）

```bash
export HTTP_PROXY="http://127.0.0.1:7890"
export HTTPS_PROXY="http://127.0.0.1:7890"
export ALL_PROXY="socks5://127.0.0.1:7891"
export NO_PROXY="localhost,127.0.0.1,.internal"
agy
```

> 端口 `7890` / `7891` 仅为示例，请替换为你本机代理软件实际监听的 HTTP / SOCKS5 端口。`HTTPS_PROXY` 通常仍以 `http://` 开头（HTTP CONNECT 隧道协议）。

### VS Code 扩展侧配置

如果你在 VS Code 中使用 **Google Antigravity** 扩展遇到网络超时，可以打开 VS Code 设置（`Ctrl+,`），搜索 `proxy`，或在 `settings.json` 中显式配置：

```json
{
  "http.proxy": "http://127.0.0.1:7890",
  "http.proxySupport": "on"
}
```

### 企业内网与防火墙注意事项

在校园网或企业安全代理环境下，如果代理会进行 **TLS/SSL 解密检查（MITM）** 或设置了域名白名单，请注意两件事：

1. **导入企业根证书**：把组织的自定义 CA 证书安装到操作系统受信任的根证书存储中，否则会触发 TLS 握手失败。
2. **放行必要端点**：确认防火墙允许访问 Antigravity 与 Google AI 相关域名（例如 `antigravity.google`、`cloudcode-pa.googleapis.com`、`generativelanguage.googleapis.com` 以及 OAuth 登录域名）。

---

## 极易踩坑：代理通了，但"地区不可用"

相比 Claude 和 OpenAI，Google 对**出口 IP 所在国家/地区**与**账号归属地**的校验非常严格。很多同学明明代理已经连通，却依然卡在登录页或报地区受限，根因通常在这里：

| 现象 | 真实原因 | 解决办法 |
| :--- | :--- | :--- |
| 网页能打开 Google 搜索，但 Antigravity / AI Studio 提示 **Not available in your region** | 当前代理节点位于不受支持的地区（如部分香港节点或受限区域） | 将代理节点切换至**明确支持的地区**（如美国、日本、新加坡、台湾等，以官方支持列表为准） |
| 开了系统代理，但 Antigravity 登录跳转或模型请求一直转圈 | 代理客户端处于"规则分流（Rule）模式"，部分 Google API 域名未命中代理规则 | 把 `antigravity.google`、`googleapis.com`、`aistudio.google.com` 加入代理规则，或临时切到全局模式排查 |
| 浏览器登录成功，但客户端回跳 `localhost` 失败 | 本地 `localhost` / `127.0.0.1` 被误送进代理 | 确保 `NO_PROXY` 包含 `localhost,127.0.0.1`，或在代理软件中绕过本地回环地址 |
| 旧版 Antigravity App / CLI 忽略系统代理 | 桌面端 `< v2.39.0` 或 CLI `< v1.5.25` 缺少自动系统代理回退机制 | 升级 Antigravity App 至 **`v2.39.0+`**、CLI 至 **`v1.5.25+`（推荐 `v1.6.2+`）** |

> [!tip] 顺手检查：账号关联地区
> 如果切换节点后仍持续提示地区不支持，还要检查 Google 账号本身的关联国家/地区设置（详见 [section9/01](../section9/01_账号注册与2fa配置.md) 中的 Google 账号注意事项）。

---

## 多接口接入：从原生 Gemini API 到 OpenAI 兼容与第三方网关

除了直接登录 Antigravity，你还经常需要把 **Gemini 模型** 接到其他工具（如 VS Code 第三方扩展、Python 脚本、聚合客户端等）。理解下面三种接口形态，基本就能打通所有场景。

### 方式一：Gemini 原生接口（AI Studio API Key）

最标准、特性最全的方式（支持完整 Thinking 参数、Context Caching、原生多模态与工具调用）：

- **官方 Base URL**：`https://generativelanguage.googleapis.com`
- **鉴权方式**：请求头 `x-goog-api-key: <GEMINI_API_KEY>`（或官方 SDK 自动注入 `GEMINI_API_KEY` 环境变量）。
- **适用工具**：Antigravity BYOK、`google-genai` SDK、Antigravity Python SDK（`pip install google-antigravity`）、Gemini CLI。

### 方式二：Google 官方 OpenAI 兼容端点（零改造成本）

很多通用客户端（例如 [section11/01](../section11/01_扩展接入自定义api.md) 中的扩展或各类 OpenAI 协议工具）只认 `chat/completions` 格式。Google 官方直接提供了 **OpenAI 兼容层**，无需经过任何第三方中转即可用 AI Studio 的 Key 直连：

| 配置项 | 填写值 |
| :--- | :--- |
| **协议模式** | `chat/completions`（OpenAI 兼容） |
| **Base URL** | `https://generativelanguage.googleapis.com/v1beta/openai/` |
| **API Key** | Google AI Studio 生成的 `GEMINI_API_KEY` |
| **模型名** | 官方 Gemini 模型 ID（如 `gemini-2.5-pro` / 最新文档中的模型名，区分大小写） |

> [!note] 协议优先，不要混填路径
> 填给支持 OpenAI 兼容协议的客户端时，Base URL 保留到 `/v1beta/openai/`（客户端会自动拼接 `chat/completions`）；不要把它填到要求 Gemini 原生协议的客户端里。

### 方式三：Google Cloud Vertex AI（GCP Pay As You Go）

适用于需要遵循 Google Cloud 条款、按云账单结算或使用 Model Garden 合作模型的开发者与团队：

1. 准备一个已绑定有效 Cloud Billing 的 Google Cloud 项目。
2. 在该项目中启用 **Vertex AI API**（`aiplatform.googleapis.com`）。
3. 确认账号具备 `roles/aiplatform.user` 角色（或包含 `aiplatform.endpoints.predict` 权限的自定义角色）。
4. 在 Antigravity 登录页选择 **Other plan options → Gemini platform API (Pay As You Go)**，输入项目 ID 并选择区域（Global / United States / Europe）。

### 方式四：第三方模型网关接入

如果所在网络环境完全无法直连 Google，或希望通过单一网关同时调用 Claude / GPT / Gemini，可以接入第三方网关。接入前逐项核对检查表（原理详见 [section10/01](../section10/01_接口模式选择与排错.md)）：

- [ ] **确认客户端协议**：网关对外暴露的是 OpenAI `chat/completions` 还是 Gemini 原生格式？客户端与网关必须一致。
- [ ] **核对模型全名**：Gemini 模型名常带版本号或预览后缀（大小写敏感），以网关模型列表为准。
- [ ] **检查 Base URL 层级**：按网关文档填到域名根或 `/v1`，避免路径重复导致 `404`。
- [ ] **校验 Key 权限与余额**：确认 API Key 对应当前租户且已勾选 Gemini 模型分组。
- [ ] **评估可信度与隐私**：不要把敏感代码发给来源不明的小型中转站（评估框架见 [section9/03](../section9/03_平台选购_官方聚合与中转.md)）。

---

## 常见问题

**Q：我已经开了系统代理，怎么确认 Antigravity 真的走代理了？**
A：观察代理软件的"连接 / 日志"面板，在 Antigravity 里发起一次对话，如果能看到发往 `googleapis.com` / `antigravity.google` 的实时连接记录，即表示系统代理自动识别成功。如果完全没有记录，检查系统代理开关是否真正打开、Antigravity 是否为最新版本，或代理软件的分流规则是否把对应域名设为 `DIRECT`（直连）。

**Q：在终端里用 `agy` 或 `curl` 测试时超时，但 Antigravity 桌面 App 正常？**
A：先执行 `agy --version` 检查版本——`agy` 在 Windows / macOS 上从 **`v1.5.25`** 才开始支持自动回退 OS System Proxy（`v1.5.28` 补全默认 HTTP 传输层），旧版本会直接绕过系统代理。至于 `curl`、Git Bash、WSL 或 Linux 终端，本身通常不会自动把桌面系统代理转为环境变量，按本节上方写法显式导出 `HTTP_PROXY` / `HTTPS_PROXY` 即可。

**Q：为什么报 `403 PERMISSION_DENIED` 或 `User location is not supported`？**
A：两类常见原因：① 出口 IP 位于不支持地区，换到 US / JP / SG 等节点重试；② 若走的是 GCP Vertex AI，检查是否启用了 `aiplatform.googleapis.com` 且账号拥有 `roles/aiplatform.user` 权限。

**Q：为什么接 OpenAI 兼容端点时报错 `404 Not Found`？**
A：通常是 `Base URL` 漏掉了 `/v1beta/openai/`，或者手动多拼了 `/chat/completions` 导致路径重复。先核对客户端是否会自动拼接端点，再用 `curl` 做一次最小请求验证。

## 练习任务

1. 在 Windows 或 macOS 上保持系统代理开启、**不手动配置任何代理环境变量**，直接启动新版 Antigravity App 并完成一次对话，在代理软件的连接日志中验证自动识别生效。
2. 在终端中临时导出 `HTTPS_PROXY`（指向你的本地代理端口），用 `curl` 或 `agy` 验证终端侧连通性；确认 `NO_PROXY` 包含 `localhost,127.0.0.1`。
3. （可选）使用你的 `GEMINI_API_KEY` 和 Google 官方 OpenAI 兼容端点 `https://generativelanguage.googleapis.com/v1beta/openai/`，在一个支持 OpenAI 协议的客户端里跑通一次对话。

## 验收清单

- [ ] 理解 Antigravity App 在 Windows / macOS 上自动识别 System Proxy 的行为，以及 Linux / 终端 CLI 需要显式环境变量的差异。
- [ ] 能区分"代理未连通""分流规则漏配"和"出口地区不支持"三类网络故障。
- [ ] 知道为什么必须把 `localhost,127.0.0.1` 排除出代理（防止 OAuth 登录回调失败）。
- [ ] 能说出 Gemini 原生端点与官方 OpenAI 兼容端点的区别，并按固定顺序排查 403 / 404 / 超时问题。
