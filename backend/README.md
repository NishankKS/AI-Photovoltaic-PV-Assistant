# KI-PV-Assistent — Backend (FastAPI)

Source-based PV assistant. See the [root README](../README.md) for an overall overview, setup, and
architecture.

```bash
uv venv && uv pip install -e .
cp .env.example .env            # runs as-is; ENABLE_LLM defaults to false (no key needed)
uv run uvicorn app.main:app --reload --port 8000
uv run pytest
```

Endpoints: `/health` `/rules` `/context` `/assess` `/configure` `/answer` `/vision/roof`.
