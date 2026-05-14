---
date: 2026-05-14
type: reference
tags: [prd, trading-assistant, nse, bse, tradingview, claude, groww, nextjs]
status: active
tldr: PRD for an AI-powered NSE/BSE swing and positional trade assistant — TradingView charts, Claude brain, Groww MCP, position sizing, risk management.
---

# NSE Trade Assistant — Product Requirements Document

**Version:** 1.0  
**Date:** 2026-05-14  
**Repo:** https://github.com/amitpl/nse-trade-assistant  
**Author:** Amit

---

## 1. Overview

A personal, AI-powered trading assistant for Indian equity markets (NSE/BSE). The system watches a configured watchlist, identifies high-quality swing and positional trade setups, and presents them with full technical and fundamental context — including annotated TradingView charts — through a web dashboard. Claude (claude-sonnet-4-6) is the reasoning core; Groww MCP is the data source.

The assistant does not execute trades. It identifies, explains, sizes, and monitors them.

---

## 2. Goals

**G1** — Surface high-probability swing (1–3 week) and positional (4–10 week) setups from a watchlist with entry zone, stop-loss, and targets.

**G2** — Present every setup with a TradingView chart that has all relevant indicators drawn and trade levels annotated — visual proof of the thesis, not just numbers.

**G3** — Calculate correct position size (ATR-based + 2% risk rule) and risk/reward for every setup automatically.

**G4** — Monitor all open positions continuously and alert within the UI when SL is breached, target is approached, or Supertrend flips.

**G5** — Maintain a trade journal that records every entry and exit, enabling weekly performance review and strategy improvement.

---

## 3. Non-Goals (Phase 1)

- Order execution (no broker API integration)
- Slack / push notification chart delivery (deferred to Phase 2)
- F&O / options analysis (deferred to Phase 2)
- Portfolio-wide P&L accounting
- Multi-user support
- Mobile app
- Backtesting engine

---

## 4. User

**Single user: Amit**

- Active NSE/BSE investor, learning swing + positional trading
- Uses Groww as broker
- Familiar with: RSI, MACD, Supertrend, Bollinger Bands, Stochastic, ADX, ATR
- Wants the system to do the daily scanning so he focuses only on decision-making
- Has ~₹35L liquid capital available for deployment
- Risk appetite: 2% of capital per trade

---

## 5. Functional Requirements

### F1 — Watchlist Management

- User maintains a watchlist of NSE/BSE symbols (e.g., GAIL, PREMIERENE, SBIN, BAJFINANCE)
- Add/remove symbols via the UI
- Each symbol stores: name, sector, added date, notes
- Watchlist is persisted in SQLite
- Maximum 50 symbols

### F2 — Automatic Scan Engine

- Scans all watchlist symbols on a configurable schedule (default: every 30 minutes during market hours 9:00 AM–4:00 PM IST weekdays)
- Also scans at: 7:00 AM (pre-market), 4:00 PM (post-market)
- For each symbol, the scan fetches daily + weekly technicals and evaluates the following signal conditions:
  - Stochastic %K crosses above %D when both are below 20 (bullish cross from oversold)
  - Supertrend direction flip (bearish → bullish)
  - MACD histogram turning less negative after being at multi-week low
  - RSI recovering from below 25 with ADX weakening
- Classifies setup as: **swing** / **positional** / **counter-trend bounce** / **no setup**
- Applies daily vs weekly Supertrend alignment check:
  - Both bullish → positional
  - Daily bullish only → swing
  - Both bearish but Stoch cross → counter-trend bounce (flag with caution)
- Results stored in signal_queue table with timestamp and confidence score

### F3 — Chart View (Core Feature)

Every stock in the watchlist has a chart page. The chart is built with TradingView Lightweight Charts v5.

**Price panel (top, 65% height):**
- Daily OHLCV candlesticks (60 trading days default, configurable: 30/60/120 days)
- Supertrend line: GREEN segments when direction=1, RED when direction=-1 (color switches at flip)
- Bollinger Bands: upper and lower as grey dashed lines, with light fill between them
- SMA 20: solid blue line
- SMA 50: solid orange line
- Volume bars: grey, overlaid at bottom of price panel (20% of panel height, semi-transparent)

**If a setup is active, additionally draw:**
- Entry zone: light blue horizontal band spanning the entry range (e.g., ₹161–₹163)
- Stop-loss line: red dashed horizontal at SL price, labelled "SL ₹157"
- Target 1: green dashed horizontal, labelled "T1 ₹170 (+4.2%)"
- Target 2: dark green dashed horizontal, labelled "T2 ₹179 (+9.7%)"
- Target 3 (if positional): labelled "T3 ₹___"
- Entry arrow: ↑ marker on the chart at today's date pointing to the entry zone

**Signal markers on price panel:**
- Stochastic cross events: ↑ blue upward triangle marker at the candle date
- Supertrend flip: ▲ or ▼ marker in green/red
- Earnings dates: ● grey dot with tooltip "Q3 FY26 Results"

**RSI + Stochastic panel (middle, 20% height):**
- RSI line (purple), with horizontal shaded zones: red above 70, green below 30
- Current RSI value annotated at the right edge
- Stochastic %K (blue line) and %D (orange line)
- Stochastic 80/20 reference lines as dashed horizontals
- When Stoch cross is active: ↑ annotation at the cross candle

**MACD panel (bottom, 15% height):**
- MACD histogram bars: green when positive, red when negative
- MACD line (blue) and signal line (orange)
- Zero baseline
- When histogram is narrowing after a bearish extreme: annotate "Momentum shifting"

**Chart controls:**
- Timeframe toggle: 1D / 1W (weekly view)
- Indicator toggles: checkboxes to show/hide each overlay (Supertrend, BB, SMA 20/50, Volume, RSI, MACD, Stochastic)
- "Load setup" button: draws entry/SL/target lines for the active setup on this symbol
- "Clear overlays" button: removes trade level lines
- Date range slider: 30 / 60 / 120 days

**Fundamental info box (top-right corner of price panel):**
- PE ratio vs Industry PE (e.g., "PE 33 vs Industry 54.6 — 40% discount")
- ROE, ROIC, D/E, OPM
- Last updated timestamp
- Click to expand full fundamental card

**Timeframe context bar (below chart header):**
- Shows: Daily Supertrend status | Weekly Supertrend status | RSI | ADX | Stoch %K/%D
- Color-coded: green = bullish, red = bearish, yellow = neutral

### F4 — Trade Setup Panel

Displayed alongside the chart when a setup is identified. Contains:

**Setup header:**
- Symbol + company name
- Setup type badge: SWING / POSITIONAL / COUNTER-TREND (color coded)
- Confidence: HIGH / MEDIUM / LOW (based on signal alignment score)
- Market regime at time of signal (BULL / SIDEWAYS / RISK-OFF)

**Trade levels:**
- Entry zone: "₹161 – ₹163"
- Stop loss: "₹157" with distance: "-₹6 (-3.7%)"
- Target 1: "₹170" with distance: "+₹7 (+4.3%)" and R:R ratio
- Target 2: "₹179" with distance: "+₹16 (+9.8%)" and R:R ratio
- Target 3 (positional only): "₹___"
- Timeframe: "1–2 weeks" (swing) or "4–10 weeks" (positional)

**Signal summary:** (3–5 bullet points explaining why)
- "Stochastic %K (44.8) crossed above %D (33.1) from oversold zone (both < 20)"
- "Supertrend bullish — floor at ₹158"
- "MACD histogram improving (less negative for 2nd consecutive day)"
- "Price at SMA 20 / Bollinger midline — mean reversion entry"
- "Weekly trend intact — Supertrend bullish, MACD histogram positive (+2.08)"

**AI rationale section:** (streaming text, Claude explains the full thesis in 150–200 words, referencing the specific indicator values)

### F5 — Position Sizer

Auto-populated when a setup is loaded. User can override any input.

**Inputs:**
- Total capital (default: ₹35,00,000, editable, persisted per user)
- Risk per trade % (default: 2%, editable, range 0.5%–5%)
- Entry price (auto-filled from setup, editable)
- Stop-loss price (auto-filled from setup, editable)

**Outputs (auto-calculated):**
- Max risk in ₹: `capital × risk%`
- Risk per share: `entry − SL`
- Recommended quantity: `floor(max_risk / risk_per_share)`
- Total capital deployed: `qty × entry`
- Capital deployed %: `(qty × entry) / capital × 100`

**Risk/Reward table:**
- For each target: profit in ₹, profit %, R:R ratio
- Color-coded: R:R < 1 = red, 1–2 = yellow, > 2 = green

**Portfolio exposure check:**
- Current sector exposure (from active positions in journal)
- Warning if new trade would push sector > 30%
- Warning if correlation: already 2+ open in same sector

**Position management plan (auto-generated):**
- "Sell 500 qty at ₹170 (T1) → move SL to ₹163.2 on remaining 543 qty"
- "Sell remaining 543 qty at ₹179 (T2)"
- Displayed as a numbered action sequence

### F6 — Active Position Monitor

A panel showing all positions logged in the trade journal as OPEN.

**Columns:**
- Symbol | Setup type | Entry | Avg cost | Qty | Current LTP (live, auto-refreshed every 5 min)
- Unrealised P&L (₹ and %)
- SL distance (how far current price is from SL, in % and ₹)
- Target proximity (how far from T1, T2)
- Days held
- Supertrend status (green = bullish, red = bearish)

**Status indicators per row:**
- 🔴 SL BREACH: LTP ≤ SL
- 🟡 SL ZONE: LTP within 2% of SL
- 🟢 T1 APPROACHING: LTP within 1% of T1
- ✅ T1 HIT: LTP ≥ T1
- ⚠️ SUPERTREND FLIPPED: daily Supertrend changed direction

**In-app alert banner** (top of dashboard, dismissible):
- Appears whenever any position triggers a status change
- e.g., "SBIN hit SL at ₹940 — position needs attention"

### F7 — Trade Journal

A full log of every trade, with entry, management, and exit recorded.

**Log entry form (triggered by "Log Trade" button):**
- Symbol, entry price, quantity, date
- Setup type, signal that triggered
- SL price, T1, T2
- Notes (free text)

**Journal table:**
- All trades (open + closed)
- Filterable by: symbol, status, date range, setup type
- Sortable columns

**Closed trade fields (added on close):**
- Exit price, exit date, exit reason (SL / T1 / T2 / Manual)
- Actual P&L, actual R:R achieved
- Notes on what went right/wrong

**Journal stats sidebar:**
- Total trades, win rate, average R:R achieved
- Win rate by setup type (Swing vs Positional)
- Best and worst trades

### F8 — Dashboard / Home View

The main landing page. Layout:

```
┌──────────────────────────────────────────────────────────────┐
│  HEADER: Logo | Market regime chip | Nifty LTP | Clock IST  │
├──────────────────┬───────────────────────────────────────────┤
│                  │                                           │
│   WATCHLIST      │         CHART (main area)                │
│   (left sidebar) │   TradingView Lightweight Charts          │
│                  │   Full indicators + trade overlays        │
│   Symbol list    │                                           │
│   with status    ├───────────────────────────────────────────┤
│   badges         │                                           │
│                  │   TRADE SETUP PANEL + POSITION SIZER      │
│   NEW SIGNALS    │   (shown when setup is active)            │
│   count chip     │                                           │
├──────────────────┴───────────────────────────────────────────┤
│  ACTIVE POSITIONS (bottom strip, collapsible)                │
│  GAIL ₹163→₹166 (+₹3,129) | SL 3.7% away | ST: Bullish ✓  │
└──────────────────────────────────────────────────────────────┘
```

**Clicking a watchlist symbol:** loads that symbol's chart and setup panel

**Market regime chip (header):**
- BULL / SIDEWAYS / RISK-OFF / BEAR
- Color coded
- Click to expand macro brief

---

## 6. Data Models

### symbols (watchlist)
```sql
id          INTEGER PRIMARY KEY
symbol      TEXT NOT NULL UNIQUE        -- "GAIL"
company     TEXT                        -- "GAIL India Ltd"
sector      TEXT                        -- "Energy"
exchange    TEXT DEFAULT "NSE"
notes       TEXT
added_at    DATETIME
active      BOOLEAN DEFAULT true
```

### signals
```sql
id              INTEGER PRIMARY KEY
symbol          TEXT NOT NULL
detected_at     DATETIME NOT NULL
setup_type      TEXT                    -- "swing" | "positional" | "counter_trend"
confidence      TEXT                    -- "high" | "medium" | "low"
entry_low       REAL
entry_high      REAL
sl              REAL
t1              REAL
t2              REAL
t3              REAL
rr_t1           REAL
rr_t2           REAL
signals_fired   TEXT                    -- JSON array: ["stoch_cross", "st_bullish"]
daily_st        INTEGER                 -- 1 or -1
weekly_st       INTEGER                 -- 1 or -1
rsi             REAL
stoch_k         REAL
stoch_d         REAL
macd_hist       REAL
adx             REAL
regime          TEXT
rationale       TEXT                    -- Claude's explanation
status          TEXT DEFAULT "active"   -- "active" | "expired" | "logged"
expires_at      DATETIME
```

### trades (journal)
```sql
id              INTEGER PRIMARY KEY
signal_id       INTEGER REFERENCES signals(id)
symbol          TEXT NOT NULL
entry_date      DATETIME NOT NULL
entry_price     REAL NOT NULL
quantity        INTEGER NOT NULL
setup_type      TEXT
sl              REAL
t1              REAL
t2              REAL
t3              REAL
notes           TEXT
status          TEXT DEFAULT "open"     -- "open" | "closed"
exit_date       DATETIME
exit_price      REAL
exit_reason     TEXT                    -- "sl" | "t1" | "t2" | "manual"
realised_pnl    REAL
actual_rr       REAL
exit_notes      TEXT
```

### scan_runs
```sql
id              INTEGER PRIMARY KEY
started_at      DATETIME
completed_at    DATETIME
symbols_scanned INTEGER
signals_found   INTEGER
trigger_type    TEXT                    -- "scheduled" | "manual"
errors          TEXT                    -- JSON
```

### market_regime
```sql
id              INTEGER PRIMARY KEY
recorded_at     DATETIME NOT NULL
regime          TEXT                    -- "bull" | "sideways" | "risk_off" | "bear"
nifty_trend     TEXT
vix_level       REAL
fii_flow        TEXT                    -- "positive" | "negative" | "neutral"
crude_usd       REAL
notes           TEXT
```

---

## 7. API Routes

### POST /api/analyze
Trigger a full analysis for one symbol. Streams Claude's response.

**Request:**
```json
{ "symbol": "GAIL", "force_refresh": false }
```

**Response:** Server-Sent Events stream
```
data: {"type": "indicators", "rsi": 45.2, "stoch_k": 44.8, ...}
data: {"type": "setup", "setup_type": "swing", "entry_low": 161, ...}
data: {"type": "rationale_chunk", "text": "GAIL is showing a..."}
data: {"type": "done"}
```

### GET /api/candles
Fetch OHLCV data for chart rendering.

**Query params:** `symbol`, `days` (default 60), `interval` (1d | 1w)
**Response:** Array of candles `{time, open, high, low, close, volume}`

### GET /api/indicators
Fetch all indicator values for a symbol.

**Query params:** `symbol`, `days`
**Response:**
```json
{
  "rsi": [...],
  "macd_hist": [...],
  "stoch_k": [...],
  "stoch_d": [...],
  "supertrend": { "values": [...], "direction": [...] },
  "bb_upper": [...],
  "bb_lower": [...],
  "sma_20": [...],
  "sma_50": [...]
}
```

### GET /api/fundamentals
Fetch fundamental data for a symbol.

**Query params:** `symbol`
**Response:** `{pe, industry_pe, roe, roic, de_ratio, opm, npm, market_cap, eps}`

### GET /api/watchlist
Returns the full watchlist with latest signal status per symbol.

### POST /api/watchlist
Add a symbol to the watchlist.

### DELETE /api/watchlist/:symbol
Remove a symbol.

### GET /api/signals
Active signals from the last 7 days.

**Query params:** `status` (active | expired), `setup_type`

### GET /api/positions
All open positions from the trade journal.

**Response includes:** current LTP, unrealised P&L, SL distance, days held, Supertrend status.

### POST /api/journal
Log a new trade entry.

### PATCH /api/journal/:id
Update a trade (log exit, add notes).

### GET /api/journal
Fetch all journal entries with optional filters.

### POST /api/scan
Manually trigger a watchlist scan. Returns immediately with `scan_id`; use GET /api/scan/:id for status.

### GET /api/regime
Current market regime state.

---

## 8. Technical Architecture

```
Browser (Next.js)
    │
    ├── TradingView Lightweight Charts v5
    │   ├── Receives OHLCV + indicator arrays from /api/candles + /api/indicators
    │   ├── Renders multi-pane chart (price / RSI+Stoch / MACD)
    │   └── Trade level lines drawn client-side from setup data
    │
    ├── React components call API routes via TanStack Query
    │   ├── Auto-refetch positions every 5 minutes
    │   ├── Stale-while-revalidate for candle/indicator data
    │   └── SSE streaming for analysis rationale
    │
    └── Zustand store: selected symbol, active setups, positions cache

Next.js API Routes (Node.js runtime)
    │
    ├── /api/analyze
    │   ├── Creates Anthropic client with tool definitions
    │   ├── Tools: get_ltp, get_indicators, get_fundamentals, get_candles
    │   │         (all proxied to Groww MCP)
    │   ├── Claude reasons over the data
    │   └── Streams structured response back via SSE
    │
    ├── /api/candles + /api/indicators + /api/fundamentals
    │   └── Direct Groww MCP calls → transform → return
    │
    ├── /api/positions
    │   ├── Reads trade journal from SQLite
    │   ├── Enriches each open position with current LTP from Groww MCP
    │   └── Computes unrealised P&L, SL distance, Supertrend status
    │
    └── Background scan worker (node-cron)
        ├── Runs on schedule (30min during market hours, pre/post market)
        ├── Calls /api/analyze for each watchlist symbol sequentially
        ├── Saves new signals to signals table
        └── Updates market_regime table

Groww MCP (external)
    └── All market data: prices, candles, technicals, fundamentals, portfolio

SQLite (local file: db/trading.db)
    └── Watchlist, signals, trades, scan_runs, market_regime
```

---

## 9. Tech Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| Next.js | 15.x | Full-stack framework (App Router) |
| TypeScript | 5.x | Type safety throughout |
| TradingView Lightweight Charts | 5.x | Chart rendering |
| Tailwind CSS | 4.x | Styling (dark theme) |
| shadcn/ui | latest | UI components |
| Zustand | 5.x | Client state (selected symbol, positions) |
| TanStack Query | 5.x | Data fetching, caching, background refresh |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| Next.js API Routes | 15.x | Backend API (same repo) |
| @anthropic-ai/sdk | latest | Claude API (analysis engine) |
| @modelcontextprotocol/sdk | latest | Groww MCP client |
| Drizzle ORM | 0.3x | Database abstraction |
| better-sqlite3 | 9.x | SQLite driver |
| node-cron | 3.x | Scheduled scans |

### Dev & Quality
| Technology | Purpose |
|---|---|
| Biome | Linting + formatting (replaces ESLint + Prettier) |
| Vitest | Unit testing |
| Playwright | E2E testing (chart rendering tests) |
| GitHub Actions | CI pipeline |

### Deployment
| Option | Notes |
|---|---|
| Vercel | Primary — zero config for Next.js, free tier sufficient |
| Docker | Alternative for self-hosted |

---

## 10. Repository Structure

```
nse-trade-assistant/
├── src/
│   ├── app/                              # Next.js App Router
│   │   ├── page.tsx                      # Main dashboard
│   │   ├── layout.tsx                    # Root layout (dark theme)
│   │   └── api/
│   │       ├── analyze/route.ts          # POST — Claude analysis + SSE stream
│   │       ├── candles/route.ts          # GET — OHLCV data
│   │       ├── indicators/route.ts       # GET — all indicator arrays
│   │       ├── fundamentals/route.ts     # GET — PE, ROE, etc.
│   │       ├── positions/route.ts        # GET — open positions + live LTP
│   │       ├── signals/route.ts          # GET — active signals
│   │       ├── watchlist/route.ts        # GET/POST/DELETE
│   │       ├── journal/route.ts          # GET/POST/PATCH
│   │       ├── scan/route.ts             # POST — trigger manual scan
│   │       └── regime/route.ts           # GET — market regime
│   │
│   ├── components/
│   │   ├── chart/
│   │   │   ├── TradingChart.tsx          # Main TV Lightweight Charts wrapper
│   │   │   ├── PricePane.tsx             # Candlestick + overlays
│   │   │   ├── RsiStochPane.tsx          # RSI + Stochastic panel
│   │   │   ├── MacdPane.tsx              # MACD histogram panel
│   │   │   ├── TradeOverlay.tsx          # Entry/SL/Target horizontal lines
│   │   │   ├── SignalMarkers.tsx         # ↑↓ markers for signal events
│   │   │   ├── FundamentalsBox.tsx       # Top-right overlay on chart
│   │   │   └── ChartControls.tsx         # Timeframe + indicator toggles
│   │   │
│   │   ├── setup/
│   │   │   ├── SetupPanel.tsx            # Full trade setup card
│   │   │   ├── TradeLevels.tsx           # Entry/SL/T1/T2/T3 display
│   │   │   ├── SignalBullets.tsx         # "Why this setup" bullet points
│   │   │   └── AiRationale.tsx           # Streaming Claude explanation
│   │   │
│   │   ├── sizer/
│   │   │   ├── PositionSizer.tsx         # Capital, risk%, qty calculator
│   │   │   └── RiskRewardTable.tsx       # R:R per target
│   │   │
│   │   ├── watchlist/
│   │   │   ├── WatchlistPanel.tsx        # Left sidebar
│   │   │   ├── WatchlistItem.tsx         # Symbol row with status badge
│   │   │   └── AddSymbolForm.tsx
│   │   │
│   │   ├── positions/
│   │   │   ├── PositionsStrip.tsx        # Bottom collapsible strip
│   │   │   └── PositionRow.tsx           # Individual position row
│   │   │
│   │   ├── journal/
│   │   │   ├── JournalTable.tsx
│   │   │   ├── LogTradeForm.tsx
│   │   │   └── CloseTradeForm.tsx
│   │   │
│   │   └── ui/                           # shadcn/ui components
│   │
│   ├── lib/
│   │   ├── claude/
│   │   │   ├── client.ts                 # Anthropic SDK init
│   │   │   ├── tools.ts                  # Tool definitions (groww tools)
│   │   │   ├── analyze.ts                # Analysis agent logic
│   │   │   └── prompts/
│   │   │       ├── system.ts             # System prompt for analysis
│   │   │       └── monitor.ts            # System prompt for monitoring
│   │   │
│   │   ├── groww/
│   │   │   ├── client.ts                 # MCP client wrapper
│   │   │   ├── candles.ts                # fetch_historical_candle_data
│   │   │   ├── indicators.ts             # get_historical_technical_indicators
│   │   │   ├── fundamentals.ts           # fetch_stocks_fundamental_data
│   │   │   ├── ltp.ts                    # get_ltp
│   │   │   └── types.ts                  # Groww API types
│   │   │
│   │   ├── indicators/
│   │   │   └── transforms.ts             # Raw API data → TV Lightweight series format
│   │   │                                 # Supertrend → split green/red segments
│   │   │                                 # MACD → histogram bars
│   │   │
│   │   ├── risk/
│   │   │   ├── engine.ts                 # Position sizing, R:R calculation
│   │   │   └── rules.ts                  # Hardcoded guardrails
│   │   │
│   │   ├── db/
│   │   │   ├── schema.ts                 # Drizzle schema definitions
│   │   │   ├── client.ts                 # SQLite connection
│   │   │   ├── queries.ts                # Typed query functions
│   │   │   └── migrations/
│   │   │
│   │   ├── scanner/
│   │   │   ├── scheduler.ts              # node-cron setup
│   │   │   ├── scan.ts                   # Per-symbol scan logic
│   │   │   └── signals.ts                # Signal detection conditions
│   │   │
│   │   └── utils/
│   │       ├── format.ts                 # INR formatting, % formatting
│   │       └── market-hours.ts           # IST market hours checks
│   │
│   ├── hooks/
│   │   ├── useChart.ts                   # Chart data fetching + transforms
│   │   ├── useAnalysis.ts                # SSE streaming hook
│   │   ├── usePositions.ts               # Positions with auto-refresh
│   │   └── useWatchlist.ts
│   │
│   ├── store/
│   │   └── trading.ts                    # Zustand: selectedSymbol, capital, regime
│   │
│   └── types/
│       └── index.ts                      # Shared TypeScript types
│
├── db/
│   └── trading.db                        # SQLite (gitignored)
│
├── public/
├── tests/
│   ├── unit/
│   └── e2e/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── .env.example                          # ANTHROPIC_API_KEY, GROWW_MCP_URL
├── biome.json
├── drizzle.config.ts
├── next.config.ts
├── package.json
└── README.md
```

---

## 11. Key Implementation Details

### TradingView Lightweight Charts — Multi-Pane Setup

TV Lightweight Charts v5 supports multiple panes natively. The chart component creates three panes in a single `createChart()` call:

```typescript
// Pane 0: Price (65% height) — candlesticks + overlays
// Pane 1: RSI + Stochastic (20% height)
// Pane 2: MACD histogram (15% height)

const chart = createChart(container, {
  layout: { background: { color: '#0d1117' }, textColor: '#9ca3af' },
  grid: { vertLines: { color: '#1f2937' }, horzLines: { color: '#1f2937' } },
  height: 700,
})

const candleSeries = chart.addSeries(CandlestickSeries, {}, 0)  // pane 0
const sma20Series = chart.addSeries(LineSeries, {color: '#3b82f6'}, 0)
const supertrendSeries = chart.addSeries(LineSeries, {}, 0)     // color set per segment

const rsiSeries = chart.addSeries(LineSeries, {color: '#a855f7'}, 1)  // pane 1
const stochKSeries = chart.addSeries(LineSeries, {color: '#3b82f6'}, 1)
const stochDSeries = chart.addSeries(LineSeries, {color: '#f97316'}, 1)

const macdHistSeries = chart.addSeries(HistogramSeries, {}, 2)  // pane 2
```

### Supertrend Color Switching

The Supertrend indicator returns a direction array (1 or -1 per candle). To render it as a green/red switching line, split into segments and set color per segment:

```typescript
function buildSupertrendSeries(values: number[], directions: number[]) {
  const segments: {time: Time, value: number, color: string}[] = []
  values.forEach((val, i) => {
    segments.push({
      time: timestamps[i],
      value: val,
      color: directions[i] === 1 ? '#22c55e' : '#ef4444'
    })
  })
  return segments
}
```

### Entry/SL/Target Lines

Use TV Lightweight Charts `PriceLine` API on the candlestick series:

```typescript
function drawTradeLevels(candleSeries, setup) {
  candleSeries.createPriceLine({
    price: setup.sl,
    color: '#ef4444',
    lineWidth: 1,
    lineStyle: LineStyle.Dashed,
    axisLabelVisible: true,
    title: `SL ₹${setup.sl}`,
  })
  candleSeries.createPriceLine({
    price: setup.t1,
    color: '#22c55e',
    lineWidth: 1,
    lineStyle: LineStyle.Dashed,
    title: `T1 ₹${setup.t1} (+${upside_pct}%)`,
  })
}
```

### Claude Analysis — Tool Calls

The analysis API route uses Claude with tool use. Claude decides which Groww MCP tools to call based on the analysis task:

```typescript
const tools = [
  { name: 'get_ltp', description: 'Get live price for a symbol' },
  { name: 'get_indicators', description: 'Get technical indicators' },
  { name: 'get_fundamentals', description: 'Get PE, ROE, etc.' },
  { name: 'get_candles', description: 'Get OHLCV history' },
]

const stream = client.messages.stream({
  model: 'claude-sonnet-4-6',
  max_tokens: 2000,
  system: ANALYSIS_SYSTEM_PROMPT,
  messages: [{ role: 'user', content: `Analyze ${symbol} for swing/positional trade setup` }],
  tools,
})
```

The system prompt encodes all the analysis logic: what signals to look for, how to classify setups, how to calculate entry/SL/targets, and what format to return.

### Position Auto-Refresh

Positions refresh LTP every 5 minutes using TanStack Query:

```typescript
const { data: positions } = useQuery({
  queryKey: ['positions'],
  queryFn: () => fetch('/api/positions').then(r => r.json()),
  refetchInterval: 5 * 60 * 1000,  // 5 minutes
  refetchIntervalInBackground: true,
})
```

---

## 12. Environment Variables

```env
# Required
ANTHROPIC_API_KEY=sk-ant-...
GROWW_MCP_URL=https://mcp.groww.in/mcp
GROWW_MCP_TOKEN=...

# Optional
DATABASE_PATH=./db/trading.db
SCAN_INTERVAL_MINUTES=30
CAPITAL_DEFAULT=3500000
RISK_PCT_DEFAULT=2
```

---

## 13. Milestones

### Milestone 1 — Data + Chart (Week 1)
- Groww MCP client working (candles, indicators, LTP)
- TradingView chart renders with candlesticks
- All indicator overlays drawn (Supertrend, BB, SMA, Volume)
- RSI + Stochastic + MACD panels below price
- Timeframe toggle (1D / 1W) working
- Static data (no Claude yet)

### Milestone 2 — Analysis Engine (Week 2)
- Claude API integrated
- Full analysis for one symbol (GAIL as test case)
- Streaming rationale to UI
- Setup panel showing entry/SL/T1/T2
- Trade levels drawn on chart automatically
- Position sizer calculating qty + R:R

### Milestone 3 — Watchlist + Journal (Week 3)
- Watchlist add/remove/persist
- Trade journal log + close
- Active positions panel with live LTP refresh
- In-app alerts for SL breach / target approach / Supertrend flip

### Milestone 4 — Automated Scans (Week 4)
- Background scanner (node-cron)
- Pre-market + post-market + 30-min intraday runs
- Signal queue with confidence scoring
- Dashboard signals badge (new signals count)

### Milestone 5 — Fundamentals + Polish (Week 5)
- Fundamental overlay on chart (PE band, stats box)
- Market regime tracking
- Journal stats (win rate, R:R distribution)
- Error states, loading states, empty states
- Performance optimization (chart re-render minimization)

---

## 14. Out of Scope (Future Phases)

**Phase 2:**
- Slack DM chart delivery (chart-to-image for notifications)
- F&O analysis (OI structure, PCR, expected range, option strategies)
- GoCharts PNG for quick mobile notifications
- Push notifications (PWA)

**Phase 3:**
- Evals framework (weekly signal quality scoring)
- Strategy rules engine (learns from journal outcomes)
- Backtesting on historical data
- Broker API integration for GTT management (Groww API)
- Multi-symbol comparison view
