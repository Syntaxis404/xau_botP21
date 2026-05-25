# XAU Bot P20 — XAUUSD Trading Bot

A fully automated XAUUSD (Gold) signal analysis and trading bot with a live React dashboard.

## Run & Operate

- `artifacts/api-server: API Server` — TypeScript API server (port 8080), bridges Python state files to the dashboard
- `artifacts/dashboard: web` — React dashboard (port 23183), shows live bot status at `/`
- `XAU Bot (Python)` — Python trading bot (start manually from the workflow panel)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas

## Stack

- **Python bot**: pandas, numpy, requests, pytz, watchdog — located in `python-app/`
- **API server**: Express 5, TypeScript — located in `artifacts/api-server/`
- **Dashboard**: React + Vite + TailwindCSS + Recharts — located in `artifacts/dashboard/`
- **State/comms**: Python writes JSON files to `trades/` and `python-app/trades/`; TypeScript reads them

## Where things live

- `python-app/` — Python trading bot source (main.py, strategies/, indicators, MT5 connector, etc.)
- `artifacts/api-server/src/routes/` — Express API routes that read from Python's JSON state files
- `artifacts/dashboard/src/` — React dashboard components and pages
- `trades/` — Runtime state JSON files shared between Python and the API server
- `python-app/trades/` — Additional Python-side state JSON files
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contracts)

## Architecture decisions

- Python bot writes state to JSON files; Node.js API reads those files — no shared database
- The API server acts as a bridge/adapter layer between the Python bot and the React dashboard
- Dashboard polls the API server on short intervals to show live bot status
- MT5 (MetaTrader 5) integration is optional — bot runs in paper trading mode if MT5 is unavailable
- Telegram alerts are optional — configured via environment variables

## Product

- Live dashboard showing XAUUSD bot status, signals, trades, risk, and analytics
- Bot runs on 5-minute candle closes, analyzing EMA50/200, RSI, ATR indicators
- Multiple strategies: trend-following, mean-reversion, breakout-momentum
- AI calibration, adaptive weights, entry quality scoring, execution intelligence
- Paper trading mode for safe testing without live money

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- The Python bot must be running for the API routes to return live data (otherwise returns empty/defaults)
- Python dependencies: pandas, numpy, requests, pytz, python-dotenv (install via pip)
- MT5 connector only works on Windows with MetaTrader 5 installed — on Replit it runs in simulation mode
- Always run `pnpm --filter @workspace/api-spec run codegen` after changing openapi.yaml
- Start `XAU Bot (Python)` workflow manually — it does not auto-start

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
