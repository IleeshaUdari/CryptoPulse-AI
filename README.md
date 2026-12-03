# CryptoPulse AI — Crypto Market & LLM Intelligence Terminal

Full-stack cryptocurrency market intelligence platform combining real-time **CoinGecko** telemetry, a **FastAPI** async API gateway, **LangChain + Pydantic v2** structured LLM insights (OpenAI / Ollama), and an interactive **Streamlit** dashboard.

## Features
- **FastAPI Async Backend (`main.py`)**: `/health`, `/crypto/markets`, and `/crypto/insights` endpoints with a 30s TTL market cache and CORS middleware.
- **Structured LLM Outputs (`crypto_models.py`)**: Strict Pydantic v2 schemas (`CryptoAnalysisResponse`, `CoinMarketAnalysis`, `MarketFactor`) with sentiment classification and confidence-scored insights.
- **Interactive Streamlit Terminal (`app.py`, `ui_engine.py`)**:
  - Live ticker strip & 7-day sparklines
  - AI Intelligence Matrix with sentiment filtering & search
  - Market Analytics Studio & comparative screener
  - Interactive Portfolio & Risk Simulator
  - Architecture & live JSON API inspector with quantitative fallback

## Quick Start (PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Add your OPENAI_API_KEY in .env (or use Ollama / Demo fallback)
.\start_dashboard.ps1
```
