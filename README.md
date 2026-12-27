# GitHub Auditor

**A repository-analysis service that turns public GitHub activity into inspectable signals.**

GitHub Auditor combines GitHub API data, local Git history analysis, rule-based detectors and AI-assisted explanations. The goal is to help developers investigate repository activity—not to make automated judgments about a person's ability or integrity.

[Dashboard](https://github-auditor-frontend.vercel.app) · [Frontend source](https://github.com/Gowtham232004/github-auditor-frontend) · [API source](https://github.com/Gowtham232004/github-auditor) · [Profile](https://github.com/Gowtham232004)

---

## What it does

- **Profile analysis** — retrieves public profile and repository information through the GitHub API.
- **Commit-pattern analysis** — inspects repository history for patterns that may deserve a closer look.
- **Seven heuristic detectors** — bulk uploads, burst activity, repository domination, generic messages, low activity, missing collaboration signals and suspicious timing.
- **AI-assisted explanations** — turns findings into readable summaries; the application also includes a non-AI fallback path.
- **Saved analysis history** — persists analysis data in SQLite.
- **Operational visibility** — rate limiting, structured logging, request timing and health endpoints.
- **Email reports** — report delivery is implemented through the email service module.
- **Container support** — a Python 3.11 Docker image is provided.

> **Interpretation matters:** detector output is heuristic evidence, not proof of misconduct, authorship, skill or intent. Legitimate workflows can produce unusual patterns. Review the underlying repositories and context before drawing conclusions.

## Architecture

```mermaid
flowchart LR
    U[Developer] --> W[Next.js dashboard]
    W -->|HTTP| A[FastAPI]
    A --> G[GitHub API client]
    A --> H[Git history analyzer]
    A --> D[(SQLite)]
    A --> M[AI-assisted insights]
    G --> R[Profile and repository data]
    H --> F[Heuristic findings]
    R --> D
    F --> D
    M --> O[Readable analysis response]
    D --> O
    O --> W
```

The frontend is maintained separately in [github-auditor-frontend](https://github.com/Gowtham232004/github-auditor-frontend).

## API surface

The FastAPI application exposes these routes (interactive documentation is available at `/docs` when the service is running):

| Route | Purpose |
|---|---|
| `GET /` | API metadata and endpoint index |
| `GET /health` | Basic health check |
| `GET /health/detailed` | Detailed process/health metrics |
| `GET /analyze/{username}` | Analyze a public GitHub profile |
| `POST /analyze-repo` | Analyze a repository's commit history |
| `GET /analyze-all/{username}` | Deeper profile analysis |
| `GET /analyze-ai/{username}` | AI-assisted profile analysis |
| `POST /email-report` | Send an analysis report |
| `GET /profile/{username}` | Read a stored profile analysis |
| `GET /repo-analyses/{username}` | Read stored repository analyses |
| `GET /history` | List analysis history |
| `GET /stats` | Database statistics |

Check `main.py` and `/docs` for the current request parameters and response schemas.

## Technology

| Area | Implementation |
|---|---|
| API | Python, FastAPI, Uvicorn |
| Git history | GitPython |
| GitHub integration | GitHub REST API |
| Persistence | SQLite |
| AI-assisted insights | OpenAI SDK / configured provider |
| Email | SendGrid and Resend integrations |
| Operations | Rate limiter, structured logger, health monitor |
| Runtime | Docker, Python 3.11 |

## Run locally

### Requirements

- Python 3.11+
- Git
- A GitHub personal access token is optional for public data, but helps with API rate limits.
- An AI provider key is required only for the corresponding AI-assisted functionality.
- Email provider credentials are required only if sending reports.

### 1. Clone and install

```bash
git clone https://github.com/Gowtham232004/github-auditor.git
cd github-auditor
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\\Scripts\\Activate.ps1
```

Install dependencies and start the API:

```bash
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Open [http://localhost:8000/docs](http://localhost:8000/docs).

### 2. Configure environment

The application reads settings from environment variables and a local `.env` file (loaded by `python-dotenv`). Common settings include:

| Variable | Purpose |
|---|---|
| `GITHUB_TOKEN` | Optional GitHub API authentication |
| `DATABASE_NAME` | SQLite database filename |
| `MAX_REPO_SIZE_MB` | Repository clone size limit |
| `MAX_REPOS_PER_ANALYSIS` | Repository analysis limit |
| `CLONE_TIMEOUT_SECONDS` | Git clone timeout |
| `RATE_LIMIT_PER_HOUR` | API request limit |
| `ENVIRONMENT`, `DEBUG_MODE`, `LOG_LEVEL` | Runtime and logging configuration |

AI and email provider variables depend on the selected integration; inspect `ai_insights.py` and `email_service.py` before configuring them. Never commit tokens, API keys or local `.env` files.

### 3. Run with Docker

```bash
docker build -t github-auditor .
docker run --rm -p 8000:8000 -e PORT=8000 github-auditor
```

The container starts Uvicorn and exposes the API on port 8000 by default.

## Repository layout

| File | Responsibility |
|---|---|
| `main.py` | FastAPI app, middleware and routes |
| `github_api.py` | GitHub profile/repository data access |
| `git_analyzer.py` | Git history and commit-pattern analysis |
| `ai_insights.py` | AI-assisted explanation layer |
| `database.py` | SQLite persistence |
| `rate_limiter.py` | Request rate control |
| `health_monitor.py` | Health and runtime counters |
| `logger.py` | Structured application logging |
| `email_service.py` | Report delivery integration |
| `config.py` | Environment-based configuration |

## Engineering notes

- Keep the heuristic findings explainable and traceable to observable repository signals.
- Treat API, Git clone, AI-provider and email-provider failures as separate failure domains.
- Use a token with the minimum permissions needed; public repository analysis does not require write access.
- Restrict CORS to trusted frontend origins before operating a public production deployment. The current API middleware is permissive and should be reviewed before production use.
- Do not use the score as a hiring decision or as a standalone measure of developer competence.

## Current limitations

- Signals can be noisy and context-dependent.
- Public activity does not reveal all private, offline or collaborative work.
- The project is an analysis aid, not a validated forensic or hiring assessment.
- Deployment configuration and provider credentials must be supplied by the operator.

## Author

**Gowtham M S** · [GitHub](https://github.com/Gowtham232004)
