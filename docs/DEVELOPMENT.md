# Development

Requires Python 3.11 or newer.

## Run the backend

From the repository root:

    cd backend
    python -m venv .venv
    source .venv/bin/activate
    pip install -e ".[dev]"
    uvicorn app.main:app --reload

On Windows PowerShell, activate with:

    .venv\\Scripts\\Activate.ps1

## Checks

- Liveness: http://localhost:8000/health/live
- Readiness: http://localhost:8000/health/ready
- API docs: http://localhost:8000/docs

Run tests and lint from backend:

    pytest
    ruff check .

Copy the root .env.example to .env only for local overrides. Never commit .env.
