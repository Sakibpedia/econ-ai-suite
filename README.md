# Econ-AI Suite — complete project

A complete, offline, auditable economics software suite built by
**S M Nazmuz Sakib <sakibpedia@gmail.com>** and released under the MIT License.

This repository is the **project hub**. It documents the applications, their
releases, architecture, roadmap and use cases. The working code lives in the
25 repositories linked below; each has its own source, tests, media and
standalone Windows executable.

## Status

- **5 complete applications** with GUI, CLI, batch processing and HTML reports
- **24 analytical engines** (bundled across the five applications)
- **20 single-purpose tools** retained for focused use
- **55 automated tests** across the applications, plus an end-to-end playtest
- **25 releases** published on GitHub with `.exe`, `hero.png`, `demo.mp4` and docs

## The five applications

| Application | Repository | Contents | Latest release |
|---|---|---|---|
| [Econometrics Workbench](https://github.com/Sakibpedia/econometrics-workbench) | econometrics-workbench | 5 modules: regression, causal impact, panels, cointegration, forecasting | [v1.1.1](https://github.com/Sakibpedia/econometrics-workbench/releases/tag/v1.1.1) |
| [Macro & Policy Lab](https://github.com/Sakibpedia/macro-policy-lab) | macro-policy-lab | 6 modules: inflation, labour, growth, fiscal, monetary, exchange rates | [v1.1.1](https://github.com/Sakibpedia/macro-policy-lab/releases/tag/v1.1.1) |
| [Market & Welfare Studio](https://github.com/Sakibpedia/market-welfare-studio) | market-welfare-studio | 5 modules: elasticity, concentration, welfare, trade gravity, input-output | [v1.1.1](https://github.com/Sakibpedia/market-welfare-studio/releases/tag/v1.1.1) |
| [Inequality & Data Studio](https://github.com/Sakibpedia/inequality-data-studio) | inequality-data-studio | 4 modules: Gini, poverty, HDI, data cleaning | [v1.1.1](https://github.com/Sakibpedia/inequality-data-studio/releases/tag/v1.1.1) |
| [Risk & Investment Studio](https://github.com/Sakibpedia/risk-investment-studio) | risk-investment-studio | 4 modules: cost-benefit, risk, portfolio, stress testing | [v1.1.1](https://github.com/Sakibpedia/risk-investment-studio/releases/tag/v1.1.1) |

## The 20 focused tools

The original tool repositories remain available for users who need a single
calculation: causal-impact, regression-desk, causal-impact, time-series-forecaster, cointegration-lab, panel-data-analyzer, inflation-monitor, labor-market-analyzer, growth-accounting, fiscal-sustainability, monetary-policy-sim, exchange-rate-lab, trade-gravity, market-structure, welfare-economics, gini-inequality, input-output, cost-benefit, risk-econometrics, econ-data-cleaner.

Each tool has a `v1.0.0` release with a standalone Windows executable,
a hero image and a demo video.

## Quick start

Download the `.exe` from the relevant application release page and either
double-click it for the desktop GUI or run it from a terminal:

```powershell
.\econometrics-workbench.exe --version
.\econometrics-workbench.exe list
.\econometrics-workbench.exe self-test
.\econometrics-workbench.exe run regression_desk examples/regression_desk.json --report briefing.html
```

From source:

```powershell
git clone https://github.com/Sakibpedia/econometrics-workbench.git
cd econometrics-workbench
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
econometrics-workbench gui
```

## Project structure

- `README.md` — this overview
- `docs/ARCHITECTURE.md` — design, module boundaries and data flow
- `docs/USE_CASES.md` — ten workflows shared by all applications
- `docs/ROADMAP.md` — shipped and planned work
- `docs/RELEASES.md` — release inventory
- `docs/CONTRIBUTING.md` — how to extend the suite
- `LICENSE` — MIT, copyright S M Nazmuz Sakib <sakibpedia@gmail.com>

## Design principles

1. **Offline first.** No API keys, cloud services or network calls in any analytical engine.
2. **Auditable math.** Every statistic is a short deterministic function in `engines.py`.
3. **Plain-language insight.** A rules-based narrator explains each numerical result.
4. **Reproducible output.** JSON results and self-contained HTML/SVG reports are stable.
5. **One framework, many domains.** Applications differ only in their bundled engines.

## Licence

MIT. Copyright (c) 2026 S M Nazmuz Sakib <sakibpedia@gmail.com>.
