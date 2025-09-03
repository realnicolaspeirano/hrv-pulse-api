# HRV Pulse API (Setup Phase)

Ziel: DevOps-Basics lernen. Dieses Repo enthält Setup, Tests, Linting und CI.
FastAPI-Code kommt im nächsten Schritt.

## Lokale Einrichtung
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install pre-commit pytest
pre-commit install
pre-commit run --all-files
pytest -q

## Branching & Commits
- Trunk-based: main stabil, Features auf kurzen Branches.
- Conventional Commits: z. B. chore: add repo hygiene, test: add sanity test.

## CI
- GitHub Actions: Lint (ruff/format) + Tests.
