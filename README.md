# caveman-agent

> **🪨 Live demo:** https://caveman-agent-768432456747.us-central1.run.app
> Open the URL → chat UI loads → paste any verbose paragraph and the agent crushes it into terse, ALL-CAPS, technically-faithful grunts. First request may cold-start (~5–10s); subsequent ones are fast.

A production-deployed Google ADK agent that compresses verbose technical text into terse caveman grunts while preserving every technical term, error code, file name, and identifier.

**Stack**
- Google ADK (Agent Development Kit) — `Agent` + `App` definitions
- Gemini 2.5 Flash via **Vertex AI** (workload-identity auth — no API keys in production)
- Built-in `google_search` tool for live facts / current events
- FastAPI + Uvicorn (auto-mounted by ADK)
- Cloud Run (scale-to-zero, 4 GiB) with Cloud Build source-to-container deploys
- ADK eval framework — 6 cases, 5 rubrics (LLM-as-judge), 5/6 passing

## Architecture

```mermaid
flowchart LR
    User([👤 User Browser<br/>Chat UI])
    Caveman[🪨 caveman-agent<br/>Cloud Run · ADK<br/>Gemini 2.5 Flash<br/>Tools: search, oracle]
    Oracle[🔮 oracle-agent<br/>Cloud Run · ADK<br/>Gemini 2.5 Flash<br/>Pure A2A server]
    Vertex[(Vertex AI<br/>Gemini API)]
    Telemetry[(Cloud Trace<br/>Cloud Logging<br/>Cloud Monitoring)]

    User -->|HTTPS · SSE| Caveman
    Caveman -->|JSON-RPC · A2A| Oracle
    Caveman -->|workload identity| Vertex
    Oracle -->|workload identity| Vertex
    Caveman -.->|OpenTelemetry| Telemetry
    Oracle -.->|OpenTelemetry| Telemetry

    style User fill:#1a2840,stroke:#4a5d8a,color:#fff
    style Caveman fill:#2a1f3d,stroke:#6b4ea0,color:#fff
    style Oracle fill:#1f2e3d,stroke:#4a8db0,color:#fff
    style Vertex fill:#1e2746,stroke:#3a4570,color:#fff
    style Telemetry fill:#1e2746,stroke:#3a4570,color:#fff
```

An interactive animated version is at [`docs/architecture.html`](docs/architecture.html) — open it in a browser to see request/response traffic flowing live between the agents.

## Sister repos in this portfolio

- [oracle-agent](https://github.com/naveen-kalakata/oracle-agent) — A2A-protocol-enabled agent
- [docs-agent](https://github.com/naveen-kalakata/docs-agent) — RAG agent (Vertex AI Search)

---

Agent generated with `agents-cli` version `0.1.1`

## Project Structure

```
caveman-agent/
├── app/         # Core agent code
│   ├── agent.py               # Main agent logic
│   ├── fast_api_app.py        # FastAPI Backend server
│   └── app_utils/             # App utilities and helpers
├── tests/                     # Unit, integration, and load tests
├── GEMINI.md                  # AI-assisted development guide
└── pyproject.toml             # Project dependencies
```

> 💡 **Tip:** Use [Gemini CLI](https://github.com/google-gemini/gemini-cli) for AI-assisted development - project context is pre-configured in `GEMINI.md`.

## Requirements

Before you begin, ensure you have:
- **uv**: Python package manager (used for all dependency management in this project) - [Install](https://docs.astral.sh/uv/getting-started/installation/) ([add packages](https://docs.astral.sh/uv/concepts/dependencies/) with `uv add <package>`)
- **agents-cli**: Agents CLI - Install with `uv tool install google-agents-cli`
- **Google Cloud SDK**: For GCP services - [Install](https://cloud.google.com/sdk/docs/install)


## Quick Start

Install required packages:

```bash
agents-cli install
```

Test the agent with a local web server:

```bash
agents-cli playground
```

You can also use features from the [ADK](https://adk.dev/) CLI with `uv run adk`.

## Commands

| Command              | Description                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------- |
| `agents-cli install` | Install dependencies using uv                                                         |
| `agents-cli playground` | Launch local development environment                                                  |
| `agents-cli lint`    | Run code quality checks                                                               |
| `uv run pytest tests/unit tests/integration` | Run unit and integration tests                                                        |
| `agents-cli deploy`  | Deploy agent to Cloud Run                                                                   |

## 🛠️ Project Management

| Command | What It Does |
|---------|--------------|
| `agents-cli scaffold enhance` | Add CI/CD pipelines and Terraform infrastructure |
| `agents-cli infra cicd` | One-command setup of entire CI/CD pipeline + infrastructure |
| `agents-cli scaffold upgrade` | Auto-upgrade to latest version while preserving customizations |

---

## Development

Edit your agent logic in `app/agent.py` and test with `agents-cli playground` - it auto-reloads on save.

## Deployment

```bash
gcloud config set project <your-project-id>
agents-cli deploy
```

To add CI/CD and Terraform, run `agents-cli scaffold enhance`.
To set up your production infrastructure, run `agents-cli infra cicd`.

## Observability

Built-in telemetry exports to Cloud Trace, BigQuery, and Cloud Logging.
