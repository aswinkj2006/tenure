<p align="center">
  <img src="assets/readme/hero.svg" alt="Tenure — Industrial AI Reliability &amp; Autonomous Technician Platform" width="100%" />
</p>

<p align="center">
  <strong>AI technician per industrial machine: zero-shot anomaly detection, RAG-grounded diagnosis, xAI recurrence attribution, and human-in-the-loop dispatch.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/FastAPI-Microservices-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-Three.js-61DAFB?logo=react&logoColor=black" alt="React + Three.js" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/tenure" alt="Last Commit" />
</p>

---

## Overview

**Tenure** is a cyber-physical industrial reliability platform for robotic workcells (Universal Robots UR5e, KUKA KR 10 Cybertech, FANUC CRX-10iA, ABB IRB 1200). It pairs continuous telemetry monitoring and a 3D Three.js digital twin with four decoupled FastAPI microservices that detect anomalies, diagnose faults against OEM manuals via RAG, attribute recurring faults with Explainable AI (xAI), and coordinate technician dispatch and parts procurement behind a human-in-the-loop approval gate.

## Screenshots / Preview

<!-- TODO: add screenshots of the 3D UR5e Digital Twin dashboard and Technician Portal -->

```mermaid
flowchart LR
    Sim[ProtoTwin / Mock Telemetry] --> Anom[Anomaly Service :8001]
    Anom --> Orch[Orchestrator :8000]
    RAG[RAG Service :8003] <--> Orch
    Orch --> Alert[Alert & Dispatch :8002]
    Orch <--> UI[React + Three.js Twin :5173]
```

## Features

- **Zero-Shot Telemetry Anomaly Detection**: Monitors 6-DOF joint torques, angular velocities, thermal gradients, and gripper currents (`services/anomaly_service/`).
- **Explainable AI (xAI) Recurrence Engine**: Analyzes historical work orders, technician certifications, and parts used to distinguish unresolved mechanical defects from technician installation errors (`services/orchestrator/recurrence_engine.py`).
- **Dynamic Technician Dispatch**: Ranks technicians by protocol skill, certification level, historical fix rate, and live availability, rerouting automatically when specialists are busy (`services/orchestrator/dispatch_module.py`).
- **RAG-Grounded Manual Intelligence**: Indexes OEM service manuals in ChromaDB with `sentence-transformers` and `pypdf` (`services/rag_service/`), paired with Gemini (`gemini-3.6-flash` / `gemini-3.7-flash` failover).
- **Multi-Vendor Procurement & Governance**: Checks warehouse stock, routes supplier requests via Slack Block Kit (`services/alert_service/`), and pauses at a supervisor authorization gate.
- **3D Digital Twin Console**: React + Vite + `@react-three/fiber` / Three.js frontend with live WebSocket telemetry streaming, CAD asset onboarding, audit logs, and CSV/PDF exports.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend Services | Python 3.11+, FastAPI, Uvicorn, WebSockets, Pydantic |
| AI & Anomaly Detection | `google-genai` (Gemini), ChromaDB, `sentence-transformers`, PyTorch, NumPy, SciPy |
| Database | SQLite + SQLAlchemy (async) + `aiosqlite` |
| Frontend | React, Vite, Three.js (`@react-three/fiber`, `@react-three/drei`), Recharts, Zustand |
| Simulation & Testing | ProtoTwin Connect (`prototwin`), `pytest`, `pytest-asyncio` |

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+ and npm
- A Google Gemini API key (optional mock simulation mode supported via `USE_MOCK_SIM=true`)

### Installation

```bash
git clone https://github.com/aswinkj2006/tenure.git
cd tenure

# 1. Create and activate Python virtual environment
python3 -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .venv\Scripts\Activate.ps1

# 2. Install Python package & dev dependencies from pyproject.toml
pip install -e ".[dev]"

# 3. Install frontend dependencies
cd frontend && npm install && cd ..

# 4. Configure environment
cp .env.example .env
# Edit .env and set GEMINI_API_KEY
```

### Seed Database & Run

```bash
# Initialize SQLite schema & seed industrial fleet
python3 scripts/seed_industrial_fleet.py

# Terminal 1: Start all 4 FastAPI microservices (ports 8000-8003)
python3 start_services.py

# Terminal 2: Start the React + Three.js frontend (port 5173)
cd frontend && npm run dev
```

<!-- TODO: verify `pip install -e ".[dev]"` and `start_services.py` on a clean environment -->

### Run Tests

```bash
python3 -m pytest tests/ -v
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── db/                  # SQLite schema & database utilities
├── frontend/            # React + Vite + Three.js 3D digital twin console
├── scripts/             # Seeding, ProtoTwin bridge, and verification scripts
├── services/
│   ├── orchestrator/    # API gateway (:8000), Gemini client, dispatch & xAI recurrence
│   ├── anomaly_service/ # Telemetry residual scoring (:8001)
│   ├── alert_service/   # Slack Block Kit notifications (:8002)
│   └── rag_service/     # ChromaDB vector store & PDF extraction (:8003)
├── sim/                 # Simulation client & anomaly injection
├── tests/               # Phase & showcase pytest suites
├── pyproject.toml       # Python dependencies & pytest config
└── start_services.py    # Concurrent runner for all 4 backend services
```

## Contributing

Issues and pull requests are welcome. Run `pytest` before submitting changes.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
