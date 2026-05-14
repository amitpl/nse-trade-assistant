# NSE Trade Assistant

AI-powered NSE/BSE swing and positional trade assistant.

**Claude** is the reasoning brain. **Groww MCP** is the data source. **TradingView Lightweight Charts** is the visual layer.

## What it does

- Scans a watchlist and surfaces high-probability swing/positional setups
- Presents every trade suggestion with a fully annotated TradingView chart (all indicators drawn, entry/SL/targets overlaid)
- Calculates position size (2% risk rule + ATR-based) and R:R for every setup
- Monitors open positions and alerts when SL is breached, target is hit, or Supertrend flips
- Maintains a trade journal with win-rate tracking

## Stack

- **Frontend:** Next.js 15, TypeScript, TradingView Lightweight Charts v5, Tailwind CSS, shadcn/ui
- **Backend:** Next.js API routes, Anthropic SDK (Claude), Groww MCP
- **Database:** SQLite via Drizzle ORM
- **Scheduling:** node-cron (automated watchlist scans)

## Docs

- [PRD — full product requirements](PRD.md)

## Status

🚧 In development — see [PRD](PRD.md) for milestones.
