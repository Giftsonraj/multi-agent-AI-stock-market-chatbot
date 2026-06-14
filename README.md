# Spiderweb — Multi-Agent Financial Intelligence System

A production-ready multi-agent system for real-time market analysis, scenario-based reasoning, and explainable outputs. Built with FastAPI (Python) + React (TypeScript).

## Architecture

```
User (React Chat + Lightweight Charts)
        ↓ WebSocket (live ticks) + REST (/chat)
FastAPI Backend
        ↓
AgentManager (Orchestrator)
        ├── MarketDataAgent       (non-LLM, real-time streaming)
        ├── TechnicalAnalysisAgent (LLM + indicators + structure detection)
        ├── NewsSentimentAgent     (LLM + dedupe + ranking)
        ├── FundamentalAnalysisAgent (LLM + red-flag scanner)
        ├── PortfolioExposureAgent  (non-LLM)
        ├── ExecutionMicrostructureAgent (non-LLM)
        ├── BacktestEvaluationAgent (non-LLM)
        ├── PredictionStrategyAgent (LLM, scenario generator)
        └── RiskComplianceAgent    (LLM + rules engine, safety gate)
        ↓
Shared MarketState (Redis hot) + StateTimeline (Postgres append-only)
```

## Quickstart

### 1. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt

# Copy env and add your keys
copy .env.example .env
# Edit .env: set LLM_API_KEY, MARKET_DATA_API_KEY, etc.

uvicorn app.main:app --reload --port 8000
```

### 2. Frontend

```bash
cd frontend
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### 3. (Optional) Redis + Postgres

```bash
# Redis (Docker)
docker run -d -p 6379:6379 redis:7

# Postgres (Docker)
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=password -e POSTGRES_DB=spiderweb postgres:16
```

Update `DATABASE_URL` in `backend/.env`.

## Environment variables

See `backend/.env.example` for all variables. Required for LLM:
- `LLM_API_KEY` — your OpenAI (or compatible) API key
- `LLM_MODEL` — e.g. `gpt-4.1`

## Running tests

```bash
cd backend
pip install pytest pytest-asyncio
pytest tests/ -v
```

## Product modes

| Mode | Data | Triggers |
|------|------|----------|
| Swing | 1D bars + news + fundamentals | Daily bar close, major news |
| Intraday | 1m–5m bars + microstructure | Bar close, volatility spike |
| Single symbol | Deep analysis | On demand |
| Watchlist | Two-stage scoring + LLM for top-K | On demand |

## Safety & compliance

Every output passes through:
1. **PolicyRulesEngineSubAgent** — deterministic checks (no advice, no certainty language, PII redaction)
2. **RiskComplianceAgent** — LLM rewrite if violations detected
3. **FinalSafetyVerifierSubAgent** — ensures disclaimer always present
4. **Output policy** (`app/policies/output_policy.py`) — hard-banned phrases + disclaimer check

## Disclaimer

This system is for educational and informational purposes only. It does not constitute financial advice. Always consult a qualified financial professional before making investment decisions.
