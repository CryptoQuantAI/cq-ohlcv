# 🧭 cq-ohlcv  
### High-Performance OHLCV Downloader for Crypto Markets  
Part of the CryptoQuantAI ecosystem

`cq-ohlcv` provides a fast, unified, and developer-friendly interface for downloading, caching, and resampling OHLCV (Open-High-Low-Close-Volume) market data from top cryptocurrency exchanges.

Supported exchanges:
- Binance
- Bybit
- MEXC
- KuCoin
- OKX
- Coinbase
- CCXT fallback

This package powers all data retrieval for the full CryptoQuantAI ecosystem including indicators, backtesting, AI models, and automated trading.

---

## 🚀 FEATURES

- Ultra-fast OHLCV downloader with caching
- Multi-timeframe resampling (1m → 5m → 15m → 1h → 4h → 1d)
- Automatic retry & rate-limit handling
- Save datasets to CSV / Parquet / Feather
- Consistent OHLCV schema across all exchanges
- Simple Python API + command-line tool
- Strong error handling & data validation
- Automatic exchange detection

---

## 📦 INSTALLATION

```bash
pip install cq-ohlcv
```

Or install the full suite:

```bash
pip install cq-indicators cq-backtester cq-trader cq-aimodels
```

---

## 💡 QUICK START

### 1️⃣ Download market data

```python
from cq_ohlcv import OHLCV

df = OHLCV("BTCUSDT", timeframe="5m", exchange="binance").load()
print(df.tail())
```

---

### 2️⃣ Save to CSV

```python
OHLCV("ETHUSDT", "1h").save("data/eth_1h.csv")
```

---

### 3️⃣ Resample to higher timeframes

```python
df = OHLCV("BTCUSDT", "1m").load()
df_15m = OHLCV.resample(df, "15m")
```

Supported timeframes:
1m, 3m, 5m, 15m, 30m  
1h, 2h, 4h, 6h  
1d, 1w, 1M

---

## 🧰 COMMAND-LINE USAGE

Download OHLCV:

```bash
cq-ohlcv download BTCUSDT --tf 5m --exchange binance
```

Save to file:

```bash
cq-ohlcv save BTCUSDT --tf 1h --out ./data/btc_1h.csv
```

List supported exchanges:

```bash
cq-ohlcv exchanges
```

---

## 🧾 OUTPUT FORMAT

Columns:
timestamp, open, high, low, close, volume

Timestamp:
- UTC
- Milliseconds
- Helper converters included

---

## 🗂 FOLDER STRUCTURE

```
cq-ohlcv/
│
├── cq_ohlcv/
│   ├── __init__.py
│   ├── ohlcv.py
│   ├── downloader.py
│   │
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
```

---

## 📅 ROADMAP

- ✅ Parquet & Arrow format saving  
- ✅ Strong caching & retry system  
- 🔄 Real-time websocket streaming  
- 🔮 Futures & derivative OHLCV support  
- 🧩 Multi-exchange data aggregation  
- ⚙️ GPU-accelerated resampling (CuPy)  

---

## 🤝 CONTRIBUTING

We welcome contributions. Please follow:

- PEP8 + type hints  
- Black formatting  
- Clear docstrings  
- Meaningful PR titles  

---

## ⚖️ LICENSE

MIT License  
Free for personal and commercial use.

---

## 👨‍💻 MAINTAINED BY

CryptoQuantAI Development Team  
AI-Powered Trading Infrastructure
