# -Quantitative-Developer-Task
Quantitative Portfolio System — README

A full-stack platform for quant research, backtesting, sandbox deployment, and deterministic replication.
Combines multi-source market-data ingestion, a five-alpha library, walk-forward backtesting, deterministic replay/validation, and polished reporting — packaged as a reproducible Docker + CI workflow with a web dashboard (React + Tailwind) and a Python backend (FastAPI).

Quick summary

Purpose: manage the entire multi-asset, multi-timeframe quant workflow — research, experiments, live/sandbox monitoring, replication validation, and professional report export (15–20 pages).

Key capabilities:

Multi-source, time-normalized data handler with fallback & QA

Five alphas (mean-reversion, volatility-adjusted momentum, value+quality, breakout/trend, regime-switching)

Event-driven backtester with transaction cost modelling, HPT (Optuna), and Walk-Forward Optimization (WFO)

Deterministic replay engine that replays raw archived market data → backtest to perfect-match sandbox runs

Web UI: dashboards (portfolio, alphas, replication), file/Git integrations, report generator (PDF)

Tech stack (recommended): Next.js + React + Tailwind (frontend), FastAPI (backend), PostgreSQL / TimescaleDB, Redis, Kafka or Redis Streams, Docker/Kubernetes, MLflow/Optuna for MLOps.

Repo structure (suggested)
/repo-root
├─ /frontend                  # Next.js + React + Tailwind UI
├─ /backend                   # FastAPI app (API / replay / worker)
├─ /services
│   ├─ /data-ingest           # adapters for Binance/IBKR/Zerodha/Polygon/AlphaVantage
│   ├─ /alpha-engine          # stateless alpha modules (alpha_1..alpha_5)
│   ├─ /backtester            # event-driven backtesting & deterministic replay
│   ├─ /execution             # broker adapters & simulator
│   └─ /mlops                 # MLflow, Optuna experiments
├─ /docker                   # docker-compose / k8s manifests
├─ /scripts                  # scripts: replay.py, compare_results.py, generate_report.py
├─ /docs                     # design docs, runbooks
├─ /samples                  # sample data, example results.json, sample charts
└─ README.md

Getting started (local dev)

Prereqs: Docker & Docker Compose, Git, Node >=18, Python >=3.10

Clone

git clone <your-repo-url> quant-system
cd quant-system


Copy env templates

cp .env.example .env
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env


Edit .env (DB URL, Redis URL, MLflow server, broker sandbox keys). See docs/env.md for variables.

Start all services (development)

docker-compose up --build


Services started: Postgres/TimescaleDB, Redis, Kafka (optional), backend API, frontend dev server, mlflow server.

Open UI

Frontend: http://localhost:3000

FastAPI docs: http://localhost:8000/docs

MLflow UI: http://localhost:5000

Core workflows & commands
Run a backtest
# run inside backend container or use scripts/
python backend/run_backtest.py \
  --config configs/backtest/portfolio_config.yaml \
  --output output/backtests/run_2025-11-03.json

Start a sandbox run (connect to sandboxes)
python backend/sandbox_runner.py --config configs/sandbox/5-alpha-run.yaml
# logs: /var/log/quant/sandbox/YYYYMMDD/
# raw market data archived under: /data/raw/YYYYMMDD/

Produce deterministic replay

Ensure you have the exact raw archive (Parquet/CSV) saved from sandbox run.

Run replay:

python backend/replay.py --input /data/raw/2025-11-01.archive.parquet --seed 12345 --output /tmp/replay_run.json


Compare results with sandbox:

python scripts/compare_results.py --sandbox /data/logs/sandbox_results.json --replay /tmp/replay_run.json --out results/compare_report.json


Expected results.json format (single-file replication log):

{
  "portfolio_pnl": {
    "sandbox_pnl": 572.30,
    "backtest_pnl": 572.30,
    "pnl_match": "PASS"
  },
  "alphas": {
    "alpha_1_pairs": { "trades": 15, "pnl": 102.50, "match": "PASS", "analysis": "" },
    "alpha_2_breakout": { "trades": 8, "pnl": -30.10, "match": "PASS", "analysis": "" },
    "alpha_3_mtf": { "trades": 12, "pnl": 210.40, "match": "PASS", "analysis": "" },
    "alpha_4_multi_asset": { "trades": 3, "pnl": 301.00, "match": "PASS", "analysis": "" },
    "alpha_5_orderbook": { "trades": 55, "pnl": -11.50, "match": "FAIL", "analysis": "Mismatch in 2 trades due to L2 book update latency in sandbox vs. backtest sim." }
  }
}

How replication validation works

Immutable raw archive: every sandbox run must write a raw market-data archive (ticks, L2 snapshots where required), signals, order events and fills, plus environment metadata (tz, fees, lot sizes).

Replay mode: backtester consumes the raw archive in replay mode. The matching engine is deterministic (seedable RNG, fixed FIFO matching rules).

Comparison: compare_results.py performs per-trade matching and per-alpha/portfolio PnL comparison with tolerance thresholds (price rounding, commission rounding).

Root-cause analysis: mismatch entries in results.json should include reasons + suggested remediation (e.g., timezone misalignment, partial fills behavior, rounding/lot-size differences, L2 latency).

Generate the final PDF (report)

The repo contains scripts/generate_report.py which compiles:

architecture diagrams (SVG/PNG)

embedded quantstats charts (PNG)

results.json summary and replication analysis

Example:

python scripts/generate_report.py \
  --run results/compare_report.json \
  --backtest output/backtests/run_2025-11-03.json \
  --charts charts/ \
  --out /tmp/final_report.pdf


The script uses ReportLab by default. If you want exact HTML→PDF fidelity (with CSS), use scripts/html_to_pdf.sh with wkhtmltopdf or weasyprint (install required).

HPT & Walk-Forward Optimization (WFO)

HPT (Optuna + Ray Tune):

python backend/hpt_optuna.py --alpha alpha_1 --trials 120 --storage sqlite:///optuna.db


Results logged to MLflow (if MLflow configured).

WFO runner:

python backend/wfo_runner.py --config configs/wfo/portfolio_wfo.yaml


WFO produces in-sample / out-of-sample equity curves (saved to output/wfo/).

Frontend features

User auth with role-based permissions (Admin / Researcher / Reviewer)

Uploads: results.json, backtest artifacts, quantstats HTML/PNGs

GitHub integration: connect repo, auto-import latest notebooks & commits

Dashboards:

Portfolio (live P&L, exposure, drawdown)

Alpha pages (signal charts, parameter sets, HPT results)

Replication view: side-by-side sandbox vs replay, trade-level diffs

One-click export PDF that compiles selected artifacts

Security & secrets

Store broker keys / secrets in HashiCorp Vault (recommended) or cloud secret manager.

Never commit .env or key files.

Use role-based access controls in the web UI and enforce audit logs for all sensitive operations.

Rotate API keys periodically.

CI / CD

Recommended pipeline:

GitHub Actions: lint + unit tests + run short deterministic sandbox replay smoke test on PR

On main merge: build Docker images and push to registry; deploy via ArgoCD or Vercel for frontend

E2E test: run scripts/citest.sh which runs a short backtest + replay + compare

Troubleshooting checklist (when replication FAILs)

Confirm the exact raw archive used in replay is identical to the sandbox-run archive (checksum).

Check timezones: ensure all timestamps were normalized to UTC before replay.

Confirm fee/slippage/lot sizing models match sandbox configuration.

Verify the matching engine seed / FIFO rules are identical.

Look for partial fills: are they being treated the same (partial vs aggregated)?

If L2-based alpha fails: verify L2 snapshot frequency and orderbook reconstruction logic.

Re-run replay with verbose logging: python backend/replay.py --debug ...

Tests

Unit tests: pytest backend/tests (alpha unit tests, data handler)

Integration tests: pytest tests/integration (requires docker-compose services)

Replay smoke test (short run) in CI with sample archive.

Contribution guidelines

Use feature branches, open PRs.

Add tests for new alphas and data adapters.

Document new backtest parameters and expected results.json schema in docs/.

Run full CI before merging; any change touching determinism must include a replay smoke test proving no unintended divergence.

Roadmap (cutting-edge ideas)

LLM-based Replication Assistant: automatic natural-language summaries of results.json mismatches + remediation suggestions

Explainability: SHAP-based per-trade attribution dashboards

Adversarial scenario generator: synthetic flash crashes and latency spikes for stress testing

Plugin marketplace: sandboxed user-contributed alphas (WASM / gVisor)

Federated / privacy-preserving training where needed

Sample results.json (again, for convenience)

See section earlier — keep this standard. Use per-alpha entries with trades, pnl, match ("PASS"/"FAIL") and analysis.

License & contact

Suggested license: MIT (or choose a license suitable for your institution).

Contact / Maintainer: add your team email or GitHub org link here.
