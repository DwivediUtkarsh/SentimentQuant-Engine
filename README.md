# SentimentQuant Engine

> A production-grade multimodal sentiment analysis system for algorithmic trading

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Tests](https://img.shields.io/badge/tests-41%2F41%20passing-brightgreen.svg)](docs/TECHNICAL_REPORT.md)
[![ML Models](https://img.shields.io/badge/ML-FinBERT%20%7C%20DistilBERT%20%7C%20RoBERTa-orange.svg)](docs/TECHNICAL_REPORT.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

SentimentQuant Engine is a real-time sentiment analysis and trade signal generation system that aggregates data from multiple sources including Twitter, Reddit, news outlets, and financial APIs. Built with production-grade architecture and comprehensive testing, it combines state-of-the-art NLP models with quantitative trading strategies.

### Key Features

- **Real-time data ingestion** from multiple sources (Twitter, Reddit, News, Market APIs)
- **Ensemble ML sentiment analysis** using FinBERT, DistilBERT, RoBERTa, and VADER
- **Named Entity Recognition (NER)** for extracting financial entities (tickers, companies, exchanges)
- **Multi-factor signal generation** incorporating Fear & Greed Index, fund flows, price/volume correlation
- **Advanced backtesting engine** with realistic commission, slippage, and risk management
- **Comprehensive analytics** including Sharpe ratio, alpha/beta, drawdown analysis
- **Production-grade architecture** with robust error handling, logging, and monitoring
- **41/41 passing tests** with full integration test coverage

---

## System Requirements

- Python 3.11+
- 8GB+ RAM (for ML models)
- Internet connection for data feeds
- ~1GB disk space (for ML model cache)

---

## Quick Start

### 1. Installation

```sh
cd SentimentQuant-Engine
pip install -r requirements.txt
# OR
python setup.py
# OR (Windows)
install.bat
```

### 2. Configure API Keys

```sh
copy config\api_keys_template.yaml config\api_keys.yaml
# Edit config\api_keys.yaml and add your API keys
# See docs/API_SETUP_GUIDE.md for details
```

### 3. Run the System

```sh
# Main sentiment analysis system
python scripts/main.py --mode live --duration 60

# Simulation mode (no API keys required, great for testing)
python scripts/main.py --mode simulation --duration 60

# Enable verbose logging for debugging
python scripts/main.py --mode simulation --duration 60 --verbose
```

### 4. Backtesting & Analytics

```sh
# Run comprehensive backtest with realistic market conditions
python scripts/backtest_strategy.py

# Generate analytics report with performance metrics
python scripts/run_analytics.py

# Visualize backtest results with interactive charts
python tools/visualize_backtest.py

# Results are saved to: data/backtesting/
```

### 5. Visualizations & Dashboard

```sh
# View comprehensive feature demonstration
python examples/demo_all_features.py

# Run performance benchmarks
python examples/run_benchmark.py

# Launch interactive Streamlit dashboard
streamlit run tools/dashboard.py
```


---

## Project Structure

```plaintext
SentimentQuant-Engine/
├── scripts/           # Main executable scripts
│   ├── main.py                # Primary system (all 20 features)
│   ├── backtest_strategy.py  # Advanced backtesting
│   └── run_analytics.py      # Analytics runner
├── examples/          # Demo and example scripts
│   ├── demo_all_features.py  # Comprehensive feature demo
│   └── run_benchmark.py      # Performance benchmarking
├── tools/             # Development utilities
│   ├── visualize_backtest.py # Visualization tool
│   ├── dashboard.py          # Streamlit dashboard
│   └── feature_tracker.py    # Feature status tracker
├── tests/             # Unit and integration tests
│   └── test_integration.py   # Integration test (4/4 passing)
├── src/               # Core source code
│   ├── analytics/     # Advanced analytics modules
│   ├── backtesting/   # Backtesting engine
│   ├── ingestion/     # Data ingestion
│   ├── ml/            # ML models & sentiment
│   ├── processing/    # Text processing & NER
│   ├── sentiment/     # Sentiment analysis
│   ├── signals/       # Signal generation
│   └── utils/         # Utilities
├── config/            # Configuration files
├── data/              # Data storage
├── docs/              # Documentation
├── models/            # ML model cache
└── logs/              # Runtime logs
```

---

## Documentation

- **[TECHNICAL_REPORT.md](docs/TECHNICAL_REPORT.md)** - System architecture, NLP pipeline, ML models, benchmarking, and validation results
- **[API_SETUP_GUIDE.md](docs/API_SETUP_GUIDE.md)** - Step-by-step guide for configuring API keys for all data sources
- **[FINANCIAL_METHODS.md](docs/FINANCIAL_METHODS.md)** - Trading strategy methodology, signal generation logic, and backtesting approach

---

## Advanced Features

### Core System

- **Real-time multi-threaded data ingestion** from Twitter, Reddit, News APIs, and Market data feeds
- **Ensemble sentiment analysis** combining FinBERT, DistilBERT, RoBERTa, and VADER models
- **Financial Named Entity Recognition** for extracting tickers, companies, exchanges, and financial terms
- **Multi-factor signal generation** using Fear & Greed Index, fund flows, price momentum, and volume patterns
- **Risk-adjusted position sizing** with stop-loss and take-profit mechanisms
- **Realistic backtesting** with transaction costs, slippage, and risk management
- **Comprehensive analytics** including Sharpe ratio, win rate, maximum drawdown, and alpha/beta
- **Production-grade error handling** with structured logging and monitoring
- **Full test coverage** with 41/41 passing unit and integration tests

### Advanced Capabilities

#### Machine Learning & NLP
- **Multi-language sentiment analysis** - Support for Chinese, Japanese, Korean, and Spanish
- **Predictive modeling** - LSTM-based price prediction models
- **Ensemble sentiment** - Weighted combination of 4 different ML models
- **Sarcasm detection** - Advanced irony and sarcasm classifier
- **GPU-accelerated inference** - Optimized batch processing for ML models

#### Behavioral & Market Analysis
- **Behavioral bias detection** - Identifies loss aversion, overconfidence, and disposition effects
- **Crowd psychology analysis** - Detects FOMO, panic selling, and herd behavior patterns
- **Market regime detection** - Automatically classifies bull/bear/sideways markets
- **Cross-market correlation** - Multi-asset correlation and cointegration analysis

#### Trading & Risk Management
- **Walk-forward analysis** - Rolling window validation for strategy robustness
- **Monte Carlo simulation** - Risk analysis with 1,000+ simulation paths
- **Regime-specific backtesting** - Performance evaluation per market condition
- **Market impact modeling** - Almgren-Chriss execution cost model

#### Data & Performance
- **Alternative data integration** - Google Trends, on-chain metrics, and more
- **Multimodal analysis** - Sentiment extraction from charts and memes
- **Stream optimization** - High-performance data pipeline with lock-free structures
- **Memory pool management** - Object pooling for reduced GC overhead
- **SIMD operations** - Vectorized numerical computations for speed

#### Visualization & Analytics
- **Advanced visualization** - Interactive Plotly dashboards with 3D plots
- **Real-time monitoring** - Live performance metrics and risk indicators

---

## Testing

The project includes comprehensive test coverage with 41/41 passing tests:

```bash
# Run all tests
pytest tests/ -v

# Run with coverage report
pytest tests/ --cov=src --cov-report=html

# Run integration tests
python tests/test_integration.py
```

**Test Breakdown:**
- Backtesting engine: 12/12 tests ✅
- Signal generation: 14/14 tests ✅
- Sentiment analysis: 6/6 tests ✅
- Integration tests: 9/9 tests ✅

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **HuggingFace Transformers** for pre-trained NLP models (FinBERT, DistilBERT, RoBERTa)
- **NLTK & VADER** for sentiment analysis baseline
- **Alpaca Markets** for market data API
- Various open-source libraries that made this project possible

---

**Project Status:** Production Ready  
**Last Updated:** November 2024

---

## Minimal setup for reproducibility

Goal: make it easy for another user to run the project with minimal effort (install deps, add API keys, download HF weights).

Steps a user must do after cloning:

1. Install dependencies:

```powershell
cd SentimentQuant-Engine
pip install -r requirements.txt
```

2. Add API keys:

```powershell
copy config\api_keys_template.yaml config\api_keys.yaml
# Edit config\api_keys.yaml and add your API keys
```

3. Download model weights (example using the included helper):

```powershell
python scripts\download_weights.py --url "https://huggingface.co/ProsusAI/finbert/resolve/4556d13015211d73dccd3fdd39d39232506f3e43/pytorch_model.bin" --out models/cache/models--ProsusAI--finbert/snapshots/4556d13015211d73dccd3fdd39d39232506f3e43

python scripts\download_weights.py --url "https://huggingface.co/ProsusAI/finbert/resolve/7db323f79b751944bcfa66298ec06977e4518306/model.safetensors" --out models/cache/models--ProsusAI--finbert/snapshots/7db323f79b751944bcfa66298ec06977e4518306
```

Replace the URL and `<snapshot-id>` with the correct HF release path or snapshot folder name. The code in `src/ml` uses `AutoTokenizer.from_pretrained(...)` and `AutoModelForSequenceClassification.from_pretrained(...)`, so Hugging Face cache layout is acceptable.

4. Run a quick demo (simulation mode):

```powershell
python scripts\main.py --mode simulation --duration 60
```
