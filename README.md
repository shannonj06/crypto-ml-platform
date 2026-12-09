# Crypto ML Platform

Prices crypto prediction markets with a Monte Carlo model of BTC, ETH and SOL, then
compares those prices with Polymarket to find markets where the model and the crowd
disagree.

**Desk UI:** https://shannonj06.github.io/crypto-ml-platform/

## What it does

1. **Price outlook.** For BTC, ETH and SOL: the current price, the 10th–90th
   percentile range over the next N days, and the probability of finishing higher.
   Built from 20,000 block-bootstrapped return paths (20-day blocks, which keep
   volatility clustering), scaled to an EWMA (λ = 0.94) volatility forecast.
2. **Polymarket signals.** Pulls live crypto markets from Polymarket and keeps only
   the ones the engine can express: settle above/below, touch/dip, and ranges. Each
   market then gets our probability next to the market's, the edge after fees and
   slippage, and a quarter-Kelly stake capped at 5% of bankroll.

Both are regenerated every three days and committed to
[reports/outlook_latest.md](reports/outlook_latest.md) (full data in the `.json`).

## How it fits together

```
Binance public data ──┐
Fear & Greed index ───┼──► Database/Crypto_ML_Dataset.csv     (daily, 2021 → today)
CoinGecko → Neon ─────┘                │
                                       ▼
Polymarket Gamma API ──────────► app/engine.py   Monte Carlo + edge + Kelly sizing
                                       │
                     ┌─────────────────┼──────────────────┐
                     ▼                 ▼                  ▼
              app/api.py         app/report.py        frontend/
              FastAPI            reports/outlook_*    desk UI (seeded
                                                      from the report)
```

## Repository layout

| Path | Contents |
|------|----------|
| [`app/`](app/) | The production backend: engine, report generator, FastAPI server, price updater. See [app/README.md](app/README.md). |
| [`frontend/`](frontend/) | React + Vite desk UI with three views: Pricing, Polymarket Overlay, and Make a market. |
| [`Data_Sourcing/`](Data_Sourcing/) | Collectors for Binance dumps, CoinGecko market cap and the Fear & Greed index, plus the Neon Postgres loader. |
| [`Database/`](Database/) | The merged daily dataset the engine reads, and its source CSVs. |
| [`Models/`](Models/) | Research: feature engineering, ML classifiers, and volatility models (realized, Parkinson, Garman–Klass, EWMA, walk-forward GARCH and ML) with scoring. |
| [`monte_carlo/`](monte_carlo/) | Block-bootstrap path simulator, question pricer, and calibration backtest. |
| [`polymarket_overlay/`](polymarket_overlay/) | Polymarket API client, and the classifier that turns a market question into something the engine can price. |
| [`trading/`](trading/) | Edge and cost model, fractional Kelly sizing, walk-forward backtest, and the real-money gates. |
| [`Markets/`](Markets/) | Generates new market questions at a target probability. |
| [`scripts/`](scripts/) | `data_status.py`, a freshness report for every dataset. |
| [`tests/`](tests/) | pytest suite for the market classifier. |

## Running locally

**Backend** (Python 3.11):

```bash
pip install -r requirements.txt

python -m app.update_prices     # refresh closes first: stale prices produce fake edges
python -m app.report            # writes reports/outlook_latest.{md,json}
uvicorn app.api:app --reload    # API docs at http://127.0.0.1:8000/docs
```

| Endpoint | Returns |
|----------|---------|
| `GET /health` | `{"status": "ok"}` |
| `GET /predictions?horizon=7` | Price outlook for each asset |
| `GET /polymarket?bankroll=1000` | Live markets: our probability vs the market's, and stake |
| `GET /outlook` | The last saved report, with no recompute |

The engine, report and API need no API keys. Only the CoinGecko → Neon loader reads
secrets, from a `.env` file (see [config.py](config.py)). The research scripts in
`Models/`, `monte_carlo/` and `Markets/` also use `scikit-learn`, `arch` and
`yfinance`, which aren't in `requirements.txt`.

**Frontend** (Node 22+):

```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

The desk UI currently runs on a fixed snapshot of the outlook in
[frontend/src/data/desk.ts](frontend/src/data/desk.ts) and doesn't call the API.
Edge, side and stake are recomputed in the browser, so changing bankroll or edge
buffer moves every figure.

## Automation

| Workflow | When | What it does |
|----------|------|--------------|
| [update_data.yml](.github/workflows/update_data.yml) | Daily, 10:00 UTC | Refreshes closes and Fear & Greed, loads CoinGecko into Neon if secrets are set, commits the CSVs |
| [outlook.yml](.github/workflows/outlook.yml) | Every 3 days, 12:00 UTC | Refreshes prices, stops if data is stale, writes and commits the report |
| [tests.yml](.github/workflows/tests.yml) | Every push and PR | Runs pytest |
| [deploy-frontend.yml](.github/workflows/deploy-frontend.yml) | Push to `main` touching `frontend/` | Builds the UI and publishes it to GitHub Pages |

## Caveats

- **Signals are only as good as the data.** A stale dataset produces edges that
  aren't there. The outlook workflow runs `scripts/data_status.py --strict` and
  refuses to publish if prices are out of date.
- **Not cleared for real money.** The gates in
  [trading/polytrading_signals.py](trading/polytrading_signals.py)
  (`CALIBRATION_VALIDATED`, `PAPER_TRADING_PASSED`) are both `False`. Stakes are for
  paper trading until calibration is validated and a live paper-trading run confirms
  the edge survives fees.
