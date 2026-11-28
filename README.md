# VAULT-X

**Virtual Asset Unified Law-enforcement Tracing & Attribution Exchange**

VAULT-X is a prototype investigation platform for tracing cryptocurrency funds, identifying likely Virtual Asset Service Providers (VASPs), preserving supporting evidence, and generating investigation-ready reports.

## What it does

- Creates and manages investigation cases.
- Detects Bitcoin, Ethereum, and Tron wallet/transaction formats.
- Loads live provider data or recorded fixture data for repeatable demos and tests.
- Traces funds through intermediary wallets and builds transaction graphs.
- Scores VASP attribution hypotheses using explainable signals.
- Shows supporting and contradicting evidence, alternatives, and evidence gaps.
- Maintains an auditable evidence chain with integrity hashes.
- Generates VASP notices and court-report PDFs.
- Prepares SAHYOG requests through a local mock adapter; no government system is contacted.

## Architecture

```text
Next.js frontend (frontend-revised)
              |
              v
FastAPI backend (backend/app)
       |                    |
       v                    v
 PostgreSQL              Neo4j
       |
       v
Tracing, attribution, evidence, reports, audit log
```

## Repository layout

```text
.
├── backend/                FastAPI application, tracing engine, tests, and fixtures
├── frontend-revised/      Next.js/TypeScript investigation interface
├── workflow/              Product, architecture, roadmap, evaluation, and demo docs
├── research based work/   Research datasets used by the prototype
└── docker-compose.yml     PostgreSQL and Neo4j development services
```

## Requirements

- Python 3.11+
- Node.js 20+
- pnpm
- Docker Desktop with Docker Compose
- Git

## Quick start

### Start databases

```bash
docker compose up -d
```

This starts PostgreSQL on `localhost:5432`, Neo4j Browser on `http://localhost:7474`, and Neo4j Bolt on `bolt://localhost:7687`.

### Run the backend

From the repository root:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e ".[dev]"
uvicorn app.main:app --reload --port 8000
```

The API is available at `http://localhost:8000`; interactive documentation is at `http://localhost:8000/docs`.

### Run the frontend

Open a second terminal:

```powershell
cd frontend-revised
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

For a production frontend build:

```powershell
pnpm build
pnpm start
```

## Configuration

Create `backend/.env` for local overrides. Never commit it.

```dotenv
DATABASE_URL=postgresql+psycopg2://vaultx:vaultx-dev@localhost:5432/vaultx
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=vaultx-dev
VAULTX_DEV_MODE=true

# Optional live provider settings
ETHERSCAN_API_KEY=
TRON_API_KEY=
BITCOIN_API_URL=
```

The default development credentials are defined in `docker-compose.yml`; change them before any shared or production deployment.

## Testing

Run backend tests from `backend`:

```powershell
pytest
```

The tests use recorded fixtures in `backend/tests/fixtures`, so most tests do not require live blockchain access.

## Demo data

The repository includes recorded Bitcoin, Ethereum, and Tron fixtures, plus a Bitfinex research case. These datasets are for development, testing, and demonstration only; they should not be treated as current blockchain intelligence.

Useful entry points include `backend/demo.py`, `backend/trace.py`, and `backend/scripts/seed_demo.py`.

## API overview

The API is rooted at `/api/v1`.

| Endpoint | Purpose |
|---|---|
| `POST /api/v1/auth/login` | Obtain a development/authentication token |
| `GET /api/v1/cases` | List cases |
| `POST /api/v1/cases` | Create a case |
| `POST /api/v1/cases/{case_id}/investigations` | Start an investigation |
| `GET /api/v1/investigations/{run_id}/graph` | Retrieve the investigation graph |
| `GET /api/v1/investigations/{run_id}/attribution` | Retrieve attribution hypotheses |
| `GET /api/v1/evidence` | List evidence records |
| `GET /api/v1/audit` | View permitted audit events |
| `POST /api/v1/attributions/{id}/sahyog/prepare` | Prepare a mock SAHYOG request |
| `GET /docs` | Interactive OpenAPI documentation |

## Attribution and evidence

VAULT-X does not treat the shortest transaction path as proof of ownership. Attribution combines known address relationships, forwarding behaviour, clustering, external intelligence, and contradictory evidence. Results are hypotheses with a score and confidence band, not calibrated probabilities.

Evidence records include provenance and SHA-256 integrity hashes. The application distinguishes observed, inferred, attributed, and uncertain information.

## Responsible use and limitations

- Use only with appropriate legal authority and organisational approval.
- A wallet appearing in a trace does not establish wrongdoing.
- VASP attribution indicates a possible destination for lawful follow-up; it does not prove that the VASP or its customer committed an offence.
- Open-source labels and heuristic clustering can be wrong.
- Data completeness depends on provider coverage, rate limits, and available transaction traces.
- SAHYOG integration is a mock and does not submit requests to a government system.
- The prototype has not undergone formal security assessment or accuracy calibration.

Always verify results through lawful process and independent evidence.

## Further documentation

- [System architecture](workflow/ARCHITECTURE.md)
- [Product specification](workflow/PRODUCT_SPECIFICATION.md)
- [MVP roadmap](workflow/MVP_ROADMAP.md)
- [Evaluation plan](workflow/EVALUATION.md)
- [Demo script](workflow/DEMO_SCRIPT.md)
- [Backend architecture notes](backend/architecture1.md)

## Team

VAULT-X was developed for the Smart India Hackathon 2026 project, Problem Statement 26182, by the project team at JIIT Noida.

## License

No open-source license has been selected yet. Confirm institutional/IP terms and third-party dataset licences before public redistribution.
