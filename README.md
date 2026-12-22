# workbuddy_auto_checkin

WorkBuddy「Buddy 加油站」的每日自动化：**签到领积分**、**派猫猫旅行并领回礼物**，结果推送到你的微信。

跑在 GitHub Actions 上，按 cron 每天定时执行，不需要任何常开设备。

> **两种运行方式，签到逻辑完全一致，二选一：**
>
> | | GitHub Actions 版（本 README） | [WPS 金山文档版](wps/README.md) |
> | --- | --- | --- |
> | 适合 | 习惯 GitHub 的用户 | **不想碰 GitHub / 零命令行** 的用户 |
> | 托管 | GitHub Actions 免费定时任务 | 金山文档智能表格脚本 + 免费定时任务 |
> | 结果 | Actions 日志 / **微信** 推送 | 直接回写表格（可选微信推送） |
>
> 两种版本的 token 都由本机导出一次（[第 3 步](#第-3-步导出登录凭证)）：
> 本机跑一次 `refresh_token.py`，把输出的 token 填进对应位置。

## 特性

- **云端定时** — 免费 runner + `schedule` 触发，本机关机照常执行
- **一次做两件事** — 签到与成长中心旅行在同一次运行里完成
- **幂等** — 先查状态再决定是否领取；已签不重领，已派不重派
- **结论解耦** — 猫猫模块任何异常都不影响签到结论；整体成败只看签到
- **微信推送** — 走 Server酱（FTQQ）或 PushPlus，无需飞书/企业微信/邮箱
- **零明文入库** — 仓库不含任何凭据；token 由本机脚本导出后写入 GitHub Secret
- **多时段备份** — 每天北京时间 **08:10 / 14:10 / 20:10** 各触发一次。GitHub 的 cron 是尽力而为，可能延迟甚至丢弃某次运行，三段互为备份

## 新手最快路径

不想读完整文档？只需要 5 步：

1. 拿一个微信推送 key：[Server酱](https://sct.ftqq.com/login) 扫码登录，或 [PushPlus](https://www.pushplus.plus) 公众号拿 token
2. 申请一个 GitHub token（[第 4 步](#第-4-步配置-secrets) 有说明，**必须含 `Secrets` 权限**）
3. 装一次依赖：`pip install --user pynacl`（**没装 Python 看[这里](#没装-python-时怎么跑)**，WorkBuddy 自带解释器）
4. 在项目根目录运行 `python setup_secrets.py` —— 一条命令写入全部 3 个 Secret
5. 到 [Actions 页面](https://github.com/你的用户名/workbuddy_auto_checkin/actions) 点 **Run workflow** 试跑一次

详细说明见下方 [快速开始](#快速开始)。

## 工作原理

```text
本机（一次性）                      GitHub                           外部
┌──────────────────┐   API 加密     ┌─────────────────────────┐
│ refresh_token.py │ ─────────────► │ Secret:                 │
│  读登录态 → 解密 │                │  WB_ACCESS_TOKEN        │
└──────────────────┘                │  WECHAT_PUSH_TYPE       │
                                    │  WECHAT_PUSH_KEY        │
                                    └─────────┬───────────────┘
                                              │ 每天 cron
                                    ┌─────────▼───────────────┐        ┌──────────────┐
                                    │ Actions: wb_auto.py     │ ─────► │ copilot.     │
                                    │  签到 / 领奖 / 派出      │ ◄───── │ tencent.com  │
                                    └─────────┬───────────────┘        └──────────────┘
                                              │ webhook
                                    ┌─────────▼───────────────┐
                                    │ 微信（Server酱/PushPlus）│
                                    └─────────────────────────┘
```

### 为什么 token 必须在本机导出

桌面端把会话写在 `workbuddy-desktop.info` 里，其中 `accessToken` 是 Electron `safeStorage` 保护的 `$wbEncrypted` 信封（AES-256-GCM，密钥由客户端运行时持有）。云端 runner 既没有这份文件，也没有解开它所需的运行时，因此**无法在云端现取 token**。

`refresh_token.py` 的做法是：读出加密信封 → 起一个 WorkBuddy 的 Electron 内核子进程（`ELECTRON_RUN_AS_NODE=1`）→ 把信封通过 stdin 递进去，由客户端自己的运行时解密 → 从 stdout 取回明文 token。解密材料全程不落盘。

> **WorkBuddy 5.x 注意**：从 5.13 起客户端改为多版本目录结构，安装目录下的顶层 `WorkBuddy.exe` 只是个启动器，不接受 `-e` 参数，真正的 Electron 内核在 `versions/<版本号>/<App>-app.exe`。脚本会自动按版本号倒序探测这个内核，无需手动干预。

## 快速开始

### 开始前要有

- 一个 GitHub 账号
- 一台装过 WorkBuddy **并且登录过**的电脑（只在配置时用一次）
- **Python 3.8+**（本机导 token 用）。**没装也没关系**，WorkBuddy 桌面版自带一个解释器，见 [没装 Python 时怎么跑](#没装-python-时怎么跑)
  - `refresh_token.py` 零第三方依赖，只需标准库
  - `setup_secrets.py` 需要 `PyNaCl`（`pip install --user pynacl`），因为 GitHub 要求 Secret 必须用 box_seal 加密
- 微信（用来收推送）—— 两个渠道任选：
  - **Server酱**：扫码关注「方糖」服务号即可，零门槛
  - **PushPlus**：扫码关注「pushplus 推送加」公众号，复制 token

### 容易搞混的一点，先说清楚

下面所有命令和配置里出现的仓库名，指的都是**你自己**的那个仓库（`你的用户名/workbuddy_auto_checkin`），**不是**原作者 `FXmonkey/workbuddy_auto_checkin` 的那个。原作者的仓库只是让你 Fork 的源头，你的凭证和定时任务都配在你自己的仓库里。

### 第 1 步：把项目复制到自己账号下

两种方式都行，**推荐 Fork**，一键搞定：

**方式 A：Fork（推荐）**

1. 打开项目页 `https://github.com/FXmonkey/workbuddy_auto_checkin`
2. 点右上角 **Fork** → **Create fork**
3. 完成后你就有了 `你的用户名/workbuddy_auto_checkin`
4. **fork 完必须多做一步**：进你 fork 出来的仓库 → 点上方 **Actions** 页签 → 页面中间会有一行提示，点 **I understand my workflows, go ahead and enable them** 启用。**不启用的话定时任务不会跑。**

**方式 B：新建仓库再上传**

1. GitHub 右上角 **+** → **New repository**，名字填 `workbuddy_auto_checkin`，选 **Private**，点 **Create repository**
2. 仓库页点 **Add file → Upload files**
3. 把整个项目文件夹拖进去（**必须包含 `.github` 这个文件夹**，它是定时任务的定义），点 **Commit changes**

> 两种方式的取舍：Fork 少一步，但要多做上面第 4 小步的启用；新建仓库没有这个坑，但网页上传时容易漏掉 `.github` 这种以点开头的文件夹。二选一即可。

### 第 2 步：把代码拿到本地

后面要在你电脑上跑一次脚本导 token，所以先把代码拿到本地。两种都行：

- 网页下载：你的仓库页 → 绿色 **Code** 按钮 → **Download ZIP** → 解压
- 或用 git：`git clone https://github.com/你的用户名/workbuddy_auto_checkin.git`

### 第 3 步：导出登录凭证

在项目文件夹里运行：

```
python refresh_token.py
```

脚本会解密并把 token 打印在两个标记之间：

```text
----- 以下为 token -----
<一长串字符>
----- 以上为 token -----
```

**完整复制中间那串字符**，下一步要用。

> **装了 gh CLI 的话**（[cli.github.com](https://cli.github.com/)，已 `gh auth login`），可以让它自动写入 Secret：
>
> ```
> python refresh_token.py --gh-repo 你的用户名/workbuddy_auto_checkin
> ```
>
> 屏幕显示「已写入 GitHub Secret WB_ACCESS_TOKEN」即完成，跳到第 5 步。

### 没装 Python 时怎么跑

WorkBuddy 桌面版自带一个 Python 解释器，**装过 WorkBuddy 就等于装了 Python**，不需要额外下载安装。

它放在用户目录下：

```text
Windows     %USERPROFILE%\.workbuddy\binaries\python\versions\<版本号>\python.exe
            例：C:\Users\你的用户名\.workbuddy\binaries\python\versions\3.13.12\python.exe

macOS/Linux ~/.workbuddy/binaries/python/versions/<版本号>/bin/python3
            例：~/.workbuddy/binaries/python/versions/3.13.12/bin/python3
```

版本号会随客户端升级变化，同目录下的 `current` 文件里写着当前版本号。不确定路径时，在 PowerShell 里跑这行会自动定位：

```powershell
& "$env:USERPROFILE\.workbuddy\binaries\python\versions\$(Get-Content "$env:USERPROFILE\.workbuddy\binaries\python\versions\current" -Raw).Trim()\python.exe" --version
```

能打印出版本号就说明路径对了。把输出路径当成 `python` 用即可，比如：

```powershell
& "C:\Users\你的用户名\.workbuddy\binaries\python\versions\3.13.12\python.exe" refresh_token.py
```

> `refresh_token.py` 只用标准库，**不需要装任何第三方包**。
> 但第 4 步的 `setup_secrets.py` 需要 `PyNaCl`（GitHub 规定 Secret 必须用 box_seal 加密），这个包得单独装一次：
>
> ```
> python -m pip install --user pynacl
> ```
>
> 用自带解释器的话就是把 `python` 换成上面那个路径：
>
> ```
> & "C:\Users\你的用户名\.workbuddy\binaries\python\versions\3.13.12\python.exe" -m pip install --user pynacl
> ```
>
> `--user` 会装到用户目录，不动 WorkBuddy 客户端自己的安装目录。

### 第 4 步：配置 Secrets

有两条路，任选其一。

#### 方式 A：一条命令搞定（推荐）

先申请一个 GitHub token：打开 https://github.com/settings/tokens → **Generate new token** → **Fine-grained**：

| 字段 | 填什么 |
| --- | --- |
| Token name | 随便填，如 `workbuddy-auto` |
| Resource owner | 你的账号 |
| Repository access | **Only select repositories** → 勾选 `workbuddy_auto_checkin` |
| Permissions → Repository → **Secrets** | **Read and write** ← 这项是必需的 |
| Permissions → Repository → Contents | Read and write |

> ⚠️ **`Secrets` 权限和 `Contents` 是两套独立权限，只勾 Contents 是无法读写 Secret 的。**
> 而且修改已有 token 的权限**必须重新 Generate**，点 Save 不生效。

申请完在项目文件夹里运行：

```
python setup_secrets.py
```

> 这个脚本要往 GitHub 写 Secret，必须用 box_seal 加密，所以需要 `PyNaCl`。没装的话先跑一次：
>
> ```
> python -m pip install --user pynacl
> ```

脚本会依次引导你填 3 个值（token 输入不回显、不落盘），写完自动回读校验：

| 提示 | 填什么 |
| --- | --- |
| 粘贴 GitHub token | 刚申请的那个 |
| 微信推送渠道 | `serverchan` 或 `pushplus` |
| 推送 SendKey/token | 第 3 步拿到的（留空则不推送） |

其中 `WB_ACCESS_TOKEN` 会由脚本**自动从本机重新导出**（复用 `refresh_token.py` 的解密逻辑），你不用手动粘贴。

脚本默认操作 `Zuolijia/workbuddy_auto_checkin`，如果是别的仓库加参数：

```
python setup_secrets.py --repo 你的用户名/workbuddy_auto_checkin
```

#### 方式 B：网页手动填

打开**你自己的仓库** → **Settings** → 左侧 **Secrets and variables** → **Actions** → 点绿色的 **New repository secret**，逐条添加：

| Name | 填什么 |
| --- | --- |
| `WB_ACCESS_TOKEN` | 第 3 步导出的那串 token |
| `WECHAT_PUSH_TYPE` | `serverchan` 或 `pushplus`（任选一个） |
| `WECHAT_PUSH_KEY` | 第 3 步拿到的 SendKey（Server酱）或 token（PushPlus） |

> - **不想收到推送？** 只填 `WB_ACCESS_TOKEN` 一条即可，运行结果会写在 Actions 的 Step Summary 里；
> - 填完这个页面应该能看到一条或三条记录。

### 第 5 步：手动跑一次验证

1. 打开你的仓库 → 点上方 **Actions** 页签
2. 左侧选 **Buddy 加油站每日自动化**
3. 右侧点 **Run workflow** 下拉，再点绿色的 **Run workflow**
4. 等十几秒，刷新页面，配置了推送的渠道应该收到一条签到结果

> 这个页面显示绿色不代表签到一定成功（猫猫出问题不影响整体结论）。**以微信收到的消息为准。**

## 配置项

### Actions 侧（`wb_auto.py`）

| 变量 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `WB_ACCESS_TOKEN` | 是 | — | 访问令牌。缺失则直接退出（exit 2） |
| `WECHAT_PUSH_TYPE` | 否 | — | 推送渠道：`serverchan` 或 `pushplus`。缺失则只打印日志与 Step Summary |
| `WECHAT_PUSH_KEY` | 否 | — | 对应渠道的 key/SendKey。必须与 `WECHAT_PUSH_TYPE` 同时设置才生效 |
| `WB_ENDPOINT` | 否 | `https://copilot.tencent.com` | 接口地址 |
| `WB_RESULT_FILE` | 否 | — | 写入 Markdown 汇总表，供 Actions 的 step summary 使用 |

### 本机侧（`refresh_token.py` / `setup_secrets.py`）

| 变量 | 说明 |
| --- | --- |
| `WORKBUDDY_AUTH_FILE` | 覆盖凭据文件路径。用于非默认安装或凭据位置变动 |
| `WORKBUDDY_EXE` | 覆盖客户端可执行文件路径。自动探测失败时使用 |
| `GITHUB_TOKEN` | 跳过交互直接传入 GitHub token（仅 `setup_secrets.py`） |
| `WB_PUSH_TYPE` / `WB_PUSH_KEY` | 跳过交互直接传入推送渠道与 key（仅 `setup_secrets.py`） |
| `WB_ACCESS_TOKEN` | 跳过本机导出，直接使用给定的 WorkBuddy token（仅 `setup_secrets.py`） |

凭据文件按 `%LOCALAPPDATA%\CodeBuddyExtension\Data\Public\auth\workbuddy-desktop.info` 等常见位置探测；客户端内核按 `WORKBUDDY_EXE` → `versions/<版本号>/*-app.exe`（5.x 多版本架构）→ 旧版单文件 → 注册表的顺序探测。

## 行为矩阵

| 情况 | 行为 | `result` |
| --- | --- | --- |
| 今天未签到 | 调用领取接口 | `CLAIMED` |
| 今天已签到 | 不重复领取，读状态汇报 | `ALREADY` |
| 活动未开启 | 直接汇报，不做写操作 | `INACTIVE` |
| 猫猫已到家 | 先领这趟的旅行积分，再判断派出 | `DEPARTED` / `LIMIT_REACHED` |
| 猫猫在途中 | 汇报位置与预计到家时间，不派出 | `IN_TRIP` |
| 猫猫空闲且名额未用完 | 派出一趟 | `DEPARTED` |
| 今日名额已用完 | 读服务端 `daily_limit_reached`，不派出 | `LIMIT_REACHED` |
| 认证被拒（401/403） | 提示重新运行 `refresh_token.py` | `AUTH` |
| 网络不可达 | 有限重试后汇报，不误报成功 | `NETWORK` |
| 猫猫模块异常 | 捕获后单独汇报，不影响签到 | `ERROR` |
| 旅行状态取值未知 | 原样汇报，不做写操作 | `UNKNOWN_STATE` |
| 领取返回无法识别 | 汇报原始返回，不臆断成功 | `UNKNOWN` |

派出名额的判断读服务端下发的 `daily_limit_reached`，而不是硬撞 `depart` 接口等它报错。

## 退出码

| 码 | 含义 |
| --- | --- |
| `0` | 签到成功 |
| `1` | 签到未达成（猫猫失败不在此列） |
| `2` | 缺少 `WB_ACCESS_TOKEN` |

workflow 中脚本以 `exit 0` 收尾，只对未完成项发 `::warning::`，因此一次运行显示绿色不代表签到一定成功——**以日志、step summary 与微信推送为准**。

## 接口

均从客户端 `app.asar` 中核对并经线上实测，非网络流传版本。所有响应统一是 `{code, msg, data}` 信封，业务字段在 `data` 内，脚本用 `unwrap()` 统一解包。

```text
POST /v2/billing/meter/checkin-activity-status   查询今日签到状态
POST /v2/billing/meter/daily-checkin             领取签到积分（已签返回 code 10001）

GET  /v2/activity/growth/buddy/travel/status     查询旅行状态
POST /v2/activity/growth/buddy/travel/claim      领取已到家的旅行积分
GET  /v2/activity/growth/buddy/travel/config     获取可派目的地
POST /v2/activity/growth/buddy/travel/depart     派出一趟
```

时间戳字段（`arrive_at` / `depart_at` / `server_now`）为**秒级**，与毫秒混用会算出错误的剩余时间。

## 项目结构

```text
wb_auto.py                    云端执行主体：签到、领奖、派出、微信推送
refresh_token.py              本机一次性操作：导出 WorkBuddy token（仅标准库）
setup_secrets.py              写入 3 个 GitHub Actions Secret（支持 --refresh，需 PyNaCl）
.github/workflows/daily.yml   cron 定义与执行步骤
deploy_full.py                一键部署：用 gh CLI 自动 push + 配 Secret
deploy.bat / deploy.sh        备选：GitHub API + PAT 方式的一键部署
wps/                          WPS 金山文档版（脚本 + 说明，见 wps/README.md）
```

## 安全设计

- 仓库内不含任何凭据；token 只存在于 GitHub Secret 与运行时内存
- 解密助手只含固定代码，加密信封走 stdin，不经过 argv；密钥用后清零，不写临时文件
- 明文 token 不进入命令行、环境变量或日志；`--gh-repo` 模式下经 stdin 交给 `gh`
- GitHub token 输入不回显、不落盘；写入 Secret 时用 GitHub 仓库公钥做 box_seal 端到端加密
- 所有响应打印前过 `masked()` 脱敏，长字符串仅保留首尾若干字符
- 写操作仅在网络异常时有限重试，依赖服务端幂等避免重复提交
- 推送渠道的 key/SendKey 只用于调 https 接口，不上报任何业务数据

## 常见问题

**令牌过期** — token 由客户端签发，有效期约 28 天（`expiresIn` 2419200）。日志或推送出现「认证被拒」时，本机重跑一次即可覆盖：

```
python setup_secrets.py --refresh
```

它会自动重新导出 token 并写回 Secret，且**不会覆盖你已配好的推送渠道配置**。

> `--refresh` 模式下的行为：只更新 `WB_ACCESS_TOKEN`；已存在的 `WECHAT_PUSH_TYPE` / `WECHAT_PUSH_KEY` 保持不变。

**fork 之后 Actions 页签是空的** — fork 来的仓库默认不启用 Actions。进 Actions 页签，点页面中间的 **I understand my workflows, go ahead and enable them** 启用一次即可。

**Actions 页签看不到 workflow** — 确认 `.github/workflows/daily.yml` 已入库，且仓库的 Actions 功能未被禁用。

**写入 Secret 报 403 `Resource not accessible by personal access token`** — token 缺少 `Secrets` 权限。这是与 `Contents` 独立的一套权限，改已有 token 必须重新 **Generate**，点 Save 不生效。

**`setup_secrets.py` 报「缺少 PyNaCl」** — GitHub 要求 Secret 必须用 libsodium 的 box_seal 加密，这个脚本依赖 `PyNaCl`。装一次就好：

```
python -m pip install --user pynacl
```

> 只有 `setup_secrets.py` 需要它（写 Secret）。`refresh_token.py` 只用标准库，装不装都能跑。

**`refresh_token.py` 报「解密助手返回无效结果」** — 客户端升级后 Electron 内核路径变了。用 `WORKBUDDY_EXE` 手动指定内核（不是顶层启动器）：

```
set WORKBUDDY_EXE=E:\Program\Tecent\WorkBuddy\versions\5.13.2\WorkBuddy-app.exe
```

路径在 `<安装目录>\versions\<版本号>\` 下，文件名带 `-app` 后缀的那个才是内核。

**微信没收到消息** — 看 Actions 日志里的 `[Server酱]` / `[PushPlus]` 行，会打印接口返回码：
- Server酱 code 110 = 触发了免费版每天 5 条的限额（每天只有一次签到，应当不会触发；如反复触发说明被循环调用）
- PushPlus code ≠ 200 = 渠道异常，看返回 `msg` 字段

**Server酱没扫码也能用？** — 不行。SendKey 只是一个标识，需要你在公众号里「接收消息」才能收到推送，扫码登录后服务号会自动出现在你的微信对话列表里。

**PushPlus 怎么用一对多推送** — 拿 token 后，在 https://www.pushplus.plus/push 的「一对多推送」里加 channel；本脚本默认走「一对一个人」通道，多人场景需要小改一下接口字段（见 PushPlus 官方文档）。

**偶发 302** — 高频轮询旅行状态时网关会短暂跳转，请求层已对 3xx 退避重试。按日频执行不会触发。

**非默认安装路径** — 用 `WORKBUDDY_EXE` 指定客户端内核，用 `WORKBUDDY_AUTH_FILE` 指定凭据文件。

## 已知限制

- 只覆盖签到与猫猫旅行；**不含**断登补签、连签兑换、盲盒、任务领取等成长中心其它玩法
- 依赖客户端私有接口，客户端升级可能改变接口或凭据格式，届时需更新脚本
- 仅支持 `sym-v1` / `suite 1` 格式的加密信封；其它格式会明确返回 `UNSUPPORTED_ENVELOPE` 而非发送无效请求
- 推送文案不带签名——标题级别 emoji + Markdown 内容；如果你想要卡片/链接预览，可改用 PushPlus 的 `template: "html"`
- 仓库不收录 `refresh_token.exe` 等二进制产物（保持仓库轻量）；需要免 Python 环境时，用 WorkBuddy 客户端自带的解释器即可，见 [没装 Python 时怎么跑](#没装-python-时怎么跑)

## 备选部署：`deploy_full.py`（gh CLI）

如果你更习惯用 gh CLI 一次跑完部署，可以用这个脚本。**需要先装 gh 并登录**（不需要 PAT）：

| 步骤 | 命令 / 链接 |
| --- | --- |
| 装 gh CLI | Windows: `winget install GitHub.CLI`<br>macOS: `brew install gh`<br>Linux: `apt install gh`<br>或 https://cli.github.com/ |
| 登录 | `gh auth login`（选 HTTPS + 浏览器走 OAuth） |

然后：

```
python deploy_full.py
```

按提示填 4 个值（GitHub 用户名、仓库名、推送渠道、SendKey），脚本会 `git push` 代码并写入两个推送相关 Secret。最后屏幕会打印**剩下 2 步**的具体命令和链接。

> 备选方案：`deploy.bat`（Windows）/ `deploy.sh`（macOS / Linux）走 GitHub API + Personal Access Token，逻辑与上面一致。
