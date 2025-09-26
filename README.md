# AI Assistant with Monitoring

## Overview
This project is an **AI-powered Assistant** with built-in **monitoring and observability**
The system allows users to interact with an AI chatbot while collecting detailed logs and metrics for:
- **User activity** (sessions, queries, feedback)
- **Model performance** (latency, token usage, cost, drift detection)
- **System health** (uptime, error rate, throughput)

It is designed for **scalability, cost-awareness, and reliability**

---

## Features (MVP)
- Chat with AI Assistant (via API + Web UI)
- User authentication (JWT)
- Logging of requests/responses with PII redaction
- Technical monitoring: uptime, latency, error rate
- Model monitoring: tokens, cost per request, drift detection
- Prometheus + Grafana dashboards
- Alerts for latency, error rate, and cost

---

## Architecture
- **Frontend:** React (chat UI, dashboard)
- **Backend:** FastAPI (API endpoints, orchestration, logging, monitoring)
- **Database:** PostgreSQL + pgvector (storage + retrieval)
- **Observability:** Prometheus + Grafana + OpenTelemetry
- **Deployment:** Docker / Docker Compose (K8s optional)

See [docs/architecture.md](./docs/architecture.md) for diagrams and details

---

## Quick Start (Dev)

### 1. Clone repository
```bash
git clone https://github.com/ihorbushmakin/aiwithmonitoring.git
cd aiwithmonitoring
```
### 2. Run with Docker Compose
```bash
docker-compose up --build
```
Services includet:
- **backend** FastAPI, port 8000
- **frontend** React, port 3000
- **postgres** with pgvector extension
- **prometheus + grafana** monitoring stack

## Monitoring
- Prometheus collects metrics (latency, requests/sec, token usage)
- Grafana provides dashboards (infrastructure/grafana)
- Alerts (Slack/email) can be configured in prometheus/alertmanager.yml

See [monitoring](docs/monitoring.md)

## Repository Structure
See [architecture](docs/architecture.md)

## Privacy & Security
- PII redaction before logs are stored
- Encrypted storage (Postgres + backups)
- JWT-based authentication
- Rate limiting and abuse detection

See [privacy](docs/privacy.md)

## Testing
```bash
cd backend
pytest
```
CI/CD workflows are defined in [workflows](workflows/ci.yml)

## Roadmap
- [ ] Basic chat (FastAPI + React)
- [ ] PostgreSQL integration
- [ ] Prometheus metrics exporter
- [ ] Grafana dashboards
- [ ] Drift detection for embeddings
- [ ] Feedback UI
- [ ] Alerts (latency, cost, drift)
- [ ] CI/CD with canary deploy

## Contributing
pull requests are welcome, please open an issue first to discuss changes

## License
MIT License
