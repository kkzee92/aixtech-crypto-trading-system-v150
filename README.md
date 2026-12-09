# AIxTech Crypto Trading System v150

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (incl. TEMA proxy, DPO proxy, enhanced multi-horizon 8-period ROC, adaptive regime weighting, refined indicators from prior versions including Fisher Transform, Mass Index, Coppock, KST, Force Index, Ultimate Oscillator, CMO), and strengthened zero-trust cyber and data security architecture with dedicated security module for redaction (incl. wallets/txs/seeds/private keys), entropy, HMAC rotation sim with timestamp and nonce, Merkle audits, differential privacy noise sim, multi-stat + kurtosis + skewness + correlation + z-score + autocorrelation anomaly detection, audit chaining, rate limit sim, and AI-agent harness principles for safe development.

**Disclaimer:** Research and educational purposes only. No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Builds on previous versions (v11–v149) and the AI coding-agent harness from [zeekiankok92/aixtech-agent-harness-demo](https://github.com/zeekiankok92/aixtech-agent-harness-demo). Features:

- Asset-class specific strategies: Majors (BTC/ETH), Large Alts, DeFi tokens, Stablecoins, High-Volatility alts, Perpetual Futures, with refined thresholds and dynamic weights
- Advanced multi-factor signals with TEMA and DPO proxies for better trend following and cycle detection, plus multi-period regime detection
- Adaptive sizing based on volatility targeting, regime, trend strength, anomalies (z-score + kurtosis + skewness + indicator disagreement + autocorr), multi-horizon agreement, Hurst, and asset class
- Advanced risk gates with anomaly veto and multi-stat detection
- Zero-trust security enhancements including redaction, entropy checks, simulated Merkle, HMAC rotation via dedicated module, DP noise, audit chaining, rate limiting simulation
- Synthetic data mode by default

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
```

## Security
See SECURITY.md and src/crypto_trading/security.py. Paper-only; no live keys or execution.

## Licence
MIT
