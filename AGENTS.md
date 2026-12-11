# AGENTS.md

## What this is
A small rule-based trading bot for Capital.com CFDs: SMA crossover signals with ATR-based stops and strict risk limits (per-trade risk, daily loss limit, max drawdown kill switch). Defaults to the Capital.com demo API.

## Layout
- `bot.py` main loop (`--once` for a single check; live needs `--live` and `--confirm`).
- `capital_client.py` REST wrapper (session auth, prices, positions).
- `strategy.py` SMA crossover logic, `indicators.py` SMA/ATR helpers.
- `risk_manager.py` position sizing and loss/drawdown gates, `state_store.py` persists halt state to `state.json`.
- `backtester.py` historical simulation, `screen_instruments.py` checks which instruments fit a budget.
- `config.py` reads `.env` (see `.env.example`); `CAPITAL_ENV` picks demo or live base URL.

## Setup
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt     # requests, python-dotenv
cp .env.example .env                # fill in credentials, keep CAPITAL_ENV=demo
```

## Commands
There are no automated tests. A safe offline check is:
```bash
python3 -m py_compile *.py
```
`screen_instruments.py`, `backtester.py` and `bot.py` all log in to the Capital.com API, so they need real credentials and network access. Only the owner should run them.

## Conventions
- Strategy logic uses closed bars only; keep it deterministic and backtestable.
- Every position must open with a stop-loss and take-profit. Do not weaken the risk gates or the three-step live confirmation (`CAPITAL_ENV=live`, `--live`, `--confirm` phrase).
- Keep `strategy.py`, `indicators.py` and `risk_manager.py` free of network calls so they stay testable.

## Do not
- Never run the bot, or any script, against a live account. Do not set `CAPITAL_ENV=live` or pass `--live`.
- Do not run `bot.py`, `backtester.py` or `screen_instruments.py` at all unless the owner asks; even demo runs place or query real API sessions.
- Never commit API keys, identifiers or passwords. `.env` is gitignored; `.env.example` must hold placeholders only.
- Do not commit `state.json`, `*.log`, `backtest_results/` or `.venv/`.
- Do not call `top_up_demo` or open/close positions from ad hoc scripts.
