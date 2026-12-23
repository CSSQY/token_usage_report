# Changelog

本文件记录 `cssqy.token-usage-report` 的版本变更。每版分为**主要功能**（用户可感知的新能力）与**细节**（修复、行为调整、插件 SDK / API 适配）两部分，一条一行。

## [1.11.3]

### 细节

- 适配 MaiBot 1.5 系列宿主：`_manifest.json` 的 `host_application.max_version` 由 `1.4.99` 提升到 `1.5.99`，避免在 1.5.x 上以「兼容模式」加载并提示版本不兼容；宿主最低版本仍为 `1.3.0`，SDK 范围不变。
- 已核对 1.5.0 仍注册本插件声明的全部能力（`send.text` / `send.image`、`chat.*`、`config.get`、`llm.generate`、`render.html2png`、`statistics.local.*`、`database.get` / `database.count`），`statistics.*` 的入参与 `series` / `models` / `distribution` 返回结构、Command / Tool 回调参数与 `send.*` 布尔返回值均与插件用法一致，无需代码改动。
- 无配置变更：`config_version` 保持 `1.11.0`，旧配置可直接继续使用。

## [1.11.2]

### 细节

- 适配 MaiBot 1.4 系列宿主：`_manifest.json` 的 `host_application.max_version` 由 `1.3.99` 提升到 `1.4.99`，避免在 1.4.x 上以「兼容模式」加载并提示版本不兼容；宿主最低版本仍为 `1.3.0`，SDK 范围不变。已核对 1.4 的 Command / Tool 回调参数、`statistics.local.*`、`database.get`、`send.*` 返回值与本插件用法一致，无需代码改动。
- 无配置变更：`config_version` 保持 `1.11.0`，旧配置可直接继续使用。

## [1.11.1]

### 细节

- 修复会话维度单窗口统计崩溃：`_fill_metrics` 的聚合循环此前遍历全部 6 个窗口的 `predicates`，但单窗口模式下 `windows` 只构建所选窗口，命中后续窗口时访问 `windows[key]` 抛 `KeyError`（如 `/token 今日` 报 `KeyError: 'this_week'`）。现改为只遍历本次实际构建的 `windows`；全窗口模式行为不变，`/token 今日`、`/token 群 123 本周`、`/token 最近30天` 等会话范围 + 时间窗口恢复。无配置变更。
- 文档：README 与 `requirements.txt` 说明此前写「pillow / httpx 都没有写进 `_manifest.json`」，但清单实际声明了 `pillow>=12.3.0`，排查依赖时会被误读成「插件无任何 Python 包依赖」；现改为准确描述——`_manifest.json` 只声明 `pillow>=12.3.0`（与主程序约束一致），`httpx` 不声明、由宿主提供，缺包时 LLM 转述记一条错误并回退模板文本。无行为变更。
- 文档：README「更新记录」不再内联维护版本表，改为引导读者直接查看 `CHANGELOG.md`；后续版本变更只更新本文件。无行为变更。

## [1.11.0]

### 主要功能

- 外部字体改为可选：新增 `render.use_external_fonts`（默认关闭）。关闭时只用系统字体，离线/内网也能稳定出图；开启后优先加载 `render.font_services` 中的字体服务组。
- 外部字体不可用时自动回退：两轮外部字体尝试全部失败（或未允许联网）后，自动用系统字体再渲染一次；只有系统字体也失败才回退文字报告。
- WebUI 配置页分标签页：按功能拆成「基础 / 内容与转述 / 播报与指令 / 权限 / 图片渲染 / 图表与分组 / 读取上限」7 页，避免一屏堆叠。

### 细节

- 系统字体栈补齐 `PingFang SC` / `Hiragino Sans GB` / `SimSun` / `Source Han Serif SC` 等中文字体回退。
- 渲染总预算仍为 45 秒，其中为系统字体回退预留 15 秒；系统字体回退强制不联网。
- `config_version` 递增至 `1.11.0`；`describe_render_device()` 增加 `external_fonts` 排查字段。

## [1.10.2]

### 细节

- 适配最新宿主 / 插件 SDK 的发送返回值：`ctx.send.text` / `ctx.send.image` 现在直接返回布尔值（SDK 在 `return_details=False` 时已把 `send.*` 结果解包），不再返回 `{"success": ...}`。此前 `_extract_send_outcome` 强制要求 `success` 字段，每次发送都会抛 `ValueError` 并被 `send_report` 记成发送失败——`/token` 因此回复「统计结果发送失败」，定时播报也会把全部目标计为失败。现改为直接按布尔值判断，失败时仍记一条 warning。
- 无配置变更：`config_version` 保持 `1.10.0`，旧配置可直接继续使用。

## [1.10.1]

### 细节

- 文档：把「指令词 `/token`」的等价事实写清楚 —— `/token` 与 `/tokens` 一直是**同一个指令的两个写法**（正则 `^/(?:token|tokens)`），但此前多处只写了 `/token`，容易被误读成只支持一种。现已在 `/token` 用法提示（`_USAGE_TEXT`）、`@Command` 的指令说明、配置页「启用指令」的 hint、README §3.1 / §4.7 与模块注释里统一标注「`/tokens` 等效」，README 示例表新增一行 `/tokens all 今日`。
- 无行为变更：命令正则、权限判定、发送逻辑一律未动；纯文案修正。

## [1.10.0]

### 主要功能

- **配置拆分**：把原先混在 `[report]` 里的「文本呈现」拆成两个独立分节 —— `[text_template]`（模板文本，只放 `template`）与 `[llm_rewrite]`（LLM 风格化转述：提示词、人格注入、模型来源）。改一个不影响另一个。
- **发送方式统一**：`[command]` 与 `[report]` 各新增 `send_mode`（三选一）—— `template` 按模板文本发送、`llm` 发 LLM 风格化转述、`image` 发图片报告；两者共用同一个发送实现，图片渲染失败或 LLM 调用失败都会自动回退为模板文本并记一条 error 日志。
- **自定义 LLM 服务**：`[llm_rewrite].provider` 可选 `host`（复用宿主模型组）或 `custom`（任意 [OI] Chat Completions 兼容服务）。选 `custom` 时可配置接口地址、API Key、模型名、温度、额外请求参数（JSON）、重试次数、超时时间、重试间隔；新增 `llm_client.py` 承载调用与重试。

### 细节

- 新增分节 `[text_template]`（原 `report.template`）、`[llm_rewrite]`（原 `report.llm_task_name` / `use_persona` / `persona_template` / `persona_extra` / `llm_prompt`）；`[report]` 只保留 `enabled` / `schedule_times` / `platform` / `target_groups` / `target_users` / `send_mode`。**旧值不会自动迁移，升级后需在两个新分节重新填写。**
- `[command]` 的 `use_image` 移除，改为 `send_mode`；`[report]` 的 `mode` + `send_image` 移除，改为 `send_mode`。默认值 `image`，与旧默认行为（发图片、失败回退文字）等价。
- 自定义服务调用：地址会去掉尾部 `/` 后拼 `/chat/completions`；`api_key` 留空则不发送 `Authorization` 头（便于本地免鉴权服务）；`extra_body` 与默认参数合并，同名时以 `extra_body` 为准，格式非法只记 warning 并忽略。
- 重试策略：网络异常与 5xx / `429` / `408` / `409` / `425` 会按「重试次数」与「重试间隔」重试；其余 4xx（鉴权、参数错误）直接失败不重试，避免无效请求打爆对方。每次重试记一条 warning，最终失败记一条 error 并回退模板文本。
- 响应解析兼容三种形态：`choices[0].message.content` 为字符串、为内容片段数组（多模态 / 推理模型）、旧式 `choices[0].text`。
- 新增 `llm_client.py`；`text_report.py` 移除 `build_report_text`（改为按 `send_mode` 分发），`plugin.py` 新增 `_build_delivery` 统一指令与定时播报的发送路径（移除 `_text_for_delivery`）。
- `config_version` 递增至 `1.10.0`。

## [1.9.0]

### 主要功能

- 权限拆成**两组互相独立**的配置：`[llm_tool_permission]` 管 LLM 工具 `query_token_usage`，`[command_permission]` 管 `/token` 指令；改一组不影响另一组。
- 每组都含三层：**对话流黑白名单**（`whitelist` / `blacklist`，默认 `whitelist`）→ **全局默认可查询范围 / 可查询窗口**（各用一组布尔开关，可点选）→ **每对话范围覆盖**（`scope_overrides`，格式 `聊天流类型|号码|可查询范围|可查询窗口`，例如 `群聊|123456|当前对话,全部会话|今日,本周`）。
- 新增「**可查询窗口**」维度：此前无法限制「能查哪个时间段」，现在每组都能限制到具体窗口（今日 / 本周 / 本月 / 最近 24 / 7×24 / 30×24 小时，以及「全部窗口」）。
- 新增 `permissions.py`：两组权限的解析与判定（纯函数、不依赖宿主 SDK），`plugin.py` 的两条回调各自调用。

### 细节

- 移除 `[command]` 的 `permission_mode`、`whitelist_groups`、`whitelist_users`、`blacklist_groups`、`blacklist_users`、`tool_allowed_scopes`；`[command]` 只保留 `enabled` / `notify_no_permission` / `deny_message` / `use_image`。**旧权限值不会自动迁移，升级后需在两个新分节重新填写。**
- `permission_mode` 由 `all` / `whitelist` / `blacklist` 三档收敛为 `whitelist` / `blacklist` 两档（原 `all` ≡ `blacklist` + 名单留空，能力不丢）。
- 默认值保持不变式：LLM 工具仍只放行「当前对话」（等价旧 `tool_allowed_scopes = ["current"]`），`/token` 指令四范围与七窗口默认全放行（等价旧「指令无范围限制」）。
- 用户白名单语义明确为「只绕开对话流名单」：命中白名单的用户仍受该对话的范围 / 窗口放行列表约束。
- 指令被范围 / 窗口拦下时统一回复 `deny_message`，精确原因记 `info` 日志；工具被拦下时返回失败结果并记 `info` 日志（含请求值与本对话实际放行的值）。
- 覆盖项解析对非法条目（段数不对、类型不认识、号码为空）整条跳过并记 `warning`；段内取值写错只忽略该取值并记 `warning`；重复对话后一条覆盖前一条。
- `config_version` 递增至 `1.9.0`。

## [1.8.6]

### 细节

- 修复图片报告条形图横轴标签重叠：横轴抽稀此前按「标签个数」取步长（`len(labels) // 12`），标签数在 12~23 个时整除结果恒为 1，等于不抽稀——「今日 / 本周」这类按小时聚合的单窗口报告会画出 15~23 个 `10-08 20:00` 形式的标签，间距仅约 40px 而标签本身约 55px 宽，互相重叠无法辨认。现改为按最长标签的估算像素宽度反推最多可画几个，再据此取步长，保证间距不小于标签宽度；按天/按月的图（标签本来就宽裕）密度维持不变。

## [1.8.5]

### 细节

- 修复发送结果判读：宿主的 `send.text` / `send.image` 在失败时**不抛异常**，而是返回 `{"success": False, "error": ...}`，而此前用 `bool(返回值)` 判断——失败字典同样为 True，导致失败被当成成功。现改为读 `success` 字段并记录宿主给出的失败原因。
- 修复范围：定时播报此前把发送失败计入「成功」，某个群失效后报告会**静默停止到达、日志却显示全部成功**；现正确计入失败并逐目标打印原因。`/token` 指令在什么都没发出去时也不再误报「已发送」，改为返回「统计结果发送失败」。`图片发送失败` / `文本发送失败` 两条 warning 恢复生效（此前为不可达代码）。
- 加固：发送能力返回结构不符合预期（不是带 `success` 字段的字典）时直接报错并记 warning，不用兜底掩盖契约变化。

## [1.8.4]

### 细节

- 修复单位名留空：此前 `token_unit.unit_name` 没有兜底，清空后会渲染出「1.23 万 」「35.27 万 /小时」「模型排行（按  排序）」「<h1> 消耗统计</h1>」这类残缺文案，图表图例名也会变成空串。现新增校验：值会先去除首尾空白，留空（含全空白）时回退为默认值 `Token` 并记一条 warning 日志，便于发现配置漏填。

## [1.8.3]

### 细节

- 修复单位名替换不彻底：此前只有报告标题、窗口卡片与部分文字用了 `token_unit.unit_name`，图片报告的「输入/输出 Token」「Token/时间」「缓存命中 Token」「聊天链路 Token」、图表标题（Token 趋势 / 模块 Token 占比 / 模型 Token 占比）、模型排行表头、Token 条形图的图例，以及文本报告的「模型排行（按 Token 排序）」「模块 Token 占比」「详细数据表头」、会话视图脚注、失败区块标签、工具权限提示、命令回执都写死了「Token」。现全部改为读取配置的单位名。
- 新增：`report.llm_prompt` 支持 `{unit_name}` 占位符，转述提示词里可直接引用当前单位名；默认提示词改为「用量统计数据」并提示模型照用数据里的单位名，避免 LLM 转述时又冒回「Token」。
- 文案：配置页「Token 单位」分节改名「用量单位」，图表开关的标签/说明（条形图：用量趋势、扇形图：模块/模型用量占比等）由「Token」改为「用量」，与报告标题保持一致。
- 文档：README 补充「替换范围」说明，列出单位名会覆盖的全部位置。

## [1.8.2]

### 细节

- 修复在线时长：此前取宿主的 `statistics.local.online_time_trend` 能力，它返回 `SUM(duration_minutes)`——该字段只在建记录时写死为 5、之后心跳只更新 `end_timestamp`，所以既算不准时长（每条记录恒 5 分钟），又按 `start_timestamp` 分桶，跨越窗口起点的那条记录会被整条裁掉（长跑进程在「今日」窗口因此显示 **0 秒**）。现改为直读宿主 `online_time` 明细，按每条记录的 `end - start` 与统计区间求交集累加，与宿主 WebUI 算法一致，单窗口模式也能正确算出窗口内的那一段。
- 取数：`_manifest.json` 移除已不再使用的 `statistics.local.online_time_trend` 能力声明。
- 文档：删除「在线时长明显偏低、仅供参考」的脚注与 README 说明。

## [1.8.1]

### 细节

- 修复模块归类：宿主聚合表的 `module_name` 只保留首个「.」之前的部分，`maisaka.planner` / `maisaka.replyer`（Maisaka 主聊天链路）被压成 `maisaka` 归入「记忆」、`A_Memorix.ImageEmbedding` 被归入「记忆」而非「图片」，导致「聊天链路 Token」严重低估。现在 Token / 请求次数改用**完整 request_type**（`group_by=type`）归类，带点的前缀（`maisaka.plan` / `maisaka.replyer` / `A_Memorix.ImageEmbedding`）才能命中；会话视图同步改为用完整 `request_type` 分组。
- 取数：模块花费受宿主能力限制（`model_trend` 只支持 `module_name` 过滤）仍保持 `module_name` 粒度，并在报告脚注明确标注两种粒度不同。
- 文档：报告脚注与 README 补充口径说明——「总计 = 供应商上报 `total_tokens` 之和，部分供应商把缓存 / 推理 token 也算进 total，因此可能略大于输入 + 输出（宿主 WebUI 的合计用的是输入 + 输出）」；「模块 Token 按 request_type 归类，模块花费按 module_name 归类且只覆盖前 N 个模块」。
- 配置：模块分组字段的说明文案由「模块名前缀（请求类型首个「.」之前的部分）」更正为「完整请求类型前缀」。

## [1.8.0]

### 主要功能

- 配置：默认值收紧为「安全开箱」——`command.permission_mode` 默认 `whitelist`（只有白名单内的群可用指令）、`render.anonymize` 默认 `true`（群名 / 昵称默认匿名化）。
- LLM 工具：`query_token_usage` 与 `/token` 共用同一套黑白名单判定，并新增 `command.tool_allowed_scopes`（默认仅 `current`）限制工具可查范围。

### 细节

- 权限：`query_token_usage` 的 `scope` 默认值由 `all` 改为 `current`，并删除 `stream_id` 参数声明——会话上下文完全由宿主注入，模型无法自行指定要读哪个会话。
- 权限：范围白名单未包含 `group` / `user` / `all` 时，工具直接拒绝并提示改由管理员使用 `/token`。
- 加固：会话视图新增宿主表结构守卫，取到行却读不到已知字段时明确报错（「宿主 ModelUsage 表结构与插件不兼容」），不再用 `row.get(...) or 0` 静默兜成 0。
- 文档：补充 `render.allow_network` / `font_services` 的安全说明、`render.html2png` 兼容写法对应的最低 SDK 版本，以及「会话视图依赖宿主内部表结构」的契约说明。

## [1.7.1]

### 主要功能

- 报告新增**聊天链路 Token（占 X%）** 指标：总量包含记忆抽取、embedding、图片理解等后台流水线，很多时候它们才是大头，核对「我实际用了多少」请看这一格。
- 报告补充口径脚注：窗口定义（日历零点 vs 滚动时长）与宿主聚合 15 分钟刷新延迟。

### 细节

- 取数：「模块 Token 占比」改用带时间戳的按模块序列统计，一次调用覆盖全部模块，不再受 `limits.top_modules` 截断，单窗口模式下也精确。

## [1.7.0]

### 主要功能

- 图片新增**模型调用量分布**扇形图（各模型被调用次数的占比，`chart.pie_model_requests` 可关），与模型 Token / 花费占比互补；全局与会话视图都支持。

## [1.6.4]

### 细节

- 图片：合并重复的「详细数据」与「模型用量排行」两表为**模型用量排行表**（含 # 名次），由 `render.show_details` 控制。
- 修复：占比分母此前只按显示出来的模型求和，模型数超过「显示条数」时占比虚高，现改为按全部模型合计。

## [1.6.3]

### 细节

- 缓存指标不再显示「宿主不提供」：宿主聚合表没有缓存字段，全局视图改为直接不输出缓存 KPI，文本模板里引用 `{cache_hit_rate}` / `{cache_hit_tokens}` / `{cache_miss_tokens}` 的行整行隐藏；会话视图（调用明细里有缓存字段）照常显示真实数值。

## [1.6.2]

### 细节

- 修复聊天对象匿名化不生效：此前只匿名化了「聊天消息分布扇形图」，图片里「各聊天流消息数趋势」的图例仍是真实群名 / 昵称；现在两者共用同一套展示名（分布与趋势图取数范围不同、前 N 名不一致时同样覆盖）。
- 修复多序列图截断成「其他」后丢失数值格式（花费图悬停提示显示成纯数字）的问题。

## [1.6.1]

### 细节

- 趋势图的折线改为**平滑曲线**（Catmull-Rom 转三次贝塞尔）：曲线严格经过每个数据点，柱顶 / 数据点 / 曲线三者对齐，控制点夹在绘图区内，数值突变时不会跌到 0 轴以下；两点时退化为直线。

## [1.6.0]

### 主要功能

- 趋势图新增**折线样式**：`chart.chart_style` 可选 `bar`（仅条形）/ `line`（仅折线）/ `bar_line`（默认，半透明条形叠加同色折线与数据点），五个趋势图统一生效，无需额外能力调用。

## [1.5.0]

### 主要功能

- 单窗口报告改为**采集期收敛**：`/token <时间>` 会把整份报告（窗口卡片、趋势图、模型排行、模块 / 模型占比、聊天分布、消息 / 回复 / 在线时长）都只统计该窗口，不再出现「今日」里混进一年数据。
- 取数档位由窗口跨度决定，并在取数后按时间戳裁剪；仅与窗口卡片重复的「总计」行整行丢弃。

### 细节

- 发送：图片渲染成功且为模板模式时不再重复发送同内容文字（LLM 风格化转述仍照常发送，渲染失败仍回退文字）。

## [1.4.1]

### 细节

- 修正 1.4.0 的过度隐藏：指定时间后图表恢复渲染（条形图 / 扇形图 / 模型排行仍显示），只隐藏确实属于全时段口径的单值数字（总计、消息 / 回复 / 在线时长、派生指标）与总览 / 明细表。
- 分布区块统一标注「（近 365 天）」、趋势图标注「按天 · 近 N 天」，文字版与图片版口径一致。

## [1.4.0]

### 细节

- 修复单窗口口径串味：指定时间后隐藏全时段数据（总计、模型排行、模块占比、聊天消息分布、消息 / 回复 / 在线时长、派生指标），图片同样只渲染该窗口卡片，并在末尾自动说明原因。
- 整行丢弃引用到被隐藏占位符的模板行，不再出现「本周：（次请求 /）」空壳行；模型排行与聊天消息分布去掉多余空格。

## [1.3.2]

### 细节

- 修复图片渲染全部失败：渲染超时参数改用 SDK 的 `render_timeout_ms`（旧版 SDK 的 `timeout_ms` 会自动兼容重试），不再出现 `got an unexpected keyword argument 'timeout_ms'`。
- 默认模块分组补齐宿主常见模块名（reply / response / smart_segmentation / memories / person_fact_writeback / chat_history_summarizer / dream / story / expression / jargon / behavior / embedding），减少「其他」占比。
- 默认模板去掉数字与「次请求」之间多余的空格。

## [1.3.1]

### 细节

- 修复模型别名冲突统计：多个内部模型名映射到同一显示名时合并为一项统计（次数 / Token / 费用求和、平均耗时按调用次数加权、占比图不再重复分片），全局排行与会话视图口径一致；合并时记录 info 日志。

## [1.3.0]

### 主要功能

- `/token` 指令支持**时间参数**（`/token [范围] [时间]`，顺序不限，支持 今日 / 本周 / 本月 / 最近24小时 / 最近7天 / 最近30天 及多种中英文写法）；指定时间后报告只保留该窗口并在范围描述里标注。
- LLM 工具的 `window` 参数同样支持中文写法。

## [1.2.0]

### 主要功能

- 图片模板改为**可添加**：`render.template_name` 支持自定义名称，新增 `render.custom_templates` 列表（每条 `名称|基础样式|主色[|页背景色[|卡片底色]]`），无需改代码即可派生新模板。

### 细节

- 非法条目跳过并告警；名称未命中时记 error 日志并回退 `simple`。

## [1.1.0]

### 主要功能

- 配置可视化整改：列表字段改用 `x-widget: list`（恢复「+ 添加」按钮）、全部字段补充 `hint`（字段下方直接显示说明）、文本域改用有效的 `rows` 键。
- 新增「提示无权限」开关（`command.notify_no_permission`）。

### 细节

- 移除宿主 SDK 不支持的 `x-option-*` 与 `x-textarea-rows`。

## [1.0.0]

### 主要功能

- 首版：`query_token_usage` 工具、`/token` 指令（含白 / 黑名单权限）、每日定时播报（模板 / LLM 转述）、4 套图片模板与 5 条形图 + 5 扇形图、中文单位、模型别名、渲染失败自动回退文字。
