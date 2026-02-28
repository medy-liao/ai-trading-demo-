# Financial Agent Marketplace — V0 设计原型

> Hubble Terminal 的前端设计原型（纯静态 Demo），用于产品设计参考和 UI 对标。
> **本项目无后端集成**，所有数据为硬编码 Mock 或 localStorage 持久化。

---

## 项目定位

这是 Hubble Terminal 产品的 **V0 原型**，目的是：
1. 验证产品交互设计（页面流程、信息架构）
2. 作为 `packages/client` 改造的 **设计参考**（非代码复用）
3. 竞品对标和老板评审用的 Demo

**注意**：实际开发在 `packages/client`（React Router v7），不在本项目上迭代。

---

## 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| 框架 | Next.js (App Router) | 16.0.10 |
| UI 库 | React | 19.2.0 |
| 组件库 | Shadcn/UI + Radix UI | 30+ 组件 |
| 样式 | Tailwind CSS | 4.1.9 |
| 图表 | Recharts + Chart.js | 2.15.4 / 4.5.1 |
| 表单 | react-hook-form + Zod | 7.60.0 / 3.25.76 |
| 图标 | Lucide React | 0.454.0 |
| 主题 | next-themes (暗色主题) | 0.4.6 |
| 国际化 | 自建 LanguageContext | 6 语言 |
| 钱包 | 自建 WalletContext (Mock) | — |

---

## 目录结构

```
financial-agent-marketplace/
├── app/                              # Next.js App Router 页面
│   ├── layout.tsx                    # 根布局（Providers 注入）
│   ├── page.tsx                      # 首页（Hero + 功能介绍）
│   ├── marketplace/page.tsx          # RA Marketplace（浏览/筛选 Research Agent）
│   ├── my-agents/page.tsx            # My Agents（管理 Trading + Research Agent）
│   ├── leaderboard/page.tsx          # 排行榜（RA 排名 + Trading Agent 排名）
│   ├── create-research-agent/page.tsx # 创建 Research Agent（2 步向导）
│   ├── create-trading-agent/page.tsx  # 创建 Trading Agent（2 步向导）
│   ├── research/[id]/page.tsx        # RA 详情页（性能/历史/调用记录）
│   ├── trading-terminal/[id]/page.tsx # 交易终端（持仓/订单/决策流水线）
│   └── mobile/trading/[id]/page.tsx  # 移动端交易终端（底部导航 tab）
├── components/
│   ├── theme-provider.tsx            # 暗色主题 Provider
│   └── ui/                           # Shadcn/UI 组件库（30+ 基础组件）
├── lib/
│   ├── language-context.tsx          # 多语言 Context（en/zh/ja/ko/es/fr）
│   ├── wallet-context.tsx            # 钱包连接 Context（Mock 模拟）
│   └── utils.ts                      # cn() Tailwind 类名合并
├── hooks/
│   ├── use-mobile.ts                 # 响应式断点 Hook
│   └── use-toast.ts                  # Toast 通知 Hook
├── types/
│   └── decision.ts                   # 决策相关 TypeScript 类型
├── styles/
│   └── globals.css                   # 全局样式 + 主题变量
└── public/images/                    # Logo 资源
```

---

## 页面清单与功能描述

### `/` — 首页（Landing）
- Hero 区域：标语 + CTA（Marketplace / My Agents）
- Research Agent 介绍区：链上可验证、X402 微支付、数据引擎
- Trading Agent 介绍区：A2A 协作、多交易所、实时决策
- 基础设施展示：ERC-8004、X402、BNB Greenfield、Coinbase Wallet、Eigen Clouds
- 底部 CTA：创建 Trading Agent / 创建 Research Agent

### `/marketplace` — Research Agent Marketplace
- 6 个硬编码 RA 卡片 + localStorage 中用户创建的公开 RA
- 筛选器：Type（技术/情绪/链上）、Timeframe、LLM Provider、最低 Accuracy、最低 Calls、排序
- 卡片信息：名称、描述、创建者地址、类型、时间周期、LLM、准确率、调用数、收入、价格（USDC）
- 点击进入 `/research/[id]` 详情页

### `/my-agents` — My Agents 管理
- **Trading / Research** 两个大 Tab 切换
- Trading Agents Tab：
  - 子 Tab：My Trading Agents / Copy Trades / Following
  - 卡片：名称、交易所、P&L、Total Value、Cycle、状态（Live/Paused）
  - 操作：三点菜单（启停/编辑/删除/复制/查看）
- Research Agents Tab：
  - 子 Tab：My Research Agents / Subscribed
  - 卡片：名称、类型、时间周期、LLM、准确率、调用数、收入
  - 操作：发布/取消发布 + 三点菜单

### `/leaderboard` — 排行榜
- **Research Agents Tab**：排名 1-5，显示准确率/调用数/收入，前 3 名有奖牌
- **Trading Agents Tab**：排名 1-5，显示 P&L/Return%/Trades/Win Rate
  - 可展开查看当前持仓 + 最近交易
  - Copy Trade 弹窗：配置金额/执行模式/杠杆设置

### `/create-research-agent` — 创建 Research Agent（2 步）
- **Step 1 Configuration**：
  - Research Type 选择（5 类型：Technical/Macro/On-Chain/Sentiment/Micro）
  - Indicator 多选（每类 10 个指标，带描述和参数）
  - Agent 基本信息：名称、描述、LLM Provider（Deepseek / Gemini）
- **Step 2 Preview & Instruction**：
  - 用户自定义 Instruction（可选）
  - System Prompt 预览（只读，自动生成）
  - 右侧 Configuration Preview 实时预览
- 提交后存入 localStorage

### `/create-trading-agent` — 创建 Trading Agent（2 步）
- **Step 1 Configuration**：
  - Trading Platform 选择（Aster BNB Chain / Weex CEX）
  - Research Agents 选择（从 Marketplace 勾选，显示准确率和价格）
  - Agent 名称 + 描述 + LLM Provider
- **Step 2 策略配置**：
  - Trading Tokens 多选（BTCUSDT/ETHUSDT/BNBUSDT/SOLUSDT...）
  - Cycle 选择（15m/30m）
  - Trading Style 三档预设（Conservative/Balanced/Aggressive）
  - Custom Prompt 编辑器（冲突检测 vs 预设风格）
  - API Credentials 输入（Key/Secret/Passphrase）
- 提交后存入 localStorage

### `/research/[id]` — Research Agent 详情
- 基本信息：名称、描述、类型、时间周期、LLM、创建时间、创建者
- Indicators 标签 + Data Sources 标签
- Signal Accuracy Verification（多时间窗口：1H/24H/7D/30D）
- Recent Reports（最近 5 条，信号方向/置信度/价格变化/正确性）
- Historical Track Record（价格图表 + 信号标记，可筛选 Buy/Sell/Neutral）
- Full Call History 表格（时间/TX Hash/Token/Price At/Price After/Change）
- Run Agent 按钮 + X402 支付确认弹窗

### `/trading-terminal/[id]` — 交易终端（桌面版）
- **顶部**：Agent 名称 + 状态（Running）+ Configuration / Run Now 按钮
- **Tab**：Live / History / Statistics
- **Position Timeline**：甘特图式持仓时间线（按 Token 分行，显示开/加/减/平仓事件）
- **Price Chart**：K 线图 Tab
- **Current Positions**（3 个 Token）：
  - Entry/Current Price、Size、Max Held、Liq. Price
  - Take Profit / Stop Loss / R:R Ratio / Margin / 开仓时间
  - View Decision History 链接
- **Open Orders**：6 个挂单
- **Current Run**：In Progress 状态展示
- **Decision Cards**（可展开）：
  - Pipeline Flow / Orders / Prompt Snapshot / Logs 子 Tab
  - 决策状态 Badge（strong/passed/weak signal/skipped/approved/filled）
  - Research Signals（Technical/Sentiment/Whale 方向+置信度）
  - 执行详情：价格、数量变化、TP/SL、R:R、uPnL
- **Liquidate All** 紧急平仓按钮

### `/mobile/trading/[id]` — 移动端交易终端
- 底部 5 Tab 导航：Home / Positions / History / Agents / Profile
- **Home Tab**：Total PnL（大字）、Win Rate/Trades/Active Positions、最近决策预览
- **Positions Tab**：持仓卡片列表（可展开详情：Entry/Current/SL/TP/Holding Time）
- **History Tab**：决策历史列表
- **Agents Tab**：Research Agents 状态和信号

---

## 设计系统

### 主题色
```
背景:   #0a0f0d (近黑)
深层:   #0d1210
边框:   #1a2420 (暗绿色调)
前景:   #e8e8e8 (off-white)
灰绿:   #6b7c74 (muted text)
主色:   #22c55e (亮绿，主 CTA / 盈利)
红色:   #ef4444 (亏损 / 卖出 / 错误)
琥珀:   #f59e0b (警告 / 减仓)
黄金:   #fbbf24 (#1 排名 / 高级 badge)
青色:   #06b6d4 (信息 / 链接)
```

### 字体
- **Geist** (sans) — 主 UI 字体
- **Geist Mono** (mono) — 数据、地址、数字

### 响应式断点
- 640px (sm) / 768px (md) / 1024px (lg) / 1280px (xl)
- 移动端有独立页面 (`/mobile/trading/[id]`)

### 组件模式
- **Card**: 带边框、圆角、hover 效果的内容容器
- **Badge**: 小型彩色状态标签（Live/Paused/Long/Short/Buy/Sell/Neutral）
- **Tabs**: 内容分区切换（Trading/Research、Live/History/Statistics）
- **Modal/Dialog**: 覆盖层居中弹窗（Copy Trade、Run Agent、Settings）
- **Expandable Card**: 点击展开详情（Decision Cards、Position Cards）
- **Progress Steps**: 创建向导的步骤指示器

---

## 数据模型（Mock）

### Research Agent
```typescript
{
  id: string
  name: string
  creator: string            // 钱包地址
  description: string
  type: string               // "Technical Analysis" | "Sentiment Analysis" | "On-Chain Analysis"
  timeframe: string          // "1m" | "5m" | "15m" | "1h" | "6h" | "1d"
  llm: string                // "OpenAI" | "Gemini" | "0G"
  accuracy: number           // 0-100 百分比
  calls: number              // 总调用次数
  revenue: string            // "$623.5"
  price: string              // "0.500" (USDC per call)
  dataSources: string[]      // ["Binance Futures", "Funding Rate", ...]
  isPublic: boolean
  createdAt: string          // ISO date
}
```

### Trading Agent
```typescript
{
  id: string
  name: string
  market: string             // "Perp DEX"
  exchange: string           // "Aster"
  pnl: string                // "+12.4%"
  totalValue: string         // "$112,430"
  status: "LIVE" | "PAUSED"
  cycle: string              // "5m" | "10m" | "15m" | "30m"
  createdAt: string
  researchAgents: string[]   // 关联的 RA ID 列表
  style: string              // "conservative" | "balanced" | "aggressive"
  customPrompt: string       // 用户自定义 Prompt
}
```

### Decision (决策)
```typescript
interface ResearchSignal {
  agent: "Technical" | "Sentiment" | "Whale"
  direction: "BULLISH" | "BEARISH" | "NEUTRAL"
  confidence: number         // 0-100
  summary: string
}

interface DecisionDetail {
  decisionId: number
  symbol: string             // "BTCUSDT"
  action: string             // "OPEN LONG" | "ADD" | "REDUCE" | "CLOSE" | "HOLD"
  pnl: number
  signals: ResearchSignal[]
  managerFlow: {
    riskPre: "APPROVED" | "BLOCKED"
    portfolio: string
    riskPost: "APPROVED" | "REJECTED"
    trader: "EXECUTED" | "FAILED"
  }
}
```

### Position (持仓)
```typescript
{
  id: number
  coin: string               // "BTC"
  symbol: string             // "BTC/USDT"
  side: "LONG" | "SHORT"
  size: string               // "0.15 BTC"
  entry: number              // 94250.5
  current: number            // 95180.2
  pnl: number                // 139.45
  pnlPercent: number         // 0.99
  sl: number                 // 92300 (Stop Loss)
  tp: number                 // 99000 (Take Profit)
  leverage: string           // "20x"
  margin: number             // 707
  liqPrice: number           // 76892
  holding: string            // "4h 23m"
}
```

---

## 多语言支持

| 语言 | 代码 | 翻译完成度 |
|------|------|-----------|
| English | en | 100%（主语言） |
| 中文 | zh | 100% |
| 日本語 | ja | 100% |
| 한국어 | ko | 100% |
| Español | es | 100% |
| Français | fr | 100% |

翻译键约 170+，覆盖导航、Hero、Agent 卡片、Marketplace、My Agents、Leaderboard、详情页、终端等所有页面。

---

## 钱包集成（Mock）

- **支持钱包类型**：MetaMask / Coinbase Wallet（模拟连接）
- **支持网络**：BNB (BSC) / Base
- **模拟行为**：1.5 秒延迟连接，地址固定为 `0xcc9d...50d15`
- **持久化**：localStorage 保存连接状态
- **实际生产**：需替换为真实 Web3 Provider（如 wagmi + viem）

---

## 与 packages/client 的对应关系

本 V0 原型的页面与 `packages/client` 的对应（改造参考）：

| V0 原型页面 | client 现有页面 | 改造优先级 | 说明 |
|------------|---------------|-----------|------|
| `/` | 首页 | P0 | 简化版，重点 CTA 引导 |
| `/marketplace` | `/marketplace` | P3 | 已有基础，需增强卡片和筛选 |
| `/my-agents` | 未对应 | P0 | **新建**，核心日常入口 |
| `/leaderboard` | 未对应 | P1+ | 需复盘系统数据支撑 |
| `/create-research-agent` | `/admin/agents`（简陋版） | P1 | 大幅升级为 Skill 创建向导 |
| `/create-trading-agent` | 通过 API 创建（无 UI 向导） | P0 | **核心痛点**，需分步引导 |
| `/research/[id]` | 未对应 | P1 | 需复盘数据 |
| `/trading-terminal/[id]` | 已有基础版 | P0 | 增强仪表盘 + 决策流水线 |
| `/mobile/trading/[id]` | 未适配 | P0 | PWA 响应式 |

---

## 常用命令

```bash
# 安装依赖（独立项目，不在 pnpm workspace 中）
cd financial-agent-marketplace
pnpm install --ignore-workspace

# 开发模式
npx next dev --port 3099

# 构建
pnpm build

# 类型检查
npx tsc --noEmit
```

---

## 注意事项

- **纯设计原型**：不要在此项目上做功能开发，实际开发在 `packages/client`
- **不在 pnpm workspace 中**：安装依赖需加 `--ignore-workspace`
- **Mock 数据**：所有 Agent 数据硬编码在各页面组件中，无 API 层
- **localStorage 持久化**：创建的 Agent 存在 localStorage，刷新保留
- **无路由守卫**：所有页面无需登录可访问
- **图表数据随机**：Historical Track Record 等图表使用 `Math.random()` 生成
