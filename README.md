# NiftyPulse AI — Next-Day Indian Stock & F&O Trading Agent

Automated quantitative scanner for NSE F&O equities and major Indian indices (`NIFTY 50`, `BANK NIFTY`, `FIN NIFTY`, `INDIA VIX`).

## What It Does
- **Stocks Likely to Rise / Fall Tomorrow**: Multi-factor scoring across EMA trend alignment (9/20/50), ADX directional strength, RSI (14) momentum & overextension guard, MACD crossovers/histogram, 20-day breakouts with volume confirmation, Relative Strength vs Nifty 50, candlestick patterns (Engulfing, Hammer, Shooting Star, Morning/Evening Star), and Bollinger Band positioning.
- **Actionable Trade Plans**: ATR-adjusted Entry Zone, Target 1, Target 2, Stop-Loss, Risk:Reward ratio, Confidence %, Invalidation rule, and plain-English selection rationale for every stock.
- **F&O Desk**: Futures plan (Entry, Target, SL, Est. Margin, Risk/Reward per lot) and VIX-adaptive Options strategies (Long CE/PE, Bull Call Spread, Bear Put Spread, Iron Condor) with **Black-Scholes theoretical premium & Greeks (Δ, Θ)** using live spot price, India VIX, and HV20.
- **Walk-Forward T+1 Backtester**: Honest historical evaluation with zero look-ahead bias across the last 35 trading sessions.
- **Position Size & Risk Calculator**: Computes recommended shares, position value, max loss at SL, and estimated profit at T1.
- **Interactive Web Dashboard + CLI Agent + Markdown Export**.

## Quick Start

```bash
cd /home/antigravity/nifty_agent

# 1. Run CLI agent & generate daily Markdown/JSON briefing
python3 run_agent.py --refresh

# 2. Launch interactive web dashboard
uvicorn app:app --host 0.0.0.0 --port 8080
```

## File Structure
- `agent/universe.py` — Verified NSE F&O stock universe (42 liquid equities) & indices
- `agent/fetcher.py` — Concurrent Yahoo Finance v8 fetcher with 15-minute disk cache
- `agent/indicators.py` — Pure-Python EMA, SMA, RSI, MACD, ATR, ADX, Bollinger, Stochastic, Pivots, Candlesticks
- `agent/scorer.py` — Multi-factor scoring engine & ATR/Pivot trade plan generator
- `agent/fno_engine.py` — Futures & Black-Scholes options strategy builder
- `agent/backtester.py` — Walk-forward T+1 historical simulation
- `agent/pipeline.py` — Full orchestration & Markdown briefing generator
- `run_agent.py` — Standalone CLI entry point
- `app.py` — FastAPI backend serving REST API and static frontend
- `static/` — Dark trading terminal UI (Vanilla HTML/CSS/JS + Canvas charts)

## Disclaimer
Educational & research tool only — **NOT SEBI-registered investment advice**. No quantitative model can guarantee tomorrow's stock price. Option premiums & Greeks are Black-Scholes theoretical estimates, not live exchange LTPs. Always verify live quotes, Open Interest, and lot sizes on your broker terminal, and apply strict position sizing and stop-loss discipline.
