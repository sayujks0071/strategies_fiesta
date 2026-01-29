# Strategies Fiesta

A collection of trading strategies for OpenAlgo platform, including MCX commodity strategies, NSE equity strategies, and utility modules.

## Overview

This repository contains production-ready trading strategies and supporting utilities for algorithmic trading on Indian markets (NSE, MCX) via OpenAlgo.

## Structure

```
strategies_fiesta/
├── scripts/              # Strategy implementations
│   ├── mcx_*.py         # MCX commodity strategies
│   ├── advanced_*.py    # Advanced ML/AI strategies
│   └── supertrend_*.py  # Technical indicator strategies
├── utils/                # Shared utilities
│   ├── trading_utils.py  # API client, position manager, market utilities
│   ├── backtest_engine.py
│   └── symbol_resolver.py
├── examples/             # Example strategies
├── tests/                # Unit tests
└── state/                # Strategy state files (gitignored)
```

## MCX Strategies

- **MCX Global Arbitrage**: Arbitrage between MCX and global commodity prices
- **MCX Commodity Momentum**: Momentum-based trading for MCX commodities
- **MCX Advanced/Elite/Neural/Quantum**: Advanced ML-based strategies
- **MCX Clawdbot**: Clawdbot pattern recognition
- **Crude Oil / Natural Gas**: Commodity-specific strategies

## NSE Strategies

- **Advanced ML Momentum**: ML-based momentum with relative strength
- **AI Hybrid Reversion Breakout**: AI-enhanced mean reversion
- **SuperTrend VWAP**: SuperTrend indicator with VWAP deviation
- **BankNifty Mean Reversion**: Mean reversion for BankNifty

## Quick Start

1. **Install dependencies**:
```bash
pip install pandas numpy httpx pytz
```

2. **Set environment variables**:
```bash
export OPENALGO_APIKEY="your_api_key"
export OPENALGO_HOST="http://127.0.0.1:5001"
export SYMBOL="NIFTY"  # or MCX symbol
```

3. **Run a strategy**:
```bash
python scripts/advanced_ml_momentum_strategy.py --symbol NIFTY --api_key $OPENALGO_APIKEY
```

## Strategy Features

- ✅ Market hours detection
- ✅ Position management with state persistence
- ✅ Retry logic with exponential backoff
- ✅ Error handling and logging
- ✅ Symbol normalization (NIFTY50 → NIFTY, etc.)
- ✅ Exchange-aware data fetching (NSE_INDEX for indices)

## Utilities

### `trading_utils.py`
- `APIClient`: OpenAlgo API wrapper with retry logic
- `PositionManager`: Persistent position tracking
- `is_market_open()`: Market hours checker
- `calculate_intraday_vwap()`: VWAP calculation

### `backtest_engine.py`
- Simple backtesting framework
- Walk-forward optimization support

### `symbol_resolver.py`
- Symbol resolution for futures/options
- Exchange mapping

## Requirements

- Python 3.12+
- OpenAlgo server running (port 5001 or 5002)
- Valid OpenAlgo API key
- Broker authentication configured

## Notes

- Strategies use environment variables for configuration
- State files are stored in `state/` directory (gitignored)
- Logs are written to `logs/` directory
- All strategies support command-line arguments for flexibility

## License

See parent repository for license information.
