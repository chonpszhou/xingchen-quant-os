<div align="center">

# Xingchen Quant OS

**A quantitative research and paper-trading operating system for people who are not quant professionals**

A-shares · HK · US · Crypto — spot, futures, ETFs, options and convertible bonds

Automatic data → automatic research → three parallel paper portfolios → risk control → push notifications

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Docker-lightgrey)]()
[![Dashboard](https://img.shields.io/badge/Dashboard-ZeroJS%20%E2%9C%93-brightgreen)]()
[![Backtest](https://img.shields.io/badge/Backtest-WalkForward%20%E2%9C%93-blueviolet)]()

</div>

---

## ✨ Highlights

- **Honest research discipline** — 16+ research reports, every one gated by the same pipeline (event study / IC → walk-forward, out-of-sample, with costs). No padding, no cherry-picking.
- **Three live paper portfolios** — convertible-bond double-low (live candidate), dual-momentum ETF, and inverse-volatility risk parity — each benchmarked, each with its own return / trend / stability profile.
- **v4 platform engine** — event-driven core (modelled on vnpy / freqtrade), strategy registry, automatic take-profit and stop-loss exits, SQLite trade and NAV ledger.
- **Absorbs paddy-quant-workbench** — options Gamma Exposure (GEX), parameter sweeps with anti-overfitting guards, multi-instrument spec engine, ATR stops, break-even trailing and Kelly sizing (the original repo is archived).
- **Fully automated** — launchd / Docker cron (daily full chain, hourly learning, weekly and monthly reports) with push straight to WeChat.
- **Zero-JS web dashboard** — opens in any browser; syncs to an Obsidian knowledge base; fully reproducible through Git.

## 🏗 Architecture

```mermaid
flowchart TB
    subgraph Control["Control plane"]
      WEB[Web dashboard · zero JS] --> API[/API/]
      CRON[Scheduled runs<br/>launchd / Docker cron] --> API
      PUSH[Push · WeChat PushPlus]
    end
    subgraph Platform["Platform layer"]
      ENG[MainEngine event bus]
      DS[DataService<br/>quotes / financials / options / convertibles]
      STR[Strategy registry<br/>double-low / dual-momentum / risk parity]
      RISK[RiskEngine<br/>drawdown / position / stop-loss]
      EXE[Executor<br/>Paper → QMT / Futu / OKX]
      BT[BacktestEngine<br/>same strategy code, backtested]
    end
    API --> ENG
    ENG --> STR --> RISK --> EXE
    DS --> STR
    ENG --> BT
    CRON --> PUSH
    WEB --> PUSH
```

## 📦 Feature overview

| Module | What it does |
|------|------|
| Data layer | A-shares 1,119 / HK 66 / US 65 / crypto 16 / futures 10 / convertibles 1,000+ / HK dividends, with automatic source fallback |
| Research layer | Factor evaluation, event studies, walk-forward, DSR gating — 16+ honest reports |
| Strategy layer | Convertible-bond double-low (credit-filtered), dual-momentum ETF, inverse-volatility risk parity — three paper portfolios running |
| Platform engine | Event-driven core, strategy registry, automatic exits, SQLite trade / NAV ledger |
| Options analysis | GEX snapshot (call wall, put wall, zero gamma) rendered on the dashboard |
| Parameter sweeps | Out-of-sample walk-forward ranking, held-out final validation, overfitting detection (`engine_cli --optimize`) |
| Instrument specs | Contract multiplier, margin, fees and shortability described once (`engine/instruments.py`) |
| Automation | launchd / Docker schedules: full chain, hourly learning, weekly and monthly reports, push |
| Dashboard | Zero-JS pages: overview, strategy, risk, health check, trades, console, quotes, learning, reports |
| Knowledge base | Obsidian sync: research dashboard, user manual, learning log, system status |
| Learning loop | Daily GitHub + RSS reading, hourly result cards (core idea → testable hypothesis) |

## 🚀 Quick start

### Option 1 — local (macOS)

```bash
git clone git@github.com:chonpszhou/xingchen-quant-os.git
cd xingchen-quant-os
pip install -r requirements.txt
python3 scripts/setup_wizard.py --auto   # install the schedules and re-check the setup
python3 scripts/run_all.py all           # full chain: data → signals → paper → summary
python3 scripts/acceptance_test.py       # 10 acceptance checks
python3 scripts/dashboard.py             # dashboard → http://127.0.0.1:8080
```

### Option 2 — Docker

```bash
docker compose build
docker compose up -d                      # built-in cron: daily / hourly / weekly / monthly
# dashboard http://localhost:8080 (bound to localhost only)
```

## 🖥 Web dashboard

`http://127.0.0.1:8080` — NAV of the three paper portfolios against their benchmarks, risk status, strategy health check (drawdown, rolling Sharpe, monthly heatmap), trade ledger, operations console (queue and cancel runs), watchlist, daily learning.

## 📚 Docs

The docs are written in Chinese; titles are listed in both languages.

| Document | Contents |
|------|------|
| [交付清单](docs/交付清单.md) Delivery checklist | Target → evidence, item by item (27 checks) |
| [用户操作手册](docs/用户操作手册.md) User manual | Beginner-friendly: install, routine, discipline, 30-day calendar |
| [平台架构设计](docs/平台架构设计.md) Platform architecture | The v4 engine design (modelled on vnpy / freqtrade) |
| [读懂模拟盘报告](docs/读懂模拟盘报告.md) Reading the reports | Monthly and risk metrics in plain language |
| [交易执行与风控退出](docs/交易执行与风控退出.md) Execution and exits | Order path and risk-control exits |
| [券商开户与接入指引](docs/券商开户与接入指引.md) Broker onboarding | Steps for live access via QMT / Futu / OKX |
| [系统总览](docs/系统总览.md) System overview | Architecture, strategy and risk on one page |

## 🧪 Testing and acceptance

```bash
python3 scripts/acceptance_test.py   # 10 checks: connection, engine parity, forward state machine,
                                      # risk, consistency, expectations, preview, summary, launchd, git
python3 scripts/engine_cli.py --strategy dual_momentum --mode backtest   # engine backtest
```

## ⚖️ Disclaimer

For study and research only — **this is not investment advice**. Every strategy should be validated on the paper portfolios first (three consecutive months beating its benchmark, with backtest and paper results agreeing) before live capital is considered. Markets carry risk.

---

<div align="center">

English · <a href="./README.zh.md">中文</a>

</div>
