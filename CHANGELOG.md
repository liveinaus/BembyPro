# Changelog

All notable changes to Bemby are documented here.

---

## v1.7.0-patch-2

### 中文

- 更新了激活码与模板商店的发布流程。

### English

- Updated the activation code and template store publishing procedures.

---

## v1.7.0-patch-1

### 中文

- **安全与稳定** -- 提升面板连接的稳定性与安全性，并更新了存在已知安全问题的依赖。建议所有用户尽快升级。
- **随机占位符** -- `{alpha}`、`{word}`、`{num}`、`{uuid}` 等随机占位符改用更安全的随机数，适合用来生成密码。

### English

- **Security and stability** -- the panel's connections are more stable and secure, and a dependency with known security issues is updated. Upgrading soon is recommended for everyone.
- **Random placeholders** -- `{alpha}`, `{word}`, `{num}`, `{uuid}` and the other random placeholders now draw from a stronger source, so they are better suited to passwords.

---

## v1.7.0

### 中文

**网页（新菜单，Pro）**

- **多个浏览器** -- 新增「网页」菜单，在面板中同时运行多个浏览器（默认最多 3 个，可在页面中修改），每个浏览器以标签页显示，窗口自动适应面板大小。
- **环境** -- 可选「默认」（直连、默认配置文件）、「沿用任务」（使用该任务的代理与配置文件，登录状态留给任务，浏览器关闭前任务会暂停等待；任务正在运行时可直接查看它的浏览器）或「自定义」（自选代理、配置文件与浏览器）。「沿用任务」的任务列表可搜索，边滚动边加载。
- **从数据登录** -- 每个浏览器可选一条数据记录，把其中的字段填入当前输入框，自动输入身份验证器的当前验证码，并可载入保存的通行密钥。
- **输入与复制** -- Ctrl+V 粘贴、Ctrl+C 复制直接可用，中文与表情不再乱码；「输入法」开关（默认开启，记住上次选择）可用自己的输入法打中文，候选框显示在最后点击的位置；也保留剪贴板框。
- **自动关闭与恢复** -- 10 分钟无操作自动关闭，关闭前一分钟提示，可选择保持打开（最长 144 小时）；离开页面后浏览器继续运行，右下角可一键返回；最近 20 个关闭的浏览器可按原设置与标签页重新打开，不再产生重复记录。
- **标签名** -- 标签名跟随当前网站，双击可重命名。

**助手（新菜单）**

- **助手聊天** -- 在面板中与自己的助手对话，支持分支对话，并显示每周用量。开启了双重验证的账号也能登录（选择验证方式，再输入身份验证器的验证码或恢复码）。
- **「询问助手」步骤** -- 任务可把提示发给助手，可等待回答并存为变量。

**AI 智能体（MCP）**

- **更多工具** -- AI 可操作「网页」中的浏览器（点击、填写、下拉选择、悬停、切换标签页与嵌入框架、截图、运行内置验证）；读取与发送通知、等待新事件；停止运行、跳过下次运行、批量开关与删除任务、暂停模板的全部任务；查看计划、代理状态与运行详情，搜索运行日志；Telegram 话题、置顶、机器人信息、成员检查、提及、投票、表情回应、发送图片与删除自己的消息；检查会话、出口 IP、垃圾账户状态，刷新账户信息、查看登录设备、批量刷新属性与回答账户确认；整理后台任务的条目；读写数据记录与提取聊天消息；管理定时批量任务；列出与安装商店模板；管理 AI 供应商与模型；测试代理。
- **需审批的操作** -- 同步代理来源、重启面板、删除等仍需在面板或通知机器人中批准；有任务运行时重启与升级会先提示。
- **使用指南** -- 新增 get_guide，AI 首次连接即可了解 Bemby 的概念、常见操作步骤和安全规则。
- **AI 创建标记** -- AI 创建的任务与模板在面板中带「AI」标记。

**AI 模型**

- **按模型设置** -- 每个模型可设置令牌上限、关闭思考、每日或每月令牌配额（80% 与 100% 时提醒，可调整提醒比例），拖动排列备用顺序。
- **按用途与任务选择模型** -- 验证码、按钮、图片与文字可各设默认模型，任务或模板也可指定自己的模型；模板的模型在商店更新后保留。
- **用量与测试** -- 每个模型显示每日令牌图表；「测试」会检查文字、看图与九宫格图片验证码。
- **更稳定** -- 所有 AI 调用在失败时都会改用下一个模型；服务商暂时繁忙时会自动重试。

**消息**

- **悬浮窗口** -- 从日志或账户打开消息时显示为可拖动、可缩放的悬浮窗口，可最小化，也可在设置中改回整页。
- **外观** -- 聊天样式与背景与官方 Telegram 一致。
- **@提及** -- 聊天显示 @ 标记，一键跳到未读的提及，也可全部清除。
- **表情回应** -- 显示谁回应了，带头像。
- **邀请链接** -- 需要审批的链接会显示「申请加入」并正确提示已发送申请；链接无效时说明原因；已加入的聊天直接打开。
- **小程序** -- 小程序打开的 t.me 链接留在消息中打开；只在机器人尚未获准时才询问是否允许发送消息。

**通知（新菜单）**

- 所有通知（无论是否发出）都保存在可筛选的页面中，带未读标记；通知中提到的账户与聊天带图标，可在消息中打开账户、复制 @用户名、编辑后再打开链接，t.me 链接与小程序直接在消息中打开。默认不再列出未发送的任务成功通知（可在设置中保留），整个页面也可关闭。

**账户**

- **账户确认** -- 「确认号码」会自动确认；「记住两步验证密码」显示为标记，可逐个或批量回答。Telegram 发来的新设备登录等安全通知会通过通知机器人提醒。
- **运行记录** -- 每个账户可查看自己的运行记录；日志中的账户可点击跳到该账户。
- **手机视图** -- 账户名下显示垃圾检查结果、额外信息、标签与备注。
- **操作菜单** -- 电脑上较少用的操作（停用、移动、运行记录、创建任务、删除）收进「⋯」菜单。
- 点击 Telegram ID 即可复制。

**模板与任务**

- **版本历史** -- 每次保存、商店更新与恢复都会保留版本，可随时恢复。
- **批量暂停** -- 可在多个模板上一次暂停或恢复关联任务，各任务保留自己的开关；启用、停用、暂停全部前会先确认。
- **群组监测** -- 一个监测可同时看多个群组与频道；发送者筛选可填多个，并放行频道帖子与匿名管理员；新增「发出事件」步骤。
- **入群验证** -- 入群申请待审批时，可自动打开群组机器人私聊中的验证按钮。

**后台任务**

- 可拖动或通过菜单调整等待中的条目顺序，跳过或移除条目，重新加入已完成或失败的条目（已结束的任务会再次运行）；间隔可填范围（如 300-500）；可查看每个条目的运行日志与任务设置；已关闭的任务保存在历史中，可恢复。右下角任务按钮可拖到任意位置并记住。

**代理**

- **新代理核心** -- 默认使用新的代理核心，支持所有节点类型；节点更新时不会中断现有连接。
- **订阅** -- 每个订阅可设置获取时使用的 User-Agent；跳过证书检查的节点可再次使用。
- **清理** -- 删除代理来源时一并删除其导入的代理；可一键清除失效订阅的代理与早先遗留的代理；失效节点会自动移出。
- **筛选** -- 代理列表可按文字、来源、状态与出口国家筛选。
- **VPN 来源** -- WireGuard 代理来源可用一个密钥覆盖所有地点；登录型来源的登录更稳定。

**设置与界面**

- **设置搜索** -- 顶部搜索框按文字筛选各部分并逐个跳到匹配处；「通用设置 → 菜单项」可隐藏网页、助手和通知菜单；侧边栏的「有新版本」直接打开版本与更新部分。
- **实例名称** -- 「外观」中可为每个实例命名，显示在窗口标题、侧边栏、登录页与安装的应用中，方便同时打开多个面板时区分。
- **界面细节** -- 操作列固定在右侧，按钮字体统一，标记与日期不再换行，手机上页头按钮只显示图标。
- **中文** -- 消息界面与其他遗漏的英文已翻译；日期随面板语言显示。
- **帮助** -- 全面重写：按菜单顺序分节，可搜索，新增网页、助手与 AI 智能体、播放等说明，内容与当前界面一致。

**数据与备份**

- **异地备份** -- 设置中新增「异地备份 (R2)」：按设定间隔把加密的完整备份自动上传到 Cloudflare R2 等 S3 兼容存储桶，自动清理旧备份，可立即备份和下载；测试时列出目录内容，出错时显示存储桶的原始错误。
- **导入** -- 数据导入上限提高到 200 MB（可在设置中修改）；导出与导入保留任务和模板的创建者。

**其他**

- **Telegram** -- 支持更新的 Telegram 功能。
- **Emby 观看** -- 改进 Emby 观看。
- **性能** -- 大型实例运行更快，不再卡顿。
- **安全** -- 修复若干安全问题；通知机器人的审批按钮只接受本人操作。
- **运行环境** -- 更新运行环境与依赖。

### English

**Browser (new menu, Pro)**

- **Several browsers** -- a new Browser page runs several browsers in the panel at once (3 by default, changeable on the page), each in a tab, its window fitted to the panel.
- **Environments** -- Default (direct connection, default profile), From a job (the job's proxy and profile, so logins carry over; the job waits until the browser closes, and a job that is running can be watched instead) or Custom (pick the proxy, profile and browser). The From a job list is searchable and loads as you scroll.
- **Sign in from Data** -- pick a Data record per browser: its fields are typed into the focused field, an authenticator secret types its current code, and a saved passkey can be loaded.
- **Typing and copying** -- Ctrl+V and Ctrl+C work directly, with Chinese and emoji intact; an IME toggle (on by default, remembered) lets you type with your own input method, its candidates shown where you last clicked; the clipboard box stays as a fallback.
- **Auto-close and reopening** -- closes after 10 minutes without input, with a one-minute warning, unless kept open (up to 144 hours); browsers keep running when you leave the page, with a corner shortcut back; the last 20 closed browsers reopen with their setup and tabs, without duplicate entries.
- **Tab names** -- tabs follow the site you are on; double-click to rename one.

**Agent (new menu)**

- **Assistant chat** -- talk to your own assistant from the panel, with side chats and weekly usage. Accounts with two-factor authentication on can sign in (pick the method, then enter the authenticator or recovery code).
- **Ask agent step** -- a job can hand a prompt to the assistant, optionally waiting for the answer and keeping it as a variable.

**AI agents (MCP)**

- **Many more tools** -- an AI can drive the Browser page's browsers (click, fill, choose from drop-downs, hover, switch tabs and frames, take screenshots, run the built-in verification solvers); read and send notifications and wait for new events; stop runs, skip next runs, switch or delete many jobs, pause a template's jobs; read the schedule, proxy status and run details, and search run logs; Telegram threads, pins, bot info, membership, mentions, polls, reactions, sending pictures and deleting its own messages; check sessions, exit IPs and spam status, refresh account details, list signed-in devices, refresh attributes and answer account checks in bulk; rearrange a background task's items; read and write Data records and extract chat messages; manage recurring bulk tasks; list and install store templates; manage AI suppliers and models; test proxies.
- **Approvals** -- syncing proxy sources, restarting the panel and deletes still wait for approval in the panel or the notification bot; a restart or upgrade checks first whether work is running.
- **Guide** -- a new get_guide tool teaches an AI connecting for the first time how Bemby works, the usual steps for common requests, and the safety rules.
- **Made by AI** -- jobs and templates an AI creates carry an AI badge in the panel.

**AI models**

- **Per-model settings** -- each model gets its own token budget, a thinking-off switch and an optional daily or monthly token quota (warned at 80% and 100%, warning share adjustable); drag models to set the fallback order.
- **Models per task and job** -- captcha, button, picture and text tasks can each have a default model, and a job or template can pick its own; a template's model survives store updates.
- **Usage and testing** -- a tokens-by-day chart per model; Test checks text, image reading and a 3x3 picture captcha.
- **More reliable** -- every AI call moves on to the next model when one fails, and a briefly busy provider is retried automatically.

**Messenger**

- **Floating window** -- opening the Messenger from logs or accounts shows it in a window you can drag, resize and minimise, or as a page if set in Settings.
- **Look** -- chat style and background match the official Telegram apps.
- **@mentions** -- chats show an @ badge; jump to the oldest unseen mention, or clear them all.
- **Reactions** -- see who reacted, with avatars.
- **Invite links** -- links that need approval offer Request to Join and report the request as sent; a failing link says why; a chat the account is already in just opens.
- **Mini Apps** -- t.me links a Mini App opens stay in the Messenger; the write-access question is only asked when the bot is not already allowed.

**Notifications (new menu)**

- Every notification, sent or not, is kept in a filterable page with an unread badge. Accounts and chats it names get icons; open the account in the Messenger, copy usernames, edit a link before opening it, and open t.me links and Mini Apps in the Messenger. Unsent job successes are no longer listed by default (a setting keeps them), and the page can be switched off.

**Accounts**

- **Account checks** -- "still your number?" is confirmed automatically; "remember your 2FA password?" shows as a badge, answered per account or in bulk. Security notices from Telegram, such as logins from other devices, are sent through the notification bot.
- **Run history** -- each account has a run history button, and the account on a log row links to it.
- **Phone view** -- spam result, extra info, tags and notes show under the account name.
- **Row menu** -- on desktop the rarer row actions (disable, move, run history, create jobs, delete) sit in a ⋯ menu.
- Click a Telegram ID to copy it.

**Templates and jobs**

- **Version history** -- every save, store update and restore keeps a version you can restore.
- **Pause many** -- pause or resume linked jobs on many templates at once, each job keeping its own switch; enable all, disable all and pause now ask first.
- **Group watches** -- one watch can follow several groups and channels; the sender filter takes a list and lets channel posts and anonymous admins through; a new emit event step.
- **Join verification** -- when a join request goes pending, a group bot's verify button in its DM can be opened automatically.

**Background tasks**

- Reorder waiting items by dragging or from a menu, skip or remove them, and re-add finished or failed ones (an ended task runs again); the gap can be a range (such as 300-500); open each item's run log and job settings; dismissed tasks are kept in a history you can restore from. The corner task pill can be dragged anywhere and remembers where.

**Proxies**

- **New proxy core** -- a new default proxy core supports every node type; node updates no longer cut existing connections.
- **Subscriptions** -- each subscription can set the User-Agent it is fetched with; nodes that skip certificate checks work again.
- **Clean-up** -- deleting a proxy source removes the proxies it imported; a dead subscription's proxies and leftovers from earlier deletes can be cleared in one go; dead nodes are dropped automatically.
- **Filters** -- filter the proxy list by text, source, status and exit country.
- **VPN sources** -- a WireGuard source can use one key for every location; login-based sources stay signed in more reliably.

**Settings and UI**

- **Settings search** -- a search box at the top filters the sections and steps through matches; General → Menu items can hide the Browser, Agent and Notifications menus; the sidebar's Update available opens Version and updates.
- **Instance name** -- name each instance under Appearance; it titles the window, sidebar, sign-in page and installed app, so panels open side by side can be told apart.
- **Polish** -- row actions stay pinned on the right, controls share one font, badges and dates stay on one line, and page header buttons are icon-only on phones.
- **Chinese** -- the Messenger and other leftover English text are translated; dates follow the panel language.
- **Help** -- rewritten: one section per menu page, searchable, with new sections on the Browser, Agent and AI agents, and the Player, all matching the current screens.

**Data and backup**

- **Off-site backup** -- a new Settings section, Off-site backup (R2), uploads the encrypted full backup to an S3-compatible bucket such as Cloudflare R2 on a schedule, prunes old copies, and can back up now or download a copy; the test lists the folder, and errors show the bucket's own message.
- **Import** -- Data imports up to 200 MB (limit set in Settings); export and import keep who made each job and template.

**Other**

- **Telegram** -- support for newer Telegram features.
- **Emby watch** -- improved Emby watch.
- **Performance** -- large installs run faster and no longer stall.
- **Security** -- several security fixes; approval buttons in the notification bot answer only their own user.
- **Runtime** -- updated runtime and dependencies.

---

## v1.6.0

### 中文

- **代理** -- 支持更多出口 IP，随机抽取更分散；日志显示每次运行使用的出口 IP。
- **代理：更多节点类型** -- 支持 Hysteria2、AnyTLS（按需下载第二个核心）及 xhttp 的 mode / extra 参数；可读取 Clash 配置格式的订阅；经 CDN 的节点按实际出口判断。
- **TG 账号** -- 显示验证码的发送方式（App、短信、邮件等）及重发时间，支持邮箱登录；批量设置代理（需确认风控提示）；登录对话框第一步可取消。
- **消息** -- 支持机器人小组件；只有主小程序的机器人显示「打开应用」按钮；修复聊天较多时列表不全、较早的消息出现在最新消息下方的问题。
- **小程序 HTTP 调用** -- 脚本新增 ai()、readData()、leaseEmail()、emailCode()、turnstile() 等函数。
- **任务动作** -- 新增「发出信号」动作与「网页等待信号」步骤，一个任务监视网站，其他任务随之行动；并行 HTTP 抢先动作支持共享任务池与计数器；入群验证可跟随多步私聊验证（编辑中的问答、文字提问、图片验证码键盘）。
- **模板** -- 「成功于」筛选可同时选多个模板（须全部满足）；个别日期格式异常不再导致列表空白。
- **媒体同步** -- 任意观看任务都可通过二维码或链接添加到 SenPlayer。
- **AI 助手（MCP）** -- 可检查更新并升级面板，支持空闲时升级；可按令牌设置免审批；通知机器人的审批消息带「批准 / 拒绝」按钮。
- **面板** -- 有新版本时自动切换，无需强制刷新。
- **修复** -- 并行运行的浏览器不再共用同一个虚拟显示器；日志代理列正确记录浏览器步骤与自定义步骤的出口；原始 HTTP 请求正确发送 Host 与 Content-Length。

### English

- **Proxies** -- more exit IPs, and random draws spread more evenly; Logs show the exit IP each run used.
- **Proxies: more node types** -- Hysteria2, AnyTLS (through a second core downloaded on demand) and xhttp mode / extra; subscriptions in Clash config format; CDN-fronted nodes judged by their real exit.
- **TG accounts** -- shows how a login code was sent (app, SMS, email and more) and when it can be resent, with email login; bulk Set proxy (after accepting the risk notice); Cancel on the sign-in dialog's first step.
- **Messenger** -- bot widgets; an Open App button for bots that have only a main Mini App; fixes for incomplete chat lists on large accounts and older history landing below the newest messages.
- **Mini App via HTTP** -- scripts gain ai(), readData(), leaseEmail(), emailCode(), turnstile() and more.
- **Job actions** -- a Raise signal action and a Wait for signal page step, so one job watches a site and others act on it; the parallel HTTP race gains a shared work pool and counters; join verification follows multi-step private checks (edited quizzes, worded questions, picture captcha keyboards).
- **Templates** -- the "succeeded on" filter takes several templates, all required; one bad date no longer blanks the list.
- **Media sync** -- add any watch job to SenPlayer by QR code or link.
- **AI assistant (MCP)** -- can check for updates and upgrade the panel, including when idle; per-token always-approve; approval messages from the notification bot carry Approve / Reject buttons.
- **Panel** -- moves onto a new build by itself, with no forced reload.
- **Fixes** -- parallel browser runs no longer share one virtual display; the Logs proxy column records the exit for browser and custom steps; raw HTTP requests send Host and Content-Length.

---

## v1.5.14

### 中文

- **网页播放器：分享给朋友** -- 可为朋友生成链接，无需登录 Bemby 即可用所选观看任务播放；首位访客设 6 位 PIN，可限制设备数、每周或每月流量及同时播放数。朋友也可在任意 Emby 客户端里填面板地址，用链接附带的用户名密码登录。
- **网页播放器：重新设计** -- 手机、平板、电脑各有合适的布局，触控手势与全屏播放；可安装为应用；iPhone 上 MKV 可播放且有声音，直接播放也显示下载速度。
- **TG 账号：批量删除与停用** -- 批量删除（红色，需输入数量确认）会从 Bemby 移除账号并一并删除其任务，删除前列出受影响的任务；新增批量停用 / 启用。列表默认只显示启用的账号。
- **TG 账号：多选筛选与排序** -- 每个筛选项可同时选多个值；可点序号直接改位置、行内移动菜单、批量「移动到」，并可把当前排序存为手动顺序。
- **消息：Bemby 置顶聊天** -- 可在 Bemby 中置顶任意数量的聊天，不占 Telegram 的置顶名额，对所有有该聊天的账号生效，排在 Telegram 置顶之前，以琥珀色图标区分。
- **模板编辑** -- 任务选项移到动作链上方，选项、动作链与高级设置均可折叠；新增「导出」，把当前模板（含未保存修改）复制为 JSON。
- **模板商店：保留自改的默认值** -- 更新商店模板时，自己改过的选项默认值会保留，没改过的跟随商店更新。
- **任务动作** -- 新增并行 HTTP 抢先动作（多出口同时请求，先成功者胜出，支持通配符展开）；小程序 HTTP 脚本可写入数据；加入群组可加入频道的讨论组；条件判断可按数字比较（如 >=90），保存标签的值可在后续步骤中使用；简单算术验证在本地计算，不调用 AI。
- **修复** -- 未配置邮箱 API 时，租用或读取邮箱的网页步骤会在打开浏览器前就停止；「播放」移到设置上方，不易误点。
- **Emby 观看** -- 改进观看。

### English

- **Web player: share with friends** -- give a friend a link that plays from the watch jobs you pick, with no Bemby sign-in; the first visitor sets a 6-digit PIN, and links carry a device limit, a weekly or monthly traffic cap and a cap on streams at once. Friends can also add the panel's address in any Emby app and sign in with the username and password the link carries.
- **Web player: redesigned** -- layouts for phones, tablets and computers, touch gestures and fullscreen playback; installs as an app; MKV plays with sound on iPhone, and direct play shows the download speed.
- **TG accounts: bulk delete and disable** -- bulk delete (red, confirmed by typing the count) removes accounts from Bemby along with their jobs, listing those jobs first; bulk disable / enable is new. The list shows enabled accounts by default.
- **TG accounts: multi-select filters and ordering** -- each filter takes several values at once; click a position number to move a row, use the row move menu or bulk Move to..., and save a column sort as the manual order.
- **Messenger: Bemby chat pins** -- pin any number of chats in Bemby without using Telegram's pin slots; pins apply to every account that has the chat, sit above Telegram's pins and use an amber icon.
- **Template editor** -- job options sit above the action chain, and options, chain and advanced settings fold away; Export copies the template, unsaved edits included, as JSON.
- **Template store: your defaults kept** -- updating a store template keeps option defaults you changed and follows the store for the rest.
- **Job actions** -- a parallel HTTP race action (requests through several exits at once, first success wins, with wildcard expansion); Mini App HTTP scripts can save data; join group can join a channel's discussion group; conditions compare numbers (such as >=90) and a saved tag's value is usable in later steps; plain arithmetic checks are worked out locally, with no AI call.
- **Fix** -- a page step that leases or reads pool mail stops before opening the browser when the email API is not set up; Player moved down above Settings so it is not opened by accident.
- **Emby watch** -- improved Emby watch.

---

## v1.5.13

### 中文

- **代理：新的 WireGuard 来源** -- 新增两种 VPN 服务商的 WireGuard 代理来源，每个地区各成一个出口；其中一种只需账号密码，注册会自动续期。手动代理也可直接粘贴 vless / vmess / trojan 链接。
- **批量运行：安静时段与随机顺序** -- 批量任务可设每日安静时段，期间不再启动新任务（新任务默认 02:00-08:00 Asia/Shanghai，可在设置中更改或关闭）；启动时可打乱顺序，运行中的任务也可重新打乱尚未开始的任务。
- **AI 助手（MCP）** -- 可启动、暂停、恢复或取消批量运行，调整间隔与并发；新增「发送通知」动作，经设置中的通知机器人发消息给面板主人。
- **小程序 HTTP 调用** -- 脚本可识别本面板自己的账户。
- **加入群组：更稳的验证** -- 「等待后点击」的验证会等到指定按钮出现才点，不再误点诱饵；以链接形式指向本账户资料的验证提示也会被认作发给本账户。
- **Cloudflare 人机验证** -- 使用第二种浏览器引擎时，不带响应字段的 Turnstile 也能找到并点击。
- **Emby 观看** -- 改进观看。

### English

- **Proxies: more WireGuard sources** -- two new WireGuard proxy sources from VPN providers, each location its own exit; one needs only the login, and its registration renews itself. Manual proxies also take vless / vmess / trojan links as pasted.
- **Bulk runs: quiet hours and random order** -- a bulk task can have daily quiet hours in which nothing new starts (new tasks default to 02:00-08:00 Asia/Shanghai, changeable or off in Settings); a run can start in random order, and a running task can reshuffle the jobs it has not started.
- **AI assistant (MCP)** -- can start, pause, resume or cancel bulk runs and change their gap and parallel count; a new Send notification action messages the panel owner through the notification bot in Settings.
- **Mini App via HTTP** -- scripts can tell which accounts belong to this panel.
- **Join group: steadier verification** -- a wait-then-click verification waits for the named button before pressing, rather than the decoy; a prompt that links to this account's profile counts as addressed to it.
- **Cloudflare checks** -- on the second browser engine, a Turnstile widget with no response field is now found and pressed.
- **Emby watch** -- improved Emby watch.

---

## v1.5.12-patch-2

### 中文

- **加入群组：私聊验证的入群申请** -- 需要审批的群组改由机器人私聊发送验证（图片验证码、按钮或问题）时，加入群组会自动作答并等待批准，不再停在「等待审批」。
- **媒体同步：显示名称** -- 每个共享的观看任务可设置播放器显示的名称；留空时取任务名「watch」之前的部分。
- **修复** -- AI 识别的验证码不再混入形似拉丁字母的西里尔或希腊字母；Mini App 签名失败时会注明原因（如账号已冻结）。

### English

- **Join group: join requests verified in a private chat** -- when a group that approves joins has its bot send the verification privately (a picture code, buttons or a question), the join answers it and waits for approval instead of stopping at "pending approval".
- **Media sync: display name** -- each shared watch job can carry the name the player shows; left blank, it is the job name up to "watch".
- **Fix** -- AI-read captchas no longer slip in Cyrillic or Greek letters that look like Latin ones; a Mini App that Telegram will not sign now says why (for example, a frozen account).

---

## v1.5.12-patch-1

### 中文

- **加入群组：保存 Mini App 验证链接** -- 加入群组的验证按钮打开的是 Mini App 时，可把本账户那条验证的链接存入变量，交给后续步骤（如「小程序 HTTP 调用」）完成验证，不再因超时被移出群组。
- **修复** -- 一键升级时面板中途重启，不再误报升级失败。

### English

- **Join group: save a Mini App verification link** -- when a group's verification button opens a Mini App, the link of this account's own prompt can be saved to a variable for a later step (such as Mini App via HTTP) to answer, so the account is no longer removed when the countdown runs out.
- **Fix** -- a one-click upgrade no longer reports a failure when the panel restarts mid-request.

---

## v1.5.12

### 中文

**新功能**

- **AI 助手接入（MCP，Pro）** -- 在「设置 → AI 助手」生成令牌后，AI 助手可通过 `/mcp` 连接面板：查看状态、计划、任务与运行记录、日志、账户、代理、Telegram 聊天与消息、模板和数据；也可创建、修改、启用并运行任务，创建和修改模板，在测试账户上试运行模板，发送消息、点击按钮、加入或退出群组。删除操作需在面板中批准；所有调用均有审计记录，密钥一律打码；可在设置中调整每个账户的 Telegram 频率限制与任务重跑冷却时间，并可一键停用。只支持 OAuth 的网页应用（如 Claude.ai、ChatGPT、Gemini）也可通过 OAuth 登录连接，每次登录需在面板中确认；需设置 `PUBLIC_URL` 为外部访问地址。「退出所有其他设备」会吊销全部 AI 助手令牌。
- **媒体服务器同步** -- 「设置 → 媒体服务器同步」可把选定观看任务的 Emby 服务器分享给第三方播放器（地址、备用线路、登录信息与客户端身份）；每台设备一个同步密钥，只显示一次，「退出所有其他设备」即可吊销。接口说明见 docs/media-sync.md。
- **安装为应用** -- 面板可在 Chrome 或 Edge 中安装为应用（侧边栏的「安装应用」或地址栏的安装图标），以独立窗口打开；连不上服务器时显示离线提示页。需通过 HTTPS 访问。

**改进**

- 「{aiBtn}」按钮遇到简单算术题（例如「10 + 5 = ?」）时直接算出答案并点击，不再调用 AI；其他题目仍交给 AI。
- 消息页面的搜索框可输入 TG 用户 ID（数字）查找用户，包括只在群里出现过的成员；消息页面也有多处更新。
- 设置页的各个分区可折叠，默认收起，页面顶部可一键全部展开或收起；展开状态按浏览器记住，收起的分区中已填写的内容不会丢失。
- Bemby 与其 Watchtower 使用独立的 Watchtower 作用域（`bemby`），不会与主机上的其他 Watchtower 互相干扰；如主机上另有全局 Watchtower，请为其设置 `WATCHTOWER_SCOPE: none`。
- 生产环境下深色主题在页面加载时即生效，不再先闪一下浅色。
- 依赖更新。

**修复**

- 账户已被 Telegram 封禁或注销时，认证会直接提示，并在账户上标记「已封禁」，不再发送一个永远收不到的验证码。

### English

**New**

- **AI agent access (MCP, Pro)** -- with a token from Settings → AI agents, an AI agent connects to the panel at `/mcp`: it can read status, the schedule, jobs and their runs, logs, accounts, proxies, Telegram chats and messages, templates and Data, and it can create, edit, enable and run jobs, create and edit templates, try a template on a test account, send messages, press buttons, and join or leave chats. Deletes wait for approval in the panel; every call is audited with secrets masked; per-account Telegram limits and a job re-run cooldown are set in Settings, and a kill switch stops it all. Web apps that only connect over OAuth (such as Claude.ai, ChatGPT and Gemini) can sign in that way, with each sign-in approved in the panel; set `PUBLIC_URL` to the address they reach the panel by. Signing out all other devices revokes every agent token.
- **Media server sync** -- Settings → Media server sync shares the Emby servers of chosen watch jobs with third-party players (addresses, backup routes, sign-in and client identity). Each device gets its own sync key, shown once and revoked by signing out all other devices. The API is described in docs/media-sync.md.
- **Install as an app** -- the panel can be installed from Chrome or Edge (**Install app** in the sidebar, or the install icon in the address bar) and opens in its own window, with an offline page when the server cannot be reached. It needs HTTPS.

**Improvements**

- `{aiBtn}` answers plain arithmetic questions (such as "10 + 5 = ?") by working out the sum and pressing that button, with no AI request; anything else still goes to the AI.
- The messenger search finds a user by their numeric TG user ID, including members seen only in a group, and the messenger view has a number of updates.
- Settings sections fold away, starting closed, with Expand all and Collapse all at the top. Which ones are open is remembered per browser, and nothing typed into a closed one is lost.
- Bemby and its Watchtower use a Watchtower scope of their own (`bemby`), so they keep apart from any other Watchtower on the host; give a host-wide Watchtower `WATCHTOWER_SCOPE: none`.
- In production the dark theme applies from the first paint, with no flash of light.
- Dependency updates.

**Fixes**

- A Telegram account that has been banned or deleted now says so at sign-in and is marked blocked, instead of waiting for a code that never comes.

---

## v1.5.11

定时批量任务：每天在设定时间自动开始和停止批量运行，可按标签条件挑选账户；小程序与验证类动作更可靠。

Recurring bulk tasks start and stop a bulk run at set times every day, and can pick accounts by tag conditions; Mini App and verification actions are more reliable.

### 中文

**新功能**

- **定时批量任务（Pro）** -- 在任务页面点「定时」，保存账户与模板的组合。每个运行日到开始时间自动启动批量运行，到停止时间连同运行中的任务一起停止；开始与停止时间可固定，也可在范围内每天随机抽取。可按星期选择运行日、每天打乱顺序；服务器停机错过开始时间时会补启动。运行中修改会立即生效，可「暂停今天」或「停用」之后的运行日。
- **按标签条件挑选账户** -- 定时批量任务可设置标签条件，每天开始时重新筛选符合条件的账户，当天运行期间保持不变。
- **小程序与回复检查支持占位符** -- 打开小程序与回复检查的联系人可使用前面步骤得到的变量；打开小程序可设置按钮最长时效，过旧的按钮不会被打开。
- **验证按钮跟随回调链接** -- 加入群组时，验证按钮回调返回的链接会被继续打开，而不是直接当作已验证。
- **AI 网页验证码支持单图题** -- 可完成点选一个或多个位置、拖动拼图类的单图验证码。
- **消息中的 @用户名可点击** -- 消息页面里的 @用户名会显示为链接。

**改进**

- 后台任务卡片在已完成数量旁显示正在运行的任务数。
- 从日志打开任务设置时直接在原处打开，不再跳转到任务页面。
- 批量创建任务对话框中时区说明下方的间距。

### English

**New**

- **Recurring bulk tasks (Pro)** -- the Jobs page "Recurring" button saves a pick of accounts and templates. On each run day a bulk run starts at the start time and is stopped, running jobs included, at the stop time; both times can be fixed or drawn at random within a range each day. Run days can be chosen by weekday and the order shuffled daily; a start missed while the server was down happens late. Edits apply to the running task at once, and a task can be paused for today or disabled for later run days.
- **Pick accounts by tag condition** -- a recurring bulk task can take tag conditions; matching accounts are looked up when each day's run starts and kept for that run.
- **Placeholders in Mini App and reply-check contacts** -- the contact of open Mini App and reply checks can use variables from earlier steps; open Mini App can skip buttons older than a set age.
- **Verify buttons follow their callback link** -- when joining a group, the link a verify button's callback answers with is followed instead of the press being taken as verified.
- **Single-picture challenges in the AI web captcha** -- click one or several points, or drag a piece.
- **Clickable `@handles` in messages** -- bare `@handles` in the messenger are shown as links.

**Improvements**

- Background task cards show how many jobs are running next to the finished count.
- Job settings opened from the logs open in place instead of switching to Jobs.
- Spacing under the time zone note in the bulk create jobs dialog.

---

## v1.5.10-patch-2

### 中文

- **改进 Emby 观看**

### English

- **Improved Emby watch**

---

## v1.5.10-patch-1

### 中文

- **商店模板可带连续失败停用** -- 从模板商店安装或更新的模板会带上作者设置的「连续失败多少天后停用」，加入群组类模板设为 3 天。

### English

- **Store templates carry the failed-days switch-off** -- a template installed or updated from the store takes its author's "switch off after failing N days in a row" setting; the join templates use 3 days.

---

## v1.5.10

批量任务可安排稍后开始；运行中的批量任务可调整并发与上限；连续多天失败的任务可自动停用；监视类动作可在指定时间停止；数据库清理不再卡住面板。

Bulk tasks can be scheduled to start later, and a running batch's settings can be changed; jobs can switch themselves off after failing several days in a row; watch actions can stop at a time of day; and database cleanup no longer freezes the panel.

### 中文

**新功能**

- **稍后开始批量任务** -- 账户批量对话框、任务运行对话框与账户运行任务对话框新增「稍后开始」。等待期间不占用队列、账户或任务，重启后仍会保留；开始前可修改开始时间、间隔、并发与上限，卡片上可「立即开始」或取消。
- **调整运行中的批量任务** -- 运行中的批量任务可修改并发数、运行上限与无结果检查；运行对话框会记住上次的设置。
- **连续失败自动停用** -- 模板可设置任务连续失败多少天后自动停用（默认关闭），任务可跟随模板、自行设置或填 0 关闭。一天只在最后一次运行失败且没有当日补运行时计一次，任何一次成功都会清零。备份、恢复与复制模板时一并保留。
- **监视动作按时间停止** -- 监视按钮、监视码与等待群消息等动作可设为到某个时刻停止，而不只是运行若干小时。
- **小程序 HTTP 并发请求** -- mini_app_http 脚本新增 apiBatch，可按设定速率并发发送请求，遇到 429 自动暂停重试，并可在第一个命中时停止。
- **改进 Emby 观看**

**修复**

- 数据库清理不再长时间卡住面板：空间分小段释放，日志按批删除。新数据库默认使用增量回收，已有数据库可在 设置 → 日志保留 → 数据库 中点击「立即压缩」切换一次。

### English

**Features**

- **Start bulk tasks later** -- the account bulk dialogs, the jobs run dialog and the account run-jobs dialog gain "Start later". A scheduled task holds no queue, accounts or jobs while it waits and survives a restart; its start time, gap, parallel count and limits can be changed until it starts, and its card offers Start now and Cancel.
- **Change a running batch** -- a running batch's parallel count, run limit and no-result check can be changed, and the run dialogs remember their last settings.
- **Switch off after repeated failures** -- templates can switch their jobs off after failing a set number of days in a row (off by default); a job follows its template, sets its own, or uses 0 for off. A day counts once, only when its last run failed with no same-day rerun left, and any success resets the count. Kept by backup, restore and template duplicate.
- **Watch actions stop at a time of day** -- the button, code and group message watches can stop at a set time instead of after a number of hours.
- **Parallel Mini App HTTP requests** -- mini_app_http scripts gain apiBatch, which sends requests at a set rate in parallel, pauses and retries on a 429, and can stop at the first hit.
- **Improved Emby watch**

**Fixes**

- Database cleanup no longer freezes the panel: free space is given back in small slices and logs are deleted in batches. New databases use incremental auto-vacuum; an existing one switches after one Compact now under Settings → Log Retention → Database.

---

## v1.5.9

日志详情可设为从新到旧显示，长时间运行的任务无需滚动即可看到当前状态；「等待群组消息」可只看监视开始后的新消息。

A run's log detail can be listed newest first, so a long-running job's current status is at the top; the group message wait can count only messages that arrive after it starts.

### 中文

**新功能**

- **日志详情顺序** -- 设置中新增「最新记录显示在最上方」，展开日志时按从新到旧列出步骤、签到尝试与观看剧集，运行中的任务新步骤出现在顶部。默认关闭。
- **等待群组消息：只看新消息** -- 新增选项，忽略监视开始时群里已有的消息，只有之后新到的才算，避免残留的旧消息立即触发。

### English

**Features**

- **Log detail order** -- a "Show newest entries first" setting lists an expanded log's steps, check-in attempts and watched episodes from newest to oldest, so a running job's new steps appear at the top. Off by default.
- **Group message wait: new messages only** -- a new option ignores messages already in the group when the watch starts, so a lingering old match no longer fires straight away.

---

## v1.5.8

任务可在 web-android-api 安卓手机的 Firefox / Chrome 上运行，并可从眼睛按钮实时观看；模板与任务可自选并排序使用的浏览器；日志可按日期筛选；内存面板会区分 JS 堆耗尽与系统内存不足。

Jobs can run on the Firefox or Chrome of a web-android-api Android phone and be watched live from the eye button; templates and jobs pick and order the browsers they use; logs filter by date; and the memory panel tells a full JS heap apart from the system running out of memory.

### 中文

**新功能**

- **安卓手机浏览器（web-android-api）** -- 设置中新增 web-android-api 手机卡片，填写地址与 API 密钥并可测试连接（仍兼容环境变量 WAA_BASE_URL / WAA_API_KEY）。之后任务可在手机的 Firefox 或 Chrome 上运行，使用真实触控，Turnstile 复选框会被真实点击。手机运行时整台设备经任务的代理出口上网（含 VLESS、VMess、Trojan、Shadowsocks 节点），时区随出口设置。卡片中可勾选要使用的手机浏览器，未勾选的不会出现在任何地方。
- **实时观看手机运行** -- 手机上的运行同样显示眼睛按钮，打开后居中显示手机画面，默认只看不动，可接管操作。
- **自选浏览器** -- 模板与任务可设为自动（跟随设置），或勾选并排序 Pro 版浏览器、免费版浏览器、第二种浏览器引擎与手机浏览器；运行时依次尝试，当前浏览器不可用、无法启动或 Cloudflare 校验在所有出口都被拒绝时换下一个。
- **浏览器测试** -- 可勾选要测试的浏览器（包括手机浏览器），每次从干净的浏览器开始；可暂停与继续；保留最近 50 次结果并可逐列对比。
- **日志按日期筛选** -- 今天、昨天、最近 7 天、最近 30 天或自定义日期范围，按浏览器所在时区计算，并记住所选项。
- **回复指定消息** -- 自定义任务新增动作：按消息链接回复自定义内容，支持私有、公开、话题与频道评论链接。
- **等注册码** -- 可同时监听多个群；可在开放注册时（群内通知或公布的开放时间）直接继续后续步骤；可一次同时发送多个码。
- **模板批量操作** -- 模板页的批量按钮合并到「批量操作」对话框，并新增批量设置重要与当日失败补运行。
- **内存面板** -- 显示 JS 堆及其上限，堆接近上限时日志告警；进程异常退出时注明是 JS 堆耗尽、系统内存不足，还是两者都未接近上限。内存较大的机器可用 NODE_OPTIONS=--max-old-space-size 调高堆上限。
- **更快加载** -- 面板只加载当前使用的语言。

**修复**

- 以占位符写成的任务输入（如 {randomFirstName}{num:3}）在使用时会被正确展开。
- 内存面板的峰值不再低于当前占用。
- 安全加固：导出账户与完整备份需再次输入管理员密码，新密码至少 8 位，代理与页面请求增加更多防护。

### English

**Features**

- **Android phone browsers (web-android-api)** -- a web-android-api phone card in Settings takes the address and API key, with a connection test (WAA_BASE_URL / WAA_API_KEY still work). Jobs can then run on the phone's Firefox or Chrome with real touches, the Turnstile checkbox included. A phone run sends the whole device out through the job's proxy (VLESS, VMess, Trojan and Shadowsocks nodes too), with the exit's time zone. Tick boxes in the card choose which phone browsers are offered at all.
- **Watch a phone run live** -- the eye button now shows for runs on the phone too, opening the phone's screen centred, hands-off until you take control.
- **Choose the browsers** -- templates and jobs run on auto (the browser in Settings) or a ticked, ordered list of the Pro browser, the free build, the second browser engine and the phone browsers; a run moves to the next when one is unavailable, cannot start, or has its Cloudflare check refused through every exit.
- **Browser test** -- tick which browsers to test (the phone's included), each starting clean; pause and resume; the last 50 results are kept and compared column by column.
- **Filter logs by date** -- today, yesterday, the last 7 or 30 days, or a custom range, in the viewer's own time zone; the choice is remembered.
- **Reply to a message** -- a new custom job action replies to a message named by its link: private, public, forum topic and channel comment links.
- **Code watch** -- several groups at once; carries on when registration opens to everyone (a group notice or a published opening time); can send several codes at once.
- **Template bulk actions** -- the templates page's bulk buttons move into one Bulk Actions dialog, which also sets Important and same-day rerun in bulk.
- **Memory panel** -- shows the JS heap against its limit and warns in the log as it nears it; after an abrupt exit it says whether the heap filled, the system ran out of memory, or neither was near a limit. On a larger host, raise the heap limit with NODE_OPTIONS=--max-old-space-size.
- **Faster load** -- the panel loads only the language in use.

**Fixes**

- A job input written in placeholders (such as {randomFirstName}{num:3}) is filled in when used.
- The memory panel's peak never reads below the current figure.
- Hardening: account and full exports ask for the admin password again, new passwords need 8 characters, and proxied pages and fetches are better guarded.

---

## v1.5.7

模板可暂停全部关联任务；可标记重要任务并只通知重要任务；新增当日失败补运行；任务与日志在「全部」下处理上万条也流畅。

Templates can pause all their jobs; important jobs, with notifications for those only; failed jobs can run again the same day; and the Jobs and Logs pages stay fast showing tens of thousands of rows at once.

### 中文

**新功能**

- **暂停所有关联任务** -- 模板行新增暂停/恢复按钮：暂停期间该模板的任务都不运行，各任务自己的启用状态保持不变，恢复后照常运行。适合等待外部条件，例如加群的邀请链接失效时先暂停，换好新链接再恢复。
- **重要任务** -- 模板与任务都有「重要」设置（默认否）；任务可跟随模板，也可自行设为是或否。设置 → 通知 新增「只通知重要任务」，开启后只有重要任务发送成功或失败通知。列表中重要任务以星标显示。
- **当日失败补运行** -- 模板与任务都可开启（默认关闭），任务可跟随模板或自行设置。运行失败后当天每隔设定小时数（默认 6 小时）再运行一次，直到成功，不顺延到第二天；若下一次已超过当天，则在当天最后一小时（23:00–23:59）随机运行一次，23:00 后失败当天不再补运行。表单中列出完整规则。
- **任务与日志支持上万条** -- 选「全部（不分页）」时只绘制屏幕附近的行，全选与批量操作仍作用于全部；任务列表不再随每行下载完整配置，打开编辑时再单独加载。
- **更紧凑的任务选项** -- 一次性任务、重要、当日失败补运行排成一行，说明放在问号提示里。
- **小程序以桌面客户端身份打开** -- 小程序看到的是 Telegram 桌面客户端，每个账户使用固定的日间或夜间主题，并像真实客户端一样回应小程序的请求（主题、视口、安全区域、写入权限等）。
- **代理出口国家** -- 代理列表显示每个出口所在国家，点击名称可查询当前出口 IP。
- **区域节点** -- 按区域划分的 Worker 节点可加入自动代理抽取。

**修复**

- 代理供应商同步后先等节点就绪再测试，新节点不再一开始就全部失败。
- 第二种浏览器可在 1GB 内存限制的容器中安装；安装被系统终止时会写明原因。
- 一次运行中页面跳转较多时，通行密钥（安全密钥）注册不再因验证器失效而失败。

### English

**Features**

- **Pause all linked jobs** -- a pause/resume button on a template's row holds every job of that template back without touching each job's own enabled setting; on resume they run as before. Handy while waiting on something outside, such as a group's invite link that stopped working.
- **Important jobs** -- templates and jobs both have an Important setting (off by default); a job follows its template or sets Yes or No of its own. Settings → Notifications gains "Important jobs only", so success and failure notices come only from important jobs. A star marks them in the lists.
- **Rerun the same day if failed** -- on templates and jobs (off by default; a job follows its template or sets its own). After a failed run the job runs again every set number of hours (6 by default) for the rest of the day until one succeeds, never carrying over to the next day; when the next try would land after midnight it runs once at a random minute in the last hour (23:00-23:59), and a failure after 23:00 is not rerun. The forms spell out the rules.
- **Jobs and Logs at scale** -- with "All" chosen, only the rows near the screen are drawn, while select-all and bulk actions still cover every row; the job list no longer carries each job's full config, which the edit form loads on its own.
- **Compact job options** -- One time, Important and same-day rerun sit in one row, with their hints behind question marks.
- **Mini Apps open as a desktop client** -- a Mini App sees Telegram Desktop, with a day or night theme fixed per account, and its requests (theme, viewport, safe areas, write access) are answered as a real client would.
- **Proxy exit countries** -- the proxy list shows each exit's country, and clicking a name looks up its current IP.
- **Region nodes** -- region-split Worker nodes join automatic proxy draws.

**Fixes**

- A provider sync waits for its nodes before testing them, so new nodes no longer fail at first.
- The second browser installs in a container with a 1 GB memory limit, and an install the system kills says so.
- Registering a passkey (security key) no longer fails in a run that moves through many pages.

---

## v1.5.6

可在两种内置浏览器之间选择；日志可按模板筛选；监视群组可超过 24 小时；新增「等待群消息」动作与更多抢红包玩法。

A second built-in browser to choose from; logs filtered by template; group watches that run past a day; a new Wait for a group message action and more ways to claim red packets.

### 中文

**新功能**

- **第二种内置浏览器** -- 设置 → 浏览器设置 中可在两种内置浏览器之间选择，所有任务使用所选的那一个；第二种按需下载（约 1.3GB，含所需系统库，镜像本身不变大）。浏览器配置按浏览器分开保存，来回切换不会丢失登录；设置页的浏览器测试会用同一出口依次测试已安装的浏览器以便比较；日志会写明每个网页步骤所用的浏览器。选择第二种浏览器时，设为「仅 Pro」或「仅免费版」的任务也在它上面运行，不占用授权；含通行密钥注册步骤的任务始终使用第一种浏览器。
- **按模板筛选日志** -- 日志页新增模板下拉，可只看某个模板下所有任务的运行记录，任务下拉随之只列出该模板的任务。
- **批量停止或重新运行** -- 在日志页勾选多条记录后，可停止或重新运行它们所属的任务。
- **监视可超过 24 小时** -- 监视按钮、监视码、监视口令、等待群消息按填写的小时数运行（最长 480 小时）；运行期间该任务的下一次定时启动会因仍在运行而跳过。
- **等待群消息** -- 新动作：等到群里出现匹配的消息（可限定发送者）再继续后续步骤，消息内容可用 `{message}`，适合等开放注册再抢注。
- **抢红包** -- 点击前可先在群里说一句；按钮可写成 `/正则/`，一条消息多个按钮时可随机或由 AI 选（问答、九宫格红包），被别人占用时换同一消息的下一个；可限定只看含指定文字的消息。新增「监视口令」动作，领取没有按钮、需发口令的红包。
- **模板商店** -- 可按更新时间排序，或只显示有新版本的模板；新增「抢红包」与「抢注」分类。
- **常用模板** -- 在账户页为账户运行模板任务时，最常运行的模板显示在「常用」一栏，一键选中。
- **数据导出预览** -- 导出为文本时，预览可展开显示全部行。

**修复**

- 任务发出的消息按原样发送，带 `**` 的遮码不再被吞掉。
- 按钮弹窗已表明失败时立即结束，不再空等消息被编辑。
- 换按钮的监视遇到不认识的回复时放弃该消息，按钮数据失效时跳过该按钮。
- 口令红包识别新的消息格式；以问题形式出现的寄语改为作答，不再原样复述。
- 按需下载的组件（如 VNC）在 Docker 镜像中无法安装的问题。

### English

**Features**

- **A second built-in browser** -- Settings → browser settings chooses between two built-in browsers, and every job uses the one chosen; the second downloads on demand (about 1.3 GB with the system libraries it needs, so the image does not grow). Browser profiles keep a half per browser, so switching back and forth loses no sign-ins; the browser test in Settings runs each installed browser through the same exit for comparing them; and the log names the browser behind each web step. With the second browser chosen, jobs set to Pro only or Free only run on it too, taking no licence seat; a job with a step that registers a passkey always runs on the first browser.
- **Logs by template** -- a template dropdown on the Logs page shows the runs of every job built on one template, and narrows the job dropdown to that template's jobs.
- **Stop or restart in bulk** -- with runs ticked on the Logs page, stop or restart the jobs they belong to.
- **Watches past a day** -- Watch buttons, Watch codes, Watch passphrase and Wait for a group message run for the hours they are given (up to 480); meanwhile the job's next scheduled start finds it still running and is skipped.
- **Wait for a group message** -- a new action that carries on once a group posts a matching message (from one sender, if set), with the message as `{message}` -- for a sign-up that opens without warning.
- **Red packets** -- say a line in the group before pressing; a button may be written `/regex/`, one of several picked at random or by the AI (quiz and grid packets), and the next one on the same message tried when one is taken; a watch can be limited to messages carrying some text. A new Watch passphrase action claims packets that have no button and want a passphrase said.
- **Template store** -- sort by last update, or show only templates with a new version; new red packet and sign-up categories.
- **Frequent templates** -- running template jobs for an account from the Accounts page, the templates run most sit under Frequent, one click each.
- **Data export preview** -- exporting as text, the preview can show every line.

**Fixes**

- A job's messages go out as typed, so a masked code's `**` is no longer eaten.
- A button press whose popup already says it failed ends at once instead of waiting for an edit.
- A move-on button watch leaves a message on an answer it does not know, and skips a button whose data went stale.
- Passphrase red packets in the newer message format are recognised, and a greeting that asks a question is answered rather than repeated.
- Components downloaded on demand (VNC, say) could not be installed in the Docker image.

---

## v1.5.5

可跳过每份积分太少的红包；道谢默认直接发在群里；新增「保存数据」步骤，把机器人回复中列出的每一项存入数据文件夹。

Small red packets can be skipped; the thank-you is said plainly in the group by default; and a new Save data step stores each item a bot's reply lists in a data folder.

### 中文

**新功能**

- **跳过小红包** -- 可设置「每份至少」：消息中 总积分 ÷ 份数 低于此值的不点，并在运行日志中记一行；不含总额的消息照常点。
- **道谢直接发在群里** -- 抢到红包后的道谢默认直接发在群里；新增「以回复红包的方式道谢」，选 是 则像以前一样回复红包消息。
- **保存数据** -- 新的自定义步骤：用正则匹配机器人回复，每个匹配写一条记录到数据文件夹（键和 JSON 值可用命名分组、{match}、{accountName}、{accountPhone}）；已存在的键不覆盖，重复运行只添加新的。

### English

**Features**

- **Skip small red packets** -- an "At least a share" minimum: a message whose total divided by its share count is below it is left alone and noted in the run log; a message that states no amount is pressed as usual.
- **Thank-you said plainly in the group** -- the thank-you after a red packet win is now sent straight to the group; the new "Thank as a reply to the packet" switch replies to the packet as before.
- **Save data** -- a new custom step: a regex runs over the bot's reply and each match writes one record to a data folder, its key and JSON value filled from named groups, {match}, {accountName} and {accountPhone}. Keys already there are left alone, so a rerun adds only what is new.

---

## v1.5.4

内置网页播放器，可直接用 Emby 观看任务的身份在浏览器里观看；TG 账户可打标签（可带值）并按标签筛选；可从账户列表为选中账户批量运行模板任务；新增「小程序 HTTP 调用」，不开浏览器直接调用小程序接口；支持由守护机器人在小程序中审核的入群申请。

A built-in web player that watches as an Emby watch job; Telegram accounts take tags (with optional values) and the list filters on them; template jobs run for the selected accounts from the account list; a new "Mini App via HTTP" step calls a Mini App's own API with no browser; and groups whose join requests a guard bot decides in a Mini App can now be joined.

### 中文

**新功能**

- **网页播放器** -- Emby 观看任务新增「在浏览器中观看」，以该任务的登录、UA、设备名和代理打开内置播放器（基于 Bemplayer），服务器看到的始终是同一台设备。侧边栏新增「播放」入口（Pro），可选任意观看任务浏览并播放其服务器上的内容（只沿用其登录、UA、设备名和代理）。设置中可关闭播放器，默认开启；关闭后菜单与任务中的入口隐藏，已打开的播放器在下一次请求时停止。
- **账户标签** -- TG 账户可添加标签，标签可只有名称，也可带值（如「积分: 12345」）。可在账户编辑中或批量添加，显示在「附加信息」列；列表上方的标签栏可按标签筛选，搜索框也会匹配标签值。账户导出/导入与完整备份都会带上标签。
- **按标签值筛选与自动打标签** -- 筛选面板可添加标签条件（有/没有、=、≠、包含、> ≥ < ≤，全部满足才显示），数字比较忽略千位逗号。账户批量任务可给每个成功的账户加上标签；新增自定义步骤「保存标签」，按正则从回复中读取值（或直接填写）写到本次运行的账户上。
- **从账户列表运行模板任务** -- 选中账户后选择模板，这些模板为选中账户建的任务（包括已关闭的）会在一个后台队列中依次运行；已在运行或排队的任务会跳过。
- **小程序 HTTP 调用（无浏览器）** -- 新的自定义步骤：由 Telegram 按本任务账户签名小程序后，运行模板中的脚本直接调用小程序自己的接口，每轮只是几个请求，几乎不占内存和 CPU。脚本在沙盒（QuickJS）中运行，只能访问该小程序所在网站，请求从任务的出口（默认账户自己的代理）发出；登录凭据过期时可重新签名。脚本的日志在运行中实时显示；网络出错时会说明具体原因（连接被拒、超时、代理无法连通等）。
- **守护机器人审核的入群** -- 群组把入群申请交给机器人在小程序中审核（如 Group Help 的「Group rules / I accept」）时，消息页的加入和邀请链接加入会打开该小程序；新增任务步骤「通过机器人小程序入群」：提交申请、打开小程序（默认等 5 秒后点「I accept」），然后等待入群结果。
- **观看任务记录代理** -- Emby 观看的运行日志会显示本次使用的出口（按代理列表中的名称，或直连）；失败时错误信息末尾也附上出口。

**修复**

- **Bemby 密钥标记不更新** -- 在编辑窗口添加 Bemby 的通行密钥后，列表中该行的标记立即变为绿色，不必刷新列表。
- **后端未就绪时打开面板** -- 面板打开时若后端尚未启动，授权读取失败会自动重试，不再隐藏所有 Pro 工具直到手动刷新。

### English

**Features**

- **Web player** -- Emby watch jobs gain "Watch in browser", which opens a built-in player (based on Bemplayer) signed in as that job, with its User-Agent, device name and proxy, so the server sees one device throughout. A Player entry in the sidebar (Pro) opens it on its own, to pick any watch job and watch anything on its server (only its sign-in, User-Agent, device name and proxy are used). A Settings switch turns the player off (on by default); off hides it from the menu and the jobs, and a player already open stops at its next request.
- **Account tags** -- a Telegram account can carry tags, a name alone or a name with a value ("points: 12345"). Edit them in the account dialog or in bulk; they show in the Extra Info column, a tag bar over the list filters on them, and the search box matches their values. Account export/import and the full backup carry them.
- **Tag value filters, and tags set by tasks** -- the filter panel takes tag conditions (has / lacks, =, ≠, contains, > ≥ < ≤), all of which must hold; number comparisons ignore thousands commas. Account bulk tasks can tag each account they succeed on, and a new custom step, Save tag, writes a tag onto the run's account, its value read off the reply by a regex or given outright.
- **Run template jobs from the account list** -- select accounts, pick templates, and every job those templates made for them runs in one background queue, switched-off jobs included; jobs already running or queued are skipped.
- **Mini App via HTTP (no browser)** -- a new custom step. Telegram signs the Mini App for the job's account, then the template's script calls the app's own API: a few small requests a round, next to no memory or CPU. The script runs sandboxed (QuickJS), reaches only the app's own site, and its calls leave by the job's exit (the account's proxy by default); the sign-in can be renewed when it expires. Its log lines show on the run as they are written, and a network failure says what failed (refused, timed out, a proxy that would not tunnel).
- **Joins decided by a guard bot** -- for a group that hands its join requests to a bot's Mini App (Group Help's "Group rules / I accept"), joining from the messenger, or by invite link, now opens that app; and a new job step, Join through the bot's app, files the request, opens the app (by default waits 5 s and presses "I accept"), then waits for the membership.
- **Watch runs name their proxy** -- an Emby watch run's log shows the exit it left by (as the proxy list names it, or direct), and a failed run's error ends with it.

**Fixes**

- **Bemby passkey tag** -- after adding Bemby's passkey in the edit dialog, the row's tag turns green at once instead of after the list is reloaded.
- **Panel opened while the backend starts** -- a failed licence read is retried, rather than hiding every Pro tool until a manual reload.

---

## v1.5.3

Emby 观看的播放时长可设为一个范围，每次运行随机取一个时长；关联模板的观看任务可设置自己的播放时长，保存任务或模板时不再被覆盖。

An Emby watch's play duration can be a range, with each run watching a random length from it; and a watch job linked to a template can set its own play duration, which saving the job or the template no longer overwrites.

### 中文

**新功能**

- **播放时长范围** -- Emby 观看任务与模板的「播放时长（秒）」可填一个时长（如 `1200`）或一个范围（如 `500-1800`）。范围内每次运行随机取一个时长（含两端）；单个时长仍会随机增加 0-10%。少于 30 秒或无法识别的内容在保存时会提示。
- **关联模板任务的播放时长** -- 关联了模板的观看任务现在可以在任务编辑中设置自己的播放时长（也可以是范围）；留空则跟随模板，输入框中以灰字显示模板的时长。

**修复**

- **保存后播放时长被重置** -- 关联模板的观看任务若带有自己的播放时长，保存该任务或保存模板时会被重置为模板的时长。现在两种保存都会保留任务自己的时长；只是沿用模板旧值的任务仍会跟随模板的新值。

### English

**Features**

- **Play duration ranges** -- an Emby watch job's or template's Play Duration (s) takes one length (`1200`) or a range (`500-1800`). A range has each run watch a random length from it, both ends included; a single length still gets 0-10% added. Anything under 30 seconds, or that cannot be read, is refused on save.
- **A linked watch job's own play duration** -- a watch job linked to a template can now set its own play duration (a range too) in the job editor. Blank follows the template, whose length shows in the field as a placeholder.

**Fixes**

- **Play duration reset on save** -- a linked watch job holding its own play duration had it reset to the template's when the job, or the template, was saved. Both saves now keep it; a job that only carried the template's old value still follows the template's new one.

---

## v1.5.2

浏览器每天定时自动升级（只在无人使用时）；计划页可点开任务查看详情并手动设定下次运行时间；修复全天监听群组的任务在数小时后断开连接的问题。

The browser upgrades itself daily at a set time, only while it is idle; a run on the Schedule page opens its job's details and its time can be set by hand; and a group watch no longer loses its Telegram connection a few hours in.

### 中文

**新功能**

- **浏览器定时自动升级** -- 设置 → 浏览器 新增每日自动升级，默认开启、默认 05:00（按面板默认时区），时间可修改。已安装的 Pro 版与免费版各自升级到最新构建；新版本下载到旧版本旁边，完成后才删除旧版本。只在没有浏览器运行、也没有安装进行时执行，升级期间新启动的浏览器会稍等片刻；到时浏览器正被使用，会在 3 小时内每分钟重试，仍在使用则当天跳过。设置页显示上次检查的结果。
- **计划页任务详情与手动定时** -- 点击计划中的任务，可查看类型、账户、目标、时间窗口、运行间隔、上次成功、代理与下次运行时间，并可直接设定下次运行的日期时间（可在时间窗口之外），也可跳过这次或打开任务编辑。手动设定的时间以图钉标出，重启与备份恢复后保留，「重新打乱」不会移动它；之后的运行照常排期。
- **watch_buttons 抢到后致谢** -- 抢到红包后可在群里回复致谢：从回复列表中随机选取，或按 AI 提示生成（失败时改用列表），可按弹窗内容判断是否致谢，并随机延迟片刻，不影响继续监听。
- **编辑 UA 预设** -- 设置中可直接编辑 UA 预设，使用旧 UA 的任务和模板会一并改为编辑后的 UA。
- **列表每页条数** -- 列表页新增每页 200、500、1000、2000 条。

**改进**

- **监听日志** -- 监听中的每次点击与致谢旁显示该消息的发送时间；单次点击失败显示为错误，不再误标为「重试」。

**修复**

- **全天监听断开连接** -- 运行超过 3 小时的监听任务，其 Telegram 连接会被当作泄漏回收并关闭，之后每次点击都报「Cannot send requests while disconnected」。长时运行现在在整个运行期间持有连接；若连接仍被关闭（例如账户重连），watch_buttons 与 watch_codes 会改用账户的新连接继续监听。
- **一键升级无响应** -- Watchtower 未做任何更新时（容器缺少标签、或该标签没有新镜像），面板会说明原因，不再等待 15 分钟。
- **聊天头像丢失** -- 消息页打开 15 分钟后头像不再消失；加载失败的头像会自动重试，也可点击重新加载。媒体凭证提前续期，后台标签页也不会过期。
- **批量创建任务的模板列表** -- 「成功过的模板」列表列出全部模板，而不只是当前页的模板。

### English

**Features**

- **Scheduled browser upgrade** -- Settings → Browser gains a daily upgrade, on by default at 05:00 in the panel's default time zone, with the time changeable. Each installed build, Pro and free, moves to its newest release; the new build downloads beside the old one, which is removed only after. It runs only while no browser is open and no install is running, and a browser asked for meanwhile starts once it is done. Busy at the set time, it retries each minute for 3 hours, then skips the day. Settings shows the last check's result.
- **Job details and hand-set runs on the Schedule page** -- click a scheduled run to see its job's type, account, target, window, interval, last success, proxy and next run, and set that run's date and time by hand (outside the window too), skip it, or open the job's editor. A run set by hand is marked with a pin, kept across a restart and a backup, and left alone by Shuffle; the runs after it are drawn as usual.
- **watch_buttons thanks after a win** -- after a successful press it can reply in the group: a line picked at random from a list, or written from an AI hint with the list as fallback, optionally only when the popup matches, after a short random delay and without holding up the watch.
- **Editable UA presets** -- UA presets can be edited in Settings; jobs and templates on the old UA move to the edited one.
- **Larger list pages** -- list pages offer 200, 500, 1000 and 2000 rows.

**Improvements**

- **Watch logs** -- each press and thank-you during a watch shows when its message was posted, and a failed press shows as an error rather than RETRIED.

**Fixes**

- **Group watch disconnected** -- a watch running past 3 hours had its Telegram connection taken for a leak and closed, and every press after that failed with "Cannot send requests while disconnected". A long run now keeps its connection for the whole run, and if it is closed anyway (an account reconnect, say) watch_buttons and watch_codes carry on with the account's new one.
- **One-click upgrade waiting for nothing** -- when Watchtower updates nothing (the container lacks its label, or there is nothing newer on the tag), the panel says why instead of waiting 15 minutes.
- **Chat photos going missing** -- photos no longer disappear after the messenger has been open 15 minutes; a failed one retries and can be clicked to load again, and the media ticket renews early enough for a background tab.
- **Create jobs template list** -- the "succeeded on" list offers every template, not just the table's current page.

---

## v1.5.1

在设置中一键升级面板；任务可指定只用 Pro 浏览器，入群验证不再落到免费版上；新增两个全天监听群组的动作：自动点按钮与自动抢码。

One-click upgrade from Settings; a job can be held to the Pro browser, so a join verification never meets the free build; and two new actions that watch a group all day: one presses a button, the other tries codes.

### 中文

**新功能**

- **一键升级** -- 设置 → 更新 中出现「立即升级」：由面板旁的 Watchtower 拉取当前标签的新镜像并重建容器，页面等待新版本启动后自动刷新。只有 Watchtower 能访问 Docker socket；Bemby 的令牌只能请求更新它自己的镜像，Watchtower 不做定时更新，只管理 bemby 容器。新的 docker-compose.yml 已包含 watchtower 服务，需要设置 WATCHTOWER_TOKEN；旧的 compose 文件可按设置页给出的片段添加。详见 docs/one-click-upgrade.md。
- **浏览器版本：仅 Pro / 仅免费版** -- 自定义任务与模板新增「浏览器版本」。仅 Pro：运行开始前先占用一个浏览器授权并向授权服务验证密钥，整个运行期间保持占用，绝不改用免费版；没有空闲授权时最多等待 10 分钟，仍无则在执行任何动作前失败（例如不会发送入群申请）。适合只有一次机会的验证，如部分机器人的入群验证。仅免费版：不占用授权，把授权留给重要任务。模板上设置后，关联任务可单独覆盖。
- **watch_buttons 动作** -- 全天监听一个群组，每条带有指定按钮的新消息都用本账号点一次。同一群组、同一按钮的任务共用一个监听；每次点击单独记入日志，附机器人弹窗与点击用时。默认运行 15 小时，属于长时运行，不占运行名额。
- **watch_codes 动作** -- 监听群组中发出的码，用正则提取后依次发给机器人（如 "/start {code}"），直到有一个成功；成功的码保存为 {code}，后续步骤接着机器人的回复继续。我方账号之间不会重复尝试同一个码，开始监听前 10 分钟以上发出的码会跳过。
- **批量运行可并行** -- 批量运行对话框新增「同时运行的任务数」：大于 1 时，下一个任务不等上一个结束就开始，间隔用于错开启动时间（0 为同时启动）。
- **Bemby 置顶消息** -- 选中消息可看到其会话与消息 ID，并可在 Bemby 中置顶；切换账号时自动打开该会话并滚动到这条消息。超级群组与频道的历史消息在账号之间共享缓存，冷启动的账号也能立即显示。

**改进**

- **浏览器启动日志折叠** -- 运行日志中浏览器启动的长输出默认只显示第一行。

**修复**

- **Pro 授权未释放** -- 浏览器关闭超时时会被强制结束后再归还授权；保存密钥列表时，正在运行的浏览器继续占用其密钥；停止 Bemby 时先关闭浏览器；环境变量中的密钥与其他密钥一样只算一个并发会话。
- **只有 Pro 版时授权被拒** -- 磁盘上只有 Pro 版、而授权会话被拒时，会自动下载一次免费版作为后备，不再直接失败。
- **VLESS 链接** -- 未写 type 但带有 REALITY、flow 或 encryption 的 VLESS 链接按 TCP 处理，不再生成无法连接的 WebSocket 节点；后量子 VLESS 加密（ENC）会传给内核，不再丢弃该节点。
- **模板选项占位提示** -- 选项输入框的占位提示改为 value1, value2, value3。

### English

**Features**

- **One-click upgrade** -- Settings → Updates offers "Upgrade now": a Watchtower beside the panel pulls the panel's own image on its current tag and recreates the container, and the page waits for the new build and reloads. Only Watchtower gets the Docker socket; Bemby's token can only ask for its own image, and Watchtower runs no scheduled updates and manages only the bemby container. The new docker-compose.yml ships the watchtower service and needs WATCHTOWER_TOKEN; Settings shows a snippet to add it to an older compose file. See docs/one-click-upgrade.md.
- **Browser build: Pro only / Free only** -- a new "Browser build" choice on custom jobs and templates. Pro only: before the first action the run takes a browser licence seat and checks the key with the licence service, holds the seat until the run ends, and never falls back to the free build. With every seat busy it waits up to 10 minutes, then fails before doing anything (no join request is sent, say). For a check you only get one go at, such as some bots' join verification. Free only: takes no seat, leaving them to the jobs that matter. Set on a template, a linked job can override it.
- **watch_buttons action** -- watches a group all day and presses a button on every new message that carries it, with the job's own account. Jobs on the same group and button share one watch; each press is its own step in the log, with the bot's popup and how soon it landed. Runs 15 hours by default and counts as a long run, so it takes no run slot.
- **watch_codes action** -- watches a group for codes, pulls them out with a regex and tries them on a bot ("/start {code}") until one works; the code is kept as {code} and the steps after it carry on from the bot's answer. Our accounts never try the same code twice, and codes posted more than 10 minutes before the watch began are skipped.
- **Bulk run in parallel** -- "Jobs running at once" in the bulk run dialog: above 1, the next job starts without waiting for the last, and the gap spaces the starts out (0 starts them together).
- **Bemby pin** -- a highlighted message shows its chat and message IDs and can be pinned in Bemby; switching account opens that chat and scrolls to the message. Supergroup and channel history is shared between accounts' caches, so a cold account shows it straight away.

**Improvements**

- **Browser startup logs fold** -- a browser's startup output in a run step shows only its first line until opened.

**Fixes**

- **Pro licence seats left held** -- a browser that will not close in time is killed before its seat goes back; saving the key list keeps running browsers' keys leased; stopping Bemby closes its browsers first; the environment's key is one seat like any other.
- **Refused licence with only the Pro build** -- with only the Pro build on disk, a licence refusal now downloads the free build once to fall back on instead of failing the run.
- **VLESS links** -- a link with no type that carries REALITY, a flow or encryption is raw TCP, not a WebSocket node Xray cannot connect; post-quantum VLESS encryption (ENC) reaches the core instead of the node being dropped.
- **Template option placeholder** -- the options box now hints value1, value2, value3.

---

## v1.5.0

升级不再打断工作：服务器重启后，后台任务从中断处继续，被中断的任务运行会重新执行。对话框整体加宽。

Upgrades no longer interrupt work: after a server restart, background tasks carry on where they stopped and interrupted job runs are run again. Dialogs are wider throughout.

### 中文

**新功能**

- **后台任务在重启后继续** -- 批量任务（垃圾检查、获取属性、修改登录邮箱、修改凭据、接管账户、通行密钥、隐私设置、清理、提取消息、批量运行任务、批量添加账户、批量修改资料）在运行过程中会保存到数据库。服务器重启（例如升级）后自动继续：已完成的账户保持不变，中断时正在处理的账户重新执行，已暂停的任务仍保持暂停，重试次数保留，等待中的重试会等完剩余的冷却时间（常为 Telegram 的限流等待）。含密码的任务设置（Gmail 应用专用密码、2FA）与 Telegram 会话一样加密保存。提取消息会从头重新读取（已读取的内容只保存在内存中），写入数据存储按键覆盖，不会重复。
- **被中断的任务重新运行** -- 运行中途遇到服务器重启的任务会从头重新运行：定时任务立即重新执行，之后按原计划继续；不在计划中的任务（已停用或手动运行）按「立即运行」重新启动；批量运行中的任务由该批量任务重新运行，不会重复执行。被中断的那次运行仍记录为失败，并注明是否已重新运行，无法启动时附上原因。
- **「服务器重启后重新运行」选项** -- 自定义任务与模板新增此选项，默认勾选。重复执行会有影响的任务（如下注、购买）请取消勾选，此时被中断的运行只记录为失败，不会再次执行。

**改进**

- **对话框加宽** -- 所有对话框整体加宽：默认 480 → 640px，账户页的大对话框 640 → 860px，确认框 360–420 → 520px，任务与模板的添加/编辑 560 → 760px，模板商店 960px；手机上仍占满屏幕宽度。

**修复**

- **对话框变窄** -- v1.4.12 起，部分对话框（模板商店、账户页的批量操作等）的宽度设置失效，退回到 480px。现已恢复。账户页有 4 个对话框在手机上可能超出屏幕，现已修正。

### English

**Features**

- **Background tasks carry on after a restart** -- bulk tasks (spam check, attribute refresh, login email, credentials, take ownership, passkeys, privacy, clean, message extraction, job runs, bulk add and bulk profile) are saved to the database as they run, and pick up where they stopped after a server restart such as an upgrade: finished accounts stay finished, the account in flight runs again, a paused task stays paused, retry counts are kept, and a waiting retry sits out the rest of its cooldown (often Telegram's own flood wait). Task options that hold passwords (Gmail app password, 2FA) are stored encrypted, like Telegram sessions. Message extraction reads every account again, since what it had read was held in memory; data store writes are keyed, so nothing is written twice.
- **Interrupted job runs are run again** -- a run cut off by a server restart is run again from the start: a scheduled job runs straight away and then keeps its schedule, one not on the schedule (switched off, or run by hand) is started as Run now would, and a job inside a background job run is rerun by that run, never twice. The interrupted run is still logged as a failure, saying whether it was run again, and why not when it could not be started.
- **"Run again if a server restart cuts it off"** -- a new option on custom jobs and templates, on by default. Untick it for a job that must not repeat what it did, such as placing a bet or buying something: its interrupted run is then only logged as failed.

**Improvements**

- **Wider dialogs** -- every dialog is a size up: the default from 480 to 640px, the accounts page's large ones from 640 to 860px, confirmations from 360-420 to 520px, the job and template forms from 560 to 760px, and the template store 960px. A phone still gets the full width.

**Fixes**

- **Dialogs that had narrowed** -- since v1.4.12 some dialogs (the template store, the accounts page's bulk actions and others) lost their own width and fell back to 480px. They are back, and four accounts dialogs that could run off a phone's screen now fit.

---

## v1.4.12

列表页更快：设置读取不再每次都运行外部程序，排序、翻页时会取消上一次未完成的请求。确认与提示改为面板内对话框；超长的任务失败通知不再丢失。

List pages are faster: reading settings no longer runs outside programs each time, and sorting or paging cancels the request still in flight. Confirmations and messages are in-panel dialogs, and an over-long failure notification is no longer lost.

### 中文

**改进**

- **列表页更快** -- 读取设置时不再每次都运行 Xray 和 x11vnc 来获取版本、统计 x11vnc 大小，这些操作会让后端在运行期间暂停响应。账户页每次排序、翻页都会读取设置，在 NAS 等较慢的机器上尤为明显。现在每个版本的程序只检查一次。
- **取消过时的列表请求** -- 在账户、任务、模板和日志页反复排序、翻页或筛选时，上一次尚未返回的请求会被取消，较慢的旧结果不会再覆盖新的列表。离开页面时也会取消。
- **面板内确认对话框** -- 删除、移除等确认与提示改用面板自己的对话框，跟随深浅色主题，不再使用浏览器弹窗；回车确认，Esc 取消。
- **批量添加与批量修改资料** -- 改用与其他批量任务相同的后台队列，单个账户有超时上限，不会无限卡住队列；终止后未处理的行显示「Terminated」。

**修复**

- **超长失败通知** -- 任务失败时的错误若是一整页 HTML，通知会超过 Telegram 4096 字符上限而被拒，导致告警丢失。现在会截断并注明省略的字符数。
- **删除账户无反应** -- 仍有任务使用该账户时，服务器拒绝删除，但面板没有显示原因。现在会弹出提示并列出这些任务。

### English

**Improvements**

- **Faster list pages** -- reading settings no longer runs Xray and x11vnc for their versions, nor adds up the x11vnc files, on every read; the backend stopped answering while it did. The accounts page reads settings on every sort and page change, so this showed most on slower machines such as a NAS. Each build of those programs is now checked once.
- **Stale list requests are cancelled** -- re-sorting, paging or filtering the accounts, jobs, templates or logs table cancels the request still in flight, so a slow, older reply can no longer replace the newer list. Leaving the page cancels it too.
- **In-panel confirmations** -- confirmations and messages use the panel's own dialog, in the current theme, instead of the browser's popup; Enter confirms and Esc cancels.
- **Bulk add and bulk profile** -- run on the same background queue as the other bulk tasks, so one account can no longer hold the queue indefinitely, and rows a terminated batch never reached read "Terminated".

**Fixes**

- **Over-long failure notifications** -- a failed job whose error was a whole HTML page produced a notification over Telegram's 4096-character limit, which was rejected and lost. It is now cut to fit, noting how much was left out.
- **Deleting an account did nothing** -- while jobs still use the account the server refuses, but the panel did not say so. It now shows the reason and the jobs in question.

---

## v1.4.11

入群任务可在账户已是成员时直接算成功；批量清理可自选步骤，并可删除历史头像；更换头像时会删除旧头像。

Joins can count an account already in the group as a success; bulk clean lets you pick its steps and can delete old profile photos; changing an avatar removes the old ones.

### 中文

**新功能**

- **已是成员时结束任务** -- 「加入群组」动作新增「已是成员时结束任务（视为成功）」。账户已在群内时，不再执行后面的动作，本次运行直接算成功。适用于验证放在后续步骤的入群任务：例如在机器人中打开小程序完成验证的模板，以前已在群内的账户收不到新的验证消息，任务会以「No Mini App button matching …」失败。模板商店中以这种方式验证的入群模板已启用此项（需要本版本）。
- **批量清理可选步骤** -- 账户页「批量清理」对话框把每项清理列为复选框，可只执行勾选的步骤；新增「删除所有历史头像（保留当前头像）」与「删除当前头像」两项，默认不勾选，不改动对话框时清理内容与以前相同。

**改进**

- **更换头像时删除旧头像** -- 设置头像（含批量随机头像）后会删除此前的所有头像，并重新读取列表确认、必要时重试；未能删除的旧头像会在结果中报告，而不只是写入日志。

### English

**Features**

- **Already a member ends the job** -- the Join group action gains "Already a member ends the job as a success". When the account is in the group already, the actions after it are skipped and the run counts as a success. It is for joins whose verification is a later step: a template that opens a verification bot's Mini App used to fail on an account already in the group with `No Mini App button matching …`, since a member gets no new prompt. The store's join templates that verify this way have it on (they need this version).
- **Pick the steps of a bulk clean** -- the accounts page's Bulk clean dialog lists each step as a checkbox and runs only those ticked, with two new ones: delete old profile photos (the current one is kept) and delete the current profile photo. Both start unticked, so an unchanged dialog cleans as before.

**Improvements**

- **Changing an avatar removes the old ones** -- setting a profile photo (bulk random avatars included) deletes every earlier photo, reads the list back and retries, and reports any old photo it could not remove rather than only logging it.

---

## v1.4.10

TG 账户页可批量创建任务：选择多个账户，按模板一次性为它们创建任务。大量账户、任务和日志时页面保持流畅。

Create jobs for many accounts at once from the TG accounts page; large installs stay responsive.

### 中文

**新功能**

- **为多个账户批量创建任务** -- TG 账户页选择多个账户后，批量操作菜单新增「从模板创建任务」。对话框列出至少有一个所选账户尚无其任务的启用模板，每个模板旁显示「n/m 个账户」（悬停查看是哪些账户），并沿用单账户时的类型、分类、名称搜索和「最多创建」筛选。勾选的模板会为每个尚无该任务的所选账户各创建一个任务，名为「模板 - 账户」；未登录或已停用的账户会被跳过。观看模板需为每个账户单独填写 Emby 登录，请逐个账户创建。重复点击不会创建重复任务。
- **页面步骤中的值可供后续动作使用** -- 打开网页 / 小程序内的 web_eval 或 web_set 设置的变量现在会传回任务，后续的 if_check 可据此判断（例如小程序下注循环在积分用完时结束任务）。

**性能**

- **大规模安装保持流畅** -- 运行日志列表使用覆盖索引，日志页按需加载任务；账户页的会话检查限流并在后台进行，列表只读取显示的列；调度器保存时只刷新改动的任务；筛选下拉和日程面板限制一次绘制的数量。

### English

**Features**

- **Create jobs for many accounts at once** -- Select accounts on the TG accounts page and the bulk menu has "Create jobs from templates". It lists every enabled template that at least one selected account has no job for, with an "n/m accounts" badge (hover for which), and keeps the type, category, name and "most to create" filters of the single-account dialog. Each ticked template makes one "Template - Account" job for every selected account still without one; accounts not logged in or disabled are skipped. Watch templates need an Emby login per account, so create those one account at a time. A second click creates nothing twice.
- **Values a page's steps hold reach the job's later actions** -- A web_eval or web_set inside open_url or a Mini App now hands its variables back to the job, so a later if_check can act on what the page found (e.g. a Mini App betting loop ending the job when points run out).

**Performance**

- **Large installs stay responsive** -- The run log list is served from covering indexes and the logs page fetches jobs on demand; the accounts page's session sweep is throttled and runs in the background, and the list reads only shown columns; the scheduler refreshes only the jobs edited; filter dropdowns and the schedule panel cap how much they draw at once.

---

## v1.4.9-patch-1

### 中文

- **修复一次性任务全部排在同一天** -- 关闭「检查每日运行」（用于测试，允许任务当天重复运行）时，新建的一次性任务不再从模板的天数范围中随机抽取，而是全部排在当天：一批「加入群组」模板（0-10 天）会集中在同一天运行。一次性任务从不参考上次成功时间，这个开关不应影响它：现在一次性任务总是从自己的范围抽取运行日期。
- **重新打乱也重抽一次性任务的日期** -- 「重新打乱」会为尚未运行的一次性任务从今天起按其范围重新抽取日期，已经堆在同一天的任务点一次即可分散；其他任务仍保持原来那天。升级后点一次「重新打乱」即可分散已排在同一天的任务。

### English

- **Fixed one-time jobs all planned for one day** -- with "check daily run" switched off (meant for testing, to let a job run again the same day), a new one-time job was planned for today instead of a day drawn from its range, so a batch of join templates (0-10 days) all landed on the same day. A one-time job never looks at its last success, so the switch has no say over it: it now always draws its day from its range.
- **Shuffle draws one-time jobs' days again** -- Shuffle now redraws the day of every one-time job yet to run, from its range counted from today, so a batch stacked on one day spreads out in one click; other jobs keep their day. After updating, one Shuffle spreads the jobs already stacked up.

---

## v1.4.9

模板商店可多选：勾选模板（可全选当前筛选结果或取消全选），一键安装或更新所选。

The template store takes a selection: tick templates (all shown, or none) and install or update them in one go.

### 中文

**新功能**

- **模板商店批量安装/更新** -- 每个商店模板前新增勾选框，筛选栏下方的操作栏（列表滚动时保持可见）可「全选当前 N 个」或「取消全选」，并「安装/更新所选」：未安装的模板按所选版本安装，已安装但落后于最新版的全部更新到最新；已是最新、已过期或需要更新 Bemby 的会跳过，原因显示在按钮提示中。不会重复安装已安装的模板，只处理当前筛选可见的勾选项；执行前确认，显示进度，单个失败不影响其余。

### English

**Features**

- **Install or update store templates in bulk** -- Each store template has a checkbox, and a bar under the filters (pinned while the list scrolls) selects all shown or none and installs/updates the selection: a template not on the panel is installed at the version picked for it, every install behind the latest is updated, and one already up to date, expired or needing a newer Bemby is skipped, with the reasons on the button's tooltip. It never installs a second copy, acts only on ticks still shown by the filters, asks first, shows progress, and carries on past a failure.

---

## v1.4.8

从账户一侧批量创建任务：在账户行打开，列出该账户还没有任务的全部模板，可按类型、分类、名称和数量筛选。同一模板的任务在计划中尽量隔开，计划页可一键重新打乱。表格筛选下拉框可输入搜索；账户可一眼看到群组、频道和私聊数量。Emby 客户端 UA 更新到各应用当前版本。

Jobs can be created from an account's side: every template the account has no job for yet, narrowed by type, category, name and a cap. Jobs from one template are spread apart in the schedule, which can be reshuffled in one click. Table filter dropdowns take typing; accounts show how many groups, channels and private chats they are in. Emby client user agents move to the versions the apps ship now.

### 中文

**新功能**

- **从账户创建任务** -- 账户行新增「从模板创建任务」按钮，列出该账户还没有任务（不含已移除任务）的全部启用模板，可按任务类型、分类（签到、观看、抽奖、入群、注册、小程序、网页、其他，按模板类型、步骤和名称自动判断）、模板名称筛选，并限制最多创建数量。任务名沿用「模板名 - 账户名」，所有任务共用一个时间段（默认 13:00-22:00），可创建后保持停用；观看模板需填写各自的 Emby 用户名和密码并先验证。服务端会跳过账户已有任务的模板，重复点击不会重复创建。
- **同模板任务在计划中隔开** -- 安排运行时间时，在保证任务间最小间隔的前提下，同一模板的任务尽量相隔最远，其他模板的任务填入其间；时间仍在可选范围内随机。时段太挤时仍会尽量避开同一分钟。
- **重新打乱计划** -- 计划页与任务页的计划卡片新增「重新打乱」按钮：所有未运行的任务在原来那天、各自的时间窗口内重新抽取时间，任务多的模板先排，同一模板尽量隔开；一分钟内即将运行的任务不动，新计划重启后保持。
- **账户群组/频道/私聊数量** -- 账户设备名下方用图标显示所在群组（含超级群）、频道和私聊（含机器人，不含收藏夹，含已归档）数量，在「获取账户信息」时刷新，复用状态检查的同一连接，不额外连接。
- **从模板创建任务可限制数量** -- 新增「最多创建任务数」（0 为不限），只为列表中从上往下前 N 个已勾选账户创建，超出的变灰，按钮显示实际数量。
- **账户筛选新增选项** -- 「无 Bemby 邮箱」、「无 Bemby 通行密钥」、「无限制 + 轻度限制」。

**改进**

- **可搜索的筛选下拉框** -- 任务、日志、账户、模板、数据、系统日志的表格筛选，以及 Messenger 的账户选择，点击后可直接输入筛选（多个词任意顺序），支持方向键、回车和 Esc。
- **Emby 客户端 UA 更新** -- SenPlayer 6.2.2、Yamby 2.1.0.11、Hills Windows 1.5.4、Lenna 1.0.16、VidHub 3.0.7，Apple 系客户端使用 iOS/macOS 26.6 的 CFNetwork/Darwin。升级时默认 UA、预设和已有任务、模板中旧版本的已知客户端自动更新；自定义 UA、未知客户端和更新版本保持不变，重复的预设合并。

### English

**Features**

- **Create jobs from an account** -- A "create jobs from templates" button on each account lists every enabled template it has no job for yet (retired jobs aside), narrowed by job type, category (check-in, watch, draw, join group, sign-up, Mini App, web, other -- read off the template's type, steps and name), template name, and a cap on how many to create. Jobs are named "<template> - <account>", share one window (13:00-22:00 to start with) and can be created switched off; a watch template takes its own Emby login, checked first. The server skips a template the account already has a job for, so a second click creates nothing twice.
- **Jobs from one template spread apart** -- When a run is placed, the minutes that keep the general gap are narrowed to those nearly as far as possible from the same template's runs, and other templates' jobs fill in between; times still vary. In a window too crowded for the gap, a free minute is still preferred.
- **Shuffle the schedule** -- A Shuffle button on the schedule page and the jobs page's schedule card redraws every pending run on its own day and inside its own window, the biggest templates first and each template spread apart. Runs due within the minute are left alone, and the new plan survives a restart.
- **Group, channel and private chat counts** -- Under each account's device name, icons count the groups (supergroups included), channels and private chats (bots included, Saved Messages left out, archived counted) it is in. Fetch info refreshes them on the connection the status check already opens.
- **Cap on creating jobs from a template** -- A "most jobs to create" box (0 is no limit): only the first N ticked accounts, top of the list down, get a job; the rest are greyed out and the button counts what will be created.
- **More account filters** -- No Bemby email, No Bemby passkey, and Unlimited + low limited.

**Improvements**

- **Searchable filter dropdowns** -- The filters above the jobs, logs, accounts, templates, data and system log tables, and the Messenger's account picker, narrow as you type (every word, any order), with arrow keys, Enter and Esc.
- **Emby client user agents updated** -- SenPlayer 6.2.2, Yamby 2.1.0.11, Hills Windows 1.5.4, Lenna 1.0.16 and VidHub 3.0.7, the Apple clients on the CFNetwork/Darwin of iOS/macOS 26.6. On upgrade, a known client on an older version moves to the current one in the default UA, the presets and existing jobs and templates; a custom UA, an unknown client or a newer version stays, and duplicate presets merge.

---

## v1.4.7

入群验证不再动辄调用 AI：算术题直接计算、「点击 😀」直接点名、唯一的验证按钮直接点击、只是欢迎消息则不点；只有看不懂的提示才交给 AI。任务列表可显示并按创建/修改时间排序。

Group entry verification stops calling the AI for prompts that say what to press: sums are computed, "click 😀" presses the named button, a lone verify button is pressed, and a welcome message gets nothing pressed; only prompts that need reading go to the AI. The jobs list can show and sort by when jobs were created and last modified.

### 中文

**新功能**

- **任务创建/修改时间** -- 任务页新增「创建时间」与「修改时间」列，默认关闭，可在设置「任务日期列」中开启。只有任务设置真正改变时才更新修改时间（自身编辑、批量修改时段、模板保存下发），启用/停用和运行不算；从未编辑的任务显示为创建时间。日期列首次点击按最新排序。

**改进**

- **入群验证节省 AI 请求** -- `{aiBtn}` 先读取验证消息再决定是否询问 AI：算术题（如 `4 * 6 = ?`、`9 + 9?`）直接计算答案；「点击 😀」直接点击被点名的按钮；只有一个带「验证」字样的按钮（完成验证、开始验证、在私信中验证、我已关注，立即验证……）时直接点击；只是欢迎消息、没有要求验证时不点击任何按钮。图片题或看不明白的提示仍交给 AI。群内、机器人私聊和投票形式的验证都适用。用当天 119 条需要 AI 的验证记录回放，114 条不再需要 AI。

### English

**Features**

- **Job created and modified times** -- Created and Modified columns on the jobs page, each off until turned on in Settings (Job date columns). Modified moves only when a setting of the job really changes -- its own edit, a bulk window change, a template save pushed down -- not for switching it on or off or for its runs; a job never edited reads as modified when it was created. Date columns sort newest first on the first click.

**Improvements**

- **Fewer AI requests for group verification** -- `{aiBtn}` reads the prompt before asking the model: a sum (`4 * 6 = ?`, `9 + 9?`) is computed, "click 😀" presses the button named, a lone 验证-worded button (完成验证, 开始验证, 在私信中验证, 我已关注，立即验证, ...) is pressed, and a welcome message that asks nothing has nothing pressed. A question in a picture or an unclear keyboard still goes to the model. Applies in the group, in the bot's private chat and to quiz polls. Replaying a day's 119 verification prompts that went to the AI, 114 needed none.

---

## v1.4.6

模板列表显示最后修改时间并可按其排序；要求「等几秒再点」的入群验证会先等待再作答。模板商店中的新入群模板需要此版本。

Templates show when they were last modified and sort by it; a group verification that says to wait is waited out before it is answered. The new join templates in the template store need this version.

### 中文

**新功能**

- **模板修改时间** -- 模板列表在「添加时间」旁新增「修改时间」列（含具体时间）。编辑模板或从商店更新会刷新它；启用/停用或未改动的保存不会。从未编辑过的模板显示为添加时间。日期列首次点击按最新排序。

**修复**

- **需要等待的入群验证** -- 有些验证提示先显示诱饵按钮，几秒后才换成正确的（如「请在 5 秒后，待 🥵 变成 😀 时点击 😀」），提前点击会验证失败。提示要求等待时，现在会先等够秒数、重新读取提示，再由 AI 选择按钮。

### English

**Features**

- **Template modified time** -- the template list has a Modified column beside Added, with the time. An edit or a store update moves it; switching a template on or off, or saving it unchanged, does not. A template never edited reads as modified when it was added. Date columns sort newest first on the first click.

**Fixes**

- **Verifications that say to wait** -- some prompts show a decoy button and swap the right one in seconds later ("Please wait 5 seconds, then click 😀 once 🥵 changes to 😀"); pressing early fails the verification. When a prompt asks for a wait, the verifier now waits it out and reads the prompt again before the AI picks.

---

## v1.4.5

循环可以连续运行多天、只在每天随机抽取的时段内执行，并可独占账号；入群验证能应对更多机器人。模板商店中的部分模板需要此版本。

Loops can run for days, only inside time windows drawn afresh each day, with the account to themselves; group entry verification copes with more bots. Some templates in the template store need this version.

### 中文

**新功能**

- **按时段循环** -- 「重复」动作可设「执行时段」，如 `{8-9}:{0-59}-10:{0-59}, {15-19}:{0-59}-20:{0-59}`：`{...}` 每天从列出的数字或范围中随机取一个，时段外循环会等到下一个时段。空格、全角标点、换行、`::` 与 `~` 都能正确识别。
- **一直循环直到停止** -- 「重复」可不设结束时间，每天重新抽取时段。
- **独占账号运行** -- 任务和模板新增「独占账号运行」：此任务运行时，同一账号的其他任务不会启动（跳过并注明原因，「立即运行」会被拒绝）；它自己的定时启动最多等 30 分钟，让该账号正在运行的任务先结束。

**改进**

- 正在运行的任务不会被再次启动（「立即运行」也会提示）；一直循环的任务不再占用运行名额，不会让其他任务等上几个小时。
- 入群验证：群内提示同时给出频道链接与「完成验证」时，先加入频道再点击验证；提示先显示诱饵表情、几秒后才换成正确按钮时（如「等 🥵 变成 😀 再点击」），会重新读取提示再选择，而不是直接失败。
- 在群里发送消息后检查回复时，只看回复了这条消息的内容（如抽奖机器人确认口令），不再被群里其他人的消息误判。

**修复**

- 跨夜等待的循环在午夜后会抽取当天的新时段，不再沿用前一天的时间，导致每天第一个时段偏晚。

### English

**Features**

- **Loops in time windows** -- a repeat can take "during" windows such as `{8-9}:{0-59}-10:{0-59}, {15-19}:{0-59}-20:{0-59}`: each `{...}` is a random pick from the listed numbers and ranges, drawn once a day, and outside the windows the loop waits for the next one. Spaces, full-width punctuation, line breaks, `::` and `~` are all read sensibly.
- **Repeat until stopped** -- a repeat need not have an end time; its windows are drawn afresh each day.
- **Exclusive account** -- jobs and templates have a new "独占账号运行" setting: while such a job runs, the account's other jobs do not start (skipped with the reason, Run now refused), and its own scheduled start waits up to 30 minutes for the account's other runs to end.

**Improvements**

- A job whose run is still going is not started again (Run now says so); a run looping until stopped no longer holds one of the run slots, so it does not keep other jobs out for hours.
- Group entry verification: a prompt pairing a channel link with a 完成验证 button gets the channel joined before the press, and a prompt that shows a decoy and edits the real button in seconds later ("click 😀 once 🥵 changes to 😀") is read again rather than given up on.
- Checking for a reply in a group the job has posted in reads only replies to that message (a lottery bot acknowledging a passphrase), not whatever anyone else says next.

**Fixes**

- A loop waiting overnight draws the new day's windows just after midnight, instead of starting the day at yesterday's times and so running every first window late.

---

## v1.4.4

按钮可以按几率选择：赔率范围与下注金额都能设置各自的几率，积分不够时自动改用最小金额。

Buttons can be drawn by chance: odds ranges and bet amounts each take their own chances, with a fall back to the smallest amount when points run short.

### 中文

**新功能**

- **按几率选择赔率范围** -- `{rateBtn:1-1.6:50, 1.6-2:30, 2-3:15, 3-5:5}` 每次按几率抽一个赔率范围，再在范围内随机点一个按钮。本盘没有某个范围的按钮时，只在有按钮的范围中按原比例抽取；几率为 0 的范围永远不会被选中。原来的 `{rateBtn:1-1.6}` 写法不变。
- **按几率选择按钮** -- `{chance:1万:70, 5万:30}` 按几率点击其中一个按钮；`{chanceMin:…}` 点击几率大于 0 的最小金额（`万`、`k` 等单位会换算），用于抽中的金额积分不够时改用最小金额再试。几率为相对比例，不必加起来等于 100；中英文逗号、冒号与 `%` 都可以。可填任务参数，如 `{chance:{amountChances}}`。

### English

**Features**

- **Odds ranges drawn by chance** -- `{rateBtn:1-1.6:50, 1.6-2:30, 2-3:15, 3-5:5}` draws an odds range by its chance each time, then clicks a random button inside it. A range the panel has no button in drops out of the draw and the rest keep their proportions; a range at 0 is never used. The plain `{rateBtn:1-1.6}` form works as before.
- **Buttons drawn by chance** -- `{chance:1万:70, 5万:30}` clicks one of the buttons by its chance, and `{chanceMin:…}` the smallest amount that has a chance above 0 (units such as `万` and `k` are read), for falling back when the drawn amount is more than the account can cover. Chances are relative, so they need not add up to 100; commas, colons and `%` in either width all work. A job input can supply them, as in `{chance:{amountChances}}`.

---

## v1.4.3-patch-1

### 中文

- **修复编辑过的模板任务从不下注** -- 在任务表单中保存基于模板的自定义任务（例如修改了最高赔率）时，任务会丢失模板的选项定义，只留下所选的值。之后每次运行 `{minRate}`、`{maxRate}`、`{grabRedPacket}` 等都不会被替换：下注模板会去找名为 `{rateBtn:{minRate}-{maxRate}}` 的按钮，于是每盘都跳过，而同一模板下没编辑过的任务一切正常。现在表单保存时会一并保存模板的选项，运行时若任务已丢失选项也会从模板补回，已受影响的任务在升级后首次启动时会自动修复（日志显示「restored template options on N job(s)」），无需逐个打开保存。
- **补丁版本被当作旧版本** -- `v1.4.3-patch-1` 这样的补丁版本此前被视为早于 `v1.4.3`：更新检查不会提示升级到补丁，模板商店也会误报需要更新 Bemby。现在补丁版本排在其正式版之后。

### English

- **Fixed an edited template job never betting** -- saving a template-linked custom job from the job form (to change its top odds, say) dropped the template's option definitions and kept only the values picked. Every run after that left `{minRate}`, `{maxRate}`, `{grabRedPacket}` and the like unfilled: a betting template looked for a button named `{rateBtn:{minRate}-{maxRate}}` and skipped every round, while a job on the same template that was never edited worked. The form now saves the template's options with the picks, and a run takes them from the template when a job has already lost them, and every affected job is mended on the first start after the update (the log says "restored template options on N job(s)"), so none has to be opened and saved again.
- **Patch releases read as older** -- a patch such as `v1.4.3-patch-1` was taken for older than `v1.4.3`: the update check would not offer it and the template store asked for a newer Bemby. A patch now ranks after its release.

---

## v1.4.3

**升级前请注意：从这个版本起，Bemby 需要激活码。** 升级后面板会显示激活页面和本机的实例 ID；把实例 ID 发给我们，换取这台面板专属的激活码。基础版包含签到与 Emby 观看任务；Pro 版包含全部功能。原有账号、任务与日志全部保留，激活后照常运行。另外：长时间运行的自定义任务在运行中即可查看步骤日志；条件判断可读取机器人的弹窗与任务选项；点击按钮前可等待片刻；并修复代理压缩的 AI 回复、批量操作遇到 Telegram 限流等问题。

**Before you upgrade: from this version on, Bemby needs an activation code.** After the upgrade the panel shows an activation page with this panel's instance ID; send us that ID to get a code made for this panel. Basic covers check-in and Emby watch jobs; Pro covers everything. Accounts, jobs and logs are all kept and carry on once the panel is activated. Also: a long custom job shows its steps while it is still running; checks can read a bot's pop-up and a job's options; a button press can wait a moment first; plus fixes for AI replies a proxy had compressed, bulk work running into Telegram flood waits, and more.

### 中文

**激活码**

- **激活码与两个版本** -- 每个面板有自己的实例 ID（设置 → 激活），激活码只对签发时的那个实例有效。**基础版**：签到与 Emby 观看任务，以及它们需要的账号、日志、设置、AI 供应商与备份。**Pro 版**：在基础版之上，还有自定义任务、自动注册、模板与模板商店、消息、数据、浏览器（Cloudflare 验证、浏览器配置、手动打开浏览器）与批量账户管理。单个账号的工具（资料、用户名、两步验证、通行密钥、会话、登录邮箱、垃圾检测、头像、导入导出）都属于基础版。
- **未激活时** -- 只能登录、激活和查看更新；定时任务会跳过并记一行日志，不再每天发送失败通知。基础版面板上需要 Pro 的任务（自定义、自动注册或基于模板的任务）标为 PRO，只能停用或归档，数据原样保留，升级到 Pro 后即可继续使用。
- **模板商店需要 Pro 激活码** -- 商店的内容只能用 Pro 激活码打开；之前签发的激活码若提示不含商店权限，请用实例 ID 申请新的 Pro 激活码。

**新功能**

- **长时间任务运行中即可查看日志** -- 自定义任务（如循环到凌晨 2 点的下注任务）的步骤日志在运行过程中就会显示，并且每分钟保存一次，服务器重启时已执行的步骤不会丢失。步骤很多时日志页每 5 秒刷新一次。
- **条件判断读取机器人的弹窗** -- 按下按钮后，机器人若只用弹窗回答（如「您今天已经签到过了。」），「机器人回复内容」判断现在也能读到。
- **条件判断：任务参数的值** -- 新的判断类型，把任务参数（如 `{grabRedPacket}`）与文字比较，模板可借此让某个步骤变为可选。
- **等待回复：只等新消息** -- 只接受本步骤开始之后到达的消息，之后的点击也只看这一轮的消息。适合机器人自己定时推送、任务在两轮之间不发送消息的情况。
- **看到按钮后等待再点** -- 点击按钮的动作可设置看到按钮后等待几秒再点，可填 `0.5`、范围 `0.5-1.5`（每次随机）或任务参数 `{名称}`，避免一出现就秒点。
- **小程序返回机器人** -- 小程序通过 `openTelegramLink` 把人送回机器人（`t.me/bot?start=…`）时，任务会像客户端一样带着参数启动机器人，每个链接一次。

**修复**

- **AI 回复报「不是有效的 JSON」** -- 代理压缩了 AI 的回复却去掉了压缩标记时，签到与自定义任务会失败。现在 AI 请求要求不压缩，并能解开 gzip、brotli、deflate 内容。
- **批量操作遇到 Telegram 限流** -- 批量添加与批量修改资料会按自己的节奏重试限流（如等待 17.6 小时的限流在 300 秒后重试）。现在较短的等待会完整等完，超过 15 分钟的则结束该项并说明可再试的时间。
- **更新检查漏掉最新的开发版** -- 标签较多时最新的开发版或测试版可能读不到，现在从 git 引用列表读取全部标签。
- **创建不填机器人的自定义任务时出错** -- 已修复。

### English

**Activation codes**

- **Activation codes and two tiers** -- every panel has its own instance ID (Settings → Activation), and a code works only on the instance it was made for. **Basic**: check-in and Emby watch jobs, with the accounts, logs, settings, AI suppliers and backups they need. **Pro**: everything in Basic plus custom jobs, auto-registration, templates and the template store, the Messenger, Data, the browser (Cloudflare checks, browser profiles, opening a browser by hand) and bulk account management. The single-account tools (profile, username, 2FA, passkeys, sessions, login email, spam check, avatar, import and export) are all Basic.
- **Before activation** -- only signing in, activating and the update check work; scheduled jobs are skipped with one log line instead of sending a failure notice every day. On a Basic panel a job that needs Pro (custom, auto-registration, or built on a template) is marked PRO and can only be switched off or retired; its data stays as it is and carries on once the panel has Pro.
- **The template store needs a Pro code** -- the store opens only with a Pro code; if an earlier code says it has no store access, ask for a new Pro code with the instance ID.

**Features**

- **Long runs show their log while running** -- a custom job's steps (a betting job that loops until 02:00, say) appear while it is still going, and are saved every minute, so a server restart keeps the steps that ran. With many steps the log page refreshes every 5 s.
- **Checks read a bot's pop-up** -- when a bot answers a button press with only a pop-up (such as 您今天已经签到过了。), a *What the bot replied* check now sees it.
- **Check a job input's value** -- a new kind of check compares one of the job's inputs (such as `{grabRedPacket}`) with words, so a template can make a step optional.
- **Wait reply: new messages only** -- accepts only a message that arrives after the step starts, and the clicks after it see only that round. For a bot that posts on its own schedule while the job sends nothing between rounds.
- **Wait before pressing** -- the button actions can wait a few seconds once the button is in view: `0.5`, a range such as `0.5-1.5` (random each time) or a job input `{name}`, so a button is not pressed the instant it appears.
- **Mini Apps that send you back to the bot** -- when a Mini App returns to its bot with `openTelegramLink` (`t.me/bot?start=…`), the job starts the bot with that parameter, as a client does, once per link.

**Fixes**

- **AI replies failing as "not valid JSON"** -- a proxy that compressed the AI's reply but dropped the header saying so broke check-in and custom jobs. AI requests now ask for no compression and decode gzip, brotli and deflate bodies.
- **Bulk work and Telegram flood waits** -- bulk add and bulk profile retried a flood wait on their own schedule (a 17.6-hour wait retried after 300 s). Short waits are now sat out in full; one longer than 15 minutes ends that item and says when it can be tried again.
- **The update check missed the newest dev builds** -- with many tags the newest dev or beta build could fall off the list; tags are now read from git's ref list in one go.
- **Creating a custom job with no bot crashed** -- fixed.

---

## v1.4.0

自定义任务新增「重复执行」（固定轮数或直到某个时间）、退出群组 / 取消订阅频道、模板任务选项与按赔率点击按钮 `{rateBtn}`；批量设置用户名支持名字、单词、数字等多种变量；可手动添加 Shadowsocks 代理；入群支持经链接加入与私聊验证码；同时保持的 Telegram 连接上限提高到 200；并修复群内机器人消息被当作回复、云备份在 R2 上失败等问题。

Custom jobs gain **Repeat** (a set number of rounds, or until a time of day), quitting a group / unsubscribing from a channel, template job options and clicking a button by its odds with `{rateBtn}`; bulk usernames take names, words, digits and more; Shadowsocks proxies can be added by hand; joining a group works from a saved link and answers captchas in the bot's private chat; up to 200 Telegram connections at once; plus fixes for a bot's group posts being read as its reply, cloud backup failing on R2, and more.

### 中文

**新功能**

- **重复执行** -- 新的「重复执行」动作把其中的步骤按顺序执行固定轮数，或一轮接一轮直到任务时区的某个时间（如 `00:00` 即当晚零点；到点时正在进行的一轮会执行完，这样的任务单次运行最长 24 小时），`{round}` 为当前轮数。默认某轮失败只记录并继续下一轮，也可设为失败即停止。不需要数据文件夹，适合整天进行的群内游戏与抢红包。
- **退出群组 / 取消订阅频道** -- 新的动作，填写 @用户名、t.me 链接、邀请链接或群组 ID（支持 `{变量}`，可退出之前「保存消息链接」存下的群组）。账号本就不在其中时视为成功，重复运行不会报错。
- **模板任务选项** -- 自定义模板可为任务提供几个选项（名称、标签、可选值、默认值），在任务表单顶部选择；每个任务的选择在模板更新后保留，并在动作按钮中以 `{名称}` 引用。
- **按赔率点击按钮** -- 按钮文字可写 `{rateBtn:1-1.6}`，随机点击一个赔率（按钮文字末尾 `×` 前的数字，如「选项 · 1.14×」）在该范围内的按钮。
- **批量设置用户名支持更多变量** -- 批量修改资料中的用户名格式新增 `{firstName}`、`{lastName}`、`{initials}`、`{word}` / `{word:5}`（随机英文单词）、`{num:4}`、`{rand:4}`、`{letters:3}`、`{year}`，`:N` 设定长度（对名字为截断）。名字取本次要写入的名字，否则取账号当前名字，中文等非英文名换成随机英文名。默认格式改为 `{firstName}{lastName}{num:3}`。
- **手动添加 Shadowsocks 代理** -- 「添加代理」中协议选 Shadowsocks，填写地址、端口、加密方式与密码，或粘贴 `ss://` 链接自动填写；由 Xray 内核承载，添加前实际连通测试。
- **入群更灵活** -- 加入群组的群组字段支持 `{变量}`，可加入之前「保存消息链接」存下的邀请链接；需要在机器人私聊中完成的入群验证，若是算术题等验证码，`{aiBtn}` 会交给 AI 选出答案；公开群组中仍在等待审批的入群申请不再被当作已加入。
- **任务不保存截图** -- 自定义任务（或其模板）可勾选「不保存网页截图」，浏览器步骤的日志只保留文字。默认保存。
- **同时保持的 Telegram 连接上限提高到 200**（原为 50）。
- **模板的时区** -- 任务列表在时间窗口下显示任务自己的时区；从模板批量创建任务时，提示时间窗口按模板时区计算。

**修复**

- **机器人在群里的消息被当作回复** -- 等待机器人回复时，同一机器人在账号所在群组中发的消息（如下注机器人的每一轮）会被当作它的回复。现在只认它在自己私聊中的消息。
- **小程序中失败的网页步骤被当作成功** -- 小程序内某个子步骤失败时，整个动作现在会判为失败。
- **`{aiInput}` 没有可读图片时不再无声出错** -- 前面缺少「等待回复」步骤时，会提示需要先添加该步骤。
- **入群验证误判通过** -- 「验证通过后……」这样的提示不再被当作已通过验证。
- **商店安装的一次性模板被改到明天** -- 运行间隔 0 天被当成缺省值，现在保持当天运行。
- **云备份在 Cloudflare R2 上失败** -- 请求缺少 R2 要求的 `x-amz-content-sha256` 头（镜像中的 curl 不会自动添加）；另外查询请求会一直等到超时（600 秒），导致关机时释放锁超过宽限时间。两者均已修复。
- **更新检查报「不是有效的 JSON」** -- 代理去掉了压缩标记却保留压缩内容时，更新检查现在仍能读出 GitHub 的回答。

### English

**Features**

- **Repeat** -- a new **Repeat** action runs its steps a set number of times, or round after round until a time of day in the job's timezone (`00:00` is the coming midnight; a round under way at that time is finished, and a run like this may last up to 24 hours), with `{round}` holding the round number. A failed round is logged and the next one runs by default, or the job can stop at the first failure. No data folder needed: made for group games and red packets that go on all day.
- **Quit a group / unsubscribe from a channel** -- a new action taking an @username, a t.me link, an invite link or a chat ID (`{variables}` work, so a group saved by an earlier *Save message link* step can be left). An account that is not in it counts as done, so a rerun does not fail.
- **Template job options** -- a custom template can offer its jobs a few choices (name, label, options, default), picked at the top of the job form; each job keeps its picks through template updates, and its action buttons read them as `{name}`.
- **Click a button by its odds** -- a button field can say `{rateBtn:1-1.6}` to click a random button whose odds (the number before `×` at the end of its text, as in "Option · 1.14×") fall in that range.
- **More placeholders for bulk usernames** -- the username pattern in Bulk Rename TG Profile now takes `{firstName}`, `{lastName}`, `{initials}`, `{word}` / `{word:5}` (a random English word), `{num:4}`, `{rand:4}`, `{letters:3}` and `{year}`, with `:N` setting the length (and cutting names). Names are the ones written in the same batch, else the account's current ones; a non-Latin name becomes a random English one. The default pattern is now `{firstName}{lastName}{num:3}`.
- **Shadowsocks proxies, added by hand** -- pick Shadowsocks under *Add proxy* and fill in the server, port, cipher and password, or paste an `ss://` link; carried by the Xray core and tested through it before it is added.
- **Joining groups** -- the group field of *Join group* takes `{variables}`, so an invite link saved by an earlier *Save message link* step can be joined; when the join is verified in the bot's private chat with a captcha (a sum answered by one of a row of numbers), `{aiBtn}` has the AI pick the answer; and a public group the account has only asked to join, with the request still pending, no longer reads as joined.
- **No screenshots for a job** -- a custom job (or its template) can tick *Don't save web screenshots*, so its browser steps are logged as text only. Screenshots are saved by default.
- **Up to 200 Telegram connections at once** (was 50).
- **Template timezones** -- the job list shows a job's own timezone under its window, and creating jobs from a template says the window is read in the template's timezone.

**Fixes**

- **A bot's posts in a group were read as its reply** -- while waiting for a bot to answer, the same bot posting in a group the account is in (a betting bot's rounds, say) was taken for its reply. Only its messages in its own chat count now.
- **A failed page step inside a Mini App read as success** -- the action now fails with it.
- **`{aiInput}` with no image to read** -- now says a *Wait reply* step is needed before it, instead of failing obscurely.
- **Group verification passed too early** -- a prompt like "验证通过后…" ("once verified…") no longer reads as passed.
- **Store installs moved a one-time template to tomorrow** -- a 0-day interval was read as missing; it now stays on today.
- **Cloud backup failed on Cloudflare R2** -- requests lacked the `x-amz-content-sha256` header R2 insists on (the image's curl does not add it), and a lookup waited out its 600-second timeout, so releasing the lock at shutdown could outlast the grace period. Both are fixed.
- **Update check said "not valid JSON"** -- a proxy that drops the compression header but keeps the compressed body no longer breaks it.

---

## v1.3.0

浏览器自检（可选出口，并用 BrowserScan、CreepJS、FingerprintJS 与真实 Cloudflare 验证页打分，给出 0–100 总分与扣分原因），浏览器可伪装为 Windows、macOS 或 Linux，可上传自己的 Windows / Mac 字体，按出口所在城市设置时区、WebRTC 报告出口 IP、不再被判为无痕模式；任务可手动标记成功或失败；新任务默认时间窗口改为 13:00–22:00、Emby 观看默认值调整；并修复消息页文件下载失败等问题。

Browser self-test (pick the exit, score it on BrowserScan, CreepJS, FingerprintJS and real Cloudflare challenge pages, ending in a 0-100 score with what cost points), a Windows, macOS or Linux browser persona, uploading your own Windows / Mac fonts, the exit city's timezone, WebRTC reporting the exit IP and no longer reading as incognito; marking a job successful or failed by hand; new jobs default to a 13:00-22:00 window and new Emby Watch defaults; plus fixes for Messenger file downloads and more.

### 中文

**新功能**

- **浏览器自检** -- 设置 → Cloudflare 验证中的「浏览器自检」现为独立区块：可选择测试出口（与未设代理的任务相同、服务器自身 IP，或代理列表中任一代理），可多选指纹检测网站（BrowserScan、CreepJS、FingerprintJS）与真实的 Cloudflare 验证页（ScrapingCourse、NopeCHA、nowsecure.nl 的整页验证，Cloudflare 官方 Turnstile 演示与 2Captcha 的复选框）。检测结束给出 0–100 的总分与等级（85 以上良好、70–84 一般、50–69 较弱、50 以下差）、各项分数和扣分原因；各网站的结论与截图、原始数据收在可展开的「完整报告」中。检测进行中显示当前浏览器、正在检测的步骤与已用时间。内置检测新增 WebRTC 泄露检查（是否暴露服务器真实 IP）与 CPU 架构检查。
- **浏览器系统可选 Windows / macOS / Linux** -- 默认仍为 Windows。ARM 服务器（如 Oracle ARM）上建议选择 macOS：CPU 架构会从浏览器中泄露，而苹果芯片的 Mac 恰好就是 ARM，与之完全一致。切换后，之前在另一系统下创建的浏览器配置会在下次使用时自动清空（Cookie 与登录状态一并清除）。
- **上传自己的 Windows / Mac 字体** -- 浏览器伪装成 Windows 或 Mac 却没有对应字体，本身就是破绽；这些字体属微软、苹果版权，无法代为下载。现在可以在设置中选择整个字体文件夹、字体文件或 .zip 上传，面板列出需要的 8 个文件、所在位置与一键复制命令。字体保存在数据目录（`cf-fonts/`），升级无需重传，浏览器只会看到所伪装系统的字体；Windows 的 8 个字体齐全后自动启用 Windows 字体度量。
- **更像真实浏览器** -- 每次启动时读取出口当前 IP：浏览器时区改用 IP 所在城市（如墨尔本而非统一的悉尼，需在设置中点一次「下载 IP 位置数据库」，约 70MB）；WebRTC 报告出口 IP 而不是完全被屏蔽；存储配额按常见笔记本硬盘报告，不再被判为无痕模式。实测 BrowserScan 真实度从 80% 提升到 100%。
- **任务可手动标记成功或失败** -- 任务列表新增两个按钮：最近一次运行的结果不对时可直接更正，没有可更正的运行时则记录一次今天的手动完成。标记后按运行记录重新安排下次运行；一次性任务标记成功后自动停用，撤销成功则重新启用。
- **新的默认值** -- 新任务的默认时间窗口由 14:00–16:00 改为 13:00–22:00；新的 Emby 观看任务默认不标记已看、开启播放前校验、关闭真实观看、开启顺序播放。已有任务不受影响。
- **浏览器内核升级** -- 更自然的打字、滚动与点击，授权席位中途失效时给出明确错误。

**修复**

- **消息页无法下载文件** -- 文件链接中的访问凭据 15 分钟后过期、后端重启后也会失效，页面打开较久后点击文件只会下载到错误；另外超过 25MB 的文件一律无法下载。现在点击时才生成新的凭据，文件改为边从 Telegram 读取边传给浏览器，大小不再受限，并以原文件名保存。
- **浏览器自检误报** -- 「No WebGL2」是检测方法本身的错误（在已有 WebGL1 的画布上请求 WebGL2 永远失败），字体列表也无论是否安装都会列出；两者均已改正。
- **被封禁的账户在垃圾检测中显示为「受限」** -- `@SpamBot` 对因违反服务条款被封禁的账户回复「Your account was blocked for violations of the Telegram Terms of Service」，并附四个按钮（Understood / I won't do it again / My account was hacked / This is a mistake）。检测按按钮数量判断时，四个按钮一律当作「受限」，还没读到回复里的"blocked"。现在这组按钮直接判为「已封禁」；其他语言的同类按钮，只要回复文字写明封禁或冻结，也以文字为准。已误标为受限的账户重新检测一次即可更正。
- **冻结账户的消息搜索不再显示「未找到」** -- 账户被冻结后，Telegram 拒绝它的一切查找，消息页搜索却只显示空结果，看起来像是机器人或群组不存在。现在会提示该账户已被冻结，在 Telegram 解除限制前无法搜索或打开新聊天（详情见 `@SpamBot`）；已在聊天列表中的匹配项照常显示。

### English

**Features**

- **Browser self-test** -- the self-test under Settings → Cloudflare solver is now a section of its own: pick the exit to test through (as a job with no proxy, the server's own IP, or any proxy in the list), and tick any of the fingerprint sites (BrowserScan, CreepJS, FingerprintJS) and real Cloudflare challenge pages (full-page challenges on ScrapingCourse, NopeCHA and nowsecure.nl; the Turnstile checkbox on Cloudflare's own demo and 2Captcha's). It ends in a 0-100 score and a grade (85+ good, 70-84 fair, 50-69 weak, under 50 poor), each part's score and what cost points; each site's verdict, its screenshot and the raw data sit in a collapsible full report. While it runs, it shows which build and step it is on and how long it has taken. The built-in check now also looks for a WebRTC leak (the server's real address behind a proxy) and a CPU architecture mismatch.
- **Browser OS: Windows, macOS or Linux** -- Windows stays the default. On an ARM server (Oracle ARM, for one) macOS is the recommended choice: the CPU type shows through the browser, and an Apple-silicon Mac is ARM too, so it stays consistent. After a switch, each browser profile made under another OS is cleared the next time it is used (its cookies and sign-ins go with it).
- **Upload your own Windows / Mac fonts** -- a browser claiming Windows or a Mac without that system's fonts is itself a tell, and the fonts are Microsoft's and Apple's, so they cannot be downloaded for you. Settings now takes a whole font folder, font files or a .zip, and lists the 8 files that matter, where to find them and commands to copy them. They are kept in the data dir (`cf-fonts/`), so an upgrade does not ask again, and the browser only sees the fonts of the OS it claims; with all 8 Windows fonts present it switches on Windows font metrics.
- **More like a real browser** -- each launch reads the exit's current address: the browser's timezone is its city's (Melbourne rather than Sydney for every Australian exit; click "Download IP location database" in Settings once, about 70MB), WebRTC reports the exit's address instead of being blocked outright, and the storage quota is a common laptop drive's, so it no longer reads as incognito. BrowserScan's authenticity went from 80% to 100% in testing.
- **Mark a job successful or failed by hand** -- two new buttons on the job list: correct the latest run when its verdict was wrong, or record the work as done by hand today when there is none to correct. The job is then planned again from its history; a one-time job marked successful switches off, and taking the success back switches it on again.
- **New defaults** -- new jobs default to a 13:00-22:00 window instead of 14:00-16:00, and new Emby Watch jobs default to not marking watched, checking the file is playable, Real Watch off and Sequence Play on. Existing jobs are unchanged.
- **Browser update** -- more natural typing, scrolling and clicking, and a clear error when a licence seat is lost mid-run.

**Fixes**

- **Messenger file downloads failed** -- a file link carried an access ticket that expired after 15 minutes or with a backend restart, so a file clicked in a chat that had been open a while downloaded an error instead; and any file over 25MB could not be downloaded at all. The ticket is now issued at the click, and files are streamed from Telegram as they arrive, with no size cap and under their own name.
- **Browser test false alarms** -- "No WebGL2" came from the check itself (a canvas already holding WebGL1 never hands out WebGL2), and the font list named fonts whether or not they were installed; both are fixed.
- **Blocked accounts showed as limited in the spam check** -- `@SpamBot` answers an account blocked for Terms of Service violations with "Your account was blocked for violations of the Telegram Terms of Service" and four buttons (Understood / I won't do it again / My account was hacked / This is a mistake). The check read any four-button keyboard as limited before it looked at the text, so the word "blocked" never counted. That keyboard now reads as blocked, and in other languages a reply whose text states a block or a freeze outranks the button count. An account already marked limited is corrected by checking it again.
- **Messenger search on a frozen account no longer says nothing was found** -- Telegram refuses every lookup from a frozen account, and the Messenger's search showed that as an empty result, as if the bot or group did not exist. It now says the account is frozen and cannot search or open new chats until Telegram lifts the restriction (see `@SpamBot`); matches already in the chat list still show.

---

## v1.2.0

模板商店（浏览、一键安装、更新与自动更新作者发布的模板），无持久化存储也能部署的云备份（Cloudflare R2 免费额度内），Emby 观看的备用地址，批量提取消息读取按钮内容，从日志直接打开任务对应的聊天，按实例选择配色；并修复空闲内存占用从约 150MB 涨到约 500MB、升级后仍显示旧版本号等问题。

Template store (browse, install, update and auto-update published templates), cloud backup for hosts without a persistent disk (inside Cloudflare R2's free tier), fallback URLs for Emby Watch, Bulk Extract Messages reading what buttons hold, opening a job's chat straight from its log, and a colour scheme per instance; plus fixes for idle memory climbing from about 150MB to about 500MB and the panel reporting its old version after an upgrade.

### 中文

**修复**

- **升级后仍显示旧版本号** -- 用 Portainer「重新创建」或 NAS 的容器管理（群晖、Unraid、1Panel 等）升级时，这类工具会照抄旧容器的配置来建新容器，其中也包括旧镜像写入的版本号环境变量，于是新镜像启动后仍自称旧版本（例如已是 dev-v1.1.0 却显示 dev-v1.0.0-25）：「版本与更新」一直提示有新版本，模板商店也把需要 Bemby 1.1.0 的模板判为无法安装。版本号现在写在镜像内的文件里，随镜像一起替换，不再受容器配置影响。从本版本起生效；已受影响的面板升级到本版本后即恢复正常，无需改动配置。
- **选择器支持带括号的 XPath** -- CSS 难以唯一命中时，所有填选择器的地方（网页步骤与小程序 `css:`）本就可以写以 `//` 开头或带 `xpath=` 前缀的 XPath，但最常用来取「第几个」的 `(//button)[2]` 会被当成 CSS 而找不到任何元素。现在以括号开头的 XPath 也能识别，iframe 前缀 `frame:` 中同样适用；步骤说明里补充了 XPath 的写法。

- **小程序步骤的 css: 选择器支持按文字查找** -- 网页步骤的选择器可以写 `button:has-text("签到")`，小程序步骤列表里的 `css:` 却找不到任何元素，因为它直接交给页面自己的 querySelector，而它不认识 `:has-text`。现在点击与 `if(css:...)` 都和网页步骤一样先经 Playwright 解析，`:has-text()`、`:text-is()`、`:text-matches()`、`:visible` 均可使用。

- **观看运行中的任务时显示配置文件与代理** -- 点日志上的眼睛图标查看运行中的任务时，「配置文件」常常是空的，代理也不显示：它们只在打开的那一刻读取一次，浏览器尚未启动或正在重启时就读不到。现在会每 5 秒从该任务当前的浏览器读取，浏览器启动后即显示，换了代理也会跟着更新。查看窗口也放大到几乎整个页面。

- **修复空闲时内存占用从约 150MB 涨到约 500MB** -- v1.1.0 给数据库加了 64MB 缓存和 256MB 内存映射，读过的页面会一直留在进程里。于是一次完整读取（日志大小合计、每天的数据库整理 VACUUM）之后，空闲占用就比实际需要多出几百 MB，而且直到重启都不会回落，在 `docker stats` 里看起来像内存泄漏。实测 345MB 的数据库：v1.1.0 整理后占用 439MB，现在 54MB（v1.0.0 为 75MB）。缓存改为 8MB，取消内存映射，整理后立即释放缓存；文件的读取缓存交给操作系统，内存紧张时它会自动让出。

**新功能**

- **模板商店** -- 模板页新增「模板商店」：浏览作者发布的模板，可按分类筛选（签到、观看、数据获取、加群、抽奖、小程序）并只看已安装或未安装的模板；有期限的模板（如抽奖）会标出截止日期或精确到分钟的截止时间，过期后商店不再提供安装、默认隐藏（可勾选显示），已安装的副本在模板列表中标为「已过期」，关联任务不会被自动停用；查看作者、所需前提（数据管理、msOauth2api、AI 密钥，本面板未配置的会标黄）、各版本更新内容，一键安装为普通模板。已安装的模板在列表中带有商店版本标记；有新版本时标记变为「v1.0.0 → v1.1.0」，点击即可查看更新内容并更新，「模板商店」按钮上的数字表示有更新的模板数量，商店里还可「全部更新」，也可切换回旧版本；每个已安装的模板可单独设置自动更新（跟随默认 / 开 / 关），默认值在「设置 → 版本与更新」中开启（默认关闭），开启后每 6 小时检查一次并自动更新；更新会同步到关联任务，同时保留你自己改过的名称、启用状态、代理和图标。每个模板还新增「导出到模板商店」，生成发布用的 template.json，并自动去掉本面板专属的代理、登录凭据与上传的图标。
- **Emby 观看支持备用地址** -- 不少 Emby 服务器提供多条线路。任务与模板的服务器地址下方新增「备用地址」，每行一个；主地址连不上（或返回 5xx 等错误）时按顺序依次尝试，第一个登录成功的地址用于本次运行，日志详情会注明用了哪个备用地址。密码错误（401）在每条线路上都一样，因此不会再换线重试。保存前的连接测试同样会依次尝试。

- **批量提取消息可取出按钮里的内容** -- 兑换码之类常常只放在按钮里（如「Copy Code」，点一下复制），消息文字中没有。输出行格式与数据存储的键 / 值新增三个占位符：`{copy}` 为复制按钮要复制的文字，只看按钮类型、不看名称，按钮改名也照样取到；`{button:名称}` 为名称包含该文字的按钮所带的内容（复制文字或链接，`|` 分隔多种写法，不区分大小写）；`{buttons}` 以"名称: 内容"列出全部按钮。消息下方的按钮与第 229 层富文本消息页面内的按钮都会读取。例如会话填机器人、正则填 `You won`、格式填 `{account}\t{copy}`，即可一次取出每个账户的中奖兑换码。

- **从日志直接打开任务对应的聊天** -- 日志行上的「打开消息页」按钮此前只切换到该任务的账户，还得自己去找机器人或群组。现在会直接打开任务涉及的聊天：依次尝试任务的机器人，以及各步骤中指定的联系人与群组（如加群、发送到指定联系人、抢注的验证码群），打开第一个该账户能打开的。已在聊天列表中的直接打开，不向 Telegram 查询；其余支持 @用户名、t.me 链接、已加入群组的邀请链接与会话 ID（私有群按 ID 从聊天列表中找到）。都打不开时会提示并停留在该账户。

- **按实例选择配色** -- 设置 →「外观」新增「配色」，可选靛蓝（默认）、蓝、青、绿、橙、玫红、紫、石板灰八种，改变强调色与侧边栏颜色，浅色与深色模式各有对应的色值。配色保存在实例上而非浏览器中，同时运行多个 Bemby 时给每个选不同的颜色即可一眼分清；页面加载时直接以上次的配色绘制，登录页也一样，不会先闪一下默认色。消息页的高亮与小程序拿到的主题色也随之变化。

- **无持久化存储也能部署：云备份** -- 在没有持久化存储卷的平台（如 Railway、Render）上，每次重启或重新部署数据都会清空。现在设置 `BACKUP_S3_BUCKET`、`BACKUP_S3_ENDPOINT`、`BACKUP_S3_ACCESS_KEY_ID`、`BACKUP_S3_SECRET_ACCESS_KEY` 四个变量即可开启云备份：每次启动先从存储桶恢复数据库、上传的任务图标、头像图片池与浏览器配置，运行时每 10 秒把数据库改动传回，文件夹有变化时再上传。正常停止或重新部署不丢数据，意外崩溃最多丢失约 10 秒的写入。推荐 Cloudflare R2：默认设置即使数据库一刻不停地写入，每月也只用约 41 万次 A 类操作，在 100 万次免费额度之内；其他 S3 兼容服务同样可用。存储桶中带锁，重叠部署时新容器会等旧容器停止后再启动，不会损坏备份。未设置时一切照旧。设置步骤见 [云备份指南](docs/cloud-backup.md#中文)。

### English

**Fixes**

- **The panel reported its old version after an upgrade** -- Portainer's Recreate and NAS container managers (Synology, Unraid, 1Panel and the like) upgrade by building the new container from the old one's config, which includes the version the old image set in the environment. The new image then called itself the old version (running dev-v1.1.0 code while showing dev-v1.0.0-25): Version & Updates kept offering an update, and the template store refused templates that need Bemby 1.1.0. The version now lives in a file inside the image, which is replaced with it whatever recreates the container. A panel already affected is right again once it runs this version, with nothing to change.
- **Selectors take bracketed XPath** -- where CSS cannot pin one element down, every selector (web steps and Mini App `css:` rows) already took XPath starting with `//` or prefixed `xpath=`, but `(//button)[2]`, the usual way to ask for the nth match, was read as CSS and matched nothing. A bracketed XPath is now recognised, in a `frame:` prefix too, and the step hints show the XPath forms.
- **Mini App css: steps can match on text** -- a web step's selector could say `button:has-text("Check in")`, but the same thing as a `css:` row in a Mini App's step list matched nothing: it went straight to the page's own querySelector, which knows no `:has-text`. Pressing and `if(css:...)` now resolve the selector as web steps do, so `:has-text()`, `:text-is()`, `:text-matches()` and `:visible` all work.
- **Watching a running job shows its profile and proxy** -- the eye on a log row opened a viewer whose Profile was often blank and whose proxy was missing: both were read once, as it opened, and a browser not yet started or mid-relaunch had neither. They are now read from the job's current browser every 5 seconds, so they appear once it is up and follow it to another proxy. The viewer also fills nearly the whole window.
- **Fixed idle memory climbing from about 150MB to about 500MB** -- v1.1.0 gave the database a 64MB cache and a 256MB memory map, and every page read stays in the process. One full read -- the log size total, the daily VACUUM -- left the idle footprint several hundred MB above what the app needs, never falling back until a restart, which looks like a leak in `docker stats`. On a 345MB database: 439MB after a VACUUM on v1.1.0, 54MB now (75MB on v1.0.0). The cache is 8MB, the file is no longer mapped, and the cache is released after a VACUUM; keeping the file warm is left to the OS page cache, which gives memory back under pressure.

**Features**

- **Template store** -- the Templates page gains **Store**: browse the templates published there, filtered by kind if you like (check-in, watch, data fetch, join group, draw, Mini App) and by installed or not. A template with an end date or an exact end time (a draw, typically) shows it; once past it the store stops offering it and hides it unless asked, and an installed copy is marked Expired in the list, its jobs left as they are; with their author, what they need (the data store, msOauth2api, an AI key -- flagged when this panel lacks it) and what changed in each version, and install one as an ordinary template. An installed template carries its store version in the list; when a newer one is out that turns into "v1.0.0 → v1.1.0", which shows what changed and updates on a click, the Store button counts the templates with an update, and the store offers **Update all** as well as a switch back to an older version. Each installed template can also update itself (follow the default / on / off), with the default under Settings → Version & updates, off unless turned on; templates that do are checked every 6 hours; either is pushed down to its linked jobs, keeping the name, enabled state, proxy and icon you gave it. Each template also gains **Export for store**, which writes the template.json a store is published from, less this panel's own proxies, login credentials and uploaded icon.
- **Fallback URLs for Emby Watch** -- many Emby servers offer more than one route. Jobs and templates gain **Fallback URLs** under the server URL, one per line. When the server URL can't be reached (or answers with a 5xx or similar), they are tried in order and the first that signs in serves the run; the log detail names the fallback used. A wrong password (401) is the same on every route, so it doesn't move on to the next. The pre-save connection test walks the list the same way.
- **Bulk Extract Messages reads what buttons hold** -- a prize code is often only on a button ("Copy Code", which copies it on a tap) and never in the message text. Line formats and data store keys / values gain three placeholders: `{copy}` is what a copy button copies, going by the button's kind rather than its label, so a renamed button still gives it up; `{button:Label}` is what the button whose label contains Label carries (its copy text or link, `|` between alternative wordings, case ignored); `{buttons}` lists every button as "label: value". Both the keyboard under a message and the buttons inside a layer-229 rich message page are read. With the bot as the chat, `You won` as the regex and `{account}\t{copy}` as the format, every account's prize code comes out in one run.
- **Open the job's chat straight from a log** -- the Open Messenger button on a log row switched to the job's account and left finding the bot or group to you. It now opens the chat the job is about: the job's bot first, then the contacts and groups its steps name (a join, a send-to-contact, an auto-registration's code group), taking the first one the account can open. A chat already in the list opens without asking Telegram; otherwise an @username, a t.me link, the invite link of a joined group, or a chat ID works (a private group is found by ID in the chat list). When none opens, a notice says so and the Messenger stays on the account.
- **A colour scheme per instance** -- Settings → Appearance gains **Colour scheme**: indigo (the default), blue, teal, green, orange, rose, purple or slate, tinting the accent and the sidebar, with values of its own in light and dark mode. It is saved on the instance rather than in the browser, so with several Bembys running, give each its own colour and they are told apart at a glance. The page paints in the last-seen scheme from the start, the login page included, with no flash of the default. The Messenger's highlights and the theme colour handed to Mini Apps follow it too.

- **Run without a persistent disk: cloud backup** -- on a platform with no persistent volume (Railway, Render and the like) every restart or redeploy wiped the data. Setting `BACKUP_S3_BUCKET`, `BACKUP_S3_ENDPOINT`, `BACKUP_S3_ACCESS_KEY_ID` and `BACKUP_S3_SECRET_ACCESS_KEY` now turns on cloud backup: each start first restores the database, uploaded job icons, the avatar pool and browser profiles from the bucket, then database changes go back every 10 seconds and the folders whenever they change. A normal stop or redeploy loses nothing; a crash loses at most about 10 seconds of writes. Cloudflare R2 is the recommended store: even with a database written to without pause, the defaults use about 410k Class A operations a month, inside the free million; any S3-compatible service works too. A lock in the bucket makes an overlapping deploy wait for the old container to stop rather than corrupt the backup. Left unset, nothing changes. Setup: the [cloud backup guide](docs/cloud-backup.md#english).

---

## v1.1.0

第一个 Pro 版本（镜像 `:pro`），包含开源版 v1.0.0 之后的全部开发：大量网页子步骤与流程控制、数据仓库、邮箱验证码 / TOTP / 通行密钥、卡密账户导入与接管、实时查看浏览器、节点订阅与全局代理、深色主题、Telegram 第 229 层；计划任务在升级后保持原定日期，运行日志不再撑爆数据库（实测 527MB → 35MB），面板首屏体积减少约 70%。

The first Pro release (the `:pro` image), carrying everything built since the open-source v1.0.0: many new page steps and flow control, the data store, email codes / TOTP / passkeys, session account import and take-ownership, a live view of the browser, node subscriptions and a global proxy, a dark theme and Telegram layer 229. Scheduled runs keep their dates across an upgrade, run logs stop filling the database (527MB to 35MB on a real install), and the panel's first load is about 70% smaller.

### 中文

**变更**

- **转为闭源，稳定版镜像改为 `:pro`** -- 源代码不再公开，构建与发布改在公开仓库 [liveinaus/BembyPro](https://github.com/liveinaus/BembyPro) 进行，面板的更新检查也改读该仓库。镜像仍发布到 `liveinaus/bemby` 与 `ghcr.io/liveinaus/bemby`，但稳定版的别名由 `:latest` 改为 <strong>`:pro`</strong>；`:latest` 保留为最后一个开源版本，之后不再更新。要继续收到新版本，请把 `docker-compose.yml` 中的镜像改为 `liveinaus/bemby:pro`。`:dev` 与 `:beta` 不变。
- **升级到 Telegram 第 229 层** -- 机器人现在可以把消息发成一个小型页面（标题、列表、表格、引用、按钮），旧版本收到的是"不支持的消息"，在消息页显示为空白气泡，关键词匹配也读不到任何内容。现在这类消息会按页面渲染，任务读取回复时也能拿到其中的文字。按钮在新层中合并为统一类型，所有读取按钮的地方都已随之调整；加入了 Telegram 新"社区"的账户也不会再因此报错。

**修复**

- **修复升级后计划任务被重排** -- 此前每次进程启动都会根据"最近一次成功 + 间隔天数"重新推算整张计划表，任何无法从这两项还原的信息都会丢失：失败后的顺延、「跳过这次」的顺延、尚未成功过的任务，以及具体的执行时刻。结果就是原本分散在未来几天的任务在升级后全部挤到同一天（多在深夜重启时集中到第二天，因为当天窗口已过）。现在每次排定的时间都会写回任务本身，重启后直接按原定的那一刻继续；停机期间错过的运行视为欠下的，在下一个可执行时机补上。间隔为一天的签到任务看不出差别，这也是此前一直没被发现的原因。
- **修复一次卡死的运行会让整个调度器停摆** -- 同时运行的任务上限为 2，而取消是协作式的：卡在不理会取消信号的驱动或网络调用里的运行，会一直占着名额不放。两个这样的运行占满上限后，之后每个任务都在队列里静静排队，日志里没有任何动静，看上去像是空闲，实际上到进程重启前一个任务都不会再跑（实测一台生产机就此停了一整晚，约 250 个任务未执行）。现在每个运行都有时限（默认 120 分钟，可用设置项 `max_run_minutes` 调整）：到时先请它停下，留出 20 秒余地，之后不论是否结束都收回名额；被取消却不理会信号的运行同样如此，与"强制停止"把日志行判定为结束的时机基本一致。有任务等待名额超过 10 分钟会写入告警并列出在跑的运行编号，`GET /api/status/slots` 也可直接查看名额占用情况。
- **当天错过的运行改为当天补上** -- 此前重启后只在任务自己的时间窗内重排，窗口已过就顺延到第二天。而调度器停摆多半到傍晚才被发现，窗口所剩无几甚至已经关闭，于是当天欠下的运行几乎全数被推到次日。现在当天已排定却没跑成的运行，会安排在当天剩下的时间里（可超出时间窗），并照常错开，不会挤在同一刻；当天已经成功过的任务不会被重复安排。
- **修复消息页一直转圈加载不出来** -- 连接有超时，连接之后的请求没有：GramJS 限制的是重拨次数，不是等待时长，因此一个已连接、但对端不再响应的客户端会让 `getDialogs` 永远挂着，接口不返回，页面就一直转圈，既没有报错也没有可重试的提示。任务侧早已通过 `withJobClient` 做了这层保护，消息页的接口一直没有。现在这些接口整体有了时限（`TG_OP_TIMEOUT_SECONDS`，默认 120 秒），超时返回明确的错误；只限制首字节等待，已经开始传输的媒体不受影响。同时修正了加载中切换账号会让转圈永久停住的问题。
- **修复某个账号卡在"已断开"再也连不上** -- 连接断开后，代码会在同一个客户端上重连，然后不管结果如何都把它返回。GramJS 的 `connect()` 有时会正常返回却并没有真正恢复（底层发送器已被拆除、会话不再被接受），于是这个已经报废的连接被一直复用：每个请求都要等满 120 秒超时才失败，页面上就是一直转圈或"加载中"，既没有报错也没有响应。而该账号只要还有人在看，它就算"占用中"，永远不会被空闲回收，所以不断重试反而是让它一直卡住的原因——只有重启进程才能恢复。现在重连后若仍未连上，会丢弃旧客户端并重建一个。手动「重新连接」按钮本来就是这么做的，这也是为什么按它有用、而自动重连没用。
- **修复卡住的任务会永久占用一条 Telegram 连接** -- 任务在 `finally` 中释放连接租约，但运行若卡在 `try` 内部就永远走不到那里。被租用的连接算作"忙"，因此既不会被回收也不会因空闲断开，这条连接就永久漏掉了——而消息页与任务共用同一条连接，于是该账号的聊天列表也跟着一起卡住。租约现在记录持有时长，超过调度器运行时限加一小时仍未释放的会被自动收回并在日志中记录。
- **修复日志清理会重置任务节奏** -- 间隔天数原先从日志历史推算，而日志会按"日志保留天数"清理，因此间隔长于保留窗口的任务在每次重启时都会被当作从未运行过、立即执行一次。现改用记在任务上的最近成功时间戳。
- **失败的运行改为次日重试** -- 原先无论成功或失败都顺延一个完整间隔，间隔 7 天的任务失败一次就要再等一周。间隔约束的是两次成功之间的节奏，因此失败只顺延一天。
- **修复最早版本升级后缺少 `job_logs.message` 列** -- 该列只在全新安装的建表语句中，没有对应的 ALTER，因此从最初版本一路升级上来的数据库始终缺它，而每次写运行日志都会用到它。同时新增一项测试，直接比对"从最老结构升级"与"全新安装"两者的全部表结构，任何漏掉的 ALTER 都会在此暴露。
- **修复浏览器脚本步骤取不到 console 输出** -- 「运行脚本」步骤原本通过浏览器的 console 事件收集输出，但任务所用的指纹修补版 Chromium 根本不上报这类事件（这正是它不显眼的一部分），因此"脚本只打印、不返回"的用法始终报"没有返回值"。现改为在页面内收集，与浏览器无关。
- **修复导入 session 时跳过已存在但未登录的账户** -- 此前手机号匹配到已有账户就一律跳过，即使该账户早已掉线、正等着重新登录。现在只有已登录的账户才会跳过；未登录的账户会直接换上导入的 session 与 API 凭据，并固定其设备指纹。
- **其他修复（8 月 5 日 – 9 月 10 日）** -- 缺失的贴纸、修改登录邮箱时的频率限制、Emby 观看达到并发流上限、群主在成员列表中看不到、「不使用配置文件」每次未生成新配置、数据删除与复制引用、无法删除代理提供方、中文复制粘贴、通行密钥、数字字段保存、任务列表代理显示、日志样式、Microsoft Edge 最小化、浏览器无法正常启动、客户端 ID 丢失、已完成或中止的后台任务未清理、任务卡死。

**性能**

- **运行日志的截图移出数据库** -- 网页与小程序任务每执行一步都会保存一张页面截图，此前以 base64 直接写入日志行。实测一个安装的数据库为 527MB，其中 500MB 是这些截图，最大的一条日志有 493 张、达 14.7MB。现在截图以文件形式存放在数据目录的 `run-shots/<日志ID>/` 下，行内只保留引用，打开详情时取回显示（面板显示效果不变）。同时每次运行有截图体积上限（约 1.5MB，失败步骤的截图优先保留），长循环从第 3 轮起只在出错时留图，也不再白拍这些图。升级后约 5 分钟会自动把已有日志的截图迁出，并把腾出的空间还给磁盘：实测 527MB → 35MB，836 条日志、18852 条步骤记录一条不少。
- **日志保留与磁盘回收** -- 日志清理会连同其截图一并删除；每天整理一次，清掉无主的截图目录并执行 VACUUM（WAL 模式下还需一次截断式 checkpoint，否则空间只是"可复用"而没有真正还给磁盘）。全新安装的日志保留天数默认为 30 天，已有安装保持原设置不变。
- **面板按需加载** -- 九个视图此前全部静态引入，打包为单个 1.64MB 的 JS，首次打开就要全部下载（含从未打开的帮助页）。现改为按需加载，首屏 JS 降至 350KB，另有 141KB 的第三方库单独打包（升级后仍可命中缓存），首屏 CSS 从 210KB 降至 93KB。升级导致分块文件名变化时，页面会自动重载一次而不是留下空白视图。
- **数据库参数** -- WAL 模式下改用 `synchronous = NORMAL`（进程崩溃仍由 WAL 保证，掉电才需要 FULL），并设置 64MB 缓存与内存映射。调度刷新时的凭据查询与最近成功时间查询也由"每个任务若干次"改为整批一次。

**新功能**

- **忘记密码的重置方式** -- 在面板里改过密码后，登录校验的是数据库里保存的那份，环境变量 `ADMIN_PASSWORD` 不再起作用，此前忘记密码只能手动改 SQLite。现在在环境中加上 `ADMIN_PASSWORD_RESET=1` 并重启即可：登录恢复为 `ADMIN_USERNAME` / `ADMIN_PASSWORD`，所有已登录会话下线，其他数据一律不动。该变量只生效一次并被记住，忘了删也不会在之后的重启中把新设的密码再抹掉；删掉后再加回来则会再次生效。登录页新增「忘记密码？」，展开即是这几步。
- **设置中可查看并限制 Telegram 连接** -- 「Telegram 连接」新增当前连接列表：哪些账号正保持连接、连接状态、被谁占用（查看者或任务）、空闲时长，以及每条任务租约已持有多久——持有数小时的会标黄，那正是卡住没释放的运行。上限也可在此调整（<strong>最大同时连接账号数</strong>，默认 8，可设 1-50），调低后立即断开多余连接。每条连接约占数 MB 内存，调低更省内存但切换账号时需重连，而重连会受 Telegram 按出口 IP 的频率限制影响。
- **同时运行上限可在设置中调整** -- 「任务错峰」下新增<strong>同时运行上限</strong>，默认 2，可设 1-20。此前写死为 2，是整套调度吞吐的实际上限：需要补跑的任务再多，也只能两个两个来。修改立即生效，调高时正在排队的任务马上开始，调低则等当前运行自然结束，不会中断。每个运行都可能占用一个浏览器和一条 Telegram 连接，调高会明显增加内存与 CPU 占用。
- **封号检查区分「轻度限制」** -- 此前只有「正常」与「受限」两种结果，但 SpamBot 还有第三种回复：只因号码触发了较严格的发送数量限制，仍可给非联系人发消息（回复只有"提交申诉 / OK"两个按钮，正文讲的是号码而非账号被限制）。这类账号此前被一律判为「受限」，白白弃用。现在单列为<strong>轻度限制</strong>（紫色徽章），而确认无限制的账号也会在「附加信息」列显示绿色的<strong>无限制</strong>徽章——此前正常账号不显示任何徽章，与"从未检查过"无从分辨。需重新检查一次才会更新已有账号上的标记。
- **批量创建任务的账户筛选** -- 此前只有一条写死的规则：已关联此模板的账户直接不显示，其余全部列出并默认勾选，想跳过谁只能一个个取消。现在列表返回全部启用账户，并在弹窗内即时筛选（切换不需要重新请求）：<strong>排除已关联</strong>（默认开启，即原先的行为）、<strong>排除受限账户</strong>（默认关闭；受限 / 封禁 / 冻结，轻度限制不算）、<strong>仅包含关键词</strong>与<strong>排除关键词</strong>（匹配 Bemby 名称或 TG 名称，逗号分隔多个），以及<strong>仅包含已成功运行过以下模板的账户</strong>——选一个别的模板，只列出至少有一个该模板任务成功过的账户（任务已停用或退役也算，一次性的注册任务成功后正是这两种状态），这样注册模板跑完后，签到任务就只建给真正注册成功的账户；匹配的行标绿色「已成功」。标题旁显示"当前 / 总数"，行内标出「已关联」与封号状态。已关联的账户即使显示出来也默认不勾选，不会误建重复任务。
- **日志大小与精简** -- 日志列表新增<strong>大小</strong>列（每次运行占用的空间，含截图文件），工具栏显示当前筛选结果的合计。可精简单条（日志行上的压缩图标）、所选多条（批量操作栏）或全部（工具栏按钮），并指定保留最近几张截图（0 表示全部删除）；步骤记录始终保留，只删截图。新增设置<strong>每次运行保留的截图数</strong>，对之后的运行生效；留空则仅按体积上限裁剪。
- **按数据文件夹逐条循环** -- 自定义任务新增「按数据文件夹逐条循环」动作：对文件夹中的每条记录执行一轮内层动作，内层用 `{v}` 引用当前记录的键（如 `{data.文件夹[{v}].password}`）。每轮相互独立，浏览器动作会重新打开并各自抽取代理。可跳过已有某字段的记录（如 `prize`，重跑时从上次停下处继续）、限制最多轮数、设置每轮间隔，并选择某一轮失败时是继续下一条还是终止任务。数据页新增<strong>导入</strong>，可读回导出的 JSON（单个或全部文件夹，亦可为未加密的完整备份），同名文件夹合并，可选是否覆盖已有键。
- **保存消息中的链接为变量** -- 新动作把消息里的网址存成变量，供之后的「打开网址」或网页步骤直接使用。除普通链接外，也会取小程序按钮（含输入框上方的按钮，自动签名）和登录按钮（自动确认登录）。
- **优先点击置顶消息中的按钮** -- 点击按钮的步骤可勾选<strong>优先使用置顶消息</strong>：先在该聊天的置顶消息中找按钮（取最新的一条），找不到再按消息范围查找。群里置顶的抽奖、验证消息被大量新消息淹没后仍能点到。
- **回复键盘里的小程序按钮** -- 查找小程序按钮时，除了消息下方的内联按钮，也会查找输入框上方回复键盘中的按钮（如「开始验证」）；按钮文字可用 `|` 分隔多种写法，适用于按账户语言切换文字的机器人。这类小程序通过 `sendData` 把结果交回机器人，任务与消息页现在都会像官方客户端一样代为转发，小程序自行上报或关闭即视为完成。
- **账户头像与 Telegram ID** -- 设置中可开启<strong>在账户列表中显示 Telegram 头像</strong>：检查状态或刷新 TG 名称时顺带读取头像（复用已打开的连接，不额外连接），账户列表新增头像列；Telegram 用户 ID 也会显示。默认关闭。
- **头像图库** -- 批量修改资料所用的头像图片现在可以在设置中提前上传：支持 zip（服务端解压，只取 .jpg / .png / .webp）或单张图片，单张上限 10MB，单次 300MB / 3000 张；同名自动加序号，重复图片只保留一份。
- **消息页记住所选文件夹** -- 每个账户各自记住上次停留的文件夹标签，切换账户再回来不会回到「全部」。
- **大量新的网页 / 小程序子步骤** -- 键盘输入（输入到当前焦点处）、按键（Enter / Ctrl+Enter）、长按与按锚点偏移长按、拖动（滑块、拼图，指针沿带弧度的缓动轨迹移动）、选择下拉选项、跳转网址与后退、滚动到元素、读取页面文字、选取单个元素或收集全部元素（存为列表）、在页面中运行脚本（可进入 iframe）。
- **流程控制** -- 按页面条件分支（if / else）、按次数循环、按列表逐个循环（for each，可按正则或文字筛选、限制数量，并记住已处理的值）、以成功或失败提前结束任务；条件可显示或隐藏。
- **变量、通知与 AI 填写** -- 「设置变量」可一次定义多个值（含 `{word:6}`、`{randomFirstName}` 等随机占位符，下方可引用上方），之后任意字段写 `{名称}` 使用；「发送通知」可在运行中途经通知机器人发消息；「AI 写入输入框」按提示生成内容并填入指定输入框。随机数支持范围（`{num:1-30}`、定宽 `{num:01-30}`）与日期变量。
- **邮箱验证码与两步验证** -- 从邮件读取验证码或验证链接；从 msOauth2api 邮箱池领取独立邮箱（开启 `MSOAUTH2API=1` 后可用，也可用于批量修改登录邮箱）并完成邮箱登录；在开启两步验证的页面抓取密钥（otpauth 链接、二维码地址或明文 base32），再计算动态码（TOTP）。
- **通行密钥（Passkey）** -- 用虚拟安全密钥在网站上注册通行密钥并保存，之后加载它登录，无需任何硬件。
- **Telegram 相关网页步骤** -- 等待 Telegram 发来的登录码（my.telegram.org 的网页令牌或手机登录的数字码）、以该账户发送 Telegram 消息、把 API ID / Hash 保存到账户上；配合内置流程可自动从 my.telegram.org 获取 API 凭据。
- **任务移交** -- 注册类任务成功后可移交给另一个模板并保留任务 ID，注册时以 `{jobId}` 保存的凭据由接手的模板直接读回，注册任务就此变成该账户的日常任务。
- **数据仓库** -- 在设置中开启后新增「数据」菜单：以文件夹与记录（键 + JSON 或单个值）长期保存数据，任务中用 `{data.文件夹.键}` 或 `{data.文件夹.键.字段}` 读取，并有「保存到数据 / 从数据删除 / 从数据读取 / 按位置取记录」等步骤；记录可排序、筛选、增删改（表单或原始 JSON），可导出（含明文格式）。步骤输出也可直接存入数据。
- **图片验证码与 AI 点击** -- AI 识别 hCaptcha 一类的选图验证码并按格子编号作答；AI 可一次点击多个位置；「多个 AI 按钮」可按关键词限定查找范围；AI 按钮可附加自定义提示。
- **实时查看与手动操作浏览器** -- 通过 VNC 实时观看任务中的浏览器（显示所用代理），也可在设置中手动打开浏览器操作并使用剪贴板；浏览器任务可强制停止。
- **浏览器配置文件管理** -- 可查看、改名、清理或保留配置文件中的数据，导入时可选择覆盖同名配置；也可选择不使用配置文件（每次生成全新的配置）。
- **小程序中的 Cloudflare Turnstile** -- 小程序内同样可以通过 Turnstile 验证。
- **导入卡密（session）账户** -- 批量导入购买的 session 账户（可经转换服务转换，导入前可检查是否存活），并固定其设备指纹；之后可「批量接管所有权」：修改 2FA 密码（可每个账户随机生成）并清理其他设备。
- **批量设置隐私与批量提取消息** -- 一次把所选账户的隐私设置全部收紧到最严；从某个聊天中按关键词与正则批量提取内容，按自定义格式输出，可复制、下载或写入数据仓库。
- **批量修改资料的更多选项** -- 可同时设置随机头像与用户名（`@handle`）。
- **账户页** -- 账户搜索与筛选、手机号校验、分享手机号给机器人、表单内容在本浏览器中记住以便下次使用、处理「设备重复」错误。
- **消息页** -- 频道私信（Channel DM）、投票与测验（投票后显示结果）、@提及没有用户名的群成员、群成员搜索、群服务消息、被回复消息的预览与点击跳转、升级到第 225 层。
- **入群验证** -- AI 选择入群验证按钮（可附提示，适合"9 - 1 = ?"这类题目）、以测验投票形式出的入群题同样能作答、加群流程更稳。
- **签到更灵活** -- 按文字匹配按钮、多个关键词搜索、签到流程可配置性更高。
- **一次性任务** -- 任务可设为成功一次后自动停用；一次性任务也可设为在今天起若干天内的随机一天运行。所有任务类型都支持「每 X 天运行一次」，时长字段可选以秒为单位输入。
- **任务列表** -- 任务图标、多种筛选、显示每个任务实际使用的代理、在任务列表中直接编辑模板、日志行快捷按钮（打开消息页、任务设置、模板设置）、日志视图更多按钮。
- **单个任务覆盖代理**；Emby 观看任务也可设置代理。
- **批量任务** -- 在后台运行并显示进度，可暂停、跳过，可调整账户间隔与每个任务的最长运行时间；同时运行的后台任务更多；批量编辑任务更快。
- **代理** -- VLESS 订阅（后续扩展为节点订阅与 Xray 核心）、全局代理（适合中国大陆）、随机代理池、代理健康检查与测试、代理自动刷新（刷新时不再删除再添加）。
- **Emby 观看** -- 支持更多服务器（包括需要播放会话才能取流的网关）、可忽略无效 SSL 证书、自定义 UA 修复。
- **AI 回复更多样** -- 每次 `{aiInputWithCustomHint}` 回复会抽取不同的语气与结构并随机采样，避免多个账户发出相同文字（可关闭）。
- **系统** -- 浅色 / 深色主题；版本更新检查；设置中查看系统日志；重启与强制重启；TG 通知可指定论坛群的话题；设置页重新整理；环境变量可关闭不需要的组件。
- **减少 Telegram 限流（Flood Wait）** -- 遇到限流时不再在等待期内反复重连（那会把 60 秒的等待拉长到数百秒），剩余重试直接放弃，等待自然到期。

### English

**Changes**

- **Closed source, and stable images move to `:pro`** -- the source is no longer published. Builds and releases now happen on the public [liveinaus/BembyPro](https://github.com/liveinaus/BembyPro) repository, which is also what the panel's update check reads. Images still go to `liveinaus/bemby` and `ghcr.io/liveinaus/bemby`, but the stable alias is now <strong>`:pro`</strong> rather than `:latest`; `:latest` stays on the last open-source build and will not move again. To keep receiving updates, change the image in your `docker-compose.yml` to `liveinaus/bemby:pro`. `:dev` and `:beta` are unchanged.
- **Telegram layer 229** -- a bot can now send a message as a small page (headings, lists, tables, quotes, buttons). An older layer received it as an unsupported message, which showed as a blank bubble in the Messenger and gave keyword matching nothing to read. Such messages now render as the page, and jobs reading the reply see its text. Buttons became one type in the new layer, and every place that reads them follows; an account that has joined one of Telegram's new Communities no longer errors because of it.

**Fixes**

- **Fixed scheduled runs being reshuffled by an upgrade** -- every process start rebuilt the whole plan from "last successful run + run-every-days", so anything not recoverable from those two was lost: a deferral after a failure, a skipped run, a job that had never succeeded yet, and the time of day itself. Runs spread over the coming days all collapsed onto one day after an upgrade, usually the next one, since a late-night restart finds today's windows already past. The time a job is scheduled for is now written to the job, and a restart re-arms that same moment; a run missed while the process was down is treated as owed and goes at the next opportunity. A daily check-in cannot show the problem, which is why it went unnoticed for so long.
- **Fixed one stuck run stopping the whole scheduler** -- at most two jobs run at once, and cancelling is cooperative: a run sitting in a driver or network call that takes no notice of the signal held its slot indefinitely. Two of those filled the cap, and every job after them queued silently with nothing in the log, so the scheduler looked idle when in fact nothing would run again until the process was restarted (one production install lost a whole night this way, about 250 runs). A run now has a ceiling -- 120 minutes by default, set `max_run_minutes` to change it -- after which it is asked to stop, given 20 seconds, and then abandoned so its slot comes back; the same grace applies to a cancel the run ignores, which lines up with when Force stopped settles the row. A job waiting more than 10 minutes for a slot writes a warning naming the runs that are holding them, and `GET /api/status/slots` reports the usage directly.
- **A run missed today is now caught up today** -- a restart only replanned inside the job's own window, so a window that had closed pushed the run to tomorrow. A wedged scheduler is usually noticed late in the day with little or none of the window left, which sent nearly every run the day owed to the next one. A run that was planned for today and never happened is now placed in what is left of the day, past the window if need be, staggered as usual so they do not land together. A job that already succeeded today is left alone.
- **Fixed the Messenger sitting on a spinner that never resolves** -- connecting was bounded, the request after it was not: GramJS limits how many times it redials, not how long a call may go unanswered, so a client that is connected to a DC that has stopped answering left `getDialogs` pending for good. The request never responded and the page waited with nothing to show and nothing to retry. Jobs already had this bound through `withJobClient`; these routes never did. They now have a wall-clock deadline (`TG_OP_TIMEOUT_SECONDS`, 120s by default) that turns the stall into an error the page can show. Only the wait for the first byte is bounded, so media that has started streaming is unaffected. Switching account mid-load also used to leave the spinner up for good, which is fixed too.
- **Fixed an account stuck "disconnected" that never recovered** -- when a connection dropped, the code reconnected the same client and then returned it whatever the outcome. GramJS's `connect()` can come back without actually restoring the client (a sender that was torn down, a session the DC no longer accepts), so that dead connection was handed out again and again: every request waited its full 120-second timeout before failing, which on the page is a spinner or a "loading" that never resolves, with no error and no response. And while anyone had the account open it counted as busy, so it was never idle-evicted -- retrying was what kept it alive, and only a process restart cleared it. A reconnect that leaves the client still disconnected now discards it and builds a fresh one. The manual Reconnect button already did this, which is why pressing it worked when waiting never did.
- **Fixed a hung job holding a Telegram connection for good** -- a job releases its connection lease in a `finally`, which never runs if the run hangs inside the try. A leased connection counts as busy, so it was never evicted and never idle-disconnected: the lease leaked permanently, and because the Messenger shares the same pooled connection, that account's chat list hung along with it. Leases now record how long they have been held, and one outstanding past the scheduler's run ceiling plus an hour is reclaimed automatically and noted in the log.
- **Fixed log retention resetting a job's cadence** -- the interval was measured from the log history, which the retention window prunes, so any job whose interval was longer than its retention looked never-run and fired immediately on every restart. It now reads the last-success stamp kept on the job.
- **A failed run now retries the next day** -- a run was deferred by its full interval whether it succeeded or not, so one failure on a 7-day job cost a week. The interval is there to space out successful runs, so a failure waits a day.
- **Fixed `job_logs.message` missing after upgrading from the earliest release** -- the column was only in the fresh-install `CREATE TABLE` with no matching ALTER, so a database upgraded all the way from the first version never had it, and every run log insert names it. A test now compares the full schema of an upgraded database against a fresh install, so any missed ALTER fails there instead of on someone's machine.
- **Fixed a browser script step losing its console output** -- the Run a script step collected output through the browser's console events, but the fingerprint-patched Chromium the jobs run on reports none of them (part of how it stays unremarkable to a site), so a script whose only output was what it printed always came back as "gave nothing back". The console is now collected inside the page, which works on any browser.
- **Fixed session import skipping an existing account that had lost its login** -- a phone number matching an existing account was always skipped, even when that account had dropped out and was waiting to be re-authenticated. Only an authenticated account is skipped now; one that is not takes the imported session and API credentials, with its device fingerprint pinned.
- **Other fixes (5 Aug - 10 Sep)** -- missing stickers, the rate limit hit when changing a login email, Emby Watch reaching a server's concurrent stream cap, a group's owner missing from its member list, "no profile" not producing a fresh profile each time, removing data and copying a data reference, a proxy provider that could not be removed, copying and pasting Chinese text, a passkey bug, number fields not saving, the jobs list's proxy display, log styling, Microsoft Edge minimising, the browser failing to start, a missing client id, finished or aborted background tasks not being cleared, and a hung runner.

**Performance**

- **Run screenshots moved out of the database** -- a web or Mini App job saves a picture of the page after every step, and those were written into the log row as base64. One measured install had a 527MB database of which 500MB was these pictures, the worst single log holding 493 of them at 14.7MB. They are now files under `run-shots/<logId>/` in the data directory with a reference in the row, resolved when the detail panel is opened, so the panel looks exactly as it did. A run also has a budget for them (about 1.5MB, a failed step's picture kept ahead of a working one) and past the second round of a long loop only a failing step keeps one, which also stops the pictures being taken at all. About five minutes after the upgrade the screenshots in existing history are moved out and the space returned: 527MB to 35MB on a real install, with all 836 logs and 18,852 step entries intact.
- **Log retention and reclaiming disk** -- a retention purge now deletes the screenshots of the runs it removes, and a daily sweep drops screenshot folders nothing points at any more and vacuums the database (under WAL that needs a truncating checkpoint too, or the pages are merely reusable and the disk never comes back). A fresh install defaults to 30 days of history; an existing one keeps whatever it had.
- **The panel loads its views on demand** -- all nine views were imported into the app shell, so everything shipped as one 1.64MB chunk that every visit downloaded before showing anything, the help page included. First-load JS is now 350KB with the libraries in a separate 141KB chunk that stays cached across upgrades, and first-load CSS is down from 210KB to 93KB. When an upgrade renames the chunks under an open page, it reloads once rather than leaving a blank view.
- **Database settings** -- WAL now runs with `synchronous = NORMAL` (the log already covers the process dying; FULL is for losing power), with a 64MB cache and memory mapping where the file system allows it. The credential and last-success lookups a scheduler refresh makes are now once per batch rather than several times per job.

**Features**

- **A way back in from a forgotten password** -- once a password has been set in the panel, login checks the stored copy and `ADMIN_PASSWORD` is ignored, so until now a forgotten password meant editing the SQLite file by hand. Setting `ADMIN_PASSWORD_RESET=1` in the environment and restarting now puts login back on `ADMIN_USERNAME` / `ADMIN_PASSWORD`, signs every session out and touches nothing else. It applies once and is remembered, so a flag nobody got round to removing does not wipe the newly set password on the next restart; removing and re-adding it arms it again. The login page gains a **Forgot password?** link that spells out the steps.
- **Telegram connections are visible and capped from Settings** -- a new Telegram Connections panel lists what is connected right now: which accounts hold a connection, its state, what is holding it (a viewer or a job), how long it has been idle, and how long each job lease has been outstanding -- one held for hours is highlighted, and that is exactly a run that hung without letting go. The cap is adjustable there too (<strong>Maximum connected accounts</strong>, default 8, up to 50), and lowering it drops the surplus straight away. Each connection is a few MB, so lowering it saves memory at the cost of reconnecting when you switch accounts, and every reconnect counts against Telegram's per-exit-IP rate limit.
- **The simultaneous run cap is now a setting** -- <strong>Maximum simultaneous runs</strong> under Job Staggering, default 2, up to 20. It was hard-coded at 2, which is the real ceiling on how much the scheduler gets through: however many runs are owed, they go two at a time. Changes apply straight away -- raising it starts the jobs already queued, lowering it lets the runs over the new cap finish rather than cutting them off. Each run can hold a browser and a Telegram connection, so raising it costs memory and CPU.
- **The spam check tells low-limited accounts apart** -- the check had two outcomes, free and limited, but SpamBot has a third reply: a stricter per-count limit drawn by the phone number, with the account still able to message non-contacts (its keyboard is just Submit a complaint / OK, and the wording is about the number, not the account). Those were all read as limited and set aside for nothing. They now read as <strong>Low limited</strong> on a purple badge, and an account confirmed clear gets a green <strong>Unlimited</strong> badge in the Extra Info column -- a free account previously showed no badge at all, which was indistinguishable from never having been checked. Accounts already marked take their new standing from the next check.
- **Account filters when creating jobs from a template** -- there was one hard-coded rule: accounts already linked to the template were dropped from the list, everything else was listed and ticked, and skipping anyone meant unticking them one at a time. The list now returns every enabled account and filters in the dialog, so a toggle costs no round trip: <strong>Exclude already linked</strong> (on by default, which is what it used to do), <strong>Exclude restricted</strong> (off by default; limited, blocked and frozen, with low limited left in), <strong>Include</strong> / <strong>Exclude keywords</strong> matching either the Bemby or the Telegram name, comma-separated, and <strong>Only accounts with a successful run of</strong> another template -- pick one, and only accounts with at least one job from it that succeeded are listed (a job since switched off or retired counts, which is what a one-time signup job becomes), so once a signup template has run, check-in jobs go only to the accounts it actually got through; a matching row carries a green <strong>Succeeded</strong> badge. The heading carries a shown/total count and each row is marked with its link and spam standing. A linked account starts unticked even when shown, so revealing them never queues a duplicate.
- **Log size and compacting** -- the log list has a <strong>Size</strong> column for what each run costs, screenshot files included, and a total in the toolbar for whatever the filters match. One row (the compress icon), a selection (the bulk bar) or all of them (the toolbar button) can be compacted, keeping however many of the most recent screenshots you ask for, where 0 drops them all; what each step did is always kept. A new <strong>Screenshots to keep per run</strong> setting applies the same trim to future runs, and left blank they are bounded by size alone.
- **Loop over a data folder** -- a new custom-job action runs its inner actions once per record in a folder, with `{v}` standing for the record's key (`{data.folder[{v}].password}`, say). Each round is independent, so a browser action opens anew and draws its own proxy. Records that already hold a field can be skipped (`prize`, for instance, so a rerun carries on where the last stopped), rounds can be capped and spaced out, and a failed round either moves on to the next record or fails the job. The Data view gains <strong>Import</strong>, which reads an export back (one folder or all, or an unencrypted full backup), merging folders of the same name and optionally overwriting keys that exist.
- **Save a link from a message as a variable** -- a new action stores a message's address as a variable for a later Open URL or page step. Besides plain links it takes Mini App buttons (the keyboard above the composer included, signed) and login buttons (the login confirmed for you).
- **Click a button from the pinned message first** -- a click-button step can tick <strong>Use pinned messages first</strong> to look among the chat's pinned messages (newest wins) before the message scope, so a pinned draw or verification prompt stays reachable however many messages follow it.
- **Mini App buttons on the reply keyboard** -- looking for a Mini App button now covers the reply keyboard above the composer (a "开始验证" button, say) as well as the inline buttons under a message, and `|` separates alternative wordings for a bot that follows the account's language. Such an app hands its result back to the bot with `sendData`, which jobs and the Messenger now relay as the official client does; an app that reports or closes itself counts as done.
- **Account avatars and Telegram IDs** -- <strong>Show Telegram avatars in the accounts table</strong> in Settings has a status check or TG name refresh read the profile photo too (on the connection already open, so no extra connect) and adds an avatar column; the Telegram user ID is shown as well. Off by default.
- **Avatar pool** -- the images the bulk profile update hands out can now be uploaded ahead of time in Settings: a zip (unpacked on the server, taking the .jpg, .png and .webp files) or single images, up to 10MB an image and 300MB or 3000 images an upload; clashing names get a counter and duplicate images are kept once.
- **The Messenger remembers the folder** -- each account remembers the folder tab it was left on, so switching accounts and coming back no longer lands on All.
- **Many new web / Mini App page steps** -- type on the keyboard (wherever the focus is), press a key (Enter / Ctrl+Enter), press and hold (also at an offset from an anchor), drag (a slider or puzzle piece, the pointer walked along an eased, slightly arced path), choose a dropdown option, go to a URL and back, scroll to an element, read text off the page, pick one element or collect every match into a list, and run a script on the page (iframes included).
- **Flow control** -- branch on the page (if / else), repeat a number of times, for each value in a list (narrowed by regex or text, capped, and remembering values already handled), and end the job early as a success or a failure; conditions can be shown or hidden.
- **Variables, notifications and AI input** -- **Set variables** settles several values at once (random placeholders such as `{word:6}` and `{randomFirstName}` included, each row able to use the ones above) for any later field to use as `{name}`; **Send a notification** goes through the notification bot mid-run; **AI writes into a field** fills an input from a hint. Random numbers take a range (`{num:1-30}`, fixed width `{num:01-30}`), and there is a date variable.
- **Email codes and two-factor** -- read a verification code or link from email; lease an address of its own from an msOauth2api pool (with `MSOAUTH2API=1`, also usable by Bulk Change Login Email) and sign the mailbox in; capture the two-factor secret on the page that turns 2FA on (otpauth URL, QR image address or printed base32) and work out its authenticator code (TOTP).
- **Passkeys** -- register a passkey on a site with a virtual security key, save it, and load it later to sign in, with no hardware.
- **Telegram page steps** -- wait for Telegram's login code (the web token my.telegram.org sends, or a phone login's digits), send a Telegram message as the account, and save an API ID / hash onto the account; together they fetch API credentials from my.telegram.org automatically.
- **Job handover** -- a signup job can hand itself to another template once it succeeds, keeping its id, so credentials it saved under `{jobId}` are what the new template reads back and the signup becomes that account's daily job.
- **Data store** -- switched on in Settings, **Data** gets its own menu entry: folders of records (a key plus JSON or a single value) that outlive a run, read in any field as `{data.folder.key}` or `{data.folder.key.field}`, with Save / Delete / Read / Take-by-position steps. Records can be sorted, filtered, added and edited (as fields or raw JSON) and exported (plain text too), and a step's output can be stored straight into it.
- **Picture captchas and AI clicks** -- the AI solves hCaptcha-style picture grids by tile number, can click several positions at once, can have its multi-button search narrowed by keyword, and an AI button can carry a custom hint.
- **Watch and drive the browser** -- follow a job's browser live over VNC (with the proxy it uses shown), or open a browser by hand from Settings with clipboard support; browser jobs can be force-stopped.
- **Browser profile management** -- view, rename, clear or keep what a profile holds, choose whether an import overwrites profiles of the same name, or run with no profile (a fresh one each time).
- **Cloudflare Turnstile inside Mini Apps**.
- **Session (card) accounts** -- bulk-import bought session accounts (through a converter service, with an optional liveness check first), pinning their device fingerprint; **Take Ownership** then rotates the 2FA password (random per account if wanted) and clears other devices, in bulk.
- **Bulk Set Privacy and Bulk Extract Messages** -- shut every privacy setting on the selected accounts as far as it goes; pull text out of one chat across accounts by keyword and regex, in a line format of your choosing, to copy, download or write into the data store.
- **More from bulk profile updates** -- a random avatar and a username (`@handle`) can be set at the same time.
- **Accounts page** -- account search and filters, phone number validation, sharing the phone number with a bot, form values remembered in this browser for next time, and handling of the duplicated-device error.
- **Messenger** -- channel DMs, polls and quizzes (results shown once voted), @-mentions of group members with no username, member search, group service messages, reply previews that jump to the original, and layer 225.
- **Group join verification** -- the AI picks the verification button (with an optional hint, for a "9 - 1 = ?" style question), a check posed as a quiz poll is answered too, and the join flow is sturdier.
- **More flexible check-in** -- match buttons by text, search several keywords, and more of the flow configurable.
- **One-time jobs** -- a job can switch itself off after a successful run, or run once on a random day within a range from today. Every job type takes run-every-X-days, and duration fields can be shown and typed in seconds.
- **Jobs list** -- job icons, filters, the proxy each job actually uses, template editing straight from the list, log-row shortcuts (Messenger, job settings, template settings) and more buttons in the log view.
- **Per-job proxy override**, and a proxy for Emby Watch jobs.
- **Bulk jobs** -- run in the background with progress, can be paused and skipped, with an adjustable gap between accounts and a maximum run time per job; more background tasks at once, and quicker bulk editing.
- **Proxies** -- VLESS subscriptions (later node subscriptions with the Xray core), a global proxy for censored networks, random proxy pools, health checks and testing, and auto refresh that no longer removes and re-adds.
- **Emby Watch** -- more servers (play-session gateways that only stream against a session included), ignore an invalid SSL certificate, and a fix for custom user agents.
- **More varied AI replies** -- each `{aiInputWithCustomHint}` answer draws a different voice, tone and structure with randomised sampling, so accounts do not send identical text (can be turned off).
- **System** -- light / dark theme; update check; system log in Settings; restart and force restart; TG notifications to one topic of a forum group; a reorganised Settings page; environment switches to leave out components you do not need.
- **Fewer Telegram flood waits** -- a flood wait no longer reconnects inside the wait (which walked a 60-second wait up to several hundred); the remaining attempts are dropped and the wait left to expire.

---

## v1.0.0

第一个 1.0 版本：小程序（Mini App）支持、网页子步骤、注册任务增强、计划列表与批量资料生成，Cloudflare 验证改用指纹修补浏览器，并完成一轮安全加固。

The first 1.0: Mini App support, page sub-steps, autoreg enhancements, the schedule list, AI-written bulk profiles, Cloudflare solving on a fingerprint-patched browser, and a security hardening pass.

### 中文

**变更**

- **在 Messenger 中打开小程序（Mini App）** -- 聊天头部与左侧机器人菜单新增打开按钮，由 Telegram 按当前账户签名后在 Bemby 内查看；机器人菜单里的小程序（贴在输入框旁的那个）也能直接打开。可在设置里切换"应用内 / 浏览器"两种打开方式。
- **小程序内嵌代理** -- 多数小程序拒绝被非 Telegram 站点内嵌，因此内嵌前会先探测；不允许时改由内置代理提供同一页面，剥掉阻止内嵌的响应头，并注入小程序运行时所需的桥接。代理页面使用一次性票据而非面板令牌，票据只对该站点有效，页面脚本读不到（HttpOnly）。设置 `WEBVIEW_PUBLIC_ORIGIN`（指向同一实例的另一个主机名）可让小程序拥有自己的源，从而正确路由自身路径。
- **按网址打开小程序（自定义任务）** -- 新增"打开小程序（网址）"动作：填 `t.me/<机器人>/<应用>` 链接由链接自身确定机器人，填普通 https 地址则由所属机器人签名；另有"打开机器人菜单小程序"动作，无需在聊天记录里翻找按钮。
- **网页子步骤** -- 小程序/网页动作内可编排子步骤：点击、填写、等待元素、滚动（元素或页面）、断言文字；支持 CSS 选择器与多语言标签候选（同一按钮在不同语言下的多种写法）。
- **自定义任务不再必须填目标机器人** -- 纯网页/小程序流程可以完全不涉及聊天。
- **模板复制** -- 模板列表一键复制为新模板（自动命名"（副本）"）。
- **注册任务：正则匹配注册码** -- 群里没有固定前缀时可用正则匹配，有捕获组时取第 1 组；也支持 `/pattern/i` 形式。前缀与正则二者填其一即可。
- **注册任务：注册码即时修正** -- 新增"移除中文字符"与"移除指定字符"两个即时处理（不需要 AI、无额外等待），发送前按群里的约定清理注册码。
- **注册任务：AI 修正注册码** -- 可选开关：发送前把注册码连同群内上下文（该消息、其前后消息、机器人提示）交给 AI，按群里的说明修正（删除干扰符号、替换字符、补全被拆分的码）；一次请求覆盖整批，AI 不可用时按原样发送。
- **注册任务：发送前等待机器人就绪** -- 可分别配置"发送注册码前"与"发送用户名前"要等待的机器人文字（如"对我发送注册码"），避免机器人尚未就绪时白白浪费一个注册码；超时仍会发送并在日志中标注。
- **注册任务：注册码通过后再点击一次按钮/链接** -- 有些机器人先校验注册码，通过后才在回复里给出真正开始注册的按钮或链接。新增开关与匹配文字（留空取第一个可点击项），在"注册码被接受"与"发送用户名"之间点击它；支持回调按钮与 `?start=` 链接（含正文中的文字链接），纯网页链接需要浏览器，请改用自定义任务的"打开网址"动作。该步骤可标记为**必需**（找不到按钮即视为此码失效，直接换下一个）或保持可选（仅记录并继续发送用户名），适配"有时才要求这一步"的机器人。点击后的回复同样按"失败包含文字"判定，因此机器人在此才说"已被使用"时会自动尝试下一个码。
- **用 ID 指定私密群组** -- 没有用户名、也没有邀请链接的私密群组，现在可以用群组 ID 指定：Messenger 的资料面板新增可复制的 ID（`-100…` 形式），任务中的群组/联系人字段都接受该 ID，由本账户的聊天列表解析（因此账户必须已在群内）。邀请链接也可在不重新加入的情况下解析。
- **批量修改资料：AI 生成** -- 批量修改 Telegram 资料时可让 AI 按要求生成（例如"中国用户，简介用中文"）：一次请求覆盖全部账户，可勾选"不生成简介"只生成名字。生成结果会自动清理成可用格式：单行、不含制表符、名字/姓氏 64 字符与简介 70 字符以内、去重、去掉重复的姓氏。
- **计划列表增强** -- 可在设置中把"计划"独立为左侧菜单项（完整列表、不再限高）；每个任务按类型显示图标与颜色（签到 / 观看 / 自定义 / 注册）；每一项可单独取消这次运行——任务保持启用，按其运行间隔顺延到下一个可运行日。
- **显示最近成功时间** -- 任务列表可切换"最近成功"列，显示相对时间（悬停显示完整时间戳）。
- **任务通知改由机器人发送** -- 在设置中填入 BotFather 的机器人 Token 与默认目标（数字 Chat ID，或频道／群组的 `@名称`），任务结束后由该机器人发送通知，不再依赖任务关联账号是否已登录——因此未关联账号的 Emby 观看任务同样能收到通知。机器人无法主动发起对话，故新增**查找会话**从机器人最近的对话中读取 Chat ID，并可**发送测试**立即验证 Token、网络可达性与目标（字段中未保存的值也会被采用，便于先试后存）。Token 仅以掩码回显，留空即保留原值，且在导出时视为敏感项（必须加密导出）。
- **原"由任务账号发送通知"已弃用** -- 未配置机器人 Token 时该方式仍然生效，但将在后续版本中移除：它需要为每条通知建立一次完整的 MTProto 连接，且仅在该账号已登录时可用。设置页在未配置 Token 时给出提示，走该路径时任务日志也会记录一条弃用告警。
- **浏览器配置文件管理** -- 设置中可清理浏览器留下的配置文件（Cookie 与指纹会按出口保留，需要重置时使用）。
- **Cloudflare 验证改用指纹修补浏览器** -- 过 CF 的整套浏览器底层已从 `puppeteer-real-browser` + Playwright 下载的普通 Chromium，替换为一个在源码层修补指纹（Canvas、WebGL、音频、字体、WebRTC、TLS、`navigator.webdriver` 等）的 Chromium，通过 Playwright 驱动。挑战检测、小程序步骤、网页步骤与代理轮换逻辑保持不变。首次启用时按需下载（约 200MB）到数据目录，升级后仍然保留；旧版本留下的浏览器（`pw-browsers`、`cf-chromium`）会在安装成功后自动清理。
- **浏览器授权密钥（设置页）** -- 新增密钥管理：不填密钥时使用较旧的免费构建；用 GitHub 账号可免费领取密钥以使用最新构建。每个免费密钥仅允许 1 个并发会话，因此可添加多个（来自不同 GitHub 账号）密钥，运行中的浏览器各占用一个，用完则该次启动回退到免费构建。密钥仅保存在本机，界面始终掩码显示，并可一键验证有效性与套餐。
- **授权构建按需下载** -- 添加授权密钥后，设置页会提示「授权构建尚未下载」，并把安装按钮切换为<strong>下载授权构建</strong>；状态行也会标明当前装的是免费构建还是授权构建。下载始终由你触发，任务运行中不会自动下载。
- **每个出口固定设备指纹** -- 浏览器指纹种子由出口（代理）推导而来，同一出口在多次运行中呈现同一台设备，与其保留的 Cookie（含 `cf_clearance`）一致，而不再每次随机。
- **虚拟显示由应用自行管理** -- headed 模式所需的 Xvfb 现由应用启动并复用（原先由 `puppeteer-real-browser` 负责）；无法启动时回退到 headless 并给出提示。
- **自动更新默认关闭** -- 浏览器的后台自动更新默认关闭，避免任务运行中突然下载约 200MB 并在数据卷中堆积旧构建；更新请使用设置页的「重新下载 / 更新浏览器」。

**安全**

- **登录验证码不再形同虚设** -- 之前验证码答案被签进发给浏览器的令牌里，而 JWT 的载荷是 base64 而非密文，解码即可读到答案；同一个验证码在 5 分钟内还能反复使用。现在答案只保存在服务端，发给客户端的只是一个不透明的 id，且一次验证即作废。
- **修改密码会使旧令牌失效** -- 会话令牌现在带有"纪元"值，修改用户名或密码会推进它，此前签发的所有令牌随即失效。设置页新增<strong>退出所有其他设备</strong>按钮。升级不会让你掉线：第一次修改凭据后才开始生效。
- **Telegram 凭据静态加密** -- 设置 `BEMBY_DATA_KEY` 后，会话字符串、每账户 API hash 与通行密钥私钥在 SQLite 中以 AES-256-GCM 加密存放；已存在的明文会在下次启动时就地加密。未设置时行为不变，但启动时会提示。**请妥善备份该密钥：丢失则相关账户需要重新登录。**
- **SSRF 防护补漏** -- 此前 `::ffff:127.0.0.1` 这类 IPv4 映射地址、`fe80::` 链路本地地址以及 `100.64.0.0/10` 等保留段可以绕过检查。现在按地址本身（而非文本形式）判断，且校验移到了连接时的名称解析上，因此"检查后改答案"的 DNS 重绑定同样被挡住。
- **面板内容安全策略** -- 之前只有 `frame-ancestors`。现在加上 `script-src 'self'`、`object-src 'none'`、`base-uri`、`form-action` 等，日志与消息里渲染的机器人内容即使转义出问题也无法执行脚本。
- **图片地址不再携带会话令牌** -- 聊天图片改用 15 分钟有效的媒体票据，会话令牌不再出现在 URL、浏览器历史与访问日志中。
- **小程序票据按可注册域限定** -- 之前取最后两段，`shop.com.au` 被读成 `com.au`，一张票据等于放行整个后缀下的所有站点。
- **代理密码不再下发** -- 设置接口返回的代理列表中密码以掩码替代，未修改则原样回存（与 API hash 同样的做法）。
- **其他** -- 用户名改为常量时间比较；验证码与凭据接口加上限流；替换式导入在既无存储密码也无 `ADMIN_PASSWORD` 时不再放行空密码；小程序页面的 `frame-ancestors` 取自配置而非请求头；升级 argon2 与 vite，两侧依赖告警清零。

**修复**

- **小程序不再显示自身的错误页** -- Telegram 返回的地址只带账户数据，主题、版本与平台是客户端该补的部分。基于 `@telegram-apps/sdk` 的小程序会校验整套启动参数，缺少主题即抛出"是否在 Telegram 之外打开"，表现为应用自己的报错页（例如 Nebula 的"Oops :("）。现在这些参数会补齐，签名地址与真实客户端一致。
- **模板分享不再带上无关字段** -- 启动命令与签到按钮存在于每个模板上（含默认值），但只有签到与注册任务会用到，分享自定义/观看模板时却一并带出，读起来像是会发送 `/start`、会去找"签到"按钮。现在按任务类型只分享真正相关的字段；导入侧不受影响。
- **Microsoft Edge 最小化后立即还原** -- vue-router 会在 `visibilitychange` 里调用 `history.replaceState` 保存滚动位置，Edge 把它当作"页面被激活"，于是窗口刚最小化就弹回。现在仅在该事件派发期间跳过这一次调用（且只在 Edge 上），后台标签页正常的跳转仍会更新地址栏。
- **任务参数问题** -- 修正自定义任务参数在若干动作间传递时的问题。
- **浏览器测试不再 504** -- 设置页的浏览器测试改为后台执行并轮询结果，长时间的验证不再被反向代理掐断。
- **代理导入导出** -- 修正带代理配置的导入导出。
- **只启动内置浏览器构建** -- 旧版方案会启动 `PUPPETEER_EXECUTABLE_PATH` 指向的浏览器，升级前配置过该变量的安装会继续使用它——那是没有任何指纹修补的普通 Chromium，看似在过验证，实则毫无作用。现在该变量完全不再读取（启动时会提示可删除），数据目录中遗留的 `pw-browsers` / `.pw-browsers` / `cf-chromium` 也会在下次安装时清理。
- **设置页显示的是真正会启动的浏览器** -- 版本号改为从构建目录读取，并新增所用二进制的完整路径。此前是运行该二进制取版本，而授权构建在没有密钥的环境下拒绝启动（密钥存在数据库而非环境变量里），于是页面仍显示被替换掉的旧版本。
- **强制重装不再清空整个缓存** -- 「重新下载 / 更新浏览器」此前会删除全部构建，导致添加密钥后免费构建被一并删除；现在只清除本次要替换的那一档。
- **授权席位不足时排队等待** -- 密钥全部占用时不再直接以无密钥方式启动（授权构建会拒绝运行），而是等待席位释放（上限为单个操作的总时长），使并发数量自动跟随密钥数量。
- **整页验证下发的 Turnstile 令牌不再当作通过** -- Cloudflare 的整页验证会自行完成自己的 Turnstile 并写入令牌，但被拒绝的出口 IP 依然停留在验证页。此前只要看到令牌就判定"已通过"，于是后续网页子步骤在一个根本没有站点内容的页面上空等到超时（例如等待登录框 120 秒），最后才报出误导性的步骤错误。现在整页验证必须真正消失才算通过；站点自己页面上的 Turnstile 组件仍以令牌为准。
- **不再把站点自己的验证组件当作阻塞** -- 许多站点会把 Turnstile 放在自家登录表单里，此时页面完全可用。此前只要页面上存在该组件就中止子步骤，导致能正常打开的登录页也无法填写。现在只有整页验证（页面上没有任何站点内容时）才会中止。
- **不再误触站点自己的按钮** -- 用于"先点一下才会出现验证组件"的验证页的按钮猜测逻辑，此前会在完整站点页面上匹配到"发送验证码"这类文字并点击，等于用空邮箱提交了表单（页面因此显示"邮箱不正确"）。现在仅在控件极少的纯验证页上才会点击。
- **网页子步骤遇到验证会立即停止** -- 子步骤开始前及等待元素期间会检查验证是否占据页面，一旦出现立即中止并说明原因，而不是耗尽各自的超时。
- **判定验证前先等页面就绪** -- 普通网页此前在 `goto` 返回的瞬间就判断有无验证，此时文档可能还是空的，验证会被漏判。现在与小程序一样先等页面就绪。
- **不再把未通过的挑战记为成功** -- 托管挑战会跳转到自己的 URL 并在校验期间短暂清空文档，此前会被误判为「已通过」，从而记录一次并未发生的签到。现在挑战仍在页面上时不认可任何成功信号，且「挑战已消失」需连续两次确认。失败时日志会写明未能通过 Cloudflare 验证。
- **并发连接同一账户会泄漏一个客户端** -- 两个请求同时唤醒同一个闲置账户时，各自建立并连接一个 `TelegramClient`，后者覆盖前者，被覆盖的连接无人可达却持续运行到进程重启。现在共享同一个连接过程。
- **小程序的重定向会被服务端吞掉** -- 站点返回的 3xx 此前在服务端跟完，浏览器地址不变，小程序路由停在被要求离开的页面上；现在按原样转交浏览器。

**清理**

- 移除无引用的导出、失效的单头像与 SSE 路由，以及 27 个未使用的翻译键；导出加密信封、HTML 转义与域名判断的重复实现合并为共用模块。

### English

**Changes**

- **Open a Mini App from Messenger** -- an open button in the chat header and in the bot's left-hand menu; Telegram signs the address for the current account and it opens inside Bemby. The Mini App a bot pins beside the composer (its menu button) opens too, which appears nowhere in the chat history. A setting switches between opening in-app and in the browser.
- **Mini App viewer proxy** -- most Mini Apps refuse to be framed by anything but Telegram, so framing is probed first; where it is refused the same page is served through a built-in proxy with the framing headers dropped and the Mini App bridge injected. The proxied page carries a single-use ticket rather than the panel's session token: it is good for that one site, and HttpOnly so the page's own scripts cannot read it. Setting `WEBVIEW_PUBLIC_ORIGIN` (another hostname pointing at the same instance) gives the app an origin of its own so its router sees its own paths.
- **Open a Mini App by address (custom jobs)** -- an **Open Mini App (URL)** action: a `t.me/<bot>/<app>` link names its own bot, and a plain https address is signed through the bot that owns it. A companion action opens the bot's menu Mini App, so neither needs a button hunted for in the chat history.
- **Page sub-steps** -- steps inside a Mini App or web action: click, fill, wait for an element, scroll (an element or the page), assert text. CSS selectors are supported, as are multi-language label alternatives for a control that is worded differently per locale.
- **A custom job no longer requires a target bot** -- a purely web/Mini App flow need not involve a chat at all.
- **Duplicate a template** -- copy any template into a new one from the list, named "(copy)".
- **Autoreg: match codes by regex** -- for groups whose codes carry no stable prefix; capture group 1 is the code where the pattern has one, and `/pattern/i` works for flags. A prefix or a regex -- one of the two is enough.
- **Autoreg: instant code fixups** -- **Strip Chinese characters** and **Strip these characters** clean a code the way the group asked, with no AI call and nothing to wait for.
- **Autoreg: fix the code with AI** -- optional: before each code is sent the model is shown it along with the group context (its own message, the messages around it, the bot's prompt) and adjusts it as the group instructed -- a decoy symbol to delete, a character to swap, a split code to join. One request covers the batch, and the captured code is sent as it stands if the AI is unavailable.
- **Autoreg: wait for the bot to be ready** -- separate optional waits for the wording that means "send me the code" and "send me the username", so a code is not spent on a bot that is not listening yet. On timeout it is sent anyway and the log says so.
- **Autoreg: click a button/link after the code is verified** -- some bots vet the code first and only then offer the button (or `?start=` link) that actually opens registration. A toggle and its own match text (blank takes the first clickable one) put that click between the code being accepted and the username being sent. Callback buttons and `?start=` links are supported, including a link written into the message text; a plain web link needs a browser, so a custom job's "Open URL" action covers that. The step can be marked **required** (no button means the code is spent, so the next one is tried) or left optional (logged, and the username is sent anyway), which is what a bot that only sometimes asks for the extra click needs. The reply after the click is matched against **Fail contains** too, so a bot that only reports "already used" at that point moves straight on to the next code.
- **Name a private group by its ID** -- a group with no username and no invite link left can now be named by ID: the Messenger Info panel shows a copyable ID (`-100…` form), and a job's group or contact field takes it, resolved from the account's own chat list (so the account must be a member). An invite link also resolves without rejoining.
- **Bulk profile: generate with AI** -- when bulk-updating Telegram profiles, the AI can write them to a requirement ("Chinese users, bios in Chinese"). One request covers every selected account, and a **Skip the bios** toggle asks for names only. What comes back is cleaned to what Telegram and the form accept: one line, no tabs, 64/64/70 character limits, no duplicates, no surname repeated into the given-name field.
- **Schedule list** -- Settings can give **Schedule** its own menu entry, showing the full list without the height cap. Each chip carries an icon and colour for its job type (check-in / watch / custom / autoreg), and each can be called off individually: the job stays enabled and moves to its next eligible day, respecting its run-every-days interval.
- **Last successful run** -- a toggleable column on the jobs list showing how long ago each job last succeeded, with the full timestamp on hover.
- **Job notifications are sent by a bot** -- set a bot token from BotFather and a default target (a numeric chat ID, or a channel's / group's `@name`) in Settings, and that bot sends when a job finishes. Notifications no longer depend on the job's account being authenticated, so an Emby Watch job with no linked account gets them too. A bot cannot start a conversation, so **Find chats** reads the chat IDs it has heard from lately, and **Send test** proves the token, the host's reachability and the target at once (an unsaved token or target in the fields is used, so either can be tried before it is committed). The token is only ever echoed back masked, blank keeps the stored one, and it counts as sensitive on export, which must then be encrypted.
- **Sending notifications from a job's account is deprecated** -- it still applies while no bot token is set, but it will be removed in a future release: it opens a full MTProto connection per notification and only works while that account is authenticated. Settings warns while no token is configured, and a run that takes that path logs a deprecation warning.
- **Browser profile housekeeping** -- clear the profiles the solver keeps per exit (cookies and fingerprint) from Settings when a reset is wanted.
- **Cloudflare solving now runs on a fingerprint-patched browser** -- the whole browser layer behind CF solving moved from `puppeteer-real-browser` plus a Playwright-downloaded stock Chromium to a Chromium whose fingerprint is patched at source (canvas, WebGL, audio, fonts, WebRTC, TLS, `navigator.webdriver`), driven through Playwright. Challenge detection, Mini App steps, page steps and proxy rotation are unchanged. It is downloaded on demand (~200MB) into the data dir so it survives an upgrade, and the browsers earlier versions left behind (`pw-browsers`, `cf-chromium`) are removed once the new one installs.
- **Browser licence keys (Settings)** -- with no key the solver runs the older free build; a free key (one per GitHub account) gets the current one. A free key allows a single concurrent session, so several keys can be stored and one is leased per running browser, with a launch falling back to the free build when every seat is taken. Keys are stored on the host, only ever shown masked, and can be checked for validity and plan from the same panel.
- **The licensed build is offered as a download** -- once a key is added, Settings says the build it unlocks has not been downloaded and the install button becomes <strong>Download the licensed build</strong>; the status line names which build is on disk. Downloads still only happen when you ask, never mid-job.
- **A stable device per exit** -- the browser fingerprint seed is derived from the exit (proxy) rather than chosen at random each launch, so an exit presents the same machine run after run, matching the cookies its profile keeps (`cf_clearance` included).
- **The app manages its own virtual display** -- the Xvfb that headed mode needs is now started and shared by the app itself (it used to come from `puppeteer-real-browser`), falling back to headless with a warning when it cannot be started.
- **Auto-update off by default** -- the browser's background update is disabled, so a job no longer triggers a surprise ~200MB download mid-run or leaves superseded builds on the data volume. Use "Re-download / update browser" in Settings instead.

**Security**

- **The login captcha was decorative** -- the answer was signed into the token handed to the browser, and a JWT payload is base64 rather than ciphertext, so decoding it gave the answer; the same challenge was also replayable for its full five minutes. The answer now stays on the server, the client gets an opaque id, and a challenge is good for one attempt.
- **Changing the password now invalidates existing tokens** -- session tokens carry an epoch, and changing the username or password advances it, retiring every token issued before it. Settings gains a **Sign out all other devices** button. Upgrading does not sign you out: the epoch only starts to bite after the first credential change.
- **Telegram credentials are encrypted at rest** -- with `BEMBY_DATA_KEY` set, session strings, per-account API hashes and passkey private keys are stored AES-256-GCM encrypted, and anything already in plain text is encrypted in place on the next start. Behaviour is unchanged without the key, but the boot log says so. **Back the key up: lose it and the affected accounts have to be authenticated again.**
- **SSRF gaps closed** -- IPv4-mapped addresses such as `::ffff:127.0.0.1`, link-local `fe80::` and reserved ranges like `100.64.0.0/10` previously passed the check. Addresses are now judged as addresses rather than as text, and the check moved onto the connection's own name resolution, so a DNS answer that changes between the check and the connection is caught too.
- **A real content security policy for the panel** -- previously `frame-ancestors` alone. Now `script-src 'self'`, `object-src 'none'`, `base-uri` and `form-action` as well, so bot-authored content rendered in the logs and the messenger cannot execute even if the escaping around it ever slips.
- **Image addresses no longer carry the session token** -- chat photos use a 15-minute media ticket, keeping a seven-day credential out of URLs, browser history and access logs.
- **Mini App tickets are scoped to the registrable domain** -- the old last-two-labels rule read `shop.com.au` as `com.au`, so one ticket authorised every site under that suffix.
- **Proxy passwords are no longer sent to the client** -- the settings response masks them and restores the stored value when it comes back unchanged, the same round trip the API hash already made.
- **Also** -- constant-time username comparison; rate limits on the captcha and credential endpoints; replace-mode import no longer accepts an empty password when neither a stored hash nor `ADMIN_PASSWORD` exists; the Mini App page's `frame-ancestors` comes from configuration rather than the request's Host header; argon2 and vite updated, leaving both dependency trees with no advisories.

**Fixes**

- **A Mini App no longer opens on its own error page** -- Telegram returns an address carrying only the account data; the theme, version and platform are the client's part to add. An app built on `@telegram-apps/sdk` validates the whole launch-parameter set and throws "opened outside Telegram?" when the theme is missing, which surfaces as the app's own error screen (Nebula's "Oops :(", in the report). Those parameters are filled in now, so a signed address matches what a real client hands over.
- **A shared template no longer carries fields it never uses** -- the start command and check-in button exist on every template, defaulted, but only check-in and autoreg jobs read them; sharing a custom or watch template brought them along, reading as though it sends `/start` and hunts for a 签到 button. Only the fields the job type actually uses are shared now; importing is unaffected.
- **Microsoft Edge restored a minimised window immediately** -- vue-router saves the scroll position with `history.replaceState` inside a `visibilitychange` handler, which Edge reads as the page being activated, so the window popped straight back up. That one call is now skipped for the duration of the event dispatch (and only on Edge), leaving genuine navigation in a background tab free to update the address bar.
- **Job parameters** -- fixed parameters not carrying correctly between several custom-job actions.
- **Browser tests no longer 504** -- the Settings browser test runs in the background and is polled for its result, so a long solve is not cut off by a reverse proxy.
- **Proxy import/export** -- fixed importing and exporting configurations that carry proxies.
- **Only the bundled browser builds are launched** -- the previous solver ran whatever `PUPPETEER_EXECUTABLE_PATH` named, and installs that were set up before the switch kept using it: a stock Chromium with none of the fingerprint patches, which looks like it is solving challenges without doing any of the work. The variable is no longer read at all (a startup line says so), and the browsers left in the data dir (`pw-browsers`, `.pw-browsers`, `cf-chromium`) are cleaned up on the next install.
- **Settings names the browser that will actually launch** -- the version is read from the build directory and the full binary path is shown. It used to come from running the binary, which the keyed build refuses to do without its licence key (the key lives in the database, not this process's environment), so the page went on naming the build it had replaced.
- **A forced reinstall no longer empties the whole cache** -- "Re-download / update browser" deleted every build, so adding a key and reinstalling took the free build with it. Only the tier being replaced is cleared now.
- **Launches queue for a licence seat** -- with every key in use a browser no longer starts keyless (which the keyed build refuses); it waits for a seat, bounded by the budget one action gets, so how many solvers run at once follows how many keys are configured.
- **A Turnstile token from a full-page interstitial no longer counts as a pass** -- Cloudflare's interstitial satisfies its own Turnstile and fills the token field in, while an exit IP it has decided against stays on the interstitial. The token alone used to be read as "solved", so the page steps then ran against a page with none of the site on it and waited out their whole timeout (two minutes for a login field, in one report) before failing with a misleading step error. The interstitial now has to actually go away; a Turnstile the site itself put on its page still passes on the token.
- **A widget the site put on its own page no longer blocks anything** -- plenty of sites place a Turnstile inside their login form, where the page around it is perfectly usable. Treating any widget on the page as blocking stopped the steps on login pages that had loaded fine. Only a full-page interstitial, where none of the site is on screen, stops them now.
- **The site's own buttons are no longer pressed** -- the guess used for verify portals that only render their widget after a click matched labels like "发送验证码" on a full site page and pressed it, submitting the login form with an empty field (which is where the "邮箱不正确" in the screenshot came from). It now only fires on a near-empty verify page, and the decision is a tested function rather than a regex buried in a page script.
- **Page steps stop as soon as a challenge owns the page** -- checked before each step and while waiting for an element, so a challenge raised mid-run ends the step with the real reason instead of running out its timeout.
- **The page is allowed to arrive before it is judged** -- a plain page used to be checked for a challenge the instant `goto` returned, when the document can still be empty and the interstitial has written nothing; it now waits for readiness the way a Mini App already did.
- **A refused challenge is no longer logged as a pass** -- a managed challenge navigates to its own URL and briefly empties the document while it verifies, which used to read as "cleared" and recorded a checkin that never happened. Nothing counts as success while the interstitial is still up, and "the challenge is gone" now has to hold across two consecutive checks. The job log says plainly when the Cloudflare challenge was not passed.
- **Connecting the same account twice at once leaked a client** -- two requests waking the same idle account each built and connected a `TelegramClient` and the second overwrote the first, leaving a live connection nothing could reach that ran until the process restarted. They now share one connection.
- **Mini App redirects were swallowed server-side** -- a 3xx from the site was followed on the server, so the browser's address never changed and the app's router stayed on the page it had been told to leave. Redirects are now relayed to the browser.

**Cleanup**

- Unreferenced exports, the dead single-avatar and SSE routes and 27 unused translation keys removed; the export encryption envelope, HTML escaping and domain matching each collapsed from duplicate copies into one shared module.

---

## v0.9.36-patch-1

### 中文

- **修复 Emby 观看导致内存耗尽（OOM）而进程被终止** -- 播放前的可用性探测只请求前 64KB，但当 Emby 服务器（或其前置反向代理）忽略 `Range` 头、以 `200` 返回整个文件时，探测代码会把整部影片读入内存。实测一个 800MB 的文件会使内存占用峰值达到约 2.5GB，在 2GB 内存的机器上进程会被系统直接终止。现改为只读取一个数据块即停止并释放连接，无论服务器如何响应都不再受文件大小影响。这也是"调度执行失败、手动执行却能成功"的原因：每次运行都会随机挑选影片，抽到大文件才会崩溃，而调度执行的次数远多于手动执行。
- **修复真实观看在服务器忽略 `Range` 时拉取整部影片** -- 现按本次时间窗口所需的字节数为上限，超出即停止；HLS 分片与未知文件大小的情形保持原有行为。
- **减少代理模式下的内存占用** -- Emby 观看此前每个请求都新建一个代理连接池，其保持连接直到超时才释放。现按代理地址复用同一个连接池。
- **修复未完成的登录会话泄漏 Telegram 连接** -- 请求验证码后若未继续完成登录（关闭页面、批量添加已跳过等），该已连接的客户端会一直驻留到进程结束。现超过 15 分钟自动销毁并释放。
- **限制同时保持的 Telegram 连接数** -- 每个已连接账户都会占用数 MB 内存；无人查看的连接在超过上限（默认 8，`TG_LIVE_CLIENT_MAX`）后按最久未使用顺序断开。正在查看的账户不会被断开。
- **限制消息页面的媒体大小** -- 内联查看媒体需要将整个文件读入内存，超过上限（默认 25MB，`TG_MEDIA_MAX_MB`）的文件不再加载。发送文件的大小上限可通过 `TG_UPLOAD_MAX_MB` 调整。
- **限制 Node 堆内存上限** -- 镜像默认设置 `--max-old-space-size=512`，适配 2GB 内存的机器；内存更大的机器可通过覆盖 `NODE_OPTIONS` 调整。
- **新增内存监控** -- 设置页面新增<strong>内存使用</strong>卡片，显示当前占用、本次启动峰值、外部内存与可用上限。占用超过上限的 75%（`MEMORY_WARN_PERCENT`）时会在日志中告警并指出当时正在运行的任务。进程被系统强制终止时无法自行留下记录，因此内存数据会定期写入数据库；下次启动会报告上次退出前的占用量以及当时运行的任务，用于判断是否为内存不足所致。

### English

- **Fixed Emby Watch exhausting memory and getting the process killed** -- the playability probe asks for only the first 64KB, but when the Emby server (or a reverse proxy in front of it) ignores the `Range` header and answers `200` with the whole file, the probe read the entire movie into memory. Measured against an 800MB file, memory peaked at roughly 2.5GB, which is fatal on a 2GB machine. It now reads a single chunk and releases the connection, so the cost no longer depends on the file size however the server responds. This is also why scheduled runs failed while manual runs succeeded: each run picks a random item, so only an unlucky draw crashed, and the scheduler draws far more often than you do by hand.
- **Fixed Real Watch pulling a whole movie when the server ignores `Range`** -- it now stops once it has the bytes this interval needs. HLS segments and unknown file sizes behave as before.
- **Reduced memory use when a proxy is configured** -- Emby Watch built a new proxy connection pool for every request and left its keep-alive sockets open until they timed out. One pool per proxy address is now reused.
- **Fixed unfinished logins leaking a Telegram connection** -- after requesting a code, a login that was never completed (tab closed, a bulk add that moved on) left its connected client in memory for the life of the process. Sessions older than 15 minutes are now destroyed.
- **Bounded the number of simultaneous Telegram connections** -- every connected account costs several MB. Connections nobody is watching are dropped least-recently-used once past the limit (default 8, `TG_LIVE_CLIENT_MAX`). An account being watched is never dropped.
- **Bounded media size in the Messenger** -- viewing media inline buffers the whole file in memory, so anything over the limit (default 25MB, `TG_MEDIA_MAX_MB`) is no longer loaded. The outgoing file size limit is configurable with `TG_UPLOAD_MAX_MB`.
- **Capped the Node heap** -- the image now sets `--max-old-space-size=512`, which suits a 2GB machine. Override `NODE_OPTIONS` on a larger host.
- **Added memory monitoring** -- Settings gained a <strong>Memory Usage</strong> card showing current, peak, external and the available limit. Passing 75% of the limit (`MEMORY_WARN_PERCENT`) logs a warning naming the job in flight. A process killed by the system cannot record its own death, so readings are written to the database periodically; the next start reports how much the previous process was holding and which job was running, which is what tells you whether it ran out of memory.

---

## v0.9.36

### 中文

**新功能**

- **真实观看（拉取实际字节）** -- Emby 观看新增<strong>真实观看</strong>开关：以真实播放速率从 Emby 服务器直连拉取实际媒体字节，使服务器看到与真实客户端一致的串流流量，而不只是进度上报。日志会显示本次<strong>已串流</strong>的数据量。注意：会消耗大量下行流量（单次可达数百 MB 至数 GB）。
- **顺序播放（续播）** -- Emby 观看新增<strong>顺序播放</strong>开关：优先从上次离开的位置继续观看（Emby「继续观看」），其次是下一集（Next Up），仍无则随机选择；当前集看完后自动播放同剧集的下一集，直到用尽播放时长。仅在实际看完整集时才标记为已看，未看完的内容会保留在「继续观看」列表中。日志详情会列出本次播放的每一集，并显示<strong>顺序播放集数</strong>与<strong>总观看时长</strong>。
- **限定媒体库** -- Emby 观看新增<strong>限定媒体库（可选）</strong>：填写媒体库名称或其序号（从 1 开始），仅从该库中挑选内容（含续播与顺序播放）。若找不到该媒体库，或库内没有可播放内容，则自动回退到整个服务器。
- **执行间隔支持范围** -- 任务与模板的<strong>每隔多少天执行</strong>可填范围（如 <code>7-15</code>）：每次排程时在范围内随机取一个天数，使执行节奏不再固定；填单个数字（如 <code>7</code>）行为不变。
- **批量修改 Telegram 资料** -- 批量操作新增<strong>批量修改资料</strong>：为所选已认证账户批量设置名字、姓氏和简介，每行对应一个账户、字段用制表符（Tab）分隔，可从表格直接粘贴，也可一键<strong>生成随机名字</strong>。作为后台批量任务运行（页面刷新不中断），账户之间按间隔依次处理并对失败账户自动重试。
- **账户列表排序** -- 账户表格的名称、手机号、状态、添加时间列支持点击排序（升序 → 降序 → 恢复手动顺序），排序状态跨刷新保留；排序或搜索状态下会停用拖拽排序，避免对筛选后的子集重排造成误解。

**修复**

- **中止 Emby 观看任务** -- 从日志中停止正在运行的 Emby 观看任务时会立即中止（包括串流与等待过程中），并如实记为已取消，而不再继续重试。
- **限定媒体库的可靠性** -- 修复部分经反向代理的 Emby 服务器上媒体库范围失效的问题：续播/下一集与随机挑选现在会按媒体库归属校验，避免选到库外内容。

### English

**Features**

- **Real Watch (stream actual bytes)** -- Emby Watch gained a <strong>Real Watch</strong> toggle: the actual media bytes are pulled from the Emby server at real playback pace (direct play), so the server sees genuine streaming traffic like a real client instead of progress reports alone. The log shows how much was <strong>Streamed</strong>. Note: this uses significant download bandwidth (hundreds of MB to GBs per run).
- **Sequence Play (resume & continue)** -- Emby Watch gained a <strong>Sequence Play</strong> toggle: it resumes from where the user left off (Emby Continue Watching), falling back to the next unwatched episode (Next Up) and then a random item; when an episode finishes it plays the next one in the show until the play duration is used up. An episode is only marked watched when it actually finishes, so a partly-watched item stays in Continue Watching. The log detail lists every episode played this run, along with <strong>Episodes played</strong> and <strong>Total watched</strong>.
- **Limit to library** -- Emby Watch gained <strong>Limit to library (optional)</strong>: enter a library name or its index (starting from 1) to pick content only from that library, including resume and Sequence Play. If the library can't be matched, or has nothing to play, it falls back to the whole server.
- **Run every (days) accepts a range** -- jobs and templates accept a range for <strong>Run every (days)</strong> (e.g. <code>7-15</code>): a random day count within the range is picked each time the job schedules, so the cadence is no longer fixed. A single number (e.g. <code>7</code>) behaves as before.
- **Bulk Rename TG Profile** -- a new bulk action that sets the first name, last name and intro of the selected authenticated accounts. One line per account with fields separated by a Tab, so columns can be pasted straight from a spreadsheet, or use <strong>Generate random names</strong> to fill them. It runs as a background batch that survives page reloads, processing accounts one at a time with the shared gap between them and retrying failures.
- **Sortable accounts table** -- click the Name, Phone, Status, or Added column header to sort (ascending → descending → back to the manual drag order); the choice is remembered across refreshes. Drag reordering is disabled while sorting or searching, since reordering a filtered subset is misleading.

**Fixes**

- **Cancelling an Emby Watch job** -- stopping a running Emby Watch job from the log list now aborts it immediately (including mid-stream and mid-wait) and reports it as cancelled instead of retrying.
- **Library scoping reliability** -- fixed library scoping on Emby servers behind a reverse proxy: resume / Next Up and random selection now verify that the chosen item really belongs to the target library, so out-of-library content is no longer picked.

---

## v0.9.35

### 中文

**新功能**

- **消息范围（Scope）—— ⚠️ 请留意，可能影响既有自定义任务** -- "等待回复""点击按钮""点击消息按钮"等动作新增<strong>消息范围</strong>设置，用于限定动作查看哪些消息。默认值 <code>0</code> 表示只处理发送命令之后的新回复（以上一条已发送消息为锚点），可避免误点发送命令之前的旧按钮。<strong>既有自定义任务若依赖点击更早消息上的按钮，升级后可能因默认范围而找不到目标</strong>——此时请将该动作的消息范围设为负值（如 <code>-1</code> 额外包含发送前最近 1 条消息，<code>-3</code> 为最近 3 条）以恢复原有行为。
- **点击多个按钮（AI 选择）** -- 自定义任务新增"点击多个按钮（AI 选择）"动作：AI 根据消息内容返回一组按钮文字（JSON 数组，避免按钮文字含逗号等分隔符时产生歧义），Bemby 按顺序依次点击，每次点击之间可配置<strong>点击间隔（毫秒）</strong>。适用于需要按顺序点选多个选项的流程（如人机验证）。留空<strong>联系人</strong>则在任务机器人的对话中操作，填写则在该联系人对话中操作。可选配<strong>成功包含文字</strong>（仅在最后一次点击后校验，因确认消息通常在整段序列完成后才出现）与<strong>失败包含文字</strong>（每次点击后校验，出现即中止）。若 AI 选择无法完整匹配可用按钮，或任一按钮在重试后仍无法点击，则整个动作失败。

### English

**Features**

- **Message scope -- ⚠️ heads-up, may affect existing custom jobs** -- **Wait for reply**, **Click button**, and **Click message button** actions gained a <strong>Message scope</strong> setting that limits which messages an action considers. The default of <code>0</code> only looks at new replies after the command was sent (anchored to the last sent message), which avoids clicking a stale button from before the command. <strong>Existing custom jobs that relied on clicking a button on an earlier message may no longer find their target after upgrading</strong> -- set that action's Message scope to a negative value (e.g. <code>-1</code> to also include the last message before the send, <code>-3</code> for the last 3) to restore the previous behaviour.
- **Click multiple buttons (AI picks)** -- a new custom-job action: the AI returns an ordered list of button texts (a JSON array, so labels containing commas or other delimiters stay unambiguous) based on the message, and Bemby clicks each in order with a configurable <strong>gap between clicks (ms)</strong>. Useful for flows that require selecting several options in sequence (e.g. a captcha). Leave <strong>Contact</strong> blank to operate in the job's bot chat, or set one to operate in that chat. Optional <strong>Success contains</strong> is checked only after the final click (the confirmation usually appears once the whole sequence is done) and <strong>Fail contains</strong> is checked after every click (aborting on the first match). The action fails if the AI selection can't be fully matched to available buttons, or if any button still can't be clicked after its retries.

---

## v0.9.34

### 中文

**新功能**

- **通行密钥（Passkey）注册、登录与验证** -- 可为账户添加通行密钥（"添加通行密钥"），整个 WebAuthn 注册流程在服务端完成，无需浏览器操作，每个账户存储一个通行密钥。已持有通行密钥的账户，登录对话框中会出现"使用通行密钥登录"：先以通行密钥登录，随后仅需输入 2FA 密码即可完成。"验证"操作用于确认 Telegram 仍接受已存储的通行密钥。另提供"批量添加通行密钥"，会自动跳过（并顺带验证）已持有 Bemby 通行密钥的账户。（实验性功能）
- **批量重命名** -- "批量重命名" 按名称格式批量重命名所选账户，`{index}` 会替换为递增序号，可配置起始序号与序号位数（补零），并提供实时预览
- **批量获取属性** -- "获取属性" 为所选已认证账户刷新 TG 信息及附加属性（名称、用户名、登录邮箱、通行密钥状态），不执行发消息许可检测
- **批量修改登录邮箱** -- "批量修改登录邮箱" 使用 `+` 标签模板为所选账户设置登录邮箱，模板支持 `{phoneNum}`、`{tgId}`、`{id}` 及随机变量（`{word:4}`、`{alpha:8}`、`{uuid}`）；因 Telegram 拒绝纯数字邮箱标签，数字会映射为字母（0=a … 9=j）。确认码通过 Gmail 应用专用密码经 IMAP 读取（仅用于本次运行，绝不存储），开始前需先"测试登录"
- **批量修改凭据** -- "批量修改凭据" 为所选账户批量设置/轮换 2FA 密码，可选同时"移除其他所有已登录设备"、"移除其他所有通行密钥（保留 Bemby 管理的）"，并可按模板将结果追加至备注
- **额外信息列** -- 账户现可存储更多元信息（登录邮箱、受限状态、通行密钥标记）；新增"显示额外信息 / 隐藏额外信息"切换与"额外信息"列，展示 Bemby 通行密钥、通行密钥、登录邮箱、受限状态等属性
- **批量添加账户（需开启）** -- "批量添加账户" 每行粘贴 `手机号----API网址`，Bemby 先批量创建账户，再逐个认证：请求验证码、从各账户的 API 网页读取验证码与 2FA 密码、按配置的间隔等待后处理下一个（仅填手机号则只创建不认证）。"选项"面板支持逐账户间隔、名称前缀与编号方案、备注模板（`{apiUrl}` 逐账户展开）、候选设备/代理/API ID Hash（逐账户随机选取，可"批量粘贴"多组 API 凭据），以及提取验证码/2FA 的自定义正则。此功能与"批量清理"均需设置环境变量 `BULK_ACCOUNT_MANAGEMENT=1` 才会显示
- **Shift 范围选择** -- 账户表格中可按住 Shift 点击，选中上次点击行与本次点击行之间的连续区间
- **精简账户视图 / 批量操作菜单** -- 账户视图重构为更少的行内按钮，批量操作统一收纳至"批量操作"菜单
- **账户间间隔** -- 各顺序批量操作共用"每个账户之间的间隔（秒）"设置（0 表示不等待），避免触发 Telegram 限流
- **备份包含通行密钥与账户属性** -- 数据导出/导入现随账户一并携带其通行密钥与附加属性；包含通行密钥私钥的备份导出时会强制加密
- **更清晰的认证错误提示** -- 认证流程改为返回具体且已本地化的错误（验证码错误、验证码已过期、操作过于频繁），不再是笼统的失败提示

**修复**

- **修复 Emby 观看自定义 User Agent 未生效** -- Emby 会话的应用名与版本此前无论选择何种 UA 都被硬编码为 `SenPlayer` / `6.1.0`，现从所选 UA 中解析客户端名称与版本，自定义 UA 预设可在 Emby 后台正确显示
- **修复回调按钮点击超时被误判为失败** -- 按钮点击回调触发 `BOT_RESPONSE_TIMEOUT` 时，即便签到实际已生效仍被判为失败。现重新拉取消息，若 `editDate` 已变化则视为机器人已处理点击，不再误报失败
- **修复无法添加通行密钥**
- **修复通行密钥登录标记判断错误** -- 登录对话框此前用了错误的标记（`hasPasskey`，包含非 Bemby 通行密钥），现改用 `hasBembyPasskey`，仅在 Bemby 确实持有私钥时才触发"通行密钥 + 2FA"自动流程
- **修复批量清理按钮文案与层级** -- 批量发消息许可检测按钮误显示为"开始清理"，现更正为"开始检测"，并修正中文文案错别字
- **修复账户视图弹窗样式** -- 提高弹窗遮罩层级，使其位于移动端头部与侧边栏之上（标题不再被遮挡）；弹窗内容过长时可滚动，底部按钮始终固定可点击

### English

**Features**

- **Passkey register, log in, and verify** -- add a passkey to an account (**Add passkey**) via a fully server-side WebAuthn registration ceremony (no browser needed), storing one passkey per account. Accounts holding a passkey get **Log in with passkey** in the auth dialog: it logs in with the passkey and then prompts only for the 2FA password. A **Verify** action confirms Telegram still accepts the stored passkey, and **Bulk Add Passkey** skips (and verifies) accounts that already hold a Bemby passkey. (Experimental)
- **Bulk rename** -- **Bulk Rename** renames selected accounts by a name format where `{index}` becomes a running number, with a configurable start index and index digits (zero-padding) and a live preview
- **Bulk fetch attributes** -- **Fetch Attributes** refreshes TG info and extra attributes (name, username, login email, passkey status) for selected authenticated accounts, without running the send-permission check
- **Bulk change login email** -- **Bulk Change Login Email** sets a login email on selected accounts using a `+`-tag template with variables (`{phoneNum}`, `{tgId}`, `{id}`, and random `{word:4}`, `{alpha:8}`, `{uuid}`); digits are mapped to letters (0=a … 9=j) because Telegram rejects numeric email tags. Codes are read from Gmail over IMAP using a Gmail app password (used only for the run, never stored), with a required **Test login** step first
- **Bulk change credential** -- **Bulk Change Credential** sets/rotates the 2FA password across selected accounts, with optional "remove all other logged-in devices" and "remove all other passkeys (keep Bemby-managed)", plus an append-to-notes-on-success template
- **Extra Info column** -- accounts now store more meta info (login email, restriction status, passkey flags); a new **Show / Hide Extra Info** toggle and **Extra Info** column surface attributes such as Bemby Passkey, Passkey, Login Email, and Restriction
- **Bulk add accounts (opt-in)** -- **Bulk Add** takes one `phone----apiUrl` per line, creating every account first and then authenticating each one sequentially: request the code, read the verification code and 2FA password back from the account's API web page, wait a configurable gap, and move on (a phone-only line creates without authenticating). The **Options** panel adds a per-account gap, a name prefix and numbering scheme, a notes template (`{apiUrl}` expands per account), candidate device/proxy/API ID-Hash pickers (chosen at random per account, with **Bulk paste** for multiple API credential pairs), and custom regexes for extracting the code / 2FA. This feature and **Bulk Clean** are hidden unless `BULK_ACCOUNT_MANAGEMENT=1` is set in the environment
- **Shift-click range selection** -- hold Shift and click in the accounts table to select the contiguous range between the last-clicked row and the shift-clicked row
- **Slimmer account view / Bulk Actions menu** -- the account view was refactored to show fewer inline buttons, with bulk operations consolidated under a **Bulk Actions** menu
- **Gap between accounts** -- a shared "Gap between accounts (seconds)" control (0 = no wait) across the sequential bulk operations avoids Telegram flood limits
- **Backups carry passkeys and account attributes** -- data export/import now carries each account's stored passkey and additional attributes inline; a backup containing a passkey private key is forced to be encrypted on export
- **Clearer auth error messages** -- the auth flow now returns specific, localised errors (invalid verification code, code expired, too many attempts) instead of a generic failure

**Fixes**

- **Fix Emby watch custom User Agent not taking effect** -- the Emby session's app name and version were hardcoded to `SenPlayer` / `6.1.0` regardless of the chosen UA. The client name and version are now parsed from the selected UA, so a custom UA preset shows correctly in the Emby dashboard
- **Fix callback button-click timeout wrongly reported as failure** -- a `BOT_RESPONSE_TIMEOUT` on a button-click callback was treated as a failure even though the check-in often still registered. The job now re-fetches the message and treats a changed `editDate` as proof the bot processed the click, so those runs are no longer reported as failed
- **Fix passkeys could not be added**
- **Fix wrong passkey login flag** -- the auth dialog gated the passkey shortcut on the wrong flag (`hasPasskey`, which includes non-Bemby passkeys); it now uses `hasBembyPasskey`, so the automatic passkey-then-2FA flow triggers only when Bemby actually holds the key
- **Fix bulk clean button label and z-index** -- the bulk send-permission check button incorrectly showed the "Start Cleaning" label; it now reads "Start Check", and a Chinese typo was corrected
- **Fix account view modal style** -- the modal overlay z-index was raised above the mobile header and sidebar (the title is no longer covered), the modal body now scrolls for tall content, and the footer buttons stay pinned to the bottom and reachable

---

## v0.9.33-patch-1

### 中文

- **修复手动执行任务报错（Issue #21）** -- 手动运行任务时，若任务以非 Error 对象拒绝，错误处理代码直接读取 `err.message` 会抛出 `TypeError: Cannot read properties of undefined (reading 'message')`，进而变成未处理的拒绝：日志记录永久卡在"运行中"，真实的失败原因也被掩盖。现所有错误处理统一先规整错误值，任务失败会正确记录为"失败"并显示真实错误信息（调度任务路径存在同样问题，一并修复）
- **修复调度器可能停止执行所有任务** -- 并发槽在写入运行日志之前就被占用，若该写入失败（数据库繁忙、锁、磁盘满等），槽位永不释放；累计到并发上限后调度器彻底卡死，重启前不再执行任何任务。现将槽位纳入 `try/finally`，确保始终释放
- **修复运行中被禁用/删除的任务仍会重新排期** -- 任务运行结束后无条件重新排期，即使它已在运行途中被禁用或删除。现仅在任务仍存在且启用时才重新排期
- **修复登录发送验证码失败时泄漏连接** -- 请求验证码时若 `sendCode` 失败（号码无效/被封、触发限流等），已连接的 Telegram 客户端无人引用且永不销毁。现失败时会销毁该客户端
- **修复导入损坏备份时请求卡死** -- 导入畸形备份文件时事务内抛错会逃逸为未处理拒绝，请求永久无响应。现返回明确的错误提示，且账号导入与模板批量创建改为事务化，中途失败会整体回滚而非留下残缺数据
- **修复编辑使用默认 API 凭据的账号会损坏其 API ID** -- 编辑此类账号（`api_id` 为空）时会把 API ID 写成 `0`。现保留原值

### English

- **Fix manual task run error (issue #21)** -- when a manually-run job rejected with a non-Error value, the error handler read `err.message` directly and threw `TypeError: Cannot read properties of undefined (reading 'message')`, which became an unhandled rejection: the log row stayed stuck in "Running" forever and the real failure cause was masked. All error handling now normalises the error value first, so a failed job is correctly recorded as "Failed" with the real message (the scheduled-run path had the same flaw and was fixed too)
- **Fix scheduler potentially halting all job execution** -- a concurrency slot was acquired before the run-log INSERT, so if that write failed (DB busy, locked, disk full) the slot was never released; once this reached the concurrency cap the scheduler deadlocked and ran no further jobs until restart. Slot handling is now inside a `try/finally` so it is always released
- **Fix disabled/deleted jobs rescheduling themselves mid-run** -- a job was re-armed unconditionally after running, even if it had been disabled or deleted while running. It now reschedules only if the job still exists and is enabled
- **Fix connection leak when requesting a login code fails** -- if `sendCode` failed while requesting a code (invalid/blocked number, flood-wait), the connected Telegram client was orphaned and never destroyed. It is now destroyed on failure
- **Fix request hanging when importing a corrupted backup** -- a throw inside the import transaction escaped as an unhandled rejection and the request never responded. It now returns a clear error, and account import and template bulk-create are transactional so a mid-way failure rolls back rather than leaving partial data
- **Fix editing an account that uses default API credentials corrupting its API ID** -- editing such an account (empty `api_id`) stored the API ID as `0`. The original value is now preserved

---

## v0.9.33

### 中文

**修复**
- **修复模板无法新建（Issue #19）** -- `job_templates` 表的 `run_every_days` 字段迁移（ALTER）被错误地排在建表（CREATE）之前，全新安装首次启动时该迁移因表尚不存在而静默失败，导致建表时缺少此字段，新建模板报错 "table job_templates has no column named run_every_days"，且需重启容器才会自愈。现将该字段直接写入建表语句，并把兼容旧库的迁移移到建表之后，首次启动即正确
- **修复任务失败后卡在"运行中"且无法清除（Issue #18）** -- 升级或重启时若正好有任务在运行，其进程随之消失，但日志记录会永久停留在"运行中"状态：停止按钮找不到对应进程而失败，归档按钮又对运行中记录隐藏，导致该记录既停不掉也删不掉。现启动时会自动将残留的"运行中"记录标记为失败；对进程已不存在的卡住记录，点击停止会将其强制标记为失败以便清理

### English

**Fixes**
- **Fix templates failing to create (issue #19)** -- the `run_every_days` column migration (ALTER) for `job_templates` ran before the table's CREATE, so on a fresh install's first boot the ALTER silently failed (no table yet) and the table was created without the column, breaking template creation with "table job_templates has no column named run_every_days" until the container was restarted. The column is now part of the CREATE statement, and the upgrade-path ALTER moved after it, so it is correct from the first boot
- **Fix tasks stuck in "Running" after a failure, with no way to clear them (issue #18)** -- if a job was running during an upgrade or restart, its process vanished but the log row stayed "Running" forever: the stop button couldn't find the process and the archive button is hidden for running rows, so the entry could neither be stopped nor removed. Leftover "Running" rows are now automatically marked failed on startup, and for a stuck row whose process no longer exists, Stop force-marks it as failed so it can be cleared

---

## v0.9.32

### 中文

**修复**
- **修复推理模型导致 AI 返回空响应（Issue #17）** -- 签到验证码识别与 AI 选择按钮此前只给了 20/50 的极小 token 上限。DeepSeek、商汤等推理模型会先输出思维链，极小的 token 上限在模型给出答案前就被思维链耗尽，导致 content 返回为空并报"AI API returned an empty response"，而调试界面因默认 token 上限较大（5000）故一切正常。现任务侧统一改用更宽裕的 token 上限，并自动剥离模型内联的 `<think>` 思维链；当 token 上限仍不足以给出答案时，改为提示 token 被截断而非笼统的空响应错误

### English

**Fixes**
- **Fix reasoning models returning an empty AI response (issue #17)** -- captcha recognition and AI button selection used a tiny 20/50 token cap. Reasoning models (DeepSeek, SenseTime, etc.) emit chain-of-thought first, exhausting that tiny budget before producing an answer, so content came back empty with "AI API returned an empty response" -- while the debug interface kept working thanks to its larger default cap (5000). The task path now uses a generous token budget and strips inline `<think>` chain-of-thought; when the budget is still exhausted before an answer, the error names token truncation instead of a generic empty response

---

## v0.9.31

### 中文

**修复**
- **彻底修复内存持续增长问题（Issue #14）** -- v0.9.30 只处理了常驻的长连接客户端，但每次定时任务运行、任务重试、发送 TG 通知、检查账号状态以及各类认证操作都会临时创建一个 Telegram 客户端，用完后仅调用了 disconnect()。GramJS 的 disconnect() 不会停止客户端内部的心跳循环：该循环会把整个客户端对象永久固定在内存中，并且每 9 秒向一个不再被消费的发送队列追加一条 ping 请求，因此即使系统完全空闲，内存也会随任务运行次数累积而平滑增长。现所有临时客户端在用完后改用 destroy() 彻底销毁并释放内存
- **修复登录成功后可能因连接清理超时而报错** -- 提交验证码或 2FA 密码成功后，若清理临时连接时 GramJS 抛出超时错误，此前会导致本已成功的登录被误报为失败；现清理错误不再影响登录结果

### English

**Fixes**
- **Fully fix continued memory growth (issue #14)** -- v0.9.30 only covered the long-lived live clients, but every scheduled job run, retry, TG notification, account status check, and auth operation creates a short-lived Telegram client that was torn down with disconnect() only. GramJS's disconnect() does not stop the client's internal keepalive loop: the loop pins the whole client object in memory forever and appends a ping request every 9 seconds to a send queue nothing drains any more, so memory grew steadily with every job run even while the system was completely idle. All short-lived clients are now torn down with destroy(), fully releasing their memory
- **Fix a successful login occasionally reported as failed** -- after a successful code or 2FA submission, a GramJS timeout thrown while cleaning up the temporary connection could fail the already-successful login; cleanup errors no longer affect the login result

---

## v0.9.30

### 中文

**消息（Messenger）**
- **补全 Telegram 官方功能** -- 拉黑/取消拉黑联系人、举报（垂类原因 + 备注）、删除聊天（可选"为对方也删除"）、删除消息（含批量、"为对方也删除"）、编辑自己发送的消息、转发消息（含批量选择目标聊天）、多选模式（批量转发/删除）、输入中提示（收发双向，聊天列表与聊天头部均显示"对方正在输入…"）
- **举报用户/机器人时同步拉黑并删除聊天** -- 此前举报仅发送举报请求；现举报用户或机器人会同时拉黑对方并删除该聊天，对话框中会提示该行为，操作完成后聊天从列表中移除
- **修复删除聊天后重新出现** -- 删除聊天后刷新对话列表，该聊天此前会因本地缓存未清理而重新出现；现删除后立即从缓存中移除
- **群组/频道搜索大幅改进** -- 此前搜索主要依赖用户名匹配，常搜不到无用户名或非拉丁文标题的群组；现同时匹配本地已加入聊天的标题/用户名，并对已退出、已归档或无用户名的聊天做全局消息内容匹配，兼顾公开聊天的全局用户名匹配，结果按相关性排序；搜索时显示"正在搜索 Telegram…"、失败时给出提示而非静默失败，多词查询搜不到时自动去掉末尾词重试
- **加入群组失败提示更友好** -- 私有群组/频道、邀请链接已失效、已是群成员等场景均有明确文案；私有群加入失败时自动弹出"输入网址"对话框，方便直接粘贴邀请链接
- **移动端聊天头部按钮优化** -- 搜索、清空缓存、小程序模式、打开网址、关闭聊天等按钮在移动端合并为单个 ⋯ 菜单，避免挤占聊天名称显示空间；新增"跳转到最新消息"悬浮按钮，滚动离底部较远时出现，并显示未读消息数角标
- **清除缓存 / 清理账号** -- 消息视图头部新增两个按钮：**清除缓存**（清空该账号本地缓存并重新从 Telegram 拉取，用于排查显示异常）；**清理账号**（退出所有群组与频道、删除所有私聊记录、移除所有联系人及自定义文件夹，自动保留"收藏夹""Telegram 官方通知"和 SpamBot）；清理账号为不可逆操作，需在确认框中勾选"已核对账号名称并了解此操作不可撤销"后才能执行，完成后显示处理结果（成功/失败数量）
- **打开非 Telegram 链接改为可选择** -- 点击站外链接时弹出选择卡片，可选"在 Bemby 中打开"或"在浏览器中打开"；在 Bemby 中打开前会先探测目标网站是否允许被嵌入 iframe，不允许时自动改走内置代理加载，并在页面上方显示"该网站禁止嵌入，已通过 Bemby 代理加载，登录及部分交互功能可能无法使用"提示；代理加载的页面运行在隔离的沙箱环境中，无法访问 Bemby 自身的登录凭据
- **修复机器人编辑消息回复漏检问题** -- 签到与自定义任务中点击按钮后，若机器人是通过编辑已有消息（而非发送新消息）来更新按钮，此前可能被漏检导致任务超时失败；现同时监听消息编辑与新消息两种更新方式，并修复发送指令与开始监听之间的极短时间窗口导致回复丢失的问题，成功/失败关键字匹配也改为综合所有收到的回复消息判断

**AI**
- **修复不同服务商提供同名模型时默认模型可能用错凭据** -- 此前默认模型仅按模型名称匹配，当两个服务商提供同名模型（如同一模型换了服务商）时，系统会任选其中一个有效凭据的服务商，可能并非用户实际选择的那个；现默认模型改为精确锁定到具体的"服务商 + 模型"记录，设置页下拉选项据此区分显示；服务商或模型被删除时会自动清理失效的默认模型指向

**账户**
- **账户列表显示所属国家及国旗** -- 账户列表手机号下方新增一行，显示根据号码国家代码解析出的国旗与国家名称（悬停查看完整名称），名称随界面语言自动切换
- **新增/编辑账户表单校验** -- 名称与手机号现为必填项；未配置全局默认 API 凭据时，API ID 与 API Hash 也为必填项；已知的后端报错信息改为可读的中/英文提示

**列表、筛选与分页**
- **账户、任务、日志、模板列表改为服务端分页与筛选** -- 支持大数据量下的分页浏览，账户与模板新增搜索框（模板搜索支持模糊匹配并按相关度排序），日志新增状态筛选（全部/成功/失败/运行中），任务筛选下拉选项覆盖全部数据而非仅当前页；分页控件移至表格上方，页码/每页数量随刷新自动恢复

### English

**Messenger**
- **Fill out official Telegram feature parity** -- block/unblock a contact, report (with a reason and optional comment), delete a chat (with an optional "also delete for them"), delete messages (single or bulk, with the same revoke option), edit your own sent messages, forward messages (single or bulk, picking a destination chat), multi-select mode for bulk forward/delete, and typing indicators in both directions ("X is typing…" shown in the dialog list and the open chat header)
- **Reporting a user/bot now also blocks and deletes the chat** -- previously report only filed the report; reporting a user or bot now blocks them and deletes the chat in the same action, with the confirmation card calling this out, and the chat disappears from the list once done
- **Fix deleted chats reappearing** -- deleting a chat and then refreshing the dialog list could bring it back because the local cache wasn't pruned; it's now removed from the cache immediately on delete
- **Much better group/channel search** -- search previously relied mostly on username matching and often missed groups without a username or with non-Latin titles; it now matches your own chats by title or username locally, plus a global content search for chats you've left, archived, or that have no username, and a global username search for public chats, all ranked by relevance; shows a "Searching Telegram…" spinner, surfaces errors instead of failing silently, and retries multi-word queries by dropping trailing words when nothing matches
- **Friendlier join-group failures** -- clear messages for private groups/channels, expired invite links, and already-being-a-member; a failed private-group join now auto-opens the "Go to URL" dialog so you can paste the invite link directly
- **Mobile chat header cleanup** -- search, clear cache, mini app mode, open URL, and close chat collapse into a single ⋯ menu on mobile so the chat name keeps its space; a new floating "jump to latest" button appears once you've scrolled away from the bottom, with an unseen-message count badge
- **Clear cache / Clean account** -- two new buttons in the Messenger header: **Clear cache** wipes the account's local cache and refetches everything from Telegram (useful when something looks stale or wrong); **Clean account** leaves every group and channel, deletes every private chat history, and removes all contacts and custom folders (Saved Messages, the official Telegram service chat, and SpamBot are always kept); it's irreversible, so it requires ticking "I checked the account names above and understand this is irreversible" before it can run, and reports how many items succeeded or failed afterwards
- **Opening non-Telegram links now asks first** -- clicking an external link shows a chooser card with "Open in Bemby" or "Open in browser"; choosing Bemby first checks whether the target site allows being embedded, and if it doesn't, loads it through a built-in proxy instead with a banner noting "This site blocks embedding, so it was loaded via the Bemby proxy — sign-ins and some interactive features may not work"; proxied pages run in an isolated sandbox that cannot reach Bemby's own login credentials
- **Fix missed bot replies delivered as message edits** -- when a bot updates its buttons by editing its existing message rather than sending a new one, check-in and custom jobs could previously miss the update and time out; both edit and new-message updates are now watched, a short gap between sending a command and starting to listen no longer drops a fast reply, and success/failure text matching now considers every reply received rather than just one message

**AI**
- **Fix the default model sometimes running against the wrong provider's credentials** -- the default model was previously matched by name only, so when two providers offered a model with the same name, the app could pick either one's credentials rather than the one you actually selected; the default is now pinned to the exact provider + model combination, shown as distinct options in Settings, and automatically cleared if that provider or model is later removed

**Accounts**
- **Show each account's country and flag** -- the phone number column in the Accounts list now shows a flag and country name resolved from the number's calling code (full name on hover), localised to the active UI language
- **Add/edit account form validation** -- name and phone number are now required; API ID and API Hash are required too unless a global default is configured; known backend errors now show a readable message instead of raw text

**Lists, filtering & pagination**
- **Accounts, Jobs, Logs, and Templates move to server-side pagination and filtering** -- these lists now page through large datasets instead of loading everything at once; Accounts and Templates gain a search box (Templates search is fuzzy-matched and relevance-ranked), Logs gains a status filter (all / success / failed / running), and the Jobs filter dropdown now covers the whole dataset rather than just the loaded page; the pagination bar moved to the top of each table, and page/size selections persist across refreshes

---

## v0.9.29-patch-1

### 中文

- **修复 AI 功能在界面中被错误禁用** -- 任务与模板编辑器中的「{aiBtn}（AI 识别）」「{aiInput}」及「输入验证码」选项在密钥已配置的情况下仍显示"未配置密钥"并被禁用；原因是 AI 密钥已迁移至「AI 服务商」，且 v0.9.29 起旧版 `ai_api_key` 设置不再返回给前端，而界面仍依据该旧设置判断密钥是否存在；现设置接口返回服务端计算的 `ai_key_configured` 标志（依次检查 AI 服务商、旧版设置及 `AI_API_KEY` 环境变量），界面据此判断
- **修复升级安装中 AI 密钥回退失效** -- 从旧版本升级时会以旧版设置的内容播种默认 AI 服务商；若密钥当时仅通过 `AI_API_KEY` 环境变量提供，播种出的服务商密钥为空，且运行时不再回退到环境变量，导致 AI 调用报"密钥未配置"；现服务商密钥为空时会正确回退到旧版设置或环境变量

### English

- **Fix AI features wrongly disabled in the UI** -- the "{aiBtn} (AI recognition)", "{aiInput}" and "enter captcha" options in the job and template editors showed "no API key" and stayed disabled even when a key was configured; the AI key moved to AI Suppliers, and since v0.9.29 the legacy `ai_api_key` setting is no longer sent to the client, yet the UI still read that legacy setting to decide whether a key exists; the settings endpoint now returns a server-computed `ai_key_configured` flag (checking AI suppliers, then the legacy setting, then the `AI_API_KEY` env var) which the UI uses instead
- **Fix AI key fallback on upgraded installs** -- upgrading seeds the default AI supplier from the legacy setting; when the key was only ever provided via the `AI_API_KEY` env var, the seeded supplier ended up with an empty key and the runtime no longer fell back to the env var, so AI calls failed with "key not configured"; an empty supplier key now correctly falls back to the legacy setting or the env var

---

## v0.9.29

### 中文

**安全**
- **修复 WebSocket 鉴权绕过（严重）** -- 消息 WebSocket 此前只校验令牌签名，未校验令牌类型，导致公开的验证码令牌（由无需登录的 /api/auth/captcha 签发，使用同一密钥）可用于连接并读取任意账号的实时 Telegram 消息流；现 WebSocket 与 HTTP 接口共用同一套会话令牌校验，并同样强制"必须修改默认密码"
- **拒绝使用默认 JWT 密钥启动（严重）** -- 应用启动时若 JWT_SECRET 为空或仍为公开的占位默认值（如 change-me-in-production）将直接退出；docker-compose 与 env.example 不再提供可用的默认密钥，请用 `openssl rand -hex 32` 生成后设置（升级须知：未设置 JWT_SECRET 的部署需补上该变量方可启动）
- **新增安全响应头与统一错误处理** -- 增加 X-Frame-Options、X-Content-Type-Options、Referrer-Policy、CSP frame-ancestors 及生产环境 HSTS；新增全局错误处理，生产环境不再向客户端泄露堆栈信息（镜像已设置 NODE_ENV=production）
- **容器以非 root 用户运行** -- 通过 su-exec 入口脚本在修正数据目录属主后降权至 node 用户，绑定挂载的现有部署无需手动调整
- **导出加密覆盖更多凭据** -- 当任务/模板配置中含 Emby 用户名或密码时，导出强制加密；账号导出在仅有 API Hash（无会话字符串）时也强制加密
- **其他加固** -- 隐藏遗留的 ai_api_key 设置，不再返回给前端；对自动抢注日志中来自机器人消息的内容进行 HTML 转义；为验证码令牌校验固定 HS256 算法

**调度与任务**
- **任务错峰调度** -- 多个任务随机到同一分钟执行会因高并发导致卡顿甚至失败（#10）；现调度器会自动错开各任务的运行时间，保证彼此至少间隔可配置的分钟数（设置 → 任务错峰，默认 2 分钟，0 表示关闭）；窗口过窄无法满足间隔时自动退化为尽量分散且不重复同一分钟
- **任务并发上限** -- 同一时刻最多并发执行 2 个任务，超出的任务自动排队依次执行，避免偶发的同时触发造成拥塞
- **修复手动运行未回退全局 TG API 凭据** -- 依赖全局默认 API 凭据的账号此前只有定时任务能正常运行，「立即运行」会因缺少凭据而失败；现手动运行与调度器行为一致，无可用凭据时返回明确错误提示（采纳自 #9）
- **API 凭据按整对解析** -- 账号凭据不完整（只填了 API ID 或只填了 Hash）时，此前可能将账号字段与全局默认值混搭导致认证失败；现凭据整对解析：账号凭据完整时用账号的，否则整体使用全局默认（采纳自 #9）
- **日志查询加固与索引** -- 日志列表接口校验 jobId 并将分页上限固定为 200；为 jobs 和 job_logs 新增数据库索引，日志量大时列表页更快；移除未使用的 miniapp 代理路由（采纳自 #9）
- **界面调整** -- 任务类型「自动注册」更名为「抢注」；设置页中「通用设置」与「Emby 观看默认值」卡片位置互换，常用设置更靠前

**构建 / 发布**
- **镜像同步发布至 GHCR** -- 发布流程在推送 Docker Hub 的同时，将同一多架构镜像（amd64/arm64）推送到 GitHub 容器仓库 `ghcr.io/liveinaus/bemby`，版本标签与频道别名（latest/beta/dev）保持一致；使用内置 `GITHUB_TOKEN` 鉴权，无需额外密钥

### English

**Security**
- **Fix WebSocket authentication bypass (critical)** -- the messenger WebSocket previously verified only the token signature, not its type, so the public captcha token (minted by the unauthenticated /api/auth/captcha with the same secret) could be used to connect and read any account's live Telegram message stream; the WebSocket now shares the same session-token validation as the HTTP API and enforces the default-password-change gate
- **Refuse to boot with a default JWT secret (critical)** -- the app now exits at startup if JWT_SECRET is empty or left at a publicly known placeholder (e.g. change-me-in-production); docker-compose and env.example no longer ship a usable default. Generate one with `openssl rand -hex 32` (upgrade note: deployments that never set JWT_SECRET must add it before the app will start)
- **Add security response headers and a non-leaking error handler** -- X-Frame-Options, X-Content-Type-Options, Referrer-Policy, a CSP frame-ancestors directive, and HSTS in production; a global error handler now hides stack traces from clients in production (the image sets NODE_ENV=production)
- **Run the container as a non-root user** -- an su-exec entrypoint fixes data-dir ownership as root then drops to the node user; existing bind-mount deployments need no manual change
- **Export encryption covers more credentials** -- exports are forced to encrypt when a job/template config embeds an Emby username or password, and the account export now forces encryption when an API hash is present even without a session string
- **Other hardening** -- the legacy ai_api_key setting is no longer returned to the client; bot-message-derived content in auto-registration logs is HTML-escaped before rendering; the captcha token verification pins the HS256 algorithm

**Scheduling & jobs**
- **Staggered job scheduling** -- jobs randomly landing on the same minute ran concurrently and often lagged or failed (#10); the scheduler now spaces jobs at least a configurable number of minutes apart (Settings → Job Staggering, default 2 minutes, 0 disables); when a window is too narrow to honour the gap it degrades gracefully, spreading jobs out without doubling up a minute
- **Job concurrency cap** -- at most 2 jobs execute simultaneously; any extras queue and run in turn, so coincidental overlaps no longer thunder the client
- **Fix manual runs not falling back to global TG API credentials** -- accounts relying on the global default credentials previously only worked on the schedule; "Run now" failed for lack of credentials. Manual runs now resolve credentials the same way the scheduler does, with a clear error when none are available (adopted from #9)
- **API credentials resolve as a pair** -- an incomplete account pair (only API ID or only Hash) could previously be mixed with global defaults, producing a mismatched pair that fails authentication; credentials now resolve atomically: the account's own pair when complete, otherwise the global pair (adopted from #9)
- **Log query hardening and indexes** -- the log list endpoint validates jobId and caps page size at 200; new database indexes on jobs and job_logs keep the log pages fast as history grows; removed the unused miniapp proxy route (adopted from #9)
- **UI tweaks** -- the auto-registration job type's Chinese label is renamed from 自动注册 to 抢注; the General Settings and Emby Watch Defaults cards on the Settings page swapped positions so the more commonly used settings appear first

**Build / release**
- **Images also published to GHCR** -- the release workflow now pushes the same multi-arch image (amd64/arm64) to the GitHub Container Registry `ghcr.io/liveinaus/bemby` alongside Docker Hub, with matching version tags and channel aliases (latest/beta/dev); it authenticates with the built-in `GITHUB_TOKEN`, so no extra secret is required

---

## v0.9.28-patch-1

### 中文

- **修复 Emby 观看任务「上报前校验可播放」误判媒体离线** -- 部分服务器以反向代理分流媒体流量，仅支持 PlaybackInfo 返回的 `DirectStreamUrl` 形式（重定向至专用流媒体主机），对通用 `/Videos/{id}/stream` 探测请求直接返回错误，导致校验误判媒体离线、任务失败；现改为与真实播放器行为一致：先调用 PlaybackInfo 并探测其返回的 `DirectStreamUrl`（或 `TranscodingUrl`），失败时再回退到原有静态流地址，磁盘离线检测能力保持不变
- **清理 DeviceId 中的空格** -- 设备名称含空格（如 `Macbook Pro`）时，部分流媒体代理在生成签名重定向地址时会因空格解析失败，导致播放请求出错；现 DeviceId 中的空白字符统一替换为连字符（显示用的设备名称保持原样）

### English

- **Fix Emby watch "verify playable" wrongly reporting media offline** -- servers that front Emby with a stream-offloading reverse proxy only route the `DirectStreamUrl` form returned by PlaybackInfo (redirecting to a dedicated stream host) and reject the generic `/Videos/{id}/stream` probe, so verification wrongly reported media as offline and the job failed; the probe now matches real player behaviour by calling PlaybackInfo and fetching the returned `DirectStreamUrl` (or `TranscodingUrl`) first, falling back to the static stream URL, with disk-offline detection unchanged
- **Sanitise whitespace in DeviceId** -- device names containing spaces (e.g. `Macbook Pro`) broke signed stream redirects on some proxies, failing playback requests; whitespace in the DeviceId is now replaced with hyphens (the display device name is unchanged)

---

## v0.9.28

### 中文

**安全**
- **默认密码强制修改** -- 使用默认密码（`changeme`）登录时，全屏弹窗强制更改密码后方可访问其他页面；JWT 携带 `requirePasswordChange` 标识，未更改前所有 API 请求均返回 403
- **TRUST_PROXY 环境变量** -- 新增 `TRUST_PROXY` 环境变量，用于配置反向代理跳数（如 `1` 表示 nginx/Caddy）；正确设置后 IP 检测与速率限制方可在代理后正常工作
- **WebSocket 鉴权优化** -- 消息客户端 WebSocket 改为首条消息发送鉴权令牌，不再通过 URL 参数传递，避免令牌出现在访问日志中

**账户**
- **TG 账户安全管理** -- 账户编辑面板新增"高级"选项卡，包含：
  - **2FA 密码管理** -- 设置、修改或移除 Telegram 账户的两步验证密码
  - **会话管理** -- 查看所有活跃登录设备（含应用名称、IP、国家、最后活跃时间），可单独终止某个会话或一键终止所有其他设备
  - **恢复邮箱管理** -- 查看（含完整邮箱地址）、设置、更改或移除 Telegram 2FA 恢复邮箱；变更操作均需输入当前 2FA 密码，设置新邮箱时提供完整的邮件确认流程（含重新发送和取消待确认）
  - **通行密钥管理** -- 查看已注册的通行密钥（Passkeys）列表（含名称、添加与最近使用时间）并可移除
- **账户备注** -- 可在账户编辑面板的基本信息选项卡中添加自由文本备注；表格中的备注列可通过"显示/隐藏备注"按钮切换显示（移动端始终隐藏）；支持在勾选多个账户后批量设置备注
- **账户备份加密** -- 导出会话文件时可设置自定义密码加密；导入时自动检测加密状态并提示输入密码；"强制重新认证"选项（推荐）可在导入时清除会话令牌，避免同一令牌被多设备共用导致 Telegram 撤销
- **更新 Telegram 个人资料** -- 在账户编辑面板的"个人资料"选项卡中直接修改该 Telegram 账户的名字、姓氏和简介
- **按名称引用账户** -- 设置中新增开关，开启后消息、任务、模板等引用账户处将以「Bemby 账户名 - TG 账号名」形式显示；账户列表新增 TG 账号列，显示 Telegram 显示名称与用户名（存储于数据库，首次访问自动获取，可手动刷新）
- **设备名称变量** -- TG 应用客户端的设备型号支持 `{name}`、`{tgName}`、`{tgUsername}`、`{id}` 以及随机 `{word:4}`、`{num:4}`、`{alpha:8}`、`{uuid}` 变量，随机值按账户固定，仅在修改模板时重新生成，使每个账户拥有唯一的设备名称

**消息客户端**
- **消息独立视图** -- 消息客户端由弹窗改为独立页面视图，空间更充裕，体验更流畅
- **发送文件与图片** -- 可在聊天中附加并发送图片和任意文件，图片支持"以文件方式发送"选项
- **静音 / 取消静音** -- 右键菜单支持静音 8 小时、1 周、永久静音和取消静音；已静音对话在列表中显示静音徽标
- **加入文件夹** -- 右键菜单可将对话添加至 Telegram 文件夹
- **编辑联系人** -- 在个人资料面板中直接修改联系人姓名（支持名和姓）
- **表情包显示** -- 贴纸消息以图片形式正确显示，不再识别为文件
- **小程序显示模式切换** -- 工具栏新增拼图图标按钮，可在"应用内打开"和"浏览器打开" Telegram 小程序之间切换
- **打开网址对话框** -- 工具栏新增地球图标按钮，支持粘贴任意 URL 或 t.me 链接，直接在消息客户端或浏览器中打开
- **简介链接化** -- 个人资料面板中的简介文本，URL 和 @用户名可点击跳转
- **修复 IME 输入误发** -- 使用中文/日文/韩文输入法时，合成中按下回车不再意外发送消息
- **修复已读状态显示** -- 已读消息正确显示双勾，未读消息显示单勾
- **机器人命令直接发送** -- 从命令菜单选择命令后立即发送，无需再次按回车
- **修复特殊字符发送** -- 含 Markdown 特殊字符（如 `__`）的消息现以纯文本发送，不再被误解析为格式标记

**任务**
- **批量运行任务** -- 在任务列表中勾选多个任务后，点击"运行 (N)"按钮可按顺序依次执行，支持自定义任务间延迟时间（默认 70 秒）
- **批量修改时间窗口** -- 勾选多个任务后可一键将其时间窗口批量修改为相同的开始/结束时间
- **按名称搜索任务** -- 任务列表新增名称搜索框，可快速筛选任务
- **归档任务** -- 任务改为"归档"而非直接删除，保留其历史日志；支持单个及批量归档
- **从日志重跑失败任务** -- 日志视图中可对失败的执行记录一键重新运行
- **新增自定义动作**
  - **加入群组 / 订阅频道** -- 支持公开用户名或私有邀请链接；订阅频道可先校验订阅状态、发送后再次验证；加入群组可选配"入群后点击验证按钮"
  - **向指定联系人发送消息 / 点击按钮** -- 可对流程中指定的机器人、群组或用户发送消息/命令，或点击其最近消息上的按钮
- **上报前校验可播放（Emby）** -- Emby 观看任务上报前先确认媒体文件可读取（磁盘在线），避免文件离线时上报虚假观看

**模板**
- **批量永久静音机器人** -- 在模板列表中勾选多个模板，点击"永久静音机器人"，将为所有关联 Telegram 账户一次性静音该机器人通知（内置速率限制保护，每次间隔 4 秒）

**设置**
- **默认 TG API 凭据** -- 在设置页面统一配置 API ID 和 API Hash，无独立凭据的账户自动使用全局默认值；API Hash 在界面中始终脱敏显示
- **AI 服务商自动切换** -- 新增开关，默认模型返回限速或其他 API 错误时，自动尝试其他已配置的服务商

**可靠性与 Bug 修复**
- **系统升级更稳健** -- 数据库迁移与升级流程增强，修复升级时账户被清空的问题，并新增完整的数据完整性测试
- **日志"加载更多"按钮消失** -- 点击一次后按钮不再消失，可持续加载更早记录
- **移动端输入框缩放** -- 修复 iOS 在点击输入框时自动放大页面的问题
- **底部导航栏** -- 修复底部导航栏在特定场景下不显示的问题
- **账户排序顺序** -- 修复拖拽排序偶发不正确的问题

### English

**Security**
- **Forced admin password change** -- logging in with the default password (`changeme`) now shows a full-screen modal requiring a password change before any other page is accessible; the JWT carries a `requirePasswordChange` claim that blocks all API calls until resolved
- **TRUST_PROXY env var** -- new `TRUST_PROXY` environment variable to configure the number of reverse proxy hops in front of the app (e.g. `1` for nginx/Caddy); required for rate limiting and IP detection to work correctly when behind a proxy
- **WebSocket auth handshake** -- the messenger WebSocket now authenticates via a first-message payload instead of a URL query parameter, keeping the token out of access logs

**Accounts**
- **Telegram account security management** -- account edit panel now has an Advanced tab with:
  - **2FA password management** -- set, change, or remove the two-factor authentication password on any Telegram account
  - **Session management** -- view all active login sessions (app name, IP, country, last active time) with per-session terminate and a one-click "terminate all others" button
  - **Recovery email management** -- view (including full address reveal), set, change, or remove the Telegram 2FA recovery email; all changes require the current 2FA password; a full confirmation code flow (with resend and cancel pending) handles new-address verification
  - **Passkey management** -- list registered WebAuthn passkeys (name, added and last-used times) and remove them
- **Account notes** -- add free-text notes per account from the Basic tab of the edit panel; the Notes column in the accounts table can be shown/hidden via a toggle button (always hidden on mobile); bulk-update notes across selected accounts at once
- **Encrypted account backup** -- account exports can be protected with a user-supplied password; imports auto-detect encryption and prompt for the key; a "Force re-auth" option (recommended) clears session tokens on import to avoid Telegram revoking a shared token
- **Update Telegram profile** -- edit the Telegram account's first name, last name, and bio directly from the Profile tab of the account edit panel
- **Refer to accounts by name** -- a new Settings toggle shows accounts as "{Bemby name} - {TG name}" across the messenger, jobs, and templates; a TG Name column shows each account's Telegram display name and username (stored in the database, auto-fetched on first visit, refreshable on demand)
- **Device name variables** -- the TG app client Device Model now supports `{name}`, `{tgName}`, `{tgUsername}`, `{id}`, and random `{word:4}`, `{num:4}`, `{alpha:8}`, `{uuid}` variables; random values stay fixed per account and only regenerate when the template changes, giving each account a unique device name

**Messenger**
- **Full-page messenger view** -- the messenger moved from a popup to a dedicated page view for more room and a smoother experience
- **Send files and images** -- attach and send images and arbitrary files in a chat; images offer a "send as file" option
- **Mute / unmute** -- context menu offers mute for 8 hours, 1 week, forever, or unmute; muted dialogs show a mute badge in the list
- **Add to folder** -- context menu option to add a chat to any Telegram folder
- **Edit contact** -- edit a contact's first and last name directly in the profile panel
- **Sticker support** -- sticker messages now display correctly as images instead of document attachments
- **Mini app display toggle** -- new puzzle-piece button in the toolbar switches between opening Telegram mini apps in-app (embedded panel) or in the browser
- **Open URL dialog** -- new globe button in the toolbar lets you paste any URL or t.me link and open it in the messenger or browser without leaving the app
- **Bio linkification** -- URLs and @mentions in profile bios are now clickable
- **Fix IME composition send** -- pressing Enter during CJK (Chinese/Japanese/Korean) IME composition no longer accidentally sends the message
- **Fix read status display** -- sent messages correctly show double-tick when read, single-tick when delivered
- **Bot command sends immediately** -- selecting a command from the autocomplete menu now sends it immediately; no need to press Enter again
- **Fix special character sending** -- messages containing Markdown special characters (e.g. `__`) are now sent as plain text and no longer misinterpreted as formatting

**Jobs**
- **Bulk run jobs** -- select multiple jobs and run them sequentially; a configurable delay between runs defaults to 70 seconds
- **Bulk change time window** -- select multiple jobs and set them all to the same start/end window in one action
- **Search jobs by name** -- a name filter box in the jobs list quickly narrows the list
- **Retire jobs** -- jobs are now retired (archived) instead of deleted, preserving their history logs; supports single and bulk retire
- **Rerun failed jobs** -- re-run a failed execution directly from the log view with one click
- **New custom actions**
  - **Join group / Subscribe to channel** -- accepts a public username or private invite link; channel subscribe can pre-check subscription status and re-verify after sending; join group optionally clicks a verification button after joining
  - **Send message / click button for a contact** -- send a message/command to, or click a button on the latest message from, a specific bot, group, or user named in the flow
- **Verify playable before reporting (Emby)** -- Emby Watch jobs confirm the media file is readable (disk online) before reporting, avoiding a fake watch when the file is offline

**Templates**
- **Bulk mute bot forever** -- select templates and mute the associated bot forever across all linked Telegram accounts in one action; built-in 4-second rate-limit protection between account calls

**Settings**
- **Default TG API credentials** -- set a global API ID and Hash in Settings; accounts without their own credentials fall back to these; the Hash is always masked in the UI
- **AI provider auto-fallback** -- new toggle that automatically tries other configured providers when the default model returns a rate-limit or other API error

**Reliability & Bug Fixes**
- **More robust system upgrade** -- hardened database migration and upgrade flow; fixed accounts being wiped on upgrade and added full data-integrity tests
- **Log "Load More" button** -- button no longer disappears after the first click; continues to appear while more records exist
- **Mobile input zoom** -- fixed iOS zooming in when tapping input fields
- **Bottom navigation bar** -- fixed the bottom nav bar not appearing in certain states
- **Account sort order** -- fixed an occasional incorrect sort order after drag-and-drop reordering

---

## v0.9.27-patch-1

### 中文

- **修复 Emby Watch 模板更新清除凭据的问题** -- 更新 Emby Watch 模板时，`syncLinkedJobs` 会将模板配置直接覆盖至关联任务，导致每个任务独立存储的 `username` 和 `password` 被清空；现已修复为按任务合并配置，模板级设置（如 `playDuration`、`markWatched`）正常同步，各任务凭据得以保留

### English

- **Fix Emby Watch template update clearing job credentials** -- updating an Emby Watch template caused `syncLinkedJobs` to overwrite each linked job's config with the raw template config, wiping the per-job `username` and `password`; fixed to merge config per-job so template-level settings (`playDuration`, `markWatched`, etc.) propagate while each job's credentials are preserved

---

## v0.9.27

### 中文

- **消息链接协议白名单** -- Telegram 消息中的 URL 在生成 `<a>` 标签前，现已校验协议白名单（仅允许 `http:`、`https:`、`tg:`）；其他协议（如 `javascript:`、`data:` 等）的链接将以纯文本渲染，不生成可点击链接，消除潜在的 XSS 风险

### English

- **URL protocol whitelist for message links** -- Telegram message URLs are now validated against a protocol whitelist (`http:`, `https:`, `tg:`) before being rendered as `<a>` tags; URLs with any other protocol (e.g. `javascript:`, `data:`) are rendered as plain text instead of clickable links, eliminating a potential XSS vector

---

## v0.9.25

### 中文

- **账号页面新增 TG 账号列** -- 账号列表新增"TG 账号"列，显示每个 Telegram 账号的显示名称和用户名；数据存储于数据库，首次访问时自动获取已认证账号的信息，可通过悬停显示的刷新按钮手动更新；移动端隐藏该列，刷新操作合并至 ⋯ 操作菜单；查看账号状态时同步更新数据库中的显示名称
- **消息客户端导航修复** -- 修复返回按钮和关闭按钮的导航问题；返回按钮现可正确跳转至历史记录中的上一个聊天；关闭 (X) 按钮无导航历史时正确取消选中当前聊天（显示空状态），移动端返回对话列表
- **滚动至顶部自动加载历史消息** -- 消息区域滚动至顶部时自动加载更早的消息，不再需要手动点击"加载更早消息"按钮；同时修复固定消息横幅遮挡该按钮的问题
- **头像加载队列优化** -- 头像改为按需逐个加载，最多 3 个并发请求；按用户 ID 缓存（跨账号共享），已缓存的头像不再重复请求

### English

- **TG Name column on Accounts page** -- a new "TG Name" column shows each account's Telegram display name and username; data is stored in the database, auto-fetched on first visit for authenticated accounts with no stored name, and refreshable on demand via a hover-revealed button; the column is hidden on mobile with a "TG Name" refresh option in the ⋯ action sheet; checking account status also updates the stored display name
- **Messenger back/close navigation fixed** -- the Back button now correctly navigates to the previous chat when history exists; the close (X) button deselects the current chat (shows empty state) when there is no navigation history, or navigates back if there is; on mobile Back still returns to the dialog list
- **Auto-load older messages on scroll** -- scrolling to the top of the messages area now automatically loads older messages, replacing the manual "Load older messages" button; also fixes the pinned message banner blocking that button
- **Avatar loading queue** -- avatars now load on demand one at a time with a maximum of 3 concurrent requests; cached by user ID and shared across all accounts so already-fetched avatars are never re-requested

---

## v0.9.24

### 中文

- **账号会话失效自动检测** -- 账号页面加载时自动检查所有已启用的认证账号；会话失效（AUTH_KEY_DUPLICATED、SESSION_REVOKED 等）时自动标记为"会话已失效"并显示重新认证按钮
- **强制重新认证** -- 编辑面板中新增"强制重新认证"按钮，可一键清除现有会话并重置认证状态，无需删除账号
- **账号拖拽排序** -- 支持在账号列表中通过拖拽手柄对账号进行排序，顺序持久化保存
- **TG 应用客户端随机模式** -- 设置页面新增"账号默认客户端"选项，可在"使用默认"和"随机选择"之间切换；随机模式下，无指定客户端的账号每次连接将从所有预设中随机挑选
- **代理徽章** -- 账号列表中使用代理的账号现显示紫色代理徽章（含代理名称）
- **认证验证码投递修复** -- 使用桌面端客户端预设（Linux、Windows、Mac）时，认证流程不再传递设备参数，避免 Telegram 将验证码路由至不存在的桌面会话；设备配置仅在会话建立后的实时连接中生效
- **内置邀请链接** -- 消息客户端中点击 `t.me/+HASH` 邀请链接时，将在应用内显示群组预览和加入确认对话框，而非跳转至浏览器

### English

- **Automatic session expiry detection** -- all enabled authenticated accounts are checked on the Accounts page load; sessions invalidated by AUTH_KEY_DUPLICATED, SESSION_REVOKED, and related errors are automatically marked as session_expired and a re-auth button is shown
- **Force re-auth** -- a Force Re-auth button in the account edit panel clears the existing session and resets auth status without deleting the account
- **Account drag-and-drop reordering** -- accounts can be reordered by dragging the grip handle; order is persisted
- **TG app client random mode** -- a new "Default client for accounts" toggle in Settings allows switching between a fixed default and random selection; in random mode, accounts with no explicit client pick one at random from all configured presets on each connection
- **Proxy badge** -- accounts using a proxy now show a purple badge with the proxy name inline in the accounts list
- **Auth code delivery fix** -- when a desktop client preset (Linux, Windows, Mac) is configured, device params are no longer passed during the auth code request phase; this prevents Telegram routing the code to a non-existent desktop session; the full device profile is applied only to the live session after authentication
- **In-app invite links** -- clicking a `t.me/+HASH` invite link in the built-in messenger now shows an in-app group preview and join confirmation dialog instead of opening in the browser

---

## v0.9.23

### 中文

- **内置 Telegram 消息客户端全面升级** -- 消息客户端现已支持表情回应、引用回复、内联图片查看、频道帖子评论/线程，以及机器人命令自动补全，并自动将已读消息标记为已读
- **表情回应** -- 将鼠标悬停在任意消息上，点击笑脸图标可选择表情；提供 👍 ❤️ 😂 😮 😢 👎 🔥 🎉 八个快捷表情；可再次点击取消已有回应；自己的回应会以高亮样式显示
- **引用回复** -- 将鼠标悬停在消息上，点击回复图标即可引用；消息框顶部显示引用预览；点击引用消息可滚动至原始消息；发送后原始引用关系在 Telegram 中完整保留
- **内联图片查看** -- 含图片的消息直接在聊天气泡中展示缩略图，无需跳转外部链接
- **频道帖子评论** -- 在带评论计数的频道消息下点击评论按钮，可在右侧面板中查看并回复评论线程
- **机器人命令自动补全** -- 与机器人对话时，输入框左侧出现 `/` 按钮，点击可展开命令列表；在输入框中输入 `/` 后也会自动弹出命令面板，每条命令附带说明；通过方向键或 Tab/Enter 选择，Escape 关闭
- **自动标记已读** -- 打开聊天窗口或收到新消息时，自动调用 Telegram API 标记消息已读，并清除对话列表中的未读角标
- **导航栏重新排序并添加图标** -- 导航菜单调整为：账户、消息、任务、模板、日志、设置、帮助；各菜单项均已添加 FontAwesome 图标

### English

- **Telegram Messenger major upgrade** -- the built-in messenger now supports emoji reactions, quoted replies, inline photo viewing, channel post comment threads, bot command autocomplete, and auto read-marking
- **Emoji reactions** -- hover any message and click the smiley icon to react; eight quick-pick emojis (👍 ❤️ 😂 😮 😢 👎 🔥 🎉) plus a full picker; tap your own reaction to remove it; your reactions are highlighted
- **Quoted replies** -- hover a message and click the reply icon to quote it; a preview strip appears above the compose box; click any reply quote to scroll to the original; the reply relationship is preserved on Telegram
- **Inline photo viewing** -- messages containing photos display the image directly inside the chat bubble
- **Channel post comments** -- click the comment count button on any channel post to open the thread panel and reply to comments
- **Bot command autocomplete** -- a `/` button appears beside the compose box when chatting with a bot; typing `/` in the input also opens the panel, showing each command with its description; navigate with arrow keys or Tab/Enter; Escape closes the panel
- **Auto read-marking** -- opening a chat or receiving a new message calls the Telegram API to mark messages as read and clears the unread badge on the dialog
- **Navigation reorder with icons** -- menu order is now: Accounts, Messages, Jobs, Templates, Logs, Settings, Help; each item has a FontAwesome icon

---

## v0.9.21

### 中文

- **代理支持扩展** -- 代理设置现已适用于所有任务类型（签到、自定义、Emby 观看）；可在模板中为任意类型设置代理，HTTP 代理用于 Emby 请求，SOCKS5 代理用于 Telegram 连接
- **修复 Emby 容器连接问题** -- 修复在 Docker 容器中 Emby 观看任务无法连接服务器的问题；无代理时恢复使用 Node.js 原生 fetch，避免 undici 在容器环境中的 TLS 兼容性问题

### English

- **Proxy support extended** -- proxy settings now apply to all job types (checkin, custom, Emby Watch); set a proxy on any template type, with HTTP proxies used for Emby requests and SOCKS5 proxies for Telegram connections
- **Fix Emby container connectivity** -- fixed Emby Watch jobs failing to reach the server when running in a Docker container; non-proxy requests now use Node.js native fetch instead of undici to avoid TLS compatibility differences in containerised environments

---

## v0.9.20

### 中文

- **批量操作** -- 任务和模板列表支持批量启用、禁用和删除；禁用和删除操作均有确认弹窗
- **禁用模板隐藏** -- 已禁用的模板不再出现在任务的模板下拉列表中；已绑定该模板的任务不受影响
- **Emby 错误信息增强** -- Emby 观看任务失败时，错误信息不再仅显示"fetch failed"，而是包含完整请求 URL 及底层原因（如 ECONNREFUSED）；HTTP 错误则显示状态码和 Emby 返回的错误正文
- **日志文本搜索** -- 日志页面新增文本搜索框，可对已加载的日志按任务名称、账号名称或消息内容进行模糊筛选；搜索状态在刷新后自动恢复

### English

- **Bulk actions** -- jobs and templates lists now support bulk enable, disable, and delete; disable and delete show confirmation modals
- **Disabled templates hidden** -- disabled templates no longer appear in the job template dropdown; jobs already linked to a disabled template are unaffected
- **Emby error enrichment** -- Emby Watch failures now show the full request URL and underlying cause (e.g. ECONNREFUSED) instead of "fetch failed"; HTTP errors include the status code and Emby's error body
- **Log text search** -- a search input in the Logs header filters loaded rows by job name, account name, or message; filter state persists across page refreshes

---

## v0.9.19

### 中文

- **模板单元测试** -- 新增模板 CRUD、模板同步至关联任务、删除级联、模板绑定与解绑、embywatch 配置锁例外以及运行时配置合并的后端单元测试

### English

- **Template unit tests** -- added backend unit tests covering template CRUD, sync to linked jobs, delete cascade, applying and removing templates, embywatch config-lock exception, and runtime config merge in the runner

---

## v0.9.18

### 中文

- **模板批量分享** — 在模板列表中勾选多行，点击页头的**分享所选 (N)** 按钮，将所有选中模板以 JSON 数组形式复制至剪贴板；导入也同时支持单个对象和数组
- **日志归档** — 点击日志行上的归档图标可软隐藏该记录（不删除数据）；归档记录默认隐藏，可通过**显示已移除**开关切换可见性；点击还原图标取消归档
- **禁用确认弹窗** — 在任务列表中点击启用状态标签禁用任务时，会弹出确认对话框；重新启用无需确认
- **下次运行面板排序** — 首页"下次运行"面板现按执行时间先后排序
- **默认时间窗口** — 新建任务的默认时间窗口调整为 10:00–22:00
- **设置页面布局优化** — 设置卡片改为自适应网格排列，减少空白浪费

### English

- **Multi-template share** — tick checkboxes on any template rows and click **Share Selected (N)** in the header to copy all selected templates as a JSON array to the clipboard; import now accepts both a single JSON object and an array
- **Log retirement** — click the archive icon on any non-running log row to soft-hide it without deleting data; archived records are hidden by default and revealed by the **Show Retired** toggle; click the restore icon to un-archive
- **Disable confirmation** — clicking the enabled badge on a job row to disable it now shows a confirmation modal; re-enabling is still immediate
- **Next-run panel sorting** — the "Next Scheduled" panel on the dashboard now sorts runs by time ascending
- **Default schedule window** — new jobs now default to a 10:00–22:00 window
- **Settings layout** — settings cards now flow in an adaptive grid, reducing wasted whitespace

---

## v0.9.17

### 中文

- **API 密钥脱敏** — AI 服务商 API 密钥在设置页面仅显示首尾各 4 位（如 `sk-a****1234`），防止密钥泄露

### English

- **API key masking** — AI supplier API keys are now masked in the Settings UI, showing only the first and last 4 characters (e.g. `sk-a****1234`) to prevent accidental key exposure
