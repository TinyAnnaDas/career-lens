# career-lens

A **Job/Career Intelligence AI Agent Platform** — upload your resume and a job description, get a match score, skill gap analysis, tailored cover letter, and semantic JD search. Powered by FastAPI, LangChain/LangGraph, OpenSearch, and GPT-4o.

---

## Features

- **Resume Analysis** — upload PDF, image, or paste raw text; AI extracts skills, experience, education
- **JD Analysis** — paste a job description; AI extracts required/preferred skills and responsibilities
- **Resume ↔ JD Matching** — get a match score (0–100), matched skills, missing skills, and recommendations
- **Cover Letter Generator** — AI agent writes a tailored cover letter from your resume + JD
- **Gap Analysis** — deep prioritized action plan to close skill gaps
- **Career Chat** — free-form career coaching agent
- **Semantic JD Search** — search indexed JDs by meaning using OpenSearch vector embeddings
- **Multi-modal** — accepts resume images via GPT-4o vision
- **MCP Server** — exposes all agents as tools for Claude or any MCP client
- **Observability** — Prometheus metrics + Grafana dashboard out of the box

---

## Tech Stack

| Layer         | Technology                                      |
|---------------|-------------------------------------------------|
| Backend       | FastAPI (async) + uvicorn                       |
| Agents        | LangChain + LangGraph                           |
| Document ingestion | LlamaIndex                                 |
| Vector DB     | OpenSearch (single-node Docker)                 |
| LLM           | OpenAI GPT-4o (chat + vision)                   |
| Embeddings    | OpenAI text-embedding-3-small                   |
| Monitoring    | Prometheus + Grafana                            |
| Containers    | Docker + Docker Compose                         |
| CI/CD         | GitHub Actions                                  |
| Testing       | pytest + pytest-asyncio                         |
| Config        | pydantic-settings                               |

---

## Quick Start

### Prerequisites
- Docker + Docker Compose
- Python 3.13+
- An OpenAI API key

### 1. Clone and configure

```bash
git clone https://github.com/your-username/career-lens.git
cd career-lens
cp .env.example .env
# Edit .env and set OPENAI_API_KEY
```

### 2. Start all services

```bash
docker compose up --build
```

| Service      | URL                          |
|--------------|------------------------------|
| API          | http://localhost:8000        |
| API Docs     | http://localhost:8000/docs   |
| OpenSearch   | http://localhost:9200        |
| Prometheus   | http://localhost:9090        |
| Grafana      | http://localhost:3000        |

Grafana default login: `admin` / `admin`

### 3. Run locally (without Docker)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

---

## API Reference

| Method | Endpoint                    | Description                          |
|--------|-----------------------------|--------------------------------------|
| GET    | `/api/health`               | Health check                         |
| POST   | `/api/resume/analyze`       | Analyze raw resume text              |
| POST   | `/api/resume/upload`        | Upload PDF/image, extract + analyze  |
| POST   | `/api/jd/analyze`           | Analyze raw JD text                  |
| POST   | `/api/jd/index`             | Index JD into OpenSearch             |
| POST   | `/api/match`                | Match resume vs JD → score + gaps    |
| POST   | `/api/agents/cover-letter`  | Generate tailored cover letter       |
| POST   | `/api/agents/gap-analysis`  | Deep gap analysis + action plan      |
| POST   | `/api/agents/chat`          | Free-form career agent chat          |
| POST   | `/api/search/jds`           | Semantic JD search via OpenSearch    |

Full interactive docs at `http://localhost:8000/docs`.

---

## Project Structure

```
career-lens/
├── backend/
│   ├── app/
│   │   ├── main.py          # App factory, lifespan, routers
│   │   ├── config.py        # Settings (pydantic-settings)
│   │   ├── api/routes/      # FastAPI routers per feature
│   │   ├── agents/          # LangChain/LangGraph agents
│   │   ├── core/            # LLM + embeddings clients
│   │   ├── indexing/        # OpenSearch + LlamaIndex pipeline
│   │   ├── models/          # Pydantic request/response models
│   │   └── mcp/             # MCP server
│   ├── tests/               # pytest test suite
│   ├── Dockerfile
│   └── pyproject.toml
├── docker-compose.yml
├── prometheus/prometheus.yml
├── grafana/provisioning/    # Auto-provisioned datasource + dashboard
├── .github/workflows/ci.yml
├── .env.example
├── PLAN.md
└── README.md
```

---

## Development

### Run tests

```bash
cd backend
pytest
```

### Lint

```bash
ruff check app tests
ruff format app tests
```

### Environment variables

See `.env.example` for all supported variables.

---

## MCP Integration

career-lens exposes a Model Context Protocol (MCP) server so Claude Desktop (or any MCP client) can call the agents as tools:

```json
{
  "mcpServers": {
    "career-lens": {
      "command": "python",
      "args": ["-m", "app.mcp.server"],
      "cwd": "/path/to/career-lens/backend"
    }
  }
}
```

Available MCP tools: `analyze_resume`, `analyze_jd`, `match_resume_to_jd`, `generate_cover_letter`, `gap_analysis`.

---

## Roadmap

- [x] Project scaffold + Docker Compose
- [ ] Agent + OpenSearch implementation (Session 2)
- [ ] MCP server + semantic search (Session 3)
- [ ] Full test suite + CI/CD polish + Grafana dashboard (Session 4)

---

## License

MIT
