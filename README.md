# Grospector Nautilus Trader

Grospector is an experimental trading toolkit built on the [Nautilus Trader](https://nautilus-trader.org/) framework.
It aims to streamline **backtesting with real market data** and pave the way for eventual live trading deployments.

> **Risk Disclaimer:** Trading cryptocurrencies involves substantial risk, and backtested performance does **not** guarantee future results. Use at your own risk.

## Features
- Historical backtesting using real exchange data (e.g., BTC/USDT).
- Modular pipelines for data ingestion, strategy evaluation, and performance reporting.
- Hooks for extending toward live trading with supported crypto exchanges.

## Prerequisites
- Python 3.10+
- [Nautilus Trader](https://nautilus-trader.readthedocs.io/) installed (source or `pip`).
- Exchange data (CSV or Parquet) for desired markets. Public datasets can be sourced from providers like Binance, Bitstamp, or [CCXT](https://github.com/ccxt/ccxt).

## Installation

```bash
# clone repository
git clone https://github.com/your-username/Grospector_Nautilus-Trader.git
cd Grospector_Nautilus-Trader

# create and activate virtual env
python -m venv .venv
source .venv/bin/activate

# install dependencies
pip install -r requirements.txt   # include Nautilus Trader here
```

## Configuration
1. Copy `config/example.yaml` to `config/config.yaml`.
2. Fill in:
   - Paths to historical data files.
   - Strategy parameters (e.g., moving‑average windows).
   - Exchange API keys for live trading (leave blank for backtests).

## Backtesting Workflow

```bash
python scripts/run_backtest.py \
  --config config/config.yaml \
  --start 2021-01-01 \
  --end   2021-06-01
```

Outputs:
- Equity curve, trade log, and performance metrics (e.g., Sharpe, max drawdown).
- Optional: store results in `results/`.

## Live Trading (Optional & Experimental)
1. Ensure API keys are configured.
2. Switch execution mode:
   ```bash
   python scripts/run_live.py --config config/config.yaml
   ```
3. Monitor logs and exchange positions carefully.

**Always** test strategies thoroughly in backtests or paper trading before risking real capital.

## Contributing
1. Fork the repo and create a feature branch.
2. Add tests/fixtures if modifying core logic.
3. Submit a pull request with a clear summary.

## License
MIT (update if different).

## Security & Legal
- Secure API keys in environment variables or encrypted files.
- This project provides **no** guarantee of profit and should not be used without thorough due diligence.
- Comply with local laws and exchange terms when live trading.

Happy coding and safe trading!

