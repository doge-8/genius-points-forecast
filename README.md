# Genius 万本积分预测

给 [Genius Terminal](https://dune.com/geniusterminal/geniusdata) 用户估算每花 1 万美元流水能拿多少积分、多少 GENIUS 代币、对应多少美元盈利。基于 Dune 实时流水 + CoinGecko 实时币价自动计算。

## 能做什么

- 自动拉取昨日 Genius 全平台流水（EVM + Solana）
- 自动拉取 GENIUS 实时币价（CoinGecko）
- 按官方公式计算：
  - **非稳定币**（权重 1x）/ **稳定币**（权重 0.5x）两种场景
  - **锁仓领 30%** / **自由领 100%** 两种领取方式
  - 积分、GENIUS 数量、美元价值、盈利、倍率
- 输出一键贴 Telegram 的格式化结果
- 若今日已过 ≥12h 还会外推出今日全天预测流水

## 示例输出

```
📊 Genius 今日万本积分预测
🕐 更新时间：2026-04-17 13:26 (UTC+8)

💰 币价 $0.6596（+9.37%）
📅 昨日流水 5373万（2026-04-16，积分基准）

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

## 怎么用（Claude Code 用户）

1. 把本仓库（或本目录）放到 Claude Code 能读到的位置
2. 安装并启动 `chrome-devtools` MCP，连到你的调试 Chrome
3. 在 Claude Code 里直接说"帮我预测今天的 Genius 万本积分"
4. Claude 会自动读 [SKILL.md](SKILL.md) 并执行整个流程

**输入**：自然语言请求（"Genius 万本预测"、"跑一下今日积分"等皆可）
**输出**：一段可直接复制到 Telegram 的格式化文本（见上方示例）

## 前置依赖

- 支持 MCP 的 AI 客户端（Claude Code / Claude Desktop / 任何能跑 chrome-devtools MCP 的）
- 能被 AI 控制的 Chrome（无需登录 dune.com，dashboard 匿名可看）

**Chrome 的启动方式不强制**，用任何你的 agent 能连上的就行。常见选项：
- 独立调试 profile（推荐，不干扰日常浏览）
- 默认 profile + `--autoConnect`（需要手动点允许弹窗）
- 任何已经开着调试端口的 Chrome 实例

## 为什么必须用浏览器？

Genius Terminal 的 Dune query 是**隐私 query**，Dune 公共 API 即使带 key 也返回不了数据。唯一可行的路径是通过浏览器打开 dashboard 页面（匿名可看），从渲染后的 React fiber 里读取。技术细节见 [SKILL.md](SKILL.md)。

## 核心公式

```
每万积分 = 150万 ÷ 流水(万) × 权重
每万 GENIUS = 每万积分 × 0.35
每万价值 = 每万 GENIUS × 币价
每万盈利 = 每万价值 − 3.5
```

- 权重：非稳定币 1x、稳定币 0.5x
- 成本：固定 $3.5 / 万
- 锁仓 30% / 自由 100% 按价值比例折算盈利

## 注意事项

- 币价实时但可能有几秒到几十秒延迟
- Dune 数据快照本身可能滞后几十分钟到几小时
- 今日流水预测 < 12h 不展示（样本太短，外推误差极大）
- Dune 按 UTC 0 点切日，业务按 UTC+8 12:00 切日，两者有 4h 错位（影响通常 <5%）

## 文件

- [SKILL.md](SKILL.md) —— 给 AI 看的执行指令（数据源、公式、流程、坑点）
- [README.md](README.md) —— 本文件，给人看的介绍
