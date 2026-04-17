---
name: genius-points-forecast
description: 预测 Genius Terminal 每日"万本积分"产出与盈亏倍率。自动从 Dune 拉取每日流水、从 CoinGecko 拉取实时币价，代入官方公式计算非稳定币/稳定币两种权重下的积分、GENIUS 数量、价值、锁仓30%/自由100%两种领取方式的盈利与倍率，输出格式化结果，并通过 Telegram bot 推送给用户（凭证从 config.json 读取）。
---

# Genius 万本积分预测 Skill

## 用途

Genius Terminal 用户按交易流水获得积分，再按积分比例获得 GENIUS 代币空投。此 skill 帮用户估算"每花 1 万美元流水"能拿到多少积分、多少 GENIUS、对应美元价值、相对成本的倍率。

## 浏览器环境（强制）

读 Dune dashboard 必须走 **chrome-devtools MCP 工具**（`mcp__chrome-devtools__navigate_page` / `evaluate_script` / `new_page` / `list_pages` 等）。

**禁止**：
- ❌ 直接 `curl http://127.0.0.1:9333/json` 拿 tab 列表
- ❌ 自己起 WebSocket / 手写 CDP 协议 / Node 脚本 connect 9333
- ❌ Playwright / Puppeteer / `pychrome` 等外部库绕开 MCP
- ❌ 任何跳过 chrome-devtools MCP 的方案

**MCP 工具没加载怎么办** — 用 `ToolSearch` 加载，不要绕开：

```
ToolSearch query="select:mcp__chrome-devtools__list_pages,mcp__chrome-devtools__navigate_page,mcp__chrome-devtools__new_page,mcp__chrome-devtools__evaluate_script"
```

加载后的工具和直接定义的工具一样可用。

**连接流程**（与 arc-daily-task 一致）：
1. 先试 `mcp__chrome-devtools__list_pages` / `new_page` — 能连上就直接用
2. 失败 → 按全局 CLAUDE.md 的浏览器规则处理（在本机是：探活 9333，不通就 `open Chrome-Debug.app`）
3. 仍不通 → 告诉用户 MCP 连不上，请检查 chrome-devtools MCP 配置或重启 Claude Code

## 关键定义

- **"万本"**：即"每 1 万美元本金/流水"的单位
- **流水**：Genius Terminal 全平台当日总交易量（USD）
- **切日时间**：**每天 UTC+8 中午 12:00** 为一个"交易日"的边界（用户明确告知，不是 UTC 0 点）
- **昨日流水**：刚结束的完整交易日流水，是**积分计算的基准**
- **今日预测**（展示用）：线性外推出的今日全天流水预估

## 核心公式

```
每万积分 = 150万 ÷ 流水(万) × 权重
每万 GENIUS 数量 = 每万积分 × 0.35
每万价值 = 每万 GENIUS × 当前币价
每万盈利 = 每万价值 − 3.5
倍率 = 每万价值 ÷ 3.5（自由领）或 每万价值×0.3 ÷ 3.5（锁仓领 30%）
```

- **成本**：固定 $3.5 / 万
- **权重**：非稳定币交易 = **1x**；稳定币交易 = **0.5x**
- **领取方式**：
  - **锁仓领30%**：立刻拿到 30% GENIUS（其余 70% 锁仓），按 30% 价值算盈利
  - **自由领100%**：立刻拿 100%（无锁仓），按全额价值算盈利

## 数据获取

### 1. 币价（CoinGecko 实时）

CoinGecko 的 GENIUS coin id 是 **`genius-3`**（symbol: GENIUS，mcap rank ~175，最可靠的那个 Genius 币）。

```js
fetch('https://api.coingecko.com/api/v3/simple/price?ids=genius-3&vs_currencies=usd&include_24hr_change=true&include_last_updated_at=true')
```

返回 `{ "genius-3": { "usd": <price>, "usd_24h_change": <pct>, "last_updated_at": <ts> } }`。

**获取方式（优先级从高到低）**：

1. **直接 `curl` / Bash**（最简单，推荐）：
   ```bash
   curl -s 'https://api.coingecko.com/api/v3/simple/price?ids=genius-3&vs_currencies=usd&include_24hr_change=true&include_last_updated_at=true'
   ```
2. **浏览器 fetch（fallback）**：若 agent 只有浏览器环境，需注意 `api.coingecko.com` 从 `dune.com` 页面 fetch 会被 CSP 拒绝。必须在**非 dune 域名**的 tab 里 evaluate（如 `geckoterminal.com`）。

### 2. Dune 流水（从 React fiber 读全量）

Dashboard URL：`https://dune.com/geniusterminal/geniusdata`

**⚠️ 必须走浏览器 DOM，不能走 Dune API**：
- 该 query (id `6546463`) 是**隐私 query**，`https://api.dune.com/api/v1/query/6546463/results` 即使带 API key 也拿不到数据（只有 query 创建者本人有 API 读权限）
- dashboard 页面匿名可看（嵌入在图表里），但公共 HTTP endpoint 都返回 404
- **唯一可行路径**：用浏览器自动化（MCP chrome-devtools）打开 dashboard 页，从渲染后的 React fiber 里读

**不要**点进 query 详情页——隐私面板点进去看不到数据。只能在 dashboard 主页的图表卡片里读。

图表组件渲染在 `<canvas>` 上，没暴露 echarts/plotly 等全局实例，**但 React fiber 的 `memoizedProps.resultWithPayload.data.rows` 里有全量数据**（payload 是 pivoted 后的最终渲染数据，全部历史日一次返回，随时间持续增长）。

获取方法：

```js
const figs = document.querySelectorAll('figure.chart-module__RVakJG__chart');
for (const fig of figs) {
  const fiberKey = Object.keys(fig).find(k => k.startsWith('__reactFiber'));
  let fiber = fig[fiberKey];
  while (fiber && !(fiber.memoizedProps && fiber.memoizedProps.resultSet)) {
    fiber = fiber.return;
  }
  if (fiber && fiber.memoizedProps.queryName === 'Daily Volume') {
    const rwp = fiber.memoizedProps.resultWithPayload;
    // rwp.data.rows = [{ day, evm_volume, sol_volume }, ...] 倒序（最新日在前）
    // rwp.completedAt = 数据快照时间（ISO）
    return rwp;
  }
}
```

**坑点**：
- `resultSet.mostRecentSuccessfulExec.data.rows` 只有 1 行（分页惰性加载，`hasMore: true`）；
- **必须用 `resultWithPayload.data.rows`** —— 这是已经 pivoted 好的完整 rows，所有历史日都在。
- Dune 按 **UTC 0 点**切日入表，不是 UTC+8 12:00。所以表里 `2026-04-17` 这行 = UTC 00:00~当前。与用户业务口径（UTC+8 12:00 切日）不一致，需要在下面做换算。
- 页面加载后需要等 2~3 秒让 React 渲染完再读 fiber。
- `completedAt` 常常滞后几十分钟到几小时 —— Dune 这个 query 不是每次打开都刷新。

### 3. 业务口径换算（UTC+8 12:00 切日）

- UTC+8 12:00 = UTC 04:00
- "业务昨日" = UTC+8 昨日12:00 ~ 今日12:00 = UTC 昨日04:00 ~ 今日04:00
- Dune 表是按 UTC 0 点切日，所以"业务昨日"跨 Dune 两行：
  - 昨日 UTC 04:00~24:00（占 Dune "昨日" 行的 20/24）
  - 今日 UTC 00:00~04:00（占 Dune "今日" 行的 4/24，但通常 Dune 今日行可能还没出）

**简化处理**：因为两者错位只有 4 小时，通常直接拿 Dune "昨日"行（UTC 完整日）作为"业务昨日"近似即可。误差几个百分点，对积分预测影响很小。

## 预测规则

**积分计算**永远用"业务昨日流水"作为基准（不用今日外推值）。

**今日预测（展示用）**：
- 今日累计 ÷ 已过小时 × 24
- **已过小时 < 12h 时，不展示今日预测行**（样本太短、外推误差极大）
- ≥ 12h 才展示

已过小时 = 当前 UTC+8 时间 − 今日 12:00（UTC+8），如当前 < 12:00 则是从昨日 12:00 起算。

**时间计算示例**：
- 当前 UTC+8 `13:26`（> 12:00）→ 今日切日起算 → 已过 **1.43h** → < 12h，不展示今日预测
- 当前 UTC+8 `23:00`（> 12:00）→ 今日切日起算 → 已过 **11h** → < 12h，不展示
- 当前 UTC+8 次日 `01:00`（次日 < 12:00）→ 从昨日 12:00 起算 → 已过 **13h** → ≥ 12h，展示
- 当前 UTC+8 次日 `10:00`（次日 < 12:00）→ 从昨日 12:00 起算 → 已过 **22h** → ≥ 12h，展示

## 计算示例

输入：币价 $0.6596，昨日流水 5373 万

**非稳定币（权重 1x）**：
- 每万积分 = 150 ÷ 5373 × 10000 × 1 = **279.2 分**
- 每万 GENIUS = 279.2 × 0.35 = **97.71 个**
- 每万价值 = 97.71 × 0.6596 = **$64.45**
- 锁仓领 30% 盈利 = 64.45 × 0.3 − 3.5 = **$15.84**，倍率 (64.45×0.3)/3.5 = **5.5x**
- 自由领 100% 盈利 = 64.45 − 3.5 = **$60.95**，倍率 64.45/3.5 = **18.4x**

**稳定币（权重 0.5x）**：所有"积分/价值/盈利"减半，倍率也减半。

## 输出格式

```
📊 Genius 今日万本积分预测
🕐 更新时间：2026-04-17 13:26 (UTC+8)

💰 币价 $0.6596（+9.37%）
📅 昨日流水 5373万（2026-04-16，积分基准）
[📈 今日预测 XX万（Dune累计X万 / 已过Xh）  ← 仅 ≥12h 才展示]

━━━━━━━━━━━━━━
🟠 非稳定币（权重 1x）
积分 279.2 | GENIUS 97.71个
价值 $64.45 | 成本 $3.50
🔒 锁仓领30%: +$15.84  (5.5x)
🎁 领取100%:  +$60.95  (18.4x)

━━━━━━━━━━━━━━
🟢 稳定币（权重 0.5x）
积分 139.6 | GENIUS 48.85个
价值 $32.23 | 成本 $3.50
🔒 锁仓领30%: +$6.17   (2.8x)
🎁 领取100%:  +$28.73  (9.2x)
```

**格式规则**：
- 用 emoji 的 `━━━━` 作软分隔，不用 ASCII 分隔线
- 标题用 emoji 前缀引导（📊 🟠 🟢 🔒 🎁）
- 数值用 `|` 在一行里组合，节省屏幕高度
- 时间格式 `YYYY-MM-DD HH:MM (UTC+8)` 精确到分

## Telegram 推送

执行完计算后，把格式化结果通过 Telegram bot 发给用户。

**配置文件**：与 SKILL.md 同目录的 `config.json`：

```json
{
  "telegram": {
    "bot_token": "<bot token>",
    "chat_id": "<chat id>"
  }
}
```

- `config.json` 含敏感凭证，已在仓库根 `.gitignore` 中（`**/config.json`），不要提交
- 模板见同目录的 `config.example.json`
- 不要硬编码 token / chat_id 到脚本或 SKILL.md 里
- 不存在 / 字段缺失时：跳过推送，在最终回复里告诉用户"未发送（缺 config.json）"，但仍把预测结果显示给用户

**发送方法**（Bash + curl + `--data-urlencode` 保证特殊字符正确转义）：

```bash
TOKEN=$(python3 -c 'import json; print(json.load(open("<skill_dir>/config.json"))["telegram"]["bot_token"])')
CHAT=$(python3 -c 'import json; print(json.load(open("<skill_dir>/config.json"))["telegram"]["chat_id"])')
curl -s -X POST "https://api.telegram.org/bot${TOKEN}/sendMessage" \
  --data-urlencode "chat_id=${CHAT}" \
  --data-urlencode "text=<完整格式化结果>"
```

返回 JSON 含 `"ok":true` + `message_id` = 成功；`"ok":false` = 失败，把 `description` 字段告诉用户。

## 完整执行流程（给其他 AI）

1. **确认能控制的 Chrome 调试环境**（按你 agent 的 Chrome 启动约定，通常是某个带 `--remote-debugging-port` 的实例）。
2. **打开（或切到已开的）`https://dune.com/geniusterminal/geniusdata`** tab。
3. **等页面加载完**（2~3s）后通过 MCP `evaluate_script` 读取 React fiber 拿 `Daily Volume` 图表的 `resultWithPayload.data.rows`。
4. **拿币价**:优先 `curl` CoinGecko API；若只有浏览器环境，切到非 dune 域名的 tab fetch。
5. **计算时间口径**：拿当前 UTC+8 时间，减去今日 12:00（若当前 < 12:00 则用昨日 12:00），得到"已过小时数"。
6. **取昨日流水**：Dune 表里"业务昨日"那行的 `evm_volume + sol_volume`（单位 USD），除以 10000 换成"万"。
7. **代入公式计算**两种权重、两种领取方式的积分/GENIUS/价值/盈利/倍率。
8. **外推今日预测**：若 Dune 今日行存在且已过 ≥12h，则 `今日累计 ÷ 已过h × 24`；否则不展示。
9. **按输出格式**拼装结果，**先在对话里展示给用户**。
10. **推送 Telegram**：按上面"Telegram 推送"章节读 `config.json`，把同样的结果发出去。配置缺失就跳过，并告诉用户原因。

## 常见错误

- ❌ 用 `mostRecentSuccessfulExec.data.rows`（只有 1 行）
- ✅ 用 `resultWithPayload.data.rows`（全量 rows）
- ❌ 假设 Dune 按 UTC+8 12:00 切日
- ✅ Dune 按 UTC 0 点切日，业务按 UTC+8 12:00 切日，有 4h 错位
- ❌ 今日刚切完日就用方案 B 外推（样本太短，结果会爆 100x 倍率）
- ✅ 已过时间 < 12h 直接不展示今日预测
- ❌ 把 CoinGecko 当币价唯一源调用却从 dune.com 页面 fetch
- ✅ 切到非 dune 域名 tab 再 fetch（CSP 限制）
- ❌ 用 `genius-ai` / `genius-2` / `genius-yield` 等其他同名 coin
- ✅ CoinGecko 的正确 coin id 是 `genius-3`
