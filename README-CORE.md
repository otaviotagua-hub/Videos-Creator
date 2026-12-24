# Videos Creator — Core Engine

Cloud-first foundation for an AI-assisted video production platform.

## Current status

Phase 1 establishes a minimal FastAPI service, environment-based configuration, health checks, tests, and architecture documentation. Model providers, databases, queues, GPU workers, and publishing integrations are intentionally not connected yet.

## Start locally

    cd backend
    python -m venv .venv
    source .venv/bin/activate
    pip install -e ".[dev]"
    uvicorn app.main:app --reload

See docs/DEVELOPMENT.md and docs/ARCHITECTURE.md.
