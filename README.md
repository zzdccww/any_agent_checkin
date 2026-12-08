# 每日自动签到

在一个 GitHub Actions 工作流中运行 Agent Router 多账号登录和 AnyRouter 签到，并通过 Telegram 发送一次汇总通知。

- 工作流：[Daily Check-in](.github/workflows/daily-checkin.yml)。每日北京时间 **08:07** 调度（UTC cron：`7 0 * * *`），也支持手动触发。
- 两项服务独立执行；其中一项失败不会阻止另一项。Agent Router 内部按顺序处理账号，单个账号失败后继续处理其余账号。
- 最终汇总包含两项任务的成功、失败、取消或跳过状态、北京时间和本次 Actions 链接。通知和 README 记录不包含账号明细。

## 部署到 GitHub

1. 使用 [zzdccww/any_agent_checkin](https://github.com/zzdccww/any_agent_checkin)，或 Fork 到自己的账号，并在 **Actions** 中启用工作流。
2. 打开 **Settings → Secrets and variables → Actions → New repository secret**，添加下表中的 Secrets。
3. 在 **Settings → Actions → General → Workflow permissions** 中允许工作流所需的写入权限；组织策略也必须允许。
4. 在 **Actions → Daily Check-in → Run workflow** 选择分支并执行，检查两项服务的结果与最终汇总。定时调度使用默认分支上的工作流。

GitHub 定时任务可能延迟或漏跑，不保证准点执行；公开仓库长期没有活动时，定时工作流可能被平台停用，需到 Actions 页面检查并重新启用。

## Secrets 配置

| 名称 | 必填 | 用途 |
| --- | --- | --- |
| `ACCOUNTS_JSON` | 是 | Agent Router 账号数组，格式见下文。 |
| `ANYROUTER_ACCESS_TOKEN` | 推荐 | AnyRouter 个人访问令牌（`nap_...`，不会轮换，与浏览器会话隔离）；配置后无需 `NEW_API_REFRESH`。 |
| `NEW_API_REFRESH` | 备选 | AnyRouter 的 `new_api_refresh` Cookie 初始值；仅在未配置 `ANYROUTER_ACCESS_TOKEN` 时使用。 |
| `TG_BOT_TOKEN` | 否 | Telegram Bot Token，与 `TG_CHAT_ID` 配对配置。 |
| `TG_CHAT_ID` | 否 | 接收汇总的用户或群组 ID。 |
| `PROXY_URL` | 否 | 全局代理节点分享链接，支持 VLESS、VMess、Trojan、Shadowsocks；见下文。 |

Agent Router 需要 `ACCOUNTS_JSON`，AnyRouter 需要 `ANYROUTER_ACCESS_TOKEN`（推荐）或 `NEW_API_REFRESH` 二选一；缺少某项服务的配置时，对应任务失败，另一项仍会执行。凭据只放入 Secrets，勿提交到仓库、Issue 或日志中。

### Agent Router 账号

`ACCOUNTS_JSON` 必须是非空 JSON 数组，每项包含 `name`、`username`、`password`。以下均为占位示例，请替换：

```json
[
  {
    "name": "账号一",
    "username": "account1@example.com",
    "password": "replace-with-your-password"
  },
  {
    "name": "账号二",
    "username": "account2@example.com",
    "password": "replace-with-your-password",
    "socks5": "socks5://proxy.example.com:1080"
  }
]
```

`name` 应使用不含邮箱或其他个人信息的别名，用于 Actions 日志和 Summary；公开仓库的运行记录也可能被公开查看。每个账号使用独立浏览器上下文。只要存在一个登录失败，Agent Router 任务即标记失败。

未配置全局 `PROXY_URL` 时，`socks5` 可省略、置为 `null` 或留空，此时直连。配置时仅支持无认证的 `socks5://host:port`。账号 SOCKS5 连接失败、无法打开登录页或登录页返回错误状态时，会关闭代理并直连重试一次；页面打开后的密码错误、验证码和页面操作失败不触发直连重试。配置全局节点时，优先使用全局代理且不回退直连。

Agent Router 提交账号密码后，会访问受保护页面 `/console/topup`；只有成功进入控制台才判定登录成功。失败时查看 Actions 中的阶段和网络诊断信息。

### 全局节点代理

在仓库 Secrets 中新增 `PROXY_URL`，值为一条完整的 `vless://`、`vmess://`、`trojan://` 或 `ss://` 节点分享链接。请直接粘贴节点链接，不要粘贴订阅地址或多个节点；不要将含 UUID、密码或节点地址的真实链接写入仓库。

两个签到任务会各自启动 **sing-box 1.14.3**，通过本地 `http://127.0.0.1:8118` mixed 入站出网。下载文件校验固定 SHA-256，启动前执行 `sing-box check`，等待端口就绪后才运行签到，结束时停止代理并删除临时配置。

- Agent Router：全局节点优先于账号 JSON 中的 `socks5`，所有账号使用该节点。
- AnyRouter：获取 WAF Cookie 的 Chromium 和后续 HTTP API 请求使用同一个节点，避免浏览器与 API 出口不一致。
- 节点链接支持 TLS、VLESS Reality，以及 WebSocket（含 `?ed=`）、gRPC 和 HTTP/H2 传输；Shadowsocks 支持 SIP002 和传统 base64 链接，不支持插件。
- 配置节点后，解析、校验、启动或连接失败会让相应签到任务失败，**不会自动回退直连**。未配置时，保持原有直连或账号 SOCKS5 行为。
- 依赖下载、GitHub 操作及最终 Telegram 通知使用 runner 网络，通知不依赖节点是否成功启动。自动安装仅支持 GitHub Actions 的 Linux x86_64 runner。

本地已有无认证 HTTP 代理时，也可将环境变量 `PROXY_SERVER` 设置为其地址，再运行相应签到脚本。此变量用于连接可用的本地代理端口，不接受 VLESS 等分享链接。节点配置生成工具为 `python scripts/proxy_handler.py generate --output config.json`，从环境变量 `PROXY_URL` 读取链接；生成的配置含凭据，不要上传或分享。

### AnyRouter 认证配置

新版 AnyRouter（`new-api v1.0.0-rc.52`）先读取 `GET /api/user/checkin?month=YYYY-MM` 的当日状态，仅在 `stats.checked_in_today` 为 `false` 时才调用 `POST /api/user/checkin`。脚本会先检查当日状态，避免重复签到。

使用 LinuxDo OAuth 正常登录 [AnyRouter](https://anyrouter.top)；不需要为自动签到设置站点密码。

#### 方式一：个人访问令牌 `ANYROUTER_ACCESS_TOKEN`（推荐）

个人访问令牌（`nap_...`）不会随调用轮换，也不依赖 Actions cache 或浏览器登录态，日常在浏览器中正常访问、重新登录都不会影响自动签到。

1. 登录 [AnyRouter](https://anyrouter.top) 后打开 **安全与访问**（`https://anyrouter.top/security`），进入个人访问令牌区域，点击创建访问令牌。
2. 填写名称并选择有效期（支持选择永不过期或长期有效期），权限勾选：
   - **钱包（Wallet）**：查看（`wallet:read`）与编辑（`wallet:write`）—— 签到必需。
   - **个人资料（Profile）**：查看（`profile:read`）—— 可选，用于在日志和通知中显示余额；未勾选时脚本会跳过余额查询并照常签到。
3. 按页面提示完成安全验证（支持 OAuth / Passkey / 2FA / 密码），复制生成的 `nap_...` 纯令牌值。
4. 将该纯值保存为 GitHub Secret `ANYROUTER_ACCESS_TOKEN`（不要包含 `Bearer ` 前缀、引号或换行）。配置后工作流会自动跳过刷新缓存，旧的 `NEW_API_REFRESH`、`SESSION`、`USER_ID` 均可删除。

#### 方式二：刷新 Cookie `NEW_API_REFRESH`（备选）

未配置 `ANYROUTER_ACCESS_TOKEN` 时，脚本回退为 `NEW_API_REFRESH`：先通过 `POST /api/user/auth/refresh` 换取短期 Bearer 令牌，再用 Secret 派生密钥把轮换后的新 Cookie 加密存入 Actions cache。

1. 打开 Chrome 开发者工具 **Network（网络）**，进入站点控制台，确认 `POST /api/user/auth/refresh` 返回 HTTP 200。
2. 进入 **Application（应用）→ Storage → Cookies → https://anyrouter.top**，清除列表筛选条件，找到路径为 `/api/user/auth` 的 `new_api_refresh`，复制 **Value**（HttpOnly Cookie，`document.cookie` 不会显示）。
3. 将纯值保存为 GitHub Secret `NEW_API_REFRESH`，不要带名称、引号或 `new_api_refresh=` 前缀。
4. 复制后关闭该登录会话的所有 AnyRouter 标签页，改用独立登录会话进行日常浏览。不要通过退出登录清理自动签到会话。服务端对上一轮 Cookie 的重放宽限期为 30 秒；超时后重放上一轮 Cookie 可能触发 `refresh_reuse` 并撤销整个会话，使 Actions 缓存中的 Cookie 也失效。

缓存被淘汰、缓存保存失败、会话过期或撤销、浏览器争用均可能导致 401；单凭 HTTP 401 无法确定具体原因。此时需重新登录更新 `NEW_API_REFRESH`，或改用上方的 `ANYROUTER_ACCESS_TOKEN`。

如需设置本站密码，登录后打开 **安全与访问 → 登录与认证 → 设置密码**，按页面提示验证身份后填写并确认新密码。LinuxDO OAuth 密码与 AnyRouter 站点密码相互独立；忘记的原密码无法从 OAuth 登录中取回。

访问令牌过期/权限不足、Cookie 失效/撤销或网站要求 Turnstile 人机验证时，签到会失败。脚本不会尝试绕过人机验证，也不会声称重复写入旧 Cookie 可以续期。控制台当前公告也提示会识别脚本抢占/保活行为，自动签到可能受站点规则限制。

## Telegram 通知与运行记录

通过 Telegram 的 BotFather 创建机器人，取得 Token；先与机器人发起会话，或将它加入目标群组，再将 Token 与目标 Chat ID 分别填入 `TG_BOT_TOKEN`、`TG_CHAT_ID`。

最终汇总任务会等待两项服务结束，再尝试发送**一条**通知。统一工作流关闭 AnyRouter 自带的独立通知，避免重复推送。任一 Telegram Secret 缺失时明确跳过通知；发送失败会报告错误，检查签到结果时仍以两项服务的任务状态为准。README 提交失败时仍会尝试通知。强制取消整个工作流可能导致汇总无法执行。

自动记录只替换下方标记之间的内容，保留其余部署文档。公开 README 和 Telegram 只显示服务状态；逐账号别名结果在 Actions Summary 中查看。

### 最近一次运行

<!-- checkin-results:start -->

北京时间：2026-12-08 21:04:51 (UTC+8)

| 服务 | 状态 |
| --- | --- |
| Agent Router | 成功 (`success`) |
| AnyRouter | 成功 (`success`) |

[查看本次运行](https://github.com/zzdccww/any_agent_checkin/actions/runs/48066070112)

<!-- checkin-results:end -->

### 权限与保留策略

- `contents: write`：供最终汇总任务提交根目录 README 的结果区；不需要手动创建个人访问令牌。
- `actions: write`：供汇总后的清理步骤删除已完成的旧运行，明确排除当前运行和其他仍在执行的运行。
- 分支保护、仓库规则或组织策略可能阻止自动推送，需按仓库政策允许机器人更新，或接受 README 无法自动记录。不要为此把个人令牌写进代码。
- Git 提交历史会保留旧结果；旧 Actions 记录可能被清理，需要长期保存时请自行归档。

## 本地运行

使用 Node.js 20+、Python 3.11，通过本机环境变量提供上述凭据，再从仓库根目录执行：

```sh
npm --prefix agentrouter ci
npm --prefix agentrouter run check
npm --prefix agentrouter exec -- playwright install chromium
python -m pip install requests playwright cryptography
python -m playwright install chromium
npm --prefix agentrouter run login
python AnyRouter/app.py
```

Linux 上可为 Playwright 安装命令添加 `--with-deps` 以安装系统依赖。本地真实运行会访问对应站点；AnyRouter 单独运行时仍支持自身的 Telegram 通知。

本地运行 AnyRouter 时，推荐直接设置 `ANYROUTER_ACCESS_TOKEN` 环境变量，无需维护状态文件。如改用 `NEW_API_REFRESH`，还需将 `AUTH_STATE_FILE` 设置为项目外的私有文件路径（例如 `D:/private/anyrouter/session.enc`），并在后续运行中保留该文件和同一个 `NEW_API_REFRESH`。该文件仅保存加密状态；缺失时会重新使用 Secret 初始值，已经轮换的旧值可能被站点拒绝。

## 项目结构与限制

- `.github/workflows/daily-checkin.yml`：统一调度、服务任务、汇总与旧运行清理。
- `agentrouter/`：Node.js / Playwright 多账号登录脚本和 npm 依赖清单。
- `AnyRouter/app.py`：Python / Playwright 签到脚本。
- `scripts/proxy_handler.py`：节点解析、代理下载校验、启动与清理。
- `scripts/checkin_report.py`：更新 README 运行记录并发送 Telegram 汇总。

公库仅保留签到运行、部署和使用说明所需文件。`.gitignore` 采用文件白名单；新增运行所需文件时须同步更新白名单，本地测试、开发资料和凭据不提交。

Agent Router 当前不处理验证码、两步验证或人工确认；AnyRouter 优先使用静态个人访问令牌 `ANYROUTER_ACCESS_TOKEN`，未配置时回退到 `NEW_API_REFRESH` 加密缓存轮换模式。站点页面、接口、WAF 或 GitHub 网络变化都可能影响运行；日志或任务失败时需结合 Actions 详情排查。
