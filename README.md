# Chennai 22K Gold Pro

An installable, offline-aware Progressive Web App (PWA) for tracking official **Chennai 22K and 24K gold rates** (MJDMA benchmark), cross-checked against GoodReturns and IBJA, with quantitative analytics and a gold savings scheme calculator.

🌐 **Live App**: [https://subramanillrs.github.io/22k-Pro/](https://subramanillrs.github.io/22k-Pro/)

---

## Features

- **Multi-Source Chennai Benchmark**: Tracks official 22K/24K per-gram and 8g (sovereign) prices across LiveChennai (MJDMA), GoodReturns, and IBJA with spread and verification tracking.
- **Intraday Session Fixes**: Morning (AM) and Evening (PM) fix timestamps and history since August 2023.
- **Quantitative Analytics & Signals**: Volatility, VaR, drawdown, regional Tamil Nadu basis parity, Sowcarpet wholesale vs. T. Nagar retail spreads, and technical signals (`data/quant_metrics.json`, `data/signals.json`).
- **Gold Scheme Calculator (`engine/`)**: Python and JavaScript calculators comparing weight-accumulation schemes, cash-bonus schemes, and coin SIPs with XIRR analysis.
- **Interactive Price Chart & Tools**: Multi-range spline chart, jewellery bill calculator, portfolio & ROI tracker (with sanitized backup import/export), custom price target alerts, CSV export, and Web Audio chime (`gold-chime.js`).
- **Offline-Aware PWA (`sw.js`)**: Fast network-first caching with timeout fallbacks (`gold22k-shell-v10`).

---

## Structure

```text
22k-Pro/
├── .github/workflows/main.yml     # Automated 5-min window + hourly monitoring
├── data/                          # Published live, history, IBJA, quant & signal JSONs
├── engine/
│   ├── gold_scheme_calculator.js  # Browser/JS scheme comparator
│   └── gold_scheme_calculator.py  # Python scheme & XIRR backtest engine
├── tests/                         # Python & JS regression suites
├── index.html                     # Single-file PWA shell
├── gold-chime.js                  # Web Audio API chime module
├── sw.js                          # Offline Service Worker
├── update_gold.py                 # Multi-source ingestion & quant pipeline
├── check_history_gaps.py          # Historical dataset integrity auditor
├── backfill_history.py            # Historical backfill utility
└── DESIGN.md                      # Visual & design notes
```

---

## Verification & Testing

```bash
# Audit historical dataset integrity
python3 check_history_gaps.py data/history.json

# Run gold scheme quantitative tests
python3 tests/test_gold_scheme.py

# Run pipeline regression tests (requires requests, beautifulsoup4)
python3 tests/test_pipeline.py

# Run JavaScript tests (Node.js)
node tests/test_auto_trigger.js
node tests/test_live_decoupling.js
node tests/test_sw.js
node tests/test_ui_fixes.js
```

---

## License

MIT
