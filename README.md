cq-ohlcv
High-Performance OHLCV Downloader for Crypto Markets
Part of the CryptoQuantAI Trading Ecosystem

cq-ohlcv provides a fast, reliable, and unified interface for downloading OHLCV (Open-High-Low-Close-Volume) data from major cryptocurrency exchanges.

Supported exchanges:
- Binance
- Bybit
- MEXC
- KuCoin
- OKX
- Coinbase
- CCXT fallback

This package powers all data retrieval for the full CryptoQuantAI ecosystem including backtesting, indicators, AI models, and automated trading.

============================================================
FEATURES
============================================================

- Ultra-fast OHLCV downloader with caching
- Multi-timeframe resampling (1m → 5m → 15m → 1h → 4h → 1d)
- Automatic retry, backoff, and rate-limit handling
- Save to CSV, Parquet, Feather
- Automatic dataset versioning and folder structure
- Normalized output columns across all exchanges
- Simple Python API + CLI tool
- Automatic exchange selection

============================================================
INSTALLATION
============================================================

pip install cq-ohlcv

Or install the full ecosystem:
pip install cq-indicators cq-backtester cq-trader cq-aimodels

============================================================
QUICK START
============================================================

Download latest OHLCV:

from cq_ohlcv import OHLCV

df = OHLCV("BTCUSDT", timeframe="5m", exchange="binance").load()
print(df.tail())

------------------------------------------------------------
Save to CSV:
------------------------------------------------------------

OHLCV("ETHUSDT", "1h").save("data/eth_1h.csv")

------------------------------------------------------------
Resample to higher timeframes:
------------------------------------------------------------

df = OHLCV("BTCUSDT", "1m").load()
df_15m = OHLCV.resample(df, "15m")

Supported timeframes:
1m, 3m, 5m, 15m, 30m
1h, 2h, 4h, 6h
1d, 1w, 1M

============================================================
CLI USAGE
============================================================

Download:
cq-ohlcv download BTCUSDT --tf 5m --exchange binance

Save:
cq-ohlcv save BTCUSDT --tf 1h --out ./data/btc_1h.csv

List supported exchanges:
cq-ohlcv exchanges

============================================================
OUTPUT FORMAT
============================================================

Columns:
timestamp, open, high, low, close, volume

Timestamp:
- UTC
- Milliseconds
- Helper converters included

============================================================
FOLDER STRUCTURE
============================================================

cq-ohlcv/
│
├── cq_ohlcv/
│   ├── __init__.py
│   ├── ohlcv.py
│   ├── downloader.py
│   ├── exchanges/
│   │   ├── base_exchange.py
│   │   ├── binance.py
│   │   ├── bybit.py
│   │   ├── mexc.py
│   │   ├── kucoin.py
│   │   ├── okx.py
│   │   ├── coinbase.py
│   │   ├── ccxt_fallback.py
│   │
│   ├── utils/
│   │   ├── resample.py
│   │   ├── cache.py
│   │   ├── time.py
│   │   ├── save.py
│
├── tests/
├── examples/
└── README.md

============================================================
ROADMAP
============================================================

- Parquet & Arrow saving (done)
- Realtime websocket streaming
- Futures OHLCV support
- Multi-exchange aggregation
- GPU-accelerated resampling

============================================================
CONTRIBUTING
============================================================

Contributions welcome.

Follow:
- PEP8 + type hints
- Black formatting
- Good docstrings

============================================================
LICENSE
============================================================

MIT License — Free for commercial and personal use.

============================================================
MAINTAINED BY
============================================================

CryptoQuantAI Development Team
AI-Powered Trading Infrastructure
